[English documentation](EN) · [中文版](ZH-Migration)

## Select an eligible workload

The 0.1.1 migration path covers local tables with a single `INTEGER PRIMARY KEY`, a supported `CREATE TABLE` declaration, and an application query set that fits Krylite's SQL subset. The native dataset, pending writes, and retained snapshots must fit in the host's memory budget. The application integrates Krylite's Rust API and `Storage` adapter.

| Application dependency | 0.1.1 migration scope |
| :--- | :--- |
| Local point lookups, ordered ranges, and transactional writes | Native reads and writes. Compare statement results and transaction outcomes before cutover. |
| SQLite or Turso local table data | Migrate supported tables through a stable SQLite format 3 image. Each table is an independent atomic import. |
| Joins, secondary indexes, triggers, foreign keys, and broader SQLite SQL | Keep the source engine for workloads that depend on these semantics. |
| SQLite file writes, existing Turso Rust driver, cloud synchronization | Direct file, API, and sync substitution requires further implementation and compatibility tests. |
| Native database larger than RAM | A page-backed writable engine is required. The current image reader can stream supported SQLite tables. |

## Transfer and verify data

```mermaid
flowchart LR
    A[Consistent source snapshot] --> B[SQLite format 3 image]
    B --> C[Validate schema and rows]
    C --> D[Import to isolated native database]
    D --> E[Reopen and compare results]
    E --> F[Switch application storage]
```

1. Record tables, constraints, indexes, SQL statements, and transaction assumptions. Inventory sync dependencies and the expected peak working set.
2. For SQLite, use `VACUUM INTO` or an equivalent consistent snapshot. For Turso, use its supported export procedure. The local fixtures on Turso 0.8.4 and 0.9.0-pre.10 checkpoint and close the source, then use stock SQLite to produce an image via `VACUUM INTO`. Verify source and mode compatibility before using this procedure on application data.
3. On a stable rollback-format SQLite image, run `PRAGMA integrity_check`. Open it with `SqliteReader`, then call `sqlite::import_sqlite_table` into a new table in the destination. Budget separately for page and record buffers, the native write set, and `Config::max_transaction_bytes`. A table whose encoded commit exceeds the configured transaction budget cannot be imported through this call.
4. Compare ordered primary keys and all values, including NULL, BLOBs, and boundary values, between the source snapshot and the destination. Reopen after WAL replay and after checkpoint publication. Exercise the application's reads, writes, conflicts, and recovery on a disposable copy.
5. During cutover, quiesce source writes and validate a final snapshot before switching the application. Preserve the original database and define a reconciliation procedure for new writes before retiring the source. `sqlite::export_sqlite` can produce a new SQLite image of supported native tables for a transfer back.

### Import through the Rust API

The destination is a configured native database. Allocate a page buffer that fits the image's page size and a record buffer sized for the source schema and largest row. `ReadAt` can be implemented over a file, flash storage, or another stable random-access source. `SqliteReader` also accepts a borrowed byte slice.

```rust
use krylite::sqlite::{ReadAt, SqliteReader, import_sqlite_table};
use krylite::{Commit, Database, Storage};

fn import<S: ReadAt, D: Storage>(
    source: S,
    database: &mut Database<D>,
    page: &mut [u8],
    record: &mut [u8],
) -> krylite::Result<Commit> {
    let mut reader = SqliteReader::open(source, page)?;
    import_sqlite_table(&mut reader, "readings", database, "readings", record)
}
```

[SQLite image format and buffers](https://github.com/blueokanna/Krylite/blob/main/docs/sqlite.md) · [SQLite VACUUM INTO](https://www.sqlite.org/lang_vacuum.html#vacuuminto)

## Requirements for broader Turso substitution

Define compatibility against a pinned Turso version and a stated application contract. Track schema and SQL behavior, transaction and error semantics, file interoperability, Rust driver entry points, and synchronization as separate targets. Prioritize the uncovered behaviors the application actually uses. Use differential tests against both SQLite and the selected Turso version, including SQL that must be rejected.

Evaluate performance at comparable durability and memory budgets. Include cold reads, data exceeding RAM, mixed and contended writes, long-lived snapshots, checkpoint interference, recovery, and sustained P99 latency. Verify interrupted writes and backup restoration on the deployment filesystem. Each result applies to the tested configuration and workload. [Current tests and measurements](EN-Verification)
