# 4. 合并、历史追溯、回收与本地备份

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Merge-History-and-Backup) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

本篇覆盖分支自动合并、`MergeRules` 策略 DSL、交互式断点可续冲突会话 `MergeSession`、统一补丁 `UnifiedPatch`、跨重命名追踪的 `GetFileBlame`、有界垃圾回收 / 异步销毁与基于内容分块的增量本地备份。

---

## 1. 无目录分支合并与声明式 `MergeRules`

[`BranchMerge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/BranchMerge.cs) · [`Merge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Merge.cs) · [`MergePolicy.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/MergePolicy.cs) · [`TextMerge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/TextMerge.cs)

`store.MergeBranches(source, destination, expectedHead, rules, expectedSource)` 无需在磁盘建立任何临时文件夹，直接在快照间执行合并并原子推送 `destination`（**在 FuFuReFS 中：`Ours` = 目标分支 `destination`，`Theirs` = 合入源 `source`**）：
- 先计算唯一最佳共同祖先 `FindMergeBase(ours, theirs)`（若存在多个最佳祖先或历史已被 `CurrentOnly` 截断导致无共同祖先，则严密失败不乱猜）；
- 自动识别 **Already-contained**（已是祖先无需写）、**Fast-forward** 与 **Three-way merge**；
- `expectedSource` 可选用来锁定经过代码审阅的具体源端提交，防止在准备发布瞬间他人又往 `source` 追加未审阅提交。

### 声明式规则 DSL：`MergeRules`

```csharp
var rules = MergeRules.Parse("""
    # 第一条匹配即生效
    docs/** => ours
    **/*.txt => content-merge
    assets/** => theirs
    ** => conflict
    """);

string canonical = rules.ExportText();
var receipt = rules.MatchWithReceipt("docs/architecture.md");
Console.WriteLine($"Winning rule #{receipt.RuleIndex}: {receipt.Pattern} => {receipt.Strategy}");
```

- **安全与纯声明性**：`MergeRules.Parse` / `TryParse` 只解析受限策略名（`ours`、`theirs`、`content-merge`、`conflict`）及规则边界（`MergeRuleTextOptions`：默认 `MaxTextBytes = 1 MiB`、`MaxRules = 4096`、`MaxLineLength = 1024`、`MaxPatternLength = 512`）。绝不包含、导入或执行任何脚本或回调；`ExportText()` 严格校验可逆性。
- **文本行合并器 `TextMerge`**：
  - `MergeRules.AutoText` 预配置为 `ContentMerger = TextMerge.Merge` + `"** => content-merge"`。
  - `TextMerge.Merge` 执行有界三方行合并（每份输入上限 `8 MiB` 与 `50,000` 行，Diff 单元格预算 `32,000,000`）。遇二进制字节（NUL / 非法 UTF-8）、重叠修改或双方无共同基准各自新建文件时，一律安全转为冲突绝不破坏文件；调用 `TextMerge.Preview` 可输出含标准 `<<<<<<< ours` / `||||||| base` / `=======` / `>>>>>>> theirs` 冲突标记的预览文本。

---

## 2. 交互式、跨进程可恢复的 `MergeSession`

[`MergeSession.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/MergeSession.cs)

当自动合并产生冲突需要人工、IDE 或 LLM 逐个文件审阅并逐一敲定去留（甚至跨多次重启逐步审完），使用 `MergeSession`：

```csharp
var rules = MergeRules.Parse("**/*.txt => content-merge\n** => conflict\n");
var session = MergeSession.Open(store, "feature", "main", expectedMainHead, expectedFeatureHead, rules);

foreach (var c in session.Conflicts)
    Console.WriteLine($"Conflict at {c.RelativePath}: {c.Detail}");

// 对某个二进制冲突明确选远端，对某个文本冲突传入最终手工裁定内容
session.Resolve("assets/banner.png", MergeSessionAction.Theirs);
session.ResolveContent("src/Version.txt", "2.0.1\n"u8);

// 导出到受保护临时状态文件（可选）：绝不持久化委托代码，内容按 base64 + SHA-256 核对
using (var outStream = File.Create(@"R:\temp\merge-state.json"))
    session.Save(outStream);

// ...在另一进程中恢复后最终发布（仅传纯内容合并回调，已手动裁决的条目无需再合并）...
using var inStream = File.OpenRead(@"R:\temp\merge-state.json");
var resumed = MergeSession.Restore(store, inStream);
var pub = resumed.Apply(TextMerge.Merge);
```

### 裁决保护不变量
- **逐字精确**：`Resolve` / `ResolveContent` 仅绑定一个字面路径，不可充当通配符、不能覆写兄弟路径，也不能篡改已经被 `MergePlanner` 判定为无冲突的自动合并结果；
- **状态可回退**：提供 `Unresolve(path)`、`Reset()` 与不发布直接退出关闭的 `Abandon()`；
- **发布期失败闭合**：每次操作及最终 `Apply()` 都会重验两端 `expectedHead` / `expectedSource` 与仓库状态；仍有未解决冲突、策略改变导致结果不可落树或任意端已被别人先行推进时均立刻拒绝并不改写仓库，先成功发布者胜出 CAS。

---

## 3. 统一补丁（`UnifiedPatch`）、持久化 `LogicalId` 与审计 `CommitMetadata`

### 严格文本补丁：`UnifiedPatch`
[`UnifiedPatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/UnifiedPatch.cs)

```csharp
string patch = store.ExportUnifiedPatch(fromGen, toGen, new UnifiedPatchExportOptions
{
    ContextLines = 3,
    NewLine = UnifiedPatchNewLine.Preserve
});

var preview = store.PreviewUnifiedPatch("main", store.Head("main"), patch);
if (preview.CanApply && preview.HeadMatches)
{
    var applied = store.ApplyUnifiedPatch("main", preview.ExpectedHead, patch);
    Console.WriteLine($"Published={applied.Published}, Head={applied.Head}");
}
```

- **绝对精确核验**：跳过未跟踪或 `SnapshotOnly` 项，但若修改中包含非 UTF-8 二进制文件或超出选项边界，会立即报错而不是静默忽略导出。`ApplyUnifiedPatch` 精确检查每个 hunk 的行号、上下文行、被删行、BOM 及末尾 `\ No newline at end of file` 标记；头指针过期直接返回 `Published = false`，绝不靠模糊位置匹配强行打补丁。

### 持久化 `LogicalId` 与操作审计 `CommitMetadata`
- **`LogicalIdentity.cs`**（[`LogicalIdentity.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalIdentity.cs)）：每个现代写入器触碰过的文件均分配独立持久化的 `Guid LogicalId`：随编辑与存储压缩保留不变，`Move` 改名时完整继承，而 `Copy` 产生全新身份。`GetLogicalId(gen, path)` 与 `TraceIdentity(gen, path, limit)` 沿第一父代只跟踪**确凿记录过的明确改名**——在合并与追踪里**绝不用 SHA-256 哈希相似度猜重命名**（碰见删除/互换/分支同名占据即按规则报冲突而非误合并）。
- **`CommitMetadata.cs`**（[`CommitMetadata.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CommitMetadata.cs)）：可在 `ChangeSet.Metadata`、`Workspace.Checkpoint(ct, metadata)`、`MergeRules.AuditMetadata` 与 `WorkspaceBatchOptions.Metadata` 写入 `Caller`、`Message`、`Origin`、`CorrelationId`（长度受限 `MaxIdentifierBytes = 128` / `MaxMessageBytes = 1024`，控制字符与全空记录拒绝）。随后通过 `GetCommitMetadata`、`GetCommit`、`ListCommits`（按逻辑一父分页游标）与 `GetCommitStatistics` 查询（统计实时从清单计算而不额外写易失效计数）。

---

## 4. 历史查询、跨重命名 `GetFileBlame` 与 Store 诊断

### 重命名追踪 Blame (`FileBlameOptions.FollowRenames`)
[`FileHistoryBlame.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FileHistoryBlame.cs)

```csharp
var blame = store.GetFileBlame(head, "docs/renamed-guide.md", new FileBlameOptions
{
    FollowRenames = true, // 默认 false（兼容旧版仅按同路径回溯）
    FollowMergedParents = true,
    MaxGenerations = 128,
    MaxLines = 20_000,
    MaxBytes = 8 << 20
});

foreach (var line in blame.Lines)
    Console.WriteLine($"L{line.Line}: [{line.Origin}] gen={line.Generation} originPath={line.OriginPath} | {line.Text}");
```

`GetFileBlame` 返回的每一行由 5 种严格证明语义的 `BlameOrigin` 标注出处：
1. **`Proven`**：已证实该行在所有可读直系逻辑父代中均不存在，确认为此代首次引入。
2. **`HistoryBoundary`**：遇到 `CurrentOnly` 历史截断、祖先清单缺失，或启用 `FollowRenames = true` 时遇到**没有持久 `LogicalId` 的旧格式路径派生条目 / 存在多条目共用同一身份的歧义 / 父代旧格式阻断连续性证明**——诚实在此停止并标 `Complete = false`，绝不猜测内容来源。
3. **`Unverified`**：祖先版本载荷已被 GC 回收（`data.reclaimed`）、为非文本二进制或超尺寸字节上限而无法核对。
4. **`LimitReached`**：达到 `MaxGenerations` 遍历深度限制。
5. **`DiffLimit`**：行比对开销触发 `MaxDiffCells` 预算上限。

### 逻辑增量差异 `DiffLogicalDelta` 与运维诊断
- **`DiffLogicalDelta(from, to, options)`**（[`DeltaCompare.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/DeltaCompare.cs)）：只要 `from` 与 `to` 落回同一存储祖先链且无身份覆盖（如分叉首次补丁叠加），即可仅解码双端增量触及的路径集合算出精确差异（比整树全载入 `DiffLogical` 快几个数量级），否则自动安全退回完整比对并汇报于 `Mode` / `Fallback` / `CommonAncestor`；`RestoreFile(branch, expectedHead, path, fromGen)` 精确复原指定单文件或其在目标代的删除状态。
- **健康巡检全集合**（[`StoreDiagnostics.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/StoreDiagnostics.cs)）：
  - `ListBranches()`、`ListWorkspaces()`、`GetWorkspaceStatus(dir)`
  - `InspectRetention()`（评估各代保留原因与可裁剪边界）
  - `InspectRecovery()`（扫描 `.building` 半成品暂存代、异常留存的 `reclaims/` 队列记录、`Incomplete = true` 未完成分叉）
  - `MeasurePayloads()`（区分各代逻辑大小与唯一属主统计，注意 CoW 卷物理块实占需另测分配簇）
  - `CheckIntegrity()`（全库结构、清单校验摘要与活引用载荷盘点验证）

---

## 5. 有界垃圾回收、`DestroyDeferred` 与增量 `LocalBackup`

### 分代 GC 与预测（`Retention.cs`）

```csharp
var forecast = store.ForecastGarbage(new GarbageCollectionOptions { BudgetBytes = 500L << 20 });
Console.WriteLine($"可释放={forecast.ReclaimableBytes}, 仍超出预算={forecast.ShortfallBytes}");

var gc = store.CollectGarbage(new GarbageCollectionOptions
{
    KeepLast = 32,                  // 每个受保护根默认保留最近 32 层逻辑祖先的可还原内容
    RetentionWindow = TimeSpan.Zero,
    BudgetBytes = 500L << 20,       // >0 仅在总逻辑字节超预算时启动回收
    MaxDeletes = 2_000,             // 单次步长控制
    MaxReclaimedBytes = 1L << 30,
    TimeBudget = TimeSpan.FromSeconds(5),
    DeferredRetire = true,          // 大目录交给异步队列释放
    DryRun = false
});
```

- **不可丢失保护根**：所有分支头 `heads/`、`pins/` 以及所有受保护工作区的 `Base` 和 `Current`（传 `KeepClosedWorkspaces = false` 可释放已安全关闭的完整绑定，未完成分叉直到显式解除才放行）。
- **只清字节保留清单历史（除非显式截断）**：超出保留层数/窗口的历史代首先清理其专属无引用属主文件并在其代目录落盘 `data.reclaimed`，其历史清单结构仍然可读以支撑逻辑 Diff；只有明确传入 `CurrentOnly = true` 时才会改写各根为全量独立清单并丢弃老历史（同时标 `HistoryTruncated = true`）。
- **注意边界**：已经写入 `data.reclaimed` 并被删除字节的老代，即使后续调大 `KeepLast` 也不会“复活”数据。

### 异步延迟销毁目录 `DestroyDeferred`（`Reclamation.cs`）
- 调用 `workspace.DestroyDeferred()`（确保全部写者与句柄已关闭）：
  1. 校验队列限额：`MaxPendingReclaims`（默认 `16` 项）与 `MaxPendingReclaimBytes`（默认 `8 GiB`）。
  2. **USN 免全扫估算加速**（Windows ReFS）：若工作区具有稳定基线、未启用 `Policy` 过滤、零链路且窗口内无结构变化或超 256 个脏目录，直接利用增量记录叠加基线索引算清实际物理目录逻辑总字节，省去全树扫描枚举时间（通常下降 13%–46%）；其余一切情况安全退回完整 `DirectoryIdentities.Visit`。
  3. 写入持久化意图记录并原子将工作区**同卷改名**迁入私有 `reclaims/` 目录后**立即解除绑定并返回释放原路径**（`ReclaimReceipt.Queued == true`）。
  4. 后台线程池安全核对身份并清理 `reclaims/`；进程重启打开 Store 时自动续清，调用 `await store.DrainReclaimsAsync()` 可等待全面排空（注意取消等待不会杀死已经安全的后台清理，而是交由下一次生命周期续完）。

### 去重与增量校验本地备份：`LocalBackup` + `ChunkStore`

```csharp
// 严格模式（默认）：完整读取并重新切片核验所有在役元数据与属主
var fullSnap = store.BackupTo(@"E:\backups\proj");

// 增量模式：对之前同路径同摘要同长度时间戳的不可变属主安全复用已验配方（防篡改复查仍执行）
var incSnap = store.BackupTo(@"E:\backups\proj", LocalBackupOptions.Incremental);
Console.WriteLine($"Reused={incSnap.ReusedObjects}, Read={incSnap.ReadObjects}, Rejected={incSnap.RejectedObjects}");

LocalBackup.Verify(@"E:\backups\proj", incSnap.SnapshotId);
LocalBackup.Restore(@"E:\backups\proj", incSnap.SnapshotId, @"R:\restored-store");
```

- **机制**：所有元数据和载荷按 **64 KiB – 1 MiB** 变长内容切块存入私有 `objects/`（[`ChunkStore.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChunkStore.cs)），以有序 Merkle 树根 + 全文件 SHA-256 校验；清单 `snapshots/<id>.json` 由原子改名生效；仅备份仓库受控数据及清单（故意不导出私有工作区绑定目录路径以免恢复时制造无效或越权锁定）。恢复目标必须是不存在的新空路径且同操作系统。支持 `LocalBackup.List` 与 `LocalBackup.Collect(root, keepSnapshotIds)`。
