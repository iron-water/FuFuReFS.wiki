# 2. Generational Store & Physical Workspaces (`FuFuReFS.Store`)

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Store-and-Generations) · [Source `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

`FuFuReFS.Store` builds an optional, self-contained generational versioning and workspace engine directly on top of `FuFuReFS` — delivering branches, immutable checkpoints, compare-and-swap publishing, three-way merging, and ordinary writable directories without shelling out to `git` or requiring a daemon.

---

## 1. Store v2 Layout & Core Concepts

### On-Disk Structure (`SnapshotStore`)
Opening a store directory (e.g., `R:\history`) manages the following layout cleanly inside a private folder:

| Entry | Purpose |
| --- | --- |
| `format` | Fixed platform marker: `FuFuReFS.Store/2/Windows` or `FuFuReFS.Store/2/Unix`. Manifests preserve OS-specific path case sensitivity and link semantics and are not portable across OS families. |
| `generations/<id>/` | Content of one immutable `GenerationId` (32-char lowercase hex). `manifest.bin` starts with the 6-byte magic `FFGEN\x02` + 32-byte SHA-256 checksum + Brotli-compressed JSON. `files/<relPath>` holds read-only payload owners created or modified in this generation (`rotation/` holds excess-ref replicas); pruned generations carry `data.reclaimed`. |
| `heads/` | Atomically updated branch pointers naming the latest published `GenerationId`. |
| `workspaces/` | Persisted `.json` bindings and single-writer `.lease` locks for attached or forked working folders. |
| `pins/` | Explicit retention locks (`store.Pin(id)`) protecting generations across reviews, backups, or long-lived edits. |
| `locks/` | Shared/exclusive store coordination locks (`gc`, `retire`, optional `small-owners.bin`, optional disposable `pages-v1/` indexes). |
| `reclaims/` | Private quarantine area created on demand for resilient asynchronous directory deletion (`DestroyDeferred`). |

### Dual Parent Chains: `StorageParent` vs `LogicalParents`
- **`StorageParent` & `Depth`**: Controls on-disk delta compaction. When `Depth` reaches `StoreOptions.CompactEvery` *(default `32`)*, `SnapshotStore` writes a full unchained manifest so reads never replay unbounded deltas.
- **`LogicalParents`**: Records the logical commit DAG (`[]` on `Initialize`, `[parent]` on edits, `[ours, theirs]` on merges). History walks, `FindMergeBase`, `TraceIdentity`, and `GetFileBlame` remain intact seamlessly across storage compactions.

### Path Policies (`Policy` & `PolicyVersion`)
- `EntryPolicy.Track` *(default)*: Versioned, diffed, incrementally checkpointed, and merged.
- `EntryPolicy.SnapshotOnly` *(e.g. `bin`, `obj`, `target`)*: Stored and restored with snapshots, but omitted from ordinary change diffs and three-way merge noise.
- `EntryPolicy.Exclude` *(e.g. `.git`)*: Ignored completely on import and checkpoints.
> Always bump `StoreOptions.PolicyVersion` whenever your `Policy` function changes so stale indexes are invalidated reliably.

### Upgrading Store v1 → v2
Opening a same-platform Store v1 directory with current `SnapshotStore.Open` upgrades it **in place** under exclusive locking and a resumable `/migrating` state marker. Stop all older processes and keep a backup before upgrading; older builds reject migrating/v2 stores. `MergeRules.ContentMerger` uses streaming `MergeInput -> MergeOutput`.

---

## 2. Physical Workspaces: `Fork`, `Attach`, `OpenWorkspace`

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

if (!store.TryHead("main", out _))
    store.Initialize("main", @"R:\baseline");

using var work = store.Fork("main", @"R:\work-01");
var baseHead = work.Base;

File.WriteAllText(Path.Combine(work.Root, "README.md"), "updated from work-01\n");

var saved = work.Checkpoint();
store.Pin(saved.Id);

var pub = store.Publish(work, "main", baseHead);
if (!pub.Published)
{
    var plan = store.PlanMerge(saved.Id, pub.Head, MergeRules.AutoText);
    Console.WriteLine($"Conflicts={plan.ConflictCount}, AutoContentMerges={plan.ContentMergeCount}");
}
```

| Method | Directory Setup | Behavior on `Destroy()` / `Dispose()` |
| --- | --- | --- |
| **`store.Fork(branchOrGen, dir)`** | `dir` must not exist; clones tree and persists `Binding(Owned = true)` + `.lease` | `Destroy()` deletes the workspace tree completely (or queues `DestroyDeferred`); `Dispose()` only releases the `.lease` |
| **`store.Attach(branchOrGen, existingDir)`** | Snapshots an existing user directory in place without overwriting files (`Owned = false`) | `Destroy()` **only unregisters the binding** and leaves user files untouched |
| **`store.OpenWorkspace(dir)`** | Reopens an existing registered workspace across process restarts | Preserves `Owned`, `Base`, `Current`, and fork identity seed |

> **Disjoint paths enforced**: `CheckRoot` strictly refuses overlapping store roots, baseline sources, workspaces, and symlink/junction ancestor paths.

---

## 3. First-Commit Incremental Baseline (`ForkBaseline`)

Historically, cloning a fresh workspace left no record of the created destination `FileId`s or delivery USN cursor, forcing the very first `Checkpoint()` to re-hash the entire tree.

Now [`ForkBaseline.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ForkBaseline.cs) records target file IDs directly off exclusive create handles during cloning, validates the delivery USN interval on ReFS, and writes an integrity-hashed `ForkSeed` into the workspace binding:
- Even on the **first `Checkpoint()` after `Fork`**, only dirty files or renamed subtrees are hashed on ReFS;
- Renamed directories re-enumerate just their stable parent and map prior file identities through `Fork.ParentIds`;
- Reopening via `OpenWorkspace` preserves incremental checkpoints cleanly; any journal discontinuity or root mismatch fails safe back to a verified full scan (recorded in `Checkpoint.FallbackReason`).

---

## 4. Partial Background Materialization (`ForkDeferred`) & Recovery

When launching tools over giant trees that only touch a few startup files immediately before full execution:

```csharp
using var view = store.ForkDeferred("main", @"R:\work-deferred", new DeferredForkOptions
{
    InitialPaths = ["README.md", "src/Bootstrap"],
    BatchSize = 256
});

// Hydrate an extra subtree ahead of the background queue if needed
await view.EnsureMaterializedAsync("src/App");
var bootstrap = File.ReadAllText(Path.Combine(view.Root, "README.md"));

// ALWAYS wait for full completion before running compilers, test runners, or whole-tree moves!
string execRoot = await view.GetExecutionRootAsync();
```

- **Conservative symlink safety**: Directories, links, and `InitialPaths` are created synchronously. If any hot path passes through or includes a link, `ForkDeferred` safely completes the full clone upfront.
- **Interrupted forks (`IncompleteForkException`)**: `ForkDeferred` records `Incomplete = true` until background filling finishes. If interrupted by cancellation or process crash, reopening refuses checkpoints (`IncompleteForkException`). Stop active writers first, then call **`store.DetachIncompleteFork(root)`** to keep local edits while clearing the binding, or **`store.DiscardIncompleteFork(root)`** to wipe the partial directory and binding cleanly.

---

## 5. Checkpoints, Previews, Refreshes, Restores & Timings

1. **Before `Checkpoint()` / `RefreshFrom()` / `Restore()`**: Quiesce external tools writing to the workspace folder and close open file handles.
2. **Staged atomic `Checkpoint()` pipeline**:
   - `Scan` checks dirty files via USN on ReFS (or full verified rescan cross-platform; `>= 8 MiB` single-threaded hashes use a 1-slot sequential read-ahead pipeline, automatically disabled inside concurrent `TryPrepare` paths to avoid thread thrash).
   - `Save` stages modified files into `generations/<id>.building/`, verifies full bytes back over exclusive handles on Windows, seals `ReadOnly` + timestamp via `FileBasicInfo`, flushes `manifest.bin`, atomically renames the generation directory, and finally advances the binding. An abrupt crash leaves no corrupt heads (`.building` remnants are flagged by `InspectRecovery()` and cleaned by `CollectGarbage()`).
3. **`InspectChanges` / `RefreshFrom` / `Restore` / `Publish`**:
   - `InspectChanges()` previews uncommitted workspace edits without advancing cursors or creating generations.
   - `RefreshFrom(gen)` and `Restore(gen)` automatically create & `Pin` a protective checkpoint first (`RestoreResult.Protective`). `RefreshFrom` keeps conflicting local edits untouched alongside `RefreshReport.Conflicts`; `Restore` fails safely if blocked by untracked files.
   - `Publish(work, branch, expectedHead, rules?)` verifies `expectedHead` twice (before planning and inside the final branch lock); merges run outside the branch lock so content callbacks should remain side-effect free and retry-safe. Check `PublishResult.WorkspaceUpdateError` if pointer advancement succeeded while local workspace registration failed.
4. **Per-phase timing (`CollectTimings = true` -> `store.TakeTimings()`)**: Aggregates wall-clock time, parallel worker time, hashing time, copy time, cloned bytes, and copied bytes per phase per store instance cleanly on diagnostics runs.
