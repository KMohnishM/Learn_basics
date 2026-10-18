# CHEATSHEET: Undoing, Rewriting History, and Recovery

## 1. `git reset` Modes Matrix (Target: `<commit>`)
| Flag | `HEAD` / Branch Pointer | Index (Staging Area) | Working Tree (Disk) | Common Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `--soft` | Moves to `<commit>` | **Unchanged** (changes stay staged) | **Unchanged** | Squash last `N` local commits into one |
| `--mixed` *(default)* | Moves to `<commit>` | **Resets** to `<commit>` | **Unchanged** (changes become unstaged) | Split a commit or re-stage selectively |
| `--hard` | Moves to `<commit>` | **Resets** to `<commit>` | **Overwritten** to `<commit>` *(lossy!)* | Discard local commits and uncommitted tracked edits |
| `<commit> -- <path>` | **Unchanged** | Updates `<path>` from `<commit>` | **Unchanged** | Unstage `<path>` (`git reset HEAD <path>`) |

## 2. Undo Decision Tree (By State of Change)
| Where Is the Mistake? | Recommended Command | Safety / Notes |
| :--- | :--- | :--- |
| **Untracked files/dirs** (`??`) | `git clean -nd` then `git clean -fd` | Always preview with `-n`; permanent deletion |
| **Unstaged tracked edits** (` M`) | `git restore <file>` | Overwrites working tree from Index; irreversible |
| **Staged edits** (`M `) | `git restore --staged <file>` | Unstages file; preserves edits on disk |
| **File from older commit** | `git restore -s HEAD~2 -SW <file>` | Pulls file from `HEAD~2` into Index & Working Tree |
| **Last unpushed commit (msg/file)** | `git commit --amend -m "new msg"` | Add `--no-edit` after `git add` to keep message |
| **Last N unpushed commits (keep)** | `git reset --soft HEAD~N` | Keeps changes staged ready for re-commit |
| **Last N unpushed commits (drop)** | `git reset --hard HEAD~N` | Commits remain recoverable in `git reflog` (30d) |
| **Already pushed to shared branch** | `git revert <sha>` | Creates inverse commit; never rewrite shared history |
| **Pushed merge commit** | `git revert -m 1 <merge-sha>` | `-m 1` keeps mainline parent 1; revert the revert to re-merge |
| **Secret / huge file deep in history** | `git filter-repo --path <f> --invert-paths` | Rotate secret, force-push, teammates re-clone |

## 3. `git restore` and `git commit --amend` Snippets
| Command | Effect |
| :--- | :--- |
| `git restore app.py` | Discard unstaged edits in `app.py` (restore from Index) |
| `git restore .` | Discard **all** unstaged edits in tracked files |
| `git restore --staged app.py` | Unstage `app.py` while keeping edits on disk |
| `git restore -s HEAD~1 -SW app.py` | Restore `app.py` from `HEAD~1` into both Index (`-S`) and Working Tree (`-W`) |
| `git commit --amend --no-edit` | Fold newly staged changes into `HEAD` keeping the same message |
| `git commit --amend --reset-author --no-edit` | Update author metadata and timestamp of `HEAD` to current config |

## 4. `git reflog` and Object Recovery
| Command | Purpose |
| :--- | :--- |
| `git reflog` / `git reflog -n 15` | Show chronological local movements of `HEAD` (`HEAD@{0}`, `HEAD@{1}`, ...) |
| `git reflog show <branch>` | Show local movement history of a specific branch tip |
| `git log -g --oneline` | View reflog entries using standard `git log` formatting |
| `git reset --hard HEAD@{1}` | Jump back to state immediately prior to last `HEAD` move |
| `git reset --hard ORIG_HEAD` | Undo the most recent `reset`, `merge`, `rebase`, or `pull` |
| `git branch <name> <sha>` | Resurrect a deleted branch at its last recorded reflog SHA |
| `git fsck --lost-found` | Find dangling commits/blobs; writes hashes to `.git/lost-found/` |
| `git show --stat <dangling-sha>` | Inspect a dangling commit (or dropped stash) before restoring |
| `git cat-file -p <dangling-blob>` | Inspect/recover contents of a staged-but-uncommitted dangling blob |

## 5. `git stash` Command Reference
| Command | Action |
| :--- | :--- |
| `git stash push -m "msg"` | Shelve tracked staged + unstaged changes with label |
| `git stash push -u -m "msg"` | Include **untracked** files alongside tracked changes |
| `git stash push -a -m "msg"` | Include untracked **and** `.gitignore`d files *(use cautiously)* |
| `git stash push -S -m "msg"` | Stash **only** staged changes; keep unstaged edits in working tree |
| `git stash push -m "msg" -- <path>` | Stash changes matching `<path>` only |
| `git stash list` | List all saved stashes (`stash@{0}`, `stash@{1}`, ...) |
| `git stash show -p [stash@{n}]` | Show full diff patch of a stash |
| `git stash apply [stash@{n}]` | Re-apply stash and **keep** it on the stash stack |
| `git stash pop [stash@{n}]` | Re-apply stash and **drop** it (keeps stash if conflicts occur) |
| `git stash drop [stash@{n}]` | Delete a specific stash entry |
| `git stash branch <branch> [stash@{n}]` | Create branch at stash base commit, apply & drop stash (avoids conflicts) |

## 6. `git revert`, `git clean`, and `git filter-repo` Flags
| Command / Flag | Meaning |
| :--- | :--- |
| `git revert <sha>` | Create an inverse commit undoing `<sha>` |
| `git revert -n <A>..<B>` | Revert range (`(A, B]`) into Index/Working Tree without auto-committing |
| `git revert -m 1 <merge-sha>` | Revert merge commit keeping parent 1 (mainline); `-m 2` keeps parent 2 |
| `git revert --continue` / `--abort` | Continue after resolving revert conflicts, or cancel revert |
| `git clean -n` (`--dry-run`) | Preview untracked files that would be deleted *(always run first)* |
| `git clean -f` / `git clean -fd` | Force removal of untracked files (`-f`) and untracked directories (`-d`) |
| `git clean -fdx` | Remove untracked files, dirs, **and** `.gitignore`d files (`.env`, `dist/`) |
| `git clean -fdX` | Remove **only** `.gitignore`d files/dirs (preserves new untracked code) |
| `git filter-repo --path <f> --invert-paths` | Purge `<f>` from all commits across repository history |
| `git filter-repo --strip-blobs-bigger-than 10M` | Remove all blobs larger than 10 MB across history |
| `git filter-repo --replace-text rules.txt` | Redact leaked secrets across all commits using pattern rules |

## 7. Quick Recovery Sequence (Lost Branch or `reset --hard`)
```bash
git reflog -n 10                  # 1. Locate pre-disaster SHA (e.g. 0037b30)
git show --stat 0037b30           # 2. Verify commit contents
git reset --hard 0037b30          # 3. Restore current branch tip
git branch feat/recovered 1afcda7 # 4. Recreate deleted unmerged branch
```
