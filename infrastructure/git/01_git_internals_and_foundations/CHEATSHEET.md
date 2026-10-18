# Git Internals and Foundations Cheatsheet

## The Three Trees and Movement Commands
| Source Tree | Destination Tree | Command | Effect |
|-------------|------------------|---------|--------|
| Working Dir | Index (Staging) | `git add <path>` | Hashes file to blob; updates `.git/index` |
| Working Dir | Index (Interactive) | `git add -p` | Stages selected diff hunks interactively |
| Index | Local Repo (`HEAD`) | `git commit -m "msg"` | Writes trees + commit; advances branch ref |
| `HEAD` | Index | `git restore --staged <file>` | Unstages file without touching Working Dir |
| Index | Working Dir | `git restore <file>` | Discards unstaged edits (overwrites Working Dir) |
| `HEAD` | Index + Working Dir | `git restore -SW --source=HEAD <file>` | Resets file completely to `HEAD` state |
| Working Dir vs Index | (Read-only diff) | `git diff` | Shows unstaged modifications |
| Index vs `HEAD` | (Read-only diff) | `git diff --staged` | Shows changes staged for next commit |
| Working Dir vs `HEAD` | (Read-only diff) | `git diff HEAD` | Shows all uncommitted edits (staged + unstaged) |

## Git Object Model
| Object Type | Stored Data | Contains Filename? | Parent / Child Pointers |
|-------------|-------------|--------------------|-------------------------|
| `blob` | Raw file bytes (`blob <size>\0<data>`) | No | None (leaf data node) |
| `tree` | Sorted list of `<mode> <type> <sha> <name>` | Yes | Points to `blob`s and child `tree`s |
| `commit` | Root `tree`, `parent`(s), `author`, `committer`, msg | No | Points to 1 root `tree` + 0..N parent `commit`s |
| `tag` (annotated) | Target `object`, `type`, `tag`, `tagger`, msg, sig | No | Points to 1 target object (usually `commit`) |
| *Lightweight tag* | *Not an object* (41-byte ref file) | No | Ref in `.git/refs/tags/` pointing to commit SHA |

### Common Tree Entry Modes
| Mode | Meaning | Target Object |
|------|---------|---------------|
| `100644` | Regular non-executable file | `blob` |
| `100755` | Executable file / script | `blob` |
| `040000` | Subdirectory | `tree` |
| `120000` | Symbolic link (content = target path) | `blob` |
| `160000` | Submodule gitlink | `commit` |

## `.git/` Directory Anatomy
| Path | Purpose |
|------|---------|
| `.git/HEAD` | Current checkout target (`ref: refs/heads/main` or raw SHA when detached) |
| `.git/config` | Repository-local settings, remote URLs, branch upstreams (`--local`) |
| `.git/description` | Repository summary string (used by `gitweb`) |
| `.git/hooks/` | Lifecycle hook scripts (`pre-commit`, `commit-msg`, `pre-push`, etc.) |
| `.git/info/exclude` | Local-only ignore rules (identical syntax to `.gitignore`, untracked) |
| `.git/objects/` | Content-addressable store: loose `<2hex>/<38hex>` objects and `pack/` |
| `.git/objects/pack/` | Compressed `.pack` archives and `.idx` offset lookup tables |
| `.git/refs/heads/` | Local branch pointers (41-byte commit SHA-1 files) |
| `.git/refs/tags/` | Local lightweight and annotated tag pointers |
| `.git/refs/remotes/` | Cached remote-tracking refs (updated by `git fetch`) |
| `.git/index` | Binary Staging Area cache (`git ls-files --stage`) |
| `.git/COMMIT_EDITMSG` | Last commit message edited in `$EDITOR` |
| `.git/ORIG_HEAD` | Previous `HEAD` SHA saved before `reset`, `merge`, or `rebase` |
| `.git/logs/` | Reflog histories (`HEAD` and branch movements for recovery) |

## Essential Porcelain Commands
| Command | Purpose | Useful Variants |
|---------|---------|-----------------|
| `git init` | Create new repository | `git init -b main`, `git init --bare repo.git` |
| `git config` | Read/write configuration (`--system`, `--global`, `--local`) | `git config --list --show-origin` |
| `git status` | Compare HEAD, Index, and Working Dir | `git status -sb` (short + branch) |
| `git add` | Stage changes into Index | `git add -p` (hunks), `-u` (tracked only), `-A` (all) |
| `git commit` | Record Index snapshot as commit | `git commit -m "msg"`, `-v` (diff in editor), `--amend` |
| `git diff` | Inspect diffs between trees/commits | `--staged`, `--stat`, `--word-diff`, `c1...c2` |
| `git log` | Traverse commit DAG | `--oneline --graph --decorate --all`, `--follow -- <file>`, `-S "str"` |
| `git reflog` | Inspect local `HEAD` movement history | `git reflog -n 10` (recover detached/reset commits) |
| `git tag` | Create/list version bookmarks | `git tag -a v1.0 -m "msg"` (annotated), `git tag v1.0` (lightweight) |
| `git gc` | Pack loose objects & prune expired unreachable data | `git count-objects -v` (inspect before/after) |

## Essential Plumbing Commands
| Command | Purpose | Example |
|---------|---------|---------|
| `git hash-object` | Hash bytes to SHA-1 (`-w` writes blob to `.git/objects/`) | `printf "hi\n" \| git hash-object -w --stdin` |
| `git cat-file` | Inspect raw object (`-t` type, `-s` size, `-p` pretty, `-e` exists) | `git cat-file -p HEAD` |
| `git update-index` | Modify `.git/index` directly | `git update-index --add --cacheinfo 100644,<sha>,file` |
| `git write-tree` | Convert `.git/index` into root `tree` object | `TREE=$(git write-tree)` |
| `git ls-tree` | List entries in a tree (`-r` recursive) | `git ls-tree -r HEAD` |
| `git commit-tree` | Create `commit` object from tree + parent(s) | `echo "msg" \| git commit-tree "$TREE" -p HEAD` |
| `git update-ref` | Atomically create/update/delete `.git/refs/` entries | `git update-ref refs/heads/main "$COMMIT"` |
| `git symbolic-ref` | Read or update symbolic refs (`HEAD`) | `git symbolic-ref HEAD refs/heads/main` |
| `git ls-files` | Inspect Index entries (`--stage` shows modes + hashes) | `git ls-files --stage` |
| `git verify-pack` | Inspect objects and delta chain depths in a `.pack` | `git verify-pack -v .git/objects/pack/*.idx` |
| `git fsck` | Verify cryptographic DAG integrity and list dangling objects | `git fsck --full` |
