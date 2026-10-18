# Module 2: Branching, Merging, and Rebasing

Git's killer feature is not that it tracks file changes—every version control system does that. Git's true superpower is **cheap, frictionless non-linear development**: spinning up isolated topic branches in milliseconds, combining divergent histories cleanly, resolving conflicts with full ancestor context, and sculpting messy local experiments into clear, bisectable commit streams before sharing them with teammates.

Every operation in this module manipulates the exact same Directed Acyclic Graph (DAG) primitives covered in Module 1: immutable commit objects with parent pointers, 41-byte branch references in `.git/refs/heads/`, and `.git/HEAD`. Once you visualize branches as movable pointers over an immutable DAG, merging, rebasing, interactive history cleanup, `--onto` transplants, and cherry-picking become straightforward graph transformations.

---

## 1. Branching Internals and Lifecycle Commands

### Why Branches Are $O(1)$ Operations

In legacy systems like Subversion (SVN), creating a branch copied the entire project directory tree into a `/branches/` folder on the central server—an expensive network and disk operation proportional to repository size. Consequently, developers avoided short-lived branches and feared merges.

In Git, a branch is **not a directory copy** and **not a separate repository**. A local branch is simply a **41-byte file inside `.git/refs/heads/`** storing a 40-character commit SHA-1 hash plus a newline. Creating, renaming, or deleting a branch modifies only that tiny pointer file and costs $O(1)$ time regardless of whether your repository holds 10 files or 100,000 files.

```text
Initial state on main:
  [A] <--- [B] <--- [C] <--- main (refs/heads/main)
                              ^
                              +--- HEAD -> ref: refs/heads/main

After `git switch -c feat/auth`:
  [A] <--- [B] <--- [C] <--- main
                     ^
                     +------ feat/auth <--- HEAD -> ref: refs/heads/feat/auth

After committing [D] on feat/auth:
  [A] <--- [B] <--- [C] <--- main
                      \
                       [D] <--- feat/auth <--- HEAD
```

### Creating, Listing, Switching, Renaming, and Deleting Branches

Git 2.23 introduced **`git switch`** (for branch operations) and **`git restore`** (for file restoration) to split the dangerously overloaded `git checkout` command into two clear, safe commands:

- **Create and switch to a new branch**:
  ```bash
  $ git switch -c feat/payments
  # Legacy equivalent: git checkout -b feat/payments
  ```
- **Create a branch without switching to it**:
  ```bash
  $ git branch hotfix/cache-ttl
  # Create a branch starting from a specific commit or tag:
  $ git branch legacy-patch v1.2.0
  ```
- **Switch to an existing branch** (and switch back to the previous branch with `-`):
  ```bash
  $ git switch main
  $ git switch -
  ```
  Why is `git switch` safer than `git checkout`? If a branch name happens to collide with a file path, `git checkout <name>` can silently overwrite Working Directory edits on that file, whereas `git switch` **only operates on branches** and `git restore` **only operates on files**.
- **List branches with rich metadata**:
  ```bash
  $ git branch -vv          # shows tip SHA, tracking upstream, ahead/behind counts, subject
  $ git branch -a           # lists local branches + remote-tracking branches (refs/remotes/)
  $ git branch --merged     # branches whose tip is already reachable from HEAD (safe to delete)
  $ git branch --no-merged  # branches with unmerged commits remaining
  ```
- **Rename a branch**:
  ```bash
  $ git branch -m old-name new-name
  # Rename the currently checked-out branch:
  $ git branch -m feat/payments-v2
  ```
- **Delete a branch (`-d` vs. `-D`)**:
  - **`git branch -d feat/payments`** (safe delete): Refuses if the branch contains commits not yet merged into its upstream or `HEAD`, preventing accidental data loss.
  - **`git branch -D feat/experiment`** (force delete): Unconditionally deletes the pointer file `.git/refs/heads/feat/experiment`, even if unmerged commits remain (recoverable via `git reflog` until garbage collected).

### What Happens During `git switch`?

Switching branches updates three things atomically:
1. Git computes the diff between the current `HEAD` tree and the target branch tip's tree.
2. Only the files that actually differ are updated in `.git/index` and the Working Directory (unchanged files are untouched—making switches on massive monorepos fast).
3. `.git/HEAD` is rewritten to `ref: refs/heads/<target-branch>`.

If you have uncommitted local edits in a file that differs between `HEAD` and the target branch, Git aborts the switch to protect your work rather than overwriting your edits.

---

## 2. Merging Deep Dive

Merging integrates commits from one branch into your currently checked-out branch. Internally, Git inspects the DAG topology between `HEAD` and the target branch commit to choose how to combine them.

### Fast-Forward Merge

Suppose you create `feat/metrics` off `main` at commit `C`, add commits `D` and `E`, and **nobody commits anything new to `main`** in the meantime. When you switch back to `main` and run `git merge feat/metrics`, Git detects that `main` (`C`) is a direct ancestor of `feat/metrics` (`E`).

```text
BEFORE FAST-FORWARD MERGE:
  [A] <--- [B] <--- [C] <--- main (HEAD)
                      \
                       [D] <--- [E] <--- feat/metrics

AFTER `git merge feat/metrics` (Fast-Forward):
  [A] <--- [B] <--- [C] <--- [D] <--- [E] <--- main (HEAD), feat/metrics
```

Because no divergence occurred, there is nothing to combine! Git simply performs a **fast-forward**: it updates `.git/refs/heads/main` directly to point to `E` and checks out `E`'s tree. **No merge commit is created**, and commit hashes `D` and `E` remain unchanged.

```bash
$ git switch main
$ git merge feat/metrics
Updating 4a12f8c..9b701d2
Fast-forward
 metrics.go | 42 ++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 42 insertions(+)
```

### 3-Way Merge and the Merge Base

Now suppose while you committed `D` and `E` on `feat/metrics`, a teammate pushed commit `F` onto `main`. The two branches have **diverged**. Neither pointer can fast-forward without losing the other branch's commits.

```text
DIVERGED TOPOLOGY:
                     [F] <--- main (HEAD / "ours")
                    /
  [A] <--- [B] <--- [C] (merge base)
                    \
                     [D] <--- [E] <--- feat/metrics ("theirs")
```

To combine them without guessing which side is "newer," Git performs a **3-Way Merge** using three snapshots:
1. **Merge Base (`C`)**: The best common ancestor commit found via Lowest Common Ancestor (LCA) graph traversal (`git merge-base main feat/metrics`).
2. **Ours (`F`)**: The current `HEAD` snapshot.
3. **Theirs (`E`)**: The tip of the branch being merged in.

Why are three snapshots essential instead of two? Suppose line 10 of `config.yml` says `timeout: 30` in `main` (`F`) and `timeout: 60` in `feat/metrics` (`E`). Looking at only `F` and `E`, Git could never tell whether `main` changed `60 -> 30` or `feat/metrics` changed `30 -> 60`! By checking the **merge base `C`**, Git sees `timeout: 30` in `C`, proving `main` left it untouched and `feat/metrics` intentionally updated it to `60`—so Git cleanly picks `60` automatically!

When both sides merge cleanly (no overlapping edits on the same lines), Git creates a **merge commit `M` with two parents**:
- **Parent 1 (`M^1`)**: `F` (the branch you were on when running `git merge`)
- **Parent 2 (`M^2`)**: `E` (the branch you merged in)

```text
AFTER 3-WAY MERGE:
                     [F] ----------
                    /              \
  [A] <--- [B] <--- [C]             [M] <--- main (HEAD)
                    \              /
                     [D] <--- [E] -+--- feat/metrics
```

Note on merge algorithms: Modern Git (2.34+) uses the **`ort`** ("Ostensibly Recursive's Twin") strategy by default—a clean rewrite of the older `recursive` strategy that is drastically faster and handles complex directory/file renames cleanly. When a criss-cross merge graph produces *multiple* equally close common ancestors, `ort` recursively merges those ancestors in memory to synthesize a virtual merge base before computing the final 3-way merge.

### Merge Flags: `--no-ff`, `--ff-only`, and `--squash`

You can override Git's default fast-forward behavior explicitly depending on team policy:

1. **`git merge --no-ff <branch>` (Preserve Branch Topology)**:
   Forces Git to **always create a 2-parent merge commit**, even when a fast-forward is possible.
   ```text
   AFTER `git merge --no-ff feat/metrics`:
     [A] <--- [B] <--- [C] ----------------- [M] <--- main (HEAD)
                         \                  /
                          [D] <--- [E] ----+--- feat/metrics
   ```
   Why use `--no-ff`? It preserves historical grouping: `git log --first-parent main` reads as a clean list of merged features, and reverting an entire multi-commit feature requires reverting a single merge commit (`git revert -m 1 <M>`).

2. **`git merge --ff-only <branch>` (Strict Linear Safety)**:
   Succeeds **only** if a fast-forward is possible; otherwise aborts cleanly with a non-zero exit code without touching history or creating a merge commit. Ideal for `git pull --ff-only` so pulling never surprises you with accidental merge bubbles.

3. **`git merge --squash <branch>` (Collapse Feature into Staged Changes)**:
   Computes the 3-way merge diff from `merge-base..branch` and applies all changes into your **Index and Working Directory**, **without committing and without setting `MERGE_HEAD`**. When you subsequently run `git commit`, Git writes a regular **1-parent commit** containing all feature edits collapsed together:
   ```bash
   $ git switch main
   $ git merge --squash feat/metrics
   Squash commit -- not updating HEAD
   Automatic merge went well; stopped before committing as requested
   $ git commit -m "feat: add prometheus metrics endpoint"
   ```
   Caveat: Because the resulting commit has no second parent linking `E`, Git does not consider `feat/metrics` merged (`git branch -d feat/metrics` will warn, and continuing to commit on `feat/metrics` later risks duplicate conflicts). Always delete the feature branch immediately after a squash merge.

### Octopus Merge (3+ Branches Simultaneously)

Git supports merging multiple independent topic branches in a single operation, producing one commit with three or more parents (`octopus` strategy, chosen automatically when listing multiple branches):

```bash
$ git merge feat/logging feat/metrics feat/healthcheck
Trying simple merge with feat/logging
Trying simple merge with feat/metrics
Trying simple merge with feat/healthcheck
Merge made by the 'octopus' strategy.
```

An **octopus merge** works **only when there are zero conflicts** across all branches; if any two branches touch conflicting lines, Git immediately aborts because manual multi-way conflict resolution is error-prone.

---

## 3. Merge Conflicts: Anatomy, Styles, and Resolution

### Why Conflicts Happen

Git resolves edits automatically whenever two branches modify different files or non-overlapping line regions in the same file. A **merge conflict** arises only when Git cannot deterministically decide which change wins:
- **Content conflict**: Both `ours` and `theirs` modified the same lines (or immediately adjacent lines) in a file differently relative to the merge base.
- **Modify/Delete conflict**: One branch edited a file while the other branch deleted or renamed it.
- **Add/Add conflict**: Both branches independently created a brand-new file at the exact same path with different contents.
- **File/Directory conflict**: One branch created a file named `logs` while the other created a directory named `logs/app.log`.

When a conflict halts a merge:
1. Git writes `.git/MERGE_HEAD` (pointing to `theirs`) and `.git/MERGE_MSG`.
2. In `.git/index`, conflicted paths are stored across **three stage numbers** instead of stage `0`:
   ```bash
   $ git ls-files --stage --unmerged
   100644 bd27476... 1	app.js   # Stage 1: common ancestor (merge base)
   100644 91a3c02... 2	app.js   # Stage 2: ours (HEAD)
   100644 f48e110... 3	app.js   # Stage 3: theirs (merged branch)
   ```
3. Git writes conflict markers into the conflicted file in your Working Directory.

### Reading Conflict Markers: `merge` vs. `diff3` vs. `zdiff3`

By default, Git uses `merge.conflictStyle = merge`, which shows **only two sides** (`HEAD` vs. incoming branch), hiding what the code originally looked like at the merge base! Switching to **`diff3`** or **`zdiff3`** (Zealous Diff3, available in Git 2.35+) reveals the common ancestor block (`|||||||`) as well, making complex conflicts dramatically easier to resolve accurately.

Consider a common ancestor (`bd27476`) containing `return openSocket(host);`, where both branches independently added `const tls = true;` and edited the `return` line differently.

Default **`merge` style** (ambiguous—you cannot tell what changed from the original!):
```javascript
function connect(host) {
<<<<<<< HEAD
  const tls = true;
  return openSocket(host, { tls, retries: 3 });
=======
  const tls = true;
  return openSocket(host, { tls, timeout: 5000 });
>>>>>>> feat/tls
}
```

**`diff3` style** (includes common ancestor block `|||||||`, showing what *both* sides changed):
```javascript
function connect(host) {
<<<<<<< HEAD
  const tls = true;
  return openSocket(host, { tls, retries: 3 });
||||||| bd27476
  return openSocket(host);
=======
  const tls = true;
  return openSocket(host, { tls, timeout: 5000 });
>>>>>>> feat/tls
}
```

**`zdiff3` style** (recommended! Includes ancestor block **and** pulls identical leading/trailing lines added by both sides *outside* the conflict markers):
```javascript
function connect(host) {
  const tls = true;
<<<<<<< HEAD
  return openSocket(host, { tls, retries: 3 });
||||||| bd27476
  return openSocket(host);
=======
  return openSocket(host, { tls, timeout: 5000 });
>>>>>>> feat/tls
}
```

Look at how clean `zdiff3` is: it automatically resolved the identical `const tls = true;` line outside the markers, showed the original line `return openSocket(host);`, and isolated the exact conflict to `retries: 3` vs. `timeout: 5000`—making the combined resolution (`{ tls, retries: 3, timeout: 5000 }`) obvious in seconds! Enable it globally right now:

```bash
$ git config --global merge.conflictStyle zdiff3
```

### Resolving Conflicts, Choosing Sides, and Aborting

Once you encounter a conflict, you have four primary workflows:

1. **Manual resolution (most common)**:
   Edit the file to keep the desired logic, delete every `<<<<<<<`, `|||||||`, `=======`, and `>>>>>>>` marker line, stage the resolved file (which clears stages 1/2/3 back to stage `0`), and finish the merge:
   ```bash
   $ git add app.js
   $ git diff --check   # safety check: fails if any stray conflict markers remain
   $ git commit         # commits with pre-populated .git/MERGE_MSG
   ```

2. **Take one side wholesale (`--ours` or `--theirs`)**:
   Useful for generated lockfiles (`package-lock.json`) or binary assets where manual line editing makes no sense:
   ```bash
   $ git checkout --ours assets/logo.png     # keep HEAD's version
   $ git checkout --theirs config.yml        # accept incoming branch's version
   # Modern equivalent with git restore:
   $ git restore --ours assets/logo.png
   $ git restore --theirs config.yml
   $ git add assets/logo.png config.yml
   ```
   *(For modify/delete conflicts where one side removed the file, use `git rm <file>` to accept deletion or `git add <file>` to keep it.)*

3. **Visual 3-way merge tool**:
   ```bash
   $ git mergetool      # launches configured GUI/TUI (meld, vimdiff, vscode, kdiff3)
   ```

4. **Abort completely**:
   If a merge explodes into unexpected conflicts and you want to return cleanly to the exact state before running `git merge`:
   ```bash
   $ git merge --abort
   ```

### `git rerere` (Reuse Recorded Resolution)

If you maintain a long-lived feature branch, run repeated integration test merges, or resolve the exact same conflict repeatedly across rebases, **`git rerere`** ("Reuse Recorded Resolution") is a huge time-saver.

When enabled (`git config --global rerere.enabled true`):
1. When a conflict occurs, Git computes a hash of the conflict hunk shape (ignoring branch names) and records a `preimage` inside `.git/rr-cache/<hash>/`.
2. When you resolve and commit (or stage + run `git rerere`), Git saves your solution as `postimage`.
3. The next time Git encounters that exact identical conflict hunk, it **automatically applies your recorded resolution into the Working Directory**! (Git intentionally leaves the file unstaged so you can verify with `git diff` before running `git add`.)

```bash
$ git config --global rerere.enabled true
$ git merge feat/tls
Auto-merging app.js
CONFLICT (content): Merge conflict in app.js
Resolved 'app.js' using previous resolution.   # rerere applied saved fix!
Automatic merge failed; fix conflicts and then commit the result.
$ git diff                                     # inspect auto-resolved code
$ git add app.js && git commit --no-edit
```

---

## 4. Rebasing Deep Dive

Merging preserves every historical branch fork faithfully, creating merge commits whenever histories diverge. **Rebasing** offers an alternative way to integrate changes from one branch onto another: **replaying your branch's commits onto a new base commit to produce a completely linear history**.

### How `git rebase` Works Internally

Suppose `feat/auth` branched off `main` at commit `B`, added commits `D` and `E`, and `main` moved ahead to `C` and `F`:

```text
BEFORE `git switch feat/auth && git rebase main`:
  [A] <--- [B] <--- [C] <--- [F] <--- main
             \
              [D] <--- [E] <--- feat/auth (HEAD)
```

When you execute `git rebase main` while on `feat/auth`, Git executes a five-step algorithm internally:
1. **Find merge base**: Computes `git merge-base main feat/auth`, finding commit `B`.
2. **Collect commit sequence**: Lists every commit reachable from `feat/auth` but not from `main` (`main..feat/auth`), namely `[D, E]`, and saves the current branch name (`refs/heads/feat/auth`) and original tip (`E`) into `.git/rebase-merge/`.
3. **Detach HEAD onto target**: Detaches `HEAD` directly onto commit `F` (the tip of `main`).
4. **Replay commits one by one**: For each commit in `[D, E]` sequentially, Git computes the diff against its parent and applies it onto the current `HEAD` (essentially cherry-picking each commit in order). Because each replayed commit has a **new parent** (`F` instead of `B` for `D'`, and `D'` instead of `D` for `E'`) and a **new committer timestamp**, Git writes **brand-new commit objects `D'` and `E'` with completely new SHA-1 hashes**.
5. **Re-anchor branch pointer**: Once all commits replay cleanly, Git updates `.git/refs/heads/feat/auth` to point to `E'` and reattaches `HEAD` to `refs/heads/feat/auth`.

```text
AFTER `git rebase main`:
  [A] <--- [B] <--- [C] <--- [F] <--- main
                                \
                                 [D'] <--- [E'] <--- feat/auth (HEAD)

  (Old commits [D] and [E] still exist temporarily in .git/objects/,
   reachable via ORIG_HEAD and git reflog, until garbage collection.)
```

Notice the result:
- **Zero merge commits**: Project history appears as a single clean line where `feat/auth` cleanly started from the latest `main`.
- **Rewritten commit IDs**: `D != D'` and `E != E'` because commit SHA-1 hashes include parent SHA-1 and committer timestamp.

```bash
$ git switch feat/auth
$ git rebase main
Successfully rebased and updated refs/heads/feat/auth.

$ git log --oneline --graph --decorate --all
* 91e4a02 (HEAD -> feat/auth) feat: add refresh token rotation
* 7c28b19 feat: add JWT validation middleware
* 4f01d88 (main) ops: upgrade OpenSSL config
* 1a93c11 docs: add architecture overview
* bd27476 base commit
```

---

## 5. Interactive Rebase (`git rebase -i`)

While standard rebase moves commits to a new upstream base, **interactive rebase (`git rebase -i`)** lets you edit, reorder, combine, split, delete, or verify your own local commits before merging or opening a Pull Request.

Run interactive rebase by passing the parent commit *before* the earliest commit you want to modify:
```bash
$ git rebase -i HEAD~4      # edit the last 4 commits
$ git rebase -i main        # edit all commits on current branch since branching from main
```

Git opens your configured editor with a **todo instruction list** ordered **chronologically from oldest (top) to newest (bottom)**—the reverse of `git log`!

```text
pick 10a1f01 feat: scaffold payment client
pick 22b9c44 wip: fix typo in variable name
pick 39d0e12 fix: handle 429 rate limit
pick 44e8a90 oops: remove debug print statement

# Rebase f001a11..44e8a90 onto f001a11 (4 commands)
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit (edit combined msg)
# f, fixup [-C | -c] <commit> = like "squash", keeping previous commit's message
# x, exec <command> = run command (the rest of the line) using shell
# d, drop <commit> = remove commit
```

### Todo Commands Reference

- **`pick` (`p`)**: Keep this commit as-is.
- **`reword` (`r`)**: Keep the code snapshot, pause to open your editor and rewrite the commit message.
- **`edit` (`e`)**: Pause immediately *after* applying this commit, returning you to the shell so you can split one giant commit into two, amend forgotten files (`git commit --amend`), or run diagnostics before typing `git rebase --continue`.
- **`squash` (`s`)**: Fold this commit's diff upward into the **commit immediately above it**, and pause in your editor to combine/edit both commit messages.
- **`fixup` (`f`)**: Fold this commit's diff upward into the commit immediately above it, **silently discarding this commit's message** (no editor pause!). Use `fixup -C` if you want to discard the *previous* commit's message and keep the fixup's message instead.
- **`drop` (`d`)** (or simply deleting the line): Remove the commit completely from history.
- **`exec` (`x`)**: Execute a shell command after applying the preceding commit; if the command exits non-zero, rebase pauses so you can fix the broken commit!
  ```bash
  # Automatically run the test suite on EVERY commit in your branch:
  $ git rebase main --exec "npm test"
  ```
  Ensuring every single commit passes tests guarantees `git bisect` will never hit an unbuildable commit months later.

Reordering lines in the todo sheet reorders those commits in history (assuming no line-level conflicts between them). Remember that once you edit or drop commit #1, **every subsequent commit below it gets a new SHA-1 hash**.

### Streamlining PR Cleanup with `--fixup` and `--autosquash`

Suppose during PR review, a teammate asks you to fix a bug in an earlier commit `10a1f01` on your feature branch. Instead of creating a noisy commit named `"address review comments"` and manually rearranging lines later, pass `--fixup`:

```bash
$ git commit --fixup 10a1f01
[feat/payments 88c219a] fixup! feat: scaffold payment client
```

Notice the commit message starts with the magic prefix `fixup! <original-subject>`. When you are ready to clean up your branch before merging, run:

```bash
$ git rebase -i --autosquash main
```

Git automatically moves `88c219a` directly below `10a1f01` and changes its action from `pick` to `fixup`! You simply save and close the editor (or pass `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash main` to skip opening the editor altogether). Enable autosquash permanently for interactive rebases with:
```bash
$ git config --global rebase.autoSquash true
```

---

## 6. Advanced Rebasing: `--onto` and Conflict Handling

### Transplanting Branches with `git rebase --onto`

Standard `git rebase <upstream>` replays `upstream..HEAD` onto `<upstream>`. Sometimes, however, the commit range you want to move and the destination commit are **two different points**. That is what **`git rebase --onto <newbase> <oldbase> <branch>`** solves.

**Classic Scenario 1: Unstacking a sub-branch**
You started `feat/api` off `main`, then branched `feat/ui` off `feat/api` before `feat/api` was merged. Now `feat/api` has been squashed/rewritten or is stuck in review, and you want `feat/ui` to contain *only* its own commits (`E`, `F`) rebased directly onto `main`:

```text
BEFORE `--onto`:
  [A] <--- [B] <--- [M] <--- main
             \
              [C] <--- [D] <--- feat/api
                        \
                         [E] <--- [F] <--- feat/ui

COMMAND:
  git rebase --onto main feat/api feat/ui
                    ^      ^       ^
                 newbase oldbase branch

AFTER `--onto`:
  [A] <--- [B] <--- [M] <--- main
             \         \
              \         [E'] <--- [F'] <--- feat/ui (HEAD)
               \
                [C] <--- [D] <--- feat/api
```

Read the three arguments from right to left as plain English: *"Take the commits belonging to `feat/ui` since `feat/api` (`feat/api..feat/ui`, i.e., `E` and `F`), and replay them `--onto` `main`."*

**Classic Scenario 2: Deleting a contiguous range of commits in the middle of a branch**
Suppose `main` has `A -> B -> C -> D -> E` and you want to excise commits `C` and `D` cleanly:
```bash
$ git rebase --onto B D main
# Takes D..main (commit E) and replays it directly onto B -> A -> B -> E'
```

*(Tip for stacked branches: Git 2.38+ adds `--update-refs`, e.g., `git rebase --update-refs main`, which automatically updates intermediate branch pointers sitting along the rebased chain simultaneously!)*

### Conflict Handling During Rebase

Because `git rebase` replays commits one by one, **conflicts can happen separately on each replayed commit**:

1. **Why `--ours` and `--theirs` look swapped during a rebase!**
   During a `git merge feat` on `main`, `HEAD` is `main` (`--ours`), and `feat` is `--theirs`.
   During a `git rebase main` while on `feat`, remember Step 3 of the rebase algorithm: **Git detaches `HEAD` onto `main` first**, then replays each commit from `feat` on top! Therefore, **inside a rebase conflict**:
   - **`--ours` (`HEAD`)** = the **upstream base (`main`)** plus any commits already replayed so far!
   - **`--theirs`** = the **commit from your feature branch** currently being replayed!

   Understanding this prevents accidentally wiping out your own feature changes or upstream fixes when using `git checkout --ours` / `--theirs` mid-rebase!

2. **Resolving, continuing, skipping, or aborting a rebase**:
   ```bash
   # 1. Edit conflicted files, remove markers, and stage:
   $ git add <resolved-files>
   $ git rebase --continue

   # 2. If your replayed commit's changes are now completely redundant (already in upstream):
   $ git rebase --skip

   # 3. If things went badly and you want to restore the exact pre-rebase branch state:
   $ git rebase --abort
   ```
   Never run `git commit` after fixing a rebase conflict—always run `git rebase --continue` so Git preserves the original commit's author and message while moving to the next commit in the todo queue.

---

## 7. Cherry-Picking

Sometimes you do not want to merge an entire branch or rebase a whole commit series—you need **one surgical commit** copied from another branch onto your current `HEAD`. That is **`git cherry-pick`**.

### How Cherry-Pick Works

Given a target commit `C`, `git cherry-pick C` computes the diff between `C`'s parent (`C^`) and `C`, and applies that patch as a **brand-new commit `C'`** on top of your current `HEAD` (keeping `C`'s original author and message, updating committer to you, and generating a new SHA-1).

```text
BEFORE `git switch release/v1.0 && git cherry-pick -x 7e91a04`:
  main:         [A] <--- [B] <--- [7e91a04 "fix: null pointer"] <--- [D]
                  \
  release/v1.0:    [R1] (HEAD)

AFTER:
  main:         [A] <--- [B] <--- [7e91a04 "fix: null pointer"] <--- [D]
                  \
  release/v1.0:    [R1] <--- [9c03b21 "fix: null pointer\n(cherry picked from commit 7e91a04...)"]
```

Essential flags and forms:
- **`git cherry-pick -x <sha>`**: Best practice for public release branches! Appends `(cherry picked from commit <sha>)` to the commit message so future maintainers can trace the exact origin commit.
- **`git cherry-pick -n <sha>`** (`--no-commit`): Applies the commit's changes into your Working Directory and Index without creating a commit yet, allowing you to combine multiple cherry-picks or adjust tests first.
- **`git cherry-pick A..B`**: Applies every commit strictly *after* `A` up through `B` (use `A^..B` to include `A` as well).
- **`git cherry-pick -m 1 <merge-sha>`**: Cherry-picking a 2-parent merge commit requires `-m <parent-number>` (`-m 1` usually diffs against the target branch parent) so Git knows which parent to diff against.

### When to Use Cherry-Pick and Pitfalls

**Appropriate use cases**:
- Backporting an urgent production bugfix from `main` to a `release/v2.4` maintenance branch without dragging along unreleased features.
- Rescuing one valid commit from an otherwise abandoned or broken experimental branch.

**Pitfalls when overused**:
- **Duplicate commits with diverging SHAs**: `7e91a04` and `9c03b21` look identical in content (`git patch-id` can match their diffs), yet remain separate commit nodes in the DAG. If `release/v1.0` and `main` are ever merged later, redundant cherry-picks can trigger spurious conflicts if surrounding lines changed.
- **Lost context**: Cherry-picking a commit that implicitly relies on helper functions introduced in an earlier unpicked commit causes subtle build or runtime breakages.

---

## 8. Merge vs. Rebase Philosophy and the Golden Rule

Engineering teams often debate whether to integrate pull requests via `git merge`, `git rebase`, or `git merge --squash`. Neither strategy is universally superior; each optimizes for a different aspect of codebase maintainability.

### Linear History vs. True Historical Topology

- **Merge workflow (`git merge --no-ff`)**:
  - **Preserves true historical truth**: Records exactly when branches forked, how long features lived, and which commits belonged to one logical pull request.
  - **Easy whole-feature rollback**: Reverting one merge commit (`git revert -m 1 <merge-sha>`) backs out an entire 10-commit feature cleanly.
  - **Trade-off**: Active repositories with dozens of developers develop complex "railroad track" `git log --graph` topologies that obscure linear progression.

- **Rebase workflow (`git rebase main` + fast-forward or linear PRs)**:
  - **Clean, readable linear history**: Every commit sits cleanly in sequence with zero noise from `"Merge branch 'main' into feat"`.
  - **Superior `git bisect` ergonomics**: Walking a straight line of verified commits makes binary-searching for regressions deterministic and fast.
  - **Trade-off**: Erases timing context (when the branch originally started vs. when it landed) and requires resolving conflicts commit-by-commit rather than once in a single merge commit.

A wildly successful **hybrid team convention** combines the best of both worlds:
1. Developers use `git rebase` and `git rebase -i` **locally** on their own private feature branches to stay up to date with `main` and clean up messy `"wip"` commits before requesting review.
2. When approved, the feature branch merges into `main` via `git merge --no-ff` (preserving feature grouping in `main`'s DAG) or `--ff-only` / squash depending on release discipline.

### The Golden Rule of Rebasing

> **Never rebase commits that exist outside your repository and on which other developers may have based work (especially shared/public branches like `main` or shared team branches).**

Why? Suppose `main` has commits `A <- B <- C`, pushed to `origin`. Teammate Bob pulls `main` and branches `feat/bob` from `C`:

```text
1. Bob pulls main at [C] and builds [D]:
   origin/main: [A] <--- [B] <--- [C]
   Bob's local: [A] <--- [B] <--- [C] <--- [D] (feat/bob)

2. Alice rebases/amends C into C' and force-pushes main:
   origin/main: [A] <--- [B] <--- [C']

3. Now Bob runs `git pull` (which merges origin/main into Bob's main):
   Bob's repo:  [A] <--- [B] <--- [C] <--- [M] <--- main
                          \              /
                           [C'] --------+
```

Look at the disaster:
- Both `C` and `C'` (duplicate changes!) now live permanently inside Bob's history, chained together by an ugly merge commit `M`.
- When Bob pushes back to `origin/main`, he **reintroduces the exact old commits `C` that Alice tried to replace**, multiplying duplicate commits across the entire team!
- If Alice must update a *personal* remote branch that only she works on (e.g., updating a PR after interactive rebase), she should always use **`git push --force-with-lease`** rather than `--force`, because `--force-with-lease` fails safely if anyone else pushed unexpected commits to that remote branch.

---

## 9. Hands-On Lab: Resolving a `zdiff3` Conflict and Cleaning History with Interactive Rebase

In this lab, you will simulate a realistic diverging branch scenario, inspect and resolve a 3-way conflict using `zdiff3`, and clean up four messy feature commits into a crisp, production-ready history.

### Step 1: Configure `zdiff3` and `rerere`, and Create Base History

```bash
$ mkdir git-branching-lab && cd git-branching-lab
$ git init -b main
$ git config user.name "Alice Dev"
$ git config user.email "alice@example.com"
$ git config merge.conflictStyle zdiff3
$ git config rerere.enabled true

$ cat <<'EOF' > server.js
function connect(host) {
  return openSocket(host);
}
module.exports = { connect };
EOF

$ git add server.js
$ git commit -m "feat: initial socket connector"
```

### Step 2: Create a Diverging Feature Branch with Messy Commits

Create `feat/tls`, make four small/messy commits touching `server.js` and a new file `tls.js`:

```bash
$ git switch -c feat/tls

# Commit 1: enable tls and timeout
$ cat <<'EOF' > server.js
function connect(host) {
  const tls = true;
  return openSocket(host, { tls, timeout: 5000 });
}
module.exports = { connect };
EOF
$ git commit -am "feat: add tls socket support"

# Commit 2: add helper file with an intentional typo
$ printf "exports.TLS_VERSION = '1.3-draft';\n" > tls.js
$ git add tls.js
$ git commit -m "wip: add tls constants"

# Commit 3: temporary debug log we will later drop or fix
$ printf "console.log('DEBUG TLS');\n" >> tls.js
$ git commit -am "oops debug log"

# Commit 4: fix version string and remove debug log
$ printf "exports.TLS_VERSION = '1.3';\n" > tls.js
$ git commit -am "fix typo in tls version and clean debug"
```

### Step 3: Advance `main` to Trigger a Genuine 3-Way Conflict

Switch to `main` and modify the same function with a retry option (and note `const tls = true;` overlaps identically):

```bash
$ git switch main
$ cat <<'EOF' > server.js
function connect(host) {
  const tls = true;
  return openSocket(host, { tls, retries: 3 });
}
module.exports = { connect };
EOF
$ git commit -am "ops: add connection retries"
```

Inspect the diverged DAG and check the merge base:

```bash
$ git log --oneline --graph --decorate --all
* ... (HEAD -> main) ops: add connection retries
| * ... (feat/tls) fix typo in tls version and clean debug
| * ... oops debug log
| * ... wip: add tls constants
| * ... feat: add tls socket support
|/
* ... feat: initial socket connector

$ git merge-base main feat/tls
```

### Step 4: Rebase `feat/tls` onto `main` and Resolve the `zdiff3` Conflict

Switch back to `feat/tls` and rebase onto `main`:

```bash
$ git switch feat/tls
$ git rebase main
Auto-merging server.js
CONFLICT (content): Merge conflict in server.js
error: could not apply ... feat: add tls socket support
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
```

Inspect `server.js`—notice `zdiff3` cleanly extracted `const tls = true;` outside the conflict block and preserved the merge base:

```bash
$ cat server.js
function connect(host) {
  const tls = true;
<<<<<<< HEAD
  return openSocket(host, { tls, retries: 3 });
||||||| bd27476
  return openSocket(host);
=======
  return openSocket(host, { tls, timeout: 5000 });
>>>>>>> ... (feat: add tls socket support)
}
module.exports = { connect };
```

Note also who `HEAD` is right now: `HEAD` is detached on `main`'s commit (`retries: 3`), so `--ours` is `main` and `--theirs` is your `feat/tls` commit! Combine both options cleanly:

```bash
$ cat <<'EOF' > server.js
function connect(host) {
  const tls = true;
  return openSocket(host, { tls, retries: 3, timeout: 5000 });
}
module.exports = { connect };
EOF

$ git add server.js
$ git rebase --continue
```

All remaining commits (`wip`, `oops`, `fix`) replay cleanly onto the updated base (`Successfully rebased and updated refs/heads/feat/tls.`).

### Step 5: Clean Up the 4 Messy Commits with Interactive Rebase

Right now `feat/tls` still contains 4 noisy commits above `main`. Collapse and polish them into **two clean, atomic commits** using `git rebase -i main`:

```bash
$ git rebase -i main
```

In your editor, change the todo sheet from:
```text
pick ... feat: add tls socket support
pick ... wip: add tls constants
pick ... oops debug log
pick ... fix typo in tls version and clean debug
```
to:
```text
reword ... feat: add tls socket support
pick   ... wip: add tls constants
fixup  ... oops debug log
fixup  ... fix typo in tls version and clean debug
exec node -e "require('./tls.js'); console.log('syntax ok')"
```

When prompted for the `reword` editor, update the message to `"feat: enable TLS and 5s socket timeout"`, and if desired reword the second commit to `"feat: define TLS 1.3 version constant"`. Notice the `exec` line verifies the resulting snapshot passes your smoke check automatically!

### Step 6: Merge Cleanly into `main` and Verify Final History

```bash
$ git switch main
$ git merge --no-ff feat/tls -m "Merge pull request #1: TLS 1.3 support"
$ git branch -d feat/tls

$ git log --oneline --graph --decorate --all
*   ... (HEAD -> main) Merge pull request #1: TLS 1.3 support
|\
| * ... feat: define TLS 1.3 version constant
| * ... feat: enable TLS and 5s socket timeout
|/
* ... ops: add connection retries
* ... feat: initial socket connector
```

Look at that final DAG: zero noisy `wip` or `oops` commits, no leftover conflict damage, every commit passes checks, and `main` preserves a clean, auditable merge topology.
