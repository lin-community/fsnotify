# fsnotify

[English](README.md) | 简体中文

零依赖、纯 [Lin](https://github.com/linlang-dev/lin) 跨平台文件监听库，提供流式 FNV-1a 64 位内容哈希、符号链接防护、路径穿越拦截与纯 Sans-IO 快照差分核。

## 特性

- **100% `[pure]` 零外部依赖**：不含 `std.ffi`、`@Extern`、`@Link`、`unsafe` 或外部子进程，在 Linux、macOS 与 Windows 上行为完全一致。
- **内容级变更检测**：由于 `std.fs.Metadata` 暂不包含 `mtime` 字段，本库对不超过 `WatchLimits.maxHashFileBytes` 的文件执行流式 FNV-1a 64 位哈希（可精确检测**等长内容修改**）；超过上限的大文件自动退回仅比较 `size`（`contentHash == 0`），防止 OOM。
- **事件防抖与基于哈希的重命名关联（`src/debouncer.lin`）**：`EventDebouncer`（`New`、`WithConfig`、`Push`、`PushBatch`、`FlushReady`、`FlushAll`、`NextDeadlineNanos`）支持有界时间窗事件合并；`CorrelateRenames` / `CorrelateRenamesDetailed`（`RenamedPair`）按相同内容哈希匹配删除+新建对。
- **`.gitignore` 风格过滤（`src/filter.lin`）**：`WatchFilter`（`FromPatterns`、`FromGitignore`、`AddRule`、`IsIgnored`、`FilterEvents`）与 `GlobMatch` 支持通配符与忽略规则。
- **可插拔 `WatchBackend` DIP 抽象（`src/backend.lin`、`src/backend_polling.lin`）**：定义 `WatchBackend` trait，并提供默认轮询实现 `PollingBackend` 与组合管线 `FilteredEventPipeline`（`PollBackend`、`Ingest`、`FlushReady`、`FlushAll`）。
- **Sans-IO 纯核心**：`DiffSnapshots`、`ValidatePathString`、`ValidateEntryName`、`IgnoreFilter`、`CoalesceEvent` 与 `Fnv1a64*` 不依赖文件系统、时钟或线程，可直接在 `wasm32` / `js` 等全部目标上编译。
- **默认安全防护**：使用 `fs.Lstat`，默认 `followSymlinks: false` 拒绝符号链接根目录并跳过内部符号链接防环；拒绝空路径、NUL 字节、ASCII 控制字符与 `..` 路径穿越段；严格执行 `maxWatches`、`maxTrackedFiles`、`maxDepth`、`maxEventsQueue` 与 `maxHashFileBytes`。
- **并发安全 `Watcher`**：内部采用堆箱 `^WatcherState` 与同级 `Channel[Bool](1)` 锁，文件扫描与哈希计算均在锁外执行；`Start()` 通过有界 `Channel[WatchEvent]` 推送事件，支持 `debounceMs` 合并与 `Close()` `<500ms` 干净停机。

## 环境要求

- Lin `>= 0.22.0`

## 快速上手

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/fsnotify" = "0.1.4"
```

使用 `PollOnce` 进行确定性轮询：

```lin
import fsnotify

pub fun WatchExample(root: String) -> Unit ! fsnotify.WatchError {
	let opts = fsnotify.WatchOptions{
		recursive: true
		pollIntervalMs: 100
		debounceMs: 50
		followSymlinks: false
		ignoreNames: [".git", ".lin", "node_modules"]
		limits: fsnotify.WatchLimits.Default()
	}
	let w = try fsnotify.Watcher.New(opts)
	defer w.Close()

	try w.Add(root)
	let events = try w.PollOnce()
	for ev in events {
		Println(ev.ToString())
	}
	.Ok(.())
}
```

使用 `Start` 开启后台监听：

```lin
import fsnotify

pub fun WatchBackground(root: String) -> Unit ! fsnotify.WatchError {
	let w = try fsnotify.Watcher.New(fsnotify.WatchOptions.Default())
	defer w.Close()

	try w.Add(root)
	let ch = try w.Start()
	match ch.RecvTimeoutMs(1000) {
		.Ok(ev) => Println(ev.ToString())
		.Empty => {}
		.Closed => {}
	}
	.Ok(.())
}
```

## 公开 API 概览

| 符号 | 说明 |
| --- | --- |
| `WatchErrorKind` | `InvalidPath`、`NotFound`、`SymlinkBlocked`、`LimitExceeded`、`Closed`、`Io` |
| `WatchError` | `{ kind: WatchErrorKind; message: String }` |
| `EventKind` | `Create`、`Modify`、`Remove`、`Rename` |
| `WatchEvent` | `{ path: String; kind: EventKind; isDir: Bool; size: I64; contentHash: U64 }` |
| `WatchLimits` | `maxWatches` (128)、`maxTrackedFiles` (50000)、`maxDepth` (32)、`maxEventsQueue` (4096)、`maxHashFileBytes` (16777216) |
| `WatchOptions` | `recursive`、`pollIntervalMs`、`debounceMs`、`followSymlinks`、`ignoreNames`、`limits` |
| `FileSnapshot` | `{ path: String; isDir: Bool; size: I64; contentHash: U64 }` |
| `DiffSnapshots(prev, next)` | 纯 Sans-IO 快照差分，返回按 `(path, kind)` 排序的 `List[WatchEvent]`（无变更时不分配事件、不排序） |
| `Watcher` | `New(opts)`、`Add(root)`、`Remove(root)`、`PollOnce()`、`Start()`、`Close()` |
| `IgnoreFilter` | `New(ignoreNames)`（`<= 8` 项线性扫描，更多项自动切换 `Set[String]`）、`IsIgnored(name)` |
| `Fnv1a64Init` / `Fnv1a64Update` / `Fnv1a64Bytes` | 流式 `@NoGC` FNV-1a 64 位哈希函数 |
| `ValidatePathString` / `ValidateEntryName` / `NormalizeWatchPath` | 严格路径与穿越校验 |
| `CoalesceEvent(prev, next)` | 防抖窗口事件合并 |
| `EventDebouncer` / `CorrelateRenames` / `CorrelateRenamesDetailed` / `RenamedPair` | 有界时间窗防抖与基于内容哈希的重命名配对（`src/debouncer.lin`） |
| `WatchFilter` / `GlobMatch` | `.gitignore` 风格规则过滤（`FromPatterns`、`FromGitignore`、`IsIgnored`、`FilterEvents`）（`src/filter.lin`） |
| `WatchBackend` / `PollingBackend` / `FilteredEventPipeline` / `PollBackend` | 可插拔监听后端 DIP trait 与过滤/防抖管线（`src/backend.lin`、`src/backend_polling.lin`） |

## 安全与资源预算

- **符号链接防护**：始终先调用 `fs.Lstat`；默认 `followSymlinks: false` 时，符号链接根目录直接返回 `.SymlinkBlocked`，目录内符号链接直接跳过不追踪目标。开启 `followSymlinks: true` 时仍会记录已访问目标，检测循环引用并返回 `.SymlinkBlocked`。
- **路径校验**：在词法规范化前拦截空路径、NUL（`\0`）、ASCII 控制字符（`< 0x20` 或 `0x7F`）以及 `..` 穿越段。
- **硬上限**：严格执行 `maxWatches`、`maxTrackedFiles`、`maxDepth`、`maxEventsQueue` 与 `maxHashFileBytes`。若文件在读取哈希过程中增长超过 `maxHashFileBytes`，立即停止哈希并退回 `contentHash = 0`。
- **有界背压**：后台线程使用非阻塞 `TrySend` 写入容量为 `maxEventsQueue` 的有界通道，消费端缓慢不会阻塞或死锁 `Close()`。

## 已知限制（Known Limitations）

- **纯轮询实现（无内核事件推送）**：为保持 100% 纯 Lin 零 FFI 跨平台可用，当前基于周期性目录扫描与流式 FNV-1a 哈希实现，而非 `inotify` / `kqueue` / `ReadDirectoryChangesW`。
- **`EventKind.Rename`**：原始 `DiffSnapshots` 会发出 `.Remove` 与 `.Create`；可配合 `CorrelateRenames` / `CorrelateRenamesDetailed` 或启用 `correlateRenames: true` 的 `EventDebouncer` 按内容哈希关联为重命名事件。
- **超大文件**：大于 `maxHashFileBytes`（默认 16 MiB）的文件仅通过 `size` 变更触发 `.Modify`，不检测等长原地修改。
- **忽略规则**：`Watcher` 内置 `ignoreNames` 仅精确匹配文件名；如需通配符或 `.gitignore` 语法，请使用 `WatchFilter`（`FromGitignore` / `FromPatterns`）与 `FilteredEventPipeline`。

## 性能基线（Performance Baselines）

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`）下实跑 `lin bench . --samples 5 --time 200ms`：

| 基准用例 | `0.1.3` 基线 | `0.1.4` 优化后 | 加速比 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDiffSnapshots10kNoChange` | `1.2 ms` | `680.2 us` | `1.76x` | `0 B` | `0` |
| `BenchDiffSnapshots1k` | `144.9 us` | `83.5 us` | `1.74x` | `11.6 KB` | `8` |
| `BenchPollSmallDir` | `122.2 us` (`63a`) | `97.2 us` | `1.26x` | `2.7 KB` | `37` |
| `BenchIgnoreFilter1k` | `6.1 us` | `5.6 us` | `1.09x` | `0 B` | `0` |

`DiffSnapshots` 在首遍遍历 `prev` 时统计已匹配键数，在 `matched == next.Len()` 时直接跳过第二遍新增扫描（并在找到全部新增项后提前退出）；`IgnoreFilter` 为小列表预计算长度与首字节位图预筛；`ScanRootInto` 跨文件复用单个流式哈希缓冲并按目录预拼路径前缀，大幅降低轮询分配。

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

Apache-2.0
