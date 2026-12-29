# fsnotify

English | [简体中文](README.zh-CN.md)

Zero-dependency, pure-[Lin](https://github.com/linlang-dev/lin) cross-platform polling file watcher with streaming FNV-1a 64-bit content hashing, symlink protection, path-traversal defense, and a pure Sans-IO snapshot differ.

## Features

- **100% `[pure]` & zero external dependencies**: no `std.ffi`, `@Extern`, `@Link`, `unsafe`, or external shell commands; consistent behavior across Linux, macOS, and Windows.
- **Content-accurate change detection**: because `std.fs.Metadata` does not expose `mtime`, regular files up to `WatchLimits.maxHashFileBytes` are fingerprinted with a streaming FNV-1a 64-bit `contentHash` (same-size edits are detected accurately). Larger files fall back to `size`-only comparison (`contentHash == 0`) to prevent OOM.
- **Event debouncing & hash-based rename correlation (`src/debouncer.lin`)**: `EventDebouncer` (`New`, `WithConfig`, `Push`, `PushBatch`, `FlushReady`, `FlushAll`, `NextDeadlineNanos`) coalesces burst events over bounded windows, while `CorrelateRenames` / `CorrelateRenamesDetailed` (`RenamedPair`) match remove+create pairs sharing identical content hashes.
- **Gitignore-style filtering (`src/filter.lin`)**: `WatchFilter` (`FromPatterns`, `FromGitignore`, `AddRule`, `IsIgnored`, `FilterEvents`) and `GlobMatch` support wildcard and negation-aware ignore rules.
- **Pluggable `WatchBackend` DIP layer (`src/backend.lin`, `src/backend_polling.lin`)**: `WatchBackend` trait with default `PollingBackend` and `FilteredEventPipeline` (`PollBackend`, `Ingest`, `FlushReady`, `FlushAll`).
- **Sans-IO core**: `DiffSnapshots`, `ValidatePathString`, `ValidateEntryName`, `IgnoreFilter`, `CoalesceEvent`, and `Fnv1a64*` have zero filesystem, clock, or thread dependencies and compile cleanly on all targets (including `wasm32` and `js`).
- **Defense in depth**: `fs.Lstat` blocks symlink roots by default (`followSymlinks: false`) and skips inner symlinks without following cycles; rejects empty paths, NUL bytes, ASCII control characters, and `..` traversal segments; strictly enforces `maxWatches`, `maxTrackedFiles`, `maxDepth`, `maxEventsQueue`, and `maxHashFileBytes`.
- **Thread-safe `Watcher`**: boxed `^WatcherState` guarded by a sibling `Channel[Bool](1)` lock; filesystem IO runs outside the lock; `Start()` delivers events over a bounded `Channel[WatchEvent]` with optional `debounceMs` coalescing and `<500ms` shutdown on `Close()`.

## Requirements

- Lin `>= 0.22.0`

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/fsnotify" = "0.1.4"
```

Deterministic polling with `PollOnce`:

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

Background watching with `Start`:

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

## Public API Overview

| Symbol | Purpose |
| --- | --- |
| `WatchErrorKind` | `InvalidPath`, `NotFound`, `SymlinkBlocked`, `LimitExceeded`, `Closed`, `Io` |
| `WatchError` | `{ kind: WatchErrorKind; message: String }` |
| `EventKind` | `Create`, `Modify`, `Remove`, `Rename` |
| `WatchEvent` | `{ path: String; kind: EventKind; isDir: Bool; size: I64; contentHash: U64 }` |
| `WatchLimits` | `maxWatches` (128), `maxTrackedFiles` (50000), `maxDepth` (32), `maxEventsQueue` (4096), `maxHashFileBytes` (16777216) |
| `WatchOptions` | `recursive`, `pollIntervalMs`, `debounceMs`, `followSymlinks`, `ignoreNames`, `limits` |
| `FileSnapshot` | `{ path: String; isDir: Bool; size: I64; contentHash: U64 }` |
| `DiffSnapshots(prev, next)` | Pure Sans-IO diff returning sorted `List[WatchEvent]` (zero allocs/sorting on identical snapshots) |
| `Watcher` | `New(opts)`, `Add(root)`, `Remove(root)`, `PollOnce()`, `Start()`, `Close()` |
| `IgnoreFilter` | `New(ignoreNames)` (linear scan for `<= 8` names, `Set[String]` for larger lists), `IsIgnored(name)` |
| `Fnv1a64Init` / `Fnv1a64Update` / `Fnv1a64Bytes` | Streaming `@NoGC` FNV-1a 64-bit hash helpers |
| `ValidatePathString` / `ValidateEntryName` / `NormalizeWatchPath` | Strict path and traversal validation |
| `CoalesceEvent(prev, next)` | Debounce window event coalescing |
| `EventDebouncer` / `CorrelateRenames` / `CorrelateRenamesDetailed` / `RenamedPair` | Bounded time-window debouncer and content-hash rename pair correlation (`src/debouncer.lin`) |
| `WatchFilter` / `GlobMatch` | `.gitignore`-style rule filtering (`FromPatterns`, `FromGitignore`, `IsIgnored`, `FilterEvents`) (`src/filter.lin`) |
| `WatchBackend` / `PollingBackend` / `FilteredEventPipeline` / `PollBackend` | Pluggable watch backend DIP trait and filtered/debounced pipeline (`src/backend.lin`, `src/backend_polling.lin`) |

## Security & Limits

- **Symlinks**: Uses `fs.Lstat`. With `followSymlinks: false` (default), symlink roots fail with `.SymlinkBlocked` and inner symlinks are skipped without recursing or hashing targets. When `followSymlinks: true`, visited targets are tracked to block symlink cycles with `.SymlinkBlocked`.
- **Path validation**: Rejects empty paths, NUL (`\0`), ASCII control characters (`< 0x20` or `0x7F`), and `..` path traversal segments before lexical normalization.
- **Hard budgets**: `maxWatches`, `maxTrackedFiles`, `maxDepth`, `maxEventsQueue`, and `maxHashFileBytes` are enforced before unbounded growth. Files growing past `maxHashFileBytes` mid-read stop hashing early and fall back to `contentHash = 0`.
- **Channel backpressure**: Background delivery uses non-blocking `TrySend` into a bounded `Channel[WatchEvent]` sized to `maxEventsQueue`, so a slow consumer never deadlocks `Close()`.

## Known Limitations

- **Polling backend (no OS kernel push yet)**: Because this package is 100% pure Lin without FFI, detection uses periodic directory scanning and streaming FNV-1a 64-bit hashing rather than `inotify` / `kqueue` / `ReadDirectoryChangesW`.
- **`EventKind.Rename`**: `DiffSnapshots` emits `.Remove` and `.Create` for raw snapshot diffs; pass events through `CorrelateRenames` / `CorrelateRenamesDetailed` or `EventDebouncer` (with `correlateRenames: true`) to pair matching content hashes into rename events.
- **Files larger than `maxHashFileBytes`**: Same-size content edits to files exceeding `maxHashFileBytes` (default 16 MiB) are not detected; size changes still trigger `.Modify`.
- **Ignored directory matching**: `Watcher`'s built-in `ignoreNames` matches exact entry basenames; use `WatchFilter` (`FromGitignore` / `FromPatterns`) and `FilteredEventPipeline` for glob and `.gitignore`-style matching.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`):

| Benchmark | `0.1.3` Baseline | `0.1.4` Optimized | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDiffSnapshots10kNoChange` | `1.2 ms` | `680.2 us` | `1.76x` | `0 B` | `0` |
| `BenchDiffSnapshots1k` | `144.9 us` | `83.5 us` | `1.74x` | `11.6 KB` | `8` |
| `BenchPollSmallDir` | `122.2 us` (`63a`) | `97.2 us` | `1.26x` | `2.7 KB` | `37` |
| `BenchIgnoreFilter1k` | `6.1 us` | `5.6 us` | `1.09x` | `0 B` | `0` |

`DiffSnapshots` tracks matched keys in `prev` to skip the second-pass creation scan whenever `matched == next.Len()` (with early exit once all `next.Len() - matched` creates are found), `IgnoreFilter` pre-filters tiny ignore lists with length + first-byte bitmasks, and `ScanRootInto` reuses a single streaming hash buffer and per-directory prefix across entries.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0
