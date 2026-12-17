# 构建、测试与打包

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [解决方案 `FuFuReFS.sln`](https://github.com/iron-water/FuFuReFS/blob/main/FuFuReFS.sln)

---

## 1. 环境要求与零警告构建

- **SDK 基线**：`.NET 11` SDK（由仓库根 [`global.json`](https://github.com/iron-water/FuFuReFS/blob/main/global.json) 固定为 `11.0.100`，`rollForward: latestFeature`）。
- **无第三方 NuGet 依赖**：核心库 `FuFuReFS` 与分代库 `FuFuReFS.Store` 均只面向 `net11.0`。

```sh
git clone https://github.com/iron-water/FuFuReFS.git
cd FuFuReFS
dotnet build FuFuReFS.sln -c Release -warnaserror
```

`FuFuReFS.sln` 包含两库及对应的两个测试项目；`benchmarks/*` 各自独立构建运行，不绑定在主解决方案中。

---

## 2. 运行便携回归测试与真实 ReFS 验证

两个测试项目均为独立控制台验证程序（严格检查参数，失败即抛异常退出；无 `--refs` 时自动执行跨平台便携用例并显式打印 `SKIP` 提示硬件依赖项）：

### 跨平台便携路径（Windows / Linux / macOS）

```sh
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release
```

在 Linux `btrfs` / XFS `reflink=1` 或 macOS APFS 目录环境下，`UnixCloneChecks` 会对当前卷执行真实原生克隆与写时隔离验证。

### Windows 真实 ReFS 与 Error 347 配额压力

传入真实 ReFS 卷上已存在的目录（测试会在其中生成随机临时子目录并在 `finally` 中自动清理，绝不格式化或修改卷配置）：

```powershell
# 可选只读探测 + 微型写入预检：
./scripts/ci/Resolve-RefsRoot.ps1 -Path R:\ci

# 核心 ReFS 块克隆、USN 同步与 POSIX 并行删树；追加 --quota 会保留 10,000 份微克隆以实测触发 Error 347 回退
dotnet run --project tests/FuFuReFS.Tests --no-build -c Release -- --refs R:\ --quota

# Store 真实 ReFS USN 增量检查点、分叉基线、复用池、延迟回收、崩溃恢复与冲突巡检
dotnet run --project tests/FuFuReFS.Store.Tests --no-build -c Release -- --refs R:\
```

> 参数传递错误（例如把不支持块克隆的普通 NTFS 路径传给 `--refs`）不会静默降级，会直接以校验错误失败退出。

---

## 3. GitHub Actions CI 工作流

- **[`.github/workflows/test.yml`](https://github.com/iron-water/FuFuReFS/blob/main/.github/workflows/test.yml)**：在 `windows-latest` 与 `ubuntu-latest` 双平台上执行 `dotnet build FuFuReFS.sln -c Release -warnaserror`、两套便携测试与 `--no-build` 打包检查。
- **[`.github/workflows/refs.yml`](https://github.com/iron-water/FuFuReFS/blob/main/.github/workflows/refs.yml)**（配置指南见 [`scripts/ci/README.md`](https://github.com/iron-water/FuFuReFS/blob/main/scripts/ci/README.md)）：面向带 `self-hosted, windows, refs` 标签的私有 ReFS 运行器，由仓库变量 `FUFUREFS_REFS_ROOT` 指定已准备好的测试路径（未配置前安全跳过，绝不在 PR 上触发）。

---

## 4. NuGet 打包与核对

两个库 [`FuFuReFS.csproj`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/FuFuReFS.csproj) 与 [`FuFuReFS.Store.csproj`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/FuFuReFS.Store.csproj) 当前版本均为 `0.2.0`（MIT），直接打包仓库根目录 `README.md` 与 `LICENSE` 至包根目录 `/`：

```sh
dotnet pack src/FuFuReFS --no-build -c Release -o artifacts
dotnet pack src/FuFuReFS.Store --no-build -c Release -o artifacts
```

若修改了根 [`README.md`](https://github.com/iron-water/FuFuReFS/blob/main/README.md)，应在不加 `--no-build` 时重跑打包并检查生成的 `.nupkg` 归档内是否存在最新 `README.md` 与 `LICENSE`，且确认包内无任何失效相对文档链接。
