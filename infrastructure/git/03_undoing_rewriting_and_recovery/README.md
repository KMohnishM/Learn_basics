# Module 3: Undoing, Rewriting History, and Recovery

In day-to-day software engineering, mistakes are inevitable: staging the wrong file, committing directly to `main`, leaving debug statements behind, deleting an unmerged branch, or accidentally committing an API secret. What separates a panicked developer from a confident Git practitioner is understanding how Git stores snapshots and how each undo command manipulates Git's internal pointers and data structures.

This module covers the complete spectrum of undoing work in Git: discarding local edits safely, shifting history locally with `git reset` and `git commit --amend`, undoing shared commits cleanly with `git revert`, shelving work in progress with `git stash`, recovering "lost" commits through `git reflog` and `git fsck`, and rewriting repository-wide history with `git filter-repo`.

---

## 1. The Philosophy of Undoing in Git

### 1.1 The Three Trees Mental Model

Almost every undo operation in Git moves data between—or resets pointers across—three distinct state layers, often called Git's **Three Trees**:

```text
+--------------------+      git add       +--------------------+     git commit     +--------------------+
|   Working Tree     | -----------------> |   Index (Staging)  | -----------------> |   HEAD (Repo DB)   |
| (Files on disk)    |                    | (Next commit tree) |                    | (Current commit)   |
+--------------------+ <----------------- +--------------------+ <----------------- +--------------------+
                         git restore          git restore --staged  git reset / checkout
```

1. **Working Tree (Working Directory):** The actual files and directories checked out on your filesystem that you edit in your IDE.
2. **Index (Staging Area):** A binary file (`.git/index`) holding the compressed tree snapshot that will become the *next* commit when you run `git commit`.
3. **HEAD (Repository / Commit Graph):** A symbolic reference (`.git/HEAD`) pointing to the tip of your current branch (for example `ref: refs/heads/main`), which in turn points to an immutable commit object in `.git/objects/`.

Understanding which of these three trees an undo command modifies prevents accidental data loss.

### 1.2 Safe vs. Destructive Undo Operations

In Git, "undoing" falls into two fundamentally different categories depending on whether the target changes exist **only locally** or have already been **shared with others** (pushed to a remote branch that teammates pull from):

| Category | Strategy | History Effect | Examples |
| :--- | :--- | :--- | :--- |
| **Additive / Non-destructive** | Record a *new* commit that reverses earlier changes | Preserves existing SHA hashes; safe for shared branches | `git revert`, `git checkout -b` |
| **Local History Rewrite** | Move branch pointers or create replacement commits | Replaces commit SHAs; safe **only** for unpushed or private feature branches | `git commit --amend`, `git reset`, `git rebase -i`, `git filter-repo` |
| **Working Tree Discard** | Overwrite uncommitted edits on disk or delete untracked files | **Irreversible** by Git if changes were never staged/committed | `git restore <file>`, `git reset --hard`, `git clean -fdx` |

**The Golden Rule of Shared History:**
Never rewrite commits (`reset`, `amend`, `rebase`, `filter-repo`) that have already been pushed to a shared branch (`main`, `develop`, or a collaborator's branch) unless the entire team has explicitly coordinated a rewrite. Doing so diverges commit graphs and forces every collaborator to resolve phantom duplicates or re-clone.

### 1.3 Why Git Rarely Deletes Committed Data Immediately

Unlike traditional file systems where overwriting or deleting a file immediately frees blocks on disk, Git is an **append-only content-addressable object store**:

- Once you run `git commit` (or even `git add`), Git compresses the file contents into a `blob` object inside `.git/objects/` addressed by its SHA-1 (or SHA-256) hash.
- When you run `git reset --hard`, `git commit --amend`, or `git branch -D`, Git does **not** delete those commit, tree, or blob objects from `.git/objects/`. It merely updates or removes the human-readable reference pointers (`refs/heads/...`) that point to them.
- Unreferenced objects remain on disk until Git's garbage collector (`git gc`) runs—and even then, Git protects objects referenced by the **reflog** for weeks (`30` to `90` days by default).

The **one critical exception** is data that has **never been added or committed** (untracked files or unstaged working tree modifications). Because Git never wrote those bytes into `.git/objects/`, commands like `git restore <file>`, `git reset --hard`, or `git clean -f` will permanently destroy them.

---

## 2. Discarding Local Changes (`git restore` and `git clean`)

Before Git 2.23 (2019), `git checkout` was overloaded to both switch branches and discard file edits, causing widespread confusion. Modern Git splits these responsibilities cleanly: `git switch` changes branches, and `git restore` restores file contents.

### 2.1 How `git restore` Targets the Three Trees

`git restore` reads file snapshots from a **source** (defaulting to the Index, or `--source=<commit>`) and writes them to a **target** (`--worktree` by default, `--staged`, or both `-SW`):

```text
  Source Snapshot               Target Tree
  ---------------               -----------
  Index (default)       --->    Working Tree (default, -W)
  HEAD (with --staged)  --->    Index (--staged, -S)
  <commit> (--source=X) --->    Working Tree and/or Index
```

### 2.2 Practical `git restore` Workflows

#### Discard unstaged modifications in the working tree
This replaces the working tree copy of `src/config.py` with whatever version is currently in the Index (or `HEAD` if nothing is staged for that file):

```bash
$ git status -s
 M src/config.py
 M README.md

$ git restore src/config.py

$ git status -s
 M README.md
```

Legacy equivalent (still widely seen in older scripts):
```bash
$ git checkout -- src/config.py
```

Warning: Unstaged edits in `src/config.py` are permanently overwritten on disk.

#### Unstage a file without losing working tree edits
When you ran `git add .` too eagerly and want to unstage `secrets.json` while keeping your edits in the file:

```bash
$ git status -s
M  secrets.json
M  app.py

$ git restore --staged secrets.json

$ git status -s
M  app.py
 M secrets.json
```

Notice the status indicator shifts from `M ` (staged) to ` M` (modified in working tree only). Your edits on disk remain completely intact.

#### Restore a file from an earlier commit
Suppose `src/parser.py` was refactored two commits ago (`HEAD~2`), and you want that older version back in your working tree to inspect or stage:

```bash
$ git restore --source=HEAD~2 src/parser.py
$ git status -s
 M src/parser.py
```

If you want to pull the older version into **both** the Index and Working Tree immediately:

```bash
$ git restore --source=HEAD~2 --staged --worktree src/parser.py
# Short form:
$ git restore -s HEAD~2 -SW src/parser.py
```

### 2.3 Cleaning Untracked Files with `git clean`

`git restore` only affects **tracked** files. Newly created untracked files and build artifacts are untouched by `git restore` or `git reset --hard`. To remove untracked files from the working directory, Git provides `git clean`.

Because `git clean` permanently deletes files that Git has never stored in its object database, **always run a dry-run (`-n`) first**:

| Flag | Meaning |
| :--- | :--- |
| `-n` / `--dry-run` | Show what *would* be deleted without deleting anything |
| `-f` / `--force` | Required by default (`clean.requireForce = true`) to actually delete files |
| `-d` | Include untracked directories in addition to untracked files |
| `-x` | Remove ignored files too (e.g., `node_modules/`, `.env`, build outputs) |
| `-X` | Remove **only** ignored files (keeps non-ignored untracked work) |

Example walkthrough:

```bash
$ git status -s
?? debug.log
?? tmp_build/

# Step 1: Preview what will be removed (dry run)
$ git clean -nd
Would remove debug.log
Would remove tmp_build/

# Step 2: Execute removal of untracked files and directories
$ git clean -fd
Removing debug.log
Removing tmp_build/

# Step 3: Remove ignored build artifacts as well (caution: deletes .env if ignored!)
$ git clean -ndx
Would remove .env
Would remove dist/

# Remove ONLY ignored files (safer for wiping build caches without losing new code files)
$ git clean -fdX
Removing dist/
```

---

## 3. `git reset` Deep Dive

While `git restore` copies file contents without moving branches, `git reset` moves the **current branch pointer** (referenced by `HEAD`) to a target commit, and optionally resets the Index and Working Tree to match that commit.

### 3.1 How `git reset` Operates Across the Three Trees

Imagine your commit graph looks like this, with `main` pointing to commit `C3`:

```text
C1 <--- C2 <--- C3 (HEAD -> main)
```

You run `git reset <mode> C1` (or `HEAD~2`). All three modes move `main` back to `C1`, but they differ in whether they overwrite the Index and Working Tree:

```text
Mode       | HEAD/Branch | Index (Staging)   | Working Tree (Disk)
-----------+-------------+-------------------+--------------------
--soft     | Moves to C1 | Unchanged (at C3) | Unchanged (at C3)
--mixed    | Moves to C1 | Resets to C1      | Unchanged (at C3)
--hard     | Moves to C1 | Resets to C1      | Resets to C1
```

Let's examine each mode with real behavior and outputs.

### 3.2 `git reset --soft`: Move Branch Pointer Only

`--soft` moves `main` backward while leaving both the **Index** and **Working Tree** untouched. Every change from `C2` and `C3` immediately appears as **staged changes ready to commit** on top of `C1`.

**Primary use case:** Combining (squashing) your last 2–3 messy local commits ("WIP", "fix typo", "oops") into one clean commit before pushing.

```bash
$ git log --oneline -n 4
d92a41c (HEAD -> feat/auth) wip: fix lint
a18f302 wip: handle edge case
7c04e11 feat: add JWT middleware
3b9102a (main) chore: initial setup

# Move feat/auth back 3 commits, keeping all changes staged
$ git reset --soft HEAD~3

$ git status
On branch feat/auth
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   auth.py
	new file:   middleware.py

# Create a single clean commit containing all work from those 3 commits
$ git commit -m "feat: implement JWT authentication middleware"
[feat/auth 5e42b90] feat: implement JWT authentication middleware
 2 files changed, 84 insertions(+)
 create mode 100644 middleware.py
```

### 3.3 `git reset --mixed` (Default): Move Branch Pointer and Reset Index

When you omit the mode flag, `git reset` defaults to `--mixed`. It moves the branch pointer to the target commit AND resets the Index to match that target commit, while leaving your **Working Tree** intact. Consequently, all changes from the undone commits become **unstaged modifications**.

**Primary use case:** Splitting a monolithic commit into multiple smaller, logical commits, or re-reviewing changes before staging selectively.

```bash
$ git log --oneline -n 2
9f12c04 (HEAD -> main) feat: update API and fix unrelated CSS
3b9102a chore: initial setup

# Undo the last commit; changes stay on disk as unstaged edits
$ git reset HEAD~1
Unstaged changes after reset:
M	api.py
M	styles.css

$ git status -s
 M api.py
 M styles.css

# Stage and commit them separately
$ git add api.py
$ git commit -m "feat: add pagination to users endpoint"
[main 44a1d19] feat: add pagination to users endpoint
 1 file changed, 18 insertions(+)

$ git add styles.css
$ git commit -m "fix: align navbar buttons"
[main 81c92f0] fix: align navbar buttons
 1 file changed, 4 insertions(+), 2 deletions(-)
```

### 3.4 `git reset --hard`: Move Branch, Reset Index, Overwrite Working Tree

`--hard` moves the branch pointer, resets the Index, **and overwrites every tracked file in the Working Tree** to match the target commit.

**Critical Warning:**
1. Any **uncommitted** edits in tracked files (staged or unstaged) are **permanently lost**—Git never created commit or blob objects for unstaged edits.
2. Committed changes that were reset away are **not** immediately lost—they remain recoverable via `git reflog` until garbage collection expires them.
3. Untracked files remain untouched by `git reset --hard`.

```bash
$ git status -s
M  app.py
?? notes.txt

$ git reset --hard HEAD~1
HEAD is now at 3b9102a chore: initial setup

$ git status -s
?? notes.txt
```

Notice `app.py` was reverted to commit `3b9102a` (uncommitted edits to `app.py` are gone forever), while untracked `notes.txt` was left untouched.

### 3.5 Path-Specific `git reset` (No Branch Movement)

When you pass a file path (`git reset [<commit>] -- <path>`), `git reset` behaves completely differently:
- It **never** moves `HEAD` or the branch pointer.
- It **never** touches the Working Tree (`--soft` and `--hard` are disallowed with paths).
- It simply copies the file's entry from `<commit>` (default `HEAD`) into the **Index**.

```bash
# Unstage config.yaml (legacy equivalent of: git restore --staged config.yaml)
$ git reset HEAD config.yaml
Unstaged changes after reset:
M	config.yaml

# Stage the version of config.yaml from two commits ago into the Index
$ git reset HEAD~2 -- config.yaml
```

---

## 4. `git revert` (Safe Undo for Shared History)

When a bad commit has already been pushed to a shared branch (`main`, `release`, or a colleague's feature branch), you must **not** erase it with `git reset`. Doing so rewrites history and causes split-brain divergence when teammates pull or push.

Instead, use `git revert`, which computes the **inverse patch** of one or more commits and records a **brand-new commit** that cancels out the bad changes while preserving full audit history.

```text
Before revert:
  C1 <--- C2 (bug!) <--- C3 (HEAD -> main)

After `git revert C2`:
  C1 <--- C2 (bug!) <--- C3 <--- C4 (Revert "C2") (HEAD -> main)
```

Notice `C2` remains in history, `C3` keeps its exact SHA, and `C4` cleanly restores the pre-`C2` state for those lines without touching `C3` (unless both modified the exact same lines, in which case Git prompts you to resolve a conflict).

### 4.1 Reverting a Single Commit and a Range

```bash
$ git log --oneline -n 4
f83a192 (HEAD -> main) docs: update deployment guide
4c71d0e feat: enable experimental cache
9a12b88 feat: add rate limiter
1024e55 chore: baseline

# Revert the experimental cache commit (creates a new commit immediately)
$ git revert 4c71d0e
[main d102f4b] Revert "feat: enable experimental cache"
 1 file changed, 12 deletions(-)

# Revert without auto-committing (-n / --no-commit) so you can inspect or batch reverts
$ git revert -n 9a12b88
$ git status -s
D  rate_limiter.py
$ git commit -m "revert: temporarily disable rate limiter for load test"
```

To revert a range of commits:

```bash
# Reverts C2 and C3 (A..B excludes A and includes B), creating one revert commit per commit
$ git revert 1024e55..9a12b88

# Revert a range into ONE combined revert commit using -n
$ git revert -n 1024e55..9a12b88
$ git commit -m "revert: roll back rate limiter and cache changes"
```

### 4.2 Reverting a Merge Commit (`-m` Mainline Parent)

A regular commit has **1 parent**, so Git unambiguously knows what "before this commit" means. A **merge commit** has **2 (or more) parents**:

```text
        P1 (main before merge)
       /  \
C1 --- A    M (Merge commit) <--- HEAD
       \  /
        P2 (feature branch tip)
```

If you run `git revert M` without flags, Git refuses:

```bash
$ git revert 82b91c4
error: commit 82b91c4e91f0... is a merge but no -m option was given.
fatal: revert failed
```

You must specify `-m <parent-number>` to tell Git which parent represents the **mainline** you want to keep:
- **`-m 1`:** Keep parent 1 (almost always the target branch you merged *into*, such as `main`), and undo everything brought in from parent 2 (the feature branch).
- **`-m 2`:** Keep parent 2 (the feature branch), and undo changes that happened on parent 1 since the merge base (rarely what you want).

Let's inspect a merge commit first so we are 100% sure which parent is `1` and which is `2`:

```bash
$ git show 82b91c4 --no-patch
commit 82b91c4e91f0d3b7c89a21f45e1092a3c4d5e6f7
Merge: 1a2b3c4 9f8e7d6
Author: Alice Dev <alice@example.com>
Date:   Mon Dec 14 10:15:00 2026 +0530

    Merge pull request #42 from alice/feat-payments
```

In the `Merge:` header, the first hash (`1a2b3c4`) is parent `1` (`main`), and the second hash (`9f8e7d6`) is parent `2` (`feat-payments`).

```bash
# Revert the merge, keeping main (parent 1) and dropping feat-payments changes
$ git revert -m 1 82b91c4
[main 55e01ab] Revert "Merge pull request #42 from alice/feat-payments"
 4 files changed, 210 deletions(-)
```

### 4.3 The "Re-Merging a Reverted Branch" Trap

This is one of the most notorious pitfalls in Git:

1. You merge `feat-payments` into `main` via merge commit `M`.
2. Production breaks, so on `main` you run `git revert -m 1 M`, creating commit `R` (which deletes the `feat-payments` changes from `main`).
3. Meanwhile, developers continue fixing bugs on `feat-payments` and commit `F_fix`.
4. Later, you run `git merge feat-payments` back into `main`.

**What goes wrong?**
Git computes the merge base between `main` and `feat-payments`. Because `M` already merged `P2` into `main`, the original `feat-payments` commits are **already ancestors of `main`**. Therefore, Git sees only the *new* commit `F_fix` as unmerged—and silently leaves all earlier `feat-payments` files deleted as decided by `R`!

```text
         P1 --- M --- R (reverted P2!) --- M2 (only applies F_fix, misses P2!)
        /      /                          /
C1 --- B --- P2 --------------------> F_fix
```

**How to fix it properly:**
Before re-merging `feat-payments` (or after fixing it on the branch), **revert the revert commit `R`** on `main`:

```bash
# Restore the original feature branch changes onto main
$ git revert 55e01ab
[main 77c4e02] Reapply "Merge pull request #42 from alice/feat-payments"
 4 files changed, 210 insertions(+)

# Now merge the follow-up fixes from feat-payments
$ git merge feat-payments
```

Alternatively, if `feat-payments` was never pushed publicly or can be recreated, rebase `feat-payments` with `--no-ff` or `--reapply-cherry-picks` onto a new branch from `main` so its commits get fresh SHAs that `main` has never seen.

---

## 5. `git commit --amend`

Often right after committing, you notice a typo in the commit message or realize you forgot to `git add` one file. `git commit --amend` fixes the most recent commit cleanly.

### 5.1 What `--amend` Actually Does Internally

Contrary to how it feels, `git commit --amend` does **not** edit an existing commit object in place—Git objects are immutable! Instead, it takes the current **Index**, combines it with the **parent of `HEAD`** (`HEAD^`), and creates a **brand-new commit object** with a new SHA hash, then updates the branch pointer to point to this replacement commit:

```text
Before --amend:
  C1 <--- C2 (HEAD -> main)

After `git commit --amend`:
  C1 <--- C2 (now orphaned, only in reflog)
   \
    +--- C2' (HEAD -> main)   [new SHA!]
```

### 5.2 Common `--amend` Commands

```bash
# 1. Fix only the commit message (opens $EDITOR if -m is omitted)
$ git commit --amend -m "fix: handle null token in auth middleware"
[main e4a91b2] fix: handle null token in auth middleware
 Date: Mon Dec 14 10:30:12 2026 +0530
 1 file changed, 5 insertions(+)

# 2. Add a forgotten file to the last commit WITHOUT changing the message
$ git add tests/test_auth.py
$ git commit --amend --no-edit
[main 91c8f04] fix: handle null token in auth middleware
 Date: Mon Dec 14 10:30:12 2026 +0530
 2 files changed, 28 insertions(+)

# 3. Reset author metadata and timestamp to current git config & clock
$ git commit --amend --reset-author --no-edit
```

**Rule of thumb:** Because `--amend` replaces `C2` with `C2'` (different SHA), only amend commits that exist **locally** or on a **personal feature branch** where rewriting history is expected. Never amend a commit already pushed to `main`.

---

## 6. `git reflog` (The Ultimate Safety Net)

If `git log` shows the **public history** reachable from a branch tip, `git reflog` (Reference Log) shows the **private local history** of where your `HEAD` and branch pointers have moved inside your local `.git` directory.

### 6.1 How Reflogs Work Under the Hood

Every time `HEAD` or a branch tip changes—via `commit`, `checkout`, `switch`, `reset`, `rebase`, `merge`, `pull`, or `cherry-pick`—Git appends a line to plain-text log files inside `.git/logs/`:
- `.git/logs/HEAD`: Tracks every movement of `HEAD` across all branches and detached states.
- `.git/logs/refs/heads/<branch>`: Tracks movements of a specific branch tip.

Note: Reflogs are **purely local**; they are never pushed to or fetched from remotes.

Let's inspect `.git/logs/HEAD` directly to demystify it:

```text
<old-sha> <new-sha> <committer> <timestamp> <tz> <tab> <action: message>
```

```bash
$ git reflog -n 6
acb4969 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
0037b30 HEAD@{1}: checkout: moving from feat/experimental to main
1afcda7 HEAD@{2}: commit: feat: experimental work
0037b30 HEAD@{3}: checkout: moving from main to feat/experimental
0037b30 HEAD@{4}: commit: feat: add f3
a63a82f HEAD@{5}: commit: feat: add f2
```

Notice `HEAD@{n}` syntax:
- `HEAD@{0}` is where `HEAD` is right now.
- `HEAD@{1}` is where `HEAD` was one movement ago.
- You can also use timestamps: `main@{yesterday}`, `HEAD@{2.hours.ago}`, or `git log -g` to view reflog entries in full commit log format.

### 6.2 Reflog Retention and Expiration

Reflog entries do not live forever; Git garbage collection (`git gc`) prunes stale entries according to two configuration settings:

| Config Key | Default | Meaning |
| :--- | :--- | :--- |
| `gc.reflogExpire` | `90 days` | How long entries reachable from the current branch tip remain in the reflog |
| `gc.reflogExpireUnreachable` | `30 days` | How long entries **not** reachable from any branch tip (such as commits dropped by `reset --hard` or failed rebases) remain in the reflog |

Because unreachable reflog entries stick around for 30 days by default, you have a generous safety window to rescue lost commits.

### 6.3 Common Recovery Scenarios Using `reflog` and `ORIG_HEAD`

#### Scenario A: Recovering from an accidental `git reset --hard`
```bash
# Oops! Wiped 3 commits
$ git reset --hard HEAD~3
HEAD is now at acb4969 chore: initial base

# Inspect reflog to find the commit before reset
$ git reflog -n 4
acb4969 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
0037b30 HEAD@{1}: commit: feat: add f3
a63a82f HEAD@{2}: commit: feat: add f2
750381e HEAD@{3}: commit: feat: add f1

# Jump straight back to 0037b30 (or HEAD@{1})
$ git reset --hard 0037b30
HEAD is now at 0037b30 feat: add f3
```

#### Scenario B: Using `ORIG_HEAD` for immediate undo
Whenever you run a "dangerous" pointer-moving command (`reset`, `merge`, `rebase`, `pull`), Git saves the previous `HEAD` location in `.git/ORIG_HEAD` before moving `HEAD`.

```bash
# Immediately undo a messy merge or bad rebase you just finished
$ git reset --hard ORIG_HEAD
```

Caution: Because a subsequent `reset` or `rebase` overwrites `ORIG_HEAD`, verify with `git log -n 3 ORIG_HEAD` or `git reflog` if you ran other commands afterward.

#### Scenario C: Recovering a deleted unmerged branch
When you run `git branch -D feat/experimental`, Git deletes both `refs/heads/feat/experimental` and its branch reflog `.git/logs/refs/heads/feat/experimental`. However, `.git/logs/HEAD` still remembers the commit you made while checked out on that branch!

```bash
$ git branch -D feat/experimental
Deleted branch feat/experimental (was 1afcda7).

$ git reflog -n 5
acb4969 (HEAD -> main) HEAD@{0}: checkout: moving from feat/experimental to main
1afcda7 HEAD@{1}: commit: feat: experimental work

# Recreate the branch at the exact lost commit
$ git branch feat/experimental 1afcda7
$ git switch feat/experimental
Switched to branch 'feat/experimental'
```

---

## 7. Dangling Objects and `git fsck`

What happens if:
- You created commits in **detached HEAD** mode, switched back to `main`, and weeks passed so the reflog entry rotated or was manually expired?
- You dropped a stash (`git stash drop`) and want it back (remember, `refs/stash` reflog is cleared when you drop)?
- Someone gave you a repo where branch reflogs were wiped?

As long as `git gc` / `git prune` has not physically purged unreferenced objects (by default Git keeps loose unreachable objects for `2 weeks` per `gc.pruneExpire`), those objects still reside inside `.git/objects/` as **unreachable** and **dangling** objects.

### 7.1 Unreachable vs. Dangling Objects

- **Unreachable object:** Any commit, tree, or blob in `.git/objects/` that cannot be reached by following parent pointers from any branch, tag, or `HEAD`.
- **Dangling object:** An unreachable object that *no other unreachable object points to*—meaning it is the **tip** of an orphaned chain of commits (or an orphaned blob from `git add` that was never committed).

### 7.2 Recovering Lost Commits and Stashes with `git fsck --lost-found`

`git fsck` verifies the integrity and connectivity of the object database. Adding `--lost-found` writes every dangling commit hash into `.git/lost-found/commit/` and every dangling blob into `.git/lost-found/other/`.

```bash
$ git fsck --lost-found
Checking object directories: 100% (256/256), done.
dangling commit 1afcda7c8ebe93ebc084f472ac6f10a9ea2fcca9
dangling blob 3b18e512dba79e4fc8300dd08eb22e13c91097d0
```

You can inspect each dangling commit cleanly with `git log` or `git show`:

```bash
# Inspect all dangling commits (with summary and diffstat)
$ git show --stat 1afcda7c8ebe93ebc084f472ac6f10a9ea2fcca9
commit 1afcda7c8ebe93ebc084f472ac6f10a9ea2fcca9
Author: Alice Dev <alice@example.com>
Date:   Mon Dec 14 09:43:15 2026 +0530

    feat: experimental work

 exp.txt | 1 +
 1 file changed, 1 insertion(+)

# Recover it by pointing a new branch to it
$ git branch recovered-experiment 1afcda7c8ebe93ebc084f472ac6f10a9ea2fcca9
```

To inspect a **dangling blob** (e.g., a file you ran `git add` on, then discarded with `git reset --hard` before ever committing):

```bash
$ git cat-file -p 3b18e512dba79e4fc8300dd08eb22e13c91097d0
hello world - important unsaved algorithm
```

You can redirect that output back to a file:
```bash
$ git cat-file -p 3b18e512dba79e4fc8300dd08eb22e13c91097d0 > recovered_algorithm.py
```

#### Recovering a dropped stash (`git stash drop` / `git stash clear`)
Because every stash is actually a commit object, dropping a stash makes that commit dangling! You can find all unreachable commits whose commit messages start with `WIP on` or `On <branch>`:

```bash
$ git fsck --unreachable | grep commit
unreachable commit dbfba1a3cd87fa2a67e8a00df5e4a2ec80fd2fe1

$ git show --stat dbfba1a3cd87fa2a67e8a00df5e4a2ec80fd2fe1
commit dbfba1a3cd87fa2a67e8a00df5e4a2ec80fd2fe1
Merge: 7a788f6 f8d3c69 82d5321
...
    On main: wip: testing stash internals

# Re-apply the dropped stash directly by its commit hash!
$ git stash apply dbfba1a3cd87fa2a67e8a00df5e4a2ec80fd2fe1
```

---

## 8. `git stash` Deep Dive

Often you are mid-way through editing files when an urgent bug fix requires switching branches immediately. You are not ready to commit messy half-written code, yet `git switch` may refuse if the target branch touches the same files. `git stash` temporarily shelves your uncommitted modifications onto a stack and restores a clean working directory.

### 8.1 Essential `git stash` Commands

| Command | Behavior |
| :--- | :--- |
| `git stash` / `git stash push` | Stashes **tracked** staged + unstaged modifications; leaves untracked & ignored files alone |
| `git stash push -m "msg"` | Stashes with a descriptive label (preferred over bare `git stash`) |
| `git stash push -u` | Includes **untracked** files (new files not yet `git add`ed) |
| `git stash push -a` | Includes both untracked **and** `.gitignore`d files (rarely needed; careful with `node_modules`!) |
| `git stash push -S` (`--staged`) | Stashes **only** currently staged changes, leaving unstaged changes in the working tree |
| `git stash push -p` | Interactive hunk-by-hunk stashing |
| `git stash push -m "msg" -- file1` | Stashes only changes matching the given pathspec |
| `git stash list` | Lists all entries on the stash stack (`stash@{0}`, `stash@{1}`, ...) |
| `git stash show [-p] [stash@{n}]` | Shows diffstat (or full patch with `-p`) of a stash |
| `git stash apply [stash@{n}]` | Re-applies stash onto current working tree **and keeps** the stash entry |
| `git stash pop [stash@{n}]` | Re-applies stash **and drops** it (unless a merge conflict occurs) |
| `git stash drop [stash@{n}]` | Deletes a single stash entry |
| `git stash clear` | Deletes **all** stash entries |
| `git stash branch <name> [stash@{n}]` | Creates a new branch at the commit where the stash was created, checks it out, applies & drops the stash |

### 8.2 Practical `git stash` Session and Conflict Handling

```bash
$ git status -s
 M app.py
?? scratch.sql

# Stash tracked + untracked files with a clear message
$ git stash push -u -m "wip: refactor billing retry logic"
Saved working directory and index state On main: wip: refactor billing retry logic

$ git status
On branch main
nothing to commit, working tree clean

$ git stash list
stash@{0}: On main: wip: refactor billing retry logic

$ git stash show -p stash@{0}
diff --git a/app.py b/app.py
index 12a34b5..98c76d1 100644
--- a/app.py
+++ b/app.py
@@ -1,3 +1,4 @@
+# TODO: exponential backoff
 def charge():
     pass
```

#### `apply` vs. `pop`
- `git stash apply`: Restores changes into the working tree and **retains** `stash@{0}` in the stash list. Safe when you want to apply the same patch across multiple branches or want insurance against a messy conflict.
- `git stash pop`: Equivalent to `apply` followed by `drop`. Note that if `pop` triggers a merge conflict, Git **aborts the `drop`** so you don't lose your stashed work while resolving conflicts—you must run `git stash drop` manually after resolving.

#### Resolving Stash Conflicts Cleanly with `git stash branch`
If `main` has diverged heavily since you created `stash@{0}`, running `git stash pop` may cause painful conflicts. Instead, turn the stash into its own branch starting from the exact commit where the stash was originally captured:

```bash
$ git stash branch feat/billing-retry stash@{0}
Switched to a new branch 'feat/billing-retry'
On branch feat/billing-retry
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
	modified:   app.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	scratch.sql

Dropped stash@{0} (dbfba1a3cd87fa2a67e8a00df5e4a2ec80fd2fe1)
```

Because `feat/billing-retry` starts at the stash's original base commit, it applies with **zero conflicts**! You can then commit cleanly and merge/rebase onto `main`.

### 8.3 How Stashes Are Stored Internally (2 or 3 Parents!)

A stash is **not** a magic separate storage format—it is simply a special **merge-like commit graph** pointed to by `refs/stash`, with multiple entries stored in `refs/stash`'s reflog (`.git/logs/refs/stash`).

When you run `git stash push -u`, Git builds a stash commit `S` with **up to 3 parents**:

```text
          HEAD commit (Parent 1: base snapshot)
          /          \
         |            v
         |       Index commit (Parent 2: staged state)
          \          /
           v        v
  S (Stash Commit: Working Tree state)
           ^
          /
  Untracked Commit (Parent 3: rootless commit, only created with -u or -a)
```

Let's verify this directly with `git cat-file -p`:

```bash
$ git cat-file -p "stash@{0}"
tree 488921aa03076cfedfb96a3038c11b1f521d1f1e
parent 7a788f6d211fbae35635efcb2a6f8e2db1e47bb9
parent f8d3c69a8751c3da327960a304e35bf87d5a8564
parent 82d53211aa9acef159bf637b690abfd6b0255e5a
author Alice Dev <alice@example.com> 1797221586 +0530
committer Alice Dev <alice@example.com> 1797221586 +0530

On main: wip: testing stash internals

$ git cat-file -p "stash@{0}^2"
tree b69ed90e1d5f2d4a148cb9ba6f4e30b6066da9e6
parent 7a788f6d211fbae35635efcb2a6f8e2db1e47bb9
...
index on main: 7a788f6 chore: initial commit

$ git cat-file -p "stash@{0}^3"
tree fabf8e9594d31fc28d1ebd719fb3d5a7f93f0ff2
...
untracked files on main: 7a788f6 chore: initial commit
```

Notice how Parent 2 (`^2`) records the Index (and has `HEAD` as its parent), Parent 3 (`^3`) has **no parent line** (it's a rootless tree containing only untracked/ignored files), and `stash@{0}` itself records the modified working tree! If you want to restore staged vs unstaged separation when popping, pass `--index`: `git stash pop --index`.

---

## 9. Rewriting History at Scale (`git filter-repo`)

Sometimes a mistake is buried dozens or thousands of commits deep—for example, someone committed `.env` containing production AWS credentials six months ago, or committed a 400 MB `.zip` dataset that bloats every `git clone`.

Merely running `git rm .env && git commit` does **not** solve the problem: `.env` and the 400 MB binary remain inside the older commits in `.git/objects/` forever. You must rewrite every affected commit in history.

### 9.1 Why `git filter-branch` Is Deprecated

Historically, Git shipped `git filter-branch`. Today, Git's official documentation explicitly warns against using it:
- **Extremely slow:** Spawns external shell sub-processes per commit across thousands of commits.
- **Error-prone edge cases:** Easy to accidentally leave old refs (`refs/original/`) behind or corrupt tags/empty commits.
- **Official replacement:** [`git filter-repo`](https://github.com/newren/git-filter-repo), a fast Python tool built on `git fast-export` / `git fast-import` that completes in seconds what `filter-branch` took hours to do.

### 9.2 Installing and Using `git filter-repo`

Install via package manager (`pip install git-filter-repo`, `brew install git-filter-repo`, or `apt install git-filter-repo`). Because rewriting history is destructive, `git filter-repo` refuses to run unless you operate on a **fresh clone** (or explicitly pass `--force`).

#### Scenario 1: Purge an accidentally committed file (`.env` or large binary) from all commits

```bash
# 1. Make a fresh mirror/clone dedicated to cleanup
$ git clone --no-local /path/to/repo clean-repo
$ cd clean-repo

# 2. Remove .env from every commit across the entire history
$ git filter-repo --path .env --invert-paths
Parsed 412 commits
New history written in 0.24 seconds; now repacking/cleaning...
Completely finished after 0.31 seconds.

# 3. Verify the file no longer exists anywhere in history
$ git log --all --full-history -- .env
# (empty output)
```

#### Scenario 2: Strip all blobs larger than 10 MB

```bash
$ git filter-repo --strip-blobs-bigger-than 10M
```

#### Scenario 3: Scrub leaked API keys / passwords inside files

Create `expressions.txt`:
```text
literal:sk_live_98a7bc654321==>REDACTED_API_KEY
regex:AWS_SECRET_ACCESS_KEY=[A-Za-z0-9/+=]{40}==>AWS_SECRET_ACCESS_KEY=REDACTED
```

Run replacement across all history:
```bash
$ git filter-repo --replace-text expressions.txt
```

#### Scenario 4: Rewrite author/committer names and emails across history

Create `mailmap.txt`:
```text
Alice Developer <alice@company.com> <old-personal@gmail.com>
```

Apply mailmap:
```bash
$ git filter-repo --mailmap mailmap.txt
```

### 9.3 Mandatory Post-Cleanup Checklist

After running `git filter-repo`, note its built-in safety mechanism: `filter-repo` **automatically removes the `origin` remote** so you don't accidentally push rewritten history before inspecting it!

Follow this checklist in order:
1. **Rotate compromised credentials immediately.** Even if you rewrite Git history on GitHub/GitLab, assume any pushed secret was scraped by bots or cached in forks/CI logs. History scrubbing cleans the repo; **rotation neutralizes the key**.
2. **Inspect the cleaned repository:** Verify `git log --oneline` and `git count-objects -vH` to confirm repository size dropped and target files/secrets are gone.
3. **Re-add remote and force-push all branches and tags:**
   ```bash
   $ git remote add origin git@github.com:org/repo.git
   $ git push --force --all origin
   $ git push --force --tags origin
   ```
4. **Contact hosting support / clear PR caches (if scrubbing secrets):** Platforms like GitHub cache commits referenced by open/closed PRs (`refs/pull/*`). You may need to contact support to run server-side GC.
5. **Have all collaborators re-clone freshly:** Collaborators must **delete their old local clones** and run a fresh `git clone`—otherwise, a careless `git pull` or `git push` from an old clone will re-inject the purged commits back into history!

---

## 10. Hands-On Lab: Disaster Recovery via `git reflog`

In this lab, you will intentionally create a repository disaster—committing work on `main`, creating an unmerged feature branch, deleting that unmerged branch with `-D`, and wiping 3 commits off `main` with `git reset --hard HEAD~3`—and then cleanly recover **100%** of the lost work using `git reflog`.

### Step 1: Set up the lab repository and commit history

```bash
$ mkdir git-recovery-lab && cd git-recovery-lab
$ git init -b main
Initialized empty Git repository in /tmp/git-recovery-lab/.git/

$ git config user.name "Alice Dev"
$ git config user.email "alice@example.com"

$ echo "base" > app.txt && git add app.txt && git commit -m "chore: initial base"
[main (root-commit) acb4969] chore: initial base

$ echo "c1" > f1.txt && git add f1.txt && git commit -m "feat: add f1"
[main 750381e] feat: add f1

$ echo "c2" > f2.txt && git add f2.txt && git commit -m "feat: add f2"
[main a63a82f] feat: add f2

$ echo "c3" > f3.txt && git add f3.txt && git commit -m "feat: add f3"
[main 0037b30] feat: add f3
```

### Step 2: Create an unmerged branch and add unique work

```bash
$ git checkout -b feat/experimental
Switched to a new branch 'feat/experimental'

$ echo "exp1" > exp.txt && git add exp.txt && git commit -m "feat: experimental work"
[feat/experimental 1afcda7] feat: experimental work
```

### Step 3: Trigger the disaster

Switch back to `main`, force-delete the unmerged branch `feat/experimental`, and perform a destructive `git reset --hard HEAD~3` on `main`:

```bash
$ git checkout main
Switched to branch 'main'

$ git branch -D feat/experimental
Deleted branch feat/experimental (was 1afcda7).

$ git reset --hard HEAD~3
HEAD is now at acb4969 chore: initial base
```

Verify the damage—`git log` and `git branch` show that `f1`, `f2`, `f3`, and `feat/experimental` have vanished:

```bash
$ git log --oneline --all --graph
* acb4969 (HEAD -> main) chore: initial base

$ ls
app.txt
```

### Step 4: Inspect `git reflog` to locate both lost tips

```bash
$ git reflog -n 10
acb4969 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
0037b30 HEAD@{1}: checkout: moving from feat/experimental to main
1afcda7 HEAD@{2}: commit: feat: experimental work
0037b30 HEAD@{3}: checkout: moving from main to feat/experimental
0037b30 HEAD@{4}: commit: feat: add f3
a63a82f HEAD@{5}: commit: feat: add f2
750381e HEAD@{6}: commit: feat: add f1
acb4969 HEAD@{7}: commit (initial): chore: initial base
```

Look closely at the reflog entries:
- `0037b30` (`HEAD@{1}` / `HEAD@{4}`) was the tip of `main` (`feat: add f3`) right before the reset.
- `1afcda7` (`HEAD@{2}`) was the unmerged commit on `feat/experimental` (`feat: experimental work`).

### Step 5: Recover `main` and recreate `feat/experimental`

First, verify `0037b30` looks right before resetting `main`:

```bash
$ git log --oneline -n 4 0037b30
0037b30 feat: add f3
a63a82f feat: add f2
750381e feat: add f1
acb4969 chore: initial base
```

Reset `main` back to `0037b30` (or `HEAD@{1}`):

```bash
$ git reset --hard 0037b30
HEAD is now at 0037b30 feat: add f3
```

Next, recreate the deleted `feat/experimental` branch pointing to `1afcda7`:

```bash
$ git branch feat/experimental 1afcda7
```

### Step 6: Verify full recovery

```bash
$ git log --oneline --all --graph --decorate
* 1afcda7 (feat/experimental) feat: experimental work
* 0037b30 (HEAD -> main) feat: add f3
* a63a82f feat: add f2
* 750381e feat: add f1
* acb4969 chore: initial base

$ ls
app.txt  f1.txt  f2.txt  f3.txt

$ git show --stat feat/experimental
commit 1afcda7c8ebe93ebc084f472ac6f10a9ea2fcca9 (feat/experimental)
Author: Alice Dev <alice@example.com>
Date:   Mon Dec 14 09:43:15 2026 +0530

    feat: experimental work

 exp.txt | 1 +
 1 file changed, 1 insertion(+)
```

Every single commit, branch pointer, and file has been restored without losing a single byte of committed work.

---

## Summary Decision Matrix

When deciding how to undo something in Git, ask two questions: **"Is it committed yet?"** and **"Has it been pushed to a shared branch?"**

1. **Untracked garbage files?** -> `git clean -nd` to preview, then `git clean -fd`.
2. **Unstaged edits to tracked file?** -> `git restore <file>` (irreversible!).
3. **Staged file you aren't ready to commit?** -> `git restore --staged <file>`.
4. **Messy uncommitted work you need to pause?** -> `git stash push -u -m "msg"`.
5. **Typo or forgotten file in the very last local commit?** -> `git commit --amend`.
6. **Need to drop/squash/split recent local commits?** -> `git reset --soft` / `--mixed` / `--hard`.
7. **Need to undo a commit already pushed to a shared branch?** -> `git revert <sha>` (or `git revert -m 1 <merge-sha>`).
8. **Lost a commit or deleted a branch locally?** -> `git reflog` (or `git fsck --lost-found` if reflogs are gone).
9. **Leaked a secret or huge binary deep in repository history?** -> Rotate the secret, scrub with `git filter-repo`, force-push, and instruct all teammates to re-clone.
