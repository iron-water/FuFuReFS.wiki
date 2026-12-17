# 3. 逻辑工作区、二进制页索引与紧凑覆盖层

[中文首页](https://github.com/iron-water/FuFuReFS/wiki) · [English Version](https://github.com/iron-water/FuFuReFS/wiki/EN-Logical-Workspaces-and-Compact) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

在许多实际场景中（如 AI 代理批改源码、自动化配置注入、文本重构、仅运行单条外部命令或极大规模文件树查询），为成千上万个根本没被修改的文件每次在盘上物理克隆出实文件夹是不必要的开销。本篇深入介绍 FuFuReFS 提供免物理工作目录工作流的三项核心设施。

---

## 1. 免物化逻辑工作区（`LogicalWorkspace`）与有序 `ChangeSet`

### 会话创建与生命周期
[`LogicalWorkspace.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalWorkspace.cs)

- **`store.OpenLogicalWorkspace(branch)`**：打开并观察一个**已存在的分支**。会话不新建工作目录、不登记磁盘工作区 `.json` 绑定、也不长期占用全局 GC 排他锁（仅以瞬时观察记录最近提交；需要长期锁定某个旧观察基线不被 GC 回收时，务必调用 `store.Pin(genId)`）。
- **`store.CreateLogicalWorkspace(branch, fromGen)`**：从已校验的某一代创建一个新持久化分支（该分支持久化存在于 `heads/` 直到显式调用 `store.DeleteBranch(branch)`），共用同实例已缓存平坦基表以加速高频多分支建枝。
- **并发与刷新规则**：一个 `LogicalWorkspace` 会话设计为单写者模型。其它进程或同进程另一会话推送了新提交到同一分支时，需显式调用 **`session.Refresh()`** 推进观察点。

### 有序事务变更批：`ChangeSet`
[`ChangeSet.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangeSet.cs) · [`ChangePayload.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangePayload.cs) · [`ChangePlan.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangePlan.cs)

可通过 `session.BeginChanges()` 或脱离会话直接使用 `store.BeginChanges(branch, expectedHead)` 发起一次多操作事务提交：

```csharp
var seed = store.Head("main");
using var session = store.CreateLogicalWorkspace("feature-config", seed);
using var changes = session.BeginChanges();

changes.CreateDirectory("config/env");
changes.Write("config/env/prod.json", "{\"port\":8080}\n"u8);
changes.EditText("config/env/prod.json", "8080", "8443");
changes.Copy("config/env/prod.json", "config/env/prod.bak.json");
changes.Move("config/env/prod.bak.json", "config/env/prod.default.json");
changes.RequireUnchanged("package.json"); // 仅配合 CommitIfUnchanged 校验上游依赖未变

changes.Metadata = new CommitMetadata { Caller = "ci-bot", Message = "Update HTTPS port" };

// 提交：Strict CAS 或允许无交集并发前进
var res = changes.CommitIfUnchanged();
```

#### `ChangeSet` 全套可用操作与语义约定

| 操作方法 | 行为规则与前置检查 |
| --- | --- |
| **`Write(path, ReadOnlySpan<byte>)`** | 写入或覆写受跟踪常规文件（父目录须已存在）；调用瞬间立即拷贝传入字节。向未变路径写入字节一致的相同数据时核对后保持原代不制造空提交 |
| **`WriteStream(path, Stream)` / `AppendStream(path, Stream)`** | 从当前流位置读写到 EOF 并立即消耗内容（**不自动关闭**调用方传入的流）。流数据以带自销毁保护的临时池落地暂存至提交或释放 |
| **`ReplaceRange(path, offset, removeLength, replacement)`** | 以零基字节偏移在文件中间做局部保留 + 覆盖/插删。Windows ReFS 上大文件（`>= 8 MiB`）自动用 `FSCTL_DUPLICATE_EXTENTS_TO_FILE` 对齐簇零拷贝拼接原属主区间与新段，随后三路并发 (`Parallel.Invoke(3)`) 完成不可变源文件全校验 + 配方预期 SHA-256 + 独占输出全回读验证 |
| **`EditText(path, oldText, newText, maxBytes = 4 MiB)`** | 要求当前视图下严格 UTF-8 且恰好存在 **1 处**匹配字面字符串，否则拒绝对半截文本猜修改 |
| **`EditAll(path, oldText, newText, maxBytes = 4 MiB)`** | 不重叠全局替换所有精确 UTF-8 匹配项 |
| **`ReplaceLines(path, startLine, lineCount, replacement, maxBytes = 4 MiB)`** | 基于 1 起行号替换指定行范围（行号计入行末终止符 `\r\n` / `\n`，传入新内容需自带目标换行符） |
| **`CreateDirectory(path)`** | 新建受跟踪空目录；父路径不可为文件或重解析点链接 |
| **`Move(from, to)`** | 移动文件或整棵受跟踪目录子树（保留文件 `LogicalId` 连续性）；目标不得已存在；不可移动/覆盖链接或排除项 |
| **`Copy(from, to, overwrite = false)`** | 复制受跟踪文件并生成全新独立 `LogicalId`（非重命名语义）；`overwrite: true` 允许替换已有常规文件 |
| **`Delete(path, recursive = false)`** | 删除文件或目录；非空目录必须显式传 `recursive: true` |
| **`Commit()` vs `CommitIfUnchanged()`** | 一旦调用（包括被取消/失败/冲突）即彻底消耗整批。`Commit` 要求分支严格仍停留在 `ExpectedHead`；`CommitIfUnchanged` 在其它同源分支先推进后，逐一复核本批全部读写路径、源、目标、受影响子树祖先目录以及手动声明的 `RequireUnchanged(path)`——仅当这些范围在远端提交期间均未改动才安全前进并生成新代（基于状态比较而非操作日志重试） |

> **批写入硬件优化（Windows）**：小于 `SmallHashLimit` 的纯内存单段小字面量提交走无逐文件 `FlushFileBuffers` 的独占 `CreateNewWrite` → 句柄内 SHA-256 回读核验 → 单次 `FileBasicInfo` 置只读与时间戳，与 `Checkpoint` 共享同一持久化屏障级别，消除了 ReFS 上百文件并发提交 2×–3× 尾延迟抖动。

---

## 2. 统一工作视图读取与按需实体落地

`LogicalWorkspace` 提供了在**纯逻辑状态**与**实体落地状态**之间无缝切换的统一查询 API（[`LogicalReads.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalReads.cs)、[`WorkspaceQueries.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceQueries.cs)）：

| 方法名 | 逻辑态数据源 | 已取执行目录态数据源 | 核心能力与配额边界 |
| --- | --- | --- | --- |
| `Stat` / `ListDirectory` / `Glob` / `Manifest` / `OpenRead` / `VisitFiles` | 最近一次观察提交（需 `Refresh` 看远端新作） | （传统只读方法始终读逻辑观察代） | `VisitFiles` 在单次索引检验下连读多个文件减少重复查链开销 |
| `CurrentManifest` / `OpenCurrentRead` / `ReadBytes` / `ReadLines` / `ListDirectoryPage` / `GlobPage` / `Grep` / `FindText` | 观察提交（启用 `UsePageIndex` 走二进制页） | **实时工作目录盘面**（调用前先暂停外部写者） | 带确定性排序游标 `WorkspaceDirectoryCursor` / `WorkspaceGlobCursor` / `WorkspaceGrepCursor`（换条件或分支变化须重开游标）；`Grep` 支持正则超时、`Multiline`、前后上下文行、`MaxMatches`、`MaxFileBytes`、`MaxBytesScanned` 与跳过统计 |
| `WriteCurrent(path, bytes)` | 以严格 CAS 立即生成一次单文件逻辑提交 | 以同目录原子改名替换工作文件（不直接发布） | — |

### 切换到执行目录与交接方法

```csharp
// 需要跑构建或外部测试脚本时再按需把目录实体落地到盘上
string dir = session.GetExecutionRoot(@"R:\exec-42");
// ... 在 dir 下运行外部构建与测试工具并保证退出且关闭句柄 ...

// 方式 A：检查点并提交发布（失败时目录保留打开供检查冲突）
var pub = session.PublishExecution();
if (pub.Published && pub.WorkspaceUpdateError == null)
    session.DiscardExecution(); // 销毁目录（若已注册 Reuse 则归还复用池），会话恢复为纯逻辑态！

// 方式 B：若分支已注册 EnableWorkspaceReuse，同一路径连跑下一轮时一步丢弃本地残余并重置至当前分支头
session.ReforkExecution();

// 方式 C：把当前工作区移交为标准 Workspace 句柄执行显式合并、RefreshFrom 或恢复
Workspace rawWs = session.TakeWorkspace();
```

---

## 3. 可丢弃二进制页索引（`PagedIndex` v3）与稀疏提交

在拥有 10 万至 30 万文件的超级代码库上，一旦跨进程重开 `SnapshotStore` 或条目数超出内存 `ReadIndexCacheEntries` 预算，每次读单文件或提交一处改动的传统路径必须流式解压整份历史清单链并重建数十万个对象的内存树。

开启 `new StoreOptions { UsePageIndex = true }` 并对目标代建好页索引后，这一开销被彻底打通（[`PagedIndex.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/PagedIndex.cs)、[`PagedIndexBinary.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/PagedIndexBinary.cs)）：

```csharp
var store = SnapshotStore.Open(@"R:\big-repo", new StoreOptions { UsePageIndex = true });
var head = store.Head("main");

// 构建页索引（同增量链新提交自动增量复用未变页）
PageIndexReport idx = store.BuildPageIndex(head);
Console.WriteLine($"Pages={idx.Pages}, Shared={idx.SharedPages}, Rewritten={idx.RewrittenPages}");

// 以下全部逻辑查询与稀疏修改均按需只读涉事叶页（无需加载整树清单！）
using var ws = store.OpenLogicalWorkspace("main");
var snippet = ws.ReadLines("src/Core/Parser.cs", startLine: 1, maxLines: 50);
var dirPage = ws.ListDirectoryPage("src/Core", pageSize: 100);
```

### 技术细节与绝对安全回退契约
1. **双格式自动兼容**：条目数 **< 1,024** 时保持 JSON v2（`PageFormat = 2`），条目数 **≥ 1,024** 自动编码成前缀路径压缩、定长二进制字段存储的 **二进制 v3 页格式**：
   - 根清单文件 `<gen>.root`（魔数 `FFPG\x03`）：记录总条数、清单证明摘要 `Proof[]`、每片叶子的上界围栏路径 `Fence.Last`、页哈希及 `TreeHash`/`DirsDigest`/`FileCount`/`LogicalBytes`。
   - 叶文件 `<sha>.leaf`（魔数 `FFPL\x03`）：每页默认至多 256 项，按 `(父目录, 完整路径)` 严格序排列并附带全字节 SHA-256 校验。
   - 目录哈希边车 `<sha>.dirs`（魔数 `FFPD\x03`）：支撑与 `TreeManifest.RootHash` 逐比特对齐。
   - 相较 JSON v2，二进制 v3 索引**磁盘体积缩小约 3.9×**，30 万树冷重开首读与 1 文件稀疏提交加速可达**数十倍至百倍**。
2. **已接入范围**：不仅 `Stat` / `OpenRead`，现已全线接入 `ListDirectory` / `ListDirectoryPage` / `Glob` / `GlobPage` / `ReadBytes` / `ReadLines` / `CreateLogicalWorkspace` 以及稀疏文件修改的 `ChangeSet.Commit`（`ChangePlan` 仅按涉事路径懒加载叶并写回新页）。
3. **可丢弃零风险保障**：页索引存放在 `locks/pages-v1/`，**绝对不参与 GC 保活**，调用 `store.DropPageIndexes()` 即可安全清空；每次读取先核验根摘要、压缩清单链摘要 `Proof` 匹配，若发现任一页缺失、篡改、截断、围栏乱序，或遇到目录整体改名/删除/超出预算等无法稀疏处理的情形，立即静默安全回退到标准 v2 清单重放（语义错误如文件不存在、路径越权等绝不吞没）。

---

## 4. 紧凑草稿覆盖层：`CompactWorkspace`、`SmallPackStore` 与 `ExtentStore`

当工作区所在的磁盘**不支持写时复制**（如普通 Windows NTFS、Linux ext4、或跨盘移动操作），或者任务包含“上万个极小源文件的高压缩存储”与“数百 MiB 大文件反复局部只改几 KiB 而不希望每轮复制与重算全盘数据”时，`CompactWorkspace`（[`CompactWorkspace.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CompactWorkspace.cs)）是专为长周期私有草稿打造的独立覆盖层（磁盘标识 `FuFuReFS.Compact/1`）：

```csharp
store.Pin(basis); // 在长周期草稿期间固定基线防 GC 删去底盘数据
var compact = store.OpenCompactWorkspace("main", basis, @"D:\private-compact-draft");
var draft = compact.Head(); // 无锁原子读取受校验的指针与 CAS Revision 令牌

// 1) 完整结构目录变更操作（CreateDirectory / Move / Copy / Delete）
draft = compact.CreateDirectory(draft.Revision, "docs");
draft = compact.WriteBatch(draft.Revision, [
    new("docs/intro.md", "Welcome\n"u8.ToArray()),
    new("docs/spec.md", "Draft spec\n"u8.ToArray())
]);
draft = compact.Move(draft.Revision, "docs/intro.md", "docs/readme.md");
draft = compact.Copy(draft.Revision, "docs/readme.md", "docs/readme-bak.md");
draft = compact.Delete(draft.Revision, "docs/spec.md");

// 2) 流式大文件与 FastCDC 局部区间修改
using (var big = File.OpenRead("asset.bin"))
    draft = compact.Write(draft.Revision, "assets/model.bin", big);
using (var patch = new MemoryStream(new byte[4096]))
    draft = compact.ReplaceRange(draft.Revision, "assets/model.bin", offset: 1024 * 1024, remove: 4096, patch);

// 3) 随时读回与导出任意变更后路径
using (var outFile = File.Create("reviewed.bin"))
    compact.CopyTo("assets/model.bin", outFile);

// 4) 一次原子发布进标准 Store v2 分代库并清扫草稿碎片
var pub = compact.Publish(draft.Revision);
var cleaned = compact.Collect();
store.Unpin(basis);
```

### 核心组件拆解
- **`SmallPackStore`**（[`SmallPack.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/SmallPack.cs)）：专门处理小文件批量（单条上限 `MaxEntryBytes` 默认 `64 KiB`），按 SHA-256 切片去重并写入只读紧凑 Pack 包；仅在 Brotli 严格压缩得更小时启用压缩（0 字节与 1 字节不压缩），在实盘上较 ext4 原始零散文件簇可省下接近 90% 空间，比未压缩 Store v2 小文件树省近 60% 体积。
- **`ExtentStore`**（[`ExtentStore.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ExtentStore.cs)）：对流式大文件执行内容感知变长分块（FastCDC）。调用 `ReplaceRange` 时**仅对切口附近被破坏的边界重新分块与裁剪切片**，其余海量未变区间直接作为 Extent 切片零复制复用（同时保留整文件 SHA-256 核验链），适合连续多轮中段编辑。
- **双层虚拟投影与并发安全 (`CompactLock`)**：
  - `CompactWorkspace` 在内存将 **`Basis` + 有序 `Operations` 结构变更表 + `Changes` 文件内容覆盖表** 投影为统一一致性视图。因此哪怕先用 `Move` 改名了一棵基线大目录，随后的 `CopyTo` 和 `ReplaceRange` 仍可直接定位原不可变属主精确流式读写或接入 `ExtentStore`；
  - 跨进程安全由 [`CompactLock.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CompactLock.cs) 协调：`Head()` 完全无锁读指针，`CopyTo()` 仅用短暂读锚点保护而不阻塞写入/发布，所有结构变更与发布通过 `Revision` CAS 串行化；`Collect()` 会安全等待在途读锁释放后再清理失活的孤儿 Pack 与 Extent（断电遗留 `draft.tmp.*` 在重开与 GC 后自动回退清除，不伤已提交草稿）。
- **边界声明**：`CompactWorkspace` 聚焦**受跟踪常规文件与目录结构变更**——不负责符号链接/Junction 或 POSIX/Windows 属性位覆盖，也绝不会篡改替换标准 v2 在线属主文件；`Publish(expected)` 提交时严格要求目标分支仍停留在绑定时的 `basis`（若分支已前进需先处理或新建草稿）。
