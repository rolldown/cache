---
title: Restart Validation
status: proposal
created: 2026-10-31
implementation:
  - https://github.com/rolldown/rolldown/pull/11671
---

# Restart Validation

## Why this is needed

A persistent cache survives a process restart. A file watcher attached to the
process does not observe changes while that process is stopped. Before reusing
cached work, Rolldown needs to check whether its inputs still match.

For example, a plugin transforms `a.ts` using `theme.json`:

```javascript
transform(code, id) {
  this.addWatchFile("theme.json");
  return convert(code, readTheme());
}
```

If `theme.json` changes while Rolldown is stopped, the saved result may be stale
even though `a.ts` has not changed.

Restart Validation is how Rolldown detects such a change.

## Proposed approach

Use content hashes to detect file changes across restarts.

The state of a tracked file is one of two values:

- "missing", if no file exists at the path;
- the content hash of the file, if it exists.

Rolldown reads the file to get its state. In one scan, Rolldown reads each
tracked file once, even if multiple modules depend on it. A module file is
the one exception. See [Changes during a build](#changes-during-a-build).

The persistent scan cache uses the state as an input of its keys. See
[Keys](0002-persistent-scan-cache.md#keys). A file that was created, deleted,
or changed has another state. The key then changes, and the saved result is a
cache miss. Rolldown does not save the state of a file to compare it later.
The only saved fact about a file that Rolldown checks later is whether an
import resolved to a file. See
[a resolved file that is gone](0002-persistent-scan-cache.md#what-a-saved-result-holds).

## Changes during a build

Status: `decided`.

The dependency key of a [saved result](../glossary.md) holds the state of each
[transform dependency](../glossary.md) of the module. The state of a file is
the content hash of the file, or "missing" if no file exists at the path. See
[Proposed approach](#proposed-approach).

A transform dependency can change while a build runs. Without a check, the
code and the dependency key of a saved result can then come from different
contents:

1. A hook reads the file. The code that the hook returns comes from these
   contents.
2. The file changes.
3. Rolldown reads the file to get its state for the dependency key. It gets
   the state of the new contents.
4. Rolldown saves the code under this dependency key. The code comes from the
   old contents, but the dependency key holds the state of the new contents.

In a later build, the file still has the new contents. Its state matches the
dependency key, so Rolldown finds this saved result and reuses it. But the
code in it came from the old contents, so the output is wrong.

**Two reads of one file.** The problem comes from two reads of the same
file:

- The hook's read gives the code. Rolldown does not see this read.
- Rolldown's read gives the state for the dependency key.

Rolldown handles a change of the file in two ways:

- **A change after both reads.** The dependency key and the code come from the
  same contents. A later build gets the state of the changed file, so it does
  not find this saved result.
- **A change between the two reads.** Either read can come first, as explained
  below. The dependency key and the code come from different contents. The
  check of the `mtime`, size, `ctime` and inode, or the `mtime` check, stops
  the save, except in the cases at the end of this section that are not
  detected.

The diagram shows a hook that reads the file before it registers it:

```mermaid
sequenceDiagram
  participant H as Hook
  participant R as Rolldown
  Note over R: The scan starts.
  H->>H: Reads theme.json.<br/>The code that it returns comes from these contents.
  Note over H,R: A change here: the dependency key and the code<br/>come from different contents.<br/>The mtime check stops the save<br/>if the change gives a newer mtime.
  H->>R: this.addWatchFile("theme.json")
  R->>R: Calls stat on theme.json: notes its mtime, size, ctime and inode.
  Note over H,R: A change here changes one of these values.<br/>Rolldown saves nothing.
  R->>R: After the scan: reads theme.json, then calls stat again.<br/>Are the four values the same?<br/>Is the mtime plus the precision<br/>later than the start of the scan?
```

**When Rolldown gets the state.** A file is registered in one of two ways:

- a `load` or `transform` hook calls `this.addWatchFile`;
- Rolldown adds the file itself, as it does for the tsconfig of a module.

The dependency key of the saved result uses the state that the file has when
it is registered. If the scan already read the file, Rolldown uses the state
from that earlier read. See [Proposed approach](#proposed-approach). For
example, a lookup has already read the file to compute the dependency key.

If the scan has not read the file yet, Rolldown does not read it at the
registration. The registration runs on the thread of the hook, which for a
JavaScript plugin is the JavaScript thread. A read and hash of a 4 KiB file
costs about 30 µs, and a stat about 1.5 µs. For example, `@tailwindcss/vite`
registers every file that it scans, in each CSS transform. With 2000 files,
reads would block the JavaScript thread for about 60 ms each time.

So at the registration, Rolldown does not read the contents of the file. It
calls `stat` once, and notes four values of the file:

| Value | What it is | Why Rolldown notes it |
| --- | --- | --- |
| `mtime` | The modification time: the time of the last write to the contents. | A normal write gives a new `mtime`. But a program can set the `mtime` to any value, for example back to the old one. |
| Size | The length of the file in bytes. | A write that changes the length shows here, also when the `mtime` was set back. |
| `ctime` (Unix only) | The change time: the time of the last change to the file, to its contents or to its attributes. It is not the creation time. | Every write gives a new `ctime`, also a write that sets the `mtime` back, and no program can set the `ctime` back. So it shows a write that keeps both the old `mtime` and the size. |
| Inode (Unix only) | The number that the file system gives to the file. | Some tools write a new file and rename it over the old path. The path then has another file with another inode. |

If nothing is at the path, Rolldown notes that. Another module that registers
the same file later in the scan uses the same four values, also when the scan
read the file in the meantime. After the scan, Rolldown reads the contents of
the file, or uses the state from a read after the registration. Then it calls
`stat` again:

- All four values are the same. The file has the contents that it had at the
  registration, and the dependency key uses the state from this read.
- One of them is different. The file changed after the registration, and
  Rolldown saves nothing for the module.

Two limits:

- Rust's standard library gives no `ctime` and no inode on Windows and on
  WASI. So there, Rolldown compares only the `mtime` and the size, and a write
  that keeps both the old `mtime` and the size is not seen.
- On Linux, the `ctime` comes from the same coarse clock as the `mtime`, so
  two writes in one tick can have the same `ctime`.

So Rolldown's read can come before or after the hook's read:

- **The hook reads the file first.** A change between the two reads gives the
  dependency key the state of the new contents and the code of the old
  contents. A later build with the new contents would reuse the wrong code.
- **Rolldown gets the state first.** This happens when the hook registers the
  file before it reads it, as in the example in [Why this is
  needed](#why-this-is-needed). It also happens when the scan already read the
  file. When Rolldown noted the `mtime`, size, `ctime` and inode at the
  registration, a change after the registration changes one of them, so
  Rolldown saves nothing. When the scan
  already read the file, a change between the two reads gives the dependency
  key the state of the old contents and the code of the new contents. A later
  build with the new contents does not find this saved result. Only a later
  build in which the file has the old contents again, for example after an
  undo or a `git checkout`, would reuse the wrong code.

**The `mtime` check.** Before Rolldown saves anything for a module, it
compares the modification time (`mtime`) of each transform dependency of the
module with the time when the scan started. Rolldown adds the precision of
the file system's timestamps to the `mtime`. If the sum is later than the
start of the scan, Rolldown saves nothing for the module. When the change
gives the file a newer `mtime`, this stops the save in both orders above.

For example, Vite's CSS plugin first compiles a Sass file. Sass reads the
files that this file imports. Vite registers these files only after the
compilation ends, so the hook reads each file first. A change to one of
these files after Sass reads it and before Vite registers it is a change
between the two reads. The `mtime` check stops this save.

Rolldown estimates the precision as webpack's `applyMtime` does. See
[Timestamp safety windows](#timestamp-safety-windows). The precision starts
at 2 seconds. Each `mtime` that Rolldown reads can lower it:

- to 1 second, if the `mtime` is not a multiple of 2 seconds;
- to 100 ms, if it is not a multiple of 200 ms;
- to 10 ms, if it is not a multiple of 20 ms;
- to 1 ms, if it is not a multiple of 2 ms.

**Clock lag.** Some file systems take the `mtime` from a clock that moves
only once per tick. This clock lags the system clock that gives the start of
the scan:

- NTFS on Windows: up to one clock tick, often 15.6 ms.
- Linux: up to one jiffy, 1 to 10 ms. Before 6.13 every file system takes the
  `mtime` this way. From 6.13, multigrain timestamps give a precise `mtime`
  only when the file was queried after its last change.

These `mtime` values are not round numbers, so the precision estimate goes
down to 1 ms and does not cover the lag. A change in the first milliseconds of
a scan can then get an `mtime` before the start of the scan. So Rolldown takes
the start of the scan as 20 ms before the real start. A file that changed in
the 20 ms before the scan also stops the save, and the next build saves the
result.

For example, the scan starts at 12:00:00.000. A hook rewrites `theme.json` at
12:00:00.003. NTFS gives it the time of the last tick, 11:59:59.990. With 1 ms
precision, 11:59:59.991 is before 12:00:00.000, so without the 20 ms the save
is not stopped. With the 20 ms, the scan starts at 11:59:59.980, and the save
is stopped.

**The module file.** The `mtime` check also covers the module file when a
`load` hook gives its code. The module key holds the content hash of the
module file, unless its path matches `assumeUnchanged`. See [Files under
`assumeUnchanged`
paths](0002-persistent-scan-cache.md#files-under-assumeunchanged-paths). When
Rolldown loads the module itself, it reads the file once and uses the same
contents for the module key and for the code. It reads the module file again
even if the scan already read it as a transform dependency of another module.
This way the module key and the code come from one read. A module that
registers the file later uses the state from this read.

When the path does not match `assumeUnchanged` and a `load` hook gives the
code, the file is read two times:

1. Rolldown reads the file before any hook runs, to compute the module key.
2. The `load` hook reads the file again by itself. The code comes from this
   read.

Rolldown reads the file first, as in the second order above. If the file
changes between the two reads, the `mtime` check stops the save. If the
change does not give the file a newer `mtime`, only a later build in which
the file has the old contents again would reuse the wrong code.

**Example.** The `transform` hook of `a.ts` reads the old contents of
`theme.json`, so the code that it returns comes from the old contents.
Before Rolldown saves anything for `a.ts`, the user writes new contents to
`theme.json`. The `mtime` of `theme.json` is then later than the start of the
scan, so Rolldown saves nothing for `a.ts`.

**The two cases below assume that the write did not give `theme.json` a newer
`mtime`.** The contents changed, but the `mtime` does not show it. For
example, the write kept the old `mtime`, as in verification case 5. Then the
`mtime` check does not stop the save, and the outcome depends on when the
write comes:

- The hook reads `theme.json` and registers it, and Rolldown notes its
  `mtime`, size, `ctime` and inode. Then the user writes the new contents,
  before the scan ends. After the scan, the `ctime` of `theme.json` is
  different, so Rolldown saves nothing for `a.ts`. On Windows and on WASI,
  Rolldown has no `ctime`, and a write that also keeps the size gives the same
  `mtime` and size. Then the dependency key holds the state of the new
  contents, and the code comes from the old contents. This is the third case
  in the list below.
- The hook reads `theme.json`. Then the user writes the new contents. Then the
  hook registers `theme.json`, and Rolldown notes its `mtime`, size, `ctime`
  and inode for the first time in this scan. The dependency key holds the state of the new contents,
  but the code comes from the old contents. A later build finds this saved
  result and reuses it, which is wrong. This is the second case in the list of
  cases that are not detected, below.

**What a wrong `mtime` can do.** The `mtime` decides only one thing: whether
Rolldown saves anything for the module. The dependency key holds the state of
each file, not its `mtime`, and a lookup reads the files. So a wrong `mtime`
never makes the cache worse than it would be without the `mtime` check:

- An `mtime` that is too old does not stop the save. The outcome is the same
  as without the `mtime` check.
- An `mtime` that is too new makes Rolldown skip a save. The next build runs
  the hooks again.

The timestamp check in [Future work](#future-work) uses the `mtime` in a
different way. It would treat a file as unchanged when its `mtime` and size
match, and skip reading it. Future work says why that check must be opt-in.

These cases are not detected:

- A transform dependency that exists when a hook reads it and is deleted
  before it is registered. Its state is "missing", and it has no `mtime` to
  compare. A deletion after the registration shows, because the file is no
  longer at the path.
- A change between the two reads, when the write does not give the file a
  newer `mtime`: when the hook reads the file first, or when the scan read the
  file before the hook did. In the second order, this gives a wrong result
  only if the file later gets the old contents again. When Rolldown noted the
  `mtime`, size, `ctime` and inode at the registration, the `ctime` shows the
  change, except in the case below.
- On Windows and on WASI, a write after the registration that keeps both the
  old `mtime` and the size of the file. Rolldown has no `ctime` there. On
  Linux, such a write in the same clock tick as the change before it.
- A file on a network file system, such as SMB or NFS, gets its `mtime` from
  the clock of the server. A server clock that is more than 20 ms behind can
  hide a change during the scan.

## Research: bundlers and task executors

These observations describe the inspected implementations, not guarantees for
every release or file type. Bazel is included as a build-system reference.

| System | Restart validation | Tradeoff |
| --- | --- | --- |
| webpack | Dependency snapshots. Module snapshots default to timestamps in development and timestamps plus hashes in production. Uses a safety window for timestamp precision. | Passing timestamp checks avoid content reads, but rely on timestamp behavior. |
| Turbopack | File reads are session-dependent tasks. A new session rereads files and compares results against persisted hashes. | Reads inputs again; unchanged results can avoid downstream recomputation. |
| Parcel v2 | Saves a watcher snapshot and queries changes since that snapshot. FSEvents and Watchman provide historical queries; traversal backends compare paths and mtimes. | Cost and detection behavior depend on the backend. |
| Parcel v3 branch | The inspected startup path creates new build state and supports in-process incremental updates. No persistent build-cache restoration path was found. | No restart-validation strategy confirmed in the inspected revision. |
| Bazel | Obtains input digests and uses them to validate action-cache entries. Existing digests may be available; otherwise it reads files to compute them. | Fast digest access requires support that ordinary local files may not have. |

### Sources

- **webpack:** [snapshot defaults](https://github.com/webpack/webpack/blob/main/lib/config/defaults.js), [`applyMtime()` and validation](https://github.com/webpack/webpack/blob/main/lib/FileSystemInfo.js).
- **Turbopack:** [session-dependent reads](https://github.com/vercel/next.js/blob/cfa2956c852b226de09213513196510165def4ea/turbopack/crates/turbo-tasks-fs/src/disk.rs#L881-L910),  [`FileContent` persistence](https://github.com/vercel/next.js/blob/cfa2956c852b226de09213513196510165def4ea/turbopack/crates/turbo-tasks-fs/src/content.rs#L77-L96).
- **Parcel v2:** [`loadRequestGraph()`](https://github.com/parcel-bundler/parcel/blob/v2/packages/core/core/src/RequestTracker.js#L1443-L1483), [watcher backends](https://github.com/parcel-bundler/watcher#querying), [directory comparison](https://github.com/parcel-bundler/watcher/blob/master/src/DirTree.cc#L122-L141).
- **Parcel v3:** [startup and watch loop](https://github.com/parcel-bundler/parcel/blob/d290a66d4252cc1df81bf620ba852ed63a69a957/crates/parcel/src/lib.rs#L46-L84).
- **Bazel:** [digest acquisition](https://github.com/bazelbuild/bazel/blob/master/src/main/java/com/google/devtools/build/lib/vfs/DigestUtils.java#L152-L190), [`ActionCacheChecker::isUpToDate()`](https://github.com/bazelbuild/bazel/blob/master/src/main/java/com/google/devtools/build/lib/actions/ActionCacheChecker.java#L197-L256).

### Timestamp safety windows

webpack uses `safeTime = mtime + estimated precision` to account for changes that may share the same timestamp. It trusts a matching timestamp only if `safeTime` is no later than the previous build’s start time.

webpack takes the start time from `Date.now()` and adds no margin for a clock that lags. In watch mode, watchpack sets `safeTime` from `Date.now()` when a change event arrives, not from the `mtime`, so the lag does not matter there. [Source](https://github.com/webpack/watchpack/blob/main/lib/DirectoryWatcher.js).

The clock that sets file times lags the system clock on NTFS and Linux. Sources: a Microsoft engineer's [reply](https://lists.samba.org/archive/cifs-protocol/2019-November/003340.html) that NTFS uses `KeQuerySystemTime` with a resolution of 15.625 ms; [`KeQuerySystemTimePrecise`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-kequerysystemtimeprecise), which says `KeQuerySystemTime` moves once per tick, typically 500 microseconds to 15.625 milliseconds; Linux `current_time()` in [`fs/inode.c`](https://github.com/torvalds/linux/blob/v6.13/fs/inode.c), which uses the coarse clock or the multigrain floor.

This still relies on a sufficient precision estimate and does not detect content changes that preserve an old timestamp. [Source](https://github.com/webpack/webpack/blob/main/lib/FileSystemInfo.js).

## Open questions

1. The hash algorithm, validation timing, and whether to track file metadata remain open.

## Future work

- Directories. `this.addWatchFile` accepts a directory, and the file watcher watches everything below it. This design covers files only. How a directory is validated after a restart is not decided. It is part of [M2](../milestones.md#m2-plugin-state-and-untracked-inputs). See [rolldown/cache#14](https://github.com/rolldown/cache/issues/14) for the related `import.meta.glob` case.
- A timestamp check that skips hashing when `mtime` and `size` match, with webpack's `safeTime` rule for timestamp precision. It must be opt-in, because some writes keep the old `mtime` (verification case 5). Turning it on by default needs a way to show why a file or module was reused or not, for example a `cache inspect` command.
- Platform-specific optimizations, such as using a saved FSEvents event ID on macOS to query changes since the previous run. This needs a fallback for when event history is unavailable or incomplete.

## Verification

1. Unchanged inputs: Save a cache and restart without editing any tracked files. Expect a cache hit for every saved result.
2. Changed contents: Edit `a.ts` or its registered dependency `theme.json` while stopped. Expect a cache miss for `a.ts`.
3. Deleted files: Delete a tracked `theme.json` while stopped. Expect a cache miss for `a.ts`.
4. Previously missing files: Build `a.ts` with `theme.json` registered as a dependency but missing. Create `theme.json` while stopped, then restart. Expect a cache miss for `a.ts`.
5. Preserved `mtime`: Change `theme.json` contents, restore its original `mtime`, and restart. Expect a cache miss for `a.ts`.
6. Shared files: Register `theme.json` as a dependency of both `a.ts` and `b.ts`. Change it while stopped. Expect that Rolldown reads it once, and a cache miss for both `a.ts` and `b.ts`.
7. Changes during the build: A test plugin changes a file during the build. After each case, restart without further edits. Also run a second full build with the same bundler, as watch mode does. In each case, expect output that matches a clean build, both after the restart and in the second build. See [Changes during a build](#changes-during-a-build).
   - The `transform` hook of `a.ts` reads `theme.json`, rewrites it, and then registers it. Expect that Rolldown saves no result for `a.ts`.
   - The `transform` hook of `a.ts` registers and reads `theme.json`. Then, before the hook returns, the test rewrites `theme.json` and sets its `mtime` to a time more than 2 seconds before the start of the scan. Expect that Rolldown saves no result for `a.ts`, because the size and the `ctime` changed.
   - As the case above, but the new contents have the same size, and the test sets the old `mtime` back exactly. The test makes sure that the rewrite gets another `ctime` than the fixture write: on Linux, both can fall in one tick of the coarse clock, and then none of the `mtime`, size, `ctime` and inode shows the change. It sets the `mtime` again until the `ctime` differs. On Unix, expect that Rolldown saves no result for `a.ts`, because the `ctime` changed.
   - A `load` hook gives the code of `a.ts` and reads `a.ts` by itself. The test rewrites `a.ts` after Rolldown reads it for the module key and before the hook reads it. Expect that Rolldown saves no result for `a.ts`.
   - The `transform` hook of `main.ts` registers and reads `a.ts`, which is also a module, and rewrites it with an old `mtime`. Then the module task of `a.ts` reads it for its module key. Expect that Rolldown saves no result for `main.ts`.
8. Build correctness: After editing `theme.json`, compare the output of a build using the saved cache with a clean build using the same inputs. Expect matching output.
9. Performance: Measure restart builds with no edits and with one edited file. Include validation, restoration, and cache-update costs, and compare total time with a build without saved cache.

The existing [M1 acceptance criteria](../milestones.md#m1-persistent-scan-cache) remain the delivery requirements.
