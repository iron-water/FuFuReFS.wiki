# FuFuReFS Wiki (English Hub)

[中文百科首页](https://github.com/iron-water/FuFuReFS/wiki) · [Repository](https://github.com/iron-water/FuFuReFS) · [English README](https://github.com/iron-water/FuFuReFS/blob/main/README.md) · [中文 README](https://github.com/iron-water/FuFuReFS/blob/main/README.zh-CN.md)

Welcome to the full **FuFuReFS** English documentation hub. This Wiki covers every API, on-disk format, operational guarantee, tuning knob, recovery contract, platform limit, and verification procedure across both assemblies (`FuFuReFS` and `FuFuReFS.Store`, targeting `.NET 11` / `net11.0`, `0.2.0`, zero third-party NuGet dependencies).

---

## 1. Architecture Overview

Dependencies strictly flow in one direction. There are no external NuGet packages, no `git` CLI invocations, no disk mounting or virtual filesystem drivers (no ProjFS, FUSE, or VHDX), and no required background daemon.

```text
Your Application / CI Orchestrator / AI Coding Agent
   │
   ├── Need fast folder cloning, incremental sync, parallel delete, or file CAS?
   │        ▼
   │   [ FuFuReFS ] (Core Primitives Assembly)
   │     ReFS.Probe / CloneFile / CloneDirectory / CloneDirectoryFidelity
   │     SyncDirectory + SyncTracker (Windows USN V3) / DeleteDirectory
   │     MaterializeSubtree / SealDirectory / RebaseLinksAfterMove
   │     TreeManifest / RotatingCloneSource / ContentStore (v1)
   │
   └── Need branches, snapshots, 3-way merge, zero-folder edits, pooling, or backups?
            ▼
       [ FuFuReFS.Store ] (Optional Generational Store, v2 Format)
         SnapshotStore / Workspace / ForkDeferred / ForkBaseline
         LogicalWorkspace + ChangeSet + Disposable Binary PagedIndex (v3)
         CompactWorkspace (SmallPackStore + FastCDC ExtentStore)
         MergeRules / MergeSession / UnifiedPatch / TextMerge
         GetFileBlame (FollowRenames) / DiffLogicalDelta / CommitMetadata
         CollectGarbage / ForecastGarbage / DestroyDeferred / LocalBackup
         EnableWorkspaceReuse / Refork / WarmPool / WorkspaceBatch
         SharedDependencies / ConflictWatch / IWorkspaceBackend
```

---

## 2. Choosing the Right Workflow

| Workflow | On-Disk Form | Setup Cost | Best For | Deep Guide |
| --- | --- | --- | --- | --- |
| **Plain Clone / Sync** (`ReFS.CloneDirectory`, `SyncDirectory`) | Ordinary folders | Scales with tree file count on OS | Distributing clean build inputs, incremental mirrors, fast folder wipes | [Core Cloning & Sync](https://github.com/iron-water/FuFuReFS/wiki/EN-Core-Clone-and-Sync) |
| **Generational Workspace** (`SnapshotStore.Fork`, `ForkDeferred`) | Tracked, ordinary writable folders | ~1 s cold create per 10k files (or prefetch hot paths via `ForkDeferred`) | Concurrent isolated builds, compilers, shell tasks with snapshot & merge safety | [Store & Generations](https://github.com/iron-water/FuFuReFS/wiki/EN-Store-and-Generations) |
| **Logical Workspace** (`LogicalWorkspace` + `UsePageIndex`) | **Zero folder** (materialize on demand via `GetExecutionRoot`) | Milliseconds for point queries & sparse edits up to 300k files | Code browsing, search/grep, patch application, branch comparisons, low-footprint edits | [Logical Workspaces & Compact](https://github.com/iron-water/FuFuReFS/wiki/EN-Logical-Workspaces-and-Compact) |
| **Trusted Reuse** (`EnableWorkspaceReuse`, `Refork`) | Recycled verified physical tree | One cold clone amortized to tens of ms across cycles | Sequential trusted runs (tests, formatters, builds) on the same Windows ReFS volume | [Reuse, Batches & Tuning](https://github.com/iron-water/FuFuReFS/wiki/EN-Reuse-Batches-and-Tuning) |
| **Compact Overlay** (`CompactWorkspace`) | Private external Pack + FastCDC Extent storage | Avoids whole-file rewrites & full tree clones | Non-CoW volumes (`ext4`, NTFS), compressed tiny trees, repeated large-file splices | [Logical Workspaces & Compact](https://github.com/iron-water/FuFuReFS/wiki/EN-Logical-Workspaces-and-Compact) |

---

## 3. Complete English Reference Pages

| # | Wiki Page | What It Covers |
| --- | --- | --- |
| 1 | **[Core Cloning & Sync](https://github.com/iron-water/FuFuReFS/wiki/EN-Core-Clone-and-Sync)** | `ReFS.Probe` across Windows ReFS / Linux `FICLONE` / macOS `clonefile`, `CloneMode`, all `CloneOptions` knobs, symlink/junction mapping & `RebaseLinksAfterMove`, opt-in hard-link reconstruction (`CloneDirectoryFidelity`), partial clones (`MaterializeSubtree`), `SyncTracker` & the `UsnCursor.MaximumSize` rule, `DeleteDirectory`, `SealDirectory`, `RotatingCloneSource`, and whole-file `ContentStore` v1 |
| 2 | **[Store & Generations](https://github.com/iron-water/FuFuReFS/wiki/EN-Store-and-Generations)** | Store v2 disk layout (`FFGEN\x02`), dual `StorageParent` / `LogicalParents` chains, v1-to-v2 in-place upgrade, `Initialize` / `Fork` / `Attach` / `OpenWorkspace` / `.lease`, `ForkBaseline` first-commit incremental capture, `ForkDeferred` + recovery from `IncompleteForkException`, `Checkpoint` pipeline, `RefreshFrom` / `Restore` / `Publish`, and `CollectTimings` |
| 3 | **[Logical Workspaces & Compact](https://github.com/iron-water/FuFuReFS/wiki/EN-Logical-Workspaces-and-Compact)** | `LogicalWorkspace` sessions, complete `ChangeSet` operations (`Write`, `ReplaceRange`, `EditText`, `EditAll`, `ReplaceLines`, `CreateDirectory`, `Move`, `Copy`, `Delete`), `CommitIfUnchanged`, `WriteLargeSplice`, unified query APIs (`Stat`, `Grep`, `GlobPage`, `ReadLines`), transitioning to `GetExecutionRoot`, disposable binary `PagedIndex` v3 (`FFPG\x03`/`FFPL\x03`/`FFPD\x03`), and `CompactWorkspace` (`SmallPackStore` + `ExtentStore` + full structural tree ops + `CompactLock`) |
| 4 | **[Merge, History & Backup](https://github.com/iron-water/FuFuReFS/wiki/EN-Merge-History-and-Backup)** | `MergeBranches`, declarative `MergeRules` DSL + receipts, `TextMerge`, interactive resumable `MergeSession`, `UnifiedPatch` export/preview/apply, persistent `LogicalId` & `CommitMetadata`, `GetFileBlame` (`FollowRenames` & `HistoryBoundary`), `DiffLogicalDelta`, diagnostics (`InspectRecovery`, `CheckIntegrity`), GC + `ForecastGarbage`, `DestroyDeferred` (USN estimation), and `LocalBackup` (`Strict` vs `Incremental`) + `ChunkStore` |
| 5 | **[Reuse, Batches & Tuning](https://github.com/iron-water/FuFuReFS/wiki/EN-Reuse-Batches-and-Tuning)** | Architecture decision tree, `EnableWorkspaceReuse` / `Refork` trust boundaries & fallback conditions, `WarmPool` options (`AdvanceRatio`, `RepairByteRatio`, `AutoRefill`, `ReturnForReuse`), `BeginWorkspaceBatch` phased orchestration, `SharedDependencies.ReadOnly` junctions, `ConflictWatch`, `IWorkspaceBackend`, and full `StoreOptions` tuning table |
| 6 | **[Platform Limits & Benchmarks](https://github.com/iron-water/FuFuReFS/wiki/EN-Platform-Limits-and-Benchmarks)** | Observed behavior on Windows 11 ReFS 3.14 (~8,175 extent refs & Error 347, B+ tree inline small files, USN V3 vs V4), Linux (`btrfs`/`xfs reflink`/`ext4`), and macOS APFS; complete correctness & non-goals matrix; and reproducible suites under `benchmarks/` (`LayerPair`, `WorkspaceReuse`, `Scale`, `StoreChecks`) |
| 7 | **[Build & Test](https://github.com/iron-water/FuFuReFS/wiki/EN-Build-and-Test)** | `.NET 11` SDK & `global.json`, zero-warning Release builds, test coverage in `FuFuReFS.Tests` and `FuFuReFS.Store.Tests`, Windows `--refs` & `--quota` runs, Linux `btrfs` / XFS reflink loopback testing, GitHub Actions CI workflows, and `.nupkg` packaging checks |

> For the Chinese edition, visit [中文百科首页](https://github.com/iron-water/FuFuReFS/wiki).
