# 7. Building, Testing, CI & NuGet Packaging

[English Hub](https://github.com/iron-water/FuFuReFS/wiki/English) · [中文版本](https://github.com/iron-water/FuFuReFS/wiki/Build-and-Test) · [Solution `FuFuReFS.sln`](https://github.com/iron-water/FuFuReFS/blob/main/FuFuReFS.sln)

---

## 1. Prerequisites & Zero-Warning Build

- **`.NET 11` SDK**: [`global.json`](https://github.com/iron-water/FuFuReFS/blob/main/global.json) pins SDK `11.0.100` (`rollForward: latestFeature`). Both libraries and test suites target `net11.0` with nullable reference types enabled and **zero external NuGet dependencies** (safe for completely offline builds).

```sh
git clone https://github.com/iron-water/FuFuReFS.git
cd FuFuReFS
dotnet build FuFuReFS.sln -c Release -warnaserror
```

Benchmark projects under `benchmarks/` are intentionally excluded from `FuFuReFS.sln` and built independently via `dotnet run`.

---

## 2. Test Architecture & Suites

Both [`tests/FuFuReFS.Tests`](https://github.com/iron-water/FuFuReFS/blob/main/tests/FuFuReFS.Tests/Program.cs) and [`tests/FuFuReFS.Store.Tests`](https://github.com/iron-water/FuFuReFS/blob/main/tests/FuFuReFS.Store.Tests/Program.cs) are standalone console programs using strict CLI parsing and explicit assertions (zero third-party test framework dependencies):

- **`FuFuReFS.Tests`**: Cross-platform cloning/syncing/links, `UnixCloneChecks` (real Linux/macOS CoW isolation), `FidelityChecks` (intra-tree hard links and deepest-first directory metadata), `FeatureChecks` (`SealDirectory`, `RotatingCloneSource`, `ContentStore`, USN incremental sync, `ScaleChecks`), and optional `--refs` + `--quota` Error 347 exhaustion checks.
- **`FuFuReFS.Store.Tests`** (47 modular check suites): Covers `EngineChecks`, `LogicalWorkspaceChecks`, `ChangeSetChecks`, `RangeChecks`, `WorkspaceQueryChecks`, `PagedQueryChecks` & `PageIntegrityChecks`, `CompactConcurrencyChecks` & `CompactStructureChecks`, `SmallPackChecks`, `ExtentChecks`, `ChunkStoreChecks`, `MergeChecks` / `MergePolicyChecks` / `MergeSessionChecks`, `UnifiedPatchChecks`, `CommitMetadataChecks`, `FileHistoryChecks` & `BlameRenameChecks`, `DeltaCompareChecks`, `ForkBaselineChecks`, `DeferredChecks`, `WorkspaceReuseChecks`, `CrashRecoveryChecks`, `ReclaimChecks`, `LocalBackupChecks`, `BackupReuseChecks`, and `TimingChecks`.

---

## 3. Running Tests

### Portable Suite (Windows, Linux, macOS)
```sh
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release
```
When `--refs` is omitted on Windows, native ReFS block-cloning checks explicitly log `SKIP` rather than pretending to pass. On Linux `btrfs` / XFS (`reflink=1`) or macOS APFS, `UnixCloneChecks` verifies genuine OS file cloning automatically.

### Testing Linux `btrfs` / XFS `FICLONE` via Loopback Image
```sh
truncate -s 1G /tmp/btrfs-test.img
mkfs.btrfs -f /tmp/btrfs-test.img
sudo mkdir -p /mnt/ff-btrfs && sudo mount -o loop /tmp/btrfs-test.img /mnt/ff-btrfs && sudo chmod 777 /mnt/ff-btrfs
TMPDIR=/mnt/ff-btrfs dotnet run --project tests/FuFuReFS.Tests --no-build -c Release
```

### Windows Real ReFS & Quota (`--refs` / `--quota`)
```powershell
# Optional safe preflight probe (checks fixed local non-system ReFS volume + tiny clean write):
./scripts/ci/Resolve-RefsRoot.ps1 -Path R:\ci

# Core native ReFS cloning, USN sync, parallel delete + 10,000-clone Error 347 quota test:
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release -- --refs R:\ --quota

# Full Store native ReFS verification (USN checkpoints, reuse, deferred reclaim, crash recovery):
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release -- --refs R:\
```
Passing a non-ReFS folder to `--refs` fails loudly instead of silently falling back.

---

## 4. CI Workflows & NuGet Packaging

- **Portable CI ([`.github/workflows/test.yml`](https://github.com/iron-water/FuFuReFS/blob/main/.github/workflows/test.yml))**: Runs `.NET 11` zero-warning build, portable core/store test suites, and `--no-build` packing on `windows-latest` and `ubuntu-latest`.
- **Self-hosted ReFS CI ([`.github/workflows/refs.yml`](https://github.com/iron-water/FuFuReFS/blob/main/.github/workflows/refs.yml))**: Runs on pushes/manual dispatches against `self-hosted, windows, refs` runners configured with `FUFUREFS_REFS_ROOT` (documented in [`scripts/ci/README.md`](https://github.com/iron-water/FuFuReFS/blob/main/scripts/ci/README.md)).

### Packing & Verifying `.nupkg` Archives
Both [`FuFuReFS.csproj`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/FuFuReFS.csproj) and [`FuFuReFS.Store.csproj`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FuFuReFS.Store.csproj) package version `0.2.0` (MIT) and embed the root `README.md` + `LICENSE` directly:

```sh
dotnet pack src/FuFuReFS --no-build -c Release -o artifacts/packages
dotnet pack src/FuFuReFS.Store --no-build -c Release -o artifacts/packages
```

Whenever root `README.md` changes, re-run `dotnet pack` without `--no-build` and inspect the `.nupkg` ZIP contents to verify `README.md` and `LICENSE` are up to date with no broken local links.
