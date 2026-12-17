# 4. Merging, History, Blame, GC & Local Backups

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Merge-History-and-Backup) · [Source `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

---

## 1. Branch Merging & Declarative `MergeRules`

[`BranchMerge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/BranchMerge.cs) · [`Merge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Merge.cs) · [`MergePolicy.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/MergePolicy.cs) · [`TextMerge.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/TextMerge.cs)

`store.MergeBranches(source, destination, expectedHead, rules, expectedSource)` merges without creating a working directory (**`Ours` is `destination`, `Theirs` is `source`**). `FindMergeBase` identifies the unique best common ancestor (failing closed if ambiguous or truncated by `CurrentOnly`), distinguishes already-contained, fast-forward, and three-way merges, and lets you pass `expectedSource` to lock a reviewed source tip.

### Declarative Rule DSL (`MergeRules`)
```csharp
var rules = MergeRules.Parse("""
    # First matching rule decides the path
    docs/** => ours
    **/*.txt => content-merge
    assets/** => theirs
    ** => conflict
    """);

var receipt = rules.MatchWithReceipt("docs/api.md");
```
- `MergeRules.Parse` / `TryParse` and `ExportText()` parse/emit purely declarative pattern rules (`ours`, `theirs`, `content-merge`, `conflict`) under strict bounds (`MergeRuleTextOptions`), never storing or executing code.
- **`TextMerge.Merge`** (`MergeRules.AutoText`) provides bounded 3-way line merging (`8 MiB` / `50,000` lines / `32,000,000` diff cells max), failing binary bytes, NUL content, independent mutual additions (`Base == null`), or overlapping edits cleanly to conflicts without corrupting payloads (`TextMerge.Preview` renders marked conflict output).

---

## 2. Resumable Conflict Resolution (`MergeSession`)

[`MergeSession.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/MergeSession.cs)

```csharp
var session = MergeSession.Open(store, "feature", "main", expectedMainHead, expectedFeatureHead, rules);
foreach (var c in session.Conflicts)
    Console.WriteLine($"{c.RelativePath}: {c.Detail}");

session.Resolve("assets/logo.bin", MergeSessionAction.Theirs);
session.ResolveContent("src/Version.txt", "2.0.1\n"u8);

using (var fs = File.Create(sessionStateFile)) session.Save(fs);
using var saved = File.OpenRead(sessionStateFile);
var resumed = MergeSession.Restore(store, saved);
var pub = resumed.Apply(TextMerge.Merge);
```
- Each resolution targets one **literal** path (cannot wildcard or override automatic conflict-free paths).
- `Save` / `LoadState` / `Restore` persist both tips, merge base, rules, and SHA-256-verified resolution bytes (never delegates).
- Every mutation and `Apply` re-checks branch tips and store policies, rejecting publication cleanly if any conflict remains or either tip moved (`Unresolve`, `Reset`, and `Abandon` are all supported).

---

## 3. Unified Patches, Persistent `LogicalId` & Audit `CommitMetadata`

- **`UnifiedPatch`** ([`UnifiedPatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/UnifiedPatch.cs)): `ExportUnifiedPatch(from, to, options)`, `PreviewUnifiedPatch`, and `ApplyUnifiedPatch`. Skips excluded/snapshot-only paths cleanly while rejecting binary/oversized changes explicitly rather than dropping them silently; validates every hunk line, context line, BOM, and no-newline marker strictly at `expectedHead` without fuzzy offset guessing.
- **Persistent identity (`LogicalIdentity`)**: `GetLogicalId(gen, path)` and `TraceIdentity(gen, path, limit)` follow durable `Guid LogicalId` across edits, explicit moves, and storage compactions (`Copy` issues a fresh identity). Neither merges nor blame guess renames by SHA-256 content hashes.
- **Audit metadata (`CommitMetadata`)**: Attach `Caller`, `Message`, `Origin`, and `CorrelationId` (strict character/byte limits) via `ChangeSet.Metadata`, `Workspace.Checkpoint`, `MergeRules.AuditMetadata`, or `WorkspaceBatchOptions`; query with `GetCommitMetadata`, `GetCommit`, `ListCommits`, and on-demand `GetCommitStatistics`.

---

## 4. History, Rename-Aware Blame & Store Diagnostics

### `GetFileBlame` with Optional `FollowRenames`
[`FileHistoryBlame.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FileHistoryBlame.cs)

```csharp
var blame = store.GetFileBlame(head, "docs/moved-guide.md", new FileBlameOptions
{
    FollowRenames = true, // Defaults to false for backward compatibility
    FollowMergedParents = true
});
foreach (var line in blame.Lines)
    Console.WriteLine($"L{line.Line} [{line.Origin}] gen={line.Generation} origin={line.OriginPath}: {line.Text}");
```
Every attributed line carries one explicit `BlameOrigin`:
- `Proven`: Line absent from every readable immediate logical parent.
- `HistoryBoundary`: History was cut (`CurrentOnly`), an ancestor manifest is gone, or (`FollowRenames = true`) attribution encountered a legacy path-derived `LogicalId`, missing legacy proof in a parent, or ambiguous shared identity — stops honestly (`Complete = false`) instead of guessing renames by content hash.
- `Unverified`: An ancestor payload was reclaimed (`data.reclaimed`), binary, or exceeded byte limits.
- `LimitReached` / `DiffLimit`: Bounded by `MaxGenerations` *(default `128`)* or `MaxDiffCells` *(default `32M`)*.

### Fast Delta Diffs & Maintenance Inspection
- **`DiffLogicalDelta(from, to, options)`** ([`DeltaCompare.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/DeltaCompare.cs)): Folds touched delta paths up to a shared `StorageParent` ancestor instead of reloading entire trees (falls back transparently to full `DiffLogical` on disjoint chains or fork identity overlays). `RestoreFile(branch, expectedHead, path, fromGen)` safely restores one file or deletion.
- **Diagnostics** ([`StoreDiagnostics.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/StoreDiagnostics.cs)): `ListBranches`, `ListWorkspaces`, `GetWorkspaceStatus`, `InspectRetention`, `InspectRecovery` (incomplete staging/reclaims/forks), `MeasurePayloads`, and `CheckIntegrity`.

---

## 5. Bounded GC, `DestroyDeferred` & Incremental `LocalBackup`

### Generational Garbage Collection & Forecasts (`Retention.cs`)
Protected roots include all `heads/`, `pins/`, and active workspaces' `Base` & `Current` (`KeepClosedWorkspaces = false` releases cleanly closed bindings). `CollectGarbage` retains at least `KeepLast` *(default `32`)* reachable logical layers and `RetentionWindow`, deleting unreachable payloads and stamping `data.reclaimed` while preserving reachable manifests unless `CurrentOnly = true` explicitly truncates history. Preview changes anytime with `DryRun = true` or `ForecastGarbage` / `PlanBatches`, and bound work via `BudgetBytes`, `MaxDeletes`, `MaxReclaimedBytes`, `TimeBudget`, and `DeferredRetire`.

### Resumable Async Deletion (`DestroyDeferred`, `Reclamation.cs`)
Stops writers first, enforces admission caps (`MaxPendingReclaims = 16`, `MaxPendingReclaimBytes = 8 GiB` defaults) — using USN delta estimation on Windows ReFS when eligible to skip full directory walks, or falling back safely to full enumeration — records durable intent, atomically renames the owned folder into `reclaims/`, frees the caller's path immediately, and sweeps asynchronously in the background (resuming on store reopen or `await store.DrainReclaimsAsync()`).

### Chunked Incremental Local Backups (`LocalBackup` + `ChunkStore`)
```csharp
var snap = store.BackupTo(@"E:\backups\proj", LocalBackupOptions.Incremental);
LocalBackup.Verify(@"E:\backups\proj", snap.SnapshotId);
LocalBackup.Restore(@"E:\backups\proj", snap.SnapshotId, @"R:\restored-store");
```
Uses 64 KiB–1 MiB content-defined chunks (`ChunkStore`) with ordered Merkle roots and full-file SHA-256 verification. `Strict` *(default)* re-reads every object; `LocalBackupOptions.Incremental` (`ReuseVerifiedObjects`) safely reuses verified chunk recipes for unchanged immutable generation owners (rejecting tampered entries cleanly in `RejectedObjects`) and supports `LocalBackup.List` & `LocalBackup.Collect`.
