# 7. 构建、全量测试、CI 与 NuGet 打包

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Build-and-Test) · [解决方案 `FuFuReFS.sln`](https://github.com/iron-water/FuFuReFS/blob/main/FuFuReFS.sln)

---

## 1. 环境依赖与零警告构建

- **`.NET 11` SDK**：仓库根目录 [`global.json`](https://github.com/iron-water/FuFuReFS/blob/main/global.json) 锁定 SDK `11.0.100`（`rollForward: latestFeature`），所有项目均以 `net11.0` 为目标框架，开启 nullable 检查与隐式 using，核心项目启用 `AllowUnsafeBlocks` 封装原生系统句柄调用。
- **零第三方 NuGet 包**：不拉取任何外部代码依赖，离线亦可完整构建与运行测试。

```sh
git clone https://github.com/iron-water/FuFuReFS.git
cd FuFuReFS

# 全解 Release 零警告构建（涵盖 FuFuReFS、FuFuReFS.Store 及两个测试控制台工程）
dotnet build FuFuReFS.sln -c Release -warnaserror
```

若需运行 `benchmarks/*` 下的各独立性能测量项目，进入对应子项目单独 `dotnet run` 即可。

---

## 2. 两大测试套件架构与覆盖清单

[`tests/FuFuReFS.Tests`](https://github.com/iron-water/FuFuReFS/blob/main/tests/FuFuReFS.Tests/Program.cs) 与 [`tests/FuFuReFS.Store.Tests`](https://github.com/iron-water/FuFuReFS/blob/main/tests/FuFuReFS.Store.Tests/Program.cs) 故意写为不依赖第三方框架的**独立命令行自校验控制台程序**（参数校验严格，任何错误立即抛异常非零退出）：

- **核心套件（`FuFuReFS.Tests`）**：覆盖跨平台克隆、路径安全性与链接映射、`UnixCloneChecks`（Linux/macOS 原生 CoW 隔离）、`FidelityChecks`（同树硬链接与目录最深层时间戳）、`FeatureChecks`（基本能力/清单对比/USN 增量追踪/热点轮换/`ContentStore`/`ScaleChecks`）以及加 `--refs` + `--quota` 时的真实 ReFS Error 347 引用上限压测与严谨清理断言。
- **分代存储套件（`FuFuReFS.Store.Tests`）**：涵盖 **47 个专项校验模块**，重点包含：
  - 基础核心与并发：`EngineChecks`、`StoreCases`、`WorkspaceAccessChecks`、`ConcurrentChangeChecks`、`CaptureFailureChecks`
  - 逻辑工作区、查询与页索引：`LogicalWorkspaceChecks`、`ChangeSetChecks`、`RangeChecks`、`WorkspaceQueryChecks`、`PagedQueryChecks`、`PageIntegrityChecks`
  - 紧凑覆盖层与去重：`CompactConcurrencyChecks`、`CompactStructureChecks`（`CreateDirectory`/`Move`/`Copy`/`Delete`/中断与发布一致）、`SmallPackChecks`、`ExtentChecks`、`ChunkStoreChecks`、`SmallFileChecks`
  - 合并、补丁、历史与 Blame：`MergeChecks`、`MergePolicyChecks`、`MergeSessionChecks`、`UnifiedPatchChecks`、`CommitMetadataChecks`、`FileHistoryChecks`、`BlameRenameChecks`（严格 `LogicalId` 与 `HistoryBoundary`）、`DeltaCompareChecks`、`DirectoryDeltaChecks`
  - 分叉、延迟、复用池与可靠性：`ForkBaselineChecks`、`ForkMetadataChecks`、`BulkForkChecks`、`DeferredChecks`、`WarmAdvanceChecks`、`WarmReturnChecks`、`WarmReuseChecks`、`WorkspaceReuseChecks`、`CrashRecoveryChecks`（`.building`、`CompactWorkspace`、`Reclamation.FinishMoves`、`IncompleteFork`、配额拒绝与 `ForecastGarbage` 故障注入）、`ReclaimChecks`、`BudgetChecks`、`LocalBackupChecks`、`BackupReuseChecks`、`TimingChecks`、`ParityChecks`

---

## 3. 执行验证的正确姿势

### 跨平台便携检验（Windows / Linux / macOS）
无需任何专用磁盘配置即可执行：

```sh
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release
```

未传 `--refs` 时，`FuFuReFS.Tests` 会明确打印 `SKIP native block cloning (supply --refs on a real ReFS volume)` 而不是跳过假装通过。在 Linux `btrfs` / XFS `reflink=1` 或 macOS APFS 分区上，`UnixCloneChecks` 会对当前运行目录直接测试真实文件克隆隔离。

### Linux 本地挂载 btrfs / XFS reflink 回环卷自测（无需独立物理盘）
在 Linux 测试机上可用 1 GiB 镜像文件挂载测试 `FICLONE` 真克隆路径（以及对比 `reflink=0` 的回退路径）：

```sh
# 示例：用 loopback 测试 btrfs 真实 FICLONE
truncate -s 1G /tmp/btrfs-test.img
mkfs.btrfs -f /tmp/btrfs-test.img
sudo mkdir -p /mnt/ff-btrfs && sudo mount -o loop /tmp/btrfs-test.img /mnt/ff-btrfs && sudo chmod 777 /mnt/ff-btrfs
TMPDIR=/mnt/ff-btrfs dotnet run --project tests/FuFuReFS.Tests --no-build -c Release
```

### Windows 真实 ReFS 与 Error 347 配额极限检验
在 Windows 11 ReFS 卷（如 ReFS Dev Drive `R:\`）创建测试前，可先运行只读加微写入安全预检脚本：

```powershell
# 确认目标确实为非系统盘本地 ReFS 卷且未经过链接重解析绕道：
./scripts/ci/Resolve-RefsRoot.ps1 -Path R:\ci

# 1) 核心块克隆、USN 追踪与 Error 347 配额回退验证（--quota 会保留 10,000 份克隆触发 347）
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release -- --refs R:\ --quota

# 2) Store 全部 ReFS 真实增量检查点、分叉基线、复用池、崩溃注入与冲突巡检
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release -- --refs R:\
```

> 传入 `--refs` 若指向普通 NTFS 文件夹，测试不会静默回退，而是直接明确拒绝失败，以防产生假性绿灯。

---

## 4. GitHub Actions CI 与 NuGet 打包核对

- **便携 CI（[`.github/workflows/test.yml`](https://github.com/iron-water/FuFuReFS/blob/main/.github/workflows/test.yml)）**：在每次 Push / PR 于 `windows-latest` 与 `ubuntu-latest` 上跑通 `.NET 11` 零警告构建、两套便携测试与 `--no-build` 打包校验。
- **自托管 ReFS CI（[`.github/workflows/refs.yml`](https://github.com/iron-water/FuFuReFS/blob/main/.github/workflows/refs.yml)）**：配对文档见 [`scripts/ci/README.md`](https://github.com/iron-water/FuFuReFS/blob/main/scripts/ci/README.md)，只针对带 `self-hosted, windows, refs` 标签运行器及仓库变量 `FUFUREFS_REFS_ROOT`（绝不对外部 PR 触发）。

### 本地打 NuGet `.nupkg` 与核验内容
两库版本定义在 [`FuFuReFS.csproj`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/FuFuReFS.csproj) 与 [`FuFuReFS.Store.csproj`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FuFuReFS.Store.csproj)（当前 `0.2.0`），均将根 `README.md` 与 `LICENSE` 直接打包入压缩包根目录 `/`：

```sh
dotnet pack src/FuFuReFS --no-build -c Release -o artifacts/packages
dotnet pack src/FuFuReFS.Store --no-build -c Release -o artifacts/packages
```

改完根 [`README.md`](https://github.com/iron-water/FuFuReFS/blob/main/README.md) 后，请去掉 `--no-build` 重新 `dotnet pack`，并核验 `.nupkg`（ZIP 格式）内 `README.md` 与 `LICENSE` 内容完整、无失效本地链接。
