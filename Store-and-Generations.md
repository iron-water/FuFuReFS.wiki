# 2. 分代存储与实体工作区（`FuFuReFS.Store`）

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Store-and-Generations) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

`FuFuReFS.Store` 是建立在 `FuFuReFS` 之上的可选分代存储与工作区管理器。你可以把它理解为一个**不需要 Git 命令行、专门服务本地高并发与自动化任务的轻量版本库内核**——支持分支指针、不可变快照代、安全三方合并，以及在需要时随时分出真实普通文件夹给任意外部程序执行。

---

## 1. Store v2 存储结构与设计原理

### 磁盘布局
初始化一个存储目录（例如 `R:\history`）后，内部由以下私有受管目录构成：

| 子目录 / 文件 | 职责说明 |
| --- | --- |
| `format` | 固定 ASCII 标识：`FuFuReFS.Store/2/Windows` 或 `FuFuReFS.Store/2/Unix`。存储结构与平台相关（文件大小写规则与符号链接形式不同，不能跨系统直接拷贝使用）。 |
| `generations/<id>/` | 每个提交代（`GenerationId` 为 32 位小写无连字符 GUID）的不可变目录。其中 `manifest.bin` 以 6 字节魔数 `FFGEN\x02` + 32 字节校验 SHA-256 + Brotli 压缩 JSON 保存目录结构与文件引用；`files/<relPath>` 存放该代新写入或修改后的只读属主文件（`rotation/` 下按需生成高引用轮换副本）；若数据已被 GC 清理则留有 `data.reclaimed` 标记。 |
| `heads/` | 分支指针文件（如 `main` 指向最新已发布 `GenerationId`），均先写临时文件刷盘后原子替换。 |
| `workspaces/` | 已登记物理工作区的状态文件（`.json` 绑定）与 `.lease` 单写者排他锁。 |
| `pins/` | 显式保留锁（`store.Pin(id)`），防止特定历史代在审核、备份或长时间草稿编辑期间被垃圾回收。 |
| `locks/` | 存储级共享/排他协调锁（如 `gc`、`retire`、`small-owners.bin`、可选 `pages-v1/` 页索引缓存）。 |
| `reclaims/` | `DestroyDeferred()` / GC 延迟回收队列的私有暂存回收区（仅在触发延迟清理时出现）。 |

### 双链代际模型：`StorageParent` vs `LogicalParents`
Store v2 刻意将物理存储与逻辑提交图解耦：
- **`StorageParent` 与 `Depth`**：只管物理增量存储。每次提交把改动写入当前代的 `updates`/`removed`，并将 `Depth` 加 1；当 `Depth` 达到 `StoreOptions.CompactEvery`（默认 `32`）时，自动写一份**全量压缩基表**令 `Depth = 0`，避免读取或回溯时解码几十层甚至数百层增量链。
- **`LogicalParents`**：记录逻辑版本血缘（初始导入 `[]`，普通提交 `[parent]`，三方合并 `[ours, theirs]`）。即使存储增量链在某次检查点触发了压缩点折叠，历史日志、`FindMergeBase` 公共祖先求解以及 `GetFileBlame` 跨合并血缘追溯依然完整准确。

### 路径分类策略（`Policy` & `PolicyVersion`）
在打开 `SnapshotStore` 时可通过 `StoreOptions.Policy` 把仓库内文件分为三类：
- `EntryPolicy.Track` *(默认)*：纳入版本历史差异对比、检查点增量追踪与分支合并。
- `EntryPolicy.SnapshotOnly`（例如 `bin`、`obj`、`target`）：随快照物理存储并在 `Fork` / `Restore` 时还原，但不参与常规 `InspectChanges` / 合并逻辑差异计算，减少构建产物噪音。
- `EntryPolicy.Exclude`（例如 `.git`）：完全不纳入版本库导入与检查点。
> 更改 `Policy` 规则时务必同步修改 `StoreOptions.PolicyVersion`（如 `"v1"` → `"v2"`），使库立即强制刷新过期索引基线而非错用旧策略缓存。

### 从 Store v1 升级到 v2
第一次用新版 `SnapshotStore.Open` 打开同平台旧版 `v1` 存储时，库会在排他存储锁与 `/migrating` 状态文件保护下校验并逐个原子重写为 `FFGEN\x02` 格式（中途断电/取消可由新版再次 `Open` 续迁）。**升级前务必停止所有旧进程并发运行，并保留存储完整备份**；一旦升级开始或完成，旧版二进制程序将拒绝打开该存储。此外，`MergeRules.ContentMerger` 在 v2 起采用流式 `MergeInput -> MergeOutput` 接口。

---

## 2. 初始化与物理工作区生命周期

```csharp
using FuFuReFS;
using FuFuReFS.Store;

var store = SnapshotStore.Open(@"R:\history", new StoreOptions
{
    PolicyVersion = "proj-v1",
    Policy = p => Path.GetFileName(p) switch
    {
        ".git" => EntryPolicy.Exclude,
        "bin" or "obj" or "target" => EntryPolicy.SnapshotOnly,
        _ => EntryPolicy.Track
    }
});

// 1) 从静止基线导入首个分支头
if (!store.TryHead("main", out var mainHead))
    mainHead = store.Initialize("main", @"R:\baseline");

// 2) 分出普通可写工作目录（ReFS 上共享文件簇，与基线互不影响）
using var work = store.Fork("main", @"R:\work-01");
var startHead = work.Base;

// 3) 外部编译器/编辑器/脚本直接修改工作目录中的普通文件
File.WriteAllText(Path.Combine(work.Root, "README.md"), "edited in work-01\n");

// 4) 暂停外部写入后创建本地检查点（不自动推进分支头）
var saved = work.Checkpoint();
store.Pin(saved.Id); // 如需较长时间异步审批或合入，先固定防回收

// 5) 以严格的期望头提交发布（防止悄悄覆盖他人推送的新提交）
var result = store.Publish(work, "main", startHead);
if (!result.Published)
{
    Console.WriteLine($"分支已前进到 {result.Head}，进入三方合并规划...");
    var plan = store.PlanMerge(saved.Id, result.Head, MergeRules.AutoText);
    Console.WriteLine($"冲突数={plan.ConflictCount}, 内容合并数={plan.ContentMergeCount}");
}
```

### `Fork`、`Attach`、`OpenWorkspace` 与所有权差异

| 入口方法 | 目录前提与行为 | `Destroy()` 时的清理范围 |
| --- | --- | --- |
| **`store.Fork(branchOrGen, dir)`** | `dir` 必须尚不存在；库新建受管目录并写入 `Binding(Owned = true)` 与 `.lease` 锁文件 | 整棵递归删除该物理工作区并注销登记（或走 `DestroyDeferred` 异步回收） |
| **`store.Attach(branchOrGen, existingDir)`** | 对外盘**已有文件夹**做快照比对并将它登记为工作区（不覆写、不删改原有文件），写入 `Owned = false` | **绝不删除**原有目录文件，只解除 `workspaces/` 中的绑定记录 |
| **`store.OpenWorkspace(dir)`** | 当之前 `Workspace` 仅调用 `Dispose()` 释放进程内存与 `.lease` 锁时，凭已持久化绑定重新接管恢复工作区与基线 | 保留创建时的 `Owned` 属性不变 |
| **`work.Dispose()` vs `work.Destroy()`** | `Dispose()` **只释放进程内的 `.lease` 租约**，工作目录完整留在盘上等待下次 `OpenWorkspace` 或排障 | 只有确认不需要该工作目录后再调用 `Destroy()` 或 `DestroyDeferred()` |

> **严格路径隔离**：`Store` 根目录、基线源目录、各个受管工作区**三者绝不能互为祖先/子目录**（由内部 `CheckRoot` 强制拦截），路径中亦不允许含符号链接或联接祖先。

---

## 3. 目标身份基线（`ForkBaseline`）与首次增量检查点

早期的克隆工作区在新创建后缺乏对**目标物理目录内每一个新生成文件 `FileId` 及交付 USN 区间**的记录，导致首次 `Checkpoint()` 被迫重新全树扫盘并全量计算 SHA-256。

在现行实现（[`ForkBaseline.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ForkBaseline.cs)）中：
1. 普通 `Fork` / 温池领用 / `ForkDeferred` 在独占建文件句柄写入时直接读出目标 `FileId` 与创建期的卷 USN 窗口；
2. 写入可信 `ForkSeed` 到工作区绑定（`.json`，内含目标根目录 `FileId`、冻结起始 `UsnCursor`（含 `MaximumSize`）与按相对路径顺序排列的目标身份表及校验 SHA-256）；
3. 当首次 `Checkpoint()` 在 Windows ReFS 上运行时，若验证源保持不变且 USN 日志窗口连续（未截断/溢出/改大小），直接**只读取并哈希在工作区内真正被改动过的文件**；目录改名则精准从身份未变的共同父目录局部枚举更新，并自动用 `Fork.ParentIds` 映射好继承父代的文件 ID；
4. 跨进程重启、关闭重开（`OpenWorkspace`）后依然保留增量能力；如果遇到日志文件异常、磁盘被替换或无法保证连续性，立即诚实回退全量校验（会在 `Checkpoint.FallbackReason` 中写明原因）。

---

## 4. 延迟物化分叉（`ForkDeferred`）与中断恢复

当基线极其庞大而任务启动之初只需要立即读写少量配置文件（如先读取 `package.json` 或 `README.md` 解析依赖）时，可选用 `ForkDeferred`：

```csharp
using var view = store.ForkDeferred("main", @"R:\work-deferred", new DeferredForkOptions
{
    InitialPaths = ["README.md", "src/Config"],
    BatchSize = 256
});

// 无需等待整树克隆完即可安全读取已就绪文件或请求特定子树提前插队物化
await view.EnsureMaterializedAsync("src/App");
var appFiles = Directory.GetFiles(Path.Combine(view.Root, "src", "App"));

// 启动任何可能扫盘或跑构建的外部工具前，务必先等待全树落地就绪！
string execRoot = await view.GetExecutionRootAsync();
```

### 关键约束与中断恢复 (`IncompleteForkException`)
1. **骨架与安全检查**：`ForkDeferred` 先同步建好所有目录骨架、全部符号链接/Junction 与 `InitialPaths`（如果热路径或其祖先涉及重解析点链接，会保守退回同步建全树以保安全）。其余普通文件按 `BatchSize`（默认 `256`）在后台依次克隆。
2. **外部进程与移动门槛**：严禁在 `GetExecutionRootAsync()` / `WaitForReadyAsync()` 完成前移动/删除后台还在写入的目录或向外部命令开放。
3. **崩溃恢复**：`ForkDeferred` 开始时持久化写入 `Incomplete = true`。如果全树落地完成前进程崩溃、`Destroy` 中断或取消：
   - 下次 `OpenWorkspace`、`ForgetWorkspace` 或检查点会直接拒绝并抛出 `IncompleteForkException`；
   - 先确认所有旧进程已退出，若想保留已经写出的本地修改，调用 **`store.DetachIncompleteFork(root)`** 解除绑定；
   - 若确定可丢弃全部本地半成品树，调用 **`store.DiscardIncompleteFork(root)`** 删除目录并清绑定。

---

## 5. 检查点、预览、刷新、还原与阶段统计

### `Checkpoint` 的端到端校验流程
1. 调用前暂停工作区内外部文件写入并关闭占用句柄（`CheckpointResult` 返回 `ChangedPaths`、`Incremental`、`JournalRecords`、`HashedFiles`、`ReusedHashes`、`ScannedDirectories` 与 `FallbackReason`）。
2. **`Scan`**：Windows ReFS 日志连续时仅查脏项；跨平台或日志不可用时全量枚举（设置 `StoreOptions.TrustMetadataOnRescan = false` 时默认重新读取哈希，防止漏掉同长度同修改时间的原地覆写）。`>= 8 MiB` 单文件单线程扫描使用 1 槽顺序预读流水线，在并发 `TryPrepare` 路径（源文件扫描 + 克隆回读两路并行）自动关闭内层预读以免线程上下文抖动。
3. **`Save`**：分批并行克隆/写入至 `generations/<id>.building/` 暂存目录，Windows 独占目标句柄全量回读验证 SHA-256 并在同一句柄上 `FileBasicInfo` 置只读 + 恢复时间戳；所有文件核验无误后 `WriteManifest` (`Flush(true)`) → 原子目录改名发布 `generations/<id>/` → 更新工作区指针。任何中断只会留下无分支引用的 `.building` 孤立目录（可通过 `InspectRecovery()` 检查并由 `CollectGarbage()` 清理），**绝不覆盖已有成功检查点或分支头**。

### `InspectChanges` / `RefreshFrom` / `Restore` / `Publish`

| 操作 | 核心语义 |
| --- | --- |
| **`InspectChanges()`** | 非破坏性预览当前工作区相对上次检查点的变化，**绝不推进 USN 游标或版本指针** |
| **`RefreshFrom(targetGen)`** | 先自动保存并 `Pin` 一个保护性检查点，再把目标代与工作区现状合并同步：非冲突文件更新到位，冲突文件保留工作区本地内容并返回 `RefreshReport.Conflicts` 列表供人工/逻辑处理 |
| **`Restore(targetGen)`** | 先自动保存并 `Pin` 保护检查点，随后逐路径恢复目录与文件（遇到无法删去的未跟踪内容阻塞时直接报错中止，不会误删） |
| **`Publish(work, branch, expectedHead, rules?)`** | 在准备阶段与最终分支指针锁内双次核对 `expectedHead`。无规则且头已变化直接返回 `Published = false` 与当前头；传入 `MergeRules` 且两端均有提交时于锁外跑规划与内容合并回调（回调须幂等无副作用），胜出者原子切指针；如出现指针已更新而更新本地绑定失败，关注 `PublishResult.WorkspaceUpdateError` 防重复发布 |

### 可选性能剖面分析 (`CollectTimings` + `TakeTimings()`)
默认关闭以保证零额外统计分配。诊断单实例性能分布时传入 `new StoreOptions { CollectTimings = true }`，操作结束后调用 `store.TakeTimings()` 原子读取并清零各阶段墙钟 `WallTime`、并发线程累积时间 `ParallelWorkerTime`、`HashTime`、`CopyTime`、克隆字节 `ClonedBytes` 与复制字节 `CopiedBytes`。
