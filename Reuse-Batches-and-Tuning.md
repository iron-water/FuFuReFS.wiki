# 工作区复用、批处理与调优参数

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

---

## 1. 架构路线选型对照

在设计上层构建系统、AI 编程代理或测试调优引擎时，建议按任务模式匹配路线：

| 负载形态 | 首选能力 | 原因 |
| --- | --- | --- |
| 多进程并行、彼此路径独立且冷目录数量中等 | `SnapshotStore.Fork` + `DestroyDeferred` | 每份都是普通独立可写目录，互不干扰，ReFS 簇共享零物理膨胀且首发即增量 |
| 单机可信串行短任务（如连续跑测试/格式化/编译同一分支） | `store.EnableWorkspaceReuse("main")` + `Destroy` 或 `workspace.Refork()` | 通过 USN 窗口 + 身份核验只修补变更文件，复用同一物理树可获数十倍吞吐提升 |
| 需要同时读文件、小范围改代码，只在偶尔跑命令时才要实体目录 | `LogicalWorkspace` + `ChangeSet` + `GetExecutionRoot` + `UsePageIndex` | 纯改写无需建几万个实体文件，开启二进制页索引连冷重开也仅数毫秒至几十毫秒 |
| 单次同时衍生 2–1,024 份逻辑或实体分支执行同模板任务 | `BeginWorkspaceBatch` | 验证一次通用 `WorkspaceBatchPlan` 并复用到全部受锚点保护的子分支，控制峰值并发 |
| ext4 / NTFS 无 CoW 卷上保存上百个大文件迭代或上万小文件长期草稿 | `CompactWorkspace`（`SmallPackStore` + `ExtentStore`） | 极高空间压缩与大文件仅重分块编辑，随时通过 `Publish` 无损发布回标准 v2 |

---

## 2. 工作区复用（`EnableWorkspaceReuse` / `Refork` / `WarmPool`）

[`WorkspaceReuse.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceReuse.cs) · [`Refork.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Refork.cs) · [`WarmPool.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WarmPool.cs)

```csharp
using var pool = store.EnableWorkspaceReuse("main"); // 默认容量 1，无后台推测补池抢占 I/O
await pool.WarmAsync(1);                              // 可选：提前冷建并采样一次身份基线

using var first = store.Fork("main", workDir);
// 运行任务一（停止写者后）...
first.Destroy();                                      // 同卷改名回收到私有池并按 USN 增量修复至最新分支头

using var second = store.Fork("main", workDir);       // 直接从复用池零新建领出已验干净目录
using var third = second.Refork();                    // 若同路径可连续复用，一步放弃未提交改动并重置为当前分支头
third.Destroy();
Console.WriteLine(pool.Snapshot());
```

- **信任与安全契约**：`EnableWorkspaceReuse` / `Refork` / `WarmPool` **不是安全隔离边界**。调用 `Destroy()` 或 `Refork()` 前必须停止该工作区的所有外部进程并关闭打开的文件句柄。
- **验证机制**：复用前根据冻结游标检查区间 USN V3 日志与文件身份；支持普通编辑、增删及文件/目录移动直接增量修复。若遇到日志断层/回绕、外部链接或超限变更，安全放弃复用并同期回退完整冷重克隆。**闲置复用证明仅存在于进程内存内**，进程异常重启不会收编来历不明的残余池目录。
- **关于 `AutoRefill`**：实践表明对于高频率交付负载，关闭投机性后台补池（`EnableWorkspaceReuse` 默认设置，即通过归还与 `Refork` 闭合周期）的均摊延迟与空间稳定性显著优于后台并发抢占式 `AutoRefill = true`。另手动构造 `WarmPool` 也继续提供按 `AdvanceRatio`（默认 `0.2`）前移与保守 `ReturnForReuse()` 接口。

---

## 3. 并行分批、只读共享依赖、冲突巡检与后端契约

- **受控批处理 `BeginWorkspaceBatch`**（[`WorkspaceBatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceBatch.cs)）：
  - 每次支持最多 `Count <= 1024` 个隔离分支，最大并发度 `MaxParallelism <= 64`；提供 `BranchAsync`、`PlanAsync`、`ForkAsync`、`EditAsync`、`CheckpointAsync`、`ReleaseAsync` 与全自动 `RunAsync`。
  - 默认启用自适应并发宽度（`AdaptiveParallelism = true`），整组锚定源代防止期间被 GC 误删；单个分支异常互不传染。
- **只读共享依赖 `SharedDependencies.ReadOnly`**（[`SharedDependencies.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/SharedDependencies.cs)）：
  - 通过带识别标记的 Windows Junction 将不变依赖目录（例如 `node_modules` 或大型只读资产库）零拷贝映射入多个工作区；`Clone` / `Delete` 均不穿越联接目标。注意 NTFS/ReFS 权限下联接只做防呆不替代只读权限保护，源依赖目录必须保持只读不被工具写入。
- **并发冲突巡检 `ConflictWatch`**（[`ConflictWatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ConflictWatch.cs)）：跨多工作区监听并行编辑路径冲突（Windows 上走 USN 增量监听，日志不可用时显式退回全扫）。
- **后端能力契约 `IWorkspaceBackend`**（[`Backend.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Backend.cs)）：统一抽象 `WorkspaceHandle` 与 `WorkspaceCapability` 能力位，内置 `RefsWorkspaceBackend` 与 `PhysicalCopyWorkspaceBackend`。

---

## 4. `StoreOptions` 调优参数速查表

定义于 [`Model.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Model.cs)：

| 选项 | 默认值 | 用途与权衡 |
| --- | --- | --- |
| `ReadIndexCacheEntries` | `131_072` | 单实例最近一代平坦路径表缓存上限（含文件/目录/链接总数）；`0` 关闭 |
| `UsePageIndex` | `false` | 开启后逻辑查询、稀疏 `ChangeSet`、`Stat`、`OpenRead` 优先使用 `BuildPageIndex` 生成的可丢弃页索引 |
| `CompactEvery` | `32` | 存储增量链长度达到此阈值时自动写入完整基表并清零深度 |
| `RotateAfter` | `8_000` | 单属主在 ReFS 接近引用计数阈值时按此提示轮换物理副本（实际安全兜底以 `Auto` Error 347 回退为准） |
| `MaxCopyWorkers` | `0` *(不限)* | 同一 `SnapshotStore` 实例跨并发 `Apply` 操作的文件复制上限；`0` 表示各自独立调度 |
| `MaxPendingReclaims` / `MaxPendingReclaimBytes` | `16` / `8 GiB` | `DestroyDeferred` 异步回收准入队列计数与逻辑字节门禁 |
| `JournalScanLimit` | `8_000_000` | 每次流式工作区扫描与复用核查的 USN 最大记录上限 |
| `SharedSmallFileEntries` / `ShareWholeFiles` | `0` / `false` | 启用有界 SHA-256 属主去重（对大量重复内容显著省空间；完全唯一树建议保持关闭以维持快速导入流水线） |
| `PersistSmallFileHints` / `SharedSmallFileReadBytes` | `false` / `4 MiB` | 可选持久化小文件去重提示目录及单次 Windows `Apply` 的内存读回上限 |
| `TrustMetadataOnRescan` | `false` | 仅在确信无同大小同时间戳原地写时允许在日志断裂后信任元数据免重算 SHA-256 |
| `ForkReadAheadBytes` | `0` | 冷分叉后同步预读大文件（`>= 8 MiB`）总预算；会增加 `Fork` 耗时，通常保留默认 `0` |
| `CollectTimings` | `false` | 启用 `store.TakeTimings()` 分阶段计时统计 |
