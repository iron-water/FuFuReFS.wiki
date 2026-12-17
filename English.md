# FuFuReFS Wiki (English Hub)

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [Repository](https://github.com/iron-water/FuFuReFS) · [README](https://github.com/iron-water/FuFuReFS/blob/main/README.md) · [MIT License](https://github.com/iron-water/FuFuReFS/blob/main/LICENSE)

**FuFuReFS** is a pure **`.NET 11` (`net11.0`)**, zero-dependency filesystem copy-on-write cloning, incremental synchronization, and optional generational workspace library.

- **`FuFuReFS`** (`src/FuFuReFS`): Low-level primitives — `ReFS.Probe`, `CloneFile`, `CloneDirectory`, `CloneDirectoryFidelity`, `SyncDirectory` (with Windows USN V3 `SyncTracker`), `MaterializeSubtree`, parallel `DeleteDirectory`, `RebaseLinksAfterMove`, `SealDirectory`, `TreeManifest`, `RotatingCloneSource`, and whole-file deduplicating `ContentStore`.
- **`FuFuReFS.Store`** (`src/FuFuReFS.Store`, `0.2.0`): Optional generational versioning in format `FuFuReFS.Store/2/{Windows|Unix}` (`FFGEN\x02`), physical `Fork` / `ForkDeferred` / `Attach` workspaces, zero-directory `LogicalWorkspace` + ordered `ChangeSet`, disposable binary `PagedIndex` v3 (`FFPG\x03`/`FFPL\x03`/`FFPD\x03`) with sparse commits, Pack/FastCDC `CompactWorkspace` drafts (including `CreateDirectory`, `Delete`, `Move`, `Copy`), declarative `MergeRules` + interactive resumable `MergeSession` + `UnifiedPatch`, persistent `LogicalId` + rename-aware `GetFileBlame`, diagnostics, bounded GC + `DestroyDeferred`, workspace reuse (`EnableWorkspaceReuse` / `Refork` / `WarmPool`), `BeginWorkspaceBatch`, and chunked `LocalBackup`.

---

## Topic Pages (Detailed Reference)

| Page (Chinese with C# API symbols) | Covers |
| --- | --- |
| [Core-Clone-and-Sync](https://github.com/iron-water/FuFuReFS/wiki/Core-Clone-and-Sync) | Volume probing, ReFS / Linux `FICLONE` / macOS `clonefile` / physical fallback, link mapping, hard-link fidelity, USN cursors (`MaximumSize`), `ContentStore` |
| [Store-and-Generations](https://github.com/iron-water/FuFuReFS/wiki/Store-and-Generations) | Store v2 layout & v1 in-place upgrade, `StorageParent` vs `LogicalParents`, `Fork` + `ForkSeed`, `ForkDeferred`, `Checkpoint`, `RefreshFrom`, `Restore`, `TakeTimings` |
| [Logical-Workspaces-and-Compact](https://github.com/iron-water/FuFuReFS/wiki/Logical-Workspaces-and-Compact) | `LogicalWorkspace`, `ChangeSet` operations, unified live/logical queries, `PagedIndex` binary v3 & sparse commits, `CompactWorkspace` (`SmallPackStore` + `ExtentStore` + structural ops) |
| [Merge-History-and-Backup](https://github.com/iron-water/FuFuReFS/wiki/Merge-History-and-Backup) | `MergeBranches`, `MergeRules`, `MergeSession`, `TextMerge`, `UnifiedPatch`, `CommitMetadata`, `LogicalId`, `GetFileBlame(FollowRenames)`, `DiffLogicalDelta`, GC, `DestroyDeferred`, `LocalBackup` |
| [Reuse-Batches-and-Tuning](https://github.com/iron-water/FuFuReFS/wiki/Reuse-Batches-and-Tuning) | Choosing cold fork vs reuse vs logical vs compact, `EnableWorkspaceReuse`/`Refork`/`WarmPool`, `BeginWorkspaceBatch`, `SharedDependencies`, `ConflictWatch`, `IWorkspaceBackend`, `StoreOptions` |
| [Platform-Limits-and-Benchmarks](https://github.com/iron-water/FuFuReFS/wiki/Platform-Limits-and-Benchmarks) | Windows ReFS ~8,175 ref limit (Error 347), USN V3 vs V4, Linux (`btrfs`/`xfs`/`ext4`) & macOS semantics, correctness boundaries, benchmark harnesses (`LayerPair`, `WorkspaceReuse`, `Scale`) |
| [Build-and-Test](https://github.com/iron-water/FuFuReFS/wiki/Build-and-Test) | `.NET 11` SDK & `global.json`, zero-warning Release build, portable tests vs `--refs` / `--quota`, CI workflows, NuGet packaging verification |

---

## Quick Verification Commands

```sh
dotnet build FuFuReFS.sln -c Release -warnaserror
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release
dotnet pack src/FuFuReFS --no-build -c Release -o artifacts
dotnet pack src/FuFuReFS.Store --no-build -c Release -o artifacts
```

For full English API documentation and copy-pasteable code snippets for every subsystem, see the repository [README.md](https://github.com/iron-water/FuFuReFS/blob/main/README.md).
