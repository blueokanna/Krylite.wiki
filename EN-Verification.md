[English documentation](EN) · [中文版](ZH-Verification)

## Verification matrix

| Scope | Evidence |
| :--- | :--- |
| SQL and interchange | Stock SQLite differential tests, generated transactions, integrity checks on exported files, and imports from SQLite and two Turso versions |
| Transactions and concurrency | Point and range conflicts, snapshot visibility during commit, queue saturation, and group publication |
| Recovery | Exhaustive prefixes of a torn WAL append, indexed I/O faults, and subprocess exits at five commit and checkpoint stages |
| Platform and distribution | Stable Rust on Linux, macOS, and Windows, Rust 1.89 on Linux, bare-metal target checks, Node.js WebAssembly execution, and Cargo packaging |

Use `KRYLITE_SQLITE3` to specify a stock SQLite executable. The SQLite CLI cases are conditional on executable discovery. Process termination and injected I/O faults exercise defined recovery boundaries. Physical power-loss behavior, sustained checkpoint load, and production filesystems require separate measurement.

```sh
cargo test --locked
cargo test --release --locked
cargo clippy --all-targets --locked -- -D warnings
cargo run --release --locked --manifest-path benchmarks/Cargo.toml --features turso-preview -- fixed all 4 4 2 8 12
```

The final command is a benchmark smoke test. Use the documented workload sizes, warm-up, trial count, and engine rotation to reproduce the archived measurements. [CI](https://github.com/blueokanna/Krylite/actions/workflows/verify.yml) · [Test procedures and coverage](https://github.com/blueokanna/Krylite/blob/main/docs/testing.md)

## SQLite and Turso comparison

The 0.1.1 series uses SQLite 3.55.0 and separate runs for Turso 0.8.4 and 0.9.0-pre.10. The figures below are medians of four runs against the latter on a Windows x86-64 host with an Intel Core i7-11850H and NTFS.

| Workload | Krylite | Turso 0.9.0-pre.10 MVCC |
| :--- | ---: | ---: |
| Hot primary-key reads, queries/s | 12,375,264 | 308,205 |
| Fixed mixed workload with serial writer admission, rows/s | 15,908 | 12,977 |
| Fixed mixed workload with engine-specific scheduling, rows/s | 360,005 | 46,883 |
| Write-only with a Krylite queue and group limit of 64, rows/s | 219,123 | 451,260 |
| Write-only with a Krylite queue of 256 and group limit of 200, rows/s | 713,430 | 476,921 |

Krylite uses memory-resident tables. The benchmark checks equivalent data and SQL results. Engine-specific scheduling measures each engine together with its host admission policy; serial admission provides a separate comparison. Two Krylite settings change together between the write-only rows. SQLite and Turso report `synchronous=FULL`; checkpoint policies and write paths still differ, including Turso 0.8.4's built-in page WAL policy. The report includes explicit checkpoint costs and examples where SQLite or Turso has lower write tail latency. [Methodology and raw CSVs](https://github.com/blueokanna/Krylite/blob/main/docs/benchmarks.md)

## Large read-set validation

The in-memory microbenchmark measures commit validation for 16,384 point observations held on an older snapshot. With one unobserved key inserted, the median decreased from 678.19 to 52.43 µs per transaction. Inserting 16,384 interleaved keys reduced subtree reuse, with a median decrease from 821.55 to 631.80 µs. The measurement excludes device synchronization and transaction preparation. It quantifies the optimization under two change distributions. [Validation data](https://github.com/blueokanna/Krylite/blob/main/docs/results/native-validation.csv)
