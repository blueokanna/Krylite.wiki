[中文文档](ZH) · [English](EN-Verification)

## 验证矩阵

| 范围 | 验证方式 |
| :--- | :--- |
| SQL 与文件互操作 | 标准 SQLite 差分、生成事务、导出文件完整性检查，以及来自 SQLite 与两个 Turso 版本的数据导入 |
| 事务与并发 | 点读与区间冲突、提交期间的快照可见性、队列饱和及提交组发布 |
| 故障恢复 | 遍历 WAL 追加截断前缀、逐位置注入 I/O 故障，以及在提交和检查点的五个阶段终止子进程 |
| 平台与分发 | Linux、macOS、Windows 稳定版 Rust，Linux Rust 1.89，裸机目标检查，Node.js WebAssembly 执行及 Cargo 打包 |

通过 `KRYLITE_SQLITE3` 指定标准 SQLite 可执行文件。SQLite CLI 用例在发现可执行文件时运行。进程中断与 I/O 故障注入覆盖已定义的恢复边界。实际断电、持续检查点负载及生产文件系统需单独测量。

```sh
cargo test --locked
cargo test --release --locked
cargo clippy --all-targets --locked -- -D warnings
cargo run --release --locked --manifest-path benchmarks/Cargo.toml --features turso-preview -- fixed all 4 4 2 8 12
```

最后一条命令用于基准程序的冒烟验证。复现归档数据时，应采用基准报告指定的负载规模、预热次数、计量次数和引擎轮换顺序。[CI 工作流](https://github.com/blueokanna/Krylite/actions/workflows/verify.yml) · [测试步骤与覆盖范围](https://github.com/blueokanna/Krylite/blob/main/docs/testing.md)

## SQLite 与 Turso 对照

0.1.1 系列采用 SQLite 3.55.0，分别对照 Turso 0.8.4 和 0.9.0-pre.10。下列数据为预发布版对照中的四次中位数，测量环境为配备 Intel Core i7-11850H 的 Windows x86-64 主机与 NTFS 文件系统。

| 负载 | Krylite | Turso 0.9.0-pre.10 MVCC |
| :--- | ---: | ---: |
| 热数据主键点查，查询/秒 | 12,375,264 | 308,205 |
| 固定混合负载，统一串行准入，行/秒 | 15,908 | 12,977 |
| 固定混合负载，按各自并发模型调度，行/秒 | 360,005 | 46,883 |
| 纯写，Krylite 队列和提交组上限均为 64，行/秒 | 219,123 | 451,260 |
| 纯写，Krylite 队列为 256、提交组上限为 200，行/秒 | 713,430 | 476,921 |

Krylite 使用内存常驻表。压测核对各引擎的数据及 SQL 结果。按并发模型调度的测试包含引擎与宿主准入策略的共同开销，另设统一串行准入对照。两组纯写同时调整了 Krylite 的两项参数。SQLite 与 Turso 均校验 `synchronous=FULL`，各引擎的检查点策略与写入路径仍有差异，Turso 0.8.4 保留其内建页式 WAL 策略。基准报告列出显式检查点开销，以及 SQLite 或 Turso 写入尾延迟较低的负载。[基准规程及原始 CSV](https://github.com/blueokanna/Krylite/blob/main/docs/benchmarks.md)

## 大点读集的提交校验

内存微基准测量旧快照中 16,384 个点读观测项的提交校验。并发插入一个未观测键时，中位数从每笔事务 678.19 µs 降至 52.43 µs。并发插入 16,384 个交错键时，可共享的子树较少，中位数从 821.55 µs 降至 631.80 µs。测量排除设备同步与事务准备，分别量化两种变更分布下的校验收益。[校验原始数据](https://github.com/blueokanna/Krylite/blob/main/docs/results/native-validation.csv)
