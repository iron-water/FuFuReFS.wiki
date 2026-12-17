# 1. Core Cloning & Incremental Sync (`FuFuReFS`)

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Core-Clone-and-Sync) · [Source `src/FuFuReFS`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS)

`FuFuReFS` is the low-level pure **`.NET 11` (`net11.0`)** foundation assembly with **zero third-party NuGet dependencies**. You can reference it standalone without bringing in `FuFuReFS.Store`. It wraps OS native copy-on-write cloning, parallel file/tree copying and deletion, Windows USN journal incremental directory synchronization, intra-copy hard-link reconstruction, immutable tree manifests, baseline sealing, and whole-file content-addressed storage (`ContentStore`).

---

## 1. Volume Capability Probing (`ReFS.Probe`)

Inspect a path read-only before copying to see whether native block sharing is available and which cluster/block size applies ([`ReFS.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ReFS.cs)):

```csharp
var caps = ReFS.Probe(@"R:\baseline");
Console.WriteLine(
    $"FS={caps.FileSystem}, Vol={caps.VolumeId}, Cluster={caps.ClusterBytes}, " +
    $"BlockClone={caps.SupportsBlockCloning}, DevDrive={caps.IsDevDrive}, Reason={caps.UnavailableReason}");
```

### `VolumeCapabilities` Across Platforms

| Platform | Probing & Caching Strategy | When `SupportsBlockCloning == true` | Copy-on-Write Mechanism |
| --- | --- | --- | --- |
| **Windows ReFS** | Native Win32 volume query; cached immutably by **mounted volume GUID + serial number + flags** so remounts/reformats invalidate immediately | Volume uses ReFS and reports block reference-counting support (ordinary ReFS volumes work — a Dev Drive is **not** required) | Cluster-aligned extent cloning via `FSCTL_DUPLICATE_EXTENTS_TO_FILE` (`Native.CloneRanges`) |
| **Linux** | Queried directly on every call ([`UnixClone.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/UnixClone.cs)) | Mounted filesystem is `btrfs`, `bcachefs`, `OCFS2`, or `XFS` formatted with `reflink=1` | Whole-file `FICLONE` ioctl (files at/above threshold share all blocks) |
| **macOS** | Queried directly on every call | APFS volumes supporting `clonefile` | Whole-file `clonefile` syscall |
| **NTFS / ext4 / XFS (`reflink=0`) / Cross-Volume** | Read-only check sets `SupportsBlockCloning = false` and fills `UnavailableReason` | `false` | Multi-threaded bytewise physical copy |

> **Read-only guarantee**: `ReFS.Probe` never formats, mounts, creates journals, or alters volume settings.

---

## 2. Single-File & Directory Cloning (`CloneMode`)

- Single file: `ReFS.CloneFile(source, destination, CloneOptions? options = null, CancellationToken ct = default)`
- Directory tree: `ReFS.CloneDirectory(source, destination, CloneOptions? options = null, CancellationToken ct = default)`

Both return a `CloneReport` reporting **actual** operations performed (never speculative estimates):
- `Files`, `Directories`, `Links`
- `ClonedBytes` (bytes shared via OS CoW) & `CopiedBytes` (bytes copied physically)
- `ReferenceLimitFallbacks` (files that fell back after hitting Windows Error 347)
- `Rotations`, `RotationBytes`, `SnapshotEntries`, `UsedBlockCloning`, `Timings`

### The Three `CloneMode` Strategies

| Mode | Recommended When | Detailed Behavior |
| --- | --- | --- |
| **`CloneMode.Auto`** *(default)* | Almost all builds, tools, and pipelines | Uses CoW on compatible same-volume paths; transparently falls back to bytewise copy on unsupported volumes, cross-volume operations, sub-cluster files, unaligned tails, or Windows Error 347. Genuine I/O errors (access denied, disk full, locked files) still throw. |
| **`CloneMode.RequireBlockClone`** | Testing or pipelines that must assert real CoW happened | Prohibits silent fallback when native cloning fails or is unsupported (cleaning partial output on failure). On Windows ReFS, 0-byte files, `< cluster` files, and unaligned tails physically cannot share full clusters; on Linux/macOS, files `< max(cluster, SmallFileBytes)` copy physically while larger files must clone as a whole. |
| **`CloneMode.PhysicalCopy`** | Avoiding high reference counts on hot files or running baselines | Skips native cloning completely and performs parallel buffered reads/writes (with preallocation on Windows for large physical copies). |

---

## 3. Complete `CloneOptions` Reference

All fields exposed in [`CloneOptions.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/CloneOptions.cs):

| Option | Default | Effect |
| --- | --- | --- |
| `Mode` | `CloneMode.Auto` | Selects `Auto`, `RequireBlockClone`, or `PhysicalCopy` |
| `SmallFileBytes` | `0` | Files below threshold use the direct physical copy fast path (`max(cluster, SmallFileBytes)` on Linux/macOS; ReFS always copies `< cluster` physically). Raising this trades extra disk writes/space for fewer metadata calls — benchmark on your tree before altering |
| `MaxParallelism` | `min(ProcessorCount, 8)` | Caps concurrent directory walking, hashing, and clone/copy workers (uses adaptive chunk stealing on huge flat directories) |
| `PreserveTimestamps` | `true` | Restores source last-write timestamps (`FileBasicInfo` on the exclusive output handle on Windows). Set `false` for throwaway scratch trees that ignore file mtimes |
| `CopyBufferBytes` | `1_048_576` (`1 MiB`) | Upper bound per-worker pooled buffer size for sequential physical copy |
| `VerifyContents` | `false` | Compares equal-length matching files byte-for-byte during `SyncDirectory` and `ContentStore.Materialize` to catch same-size, same-mtime in-place writes |
| `Include` / `Exclude` | `[]` | Tree-relative filter patterns (`*`, `?`, `**`; `Exclude` overrides `Include`; excluded subtrees are never opened). Valid in `CloneDirectory` / `ContentStore.Materialize`; rejected by whole-tree `SyncDirectory` |
| `Policy` | `null` | Per-path classifier `Func<string, EntryPolicy>` (`Track`, `SnapshotOnly`, `Exclude`) |
| `Links` | `null` | `new LinkMapping(sourceRoot, eventualDestinationRoot)` rewrites internal absolute links directly to the target path when cloning to a staging directory before `Directory.Move` |
| `ManifestSink` | `null` | Stream entries into a `TreeManifest` builder (`new ManifestSink(hashContents: true)`) while cloning |
| `Tracker` / `SyncCompare` / `KnownDestination` | `null` / Default | Configures `SyncDirectory` incremental USN tracking and `SyncCompareMode.FileId` comparisons |
| `CollectTimings` | `false` | Records wall-clock and accumulated worker timings into `report.Timings`; leave `false` on throughput paths |

---

## 4. Paths, Symlinks, Junctions & Relocations

1. **Containment & exclusive ownership**:
   - `CloneDirectory` requires the destination's parent directory to exist, the destination itself **not** to exist, and source/destination not to overlap (even via `\\?\` aliases or symlinks).
   - Keep the source stable and hold exclusive control over the destination during cloning. Partial output created by a failed or cancelled call is cleaned up automatically; an abrupt kill (`SIGKILL`) leaves cleanup to the caller.
2. **Symlinks & Windows junctions** ([`TreeLinks.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/TreeLinks.cs)):
   - FuFuReFS **never traverses** reparse points.
   - **Internal absolute links** rewrite to point inside the destination tree; **internal relative links** remain verbatim; **external targets** continue pointing outside (so external directory junctions still permit access outside the copy).
   - Creating symlinks on Windows may require Developer Mode or `SeCreateSymbolicLinkPrivilege`; Windows junctions do not require elevation.
3. **Moving a cloned tree later**: If you forgot `LinkMapping` during staging and relocated an existing copy via `Directory.Move`, invoke `ReFS.RebaseLinksAfterMove(newRoot, previousRoot)` to retarget internal absolute links in parallel without following targets (in-place update, not transactional).
4. **Visibility during cloning**: Entries become visible on disk as the tree builds. For all-or-nothing atomic appearance, clone into a staging sibling and move into place once done.

---

## 5. Opt-In Hard-Link & Directory Metadata Fidelity (`CloneDirectoryFidelity`)

Plain `CloneDirectory` intentionally isolates every file so editing one copy cannot mutate another. When an application explicitly needs intra-copy hard-link groups or source directory metadata restored, call [`ReFS.CloneDirectoryFidelity`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/Fidelity.cs):

```csharp
var report = ReFS.CloneDirectoryFidelity(source, destination,
    options: new CloneOptions { Mode = CloneMode.Auto },
    fidelity: new FidelityOptions
    {
        HardLinks = FidelityHardLinks.Preserve, // Ignore, Preserve, or Require
        PreserveDirectoryTimestamps = true,
        PreserveDirectoryModes = true           // Unix only
    });

Console.WriteLine($"Groups={report.HardLinkGroups}, Linked={report.HardLinksCreated}, KeptCopies={report.HardLinkCopiesKept}");
```

### Hard-Link Safety Guarantees
- **Strictly scoped to a single call's destination**: Hard links are never created back to the source tree or across separate clone calls.
- **Verified replacement**: Each member link is verified via platform file identity (`FileId`/inode) and swapped safely through an intra-directory temporary name.
- **`Preserve` vs `Require`**: `Preserve` *(default)* retains independent copies if linking is unsupported or source files changed mid-clone, counting fallbacks in `HardLinkCopiesKept`, `HardLinkIdentityFailures`, and `HardLinkUnavailableReason`; `Require` aborts and removes the entire partial copy on any link error.
- **Deepest-first directory metadata**: Directory timestamps/modes are applied bottom-up after copying completes so creating entries inside child folders never overwrites restored parent mtimes.

---

## 6. Partial Clones, Incremental USN Sync & Parallel Delete

### Partial Subtree Materialization (`MaterializeSubtree`)
Clone only core code first (`Include = ["src/**"]`, `Exclude = ["**/bin/**", "**/obj/**"]`), then call `ReFS.MaterializeSubtree(sourceRoot, partialCopy, "assets")` later while keeping `sourceRoot` quiescent. Internal links pointing at not-yet-materialized folders simply dangle until hydrated.

### Incremental Mirroring (`SyncDirectory` + `SyncTracker`)
```csharp
var tracker = new SyncTracker { UseJournalNames = false };
var opt = new CloneOptions { Tracker = tracker, VerifyContents = false };

var first = ReFS.SyncDirectory(source, mirror, opt); // Scans both sides and records FileId/ParentId + USN baseline
var next  = ReFS.SyncDirectory(source, mirror, opt); // Narrows work via ReFS USN V3 records
Console.WriteLine($"Incremental={next.Tracking?.Incremental}, Fallback={next.Tracking?.FallbackReason}");
```

- **`UseJournalNames = true`**: When running with sufficient permissions on Windows, optionally inspects named volume handles to resolve created/renamed/deleted filenames directly; silently falls back without prompting for elevation.
- **Crucial `UsnCursor.MaximumSize` rule** ([`ChangeJournal.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ChangeJournal.cs)): Always persist the **entire `UsnCursor`** including `MaximumSize`. ReFS can reset USN numbering on journal resize **without changing `JournalId`**. Missing or mismatched `MaximumSize`, restarts, `tracker.Reset()`, directory topology mutations, or overflowing batches (`ReadUsnChanges` materializes at most `1,000,000` records per call) fall back safely to a full verified pass.

### Fast Bottom-Up Deletion (`DeleteDirectory`)
`ReFS.DeleteDirectory(path, maxParallelism = 0)` walks levels bottom-up in parallel: Windows uses POSIX delete (`FileDispositionInfoEx` + `IGNORE_READONLY_ATTRIBUTE` where supported); Unix clears read-only attributes where permitted; symlinks and junctions are deleted as links without touching targets.

---

## 7. Manifests, Baseline Sealing, Hot-File Rotation & `ContentStore`

- **`TreeManifest` & `ReFS.CaptureManifest(root, hashContents: true)`**: Captures immutable platform-sorted tree manifests (`Save` / `Load`). `CompareDirectory` / `Compare` skip matching directory hashes and ignore differing physical `FileId`s across separate clones.
- **`SealDirectory` / `UnsealDirectory`**: Saves a reversible inventory outside the source tree and sets regular files `ReadOnly` to guard against accidental writes (not an ACL security wall; does not stop intentional deletes or writes through external hard links).
- **`RotatingCloneSource`**: Windows ReFS limits extent sharing per physical cluster to roughly **8,175** references before raising Error 347. `new RotatingCloneSource(file, stateDir, rotateAfter: 8000)` counts reservations and atomically verifies + rotates a fresh physical replica proactively (while `Auto` acts as the final runtime safety net).
- **`ContentStore` v1 (format `FuFuReFS/1/SHA256`)**: Whole-file SHA-256 deduplicated repository with bounded exclusive locking on `Import`, `Materialize`, `Verify`, and `CollectGarbage`. Call **`OpenTree(id)`** to inspect manifests or stream individual files (`OpenRead(relPath)`) **without materializing the workspace on disk**.
