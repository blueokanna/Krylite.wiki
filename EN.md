[Wiki home](Home) · [简体中文](ZH)

Krylite 0.1.1 is an embedded Rust database for local transactional state. Its native write engine serves integer-primary-key workloads with memory-resident rows and indexes. A separate format 3 interface reads stable SQLite images and produces files that SQLite can open and update.

| Guide | Coverage |
| :--- | :--- |
| [Architecture and storage](EN-Architecture) | Native tables, conflict validation, snapshot publication, and the durability contract |
| [SQLite and Turso migration](EN-Migration) | Source snapshot, table eligibility, data validation, cutover, and compatibility gaps |
| [Verification and benchmarks](EN-Verification) | CI test matrix, reproduction commands, and results with workload and version constraints |

## Run a persistent database

Use Rust 1.89 or later and run the file-backed example from the source checkout. The first argument selects the WAL directory. An optional second argument selects a separate checkpoint directory.

```sh
cargo run --locked --example persistent -- ./krylite-data
cargo run --locked --example persistent -- ./krylite-data
```

The first call creates the table and writes a row. The second reopens the database and appends another row. The example checkpoints after each invocation. Applications supply a `Storage` implementation or adapt the file-backed example to their runtime. `MemoryStorage` supports tests and ephemeral workloads.

[Source and usage examples](https://github.com/blueokanna/Krylite) · [Native file format v1](https://github.com/blueokanna/Krylite/blob/main/docs/storage.md)
