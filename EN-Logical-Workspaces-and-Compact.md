# 3. Logical Workspaces, Binary Page Indexes & Compact Overlay

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) · [Source `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

When a task only reads files, searches code, edits configs, applies patches, or runs occasional external commands over a huge tree, cloning thousands of untouched files onto disk upfront wastes time and metadata I/O. FuFuReFS provides three tightly integrated mechanisms for fast zero-folder and compact workflows.

---

## 1. Zero-Directory Sessions (`LogicalWorkspace`) & Ordered `ChangeSet`

[`LogicalWorkspace.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalWorkspace.cs) · [`ChangeSet.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangeSet.cs) · [`ChangePayload.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangePayload.cs)

### Opening & Branching Without Disk Directories
- **`store.OpenLogicalWorkspace(branch)`**: Observes an existing branch without creating folders, bindings, or holding GC leases (call `store.Pin(genId)` if you need an old observation protected long-term across collections).
- **`store.CreateLogicalWorkspace(branch, fromGen)`**: Persists a new branch head under `heads/` from any verified generation, reusing the store instance's validated flat base table for rapid sibling branching (`store.DeleteBranch` explicitly deletes branches).
- **Single writer per session**: Call `session.Refresh()` to observe commits published concurrently by another process or sibling session.

### Transactional Batch Edits (`ChangeSet`)

```csharp
var seed = store.Head("main");
using var session = store.CreateLogicalWorkspace("feature-config", seed);
using var changes = session.BeginChanges();

changes.CreateDirectory("config/env");
changes.Write("config/env/prod.json", "{\"port\":8080}\n"u8);
changes.EditText("config/env/prod.json", "8080", "8443");
changes.Copy("config/env/prod.json", "config/env/prod.bak.json");
changes.Move("config/env/prod.bak.json", "config/env/prod.default.json");
changes.RequireUnchanged("package.json"); // Additional guard when calling CommitIfUnchanged()

changes.Metadata = new CommitMetadata { Caller = "ci-bot", Message = "Switch default HTTPS port" };

var published = changes.CommitIfUnchanged();
```

Standalone batching without a session works identically via `store.BeginChanges(branch, expectedHead)`.

#### Supported `ChangeSet` Operations
- **Content edits**:
  - `Write(path, ReadOnlySpan<byte>)`: Copies bytes immediately; writing identical bytes to an unchanged tracked file re-verifies contents without minting a redundant generation.
  - `WriteStream(path, Stream)` / `AppendStream(path, Stream)`: Reads from the current stream position to EOF on queue (leaving caller stream open) using delete-on-close spools until commit/dispose.
  - `ReplaceRange(path, offset, removeLength, replacement)`: Zero-based byte splicing. For `>= 8 MiB` files on Windows ReFS, aligned unchanged spans clone via `FSCTL_DUPLICATE_EXTENTS_TO_FILE`, followed by **3-way parallel full verification** (`Parallel.Invoke(3)`: immutable original digest, recipe digest, full staged handle readback).
  - `EditText(path, oldText, newText, maxBytes = 4 MiB)`: Requires **strict UTF-8** and **exactly one** literal match; `EditAll` replaces all non-overlapping matches; `ReplaceLines(startLine, lineCount, replacement)` acts on 1-based lines **including** terminators (`\n` / `\r\n`).
- **Tree structure edits**: `CreateDirectory`, `Move` (preserves persistent `LogicalId` across moves; requires absent destination), `Copy(from, to, overwrite = false)` (mints new independent `LogicalId`), and `Delete(path, recursive = false)`. Symlinks and untracked/snapshot-only/excluded entries cannot be modified through `ChangeSet`.
- **Commit semantics (`Commit()` vs `CommitIfUnchanged()`)**: Every commit call consumes the batch (even on failure or cancellation). `Commit()` checks strict equality against `ExpectedHead`; `CommitIfUnchanged()` verifies that all touched paths, sources, destinations, affected ancestor directories, affected subtrees, and explicit `RequireUnchanged` dependencies are identical to the baseline when another branch advance raced ahead.
- **Small literal fast path (Windows)**: Pure-memory writes `< SmallHashLimit` write directly via `Native.CreateNewWrite(readBack: true)` + handle SHA-256 readback + single `FileBasicInfo` seal matching `Revisions.CopyAndHash`, eliminating per-file `FlushFileBuffers` spikes during 100-file batch commits.

---

## 2. Unified Working-View Queries & Materializing on Demand

[`LogicalReads.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalReads.cs) · [`WorkspaceQueries.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceQueries.cs)

`LogicalWorkspace` provides unified query methods that run logically before materialization and **switch seamlessly to live disk files** once `GetExecutionRoot(dest)` has created an execution folder (quiesce external writers before live reads):

- Snapshot/logical methods: `Stat`, `ListDirectory`, `Glob`, `Manifest`, `OpenRead`, `VisitFiles`, `FindText` *(literal search, max 100 hits default, skips binary/links/>4 MiB files)*.
- Live-aware unified methods: `CurrentManifest`, `OpenCurrentRead`, `ReadBytes`, `ReadLines`, `ListDirectoryPage`, `GlobPage`, `Grep` *(literal or timed regex, multiline, before/after context, file/byte/page budgets & skipped counters)*, `WriteCurrent`. Keep cursor tokens (`WorkspaceDirectoryCursor`, `WorkspaceGlobCursor`, `WorkspaceGrepCursor`, `WorkspaceLineCursor`) bound to the same query & snapshot.

### Materializing and Releasing the Folder
```csharp
string dir = session.GetExecutionRoot(@"R:\exec-42");
// Run external build/test tools inside dir...

var pub = session.PublishExecution(); // Quiesce writers first; keeps folder open on conflict
if (pub.Published && pub.WorkspaceUpdateError == null)
    session.DiscardExecution();       // Deletes dir (or returns to registered pool) and resumes logical mode
```

Use `session.ReforkExecution()` if `EnableWorkspaceReuse` is registered on that branch to reset the same folder path back to the current branch head in one step, or `session.TakeWorkspace()` to extract a regular standalone `Workspace` handle for manual merges/refreshes.

---

## 3. Disposable Binary `PagedIndex` v3 & Sparse Commits

[`PagedIndex.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/PagedIndex.cs) · [`PagedIndexBinary.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/PagedIndexBinary.cs) · [`ChangePlan.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangePlan.cs)

When reopening `SnapshotStore` across processes or exceeding `ReadIndexCacheEntries` on 10k–300k entry trees, decompressing full manifests for a single point read or sparse edit becomes a bottleneck. Enable `UsePageIndex = true`:

```csharp
var store = SnapshotStore.Open(@"R:\big-repo", new StoreOptions { UsePageIndex = true });
PageIndexReport idx = store.BuildPageIndex(store.Head("main")); // Incrementally shares unchanged leaves along storage chains
Console.WriteLine($"Pages={idx.Pages}, Shared={idx.SharedPages}, Rewritten={idx.RewrittenPages}");
```

- **Compact Binary Format (`BinaryPageFormat = 3` at `>= 1,024` entries; JSON v2 below)**:
  - `<gen>.root` (`FFPG\x03`): manifest chain digests `Proof[]`, sorted inclusive fence bounds (`Fence.Last`), counts, and optional `TreeHash` / `DirsDigest`.
  - `<sha>.leaf` (`FFPL\x03`, max 256 items/page) & `<sha>.dirs` (`FFPD\x03`): prefix-compressed sorted entries matching `TreeManifest.RootHash` bit-for-bit.
  - Shrinks on-disk index size **~3.9× vs JSON** while cutting cold-reopen point reads & sparse commits **33×–106×** on 100k–300k trees.
- **Wired across the entire logical path**: `Stat`, `OpenRead`, `ListDirectory`, `ListDirectoryPage`, `Glob`, `GlobPage`, `ReadBytes`, `ReadLines`, `CreateLogicalWorkspace`, and sparse file `ChangeSet` commits (`ChangePlan` loads only touched leaves lazily).
- **Zero-risk disposable cache**: Lives purely under `locks/pages-v1/`, never pins reclaimed data for GC (`store.DropPageIndexes()` wipes it safely), validates `Proof` chain checksums before trusting any root/leaf, and **transparently falls back to full v2 manifest replay** on any tampered/corrupt/stale page, compaction boundary, or subtree delete/rename.

---

## 4. Compact Overlay: `CompactWorkspace`, `SmallPackStore` & `ExtentStore`

[`CompactWorkspace.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CompactWorkspace.cs) · [`CompactLock.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CompactLock.cs)

On **non-CoW filesystems** (NTFS, `ext4`, cross-volume drives) or multi-round drafts combining dense tiny files and large binaries, open a private durable draft overlay (`FuFuReFS.Compact/1`) anchored to one pinned `basis` generation:

```csharp
store.Pin(basis);
var compact = store.OpenCompactWorkspace("main", basis, @"D:\private-compact-draft");
var draft = compact.Head(); // Lock-free checksummed atomic pointer read with CAS Revision token

draft = compact.CreateDirectory(draft.Revision, "docs");
draft = compact.WriteBatch(draft.Revision, [new("docs/a.md", "hello\n"u8.ToArray())]);
draft = compact.Move(draft.Revision, "docs/a.md", "docs/guide.md");
draft = compact.Copy(draft.Revision, "docs/guide.md", "docs/guide-copy.md");
draft = compact.Delete(draft.Revision, "docs/guide-copy.md");

using (var big = File.OpenRead("asset.bin"))
    draft = compact.Write(draft.Revision, "assets/blob.bin", big);
using (var patch = new MemoryStream(new byte[4096]))
    draft = compact.ReplaceRange(draft.Revision, "assets/blob.bin", 1 << 20, 4096, patch);

using (var dest = File.Create("out.bin"))
    compact.CopyTo("assets/blob.bin", dest);

var pub = compact.Publish(draft.Revision); // Translates draft operations + packs/extents into a single v2 ChangeSet
compact.Collect();                         // Removes only unreferenced packs/extents inside compact's directory
store.Unpin(basis);
```

- **Dual engines**: `SmallPackStore` deduplicates small entries (`<= 64 KiB` default) inside Brotli-compressed packs (only when strictly smaller); `ExtentStore` breaks streamed/spliced files into FastCDC chunks so `ReplaceRange` re-chunks only cut boundaries while checking the whole-file SHA-256.
- **Full tree projection & `CompactLock`**: Projects `Basis + Operations (CreateDirectory/Delete/Move/Copy) + Changes (Pack/Extent)` coherently across `Head()`, `CopyTo()`, `ReplaceRange()`, `Publish()`, and crash recovery. `Head` reads lock-free, `CopyTo` pins committed receipts against concurrent `Collect`, and mutations serialize cleanly by CAS `Revision`.
- **Scope limits**: Tracks regular files and tracked directory tree ops only — **no** symlinks/junctions or OS permission/metadata overlay, never alters authoritative v2 generation files in place, and fails closed if the target branch has moved away from `basis` before `Publish`.
