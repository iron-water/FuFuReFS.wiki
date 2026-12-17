# 逻辑工作区、页索引与紧凑覆盖

[返回首页](https://github.com/iron-water/FuFuReFS/wiki) · [English](https://github.com/iron-water/FuFuReFS/wiki/English) · [源码目录 `src/FuFuReFS.Store`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store)

当任务主要是读取代码、编辑文本、增量更新或局部拼接大文件时，无需一开始就为成千上万个未改文件在磁盘上建出物理副本。`FuFuReFS.Store` 提供三条协同路线的组合：

1. **`LogicalWorkspace` + `ChangeSet`**：直接基于受管 v2 分代做零目录事务读写，需要运行外部命令时再按需切换实体目录。
2. **可丢弃二进制 `PagedIndex` v3**：在 10k–300k+ 大树冷重开或超缓存预算时加速逻辑查询与稀疏 `ChangeSet` 提交，零格式风险。
3. **`CompactWorkspace`（`SmallPackStore` + `ExtentStore`）**：面向非 CoW 卷或长周期独立草稿，支持压缩打包、CDC 大文件切片以及完整的目录/移动/复制/删除树变更操作。

---

## 1. 逻辑工作区（`LogicalWorkspace`）与有序批次（`ChangeSet`）

[`LogicalWorkspace.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalWorkspace.cs) · [`ChangeSet.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangeSet.cs)

```csharp
var seed = store.Head("main");
using var task = store.CreateLogicalWorkspace("job-42", seed);
using var changes = task.BeginChanges();
changes.CreateDirectory("notes");
changes.Write("notes/draft.txt", "state=pending\n"u8);
changes.Copy("notes/draft.txt", "notes/original.txt");
changes.EditText("notes/draft.txt", "pending", "ready");
changes.Move("notes/draft.txt", "notes/status.txt");

var commit = changes.Commit(); // 也可使用 CommitIfUnchanged() 对无交集并发分支跳过整库冲突
if (!commit.Published) Console.WriteLine($"Head moved to {commit.Head}");
```

- **事务写入操作全集**：
  - 内容类：`Write`、`WriteStream`、`AppendStream`（入队即消费流且不关闭调用方流，按需暂存直至提交或释放）、`ReplaceRange(path, offset, removeLength, replacement)`、`EditText`（要求严格单处 UTF-8 匹配，默认 4 MiB 上限）、`EditAll`、`ReplaceLines(startLine, lineCount, replacement)`（按含换行符行语义替换）。
  - 结构类：`CreateDirectory`、`Move`、`Copy(from, to, overwrite)`、`Delete(path, recursive)`（仅允许操作受跟踪常规文件与目录；父目录须先建立；目录操作拒绝符号链接/联接与受保护后代）。
  - 并发检查与审计：`RequireUnchanged(path)`（配合 `CommitIfUnchanged()` 按受影响路径与依赖做精细状态校验而非整枝阻断）以及可选 `Metadata`（`CommitMetadata`）。
- **大文件区间拼接与小文件优化**（[`ChangePayload.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangePayload.cs)）：
  - `< SmallHashLimit` 的纯字面量小写入在 Windows 上走无逐文件 `FlushFileBuffers` 的独占 `CreateNewWrite` → 回读 SHA-256 校验 → 单次 `FileBasicInfo` 封口快路径，与 `Checkpoint` 保持相同持久化语义，大幅降低 100 文件同批写入尾延迟。
  - `>= 8 MiB` 的有源 `ReplaceRange` 先用 `CloneRanges` 对齐簇零拷贝拼接并只写改动段，再并行三路执行完整 SHA-256 验证（不可变源文件全校验 + 配方预期摘要 + 目标回读校验）。

### 统一查询与按需执行目录切换

[`LogicalReads.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/LogicalReads.cs) · [`WorkspaceQueries.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/WorkspaceQueries.cs)

- **统一视图 API**：`Stat`、`ListDirectory`、`ListDirectoryPage`、`Glob`、`GlobPage`、`FindText`、`Grep`（支持正则超时、上下文、文件/页/扫描字节配额与跳过统计）、`Manifest`、`CurrentManifest`、`OpenRead`、`OpenCurrentRead`、`ReadBytes`、`ReadLines`、`VisitFiles`、`WriteCurrent` 与 `PublishAndRelease`。
  - 未物化时读取上次观察提交（调用 `Refresh()` 追平外部提交）；调用 `GetExecutionRoot(dest)` 拿到实体目录后自动切到**现场工作文件**（请先暂停外部写者）。
- **按需物化与回收**：`PublishExecution()`（停止写者后检查点并发布）、`DiscardExecution()`（销毁执行目录或归还注册池并切回纯逻辑会话）、`ReforkExecution()`（在已启用复用池时同路径无间隙重置到当前分支头）或 `TakeWorkspace()`（结束逻辑会话并移交普通 `Workspace` 所有权）。

---

## 2. 可丢弃二进制页索引（`PagedIndex` v3）与稀疏提交

[`PagedIndex.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/PagedIndex.cs) · [`PagedIndexBinary.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/PagedIndexBinary.cs) · [`ChangePlan.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ChangePlan.cs)

开启 `new StoreOptions { UsePageIndex = true }` 并对基线调用 `store.BuildPageIndex(gen)` 后：

- **紧凑二进制编码**：达到 1,024 条目自动写出前缀路径压缩的二进制页格式（`FFPG\x03` 根、`FFPL\x03` 叶、`FFPD\x03` 目录元数据边车），小于阈值保留 JSON v2 页（`PageFormat = 2`）兼容；读取端双格式透明兼容。同代增量构建只重编码改动叶页并复用其余叶页（`SharedPages`）。
- **全链路接入逻辑查询与稀疏提交**：重开进程或超出 `ReadIndexCacheEntries` 预算时，`Stat`、`OpenRead`、`ListDirectory`、`ListDirectoryPage`、`Glob`、`GlobPage`、`ReadBytes`、`ReadLines`、`CreateLogicalWorkspace` 以及稀疏文件修改的 `ChangeSet.Commit` 均可只读取涉事叶页完成操作，无需解压构造整棵 10k–300k 项内存路径表。
- **可丢弃与零信任回退**：页索引仅位于 `locks/pages-v1/`，**不参与 GC 保活**；每次使用前强制校验证据链 `Proof` 中对应压缩清单摘要，并在叶边界/排序/长度被篡改、过时或涉及整目录子树移动删除等复杂提交时**自动静默回退标准 v2 清单重放**。调用 `DropPageIndexes()` 即可安全清除。

---

## 3. 紧凑覆盖层：`CompactWorkspace`、`SmallPackStore` 与 `ExtentStore`

[`CompactWorkspace.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CompactWorkspace.cs) · [`CompactLock.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/CompactLock.cs)

`store.OpenCompactWorkspace("main", basis, privateCompactDir)` 在标准 v2 仓库之外建立私有紧凑草稿区（`FuFuReFS.Compact/1`）：

```csharp
store.Pin(basis);
var compact = store.OpenCompactWorkspace("main", basis, privateCompactDir);
var draft = compact.Head(); // 无锁原子指针读取，含 CAS Revision 令牌

draft = compact.CreateDirectory(draft.Revision, "docs");
draft = compact.WriteBatch(draft.Revision, [new("docs/a.md", "v1\n"u8.ToArray())]);
draft = compact.Write(draft.Revision, "blobs/model.bin", largeStream);
draft = compact.ReplaceRange(draft.Revision, "blobs/model.bin", offset, removeLen, patchStream);
draft = compact.Move(draft.Revision, "docs/a.md", "docs/guide.md");
draft = compact.Copy(draft.Revision, "docs/guide.md", "docs/guide-bak.md");
draft = compact.Delete(draft.Revision, "tmp", recursive: true);

var pub = compact.Publish(draft.Revision); // 转译为标准 ChangeSet 并严格以 basis 提交
compact.Collect();                         // 仅清理由本草稿区产生且已不可达的 Pack / Extent
store.Unpin(basis);
```

- **底层存储双引擎**：
  - `SmallPackStore`（[`SmallPack.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/SmallPack.cs)）：将 `WriteBatch` 小文件（默认 `<= 64 KiB`）按 SHA-256 切片去重后紧凑写入只读 Pack，仅当 Brotli 严格更小时压缩。
  - `ExtentStore`（[`ExtentStore.cs`](https://github.com/iron-water/FuFuReFS/blob/main/src/FuFuReFS.Store/ExtentStore.cs)）：将大文件与区间编辑按内容分块（FastCDC）写入 chunk/extent 配方，支持极低空间的跨版本切片共享，在 ext4/NTFS 等无 CoW 卷上尤其省空间。
- **跨进程锁与并发模型**（`CompactLock.cs`）：`Head()` 无锁读带校验和的原子指针；`CopyTo()` 在读取期间锚定当前引用对象并允许与读写并发；写入与结构修改严格要求匹配 `Revision` CAS 令牌；`Collect()` 等待在途读完成后再精准删除孤儿 Pack/Extent；断电/崩溃残留指针会回滚到上一已提交草稿并由 `Collect()` 清理孤儿数据。
- **边界说明**：`CompactWorkspace` 仅管辖受跟踪目录与常规文件内容变更（**不覆盖**符号链接、Junction 或操作系统权限/扩展属性），亦**绝不会**替换 v2 在线属主文件；`Publish` 在提交前要求分支仍位于 `basis`。
