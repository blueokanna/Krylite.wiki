[Wiki 首页](Home) · [English](EN)

Krylite 0.1.1 是面向本地事务数据的 Rust 嵌入式数据库。原生写入引擎服务于整数主键负载，数据行和索引驻留内存。独立的格式 3 接口可读取稳定的 SQLite 镜像，也可生成 SQLite 能够打开并更新的文件。

| 指南 | 内容 |
| :--- | :--- |
| [引擎架构与存储](ZH-Architecture) | 原生表、冲突校验、快照发布及持久化契约 |
| [SQLite 与 Turso 迁移](ZH-Migration) | 源快照、表结构要求、数据校验、切换与兼容边界 |
| [测试验证与性能基准](ZH-Verification) | CI 测试矩阵、复现命令、结果及其适用范围 |

## 运行持久化数据库

使用 Rust 1.89 或更高版本，从源码目录运行文件持久化示例。第一个参数为 WAL 目录，第二个参数可指定独立的检查点目录。

```sh
cargo run --locked --example persistent -- ./krylite-data
cargo run --locked --example persistent -- ./krylite-data
```

第一次运行创建表并写入一行。第二次重开数据库并追加一行。示例在每次退出前生成检查点。应用可将 `Storage` 接口接入宿主存储，也可改造文件适配器示例。`MemoryStorage` 适用于测试和易失数据。

[源码与用法示例](https://github.com/blueokanna/Krylite) · [原生文件格式 v1](https://github.com/blueokanna/Krylite/blob/main/docs/storage.md)
