# 5. 工作区复用、批处理、共享依赖与调优参数

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Reuse-Batches-and-Tuning) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

当工作区进入高并发或高频重复交付场景时，合理搭配复用池、有界批处理、只读依赖 Junction 挂载与 `StoreOptions` 调优参数可以带来数量级级别的吞吐与资源改善。

---

## 1. 四大工作区路线架构决策树

1. **任务是否不需要跑外部进程/命令行，只在当前进程读写搜索或改写少数文件？**
   - 是 → 直接用 **`LogicalWorkspace` + `ChangeSet`**（10k–300k 大树加上 `UsePageIndex = true`），**彻底免掉磁盘文件夹建删成本**。
2. **工作区所在分区是否支持写时复制（如 Windows ReFS）？**
   - **不支持（NTFS / ext4 / 跨卷）且面临长时间多轮大/小文件草稿** → 使用 **`CompactWorkspace`**（`SmallPackStore` + FastCDC `ExtentStore`），只在最终公布结果时写入 v2 分代。
3. **支持 CoW 且必须在磁盘上跑外部工具（编译器/Shell/单测）？**
   - **互不信任、并发多分支、且生命周期较长** → 使用普通 **`Fork` + `DestroyDeferred`**（或先读少数配置启动用 `ForkDeferred`）。
   - **同一可信负载在同路径或同分支上连续运行十几次、几十次短任务** → 启用 **`store.EnableWorkspaceReuse("main")`**，利用 USN 窗口修复取代 10k 文件冷建冷删。

---

## 2. 可信工作区高频复用：`EnableWorkspaceReuse`、`Refork` 与 `WarmPool`

[`WorkspaceReuse.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceReuse.cs) · [`Refork.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Refork.cs) · [`WarmPool.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WarmPool.cs)

```csharp
// 在同分支同卷上启用复用（默认按需维护 1 个闲置目录，不开启后台推测补池以免抢占前台 I/O）
using var pool = store.EnableWorkspaceReuse("main", new WarmPoolOptions
{
    Capacity = 1,
    AutoRefill = false
});

// 可选：正式压测/轮次开始前预建好首份目录（含 ReFS 初始身份采样）
await pool.WarmAsync(1);

using (var first = store.Fork("main", @"R:\slot-1"))
{
    // ...外部工具编辑并运行...
    first.Destroy(); // 归还至私有池并在卷上依据冻结游标以 USN 增量修复至当前分支头
}

// 下一轮直接零建树领出！
using var second = store.Fork("main", @"R:\slot-1");

// 若调用方可以在原地连续使用完全相同的物理路径，用 Refork() 一步清理未提交本地修改并重置到最新头：
using var third = second.Refork();
third.Destroy();

Console.WriteLine(pool.Snapshot()); // 输出 ColdRents / Adopted / Recycled / Reforked / RecycleMisses
```

### 机制与严格边界
1. **安全与隔离红线（极重要）**：复用池**绝不是多租户安全沙箱**！在调用 `Destroy()` 或 `Refork()` 之前，调用方必须确保上一轮的所有子进程已经完全退出且所有打开的文件句柄均已关闭，并且仅将私有工作区与池目录开放给同一可信上下文。
2. **USN 证明与回退规则**（[`RecycleProof.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/RecycleProof.cs)、[`RecyclePatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/RecyclePatch.cs)）：
   - 复用核查读取自交付冻结的 USN 游标起至归还时刻的全部卷变更记录，结合工作区内已记录 `FileId` 定向重算并复原被改、新增、删除或改名移动的路径（连同替换写回哈希二次验证）。
   - 如果发生**日志溢出/截断/重置、存在符号链接或 Junction、包含未处理备选数据流（ADS）、被排除策略覆盖或分支变化过大**，系统安全拒绝复用并立即同步销毁该目录，退回全新的 `Fork`（不隐式降级一致性）。
3. **不跨进程重启留存**：闲置证明仅保留于进程内存。进程结束、`Dispose()` 池句柄或重启时不会把来历不明的遗留目录偷偷收编进新池。重启后请使用持久化工作区绑定 `OpenWorkspace()` 恢复正式工作区。
4. **手动预热池 `WarmPool` 与 `AutoRefill`**：
   - 手动创建 `new WarmPool(store, "main", options)` 支持按 `AdvanceRatio`（默认 `0.2`，即变化条目占新头比例不超过 20%）与 `RepairByteRatio`（默认 `0.05`）原位滚前，并支持 `lease.ReturnForReuse()`。
   - **关于 `AutoRefill = true`**：多轮交错压测表明，在短任务高频率交付时，盲目开启后台 `AutoRefill` 反而常与前台编辑/检验争抢磁盘并发；因此 `EnableWorkspaceReuse` 默认采用零后台推测补池、靠归还与 `Refork` 串联闭环的路线，实测 100 轮连续命中可达 100% 且均摊周期仅冷建的 1/15–1/30。

---

## 3. 多分支批量编排：`BeginWorkspaceBatch`

[`WorkspaceBatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceBatch.cs)

当需要对同一基线一次性派发多个独立分支（如批量跑 8–64 组对照参数、平行修复多个文件或测试一组矩阵）：

```csharp
var batchPlan = new WorkspaceBatchPlan()
    .CreateDirectory("ci")
    .WriteText("ci/mode.txt", "fast\n")
    .EditText("config.json", "\"debug\": false", "\"debug\": true");

using var batch = store.BeginWorkspaceBatch(new WorkspaceBatchOptions
{
    SourceBranch = "main",
    BranchPrefix = "matrix-job",
    Directory = @"R:\batch-runs",
    Count = 8,                    // 上限 MaxItems = 1024
    MaxParallelism = 4,           // 上限 MaxParallelismLimit = 64
    AdaptiveParallelism = true,   // 动态调整轮宽（false 则严格跑满轮宽）
    DeleteBranches = false,       // 退出时是否清理还停留在批次头的临时分支
    Metadata = new CommitMetadata { Caller = "batch-runner" }
}, batchPlan);

var reports = await batch.RunAsync(async (item, ct) =>
{
    // item.Path 即第 i 路独立的普通可写工作区
    await RunJobInDirectoryAsync(item.Path, ct);
});
```

- **一次规划 N 路复用**：验证一次 `WorkspaceBatchPlan` 直接写入各个隔离分支，自动用一个锚点分支固定住基线代直至 `batch.Dispose()`，防期间 GC 回收。
- **阶段门与失败隔离**：除整套串联 `RunAsync` 外，还拆解暴露 `BranchAsync` → `PlanAsync` → `ForkAsync` → `EditAsync` → `CheckpointAsync` → `ReleaseAsync`。单个条目的异常记录在 `WorkspaceBatchItemResult.Error` 而不连坐取消其它兄弟任务；并发推进同一阶段会被显式拒绝而非死锁。

---

## 4. 只读共享依赖（`SharedDependencies`）、冲突巡检与后端扩展

### 只读共享依赖（Windows Junction）
[`SharedDependencies.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/SharedDependencies.cs)

对于大型只读依赖子树（如数百 MB 的 `node_modules` 或预编译二进制缓存），可以通过 `SharedDependencies.ReadOnly` 将共享源直接以带专有标记的重解析点挂载进工作区实现真正的 0 写入零拷贝：
- **`FuFuReFS` / `Store` 不跟随重解析点**：执行 `Clone`、`Checkpoint` 与 `DeleteDirectory` / `Destroy` 时，绝不会误删源依赖目录；
- **安全警告**：Windows Junction 不阻塞通过链接往源目标目录写文件！请结合外部只读策略或保证工具不会原地修改挂载的共享依赖；如果工具必须写入依赖（如在内部安装新包），请使用独立可写克隆而不要共用挂载点。

### 多工作区冲突巡检：`ConflictWatch`
[`ConflictWatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ConflictWatch.cs)

`ConflictWatch` 同进程内按**每个卷共享单一 USN 会话**监听多个并发活跃工作区目录，在 `Poll()` 时汇报哪两个工作区同时碰了同一相对路径或互相包含的子树（如出现 `Journal` 遗失或超预算，通过 `WatchFallback` 通知切回周期性全盘校验绝不漏报；单实例边界 `MaxEntries = 1,000,000`、`MaxBufferedRecords = 100,000`、`MaxRecordsPerPoll = 250,000`）。

### 通用后端抽象：`IWorkspaceBackend`
[`Backend.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Backend.cs)

上层应用应按 `WorkspaceCapability` 能力位编程（而不硬编码依赖具体磁盘类型），内置两大开箱即用实现：
- **`RefsWorkspaceBackend.Open(root, options)`**：提供完整分代工作区、块克隆、增量检测点、原子 CAS 发布与延迟分叉支持；
- **`PhysicalCopyWorkspaceBackend`**：强制以物理复制模式运行同一契约便于隔离校验与测试对照。

---

## 5. `StoreOptions` 全参数深入调优表

定义于 [`Model.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Model.cs)：

| 参数名 | 默认值 | 内部作用 | 实操建议与注意事项 |
| --- | --- | --- | --- |
| **`ReadIndexCacheEntries`** | `131_072` | 缓存本 `SnapshotStore` 实例最近使用的一代平坦路径表条目上限（含目录/文件/链接总数）；`0` 为禁用 | 若仓库超出 `131k` 条目或跨进程冷重开频繁，开启 `UsePageIndex = true` + `BuildPageIndex` 比盲目调大此内存缓存更省内存和冷启动时间 |
| **`UsePageIndex`** | `false` | 开启后逻辑工作区读写点查、`GlobPage` 与稀疏 `ChangeSet` 提交优先查询 `locks/pages-v1/` | 对 `10k–300k` 大库**强烈推荐开启**（记得在发布主要基线头后执行一次 `BuildPageIndex`）；小库或完全只用单次冷 `Fork` 的流程可保留默认 |
| **`CompactEvery`** | `32` | 存储链连续累加多少代后自动落盘一份全量快照并归零深度 | 更小值增加全清单写频率，更大值加长最坏读链时间，默认 `32` 为最佳折中 |
| **`RotateAfter`** | `8_000` | 属主累计参与克隆多少次后自动切出热轮换副本规避 ReFS ~8,175 引用上限 | 仅作为启发式提前分流；真正兜底由 `Auto` 捕捉 Error 347 执行 |
| **`MaxCopyWorkers`** | `0` | 同一 `SnapshotStore` 实例内**跨并发 `Fork`/`Apply` 操作**共享的总复制并发预算；`0` 表示各自受 `CloneOptions.MaxParallelism`（默认 8）支配 | 若单机同时并发启 4 路大库克隆导致 NVMe 队列阻塞，可适当设为 `8`–`12` 限制跨任务抢占 |
| **`SharedSmallFileEntries`** | `0` *(关闭)* | 在本实例启用高重复小文件（`< 4096 B`）按 SHA-256 复用同一不可变属主的能力；`PersistSmallFileHints` 可持久化到 `locks/small-owners.bin`（上限 16 MiB） | **唯一内容树切勿打开**（开启会禁用导入并行流水线并增加二次查重 I/O）；仅对确实存在大量重复小文件（如几十份几乎相同的生成物/依赖模板）开启 |
| **`ShareWholeFiles`** | `false` | 将上述按内容去重查表扩大到所有文件尺寸（含 `ChangeSet` 产出，未指定容量时默认 `65,536` 项） | 同上，按需开启，不改变 GC 根追踪边界 |
| **`SharedSmallFileReadBytes`** | `4 MiB` | Windows 同次 `Apply` 内小文件命中去重时的内存读回共享字节上限（`0` 关闭读复用但仍保留磁盘属主去重） | 适用于同一热小文件在单次克隆中被成百个目标目录项引用的去重场景 |
| **`MaxPendingReclaims` / `MaxPendingReclaimBytes`** | `16` / `8 GiB` | 限制 `DestroyDeferred` 队列同时积压等待后台清扫的目录数与逻辑字节上限 | 防止瞬间释放几十 GiB 时把待删区彻底写爆磁盘可用空间 |
| **`JournalScanLimit`** | `8_000_000` | 单次工作区增量扫描/复用证明允许读取的最多 USN 记录数 | 设小可防卷上其他海量活动造成日志读过慢，但可能增加全扫回退频率 |
| **`ForkReadAheadBytes`** | `0` *(关闭)* | 冷分叉完成后立刻按预算同步预读新建的 `>= 8 MiB` 大文件进入 OS 页缓存 | 仅当确定分叉后紧接着就要读取特定大文件且实测划算时打开；默认关闭避免无端放大 `Fork` 耗时 |
| **`TrustMetadataOnRescan`** | `false` | 丢失 USN 连续性后是否信任 `FileId + 长度 + 修改时间` 免重哈希校验 | 开启后有漏掉同长同修改时间原地覆盖的风险！严格一致性工作流请保持 `false` |
| **`CollectTimings`** | `false` | 是否统计分阶段明细供 `store.TakeTimings()` 读取 | 正常生产关闭，性能排查时在单独调试实例打开 |
