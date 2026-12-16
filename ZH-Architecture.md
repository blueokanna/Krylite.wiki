[中文文档](ZH) · [English](EN-Architecture)

## 与 SQLite 的关系

Krylite、SQLite 和 Turso Database 均可在应用进程内运行。SQLite 将 SQL 编译为 VDBE 字节码，使用磁盘 B-tree 保存表和索引。Turso 以 Rust 实现 SQLite 的执行与文件模型，并分别跟踪 SQL 和 C API 的兼容性。Krylite 在驻留内存的原生表上执行面向主键的 SQL 子集，通过独立的读写器交换 SQLite 文件。可写 Krylite 数据目录保存原生 WAL 与检查点文件。[SQLite 架构](https://www.sqlite.org/arch.html) · [Turso 兼容性矩阵](https://github.com/tursodatabase/turso/blob/main/COMPAT.md)

| 层面 | Krylite 原生存储 | SQLite 文件互操作 |
| :--- | :--- | :--- |
| 数据结构 | 支持结构共享的 Merkle Patricia 树 | SQLite rowid B-tree 与溢出页 |
| 访问接口 | 事务、快照及面向主键的 SQL | `SqliteReader`、`SqliteImageWriter`、导入与导出 |
| 内存占用 | 当前数据、索引、待提交修改及快照保留的版本 | 读取使用调用方提供的页和记录缓冲区，导入后的原生表驻留内存 |
| 持久化 | Krylite WAL 和检查点帧 | 输入为稳定镜像，新生成的文件由宿主发布 |

## 查询、校验与恢复共享同一棵树

分支节点保存主键边界、子树行数和内容哈希。范围计数直接累加完整覆盖的子树。乐观事务记录点读和键区间。提交时，区间指纹检测观测范围内的变化，包括原为空的区间出现新记录。范围扫描提前终止时，事务只登记实际遍历的范围及其中经过的键间空隙。恢复阶段从检查点和 WAL 重建内容根，并与已提交帧中的记录比对。

点读少于 32 项时逐键校验，达到该阈值后同步遍历起始树和当前树。校验跳过共享子树，并在发生变化的分支比较观测键对应的叶节点身份。两种路径遵循同一冲突语义。长事务读取较多键且并发写入只改变少量路径时，树遍历可以降低提交校验开销。事务仍会持有起始快照，观察范围与并发变更相交时仍可能发生冲突。WAL 上限约束编码提交的大小，快照和待提交修改需单独计入内存预算。

Krylite 的设计差异在于使用同一有序结构实现区间计数、乐观校验及恢复验证。组提交与 MVCC 已见于 Turso 等引擎。树校验的收益通过独立微基准测量。[事务实现](https://github.com/blueokanna/Krylite/blob/main/src/transaction.rs) · [树实现](https://github.com/blueokanna/Krylite/blob/main/src/tree.rs) · [验证与实测](ZH-Verification)

## 流式读取原生查询结果

`Statement::query` 返回拥有所有权的结果行。`Statement::query_each` 以借用方式向回调传递投影值，包括文本和 BLOB。回调可返回 `ControlFlow::Break` 停止遍历，也可返回错误。仅含主键区间且无剩余过滤条件的 `COUNT(*)` 使用子树计数。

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

## 持久化提交与恢复

```mermaid
flowchart TD
    A[已发布快照] --> B[事务记录私有修改]
    B --> C[按提交顺序校验]
    C -->|存在冲突| D[返回冲突]
    C -->|接受写入| E[追加并同步 WAL 提交组]
    E -->|同步成功| F[发布快照并确认提交]
    E -->|提交结果不确定| G[重开数据库并核对结果]
    F --> A
    F --> H[同步并发布检查点]
    H --> I[清空并同步 WAL]
```

持久化适配器须保护已同步的 WAL 前缀，并在清空日志前确保持久发布检查点。重启时，原生引擎加载检查点，再重放其后的完整 WAL 帧。尾部截断帧可以舍弃，完整帧校验失败则终止恢复。文件适配器分别为 WAL 和检查点目录持有非阻塞排他锁。实际持久性需在目标文件系统或设备上验证。

在支持指针原子操作的平台，`SharedDatabase` 提供有界准入和快照发布，宿主的存储写者处理排队提交。等待队列容量和提交组上限分别配置。`submit` 退回事务时，可等待容量后再次提交。遇到 `Error::Conflict`，需新建事务并重新执行决定写入内容的读取。遇到 `Error::Indeterminate`，应先重开数据库并核对结果，再决定是否重试。无指针原子操作的平台可使用单所有者 `Database` 接口。[存储协议](https://github.com/blueokanna/Krylite/blob/main/docs/storage.md) · [并发可见性测量](https://github.com/blueokanna/Krylite/blob/main/docs/concurrency.md)
