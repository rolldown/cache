# Glossary

Terms used in cache discussions and designs. The design docs decide storage
layout, record placement, and user-facing options. A definition here only links
to them.

| Term | Meaning |
| --- | --- |
| **Worktree** | An independent working directory of a project, with its own source files and configuration. No worktree is the baseline for another. The main worktree holds the global cache, but Rolldown finds each result by its keys, not by the worktree that saved it. |
| **Main worktree** | The worktree that holds the `.git` directory of the repository. The others are linked worktrees. |
| **Workspace root** | The directory that moves as a whole: the top directory of the git worktree that holds `cwd`, or `cwd` outside git. See [0004 The workspace root](design-docs/0004-reuse-across-directories.md#the-workspace-root). |
| **Local cache** | Project-local cache storage associated with one worktree. Use **local** as the short name. |
| **Global cache** | Project-global cache storage available to worktrees of the same project. Use **global**, not **shared**, as the short name. It does not mean a cache across unrelated projects. |
| **Host** | The program that calls Rolldown and supplies its options, such as a meta-framework built on Rolldown, the Rolldown CLI, or code that calls the Rolldown API directly. |
| **Build dependency** | A file that is not a module in the graph but affects the result of every module, such as a config file or a lockfile. A change to any build dependency causes a cache miss for every module. |
| **Transform dependency** | A file that is not the module file itself but affects the result of one module, such as a file that a `load` or `transform` hook registers with `this.addWatchFile`. When it changes, Rolldown runs `load`, `transform`, parsing, and import resolution again for that module, both in a rebuild and after a restart. |
| **Assumed-unchanged path** | A path whose module files and transform dependencies Rolldown does not hash. It treats them as unchanged. The host declares it and must provide a build dependency that changes whenever these files change. |
| **Cache hit** | Rolldown finds a saved result for a module and reuses it. It does not run the hooks that the saved result replaces. |
| **Cache miss** | Rolldown finds no saved result for a module. It runs the hooks. It may save a new result. For example, it saves none when a hook returns `meta` that cannot be saved. See [0002 Caveats](design-docs/0002-persistent-scan-cache.md#caveats). |
| **Module meta** | Data that a plugin attaches to one module, for other hooks to read. JavaScript plugins and Rust plugins have separate module meta. |
| **Module task** | The work of the scan stage for one module: `load`, `transform`, parsing, and the `resolveId` or `resolveDynamicImport` call of each import of the module. |
| **Module key** | The first key of a saved result in the persistent scan cache. Rolldown computes it before any hook of the module runs, from inputs such as the module id, the content hash of the module file, the options hash, and the build dependencies. It finds the dependency lists of the module. See [0002 Keys](design-docs/0002-persistent-scan-cache.md#keys). |
| **Dependency key** | The second key of a saved result. Rolldown computes it from one dependency list of the module: each path in the list, and the state of the file at that path. With the module key, it finds the saved result. See [0002 Keys](design-docs/0002-persistent-scan-cache.md#keys). |
| **Saved result** | What Rolldown saves for one module under the module key and the dependency key of the persistent scan cache. On a cache hit, Rolldown reuses it as a whole. See [0002](design-docs/0002-persistent-scan-cache.md#what-a-saved-result-holds). |
| **Relocatable result** | A saved result that is still correct when the workspace root is in another directory. See [0004 Which results can move](design-docs/0004-reuse-across-directories.md#which-results-can-move). |
| **Cached hook** | A plugin hook that has the persistent scan cache on: it sets `cache: true` or `cache: 'relocatable'`, or the host turns the cache on for it with `assumeCacheableHooks`. |
| **Creating resolution** | The resolution of a module id that reaches Rolldown's module loader first in a build. It creates the module and sets its first `meta` and `moduleSideEffects`. See [0003 Rules without the cache](design-docs/0003-module-meta-and-module-side-effects.md#rules-without-the-cache). |

Reuse limits are defined in [goals.md](goals.md). Local and global storage are
defined in
[0004 Where results are saved](design-docs/0004-reuse-across-directories.md#where-results-are-saved).
