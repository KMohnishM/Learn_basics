# CHEATSHEET: Collaboration Workflows, Remotes, and Repository Hygiene

## 1. Remote, Tracking, and Sync Commands
| Command | Action |
| :--- | :--- |
| `git remote -v` | List remotes with fetch and push URLs |
| `git remote add upstream <url>` | Add canonical repo as `upstream` alongside fork `origin` |
| `git remote set-url origin <url>` | Update remote URL (e.g., switch HTTPS to SSH) |
| `git remote show origin` | Inspect remote branches, tracking config, and push/pull defaults |
| `git push -u origin <branch>` | Push branch and link upstream tracking (`--set-upstream`) |
| `git branch -u origin/<branch>` | Link current local branch to an existing remote-tracking branch |
| `git switch -c <br> --track origin/<br>` | Create local branch tracking a remote-tracking branch |
| `git branch -vv` | Show local branches with upstream names and `[ahead X, behind Y]` |
| `git fetch --prune` (`-p`) | Safely download remote changes & prune deleted `origin/*` refs |
| `git log --oneline main..origin/main` | Inspect incoming commits on `origin/main` before merging/rebasing |
| `git pull --rebase` / `--ff-only` | Fetch and rebase local commits on top, or abort unless fast-forward |
| `git config --global pull.ff only` | Prevent accidental automatic merge commits on `git pull` |
| `git config --global fetch.prune true` | Always prune deleted remote-tracking branches on `fetch` / `pull` |

## 2. Branching Workflows Comparison
| Workflow | Permanent Branches | Short-Lived Branches | Integration Style | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **GitHub Flow** | `main` *(always deployable)* | `feat/*`, `fix/*` | PR + CI + code review -> merge -> deploy | SaaS web apps, microservices, APIs |
| **GitFlow** | `main` (prod) + `develop` | `feature/*`, `release/*`, `hotfix/*` | Features -> `develop`; releases -> `main` & `develop` | Mobile apps, packaged/multi-version releases |
| **Trunk-Based (TBD)** | `main` (trunk) | Direct commits or <1-day PRs | Daily trunk integration + feature flags + strong CI | High-velocity DevOps / continuous delivery teams |

## 3. Push Flags, Refspecs, and PR Merge Options
| Command / Flag | Meaning / Behavior |
| :--- | :--- |
| `git push --force-with-lease` | Force-push **only** if remote branch SHA still matches local `origin/<branch>` |
| `git push --force-if-includes` | Combine with `--force-with-lease` to confirm remote tip is in local reflog |
| `+refs/heads/*:refs/remotes/origin/*` | Default fetch refspec: map all remote branches to `origin/*`, allowing force update (`+`) |
| `git push origin local:remote` | Push local branch `local` to differently named remote branch `remote` |
| `git push origin --delete <branch>` | Delete remote branch (classic refspec equivalent: `git push origin :<branch>`) |
| `git config --global rebase.updateRefs true` | Auto-update intermediate stacked PR branch pointers during `git rebase` |
| **Merge Commit** (`--no-ff`) | Keeps all PR commits + 2-parent merge commit; easy full-PR revert (`-m 1`) |
| **Squash and Merge** | Combines PR into 1 commit on `main`; always delete source branch afterward |
| **Rebase and Merge** | Replays PR commits linearly on `main` with new SHAs and no merge commit |

## 4. `.gitignore` and `.gitattributes` Patterns
| Pattern / Rule | Effect |
| :--- | :--- |
| `*.log` / `logs/` / `/build/` | Ignore all `.log` files; any `logs/` dir; root-level `build/` dir only |
| `logs/*` + `!logs/keep.log` | Ignore directory contents while re-including `keep.log` *(never ignore `logs/` first)* |
| `git config --global core.excludesfile <f>` | Configure personal global ignore file (`.DS_Store`, `Thumbs.db`, `.vscode/`) |
| `git rm --cached <file>` | Untrack an already-committed file while keeping it on disk |
| `git check-ignore -v <file>` | Show exact `.gitignore` file and line number ignoring `<file>` |
| `* text=auto` | *(in `.gitattributes`)* Store canonical LF in Git DB across all platforms |
| `*.sh text eol=lf` | Force LF checkout for shell scripts even on Windows |
| `*.bat text eol=crlf` / `*.png binary` | Force CRLF for `.bat`; treat `.png` as binary (`-diff -merge -text`) |
| `package-lock.json -diff` / `*.py diff=python` | Suppress noisy lockfile diffs; enable Python function headers in `git diff` |
| `git add --renormalize .` | Re-normalize tracked line endings after adding `.gitattributes` |

## 5. `git worktree`, Git LFS, SSH Signing, Submodules & Subtrees
| Area | Command | Purpose |
| :--- | :--- | :--- |
| **Worktree** | `git worktree add -b <br> <dir> <base>` | Open a second working directory on `<br>` sharing `.git` |
| **Worktree** | `git worktree add --detach <dir> <ref>` | Open a read-only detached worktree (e.g., to inspect a PR branch) |
| **Worktree** | `git worktree list` / `remove <dir>` / `prune` | List active worktrees, remove finished one, or prune deleted dir |
| **Git LFS** | `git lfs track "*.safetensors"` | Store ~130B text pointer in Git; offload large binary to LFS server |
| **Git LFS** | `git lfs ls-files` / `migrate import` | List LFS-tracked files or convert historical binaries to LFS |
| **SSH Sign** | `git config --global gpg.format ssh` | Use SSH key (`user.signingkey`) with `commit.gpgsign = true` |
| **SSH Sign** | `git log --show-signature -n 1` | Verify commit signature locally against `gpg.ssh.allowedSignersFile` |
| **Submodule** | `git clone --recurse-submodules <url>` | Clone parent repo and populate pinned `160000` submodules |
| **Submodule** | `git submodule update --init --recursive` | Initialize and fetch submodules after a plain `git clone` |
| **Submodule** | `git submodule update --remote <path>` | Fetch latest upstream commit in submodule (commit bumped SHA in parent) |
| **Subtree** | `git subtree add --prefix=<dir> <url> main --squash` | Vendor external repo history directly into `<dir>` (zero client friction) |
| **Subtree** | `git subtree pull --prefix=<dir> <url> main --squash` | Pull upstream updates into vendored subdirectory |

## 6. Fork Sync + Stacked PR Safe Update Flow
```bash
git fetch upstream && git switch main && git merge --ff-only upstream/main
git push origin main
git switch pr-top-branch && git rebase main    # With rebase.updateRefs=true
git push --force-with-lease --force-if-includes origin pr-1 pr-top-branch
```
