# FuFuReFS 百科首页（中文完整文档）

[English Wiki Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [仓库主页](https://github.com/iron-water/FuFuReFS) · [中文 README](https://github.com/iron-water/FuFuReFS/blob/main/README.zh-CN.md) · [English README](https://github.com/iron-water/FuFuReFS/blob/main/README.md)

欢迎来到 **FuFuReFS** 详细技术百科。本百科面向需要深入掌握 API 语义、内部存储契约、调优旋钮、故障恢复边界与平台行为差异的开发者和系统架构师，提供完整的**中文**与**[英文](https://github.com/iron-water/FuFuReFS/wiki/English)**双语手册。

---

## 1. 整体定位与两层架构

FuFuReFS 以严格单向依赖分为两层，均面向 **`.NET 11` (`net11.0`)**，**零第三方 NuGet 依赖**，不调用 `git` 可执行程序、不挂载虚拟文件系统（ProjFS/FUSE/VHDX）、也不强迫运行后台常驻进程：

```text
应用 / CI 调度器 / AI 编码代理
   │
   ├── 仅需拷贝、镜像同步、并行删树或文件级内容寻址
   │        ▼
   │   [ FuFuReFS ] (核心原语层)
   │     ReFS.Probe / CloneFile / CloneDirectory / CloneDirectoryFidelity
   │     SyncDirectory + SyncTracker (Windows USN V3) / DeleteDirectory
   │     MaterializeSubtree / SealDirectory / RebaseLinksAfterMove
   │     TreeManifest / RotatingCloneSource / ContentStore (v1)
   │
   └── 需要分支管理、历史审计、合并裁决、免目录编辑、复用与局部备份
            ▼
       [ FuFuReFS.Store ] (可选分代存储引擎, v2 格式)
         SnapshotStore / Workspace / ForkDeferred / ForkBaseline
         LogicalWorkspace + ChangeSet + PagedIndex (二进制 v3)
         CompactWorkspace (SmallPackStore + FastCDC ExtentStore)
         MergeRules / MergeSession / UnifiedPatch / TextMerge
         GetFileBlame (FollowRenames) / DiffLogicalDelta / CommitMetadata
         CollectGarbage / ForecastGarbage / DestroyDeferred / LocalBackup
         EnableWorkspaceReuse / Refork / WarmPool / WorkspaceBatch
         SharedDependencies / ConflictWatch / IWorkspaceBackend
```

---

## 2. 如何选择工作模式？

FuFuReFS 支持从纯文件复制到零目录逻辑会话的四种工作方式，可按业务场景自由组合：

| 模式 | 磁盘产物形式 | 创建/打开延迟 | 适用场景 | 详细专题 |
| --- | --- | --- | --- | --- |
| **纯目录克隆 (`ReFS.CloneDirectory` / `SyncDirectory`)** | 普通独立目录 | 受树内条目数与 OS 创建下限影响 | 一次性构建输入分发、镜像目录增量同步、无版本历史需求 | [核心克隆与增量同步](https://github.com/iron-water/FuFuReFS/wiki/Core-Clone-and-Sync) |
| **分代实体工作区 (`SnapshotStore.Fork` / `ForkDeferred`)** | 带绑定记录的普通可写目录 | 冷建 ~1 s / 万文件；可加 `ForkDeferred` 提前读热路径 | 需要同时启动外部编译器、测试、Shell，且每次独立安全隔离 | [分代存储与实体工作区](https://github.com/iron-water/FuFuReFS/wiki/Store-and-Generations) |
| **逻辑工作区 (`LogicalWorkspace` + `UsePageIndex`)** | **零工作区目录**（按需 `GetExecutionRoot` 才落盘） | 数毫秒到数十毫秒（开启 `PagedIndex` v3 可读 30 万树点查） | AI 代码改写、搜索、Grep、补丁应用、分支对比合并，少或不运行重工具 | [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) |
| **可信高频复用 (`EnableWorkspaceReuse` / `Refork`)** | 私有池维持已验证物理树 | 首次冷建，后续数十轮复用几十毫秒级均摊 | 单机同分支下连续跑大量短测试/Lint/格式检查任务 | [工作区复用、批处理与调优参数](https://github.com/iron-water/FuFuReFS/wiki/Reuse-Batches-and-Tuning) |
| **紧凑草稿覆盖层 (`CompactWorkspace`)** | 外部私有 Pack + FastCDC Extent | 小增量写/改名免全树复制与全量重哈希 | 非 CoW 盘（ext4 / NTFS）、极小文件高度压缩与多轮大文件区间局部改写 | [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) |

---

## 3. 中文百科全专题导览

| 编号 | 专题页 | 涵盖核心内容与关键类 |
| --- | --- | --- |
| 1 | **[核心克隆与增量同步](https://github.com/iron-water/FuFuReFS/wiki/Core-Clone-and-Sync)** | `ReFS.Probe` 平台适配（Windows ReFS / Linux `FICLONE` / macOS `clonefile`）、`CloneMode` 三种模式、`CloneOptions` 全字段详解、链接映射与并行重绑、硬链接与目录元数据保真 `CloneDirectoryFidelity`、部分物化、`SyncTracker` / USN V3 及 `MaximumSize` 游标陷阱、`ContentStore` v1 与热点轮换 |
| 2 | **[分代存储与实体工作区](https://github.com/iron-water/FuFuReFS/wiki/Store-and-Generations)** | Store v2 磁盘布局、`FFGEN\x02` 清单结构、`StorageParent` 与 `LogicalParents` 双链、v1 原地安全升级、`Fork`/`Attach`/`OpenWorkspace` 与 `.lease`、`ForkBaseline` 首发增量、`ForkDeferred` 与未完成恢复、`Checkpoint`/`RefreshFrom`/`Restore`/`Publish` 与 `CollectTimings` |
| 3 | **[逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact)** | `LogicalWorkspace` 与 `ChangeSet` 全套读写/区间/文本/目录操作、`CommitIfUnchanged`、`WriteLargeSplice` 并发校验、统一工作视图（含 `Grep`/`GlobPage`/`ReadLines` 游标与配额）、按需切换执行目录、`PagedIndex` 二进制 v3（`FFPG\x03`/`FFPL\x03`/`FFPD\x03`）与稀疏提交、`CompactWorkspace`（`SmallPackStore` + `ExtentStore` + `CreateDirectory`/`Delete`/`Move`/`Copy` + `CompactLock`） |
| 4 | **[合并、历史追溯与本地备份](https://github.com/iron-water/FuFuReFS/wiki/Merge-History-and-Backup)** | `MergeBranches`、`MergeRules` 文本 DSL 与 `MatchWithReceipt`、`TextMerge`、`MergeSession` 逐冲突裁决与跨进程持久化、`UnifiedPatch` 导出/预览/严格应用、`LogicalId` 追踪与 `CommitMetadata`、`GetFileBlame(FollowRenames)` 与 `HistoryBoundary`、`DiffLogicalDelta`、Store 诊断体系、GC 与 `ForecastGarbage`、`DestroyDeferred`（USN 估算加速）及 `LocalBackup` + `ChunkStore` |
| 5 | **[工作区复用、批处理与调优参数](https://github.com/iron-water/FuFuReFS/wiki/Reuse-Batches-and-Tuning)** | 四路线选型树、`EnableWorkspaceReuse`/`Refork`/`WarmPool` 状态契约与失效回退条件、`BeginWorkspaceBatch` 并行扇出阶段机、`SharedDependencies.ReadOnly` 挂载安全、`ConflictWatch`、`IWorkspaceBackend` 后端扩展以及 `StoreOptions` 全部参数深入调优表 |
| 6 | **[平台边界与性能基准](https://github.com/iron-water/FuFuReFS/wiki/Platform-Limits-and-Benchmarks)** | Windows ReFS 3.14 实证机制（~8,175 引用上限 Error 347、B+ 树小文件内联、USN V3 边界）、Linux 与 macOS CoW 细节、完整正确性红线与非目标对照表、`benchmarks/` 各压测与检验套件全解析 |
| 7 | **[构建、测试与打包](https://github.com/iron-water/FuFuReFS/wiki/Build-and-Test)** | `.NET 11` SDK 与 `global.json`、Release 零警告构建、Core 与 Store 全测试模块说明、Windows `--refs` 与 `--quota` 实卷验证、Linux `btrfs`/`xfs reflink` 回环测试、GitHub Actions 工作流与 `.nupkg` 核验流程 |

> 对应全套英文专题手册请见 [English Wiki Hub](https://github.com/iron-water/FuFuReFS/wiki/English)。
