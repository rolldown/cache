---
title: Reuse Across Directories
status: proposal
created: 2026-12-24
implementation: []
---

# Reuse across directories

The [persistent scan cache](0002-persistent-scan-cache.md) of M1 works in one
directory. A new git worktree, a moved project, or a CI checkout at another
path starts with an empty cache, because the keys and the saved results hold
absolute paths.

This design lets another directory reuse the saved results, and makes git
worktrees share them without any configuration. It covers the first two
deliverables of [M3](../milestones.md#m3-shared-scan-cache). It also lets a
cache that was copied to another path be reused, but how CI saves and restores
a cache is not part of it.

Main decisions (`decided`):

1. **A plugin declares** that the result of a hook is still correct in another
   directory: `cache: 'relocatable'`. Rolldown does not guess.
2. **Paths are saved relative to the [worktree root](../glossary.md)**, and
   Rolldown adds the current root when it reads them.
3. **A linked worktree uses the cache of the main worktree** for relocatable
   results. All other results stay in its own cache directory.

```mermaid
flowchart LR
    A["Main worktree /repo"] -- "all its results" --> G[("Global cache<br/>/repo/app/node_modules/.cache")]
    B["Linked worktree /wt"] -- "relocatable results" --> G
    B -- "other results" --> L[("Local cache of /wt<br/>/wt/app/node_modules/.cache")]
```

For example, `/wt` is a new worktree on a branch that changes `a.ts`. All hooks
of the project are relocatable. The first build in `/wt` runs the hooks for
`a.ts` only. It takes every other module from the cache of `/repo`.

## Which results can move

Status: `decided`.

### The `cache` value of a hook

The values are ordered from low to high:

| `cache` | The saved result is reused |
| --- | --- |
| `false`, or not set | never |
| `true` | in the directory that saved it |
| `'relocatable'` | also when the worktree root is in another directory |

```js
transform: {
  cache: 'relocatable',
  handler(code, id) {},
}
```

A Rust plugin uses `HookCache::Never`, `HookCache::SameDirectory` and
`HookCache::Relocatable`.

It is one value and not a second flag next to `cache`, because the three cases
are steps on one scale. A second flag would allow a combination that means
nothing. A value that Rolldown does not know acts like `false` and does not
fail the build.

**The promise.** With `'relocatable'`, the plugin promises that the code, the
sourcemap, the `meta`, the logs and the emitted files are still correct when
the worktree root is in another directory.

- Paths that Rolldown handles itself may be absolute, because Rolldown moves
  them: resolved ids, files given to `this.addWatchFile`, module paths in logs,
  and the sources of a sourcemap.
- Text that the plugin writes must not depend on the directory. It holds no
  absolute path and no value made from one, such as a hash of the module id.
- The hook registers every file that its result depends on with
  `this.addWatchFile`, also a file that it looked for and did not find. The file
  can exist in another worktree.
- The promise says nothing about other platforms. See [Limits](#limits).

**Why a declaration.** Rolldown could search the saved bytes for the path of
the project. That misses output that depends on the path without holding it.
For example, a plugin adds `hash(id)` to the code. The bytes hold no path, but
the hash is different in each directory, so the second directory would get wrong
output. Only the plugin knows. A wrong declaration also gives wrong output, as
a wrong `cache: true` does.

### Lowering the value for one call

`this.cacheable(value, reason)` lowers the value for the module of the current
hook call. It takes the same values as `cache`:

```js
transform: {
  cache: 'relocatable',
  handler(code, id) {
    if (code.includes('__BUILD_TIME__')) this.cacheable(false, 'uses the build time');
    if (code.includes('__FILE_HASH__')) this.cacheable(true, 'hashes the module id');
  },
}
```

- It only lowers. In a hook with `cache: true`,
  `this.cacheable('relocatable')` does nothing.
- It acts on the whole module, not only on this hook.
- A Rust plugin calls `ctx.cacheable(HookCache::SameDirectory, || reason)`.

It is an internal and experimental API. It replaces `this.markNotCacheable()`.
Loaders in webpack and Rspack have the same method, and there it can also only
turn the cache off.

### The rule

A module gets the lowest value of:

1. every hook that ran for it, as in
   [0002](0002-persistent-scan-cache.md#which-modules-get-a-saved-result);
2. every `this.cacheable` call in these hooks;
3. `true`, when Rolldown cannot move a path of the module:
   - a resolved id, its `package.json`, a watched file or an emitted chunk is
     outside the [worktree root](#the-worktree-root), for example a dependency
     in a global package store;
   - a path holds the worktree root after its start, as in
     `/repo/a.js?from=/repo/b.js`;
   - a module inside the worktree root has a sourcemap source, a path in a log
     or an `originalFileName` that is outside it;
   - a resolved file has no `package.json` in any directory above it. Another
     directory can have one above the worktree root;
   - an `assetFileNames` function gave the name of an emitted file, because the
     function gets absolute paths;
   - an import names a file in the worktree root by its absolute path, also as
     a `file://` URL, or by a relative path that leaves the worktree root and
     comes back. An example is `import '/repo/src/x.js'`. In another worktree,
     this import still means the file in `/repo`;
4. `true`, when a hook `filter` gives another answer because of a directory above
   the worktree root. See [Filters](#filters);
5. `true`, when Rolldown cannot move a path in an option. See
   [Options](#options).

A module that no hook handled is relocatable, unless 3, 4 or 5 applies.

### Filters

A hook `filter` sees the absolute path, so it can match a directory above the
worktree root. For example, the main worktree is `/home/me/src/repo`, a linked
worktree is `/home/me/wt`, and a plugin has the filter `/\/src\//`:

| Module | In `/home/me/src/repo` | In `/home/me/wt` | Shared |
| --- | --- | --- | --- |
| `src/c.js` | matches | matches | yes |
| `lib/a.js` | matches, because of the `src` above the repository | does not match | no |

For each module, Rolldown compares the answer of the filter for the complete path
with the answer for the path relative to the worktree root. If they differ, the
module gets the value `true`, and the build does not look for a relocatable
result of it. This check is needed only for filters that match the directory of
the worktree root itself, so a normal build does no extra work.

## Paths

Status: `decided`.

### The worktree root

The worktree root is the directory that moves as a whole. Everything in it
keeps its place relative to everything else in it. Rolldown finds it by itself. It is
not always the workspace root of the package manager, which can be a directory
below it:

| `cwd` | Worktree root |
| --- | --- |
| in a git worktree | the top directory of that worktree |
| not in git | `cwd` |

`cwd` is not enough. In a monorepo, `cwd` is `/repo/packages/app`, but its
dependencies are often in `/repo/node_modules`. With `cwd` as the root, every
module that imports such a dependency could be reused only in its own
directory. A git worktree is copied as a whole, so its top directory is exactly
what moves.

There is no option for it. Only a monorepo that is built outside git, at a path
that changes, would need one. There, the importers of a dependency outside `cwd`
are not relocatable, and the output is still correct.

### How paths are saved

Rolldown removes the worktree root from a path when it saves it, and adds the
current worktree root when it reads it. The rest of Rolldown and the plugins
see only complete paths.

| Path in `/repo` | Saved as | Read in `/wt` |
| --- | --- | --- |
| `/repo/packages/app/src/a.ts` | in the root, `/packages/app/src/a.ts` | `/wt/packages/app/src/a.ts` |
| `/store/dep/index.js` | as it is, `/store/dep/index.js` | the module that imports it is not relocatable |

This holds for the keys and for the saved results, in every worktree, also when
a project has only one. When Rolldown saves a result, it cannot know whether
another worktree will exist later.

The module key of a result that is not relocatable also holds the absolute
`cwd`, as it is written and as its real path. So no other directory finds it, also when two directories use one `dir`.

The position of `cwd` in the worktree root is part of every module key. So a
result is never read with a worktree root that does not fit. Two packages of
one workspace also do not reuse each other's results.

### Options

The [options hash](0002-persistent-scan-cache.md#options-hash) treats a path in
an option in one of two ways:

- **It can be moved.** The option holds a path and nothing else, so the hash
  uses the path relative to the worktree root. Examples: `input`, the target
  of a `resolve.alias`, `tsconfig`, `resolve.modules`, `transform.inject`,
  `output.dir`, a string in `external`.
- **It cannot be moved.** The worktree root is part of other text: a regular expression,
  a `define` value, `output.banner`, `cacheKey`, or the key of a
  `resolve.alias`. The hash uses the text as it is, so the module key of every
  module is different in each directory, and no other directory finds the
  results.

In the second case, all results of the build get the value `true`, and the build
does not look for relocatable results of other directories. The cache
still works, but a linked worktree keeps these results in its local cache and
adds nothing to the global cache.

In a linked worktree, Rolldown also prints a warning
(`PERSISTENT_CACHE_NOT_RELOCATABLE`), once for each bundler, because the user cannot see otherwise why
the cache is reused less. The warning is only about reuse. The output is correct
and the cache still works:

> The persistent cache is reused less in this worktree, because these options
> contain an absolute path: `transform.define.__ROOT__`, `output.banner`.
> Results of the main worktree cannot be reused here. New results are saved in
> this worktree and are reused in its next build. To share the cache between
> worktrees, use paths that are not absolute in these options.

It prints no warning in the main worktree or outside git, where a user who has
only one directory loses nothing.

Rolldown cannot see a path in a `cacheKey` that is already a hash. It cannot look
into a function either. A function in the options, such as `external`, must give
the same answer when the worktree root is in another directory.

## Where results are saved

Status: `decided`.

The user sets the place of the cache with the option
[`experimental.cache.dir`](0002-persistent-scan-cache.md#the-cache-directory),
for example `dir: 'node_modules/.cache'`.

- **In the main worktree, and outside git,** all results go there, as in M1.
- **In a linked worktree,** relocatable results go to the same place in the main
  worktree. This is the [global cache](../glossary.md). All other results go to
  the place in the linked worktree itself. This is its
  [local cache](../glossary.md).

For example, `/wt` is a linked worktree of `/repo`, and the build runs in
`/wt/packages/app`:

| The user writes `dir` as | Relocatable results go to (global cache) | Other results go to (local cache) |
| --- | --- | --- |
| `node_modules/.cache` | `/repo/packages/app/node_modules/.cache` | `/wt/packages/app/node_modules/.cache` |
| `/wt/packages/app/node_modules/.cache` | `/repo/packages/app/node_modules/.cache` | `/wt/packages/app/node_modules/.cache` |
| `/wt/.cache` | `/repo/.cache` | `/wt/.cache` |
| `/shared/cache` | `/shared/cache` | `/shared/cache` |

The first two rows are the same directory, written in two ways, so they behave
the same. Rolldown resolves `dir` against `cwd` and removes every `..` first. To
get the place in the main worktree, Rolldown replaces the worktree
root in the path, here `/wt`, with the top directory of the main worktree, here
`/repo`.

In the last row, the directory is outside the worktree. There is only one such
directory for all worktrees, so everything goes there. The keys keep the results
of the worktrees apart. The same holds when the two places are one directory
because of a symbolic link.

**Finding a saved result.** For each module, a build in `/wt` looks in two
places and uses the first result that it finds and can use:

1. the local cache, in `/wt`;
2. the global cache, in `/repo`.

If neither has such a result, the hooks run, and Rolldown saves the new result.

The local cache comes first, because a result that `/wt` saved for itself always
fits `/wt`. In the same way, the main worktree looks for its own results that are
not relocatable before it looks for relocatable ones. With the other order, a
build in `/wt` could change the next output of `/repo`, although nothing in
`/repo` changed.

A relocatable result is normally in the global cache. It is in the local cache
only when Rolldown could not save it in `/repo`, for example because a sandbox
does not allow it. So in step 1, Rolldown looks for relocatable results too.

**A result that is found but cannot be used.** Rolldown checks the files of a
result before it uses it, as in
[0002](0002-persistent-scan-cache.md#what-a-saved-result-holds). For example,
`main.js` imports `./b`, and the branch in `/wt` renamed `b.js` to `b.ts`. The
result from `/repo` points at `b.js`, which does not exist in `/wt`. Then:

- Rolldown goes on with the next result, and with the next place.
- If the hooks have to run, the new result gets the value `true`. So it is saved
  for `/wt` only, and the next build in `/wt` finds it. The two worktrees do not
  replace each other's result again and again.

**Symbolic links.** A path can lead to another file in another worktree. For
example, `/wt/node_modules` is a symbolic link to `/repo/node_modules`:

- A module that is reused from `/repo` gets the moved path
  `/wt/node_modules/dep/index.js`.
- For a module that runs its hooks, the resolver follows the link and gives
  `/repo/node_modules/dep/index.js`.

It is one file, but Rolldown sees two modules, and the bundle holds `dep` two
times. So before Rolldown uses a result that another directory saved, it checks
two things. If one of them fails, the result cannot be used:

- A resolved file that was at its real path is at its real path here too.
- For an import of a package, the first `node_modules/<package>` above the
  importer leads to a place inside the worktree root.

The check covers every link, also one in a source directory. It is not needed for
a result that this directory saved itself. It is also not needed when
`resolve.symlinks` is `false`, because the resolver then keeps the path as it is
written, and both modules get the same path.

The main worktree does not need a cache of its own first. When a linked worktree
builds before the main worktree does, Rolldown creates the directory in the main
worktree and saves the relocatable results there. The first build of the main
worktree then reuses them.

There is no second option for the directory in the main worktree.

**Why the main worktree does not get every result.** Saving all results in
`/repo` would also be correct. But a result that is not relocatable works only in
the worktree that saved it. In `/repo`, such a result of `/wt` would only take up
space:

- `/repo` and the other worktrees can never use it.
- When the user deletes `/wt`, the result stays in `/repo`, although nothing can
  use it any more. In `/wt`, it is deleted together with the worktree.

The reason is not speed. A build is as fast with one large directory as with a
small one. See [Measurements](#measurements).

**Finding the main worktree.** Rolldown reads the `.git` file of the worktree
and the `commondir` file that it leads to. It does not start a `git` process.

**When Rolldown can read the main worktree but not write to it,** it still reuses
the results there, and saves all new results in the local cache. An example is a
tool that runs in a sandbox and may write only to its own worktree. So its first
build is fast too.

Rolldown does not test in advance whether it can write. When a write to the
global cache fails, it writes the same results to the local cache, and uses only
the local cache for new results until the process ends. It prints a warning only
when the local write fails too.

**When there is no usable main worktree,** the linked worktree keeps everything
in its local cache, and the build does not fail. This is so when:

- the repository is bare, so it has no main worktree. Sharing between the
  worktrees of a bare repository is out of scope for now;
- `cwd` is in a submodule, which is a repository of its own;
- the package does not exist in the main worktree, for example a new package on
  a branch. When `cwd` has a `package.json`, the same place in the main worktree
  must have one too;
- the main worktree is gone. See
  [below](#when-the-main-worktree-goes-away).

### When the main worktree goes away

`git worktree remove` refuses the main worktree, so this happens only when a
user deletes or moves the directory by hand.

| What happened | Behavior of a linked worktree |
| --- | --- |
| It was deleted before the build | Everything goes to the local cache. The relocatable modules run their hooks once more. |
| It was deleted during a build or in watch mode | The output is correct. New results go to the local cache. Rolldown does not create the deleted directory again. |
| It was moved | The local cache, until `git worktree repair`. Then the global cache at the new place. |
| Only its cache or `node_modules` was deleted | The global cache is filled again. |
| It was deleted and cloned again | The new clone does not know the linked worktree, so the local cache is used. |

### Removing old results

The global cache gets the results of every branch, so it grows faster than a
cache for one worktree. The rule of M1 stays: Rolldown removes results only when
`maxAge` is set. See
[0002 Removing saved results](0002-persistent-scan-cache.md#removing-saved-results).
A host that turns the cache on for its users should pass a `maxAge`.

The global cache is one directory for all worktrees, so the shortest `maxAge`
of all builds that use it applies to every result in it. A build without
`maxAge` does not note that it used a result. So all worktrees should use the
same `maxAge`. Otherwise results are removed too early, and their hooks run
again. The output stays correct.

### Several builds at the same time

Several processes can use one cache directory without a lock, as in M1. See
[0002 Several bundlers on one cache directory](0002-persistent-scan-cache.md#several-bundlers-on-one-cache-directory).

## Limits

- **A file that takes over an import is not seen.** `main.js` imports `./b`. In
  one worktree this is `b/index.js`. Another branch adds `b.js`, which takes
  over the import. `main.js` is the same in both, so the second worktree reuses
  the result that points at `b/index.js`, and the output is wrong. M1 has the
  same limit when a file is added while Rolldown is stopped. It breaks
  [principle 1](../principles.md#1-caching-must-preserve-correctness), and
  worktrees make it more likely, because they are usually on different
  branches. [M2](../milestones.md#m2-plugin-state-and-untracked-inputs) is
  expected to fix it by tracking the paths that the resolver looked for. See
  [Future work in 0002](0002-persistent-scan-cache.md#future-work-2).
- **The other inputs that M1 does not track.** The whole list in
  [0002 Caveats](0002-persistent-scan-cache.md#caveats) applies between
  worktrees too. The effect can also go the other way: a build in one worktree
  can change the next output of another worktree that did not change.
- **An absolute path into one worktree, in a file that all worktrees have.** An
  example is a `paths` entry in `tsconfig.json` or a symbolic link with an
  absolute target. Rolldown moves the resolved path, so the output can be wrong.
- **Another port of Rolldown's own dev server.** With `dev()` of Rolldown, the
  host and the port are in the text of the default client
  (`devMode.implement`), and that text is part of the options hash. So a build
  with another port reuses nothing, also in one directory. Bundled dev in Vite
  passes an empty text, so it is not affected.
- **`cwd` through a symbolic link.** Worktrees share results only when `cwd` is
  written in the same form in each of them. Normally this is the real path, which
  `process.cwd()` gives.
- **Different installed packages.** As in M1, the host must pass the file that
  the package manager writes when it installs, such as
  `node_modules/.pnpm/lock.yaml`, as a build dependency. Without it, two
  worktrees with different versions of a package can give wrong output.
- **The same Rolldown build and platform.** The module key holds the hash of the
  native binary, so worktrees share results only when they run the same build on
  the same platform. The WASI build has no such hash. There, the module key holds
  the operating system and the CPU architecture instead.
- **The same file contents.** A checkout with other line endings has other
  content hashes and shares nothing.

## What Vite must change

Out of scope here. Without the second and the third change, a Vite project
shares nothing:

1. The plugins in https://github.com/vitejs/vite/pull/24085 call
   `this.markNotCacheable()`, which this design removes. They must call
   `this.cacheable(false, reason)`, and Vite's own plugin context needs this
   method too.
2. Its `cacheKey` is a hash of the resolved config, which holds the absolute
   `root`.
3. Its own plugins must declare `'relocatable'` where it is true.
4. It passes no `maxAge`, so the global cache would only grow. It should pass a
   default.

## Measurements

Measured with a prototype on macOS, with 10,051 modules. Each value is the
median of at least 20 builds. Differences below about 2% are noise.

| Build in one directory | Without this design | With path relocation |
| --- | ---: | ---: |
| Warm | 280.8 ms | 286.2 ms |
| Cold | 727.0 ms | 738.4 ms |
| Cache size | 14.5 MB | 9.9 MB |

A large cache directory does not make a build slower. A warm build took 298 ms
with a directory that holds only its own results (11 MB), and 301 ms with a
directory that also holds the results of 7 other worktrees (83 MB).

The linked worktree with two directories is not measured yet. It opens two
indexes instead of one.

## Verification

Compare each output with a build without the cache.

1. Four git worktrees, each with one changed file. Fill the cache in the main
   worktree, then build all four at the same time. Only the changed files run
   their hooks.
2. The same with an empty cache, several times.
3. A hook with `cache: true` that adds `hash(id)` to the code. The second
   worktree runs it again, and its results are in its local cache.
4. A monorepo with dependencies in the root `node_modules`, in
   `node_modules/.pnpm`, in another workspace package, and in a store outside
   the repository. Only the importers of the last one run again.
5. A module with an absolute import specifier. The second worktree gets the same
   output as without the cache.
6. For each option in [Options](#options), a build with an absolute path. Check
   the output, what is shared, and the warning.
7. Each row of
   [When the main worktree goes away](#when-the-main-worktree-goes-away), a main
   worktree that is read-only, and each case without a usable main worktree.
8. Watch mode and dev mode: writes to any cache directory below a watched
   directory do not start a rebuild, also in a worktree inside the main worktree.
9. A linked worktree whose `node_modules` is a symbolic link to the one of the
   main worktree, with a normal package and with a workspace package. Each
   dependency is in the bundle once.
10. A file that was renamed on the branch. From the second build on, no hook runs.
11. A worktree with an import that cannot be resolved, or with a tsconfig that
    cannot be loaded, is built first. The main worktree gets the correct output.

## Open questions

- **Removing old results with several processes.** `maxAge` is not tested while
  other worktrees read the same directory. This must be tested before the
  implementation merges. Merging small files, which happens without `maxAge`
  too, is tested: 4 processes with 14 changed builds each gave correct output.
