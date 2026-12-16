[中文文档](ZH) · [English](EN-Migration)

## 适用负载

0.1.1 支持迁移具备单列 `INTEGER PRIMARY KEY`、表结构可由 Krylite 表达，且应用查询落在已支持 SQL 子集内的本地表。原生数据、待提交修改及保留快照需符合宿主的内存预算。应用通过 Krylite 的 Rust API 和 `Storage` 适配器访问迁移后的数据库。

| 应用依赖 | 0.1.1 迁移范围 |
| :--- | :--- |
| 本地主键点查、有序范围和事务写入 | 支持原生读写。切换前须比对语句结果及事务行为。 |
| SQLite 或 Turso 本地表数据 | 通过稳定的 SQLite 格式 3 镜像迁移兼容表。每张表独立原子导入。 |
| JOIN、二级索引、触发器、外键及更广泛的 SQLite SQL | 依赖此类语义的负载继续使用源引擎。 |
| SQLite 文件写入、既有 Turso Rust 驱动、云同步 | 文件、API 和同步的直接替换仍需实现及兼容性验证。 |
| 超出 RAM 的原生数据库 | 需要页式可写引擎。当前文件读取器支持流式检查兼容的 SQLite 表。 |

## 数据迁移与校验

```mermaid
flowchart LR
    A[获取一致的源快照] --> B[生成 SQLite 格式 3 镜像]
    B --> C[校验表结构与数据]
    C --> D[导入独立的 Krylite 数据库]
    D --> E[重开并比对结果]
    E --> F[切换应用存储]
```

1. 记录表、约束、索引、SQL 语句及事务假设。确认同步依赖与预计的峰值工作集。
2. 对 SQLite 使用 `VACUUM INTO` 或等效的一致性快照。对 Turso 使用其支持的导出流程。Turso 0.8.4 和 0.9.0-pre.10 的本地迁移测试先对源库执行检查点并关闭，再通过标准 SQLite 的 `VACUUM INTO` 生成镜像。对应用数据执行该流程前，须确认源文件及其运行模式的兼容性。
3. 对稳定的回滚格式 SQLite 镜像运行 `PRAGMA integrity_check`。使用 `SqliteReader` 打开镜像，再调用 `sqlite::import_sqlite_table` 导入新的目标表。分别核算页缓冲、记录缓冲、原生写集及 `Config::max_transaction_bytes`。表的编码提交超过配置上限时，该接口无法一次导入。
4. 按主键顺序比对源快照与目标表的全部键和值，包括 NULL、BLOB 和边界值。分别在 WAL 重放和检查点发布后验证重开结果，并在副本上执行应用的读写、冲突与恢复用例。
5. 切换期间暂停源端写入，验证最终快照后再切换应用存储。保留原库，并在停用源端前明确如何处理切换后产生的新增写入。需要迁回时，可通过 `sqlite::export_sqlite` 将受支持的原生表导出为新的 SQLite 镜像。

### 通过 Rust API 导入

目标为已配置的原生数据库。页缓冲区须容纳镜像页，记录缓冲区按源表结构与最大记录配置。`ReadAt` 可接入文件、Flash 或其他稳定的随机访问源。`SqliteReader` 也接受借用的字节切片。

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

[SQLite 文件格式与缓冲区](https://github.com/blueokanna/Krylite/blob/main/docs/sqlite.md) · [SQLite VACUUM INTO](https://www.sqlite.org/lang_vacuum.html#vacuuminto)

## 扩大 Turso 替代范围的验证要求

以固定的 Turso 版本及应用接口契约定义兼容目标，分别验证表结构与 SQL、事务与错误语义、文件互操作、Rust 驱动及同步能力。优先覆盖目标应用依赖的行为。对 SQLite 和选定的 Turso 版本执行差分测试，覆盖成功路径及必须拒绝的语句。

性能比较采用可比的持久化与内存预算，覆盖冷读、超内存数据、混合与热点写入、长期快照、检查点干扰、重启恢复以及稳态 P99 延迟。在部署文件系统上验证中断写入和备份恢复。每项结果以对应的负载和配置为适用边界。[现有验证与测试结果](ZH-Verification)
