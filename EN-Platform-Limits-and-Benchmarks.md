# 6. Platform Limits, Correctness Matrix & Benchmarks

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Platform-Limits-and-Benchmarks) · [Benchmarks `benchmarks/`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/LayerPair/README.md)

Understanding the underlying filesystem limits ensures predictable behavior across operating systems and workloads.

---

## 1. Platform Mechanics & Empirical Limits

### Windows 11 + ReFS 3.14 (including Dev Drive)
1. **Hardware Extent Reference Limit (Error 347)**: On Windows 11 ReFS 3.14, a physical cluster range tolerates up to roughly **8,175** extent mappings (including the source). Beyond that, `FSCTL_DUPLICATE_EXTENTS_TO_FILE` returns Win32 Error 347 (`ERROR_BLOCK_TOO_MANY_REFERENCES`). `CloneMode.Auto` switches seamlessly to physical copying while `RotatingCloneSource` / `SnapshotStore` proactively rotates hot replicas.
2. **Sub-Cluster Small Files vs ReFS B+ Tree Inlining**: Files smaller than one cluster (4 KiB) cannot share clusters via `DuplicateExtents` and copy physically. However, ReFS 3.14 stores tiny files (such as 1 KiB files) inline inside B+ tree nodes without wasting a 4 KiB allocation block per file (~9.77 MiB actual usage for 10,000 × 1 KiB vs ~39.06 MiB on ext4).
3. **USN Journal Version**: Read-only probes on Windows 11 Build 26300 ReFS 3.14 confirm `MaxSupportedMajorVersion = 3` (no `USN_RECORD_V4` byte-range change records are emitted by the volume). Byte-range reuse therefore relies cleanly on `CloneRanges` for aligned copies or explicit `CompactWorkspace` / `ExtentStore` CDC chunking.
4. **USN Resize Reset**: Resizing a USN journal (`MaximumSize`) can reset sequence numbering without changing `JournalId`; always preserve `MaximumSize` inside `UsnCursor`.

### Linux (`btrfs`, `XFS`, `ext4`) & macOS (`APFS`)
- **Linux (`UnixClone`)**: Tested on Linux kernel `6.18.58.1` across `ext4`, `mkfs.btrfs`, `mkfs.xfs -m reflink=1`, and `mkfs.xfs -m reflink=0`. Whole-file `FICLONE` engages at `>= max(blockSize, SmallFileBytes)` on `btrfs`, `bcachefs`, `OCFS2`, and reflink-enabled XFS; disabled-reflink XFS and ext4 fall back cleanly on `Auto` and fail closed on `RequireBlockClone`.
- **macOS (`APFS`)**: Uses whole-file `clonefile`, plus `CloneDirectoryFidelity` for intra-tree hard links and directory metadata when requested.
- **No USN journal on Unix**: Prefer `LogicalWorkspace` + `UsePageIndex` or `CompactWorkspace` on huge Unix codebases when cold directory churn dominates.

---

## 2. Correctness Guarantees & Intentional Non-Goals

| Area | Guaranteed Behavior | Explicit Non-Goal / Boundary |
| --- | --- | --- |
| **Workspace Form** | Ordinary writable folders or zero-folder `LogicalWorkspace` | No ProjFS placeholders, VHDX mounts, kernel drivers, or FUSE services (large cold folder forks hit the OS per-file creation floor; use `LogicalWorkspace` or `EnableWorkspaceReuse` for high-frequency tasks) |
| **Metadata Scope** | Regular file bytes, best-effort sparseness, last-write timestamps, Unix file modes (`CloneDirectoryFidelity` adds intra-tree hard links & dir metadata) | No Windows ACL security descriptors, alternate data streams (ADS), or arbitrary extended attributes |
| **Isolation** | Independent files between source and every clone/workspace | Zero writable hard links connecting source trees or sibling workspaces |
| **Integrity & Links** | Whole-chain SHA-256 checksums (`FFGEN\x02`), staged full readbacks, `NoLinks` reparse checks, tamper-safe `PagedIndex` fallback to v2 | Assumes store/workspace paths reside on private local storage without malicious OS-level path-substitution racing |
| **Git Decoupling** | Zero Git CLI invocations, zero third-party packages | Never touches `.git` unless you fail to configure `EntryPolicy.Exclude` |

---

## 3. Reproducible Benchmarks (`benchmarks/`)

Separate console benchmark harnesses sit under `benchmarks/` outside `FuFuReFS.sln`:

- **[`benchmarks/LayerPair`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/LayerPair/README.md)**: Cross-platform paired suite against LayerFS 2.0 covering `init` imports, 26 end-to-end workspace scenarios (`T1–T6`, `N1–N3`, `E1–E5`, `W2`), and unmaterialized read `FR1`. In healthy interleaved rounds, FuFuReFS leads unmaterialized reads (`FR1` via binary `PagedIndex`), bulk delete/update tasks (`T5`, `T6`, `N2`, `N3`), and small splice cases (`1 MiB`), while cold 10,000-file physical folder creation touches the OS per-file creation floor (~1.08× `ReFS.CloneDirectory`, ~1.38× raw Win32 `Create/Write/Close`). Cross-OS comparisons reflect filesystem, runtime, and shell startup differences as well as library design.
- **[`benchmarks/WorkspaceReuse`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/WorkspaceReuse/README.md)**: `--cycles` (20- & 100-cycle delivery amortization showing ~100% hit rate for `EnableWorkspaceReuse` / `Refork`, compressing cycles by an order of magnitude vs cold rebuilds) and `--logical` (shared-store & single-batch comparisons).
- **[`benchmarks/Scale`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/Scale/README.md)** & **[`benchmarks/PerformanceMatrix`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/PerformanceMatrix/README.md)**: 10k–300k tree scaling (binary `PagedIndex` cutting index disk size ~3.9× and accelerating cold 300k point reads/sparse commits by up to two orders of magnitude vs full v2 replay) plus real allocated cluster disk audits (`SmallPack` Brotli shrinking 6 versions of 10k × 1 KiB trees to ~4.4 MiB; `CloneRanges` holding 6 versions of 100 MiB edits at ~100 MiB unique ReFS clusters vs ~100.7 MiB via FastCDC `CompactWorkspace` on non-CoW storage).
- **[`benchmarks/StoreChecks`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/StoreChecks/README.md)**: Low-load CLI verifier (`smoke`, `publish`, `crash`, `checkpoint`, `create`, `lease`).
