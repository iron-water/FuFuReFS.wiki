# 分代存储与实体工作区（`FuFuReFS.Store`）

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

`FuFuReFS.Store` 在 `FuFuReFS` 之上构建多分支、内容寻址、事务原子发布的分代存储。如仅需不落盘目录的纯内存/句柄读写编辑，请同时参阅 [逻辑工作区、页索引与紧凑覆盖](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact)。

---

## 1. 格式与模型（Store v2）

- **磁盘格式标记**：`FuFuReFS.Store/2/Windows` 或 `FuFuReFS.Store/2/Unix`。目录包括 `generations/`、`heads/`、`workspaces/`、`pins/`、`locks/` 与按需建立的 `reclaims/`。
- **清单格式**：每个 `generations/<id>/manifest.bin` 由 6 字节魔数 `FFGEN\x02` + 32 字节校验摘要 + Brotli 压缩 JSON 构成，发布后只读且全链验证。
- **双父关系模型**（[`Model.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Model.cs)）：
  - `StorageParent` + `Depth` 管理存储增量链，每达到 `StoreOptions.CompactEvery`（默认 `32`）自动写一份完整基表使深度归零。
  - `LogicalParents` 记录逻辑提交历史（普通提交 1 个父代、合并提交 2 个父代、初始导入 0 个父代），跨越存储压缩点后历史图与 Blame 依然完整。
- **路径策略（`Policy` & `PolicyVersion`）**：通过 `EntryPolicy.Track`、`SnapshotOnly`（随快照恢复但不参与普通变化差异）和 `Exclude`（完全不导入）按路径分类；修改策略逻辑时务必递增 `PolicyVersion` 以强制重新校验索引。
- **v1 → v2 升级**：用新版 `SnapshotStore.Open` 首次打开同平台 v1 存储时会加锁校验并在 `/migrating` 标记保护下就地升级为 v2；升级前请停用旧进程并留存备份（旧版程序拒绝打开迁移中与已升级的库）。

---

## 2. 初始化、实体分叉与延迟物化

```csharp
using FuFuReFS;
using FuFuReFS.Store;

var store = SnapshotStore.Open(@"R:\history", new StoreOptions
{
    PolicyVersion = "project-v1",
    Policy = p => Path.GetFileName(p) switch
    {
        ".git" => EntryPolicy.Exclude,
        "bin" or "obj" => EntryPolicy.SnapshotOnly,
        _ => EntryPolicy.Track
    }
});

if (!store.TryHead("main", out _)) store.Initialize("main", @"R:\baseline");

using var work = store.Fork("main", @"R:\work-01");
var expectedHead = work.Base;
File.WriteAllText(Path.Combine(work.Root, "note.txt"), "hello");
var saved = work.Checkpoint();
var pub = store.Publish(work, "main", expectedHead);
```

- **路径隔离红线**：`Store` 根目录、初始导入源、任意受管工作区**三者必须互不包含**（`CheckRoot` 拒绝交叉或重解析点祖先）。
- **`Fork` vs `Attach` vs `OpenWorkspace`**：
  - `Fork` 从分支头或特定历史 `GenerationId` 克隆独立普通目录并登记受管 `Binding`，`.lease` 文件锁保证同目录单写者独占。
  - `Attach` 直接登记已存在的工作目录而不覆盖文件；`Destroy` 对 `Attach` 目录仅解除绑定而不删用户原有文件，对 `Fork` 目录则整棵删除（或走 `DestroyDeferred`）。
  - `OpenWorkspace` 按已持久化的绑定恢复关闭后保留在原路径的工作区。
- **`ForkDeferred` 延迟物化**（[`DeferredFork.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/DeferredFork.cs)）：
  - 先同步构建完整目录骨架、所有链接及 `InitialPaths` 热路径，其余普通文件由后台线程按 `BatchSize`（默认 `256`）补齐；可调用 `EnsureMaterializedAsync(relPath)` 提前插队获取子目录或文件。
  - 交给外部进程（如编译器/测试命令）前**必须**先等待 `await view.GetExecutionRootAsync()` 或 `WaitForReadyAsync()`。
  - 若 `ForkDeferred` 中途崩溃导致工作区处于未完成状态（`Incomplete = true`），重开将被拒绝；先停止写入后调用 `DetachIncompleteFork` 保留现场并解除绑定，或确认放弃修改时调用 `DiscardIncompleteFork`。

---

## 3. 检查点、目标身份基线与校验契约

- **分叉即建立可信身份**（[`ForkBaseline.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ForkBaseline.cs)）：在 ReFS 上，普通 `Fork` 会在独占句柄建文件的同时获取目标 `FileId` 与创建期间的 USN 窗口并校验写入绑定 `ForkSeed`，使**首次 `Checkpoint()` 即可命中 USN 增量检查点**，无需全树重哈希（目录重命名则按稳定父目录精确复核改动子树与新旧路径）。
- **无可靠日志与静态对比**：跨进程重开、日志断开或非 ReFS 卷上默认执行内容校验以防止漏掉同长度同 mtime 的原地改写；仅当你确信不会出现同时间戳同长写时才可显式设置 `StoreOptions.TrustMetadataOnRescan = true`。
- **暂存与原子发布边界**（[`Capture.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Capture.cs)、[`Revisions.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Revisions.cs)）：
  - 检查点期间调用方应暂停该目录写入；`Checkpoint` 先扫描并分批并行计算 SHA-256，再暂存到 `.building`（Windows 上用独占目标句柄回读验证全部字节并同句柄 `FileBasicInfo` 置只读 + 时间戳），`WriteManifest` 落盘 `Flush(true)` 后原子改名发布代目录，最后更新工作区绑定指针。
  - 对 8 MiB 以上单文件启用双路径并发或有界单槽顺序预读流水线，严格履行源/目标完整 SHA-256 验证。
  - `InspectChanges()` 只预览改动而不推进游标与基线；`RefreshFrom(gen)` 与 `Restore(gen)` 在修改本地文件前均会自动保存并 `Pin` 一个保护性检查点；冲突时 `RefreshFrom` 保留本地改动，`Restore` 严格拒绝未跟踪阻挡目录删除。

---

## 4. 并发发布与阶段统计（`CollectTimings`）

- `Publish(work, branch, expectedHead, rules?)` 严格核对期望分支头（CAS）：
  - 过期且未传合并规则时返回 `Published = false` 与当前看到的 `Head`，绝不静默重定基。
  - `Work.Base` 与分支头不一致时传入 `MergeRules` 可触发三方合并（规划、内容合并回调与暂存均在分支锁之外运行，仅最终原子切指针时加锁）。若指针已更新而工作区登记更新失败，检查 `PublishResult.WorkspaceUpdateError` 避免重复发布。
- **阶段剖析（`StoreOptions.CollectTimings`）**：默认关闭。打开后 `store.TakeTimings()` 原子读取并清零各阶段墙钟耗时、`ParallelWorkerTime`、`HashTime`、`CopyTime` 与块克隆/物理复制字节统计（见 [`StoreTimings.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/StoreTimings.cs)）。
