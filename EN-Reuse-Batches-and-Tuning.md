# 5. Workspace Reuse, Batches, Dependencies & Tuning

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Reuse-Batches-and-Tuning) · [Source `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

---

## 1. Workflow Decision Guide

1. **No external CLI/compiler processes needed (reading, grepping, patching, or light edits in .NET)?**
   - Pick **`LogicalWorkspace` + `ChangeSet`** (plus `UsePageIndex = true` on 10k–300k trees) to skip physical directory creation entirely.
2. **Non-CoW volume (NTFS, ext4, cross-drive) with repeated tiny-file batches or large-file slices?**
   - Pick **`CompactWorkspace`** (`SmallPackStore` + FastCDC `ExtentStore`) and `Publish` cleanly back to Store v2 when ready.
3. **CoW volume + real OS folder needed for external processes?**
   - **Independent parallel runs / untrusted concurrency**: Pick **`Fork` + `DestroyDeferred`** (or `ForkDeferred` to read a few startup paths first).
   - **High-frequency sequential runs over trusted workloads on ReFS**: Pick **`EnableWorkspaceReuse` / `Refork`** to amortize cold cloning down to tens of milliseconds.

---

## 2. Trusted High-Frequency Reuse: `EnableWorkspaceReuse`, `Refork` & `WarmPool`

[`WorkspaceReuse.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceReuse.cs) · [`Refork.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Refork.cs) · [`WarmPool.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WarmPool.cs)

```csharp
using var pool = store.EnableWorkspaceReuse("main", new WarmPoolOptions
{
    Capacity = 1,
    AutoRefill = false
});

await pool.WarmAsync(1); // Optional: pre-create and record initial ReFS file identities

using (var first = store.Fork("main", @"R:\slot-1"))
{
    // Run external build/test task, quiesce writers, close handles...
    first.Destroy(); // Returns directory to private pool and patches only dirty paths via USN
}

using var second = store.Fork("main", @"R:\slot-1"); // Adopted immediately with zero cold clone!
using var third = second.Refork();                   // Same-path handoff back to current branch head
third.Destroy();

Console.WriteLine(pool.Snapshot()); // ColdRents, Adopted, Recycled, Reforked, RecycleMisses
```

- **Strict trust boundary**: Reuse pools are **never security isolation boundaries**. Quiesce all child processes and close every open file handle before calling `Destroy()` or `Refork()`.
- **How USN verification works** ([`RecycleProof.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/RecycleProof.cs), [`RecyclePatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/RecyclePatch.cs)): Verifies the USN V3 interval from fork delivery against recorded `FileId`s and re-hashes/restores touched entries. Journal gaps, resizes, symlinks/junctions, alternate streams, policy exclusions, or oversized deltas fail safely and perform a synchronous discard + fresh clone.
- **No cross-restart pool adoption**: Idle reuse proofs stay purely in-process; process restarts recover registered user workspaces via durable `OpenWorkspace` + `ForkSeed` bindings.
- **Manual `WarmPool` & `AutoRefill`**: Explicit `new WarmPool` supports rolling idle trees forward under `AdvanceRatio` *(default `0.2`)* / `RepairByteRatio` *(default `0.05`)* and `ReturnForReuse()`. For rapid sequential CI/agent loops, disabling speculative background `AutoRefill` (the `EnableWorkspaceReuse` default) avoids foreground I/O contention and yields ~100% hit rates across 100 consecutive cycles.

---

## 3. Parallel Branch Orchestration: `BeginWorkspaceBatch`

[`WorkspaceBatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceBatch.cs)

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
    Count = 8,                  // Up to MaxItems = 1024
    MaxParallelism = 4,         // Up to MaxParallelismLimit = 64
    AdaptiveParallelism = true,
    DeleteBranches = false,
    Metadata = new CommitMetadata { Caller = "batch-runner" }
}, batchPlan);

var reports = await batch.RunAsync(async (item, ct) =>
{
    await RunJobInDirectoryAsync(item.Path, ct);
});
```

- Validates one shared `WorkspaceBatchPlan` once, holds an anchor branch protecting the pinned source generation until `Dispose()`, exposes phased execution (`BranchAsync`, `PlanAsync`, `ForkAsync`, `EditAsync`, `CheckpointAsync`, `ReleaseAsync`, or `RunAsync`), and isolates per-item failures inside `WorkspaceBatchItemResult.Error`.

---

## 4. Shared Dependencies, Conflict Watch & `IWorkspaceBackend`

- **`SharedDependencies.ReadOnly`** ([`SharedDependencies.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/SharedDependencies.cs)): Attaches tagged Windows junctions (e.g., shared `node_modules`) into workspaces with zero file copies. Cloning/deleting never traverses junctions; however, NTFS/ReFS does not block writes *through* a junction to its target, so treat declared dependency targets as strictly immutable or use writable clones when tools mutate dependencies.
- **`ConflictWatch`** ([`ConflictWatch.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ConflictWatch.cs)): Shares one per-volume USN monitor across multiple live workspaces and warns via `Poll()` when parallel sessions edit overlapping paths or subtrees (degrades visibly via `WatchFallback` to periodic rescans if journal limits `MaxEntries = 1_000_000` / `MaxRecordsPerPoll = 250_000` or gaps occur).
- **`IWorkspaceBackend`** ([`Backend.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Backend.cs)): Orchestrates workspaces via `WorkspaceCapability` flags rather than hard-coded filesystem checks, implemented out of the box by `RefsWorkspaceBackend` and `PhysicalCopyWorkspaceBackend`.

---

## 5. Complete `StoreOptions` Tuning Reference

Defined in [`Model.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/Model.cs):

| Option | Default | Effect & Recommended Setting |
| --- | --- | --- |
| `ReadIndexCacheEntries` | `131_072` | Caps entries in the per-instance cached flat namespace (`0` disables). Above 131k or across frequent process restarts, pair with `UsePageIndex = true` + `BuildPageIndex`. |
| `UsePageIndex` | `false` | Enables verified disposable JSON v2 / binary v3 page lookups across `Stat`, `OpenRead`, `LogicalWorkspace` queries, and sparse `ChangeSet` commits. **Recommended `true`** for 10k–300k+ trees. |
| `CompactEvery` | `32` | Writes a full unchained manifest every N delta generations. |
| `RotateAfter` | `8_000` | Proactive replica rotation hint to avoid ReFS ~8,175 ref limit (`Auto` Error 347 fallback backs this up safely). |
| `MaxCopyWorkers` | `0` | Optionally bounds concurrent `Apply` copy tasks across multiple forks on one `SnapshotStore` (`0` leaves per-operation parallelism uncapped). |
| `SharedSmallFileEntries` / `ShareWholeFiles` | `0` / `false` | Bounded SHA-256 payload deduplication (`PersistSmallFileHints` optionally writes `locks/small-owners.bin` up to 16 MiB). **Leave off** for mostly unique trees so parallel initial import stays active; turn on for heavily repeated content. |
| `SharedSmallFileReadBytes` | `4 MiB` | Max verified small-owner bytes held in memory during one Windows `Apply` for fan-out copies. |
| `MaxPendingReclaims` / `MaxPendingReclaimBytes` | `16` / `8 GiB` | Queue caps protecting `DestroyDeferred` admission. |
| `JournalScanLimit` | `8_000_000` | Max USN volume records inspected during one scan/reuse proof window. |
| `ForkReadAheadBytes` | `0` | Optional sequential prefetch budget for `>= 8 MiB` files right after `Fork`; keep `0` unless benchmarks prove value for immediate large sequential reads. |
| `TrustMetadataOnRescan` | `false` | Opt in to trusting `FileId + Length + mtime` when USN continuity is absent; keep `false` for strict integrity. |
| `CollectTimings` | `false` | Enable on diagnostics instances to inspect `store.TakeTimings()`. |
