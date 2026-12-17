# 合并、历史追踪与本地备份

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

---

## 1. 无工作区合并、规则解析与 `MergeSession` 冲突解决

- **无目录三方合并 `MergeBranches`**（[`BranchMerge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/BranchMerge.cs)、[`Merge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Merge.cs)）：直接按共同祖先规划并发布（**ours 是目标分支 `destination`**，theirs 是 `source`）；可选传入 `expectedSource` 锚定已审阅的源端提交；无共同祖先或存在多个最佳共同祖先时显式冲突失败。
- **声明式合并规则 `MergeRules`**（[`MergePolicy.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/MergePolicy.cs)）：
  - `MergeRules.Parse` / `TryParse` 按顺序解析 `pattern => strategy`（如 `docs/** => ours`、`**/*.txt => content-merge`、`** => conflict`）；绝不序列化、自动加载或执行外部脚本；`ExportText()` 导出规范规则文本，`MatchWithReceipt(path)` 返回命中的规则序号与策略。
  - 内置流式行合并器 [`TextMerge.Merge`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/TextMerge.cs)（单版本限制 8 MiB / 50,000 行；`MergeRules.AutoText` 预绑文本合并规则；二进制或重叠冲突直接转为冲突而不破坏文件）。
- **交互式、可持久化的冲突裁决会话 `MergeSession`**（[`MergeSession.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/MergeSession.cs)）：

```csharp
var rules = MergeRules.Parse("docs/** => ours\n**/*.txt => content-merge\n** => conflict\n");
var session = MergeSession.Open(store, "feature", "main", expectedMainHead, expectedFeatureHead, rules);
foreach (var conflict in session.Conflicts) Console.WriteLine($"{conflict.RelativePath}: {conflict.Detail}");

session.Resolve("assets/logo.bin", MergeSessionAction.Theirs);
session.ResolveContent("notes/status.txt", "state=ready\n"u8);

using (var fs = File.Create(sessionFile)) session.Save(fs);
using var saved = File.OpenRead(sessionFile);
var resumed = MergeSession.Restore(store, saved);
var result = resumed.Apply(TextMerge.Merge);
```

- 每次 `Resolve` / `ResolveContent` 仅绑定字面路径并立即按目标树规则核对；`Save`/`Restore` 持久化带摘要检验的裁决内容而不含回调委托；`Apply` 仅当所有冲突清空且两端分支头仍在期待位置时原子发布一次（`Unresolve` / `Reset` / `Abandon` 可控撤回）。

---

## 2. 统一补丁、持久化身份与审计元数据

- **`UnifiedPatch`**（[`UnifiedPatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/UnifiedPatch.cs)）：`ExportUnifiedPatch(from, to, ...)` 导出受跟踪可变文本文件的统一补丁（若含超限/非 UTF-8 改动会显式报错而非静默丢弃）；`PreviewUnifiedPatch` 在只读状态下验证头指针并预报文件变更；`ApplyUnifiedPatch` 在严格核对上下文行、行号、BOM 与末尾无换行标记后一次性写入 `ChangeSet`，头过期时返回 `Published == false` 且不隐式变基。
- **持久化 `LogicalId` 与明确重命名**（[`LogicalIdentity.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalIdentity.cs)）：每个由现代写入器触碰的跟踪条目均携带独立于物理 `FileId` 与路径的 `LogicalId` GUID；跨越修改与压缩点仍保持同一 `LogicalId`（复制 `Copy` 生成新身份）。合并规划与历史溯源严格依赖 `LogicalId`，**绝不凭文件 SHA-256 猜测重命名**。
- **审计元数据 `CommitMetadata`**（[`CommitMetadata.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CommitMetadata.cs)）：支持通过 `ChangeSet.Metadata`、`Workspace.Checkpoint(ct, metadata)`、`MergeRules.AuditMetadata` 与批处理选项写入 `Caller`、`Message`、`Origin` 与 `CorrelationId`，并可通过 `GetCommitMetadata`、`GetCommitStatistics`、`GetCommit` 与分页游标 `ListCommits` 回读。

---

## 3. 历史、差异、重命名追踪 Blame 与诊断

- **历史查询、差异与恢复**：`ListGenerations`、`GetFileHistory`、`GetFileContents`、`DiffLogical`、`DiffLogicalDelta`（当两端位于同一存储祖先链且无身份覆盖时，直接折叠双方增量仅检查涉事路径，显著快于全树比对；否则安全回退全量比对）、`DiffFile`、`RestoreFile(branch, expectedHead, path, from)`。
- **重命名追踪 Blame（`GetFileBlame`）**（[`FileHistoryBlame.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FileHistoryBlame.cs)）：
  - 默认 `FileBlameOptions.FollowRenames = false`（仅按相同路径向上追溯），严格保持向后兼容。
  - 开启 `FollowRenames = true` 后，当文件在父代中改路径或随祖先目录整体改名时，依据当前条目的持久 `LogicalId` 精确匹配唯一逻辑父代继续追踪，并在 `BlameLine.OriginPath` 中记录该行最初归属的历史路径。
  - 遇到没有持久 `LogicalId` 的旧格式路径派生条目、父代存在旧格式条目导致无法排除歧义、`HistoryTruncated`、删除后重建同名同内容文件或复制副本时，诚实以 `BlameOrigin.HistoryBoundary` 中止并置 `Complete = false`，绝不猜重命名。
- **维护前诊断**：`ListBranches()`、`ListWorkspaces()`、`GetWorkspaceStatus(root)`、`InspectRetention()`、`InspectRecovery()`（上报 `.building` 残留暂存代、中断队列中的 `reclaims`、以及未完成分叉）、`MeasurePayloads()` 与 `CheckIntegrity()`。

---

## 4. 有界垃圾回收、延迟目录销毁与本地分块备份

- **分代垃圾回收 `CollectGarbage` 与预算预测 `ForecastGarbage`**（[`Retention.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Retention.cs)）：
  - GC 根包含所有分支头、`Pin` 固定的代、以及受保护工作区的 `Base` / `Current`（设置 `KeepClosedWorkspaces = false` 可释放已关闭完整绑定）。
  - 默认保留每个根沿 `LogicalParents` 最短距离内的最近 `KeepLast = 32` 层内容以及 `RetentionWindow` 内的代；过期代保留可读清单结构并在清除数据后打上 `data.reclaimed` 标记（仅当显式设置 `CurrentOnly = true` 时截断历史）。
  - `BudgetBytes`、`MaxDeletes`、`MaxReclaimedBytes`、`TimeBudget` 与 `DeferredRetire` 控制每次扫描后的安全回收步长；操作前先用 `DryRun = true` 或 `ForecastGarbage` + `PlanBatches` 评估收益。
- **可恢复的异步目录释放 `DestroyDeferred`**（[`Reclamation.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Reclamation.cs)）：
  - 先验证根身份并将回收意图落盘，受 `MaxPendingReclaims`（默认 `16`）与 `MaxPendingReclaimBytes`（默认 `8 GiB`）门限保护；在 Windows ReFS 上当日志窗口连续、无策略过滤且受影响条目可控时，直接通过 **USN 增量估算精确逻辑字节** 跳过全树枚举，否则自动安全回退全树扫描。
  - 通过同卷原子改名进入 `reclaims/` 后立即释放调用方目录路径；后台线程池并行清理且跨重启自动续清，或调用 `await store.DrainReclaimsAsync()` 显式等待排空并收回异常详情。
- **增量分块本地备份 `LocalBackup` 与 `ChunkStore`**（[`LocalBackup.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LocalBackup.cs)、[`ChunkStore.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChunkStore.cs)）：
  - 将可达代与清单按 64 KiB–1 MiB 内容分块写入共享 `ChunkStore`（有序 Merkle 根 + 整文件 SHA-256 校验）。
  - `LocalBackupOptions.Strict`（默认）每次全量重读验证全部属主字节；`LocalBackupOptions.Incremental`（`ReuseVerifiedObjects`）对同一恢复路径、摘要、长度、时间戳和属性未变的不可变属主复用前次快照经校验的 Chunk/Merkle 配方（被篡改对象自动计数 `RejectedObjects` 并失败关闭），随后可用 `LocalBackup.Verify` / `Restore`（需同一平台且目标不存在）/ `List` / `Collect` 全周期管理。
