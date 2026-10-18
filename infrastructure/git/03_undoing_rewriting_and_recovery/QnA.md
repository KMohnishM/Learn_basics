# Q&A: Undoing, Rewriting History, and Recovery

**1. Compare `git reset --soft`, `--mixed`, and `--hard` — what does each modify among HEAD, Index, and Working Tree?**
- All three modes move the current branch pointer (referenced by `HEAD`) to the target commit, so `git log` immediately reflects the new tip.
- They differ in whether they also overwrite the **Index (Staging Area)** and the **Working Tree (files on disk)**.
- `git reset --soft <target>` moves **only** the `HEAD`/branch pointer; both the Index and Working Tree keep the state of the previous commit.
- Because the Index is unchanged, all diffs between `<target>` and the old commit immediately appear as **staged changes** ready for `git commit`.
- `git reset --mixed <target>` (the default when no flag is supplied) moves the `HEAD`/branch pointer **and** resets the Index to match `<target>`, while leaving the Working Tree untouched.
- As a result, changes from the undone commits remain on disk as **unstaged modifications** in `git status`.
- `git reset --hard <target>` moves the `HEAD`/branch pointer, resets the Index, **and** overwrites all tracked files in the Working Tree to match `<target>`.
- Any uncommitted staged or unstaged edits to tracked files are permanently destroyed by `--hard` (though committed snapshots remain in `git reflog`).
- Note that `--hard` never deletes **untracked** files (`??` in `git status`); use `git clean` for those.
```bash
git reset --soft HEAD~2   # HEAD moves; Index & Working Tree stay (changes staged)
git reset --mixed HEAD~2  # HEAD & Index move; Working Tree stays (changes unstaged)
git reset --hard HEAD~2   # HEAD, Index & Working Tree all reset to HEAD~2
```

**2. When should you use `git revert` instead of `git reset`?**
- Use `git revert` whenever the commit(s) you want to undo have **already been pushed** to a shared branch (`main`, `develop`, or any branch teammates pull from).
- `git revert` is **additive**: it computes the inverse diff of the bad commit and records a **brand-new commit** that cancels out those changes.
- Because existing commit hashes and parent links remain untouched, every teammate can run `git pull` cleanly with zero graph divergence.
- Use `git reset` **only** on local, unpushed commits (or private feature branches where nobody else has pulled your branch and rewriting history is expected).
- Running `git reset` on a shared branch rewrites history by moving the branch tip backward; pushing it requires `--force-with-lease` and breaks teammates' local histories.
- If a teammate has built work atop the old tip and runs `git pull`, Git merges the old commits right back in, resurrecting the bug you tried to remove.
- `git revert` also provides a clear audit trail in `git log`, showing both when a change entered production and who reverted it and why.
```bash
# Bad commit e91a204 is already on origin/main -> safe additive undo:
git revert e91a204
git push origin main

# Bad commit only exists locally -> safe to rewrite before pushing:
git reset --soft HEAD~1
```

**3. How do you revert a merge commit (`-m` flag), and what is the "re-merging a reverted branch" trap?**
- A regular commit has one parent, whereas a merge commit has **two (or more) parents**, making "the state before the commit" ambiguous without guidance.
- Running `git revert <merge-sha>` without `-m` fails with `error: commit ... is a merge but no -m option was given`.
- Passing `-m 1` tells Git to keep **parent 1** (the mainline branch you merged into, e.g. `main`) and generate an inverse patch removing everything brought in from **parent 2** (the feature branch).
- Always verify parent order with `git show <merge-sha> --no-patch` (`Merge: <parent1> <parent2>`).
- **The re-merging trap:** Suppose you merge `feat-x` into `main` (commit `M`), revert `M` on `main` (commit `R`), fix a bug on `feat-x`, and later merge `feat-x` into `main` again.
- Because `M` is already an ancestor of `main`, Git sees that the original commits on `feat-x` are already in `main`'s history and **only merges the brand-new fix commit**, silently keeping the rest of `feat-x` deleted per `R`!
- To fix this trap cleanly, you must **revert the revert commit (`R`)** on `main` before merging the follow-up fixes from `feat-x`.
```bash
git show 82b91c4 --no-patch         # Check Merge: <mainline_p1> <feature_p2>
git revert -m 1 82b91c4             # Creates revert commit R (say 55e01ab)
# Later, before re-merging feat-x:
git revert 55e01ab                  # Reapplies original feat-x changes
git merge feat-x                    # Now safely brings in new commits on feat-x
```

**4. What is `git reflog` and how does it let you recover from `git reset --hard`?**
- While `git log` walks the commit graph reachable from the current branch tip, `git reflog` (Reference Log) reads Git's private chronological journal of every movement of `HEAD` and local branch pointers.
- Every `commit`, `checkout`, `switch`, `reset`, `rebase`, `merge`, and `cherry-pick` appends a line to `.git/logs/HEAD` and `.git/logs/refs/heads/<branch>`.
- When you run `git reset --hard HEAD~3`, Git moves the branch pointer backward, making the last three commits unreachable from `main`, **but it does not delete those commit objects from `.git/objects/`**.
- Both the commit objects and their hashes remain recorded in `.git/logs/HEAD` until reflog expiration runs (`gc.reflogExpireUnreachable`, default **30 days**).
- By inspecting `git reflog`, you can find the exact commit hash (`HEAD@{1}`) that `HEAD` pointed to immediately before the `reset` entry (`HEAD@{0}`).
- Running `git reset --hard <old-sha>` (or creating a recovery branch `git branch rescue <old-sha>`) restores your branch, index, and working tree to that exact pre-disaster snapshot.
- Note that reflogs are strictly local to your repository clone and cannot recover **uncommitted** edits wiped by `--hard`.
```bash
$ git reflog -n 4
acb4969 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
0037b30 HEAD@{1}: commit: feat: add f3
a63a82f HEAD@{2}: commit: feat: add f2

$ git reset --hard 0037b30
HEAD is now at 0037b30 feat: add f3
```

**5. What is `ORIG_HEAD` and when does Git update it?**
- `ORIG_HEAD` is a special single-commit pointer stored in `.git/ORIG_HEAD` that acts as a built-in "quick undo" bookmark.
- Whenever you execute a command that moves `HEAD` in a potentially drastic or history-altering way—specifically `git reset`, `git merge`, `rebase`, `git pull`, or `git am`—Git writes the previous `HEAD` SHA to `ORIG_HEAD` first.
- Routine single-step commands like `git commit`, `git add`, `git switch`, or `git checkout <branch>` do **not** overwrite `ORIG_HEAD`.
- Its main convenience is recovering immediately after a bad merge, a mangled rebase, or an accidental `git reset --hard` without needing to search `git reflog`.
- Because any subsequent `reset`, `merge`, or `rebase` overwrites `.git/ORIG_HEAD`, it only remembers the **single most recent** major pointer move.
- Therefore, always verify where `ORIG_HEAD` points with `git log -n 3 ORIG_HEAD` or `git show --stat ORIG_HEAD` before running `git reset --hard ORIG_HEAD`.
- Note that `git reset --hard ORIG_HEAD` itself overwrites `ORIG_HEAD` with the commit you just reset away from, letting you toggle back and forth if needed.
- If you have already run multiple resets or rebases since the mistake, rely on `git reflog` instead of `ORIG_HEAD`.
```bash
# Immediately after a bad merge or rebase:
git log -n 2 ORIG_HEAD
git diff ORIG_HEAD..HEAD              # Inspect everything the last operation changed
git reset --hard ORIG_HEAD            # Restore exact state before the operation
```

**6. How do you unstage a file without losing your edits in the working directory?**
- Staging a file (`git add`) copies its snapshot into the Index (`.git/index`); unstaging removes that staged snapshot from the Index by replacing the Index entry with the version in `HEAD`, without touching the Working Tree.
- In modern Git (2.23+), the idiomatic command is `git restore --staged <file>` (or `-S`).
- Because `--worktree` is off when `--staged` is specified alone, `git restore --staged` modifies **only** the Index and leaves your working directory edits 100% intact.
- In legacy Git syntax, `git reset HEAD <file>` (or simply `git reset <file>`) performs the identical operation via path-specific mixed reset.
- If the file is brand-new (`new file:` in `git status`, meaning it didn't exist in `HEAD`), unstaging removes it from the Index and turns it back into an untracked file (`??`) on disk—again preserving its contents.
- Never pass `--worktree` alongside `--staged` (or `git restore` without `--staged`) unless you actually intend to discard your disk edits too.
```bash
$ git status -s
M  config.py
A  new_helper.py

$ git restore --staged config.py new_helper.py

$ git status -s
 M config.py
?? new_helper.py
```

**7. What is the difference between `git stash apply` and `git stash pop`?**
- Both commands take a saved stash entry (defaulting to `stash@{0}`, the most recent entry) and replay its changes onto your current working tree.
- By default, both restore staged and unstaged changes together into the working tree unless you pass `--index`, which tells Git to re-stage what was originally staged.
- `git stash apply` **keeps** the stash entry on the stash stack (`refs/stash`) after applying the patch.
- `git stash pop` applies the patch **and immediately runs `git stash drop`** to delete that entry from the stack if the application succeeds cleanly.
- `apply` is ideal when you want to apply the same temporary patch across multiple branches (for instance, testing a diagnostic patch on `main` and `release/v2`) or when you want a backup in case the changes cause issues.
- `pop` is ideal for the standard single-branch workflow ("shelve work, switch branches for a hotfix, return and resume") so your stash list stays tidy instead of accumulating stale entries.
- Importantly, if `git stash pop` encounters a **merge conflict**, Git **aborts the `drop` step** automatically so your work is not destroyed while resolving conflicts.
- After resolving conflicts from a failed `pop`, you must clean up the entry yourself with `git stash drop`, or use `git stash branch <new-branch>` next time to avoid conflicts altogether.
- Another subtle difference: if you have multiple stashes, passing no argument acts on `stash@{0}`, while `git stash apply stash@{2}` keeps index ordering stable whereas `pop` shifts higher indices down.
```bash
git stash apply stash@{0}          # Applies changes; stash@{0} remains in `git stash list`
git stash pop --index stash@{0}    # Restores staged/unstaged split AND drops on clean apply
git stash drop stash@{0}           # Manual cleanup needed if `pop` had conflicts
git stash branch fix/retry stash@{1}  # Safest option when working tree diverged heavily
```

**8. How are Git stashes represented internally in the object database?**
- Git does not invent a special stash file format; instead, every stash is stored as a **regular commit object** (with 2 or 3 parents) inside `.git/objects/`, tracked by the reference `refs/stash`.
- Multiple stashes are simply older values of `refs/stash` recorded in its reflog (`.git/logs/refs/stash`), which is why they are indexed as `stash@{0}`, `stash@{1}`, etc.
- Parent 1 (`stash@{0}^1`) is the `HEAD` commit that was checked out when you created the stash.
- Parent 2 (`stash@{0}^2`) is a commit whose tree holds the exact state of your **Index (Staging Area)** at stash time (`index on <branch>: ...`).
- The stash commit itself (`stash@{0}`) holds the tree of your **Working Tree** modifications, and its commit parents are `HEAD` and the Index commit.
- If you passed `-u` (`--include-untracked`) or `-a` (`--all`), Git creates a **Parent 3** (`stash@{0}^3`): a rootless commit (having no `parent` header) containing only the untracked/ignored files.
- Because stashes are real commits, you can inspect them with `git cat-file -p stash@{0}` or `git show stash@{0}`, and recover dropped stashes via `git fsck --unreachable`.
```bash
$ git cat-file -p stash@{0}
tree 488921aa03076cfedfb96a3038c11b1f521d1f1e
parent 7a788f6d211fbae35635efcb2a6f8e2db1e47bb9   # HEAD commit
parent f8d3c69a8751c3da327960a304e35bf87d5a8564   # Index commit (^2)
parent 82d53211aa9acef159bf637b690abfd6b0255e5a   # Untracked commit (^3, if -u/-a)
```

**9. Why doesn't `git stash` save untracked files by default, and how do you include them?**
- By default, `git stash` only snapshots differences in **tracked** files (files already committed in `HEAD` or newly staged in the Index).
- Git excludes untracked files by default to avoid sweeping up temporary scratch logs, local editor backup files, or untracked build artifacts when you simply want to pause tracked code changes.
- Equally important, stashing a file removes your edits from the working directory; excluding untracked files prevents Git from unexpectedly removing untracked local assets or untracked config files.
- Internally, skipping untracked files also avoids creating a third rootless parent commit (`^3`) unless explicitly requested.
- To include untracked files (while still respecting `.gitignore`), pass **`-u`** (`--include-untracked`): `git stash push -u -m "msg"`.
- To include **both** untracked files and files ignored by `.gitignore` (such as compiled binaries or `.env`), pass **`-a`** (`--all`): `git stash push -a -m "msg"`.
- Be very cautious with `-a` in repositories with massive ignored folders like `node_modules/` or `.venv/`, because Git will compress every file into `.git/objects/` and delete the directory from disk!
- A selective alternative if you only want one brand-new file stashed without using `-u` is to stage just that file (`git add new_file.py`) and run plain `git stash push`.
- You can also narrow a stash to specific paths using `-- <pathspec>` so unrelated dirty files remain untouched in your working tree.
```bash
git stash push -u -m "wip: includes new_helper.py"   # Tracked + untracked
git stash push -a -m "wip: includes ignored .env"    # Tracked + untracked + ignored
git stash push -m "wip: single file" -- app.py       # Stash only one specific path
git stash list                                       # Verify saved stash entry
```

**10. What does `git clean -fdx` do and why should you always run `-n` first?**
- `git clean` deletes **untracked** files and directories from the working tree that are not tracked by Git.
- Each letter in `-fdx` activates a distinct behavior:
  - **`-f`** (`--force`): Actually executes deletion (Git requires `-f` by default via `clean.requireForce = true` as a safety latch).
  - **`-d`**: Recurses into and deletes untracked directories in addition to top-level untracked files.
  - **`-x`**: Disables `.gitignore` filtering so ignored files and directories are deleted right alongside untracked files.
- Running `git clean -fdx` therefore wipes newly written unsaved source files, untracked scratch folders, build outputs (`dist/`, `target/`), downloaded dependencies (`node_modules/`), **and ignored local configuration files such as `.env`**.
- Because untracked and ignored files were never added or committed to `.git/objects/`, `git clean` deletion is **100% irreversible**—neither `git reflog` nor `git fsck` can bring them back.
- Always run a dry-run preview with **`-n`** (`--dry-run`)—for example `git clean -nd` or `git clean -ndx`—to inspect every path before deleting.
- If you want a fresh build by wiping **only** ignored artifacts while keeping brand-new untracked source files safe, use uppercase **`-X`** (`git clean -fdX`) instead of `-x`.
```bash
git clean -ndx    # Dry run: list every untracked AND ignored target first
git clean -fd     # Safer cleanup: removes untracked files/dirs, spares ignored .env/deps
git clean -fdX    # Safe build reset: removes ONLY ignored files/dirs
```

**11. How do you recover a deleted branch whose commits were never merged?**
- When you run `git branch -D <branch>`, Git deletes `refs/heads/<branch>` and that branch's private reflog file (`.git/logs/refs/heads/<branch>`).
- However, the commit objects remain untouched in `.git/objects/`, and **`HEAD`'s reflog (`.git/logs/HEAD`)** still records every commit you created or checked out while working on that branch.
- Run `git reflog` (or `git reflog --all` / `git log -g`) to find the commit SHA just before you switched away from the deleted branch.
- Inspect the candidate commit with `git show --stat <sha>` or `git log --oneline -n 5 <sha>` to confirm it is the lost branch tip.
- Recreate the branch directly at that commit using `git branch <branch-name> <sha>` (or `git switch -c <branch-name> <sha>`).
- If the reflog has already expired or been cleared, run `git fsck --lost-found` and inspect the commit hashes written to `.git/lost-found/commit/` to locate the dangling branch tip.
```bash
$ git branch -D feat/auth
Deleted branch feat/auth (was 4d8e91c).

$ git reflog -n 5
acb4969 (HEAD -> main) HEAD@{0}: checkout: moving from feat/auth to main
4d8e91c HEAD@{1}: commit: feat: add OAuth callback

$ git branch feat/auth 4d8e91c
```

**12. How do you completely purge a leaked password or `.env` file from Git history?**
- Simply deleting the file in a new commit (`git rm .env && git commit`) only removes it from the latest commit snapshot; the secret remains readable in every older commit inside `.git/objects/`.
- You must rewrite every commit in history using **`git filter-repo`**, the fast Python-based official replacement for the deprecated and slow `git filter-branch`.
- First and most importantly, **rotate or revoke the leaked credential immediately**—assume anyone or any automated bot who fetched the commit already copied the secret.
- Make a fresh clone (`git clone --no-local ...`) so you work cleanly (`filter-repo` enforces running on a fresh clone unless `--force` is passed).
- Run `git filter-repo --path .env --invert-paths` to remove `.env` across all commits and tags, or pass `--replace-text expressions.txt` to redact specific API keys inside tracked files without deleting the files.
- Because `filter-repo` automatically strips the `origin` remote as a safety guard against accidental pushes, inspect the cleaned repo with `git log --all -- .env` and then re-add `origin`.
- Force-push all branches and tags (`git push --force --all origin && git push --force --tags origin`), request server-side PR cache cleanup from your Git provider if applicable, and instruct all teammates to **delete old clones and re-clone**.
```bash
git clone --no-local /path/to/repo cleanup-repo && cd cleanup-repo
git filter-repo --path .env --invert-paths
git log --all --full-history -- .env    # Confirm empty output
git remote add origin git@github.com:org/repo.git
git push --force --all origin && git push --force --tags origin
```

**13. Why is `git commit --amend` unsafe on commits that have already been pushed?**
- Git commit objects are strictly **immutable**: a commit's SHA hash is derived cryptographically from its tree snapshot, parent SHA(s), author/committer name/email, timestamps, and commit message.
- Running `git commit --amend` cannot modify the existing commit object; instead, it creates a **brand-new commit object** (`C2'`) pointing to the same parent (`C1`) with a **different SHA hash**, then moves your branch pointer from `C2` to `C2'`.
- If `C2` was already pushed to a shared remote branch, teammates may have already pulled `C2` and built new commits (`C3`, `C4`) on top of `C2`.
- When you next run `git push`, the remote rejects it as a non-fast-forward update because `C2'` is not a descendant of `C2`.
- If you override that rejection with `git push --force`, the remote discards `C2` and replaces it with `C2'`.
- When collaborators subsequently run `git pull`, Git sees divergent histories (`C2` locally vs `C2'` remotely) and merges them together—creating duplicate commits with identical changes, noisy merge commits, and unnecessary conflicts.
- If a commit is already on a shared branch like `main`, use `git revert` or create a new follow-up fix commit instead of amending.
- Rule: Amend freely on unpushed local commits or personal PR branches (where you coordinate or use `--force-with-lease`), never on shared branches.
```bash
# Safe ONLY before pushing (or on a private PR branch before review):
git add forgotten_test.py
git commit --amend --no-edit
git push --force-with-lease origin feat/my-pr
# On shared branches like main, add a corrective commit instead:
git commit -m "fix: add missing test for auth module"
```

**14. What is a dangling commit in Git and when is it permanently garbage-collected?**
- An **unreachable commit** is any commit object in `.git/objects/` that cannot be reached by traversing parent links from any branch (`refs/heads/*`), tag (`refs/tags/*`), `HEAD`, or `refs/stash`.
- A **dangling commit** is specifically an unreachable commit that has **no unreachable child commits pointing to it**—in other words, it is the tip of an orphaned history branch.
- Dangling commits are created routinely whenever you run `git reset --hard`, `git commit --amend`, `git rebase`, `git branch -D`, or leave commits behind in detached `HEAD` state.
- Even though a commit is dangling from the branch graph, Git does **not** delete it immediately from `.git/objects/`.
- Two separate retention clocks protect it before permanent removal by `git gc` / `git prune`:
  1. **Reflog retention:** `gc.reflogExpireUnreachable` keeps the commit hash anchored in reflogs for **30 days** by default (while reachable entries stay **90 days** via `gc.reflogExpire`).
  2. **Object pruning grace period:** Once all reflog references expire (or are deleted), `gc.pruneExpire` protects loose unreachable objects for **2 weeks** by default before `git gc` permanently deletes them from disk.
- Until that final prune occurs, you can inspect and rescue dangling commits using `git fsck --lost-found` and `git show <sha>`.
- Note that running `git gc --prune=now` manually overrides the 2-week grace period and purges dangling objects immediately.
```bash
git fsck --lost-found                  # Lists dangling commits & writes SHAs to .git/lost-found/commit/
git show --stat <dangling-sha>         # Inspect the orphaned commit
git branch rescued <dangling-sha>      # Make it reachable again before gc prunes it
git config gc.pruneExpire              # Inspect configured grace period (default: 2.weeks.ago)
```

**15. How do you split the most recent commit into two separate commits using `git reset`?**
- Suppose your last commit (`HEAD`) bundled two unrelated changes (e.g. a backend bug fix in `api.py` and a CSS tweak in `style.css`), and you haven't pushed yet.
- Run a **mixed reset** back one commit: `git reset HEAD~1` (since `--mixed` is default).
- This moves the branch pointer back to `HEAD~1` and resets the Index, while keeping both `api.py` and `style.css` changes intact as **unstaged modifications** in your Working Tree.
- Stage only the first logical change (`git add api.py`)—or even individual hunks with `git add -p` if both changes occurred inside the same file.
- Commit the first logical unit with a clean commit message (`git commit -m "fix: validate API payload"`).
- Finally, stage the remaining changes (`git add style.css`) and create the second commit (`git commit -m "style: align submit button"`).
- Your history now cleanly contains two atomic commits instead of one mixed commit, with identical final file contents.
```bash
git reset HEAD~1                       # Unwind 1 commit; keep changes unstaged on disk
git add api.py
git commit -m "fix: validate API payload"
git add style.css
git commit -m "style: align submit button"
```
