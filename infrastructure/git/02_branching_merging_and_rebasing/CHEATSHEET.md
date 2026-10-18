# Branching, Merging, and Rebasing Cheatsheet

## Branching and Switching Commands
| Command | Action | Notes / Legacy Equivalent |
|---------|--------|---------------------------|
| `git branch` | List local branches (`-a` all, `-vv` verbose tracking) | `--merged` / `--no-merged` filters by reachability |
| `git switch -c <branch>` | Create and switch to new branch | Replaces `git checkout -b <branch>` |
| `git switch <branch>` | Switch to existing branch (`-` toggles previous) | Safer than `checkout` (never overwrites files) |
| `git switch --detach <ref>` | Inspect commit/tag in Detached `HEAD` state | Replaces `git checkout <sha>` |
| `git branch -m <old> <new>` | Rename a branch | Omit `<old>` to rename current branch |
| `git branch -d <branch>` | Safe delete (fails if unmerged commits exist) | Use `-D` to force delete unmerged branches |
| `git restore <file>` | Discard unstaged edits (Index -> Working Dir) | Replaces `git checkout -- <file>` |
| `git restore --staged <file>` | Unstage file (`HEAD` -> Index) | Replaces `git reset HEAD <file>` |

## Merge Types and Flags
| Command | Behavior | Parents on Resulting Commit |
|---------|----------|-----------------------------|
| `git merge <branch>` | Fast-forward if linear; otherwise 3-way merge | 0 new commit (FF) or 2 parents (3-way) |
| `git merge --no-ff <branch>` | Always create merge commit even when FF is possible | Always 2 parents (preserves feature topology) |
| `git merge --ff-only <branch>` | Fast-forward only; abort if branches diverged | 0 new commit (safe for `git pull --ff-only`) |
| `git merge --squash <branch>` | Stage combined branch diff without `MERGE_HEAD` | 1 parent after manual `git commit` |
| `git merge <b1> <b2> <b3>` | Octopus merge combining 3+ branches simultaneously | 3+ parents (aborts on any conflict) |
| `git merge-base <b1> <b2>` | Print common ancestor commit SHA-1 | Used internally by 3-way merge & rebase |

## Interactive Rebase (`git rebase -i <base>`) Commands
| Command | Short | Action |
|---------|-------|--------|
| `pick <sha>` | `p` | Keep commit unchanged |
| `reword <sha>` | `r` | Keep commit changes, pause to edit commit message |
| `edit <sha>` | `e` | Apply commit, pause to shell (`--amend`, split commit, etc.) |
| `squash <sha>` | `s` | Meld diff into commit above; pause to combine messages |
| `fixup <sha>` | `f` | Meld diff into commit above; discard this message (`-C` keeps this msg) |
| `drop <sha>` | `d` | Remove commit completely from history (or delete line) |
| `exec <cmd>` | `x` | Run shell command after preceding commit; pause if exit != 0 |

### Rebase Workflows & Autosquash
```bash
git rebase main                                    # replay current branch onto main
git rebase --onto <newbase> <oldbase> <branch>     # transplant <oldbase>..<branch> onto <newbase>
git rebase --update-refs main                      # rebase stacked branches simultaneously (Git 2.38+)
git rebase main --exec "npm test"                  # verify tests pass on every commit
git commit --fixup <target-sha>                    # tag fix for target commit
git rebase -i --autosquash main                    # auto-reorder and apply fixup! commits
```

## Conflict Resolution, `zdiff3`, `rerere`, and Abort Commands
| Command / Setting | Purpose |
|-------------------|---------|
| `git config --global merge.conflictStyle zdiff3` | Show merge base (`\|\|\|\|\|\|\|`) and hoist identical prefix/suffix lines |
| `git config --global rerere.enabled true` | Record conflict fixes and auto-apply recurring identical conflicts |
| `git ls-files --stage --unmerged` | Inspect stage `1` (base), `2` (ours/`HEAD`), `3` (theirs) |
| `git restore --ours <file>` / `--theirs <file>` | Accept one side wholesale during conflict (or `git checkout --ours/--theirs`) |
| `git diff --check` | Verify no leftover `<<<<<<<` / `=======` / `>>>>>>>` markers remain |
| `git mergetool` | Launch configured 3-way merge GUI/TUI |
| `git merge --abort` | Cancel conflicted merge and restore `ORIG_HEAD` state |
| `git rebase --continue` | Resume rebase after staging resolved conflicts with `git add` |
| `git rebase --skip` | Drop current replayed commit (when changes already exist upstream) |
| `git rebase --abort` | Cancel rebase, discard replayed commits, restore original branch |

### Cherry-Pick Quick Snippets
```bash
git cherry-pick -x <sha>         # copy single commit onto HEAD and record source SHA in msg
git cherry-pick -n <sha>         # apply changes into Index/Working Dir without committing
git cherry-pick A^..B            # cherry-pick inclusive range from A through B
git cherry-pick -m 1 <merge-sha> # cherry-pick a 2-parent merge commit relative to parent 1
```

## Merge vs. Rebase Decision Table
| Scenario | Recommended Strategy | Reason |
|----------|----------------------|--------|
| Syncing local feature branch with `main` | `git rebase main` | Keeps branch clean without noisy upstream merge commits |
| Polishing local commits before PR review | `git rebase -i` (`--autosquash`) | Eliminates `"wip"` / `"typo"` noise; makes commits atomic |
| Integrating approved PR into `main` (auditable) | `git merge --no-ff` | Preserves PR grouping; allows single-commit revert (`-m 1`) |
| Integrating noisy PR into strictly linear `main` | `git merge --squash` | Single clean commit on `main` without exposing messy history |
| Updating a shared/public branch (`main`, `release/*`) | **Never rebase** (use `merge`) | Golden Rule: rewriting public SHAs breaks teammates' clones |
| Backporting one bugfix to a release branch | `git cherry-pick -x <sha>` | Surgical fix transfer without merging unreleased work |
