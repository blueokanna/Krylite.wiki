[English documentation](EN) · [中文版](ZH-Architecture)

## Relationship to SQLite

Krylite, SQLite, and the Turso Database engine all run in-process. SQLite compiles SQL to VDBE bytecode and stores tables and indexes in on-disk B-trees. Turso implements the SQLite execution and file model in Rust and tracks SQL and C API compatibility separately. Krylite executes a primary-key-oriented SQL subset over native memory-resident tables and exposes SQLite file interchange through a separate reader and writer. Consequently, a writable Krylite directory holds its own WAL and checkpoint files. [SQLite architecture](https://www.sqlite.org/arch.html) · [Turso compatibility matrix](https://github.com/tursodatabase/turso/blob/main/COMPAT.md)

| Layer | Native Krylite storage | SQLite interchange |
| :--- | :--- | :--- |
| Structure | Structurally shared Merkle Patricia tree | SQLite rowid B-tree and overflow pages |
| Access | Transactions, snapshots, and primary-key SQL | `SqliteReader`, `SqliteImageWriter`, import, and export |
| Memory | Live data, indexes, pending writes, and retained versions | Caller-supplied page and record buffers for inspection; the imported native table resides in memory |
| Durability | Krylite WAL and checkpoint framing | Stable input image and host-controlled publication of new output images |

## Shared tree for queries, validation, and recovery

Each branch stores key bounds, a row count, and a content hash. A range count sums covered subtrees directly. An optimistic transaction records point observations and key intervals. At commit, interval fingerprints detect changes in the observed ranges, including inserts into previously empty key intervals. When a range scan stops early, the recorded dependency covers the interval actually traversed, including gaps it crossed. Recovery recomputes the content root from the checkpoint and WAL and compares it with the committed frame metadata.

The point validator uses individual lookups below 32 observations and paired tree traversal for larger sets. It skips shared subtrees and compares changed leaf identity at observed keys. The two paths preserve the same conflict semantics. This reduces validation work when long-lived transactions read many keys and concurrent writes change few paths. Transactions also retain their starting snapshot and can still conflict when concurrent changes intersect their observations. WAL payload limits bound encoded commits. Plan memory for snapshots and pending edits separately.

The architectural distinction lies in sharing one ordered structure across range accounting, optimistic validation, and recovery verification. Group commit and MVCC already exist in other engines, including Turso. The measured gain from tree-based validation is documented independently of cross-engine throughput. [Transaction implementation](https://github.com/blueokanna/Krylite/blob/main/src/transaction.rs) · [Tree implementation](https://github.com/blueokanna/Krylite/blob/main/src/tree.rs) · [Verification](EN-Verification)

## Stream native query results

`Statement::query` returns owned rows. `Statement::query_each` lends the projected values to the callback, including text and BLOBs. Returning `ControlFlow::Break` stops traversal. The callback can also return an error. A primary-key-only `COUNT(*)` range without residual predicates uses the subtree count path.

```rust
use core::ops::ControlFlow;
use krylite::{Snapshot, Statement, Value};

fn sample_ids(snapshot: &Snapshot, first: i64) -> krylite::Result<Vec<i64>> {
    let query = Statement::prepare("SELECT id FROM readings WHERE id >= ? ORDER BY id LIMIT 32")?;
    let mut ids = Vec::new();
    query.query_each(snapshot, &[Value::Integer(first)], |row| {
        if let Some(Value::Integer(id)) = row.get(0) {
            ids.push(*id);
        }
        Ok(ControlFlow::Continue(()))
    })?;
    Ok(ids)
}
```

## Durable commit and recovery

```mermaid
flowchart TD
    A[Published snapshot] --> B[Transaction with private writes]
    B --> C[Validate in commit order]
    C -->|Conflict| D[Return conflict]
    C -->|Accepted writes| E[Append and synchronize WAL group]
    E -->|Sync succeeds| F[Publish snapshot and acknowledge]
    E -->|Outcome uncertain| G[Reopen and reconcile]
    F --> A
    F --> H[Synchronize and publish checkpoint]
    H --> I[Reset and synchronize WAL]
```

For durable storage, the adapter preserves synchronized WAL prefixes and durably publishes each checkpoint before log reset. On restart, the engine loads the checkpoint and replays complete later WAL frames. A torn tail can be discarded. An invalid complete frame fails recovery. The reference file adapter holds nonblocking exclusive locks for the WAL and the checkpoint directory. The host should verify the storage contract on the actual filesystem or device.

On pointer-atomic targets, `SharedDatabase` provides bounded admission and snapshot publication while the storage owner drains queued commits. The queue limit and commit-group limit are separate. A returned transaction from `submit` can be resubmitted once capacity is available. An `Error::Conflict` requires a new transaction and replay of its decision reads. For `Error::Indeterminate`, reopen the database and reconcile the outcome before attempting the operation again. Hosts without pointer atomics can use the single-owner `Database` API. [Storage protocol](https://github.com/blueokanna/Krylite/blob/main/docs/storage.md) · [Concurrency measurements](https://github.com/blueokanna/Krylite/blob/main/docs/concurrency.md)
