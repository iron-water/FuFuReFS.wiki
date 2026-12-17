# FuFuReFS Wiki

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [主仓](https://github.com/iron-water/FuFuReFS) · [README](https://github.com/iron-water/FuFuReFS/blob/main/README.md) · [测试示例](https://github.com/iron-water/FuFuReFS/blob/main/tests/FuFuReFS.Store.Tests/Program.cs)

**FuFuReFS** 是面向 **`.NET 11` (`net11.0`)**、**零第三方 NuGet 依赖**的跨平台写时复制（CoW）克隆、增量目录同步与可选分代版本库。它包含两个架构清晰的单向依赖程序集：

- **[`FuFuReFS`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/FuFuReFS.csproj)**：核心系统原语层，提供 Windows ReFS 块克隆（`FSCTL_DUPLICATE_EXTENTS_TO_FILE`）、Linux `FICLONE`（`btrfs` / XFS `reflink=1` / `bcachefs` / `OCFS2`）、macOS APFS `clonefile`、NTFS/ext4/跨卷透明字节复制回退、USN V3 增量镜像、POSIX 并行删树、目录清单与整文件去重 `ContentStore`。
- **[`FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FuFuReFS.Store.csproj)**（`0.2.0`）：可选高层分代工作区引擎，在静态 v2 格式（`FuFuReFS.Store/2/{Windows|Unix}`）上提供普通实体工作区 `Fork` / `Checkpoint` / `Publish`、免物化逻辑工作区 `LogicalWorkspace` 与有序变更批 `ChangeSet`、可丢弃二进制 `PagedIndex` v3、Pack/FastCDC 紧凑编辑覆盖层 `CompactWorkspace`、三方合并规则与交互会话 `MergeSession`、重命名追踪 `GetFileBlame`、安全垃圾回收与延迟释放，以及可分块校验证明的增量 `LocalBackup`。

> 不使用虚拟文件系统驱动（明确不接入 ProjFS）、不依赖 Git 命令行、不创建或挂载磁盘卷、不强制后台常驻服务。实体工作区是磁盘上的普通可写目录，逻辑工作区则在内存中与受管存储直接读写并按需物化。

---

## 快速选择使用路径

| 你的使用场景 | 推荐入口 | 说明 |
| --- | --- | --- |
| 只需要高效目录/单文件 CoW 克隆、增量同步或并行删树 | `FuFuReFS`：`ReFS.CloneDirectory` / `SyncDirectory` / `DeleteDirectory` | 仅引入零依赖核心库，见 [核心克隆与增量同步](https://github.com/iron-water/FuFuReFS/wiki/Core-Clone-and-Sync) |
| 需要为多个并发工具/构建任务分出完整独立工作目录并提交合并 | `SnapshotStore.Fork` + `Workspace.Checkpoint` + `Publish` | 支持 `ForkSeed` 目标基线，ReFS 上首次提交即走 USN 增量，见 [分代存储与实体工作区](https://github.com/iron-water/FuFuReFS/wiki/Store-and-Generations) |
| 文件编辑为主、希望跳过数万文件冷分叉开销，外部工具按需落地 | `LogicalWorkspace` + `ChangeSet` + `GetExecutionRoot` | 支持流式读写、页查询、文本替换、按需切换实体目录，见 [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) |
| 大型目录树（10k–300k+）频繁冷开库点查与稀疏修改 | `StoreOptions.UsePageIndex = true` + `BuildPageIndex` | 紧凑前缀压缩二进制页 `FFPG\x03`/`FFPL\x03`/`FFPD\x03`，校验不通过自动回退 v2，见 [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) |
| 无块克隆卷（ext4 / NTFS / 跨卷）下的长周期草稿、高频小文件与大二进制局部修改 | `CompactWorkspace`（`SmallPackStore` + `ExtentStore`） | 现已支持 `CreateDirectory` / `Delete` / `Move` / `Copy` 与区间拼接，发布回标准 v2，见 [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) |
| ReFS 同卷可信串行短任务希望免去冷建 1 秒门槛 | `store.EnableWorkspaceReuse("main")` / `Refork` | 连续多轮 100% 命中复用并验证 USN 与文件身份，见 [工作区复用、批处理与调优参数](https://github.com/iron-water/FuFuReFS/wiki/Reuse-Batches-and-Tuning) |

---

## 百科专题导航

| 页面 | 内容概览 |
| --- | --- |
| [核心克隆与增量同步](https://github.com/iron-water/FuFuReFS/wiki/Core-Clone-and-Sync) | `ReFS.Probe`、三种 `CloneMode`、链接与重映射、`CloneDirectoryFidelity`、部分物化、`SyncTracker` / USN 边界、`ContentStore` 与来源轮换 |
| [分代存储与实体工作区](https://github.com/iron-water/FuFuReFS/wiki/Store-and-Generations) | Store v2 磁盘格式、`StorageParent` 与 `LogicalParents`、`Initialize`/`Fork`/`Attach`/`ForkDeferred`、检查点并行校验、刷新/还原与阶段计时 |
| [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) | `LogicalWorkspace`、`ChangeSet` 全套操作、统一工作视图、`PagedIndex` 二进制 v3 架构、`CompactWorkspace` 结构操作与 Pack/CDC 原理 |
| [合并、历史追踪与本地备份](https://github.com/iron-water/FuFuReFS/wiki/Merge-History-and-Backup) | `MergeBranches`、`MergeRules`、`MergeSession`、`TextMerge`、`UnifiedPatch`、`CommitMetadata`、`GetFileBlame(FollowRenames)`、GC/`DestroyDeferred` 与 `LocalBackup` |
| [工作区复用、批处理与调优参数](https://github.com/iron-water/FuFuReFS/wiki/Reuse-Batches-and-Tuning) | `EnableWorkspaceReuse`/`WarmPool`、`BeginWorkspaceBatch`、`SharedDependencies`、`ConflictWatch`、`IWorkspaceBackend`、`StoreOptions` 全表 |
| [平台边界与性能基准](https://github.com/iron-water/FuFuReFS/wiki/Platform-Limits-and-Benchmarks) | Windows ReFS / Linux / macOS 行为差异、8,175 引用上限、USN V3 事实边界、正确性红线与 `LayerPair` / `WorkspaceReuse` / `Scale` 基准口径 |
| [构建、测试与打包](https://github.com/iron-water/FuFuReFS/wiki/Build-and-Test) | `.NET 11` 环境、`global.json`、Release 零警告构建、`--refs` / `--quota` 实卷验证、CI 工作流与 `.nupkg` 打包核对 |
