# 6. 平台行为边界、正确性红线与性能基准

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Platform-Limits-and-Benchmarks) · [基准套件 `benchmarks/`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/LayerPair/README.md)

理解底层文件系统的真实约束，比盲目相信宣传词重要得多。本页记录 FuFuReFS 在各大平台上的实测物理规则、严格不可跨越的正确性红线，以及可复现基准套件的实际测量口径。

---

## 1. 各大操作系统与文件系统实证特征

### Windows 11 + ReFS 3.14（含 Dev Drive）
1. **硬件级块克隆上限（Error 347）**：同一段物理簇在 ReFS 上实测上限约为 **8,175** 个引用映射（包含源自身）。到达上限后系统返回 `ERROR_BLOCK_TOO_MANY_REFERENCES` (Win32 错误码 `347`)：`CloneMode.Auto` 自动切换物理复制，同时 `SnapshotStore` 与 `RotatingCloneSource` 通过轮换热点副本来预先分摊。
2. **极小文件 B+ 树内联优势 vs 亚簇不能共享**：小于一簇（4 KiB）的文件（如 1 KiB 文件）走字节复制，无法通过 `FSCTL_DUPLICATE_EXTENTS_TO_FILE` 共享簇；但 ReFS 3.14 本身能将 1 KiB 等微文件直接内联存放于 B+ 树节点中（相比 Linux ext4 按 4 KiB 块分配造成的 4× 空间膨胀，10,000 × 1 KiB 在 ReFS 上实占仅 ~9.77 MiB 而 ext4 实占 39.06 MiB）。
3. **USN 日志版本实证**：在 Windows 11 Build 26300 ReFS 3.14 卷上只读实测确认 `MaxSupportedMajorVersion = 3`（不产生 `USN_RECORD_V4` 修改区间列表）；因此所有增量字节区间复用的准确来源只能依托 `CloneRanges` 对齐区间或上层显式的 `CompactWorkspace` / `ExtentStore` CDC 切片。
4. **USN 重设陷阱**：调整日志 `MaximumSize` 时 `JournalId` 可能保持不变而流水号重启归零。所有游标持久化必须携带并核对 `MaximumSize`。

### Linux（`btrfs` / `XFS` / `ext4`）
- **实测验证环境**：Ubuntu 26.04 Linux 内核 `6.18.58.1`（覆盖 `ext4`、`mkfs.btrfs`、`mkfs.xfs -m reflink=1` 与 `mkfs.xfs -m reflink=0`）。
- **整文件 `FICLONE` 机制**：只有满足 `fileSize >= max(blockSize, SmallFileBytes)` 时整文件调用 `FICLONE` 共享所有数据块；`XFS` 开启 reflink 与 `btrfs` 均完整通过写时隔离测试，而关闭 reflink 的 `XFS` 与 `ext4` 会精确探测为不支持，触发 `Auto` 透明回退及 `RequireBlockClone` 安全拒绝。
- **无 USN 日志**：Linux 分支无 Windows USN 快速过滤，日常改写推荐使用 `LogicalWorkspace` + `UsePageIndex` 或 `CompactWorkspace` 获得极佳增删查改性能与压缩比；实体目录检查点走并发扫描与哈希对比。

### macOS（APFS）
- 依托原生整文件 **`clonefile`** 系统调用在 APFS 上共享数据块，并配合 `CloneDirectoryFidelity` 在有需要时还原同树硬链接与目录元数据。

---

## 2. 完整正确性红线与有意非目标

| 维度 | 绝对保证（已由测试守护） | 有意不做 / 使用边界 |
| --- | --- | --- |
| **工作区形态** | 盘面独立普通可写目录 + 可选纯内存/存储直读的 `LogicalWorkspace` | **不做** Windows ProjFS 占位符、VHDX 镜像挂载、FUSE 守护服务或内核过滤驱动。这意味着冷创建十万级普通实体文件天然存在 OS 系统调用建文件下限，无法与零建文件挂载驱动在单个冷 open 数字上硬拼，应按工作流使用 `LogicalWorkspace` 或 `EnableWorkspaceReuse` |
| **复制保真范围** | 常规文件内容、尽力稀疏布局、最后修改时间、Unix 文件模式位；`CloneDirectoryFidelity` 额外负责同目标内硬链接组 | **不迁移** Windows ACL 访问控制列表、备用数据流（ADS）或任意扩展文件属性（以保持常规热路径低开销与跨平台清晰语义） |
| **隔离与硬链接** | 常规克隆绝不让源与副本、副本与副本之间共享可写硬链接 | 禁止跨工作区硬链接，防止任一工作区或第三方工具破坏性覆盖同组其它工程状态 |
| **损坏/篡改防御** | 每一条代链清单均有 `FFGEN\x02` 校验 SHA-256；暂存均全回读验证；页索引损坏或越序即自动降级重放 v2；`NoLinks` 严格阻挡重解析点穿透 | 假定 `SnapshotStore` 与受管工作区位于调用方私有的受控本地目录；不防御有权限直接篡改系统磁盘并掉包根目录的敌对本地进程 |
| **版本系统解耦** | 零 `git` 子进程依赖、零第三方库依赖 | 不自动读取 `.gitignore` 或同步 Git 索引状态（通常推荐经 `EntryPolicy.Exclude` 把 `.git` 隔离于工作区外） |

---

## 3. 可复现基准套件导读（`benchmarks/`）

仓库内置多项独立性能与压力验证控制台工具（故意不编入主 `FuFuReFS.sln`，以免给日常库引入多余构建耗时）：

| 工具目录 | 评估目标 | 核心结论与读数指引 |
| --- | --- | --- |
| **[`benchmarks/LayerPair`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/LayerPair/README.md)** | 对标 LayerFS 2.0 跨平台配对基准（3 组 `init` 导入 + 26 项端到端完整实体工作区用例 + 免挂载读取 `FR1`） | 在双方盘面健康的 3 轮交错对照下，FuFuReFS 在直读 `FR1`（配合二进制 `PagedIndex`）、小树/批量改删（`T5`/`T6`/`N2`/`N3`）与 1 MiB 区间用例明显快于对方；而在需要一次实体建出 10,000 个普通文件的冷 `Fork` 任务上存在 OS 逐文件创建硬件下限（实测 `Store.Fork` 已触及 Win32 `Create/Write/Close` 裸下限 ~`1.38×` 与 `ReFS.CloneDirectory` ~`1.08×`）。跨平台对比本身含 OS 与 Bash 进程启动税差异，不可拆为单一库倍率。 |
| **[`benchmarks/WorkspaceReuse`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/WorkspaceReuse/README.md)** | `--cycles`（20/100 轮连续交付）与 `--logical`（同 Store 实例共基线免物化对比） | 实测 `EnableWorkspaceReuse` 与 `Refork` 在 100 轮 10,000 × 1 KiB 文件压测下 100% 命中，均摊每轮周期可压至数十毫秒级（较每轮冷建冷删快一个数量级以上）；`UsePageIndex` 开启下百文件逻辑批提交摆脱了 ReFS 逐文件刷盘抖动。 |
| **[`benchmarks/Scale`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/Scale/README.md)** | 10,000–300,000 文件超级树并发扇出、USN 增量、二进制 `PagedIndex` 压缩比与 `ContentStore` 验证 | 300k 条目树下二进制 `PagedIndex` v3 较 JSON v2 体积缩减至近 1/4（~32 MiB vs ~129 MiB），新开库单点首读与稀疏 1 文件提交由秒级降至几十毫秒。 |
| **[`benchmarks/StoreChecks`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/StoreChecks/README.md)** | 低负载快速诊断与冒烟回归（`smoke` / `publish` / `crash` / `checkpoint` / `create` / `lease`） | 输出标准 CSV，任何一致校验出错直接以非零退出码终止。 |
| **[`benchmarks/PerformanceMatrix`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/PerformanceMatrix/README.md)** | 测试并行上限、预读预算 `ForkReadAheadBytes`、工作区交付与实盘空间占用的矩阵测试 | 例如在 10,000 × 1 KiB 连续 6 个版本下，`CompactWorkspace`（SmallPack Brotli）全库实占可压缩至 ~4.4 MiB；在 100 MiB 连续 6 代中段修改下，Store v2 ReFS `CloneRanges` 唯一物理簇增量几乎为零膨胀（~100.0 MiB），无 CoW 盘上 `CompactWorkspace` 依托 FastCDC 也仅微增至 ~100.7 MiB。 |

> 提醒：实测毫秒与带宽严重受盘阵队列深度、ReFS 版本、系统内存缓存与安全软件扫描影响。部署前建议在目标服务器/工作站上直接使用上述对应基准命令实测选型。
