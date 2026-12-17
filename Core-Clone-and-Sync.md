# 1. 核心克隆与增量同步（`FuFuReFS`）

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Core-Clone-and-Sync) · [源码目录 `src/FuFuReFS`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS)

`FuFuReFS` 是整个项目最底层的纯 **`.NET 11`（`net11.0`）** 系统库，零第三方 NuGet 依赖，可脱离 `FuFuReFS.Store` 独立使用。它封装了跨平台写时复制（CoW）克隆、并行目录复制与删除、基于 Windows USN 日志的增量同步、同树硬链接重建、清单快照以及单文件粒度的内容寻址仓库 `ContentStore`。

---

## 1. 卷能力探测（`ReFS.Probe`）

在执行拷贝前，可用只读方法 [`ReFS.Probe(path)`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/ReFS.cs) 检查目标路径所在卷的底层 CoW 能力：

```csharp
var caps = ReFS.Probe(@"R:\baseline");
Console.WriteLine(
    $"FS={caps.FileSystem}, Vol={caps.VolumeId}, Cluster={caps.ClusterBytes}, " +
    $"BlockClone={caps.SupportsBlockCloning}, DevDrive={caps.IsDevDrive}, Reason={caps.UnavailableReason}");
```

### `VolumeCapabilities` 字段说明与各平台行为

| 平台 | 探测方式与缓存策略 | `SupportsBlockCloning` 为 `true` 的条件 | 块共享机制 |
| --- | --- | --- | --- |
| **Windows ReFS** | 调用 Win32 卷信息查询；按**已挂载卷 GUID + 序列号 + 标志**缓存不可变能力（重新挂载或格式化卷后即时失效刷新） | 属于 ReFS 且卷报告支持块引用计数（普通 ReFS 与 Dev Drive 均可，不强制 Dev Drive） | 按卷簇大小（如 4 KiB）对齐的 `FSCTL_DUPLICATE_EXTENTS_TO_FILE` 区域克隆 |
| **Linux** | 每次直接检查所在文件系统类型与块大小（[`UnixClone.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/UnixClone.cs)） | 文件系统为 `btrfs`、`bcachefs`、`OCFS2` 或开启 `reflink=1` 的 `XFS` | 整文件 `FICLONE` ioctl（大于等于阈值时整文件共享） |
| **macOS** | 每次直接查询 APFS 挂载特性 | APFS 等支持 `clonefile` 的卷 | 整文件 `clonefile` |
| **NTFS / ext4 / 禁用 reflink 的 XFS / 跨卷** | 只读探测返回 `false`，`UnavailableReason` 标明原因 | 不支持（始终为 `false`） | 无共享，走高速多线程字节物理复制 |

> **安全边界**：`ReFS.Probe` 绝对只读，绝不创建、挂载、启用日志或格式化磁盘。

---

## 2. 单文件与整树克隆模式（`CloneMode`）

- 单文件：`ReFS.CloneFile(source, destination, CloneOptions? options = null, CancellationToken ct = default)`
- 整目录：`ReFS.CloneDirectory(source, destination, CloneOptions? options = null, CancellationToken ct = default)`

两者均返回 `CloneReport`，精确汇报**真实执行**的统计值（而非推测节省量）：
- `Files`、`Directories`、`Links`
- `ClonedBytes`（通过系统写时复制共享的字节）
- `CopiedBytes`（走字节读写的物理复制字节）
- `ReferenceLimitFallbacks`（Windows 上命中 Error 347 后安全转回物理复制的文件数）
- `Rotations` / `RotationBytes` / `SnapshotEntries` / `UsedBlockCloning` / `Timings`

### 三种 `CloneMode`

| 模式 | 适用场景 | 详细行为 |
| --- | --- | --- |
| **`CloneMode.Auto`** *(默认)* | 绝大多数生产与工具流水线 | 同卷支持时执行块克隆/reflink；遇到非 CoW 卷、跨卷、未对齐尾部、低于阈值的小文件，或触发 Windows Error 347（引用上限）时**自动回退为字节复制**。权限拒绝、磁盘满或文件锁定等真实 I/O 异常仍直接抛出。 |
| **`CloneMode.RequireBlockClone`** | 必须验证“真发生底层共享”的场景 | 禁止在卷/文件系统不支持或克隆 API 失败时静默回退物理复制（会直接失败并清理残余）。注意：ReFS 上空文件、小于 1 簇的小文件与非整簇尾部在物理上原本就不能共享整簇，仍走物理拷贝或失败约束按平台规则判定；Linux/macOS 上大于等于 `max(cluster, SmallFileBytes)` 的文件整文件克隆。 |
| **`CloneMode.PhysicalCopy`** | 需要主动摆脱旧源区高引用计数，或测试对照 | 完全跳过块克隆，直接读取并写入新物理块（Windows 上大文件自动预分配以减少碎片）。 |

---

## 3. `CloneOptions` 全参数详解

[`CloneOptions.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/CloneOptions.cs) 中的全部公开配置：

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `Mode` | `CloneMode.Auto` | 克隆策略（`Auto` / `RequireBlockClone` / `PhysicalCopy`） |
| `SmallFileBytes` | `0` | 物理复制阈值上限。Windows ReFS 上至少小于 `ClusterBytes` 的文件必定物理复制；Linux/macOS 上阈值为 `max(cluster, SmallFileBytes)`。提高此值是用额外空间换取避免小文件走克隆元数据，调整前请按实际文件树实测 |
| `MaxParallelism` | `min(ProcessorCount, 8)` | 遍历、哈希与文件克隆并发线程上限。内部目录遍历配合动态任务窃取以加速大平铺目录 |
| `PreserveTimestamps` | `true` | 复制最后修改时间（Windows 在同句柄 `FileBasicInfo` 中一并设置；若产物为一次性构建树且不依赖 mtime，设为 `false` 可跳过时间写入） |
| `CopyBufferBytes` | `1_048_576` (`1 MiB`) | 物理拷贝阶段每个并发线程使用的池化顺序读写缓冲区大小 |
| `VerifyContents` | `false` | 主要用于 `SyncDirectory` / `ContentStore.Materialize`，强制对大小相同的命中文件做逐字节校验，防范极端的同长同 mtime 原地篡改 |
| `Include` / `Exclude` | `[]` | 相对路径过滤规则（支持 `*`、`?` 与跨目录 `**`；`Exclude` 优先级高于 `Include`；仅用于 `CloneDirectory` 与部分物化，`SyncDirectory` 会拒绝带过滤器的选项） |
| `Policy` | `null` | 高级路径分类回调 `Func<string, EntryPolicy>`（`Track` / `SnapshotOnly` / `Exclude`），供自定义清单与 `SnapshotStore` 使用 |
| `Links` | `null` | 传入 `new LinkMapping(sourceRoot, eventualDestinationRoot)`，用于在先克隆到临时目录再整树 `Directory.Move` 到最终位置时提前重写内部绝对链接 |
| `ManifestSink` | `null` | 在克隆过程中边克隆边构建树清单（如 `new ManifestSink(hashContents: true)`） |
| `Tracker` / `SyncCompare` / `KnownDestination` | `null` / 默认 | 控制 `SyncDirectory` 的 USN 追踪器与目录对比模式（含 `SyncCompareMode.FileId`） |
| `CollectTimings` | `false` | 收集分阶段 `OperationTimings`（枚举/创建/复制/时间戳等墙钟与并发工作时间）；正常高吞吐任务建议关闭 |

---

## 4. 路径规则、链接语义与重定位

1. **目录与独占要求**：
   - `CloneDirectory` 要求目标的父目录已存在、目标目录本身**绝对不存在**，且源和目标互不包含（包括不能通过 `\\?\` 前缀或符号链接绕回同一目录）。
   - 源与目标路径应使用真实路径，不要包含符号链接或 Junction 祖先。克隆期间保持源静止、目标独占；若途中失败或被取消，库会清除自己创建的输出，但若进程被直接强杀（SIGKILL/TerminateProcess），残余未完成目录需调用方自行清理。
2. **符号链接（Symlink）与联接点（Junction）行为**（[`TreeLinks.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/TreeLinks.cs)）：
   - 复制、同步与删除过程**绝不跟随任何重解析点**。
   - **树内绝对链接**：目标指向源树内部的绝对路径，会自动映射成目标树对应的绝对路径（若后续需再搬迁目录，请提前设置 `LinkMapping` 或搬完后调用 `ReFS.RebaseLinksAfterMove(newRoot, previousRoot)` 并行原地修正）。
   - **树内相对链接**：保持原始相对路径文本。
   - **指向树外的外部链接**：保留原有外部指向（因此注意：若目标内存在指向树外目录的链接，外界仍可经其访问外部位置）。
   - Windows 上创建符号链接通常需要系统开启开发者模式或 `SeCreateSymbolicLinkPrivilege`，而 Junction 不需要额外权限。
3. **非原子建树提示**：克隆过程中目标树边建边可见；如调用方要求严格原子发布，应先克隆到同卷临时兄弟目录，再由 `Directory.Move` 原子改名到位。

---

## 5. 可选高保真克隆（`CloneDirectoryFidelity`）

普通的 `CloneDirectory` 出于隔离原则，会把源目录里的多个硬链接复制成目标里相互独立的普通文件。若你的场景必须保留同源硬链接组或目录自身时间/权限，请使用 [`ReFS.CloneDirectoryFidelity`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS/Fidelity.cs)：

```csharp
var report = ReFS.CloneDirectoryFidelity(source, destination,
    options: new CloneOptions { Mode = CloneMode.Auto },
    fidelity: new FidelityOptions
    {
        HardLinks = FidelityHardLinks.Preserve, // Ignore / Preserve / Require
        PreserveDirectoryTimestamps = true,
        PreserveDirectoryModes = true           // Unix 生效
    });

Console.WriteLine($"Groups={report.HardLinkGroups}, Created={report.HardLinksCreated}, KeptCopies={report.HardLinkCopiesKept}");
```

### 保真安全红线
- **只在同一份目标内部折叠硬链接**：绝不在“源树与克隆树之间”或“两次不同调用之间”建立硬链接。
- **成员替换安全性**：每个硬链接组锚定后，通过平台底层 `FileId` 验证并用同目录下临时名替换成员文件，链接失败则保留原独立副本而不破坏已写入文件。
- **`Preserve` vs `Require`**：`Preserve`（默认）在遇到跨分组无法建立、源在拷贝中长度/时间变动、或文件系统不汇报身份时，保留独立副本并计数到 `HardLinkCopiesKept` / `HardLinkIdentityFailures` / `HardLinkUnavailableReason`；`Require` 则在任一硬链接组无法还原时直接整次失败回滚并清空已创建目录。
- **目录时间戳最深层优先**：恢复目录 `mtime` 会修改其修改时间，而建子项又会刷新父目录，因此库严格按目录深度从最深层向浅层回填（永不跟随克隆出来的链接）。

---

## 6. 部分克隆、USN 增量同步与并行删树

### 筛选与按需子树物化（`MaterializeSubtree`）
```csharp
// 先跳过 build 输出，只带回源码与文档目录骨架
ReFS.CloneDirectory(source, work, new CloneOptions
{
    Include = ["src/**"],
    Exclude = ["**/bin/**", "**/obj/**"]
});

// 稍后突然需要某几个子目录，直接补全到位（源基线需保持静止）
ReFS.MaterializeSubtree(source, work, "assets/textures");
```
注意：`MaterializeSubtree` 在 `assets/textures` 物化完之前，原本指向该处的内部绝对链接会暂处于悬空状态；而 `SyncDirectory` 面向整树镜像，会拒绝含 `Include`/`Exclude` 的选项。

### USN 增量同步（`SyncDirectory` + `SyncTracker`）
```csharp
var tracker = new SyncTracker { UseJournalNames = false };
var opt = new CloneOptions { Tracker = tracker, VerifyContents = false };

var r1 = ReFS.SyncDirectory(source, mirror, opt); // 建立双端 FileId + ParentId + USN 基线
var r2 = ReFS.SyncDirectory(source, mirror, opt); // 仅重检日志脏文件或受影响父目录
Console.WriteLine($"Incremental={r2.Tracking?.Incremental}, RecheckedDirs={r2.Tracking?.DirectoriesRechecked}, Fallback={r2.Tracking?.FallbackReason}");
```

- **可选命名卷日志**（`SyncTracker.UseJournalNames = true`）：在拥有权限的进程下，Windows 尝试通过只读命名卷句柄在文件创建/删除/移动后精确按文件名定位，进一步压缩父目录扫描数；权限不足会自动安静退回无特权读取或全量验证（不弹窗不自动提权）。
- **`UsnCursor` 持久化的决定性坑点**（底层原语：`ReFS.GetUsnCursor`、`ReFS.ReadUsnChanges`）：
  - **必须保存完整 `UsnCursor` 结构（包含 `VolumeId`、`JournalId`、`NextUsn` 与 `MaximumSize`）**！
  - ReFS 卷在调整 USN 日志最大容量（resize）时，**可能会在不改变 `JournalId` 的前提下直接归零/重启 USN 编号**。若未核对 `MaximumSize`，旧代码可能误信一个“仍处于范围内”的虚假游标导致漏改动；FuFuReFS 遇到 `MaximumSize` 缺失或变化时一律安全拒绝并回退全量核对。
  - `ReadUsnChanges` 单批最多物化 **1,000,000** 条记录；`SyncTracker` 进程重启、`Reset()`、目录拓扑突变或日志溢出都会安全回退到全面校验。

### 并行安全删树（`DeleteDirectory`）
`ReFS.DeleteDirectory(path, maxParallelism = 0)` 按层自底向上并发删除普通文件与目录；Windows 通过 `SetFileInformationByHandle(FileDispositionInfoEx)` 执行 POSIX 删除并在支持情况下忽略只读属性（Unix 亦清理只读文件/目录权限后删除），**从不穿越或删除符号链接 / Junction 指向的外部目录**。

---

## 7. 清单比对、基线封存、热点轮换与 `ContentStore`

- **不可变树清单 `TreeManifest`**：
  - `var manifest = ReFS.CaptureManifest(root, hashContents: true)` 采集按平台排序的完整目录结构与父子索引，可用 `Save`/`Load` 同平台持久化。
  - `manifest.CompareDirectory(otherRoot)` 与 `manifest.Compare(otherManifest)` 跳过目录摘要一致的整棵子树且无视物理 `FileId`。
- **只读保护 `SealDirectory` / `UnsealDirectory`**：在树外生成可还原记录文件并将普通文件置只读，防误覆盖（非安全 ACL 沙箱，不防故意删改文件或经硬链接写入）。
- **高引用扇出保护 `RotatingCloneSource`**：实测 Windows 11 ReFS 3.14 同一物理簇区最多接受约 **8,175** 个引用。`new RotatingCloneSource(srcFile, stateDir, rotateAfter: 8000)` 自动在计数达到门槛后先校验再物化下一份热物理副本分摊负载（仍建议保留 `CloneMode.Auto` 兜底意外 347 报错）。
- **单文件粒度去重存储 `ContentStore`（格式 `FuFuReFS/1/SHA256`）**：
  - `Import` 按全文件 SHA-256 存入并写发布清单（排他锁有界等待）；
  - `OpenTree(id)` **无需先在磁盘物化整个文件夹**，直接以流式只读读取单文件或获取 `Manifest`（只要打开流前未被移除，流可在运行期间稳健读取；如目录需要被长期保活，在读取期间勿执行 `Remove(id)` + `CollectGarbage()`）；
  - `Materialize(id, dest, options)` 支持 `Include`/`Exclude` 与 `VerifyContents`，内部大扇出热对象自动轮换，拒绝自定义 `Links` 与 `Tracker`；
  - `Remove(id)` + `CollectGarbage()` 仅清理失去所有清单引用的对象。
