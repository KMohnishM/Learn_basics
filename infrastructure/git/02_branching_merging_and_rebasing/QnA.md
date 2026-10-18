# Questions and Answers: Branching, Merging, and Rebasing

## 1. Explain the difference between a Fast-Forward merge and a 3-Way merge.

Git chooses between a **Fast-Forward merge** and a **3-Way merge** solely based on the commit DAG topology between `HEAD` (current branch) and the target branch being merged in:

- **Fast-Forward merge**: Occurs when the current branch tip (`HEAD`) is a **direct ancestor** of the target branch—meaning no new commits landed on the current branch since the feature branch forked off. Because there is no divergence to reconcile, Git simply moves the current branch pointer (`.git/refs/heads/main`) forward to the target branch's commit hash and updates the Working Directory. No new merge commit is created, and history stays strictly linear.
- **3-Way merge**: Occurs when both branches have **diverged** (both `HEAD` and the target branch contain commits unreachable from the other). Git cannot fast-forward without dropping commits from one side, so it locates the common ancestor (**merge base**), combines both sets of changes relative to that ancestor, and records a **new 2-parent merge commit** whose first parent is `HEAD` and second parent is the incoming branch tip.

```bash
# Fast-forward (default when no divergence exists)
$ git switch main && git merge feat/metrics
Updating 4a12f8c..9b701d2
Fast-forward

# Force a 2-parent merge commit even when fast-forward is possible:
$ git merge --no-ff feat/metrics
# Refuse if a 3-way merge would be required (strict fast-forward):
$ git merge --ff-only feat/metrics
```
Fast-forward preserves linear commit history, whereas 3-way (or `--no-ff`) preserves branch topology in the DAG.

## 2. What is the merge base and how does Git use it during a 3-way merge?

The **merge base** is the best common ancestor commit shared by two diverged branches—technically the Lowest Common Ancestor (LCA) in the commit DAG. You can inspect it explicitly at any time with `git merge-base <branchA> <branchB>`.

A 2-way comparison between `ours` (`HEAD`) and `theirs` alone is mathematically ambiguous whenever the two snapshots differ on a line: looking only at `timeout: 30` (`ours`) and `timeout: 60` (`theirs`), Git cannot tell which branch actually changed the value and which branch left it untouched. Adding the **merge base (`base`)** resolves that ambiguity across every file and hunk:

- If `base` == `ours` and `theirs` changed -> Git cleanly picks **`theirs`**.
- If `base` == `theirs` and `ours` changed -> Git cleanly picks **`ours`**.
- If `ours` == `theirs` (both made identical edits) -> Git keeps the unified change cleanly.
- If `ours` != `base` AND `theirs` != `base` AND `ours` != `theirs` -> Git flags a **merge conflict** for human resolution.

```bash
$ git merge-base main feat/tls
bd27476c3a90e21f18502b6d98c4602b8e4c1a90

# Inspect what changed ONLY on feat/tls since branching from main (triple-dot diff):
$ git diff main...feat/tls
```
When criss-cross merges yield multiple valid LCAs, Git's `ort` merge strategy recursively merges those LCAs in memory to construct a single virtual merge base before computing the final 3-way merge.

## 3. How does `git rebase` work under the hood and why do commit hashes change?

When you run `git rebase main` while checked out on `feat/auth`, Git does **not** move existing commits—Git objects in `.git/objects/` are completely immutable! Instead, Git re-creates an equivalent sequence of **new** commit objects on top of the new base through five internal steps:

1. Finds the common ancestor `git merge-base main feat/auth` and collects the range `main..feat/auth` (all commits unique to `feat/auth`), storing state inside `.git/rebase-merge/`.
2. Detaches `HEAD` directly onto the tip commit of `main`.
3. Iterates through each saved commit in chronological order, computing its diff against its original parent and applying (cherry-picking) that patch onto the current `HEAD`.
4. Writes a **brand-new commit object** for each replayed change, keeping the original `author`, `authorDate`, and commit message while setting the new `parent` SHA-1 and a new `committer` timestamp.
5. Once the final commit replays cleanly, updates `.git/refs/heads/feat/auth` to the new tip SHA-1 and reattaches `HEAD`.

Why do commit hashes change? A commit's SHA-1 hash is computed over its entire header payload (`tree` + `parent` + `author` + `committer` + message). Because the first replayed commit receives a different `parent` hash (and all commits receive updated `committer` timestamps and cascading `parent` hashes), every replayed commit deterministically produces a completely new SHA-1 hash:
```bash
$ git switch feat/auth
$ git rebase main
$ git reflog -n 3   # still shows the old pre-rebase commit SHAs for 30+ days
```

## 4. Explain the Golden Rule of Rebasing — what goes wrong if you rebase a shared branch?

The **Golden Rule of Rebasing** states: **Never rebase commits that have already been pushed to a shared or public branch on which teammates have based work.**

Rebasing replaces existing commits (`C`) with brand-new commits carrying different SHA-1 hashes (`C'`). As long as those commits exist only on your laptop (or on a strictly private PR branch only you touch), rewriting hashes is completely safe. However, if Bob already pulled commit `C` from `origin/main` and created commit `D` on top of it, and Alice rebases `C` into `C'` and force-pushes `origin/main`, Bob's local repository now holds a **diverged history** relative to `origin/main` even though both represent the same logical changes.

When Bob subsequently runs `git pull`, Git sees `C` (local) and `C'` (remote) as unrelated histories sharing an older ancestor, creating a messy 2-parent merge commit `M` that stitches **both `C` and `C'` permanently together**:
```text
Bob's repo after `git pull`:
  [A] <--- [B] <--- [C] <--- [D] <--- [M] <--- main
                     \               /
                      [C'] ---------+
```
If Bob pushes back to `origin/main`, he reintroduces the exact duplicate commits Alice tried to eliminate, compounding conflicts across the whole team.
To avoid or recover from this situation cleanly:
- **Always** confine rebasing to local unpushed commits or strictly private feature branches.
- When updating a personal remote branch after rebasing, run `git push --force-with-lease` rather than `--force` so Git aborts safely if someone else pushed unexpected commits to that branch.
- If a shared branch *was* accidentally rebased, teammates must run `git rebase --onto origin/main <old-C-sha> feat/bob` rather than `git pull` to re-anchor cleanly without creating a merge duplicate.

## 5. What is the difference between `squash` and `fixup` in interactive rebase?

Both `squash` (`s`) and `fixup` (`f`) in a `git rebase -i` todo sheet take the changes introduced by the marked commit and **meld them upward into the immediately preceding commit** in the list, turning two commits into one combined snapshot. The sole difference lies in how they handle **commit messages**:

- **`squash` (`s`)**: Combines both commits' diffs **and pauses to open your `$EDITOR`**, displaying both commit messages side by side so you can synthesize, edit, or keep lines from both messages into a new unified commit message.
- **`fixup` (`f`)**: Combines both commits' diffs **and silently discards the marked commit's message**, keeping only the previous commit's message with zero editor interruption (unless conflicts occur). Note: modern Git also supports `fixup -C <sha>` to keep the *fixup* commit's message instead of the original's, and `fixup -c <sha>` to keep it and open the editor.

```text
# Interactive rebase todo example:
pick   10a1f01 feat: add rate limiter middleware
squash 22b9c44 feat: add Redis sliding window backend   # pauses to combine both descriptions
fixup  39d0e12 wip: fix lint error and typo             # folds code silently, drops "wip" msg
```
Use `squash` when two commits each carry meaningful context worth merging into the final commit description; use `fixup` for noisy `"wip"`, `"typo"`, `"oops"`, or PR-review tweaks whose commit messages add zero long-term value.
Remember that in both cases, the target commit's SHA-1 hash—and every subsequent commit's SHA-1 below it—is rewritten because the combined tree snapshot and parent lineage change.
If you combine `--fixup <sha>` commits during development with `git rebase -i --autosquash`, Git automatically converts those commits into `fixup` actions right below their target commits.

## 6. How do `git switch` and `git restore` improve upon `git checkout`?

Historically, `git checkout` was notoriously overloaded with two completely unrelated jobs: **switching branches** (`git checkout main`) and **discarding/restoring Working Directory files** (`git checkout -- app.js`). That overloading caused catastrophic user errors—if a branch and a file shared similar names, or a developer forgot `--`, `git checkout` could silently overwrite uncommitted file edits irreversibly instead of switching branches.

In Git 2.23, the community split `git checkout` into two single-purpose, unambiguous commands:

1. **`git switch`**: Exclusively changes branches and manipulates `HEAD`:
   - `git switch main` (switch to existing branch)
   - `git switch -c feat/oauth` (create and switch, replacing `checkout -b`)
   - `git switch --detach v1.0.0` (explicitly enter detached `HEAD` without ambiguity)
2. **`git restore`**: Exclusively restores Working Directory and Index file contents:
   - `git restore app.js` (discard unstaged Working Directory changes by copying from Index)
   - `git restore --staged app.js` (unstage file by copying `HEAD` into Index, replacing `git reset HEAD`)
   - `git restore --source=HEAD~2 --staged --worktree app.js` (restore file from an arbitrary commit to both trees)

```bash
# Clear, self-documenting separation of concerns:
$ git switch -c feat/cleanup
$ git restore --staged accidental.log   # safely unstage without losing disk edits
$ git restore scratch.tmp               # explicitly discard Working Dir changes
```
Both commands reject ambiguous arguments rather than guessing, eliminating accidental file destruction when working with branches.

## 7. What is `merge.conflictStyle = zdiff3` (or `diff3`) and why is it much better than the default?

By default, Git renders merge conflicts using `merge.conflictStyle = merge`, which outputs only **two sections** separated by `=======`: `<<<<<<< HEAD` (ours) and `>>>>>>> branch` (theirs). While compact, this two-way view hides **what the code looked like before either branch touched it**—making it impossible to tell whether a missing line was deleted by `ours` or newly added by `theirs`!

Setting `diff3` adds a middle section delimited by **`||||||| <base-sha>`** showing the exact **common ancestor (merge base)** text. Setting **`zdiff3`** ("Zealous Diff3", Git 2.35+) provides the ancestor block **and** automatically factors any identical leading or trailing lines added by both sides *outside* the conflict markers, yielding minimal, laser-focused conflict hunks:

```javascript
// Under zdiff3 (const tls = true was added by both sides -> hoisted outside markers!):
  const tls = true;
<<<<<<< HEAD
  return openSocket(host, { tls, retries: 3 });
||||||| bd27476
  return openSocket(host);
=======
  return openSocket(host, { tls, timeout: 5000 });
>>>>>>> feat/tls
```
Comparing against `||||||| bd27476` immediately proves `main` added `retries: 3` and `feat/tls` added `timeout: 5000`, so the correct resolution keeps both options (`{ tls, retries: 3, timeout: 5000 }`). Enable it once globally:
```bash
$ git config --global merge.conflictStyle zdiff3
```

## 8. Explain `git rebase --onto` with a concrete scenario.

Standard `git rebase <upstream>` replays every commit in `<upstream>..HEAD` onto `<upstream>`. When the commit point where your branch's unique commits start (`oldbase`) differs from the commit you want to move them onto (`newbase`), you use **`git rebase --onto <newbase> <oldbase> <branch>`**.

**Concrete Scenario**: Suppose you created `feat/api` off `main` (commits `C`, `D`), and before `feat/api` merged, you created a dependent branch `feat/ui` off `feat/api` (commits `E`, `F`). Later, `feat/api` gets abandoned or squash-merged into `main` as `M`, and running a naive `git rebase main` from `feat/ui` would replay `C` and `D` all over again and cause conflicts. Instead, transplant **only `feat/ui`'s commits** (`feat/api..feat/ui`) directly onto `main`:

```text
Before:
  main:     [A] <--- [B] <--- [M]
              \
  feat/api:    [C] <--- [D]
                          \
  feat/ui:                 [E] <--- [F]

Command:
  $ git rebase --onto main feat/api feat/ui

After:
  main:     [A] <--- [B] <--- [M]
                                \
  feat/ui:                       [E'] <--- [F']
```
Notice how `git rebase --onto` also cleanly deletes an unwanted slice of commits in the middle of a single branch: `git rebase --onto HEAD~4 HEAD~2 main` drops `HEAD~3` and `HEAD~2` by replaying `HEAD~2..main` onto `HEAD~4`.

## 9. When should you use `git merge --no-ff` vs `git merge --squash`?

Both flags avoid simple fast-forward pointer advances, yet produce completely opposite commit graph topologies and serve different engineering goals:

- **`git merge --no-ff <branch>`**: Always writes a **2-parent merge commit** preserving the feature branch's individual commits untouched on the second parent side.
  - **When to use**: When individual commits inside the feature branch are clean, well-tested, and worth keeping in long-term history, while still wanting `main` to clearly group which commits landed together as one Pull Request.
  - **Benefits**: `git log --first-parent main` gives a clean release summary; `git revert -m 1 <merge-sha>` reverts an entire multi-commit feature in one command; `git branch -d <branch>` confirms it is safely merged.
- **`git merge --squash <branch>`**: Applies the net diff of the entire feature branch into your Index and Working Directory **without setting `MERGE_HEAD`**, so your subsequent `git commit` writes a **single 1-parent commit** onto `main`.
  - **When to use**: When a feature branch has dozens of noisy `"wip"` / `"fix CI"` commits that nobody wants to clean up via `rebase -i`, and the team wants a strictly linear `main` with one commit per PR.
  - **Downside**: Discards granular author/bisect history for sub-changes inside the PR, and because the squash commit has no parent pointer to the feature branch tip, Git treats the feature branch as technically unmerged (`git branch -D` is required to delete it, and continuing to work on the old branch later triggers conflicts).

```bash
$ git merge --no-ff feat/auth -m "Merge PR #42: OAuth2 support"
$ git merge --squash feat/typo-fixes && git commit -m "docs: fix typos across READMEs"
$ git branch -D feat/typo-fixes   # required after squash since commit lacks 2nd parent
```
In short, choose `--no-ff` when individual feature commits tell a valuable story worth preserving and reverting as one unit, and choose `--squash` when a branch's internal commits are noisy scaffolding and only the net diff belongs on `main`.

## 10. How does `git cherry-pick` work and what are its downsides if overused?

`git cherry-pick <sha>` copies the **diff introduced by a single existing commit** (`<sha>^..<sha>`) and applies it as a **brand-new commit** on top of your current `HEAD` using Git's 3-way merge machinery. It preserves the original commit's `author`, `authorDate`, and commit message while recording you as the `committer` and generating a brand-new commit SHA-1 hash.

Common practical forms:
```bash
# Backport a bugfix to a release branch while appending origin reference (`-x`)
$ git switch release/v2.1
$ git cherry-pick -x 7e91a04

# Apply changes into Index/Working Dir without committing yet (`-n`)
$ git cherry-pick -n 7e91a04
```

**Downsides if overused as a primary integration mechanism**:
1. **Duplicate commits with diverging hashes**: Because `7e91a04` (on `main`) and its cherry-pick copy (on `release/v2.1`) have different SHA-1s and independent ancestry, Git's DAG treats them as unrelated commits. While `git rebase` uses `git patch-id` to skip identical patches, manual cherry-picks merged back together later can still cause unnecessary merge conflicts if adjacent lines were edited.
2. **Broken semantic dependencies**: Extracting commit #5 from a feature branch without commits #1–#4 often compiles poorly or introduces subtle runtime bugs if commit #5 implicitly depended on an earlier refactor.
3. **Audit confusion**: Cherry-picking dozens of commits across branches hides true merge boundaries and degrades `git branch --merged` tracking. Reserve `cherry-pick` for targeted hotfix backports and one-off commit rescues.

## 11. What is `git rerere` and when does it save significant time?

**`git rerere`** stands for **"Reuse Recorded Resolution."** It acts as an automated conflict memory cache stored inside `.git/rr-cache/`. Once enabled (`git config --global rerere.enabled true`), Git intercepts every merge or rebase conflict automatically without extra commands:

1. When a conflict appears, Git normalizes the conflict hunk (stripping branch labels) into a fingerprint hash and saves the conflicted state as **`preimage`**.
2. Once you manually edit the file, resolve the conflict, and commit (or stage + run `git rerere`), Git stores your final resolved hunk as **`postimage`**.
3. Whenever Git later encounters that **exact same conflict hunk** again—during another rebase, another merge, or after aborting and retrying—`rerere` looks up the fingerprint in `.git/rr-cache/` and **automatically applies `postimage` to your Working Directory**!

Note that `rerere` intentionally leaves the auto-resolved file **unstaged** so you can inspect it with `git diff` before staging (`git add`) and continuing (`git rebase --continue` or `git commit`).

When it saves huge amounts of time:
- **Rebasing long-lived feature branches** over a busy `main` or squashing/reordering commits that repeatedly collide on the same lines.
- **Repeatedly merging topic branches** into a nightly `staging` or `integration` branch that gets rebuilt regularly.
- **Aborted merges/rebases**: If you test-merge a branch, resolve 15 conflicts, discover tests fail, and `git merge --abort`, enabling `rerere` remembers all 15 fixes next time!

```bash
$ git config --global rerere.enabled true
$ git rerere status    # lists files currently tracked for resolution
$ git rerere diff      # shows the diff between preimage and your recorded resolution
```

## 12. During a rebase conflict, why are `--ours` and `--theirs` seemingly swapped compared to a merge?

During a standard **`git merge feat`** executed while sitting on `main`, `HEAD` stays on `main`. Therefore:
- `--ours` (`stage 2`) = `main` (the branch you are currently on)
- `--theirs` (`stage 3`) = `feat` (the branch being merged in)

During **`git rebase main`** executed while sitting on `feat`, developers are frequently shocked to discover that **`--ours` contains `main`'s code and `--theirs` contains `feat`'s code!** That inversion happens directly because of how `git rebase` works internally:

1. Before replaying any commits, `git rebase main` **detaches `HEAD` onto `main`** (Step 3 of the rebase algorithm).
2. Next, Git replays each commit from `feat` one by one **on top of `HEAD` (`main`)**.
3. Because `HEAD` is now sitting at `main` (plus any previously replayed commits), **`stage 2` (`--ours`, i.e., `HEAD`) is the upstream `main` branch**, and **`stage 3` (`--theirs`) is the incoming commit from `feat`**!

```bash
# While stopped at a conflict during `git rebase main` (currently on detached HEAD at main):
$ git checkout --ours config.yml     # keeps upstream `main`'s version!
$ git checkout --theirs config.yml   # keeps YOUR feature branch commit's version!
```
Always check the conflict header labels (`<<<<<<< HEAD` vs `>>>>>>> <commit-msg>`) before running `--ours` or `--theirs`—`HEAD` is *always* `--ours`, regardless of whether the operation is a merge or a rebase.

## 13. How does `git commit --fixup` + `--autosquash` streamline PR preparation?

During code review on a feature branch with multiple structured commits (say `c1: add parser`, `c2: add CLI flags`, `c3: add docs`), reviewers often request small tweaks targeting `c1` or `c2`. Creating commits named `"address review comments"` pollutes history, while running `git rebase -i` immediately after every tiny edit slows down review iteration because reviewers lose incremental commit diffs.

**`git commit --fixup` + `--autosquash`** keeps review iterations fast *and* final cleanup effortless:
1. During review, leave `c1..c3` untouched and commit fixes targeting the specific commit they modify:
   ```bash
   $ git commit --fixup <c1-sha>
   # Creates commit with subject: "fixup! add parser"
   ```
   *(Or use `--squash <sha>` if you also want to amend the target commit's message later.)*
2. Once PR review approves and you are ready to polish before merging, run:
   ```bash
   $ git rebase -i --autosquash main
   ```
Git parses every `fixup!` / `squash!` commit subject, automatically **reorders** each fixup commit directly beneath its matching target commit in the todo sheet, and **changes its command from `pick` to `fixup`**! Enabling `git config --global rebase.autoSquash true` activates `--autosquash` automatically on every `git rebase -i`. Combined with `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash main`, an entire multi-commit cleanup finishes in a single non-interactive command.

## 14. What happens when you abort a merge vs abort a rebase?

Both `git merge --abort` and `git rebase --abort` safely cancel an in-progress conflicted operation and return your repository to its exact pre-operation state, but they clean up different internal state files and pointers:

- **`git merge --abort`**:
  - Available whenever `.git/MERGE_HEAD` exists.
  - Reads `.git/ORIG_HEAD` (recorded right before `git merge` began), resets the Index and Working Directory back to `HEAD` (`git reset --merge` semantics—importantly preserving unrelated untracked files and, unlike `reset --hard`, refusing to clobber uncommitted changes that existed *before* the merge started when possible), and deletes `.git/MERGE_HEAD`, `.git/MERGE_MODE`, and `.git/MERGE_MSG`.
  - No branch pointer was moved yet, so `HEAD` never left your current branch.

- **`git rebase --abort`**:
  - Available whenever `.git/rebase-merge/` (or `.git/rebase-apply/`) exists.
  - Remember that `git rebase` **detached `HEAD`** onto the upstream commit and may have already created several replayed commits (`D'`, `E'`) before hitting a conflict on `F'`.
  - `git rebase --abort` discards all partially replayed commits, **reattaches `.git/HEAD` back to your original branch ref** (saved in `.git/rebase-merge/head-name`), restores the Index and Working Directory to your original branch tip (saved in `.git/rebase-merge/orig-head`), and removes `.git/rebase-merge/`.

```bash
# Cancel an in-progress conflicted merge cleanly:
$ git merge --abort

# Cancel an in-progress conflicted rebase cleanly (even after fixing 3 earlier commits!):
$ git rebase --abort
```

## 15. Compare `git merge` vs `git rebase` for team workflows — what are the trade-offs?

`git merge` and `git rebase` represent two distinct philosophies of repository history—**preserving historical reality** vs. **curating a clean linear narrative**:

| Dimension | `git merge` (`--no-ff`) | `git rebase` (linear history) |
|-----------|-------------------------|-------------------------------|
| **History shape** | Branching DAG preserving parallel timelines | Straight, single-line sequence of commits |
| **Immutability** | Strictly append-only; original SHAs never change | Rewrites branch commits (new SHA-1s + committer dates) |
| **Conflict resolution** | Resolved once in a single merge commit | Resolved incrementally commit by commit |
| **Feature rollback** | Easy (`git revert -m 1 <merge-commit>`) | Must revert individual commits (or commit range) |
| **Debugging (`git bisect`)** | Slightly noisier around merge bubbles unless `--first-parent` used | Cleanest possible deterministic linear bisection |
| **Public branch safety** | Completely safe on shared branches | Dangerous on shared branches (breaks teammates' pulls) |

**Practical industry synthesis**: Most high-performing engineering teams combine both rather than picking dogmatically:
1. **Rebase locally while developing**: Developers run `git rebase main` and `git rebase -i` on private feature branches to stay current without noisy `"Merge branch 'main' into feat"` commits and to clean up `"wip"` history before review.
2. **Enforce the Golden Rule**: Never rebase shared branches (`main`, `release/*`) or branches someone else is actively building on.
3. **Standardize PR landing policy**: Teams needing feature-level rollbacks and granular commits land PRs via `git merge --no-ff`; teams prioritizing ultra-clean `main` logs with noisy branch work land via `git merge --squash` or fast-forward rebase merges.
