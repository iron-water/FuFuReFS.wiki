# 平台边界与性能基准

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [基准套件 `benchmarks/`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/LayerPair/README.md)

---

## 1. 已验证的平台系统特性与红线

| 平台与卷类型 | 块共享粒度 | 变更追踪 | 实测系统边界 |
| --- | --- | --- | --- |
| **Windows 11 + ReFS 3.14 (Dev Drive)** | 整簇对齐（如 4 KiB），`FSCTL_DUPLICATE_EXTENTS_TO_FILE` | **USN V3** 变更日志（只读利用，绝不自动建库或改容量） | ① 同物理区最多约 **8,175** 个引用映射，超限触发 Error 347，`Auto` 自动无缝转物理复制；② ReFS 3.14 支持极小文件（如 1 KiB）B+ 树内联而避免 4 KiB 簇空间膨胀；③ 只读实测仅支持至 `MaxSupportedMajorVersion = 3`（不产出 `USN_RECORD_V4` 修改区间记录）；④ `UsnCursor` 调整大小可能不改 `JournalId` 而重编号，务必保存 `MaximumSize`。 |
| **Linux（`btrfs` / XFS `reflink=1` / `bcachefs` / `OCFS2`）** | 整文件 `FICLONE`（达 `max(cluster, SmallFileBytes)`） | 无 Windows USN（走全扫 / `VerifyContents` 或 `LogicalWorkspace`） | 已在 Ubuntu Linux 内核 6.18.58.1 上实测 `btrfs` 与 XFS `reflink=1` 真实 CoW 克隆与写隔离通过，并在 XFS `reflink=0` 与 `ext4` 上验证 `Auto` 回退及 `RequireBlockClone` 安全拒绝。 |
| **macOS APFS** | 整文件 `clonefile` | 无 Windows USN | `RequireBlockClone` 在支持的 APFS 卷上生效；未触发物理设备连续测试的宿主以核心路径覆盖为准。 |
| **NTFS / ext4 / 跨卷** | 无块克隆 | 标准清单与内容核验 | `LogicalWorkspace`、`PagedIndex`、`CompactWorkspace`（`SmallPackStore` + FastCDC `ExtentStore`）与 `LocalBackup` 在非 CoW 卷上全部完整可用。 |

---

## 2. 正确性承诺与明确非目标

| 领域 | 承诺行为 | 明确边界（不做 / 不保证） |
| --- | --- | --- |
| **工作区架构** | 盘面上的普通独立可写目录 + 可选纯内存 `LogicalWorkspace` | 不采用 ProjFS 虚拟占位、不创建 VHDX 容器、不加载内核过滤驱动、不强依赖驻留守护进程或 FUSE 挂载服务 |
| **复制范围** | 常规文件内容、尽力稀疏布局、最后修改时间、Unix 文件权限位 | 不复制 ACL 安全描述符、Windows 备用数据流（ADS）或任意扩展属性 |
| **隔离与硬链接** | 普通克隆体与源、与其余工作区之间完全独立；`CloneDirectoryFidelity` 仅在单次目标树内重现硬链接组 | 绝不在源与工作区之间、或不同工作区之间建立可写硬链接 |
| **损坏与篡改防御** | 全链 `FFGEN\x02` 清单 SHA-256 校验、暂存写回完整回读、页索引篡改即回退 v2、绝不跟随重解析点（`NoLinks`） | 假设 `SnapshotStore` 与活跃工作区目录位于私密受控本地存储，不防具备恶意管理员权限的本地竞争攻击者直接改盘与替换根目录 |
| **Git 与外部状态** | 独立于版本控制系统 | 不调用 `git` 命令行、不读取或修改 `.git`（建议宿主通过 `EntryPolicy.Exclude` 排除 `.git`） |

---

## 3. 开源可复现基准架构与性能特征

仓库 `benchmarks/`（独立于主解决方案 [`FuFuReFS.sln`](https://github.com/iron-water/FuFuReFS/blob/main/FuFuReFS.sln)）收录多个同口径性能与功能校验工具：

- **[`benchmarks/LayerPair`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/LayerPair/README.md)**：对标 LayerFS 2.0 的跨平台交错基准（3 组独立导入 `tiny1k` / `block1k` / `tiny10k`、26 项完整生命周期工作区任务 `T1–T6` / `N1–N3` / `E1–E5` / `W2` 与直接单文件读取 `FR1`）。在正常无磁盘同步拥塞的 3 轮交错对照下，FuFuReFS 整体表现出：
  - 免挂载读取 `FR1`（`PagedIndex` + `UsePageIndex`）、小树/重计算与批量改删场景（`T5` / `T6` / `N2` / `N3`）以及 1 MiB 区间场景显著领先；
  - 10,000 文件普通完整实体目录冷分叉存在 Win32 文件逐项创建内核下限（实测 `Store.Fork` 已达纯 `Create/Write/Close` 裸下限约 `1.38×`、`ReFS.CloneDirectory` 约 `1.08×`），因此冷实体目录初始化在默认整轮测试中慢于按需挂载模型——这也是推动高频短任务选用 **`EnableWorkspaceReuse`/`Refork`** 与 **`LogicalWorkspace` + `PagedIndex`** 的根本设计原因。
- **[`benchmarks/WorkspaceReuse`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/WorkspaceReuse/README.md)**：
  - `--cycles`（20 轮与 100 轮连续交付）证实 `EnableWorkspaceReuse` 与 `Refork` 在 ReFS 10,000 × 1 KiB 文件压测中可保持极高连续命中率，大幅摊薄千文件以上目录创建时间；
  - `--logical` 对比冷建目录、`ReforkExecution`、`LogicalWorkspace` 以及单实例共基线分支下的 `ChangeSet` 批量提交延迟。
- **[`benchmarks/Scale`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/Scale/README.md)** 与 **[`benchmarks/StoreChecks`](https://github.com/iron-water/FuFuReFS/blob/main/benchmarks/StoreChecks/README.md)**：10k–300k 大树克隆/增量同步探针、`PagedIndex` 二进制 v3（`FFPG\x03`/`FFPL\x03`/`FFPD\x03`）相对 Store v2 清单重放实测数十倍至百倍冷重开首读与稀疏提交加速及 ~3.9× 索引体积缩减，以及独立 `smoke`/`publish`/`crash`/`checkpoint`/`create`/`lease` 校验工具。

> 性能结果高度依赖于文件系统类型（ReFS / btrfs / XFS / ext4）、NVMe 队列、卷簇大小及系统页缓存；建议始终在本机用 `benchmarks/` 脚本针对目标负载实测后选择配置。
