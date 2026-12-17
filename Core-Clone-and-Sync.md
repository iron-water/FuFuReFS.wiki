# 核心克隆与增量同步（`FuFuReFS`）

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [源码目录 `src/FuFuReFS`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS)

`FuFuReFS` 是纯 **`.NET 11`**（`net11.0`）底层文件系统原语库，零第三方 NuGet 依赖，可独立引用，无需引入分代存储。

---

## 1. 卷能力探测与平台 CoW 实现

调用 [`ReFS.Probe(path)`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ReFS.cs) 进行只读探测，返回 `VolumeCapabilities`（含 `FileSystem`、`VolumeId`、`ClusterBytes`、`SupportsBlockCloning`、`IsDevDrive`、`UnavailableReason`）：

- **Windows ReFS**：通过原生 Win32 探测与 `FSCTL_DUPLICATE_EXTENTS_TO_FILE` 执行簇对齐块克隆；按**已挂载卷 GUID + 序列号 + 标志**缓存不可变能力，重新挂载或格式化后可立即反映变化。普通 ReFS 即可启用块克隆，**不强制** Dev Drive。
- **Linux**（[`UnixClone.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/UnixClone.cs)）：支持 `btrfs`、开启 `reflink=1` 的 XFS、`bcachefs` 与 `OCFS2` 上的整文件 `FICLONE` ioctl；每次直接查询挂载点 filesystem 与块大小。
- **macOS**（`UnixClone.cs`）：支持 APFS 上的整文件 `clonefile`。
- **回退**：NTFS、ext4、禁用 reflink 的 XFS 或跨卷操作时，`SupportsBlockCloning == false`。

---

## 2. 克隆模式与关键选项

[`CloneFile`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ReFS.cs) 与 [`CloneDirectory`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ReFS.cs) 均接受 `CloneOptions` 与 `CancellationToken`，并在 `CloneReport` 中报告**实际发生的** `ClonedBytes`、`CopiedBytes`、`Files`、`Directories`、`Links` 与 `ReferenceLimitFallbacks`（非估算节省量）。

| `CloneMode` | 行为语义 |
| --- | --- |
| `Auto` *(默认)* | 同卷支持时执行块克隆/reflink；不支持、跨卷或触发 ReFS 引用上限（Error 347）时自动回退物理字节复制。其余真实 I/O 异常直接抛出。 |
| `RequireBlockClone` | 要求平台支持原生克隆并禁止在克隆请求失败时静默回退。Windows 上空文件、小于簇的文件和未对齐尾部仍无法共享整簇；Linux/macOS 上小于 `max(cluster, SmallFileBytes)` 的文件物理复制，达到阈值的整文件克隆。 |
| `PhysicalCopy` | 即使处于 ReFS/btrfs 也显式物理复制（用于轮换热源文件或彻底隔离物理区）。 |

常用调优选项（定义于 [`CloneOptions.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/CloneOptions.cs)）：

- `MaxParallelism`（默认 `min(Environment.ProcessorCount, 8)`）：限制单棵树的目录遍历（含大平铺目录块窃取并行）、复制与校验并发。
- `SmallFileBytes`（默认 `0`）：低于 `max(cluster, SmallFileBytes)` 的文件直接走物理复制快速路径；默认尽可能让满足簇大小的条目走 ReFS 块克隆（Linux/macOS 上达阈值即整文件克隆）。
- `PreserveTimestamps`（默认 `true`）：Windows 上在同一独占输出句柄通过 `FileBasicInfo` 设置时间与属性；一次性短期工作树若不依赖文件 mtime 可设为 `false`。
- `CopyBufferBytes`（默认 `1 MiB`）：并发工作线程共享的顺序物理复制缓冲上限；大文件物理复制会在 Windows 上预分配长度。
- `CollectTimings`：收集分阶段墙钟耗时与工作线程累计耗时（吞吐敏感路径建议保持关闭）。

---

## 3. 路径、链接、重映射与可选保真度

1. **目录与进程隔离要求**：`CloneDirectory` 要求目标父目录存在、目标目录本身**不存在**、源与目标不互相包含（`NoLinks` 校验真路径，不使用符号链接或联接作为树根路径）。克隆期间保持源静止、目标独占。失败或取消时会清理自己建出的部分目标；进程被强杀可能留下未完成目录。
2. **符号链接与联接处理**（[`TreeLinks.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/TreeLinks.cs)）：永远不跟随重解析点；树内绝对链接映射到新目标树，树内相对链接保持相对，指向树外的外部目标保持原指向（外部目录仍可访问外部位置）。
3. **分阶段改名后的链接修正**：若先复制到临时目录再原子 `Directory.Move`，可在复制时传 `Links = new LinkMapping(sourceRoot, eventualDestinationRoot)`，或在搬移后调用 `ReFS.RebaseLinksAfterMove(newRoot, previousRoot)` 并行原地重绑内部绝对链接（不跟随目标）。
4. **同树硬链接与目录元数据保真**（[`Fidelity.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/Fidelity.cs)）：普通 `CloneDirectory` 绝不共享可写硬链接；如确需复刻源树内部的硬链接组、目录时间戳及 Unix 目录权限模式，使用 `ReFS.CloneDirectoryFidelity(..., fidelity: new FidelityOptions { ... })`：
   - `FidelityHardLinks.Preserve`（默认）在重建失败或成员在复制期间变化时保留独立副本并计数（`HardLinkCopiesKept`、`HardLinkIdentityFailures`、`HardLinkUnavailableReason`）；`Require` 则严格失败退出。
   - **绝不**在源树与目标树之间、或两次克隆调用之间建立硬链接；所有新建立的硬链接均经平台文件身份二次核对后通过同目录临时名安全替换。

---

## 4. 部分克隆、USN 增量镜像与并行删树

- **静态筛选与子树补齐**（[`PathSelection.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/PathSelection.cs)、[`Materialization.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/Materialization.cs)）：
  - `Include` / `Exclude` 支持段内 `*`/`?` 与跨段 `**`；`Exclude` 优先级高于 `Include` 且完全不打开被排除子树。
  - 先以部分列表调用 `CloneDirectory`，后续再按需调用 `ReFS.MaterializeSubtree(source, partialCopy, "assets")` 补克隆特定子目录（内部绝对链接在目标落地前可能暂时悬空）。`SyncDirectory` 始终同步完整目录并拒绝筛选模式。
- **增量镜像 `SyncDirectory` 与 `SyncTracker`**（[`SyncTracker.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/SyncTracker.cs)、[`ChangeJournal.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ChangeJournal.cs)）：
  - 同 ReFS 卷上复⽤同一 `SyncTracker` 实例：首次扫描建立双端 FileId/ParentId 基线；后续通过 USN V3 记录收窄为脏文件与受影响父目录。设置 `VerifyContents = true` 对同长文件逐字节校验。
  - 可选 `new SyncTracker { UseJournalNames = true }` 在具有权限时尝试只读命名卷句柄以在新增/删除/重命名后按名定位（失败自动退回无特权日志或全量验证，绝不自动提权）。
  - **`UsnCursor.MaximumSize` 关键规范**：持久化自定义游标时务必保存完整 `UsnCursor`（包含 `MaximumSize`）。ReFS 扩容/调小日志容量时可能**在不改变 `JournalId` 的情况下重置 USN 序号**；发现缺失、大小变化或断链即安全回退全量校验。`ReadUsnChanges` 单批最多物化 1,000,000 条记录。
- **并行删树 `DeleteDirectory`**：自底向上分层并行删除；Windows 上使用 POSIX 删除语义并在权限允许时忽略只读属性；不跟随任何符号链接或 Junction。

---

## 5. 清单比对、基线封存、来源轮换与 `ContentStore`

- **树清单与比对**（[`TreeManifest.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/TreeManifest.cs)）：`ReFS.CaptureManifest(root, hashContents: true)` 支持保存/加载同平台清单并用 `CompareDirectory` / `Compare` 跳过目录哈希相同的子树（元数据比较不区分同长同 mtime 原地改写，需严苛检测请传 `hashContents: true`）。
- **轻量封存**（[`BaselineSeal.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/BaselineSeal.cs)）：`SealDirectory(source, sealFile)` / `UnsealDirectory` 在源目录外记录可写文件列表并将源置为只读以防误写（不改变 ACL，不防删除/清属性或通过硬链接写入）。
- **高扇出克隆轮换**（[`RotatingCloneSource.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/RotatingCloneSource.cs)）：当同一不可变基线将被克隆接近 Windows ReFS **~8,175** 物理引用上限时，`RotatingCloneSource(..., rotateAfter: 8000)` 自动轮换并校验新物理副本（与 Error 347 `Auto` 回退互补）。
- **整文件去重仓库 `ContentStore` v1**（[`ContentStore.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ContentStore.cs)，格式 `FuFuReFS/1/SHA256`）：
  - `Import(source)` 导入整树；`OpenTree(id)` **无需物化目录**即可用 `OpenRead(relPath)` 直接流式读取文件；`Materialize(id, dst, options)` 支持筛选与 `VerifyContents`；`Remove(id)` 与 `CollectGarbage()` 在带超时的排他锁下按活跃清单回收未引用对象。
