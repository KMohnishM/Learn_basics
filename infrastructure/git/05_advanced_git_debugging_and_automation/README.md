# Module 5: Advanced Git Debugging and Automation

Once you understand Git's Directed Acyclic Graph (DAG) and collaboration workflows, the next leap is treating Git not merely as a save button, but as a programmable forensic engine and automation platform. In production engineering, you routinely face three high-stakes challenges:

1. **Debugging regressions** across hundreds or thousands of unfamiliar commits without reading every diff by hand.
2. **Excavating legacy code** to understand *why* a critical line exists—even across file renames, refactors, and formatting sweeps.
3. **Scaling and automating workflows** so teams enforce commit standards, block secret leaks before they leave a laptop, automate Semantic Versioning releases, and keep multi-gigabyte monorepos fast.

---

## 1. Binary Search Debugging with `git bisect`

Imagine a bug was discovered on `HEAD`, you know release tag `v2.1.0` worked last month, and there are **1,024 commits** between `v2.1.0` and `HEAD`. Testing commits one by one takes $O(N)$ work—potentially over a thousand builds and test runs.

`git bisect` turns that linear hunt into a binary search over the commit graph, reducing the effort to **$O(\log_2 N)$**:
- 1,024 commits $\rightarrow$ at most **10 steps** ($\log_2(1024) = 10$)
- 10,000 commits $\rightarrow$ at most **14 steps**
- 1,000,000 commits $\rightarrow$ at most **20 steps**

### How `git bisect` Navigates a Commit DAG

A Git repository with merge commits is a **DAG**, not a simple flat array. `git bisect` does not just index halfway by commit count. Instead, on every step it calculates, for every remaining suspect commit, the number of ancestors reachable from the known `bad` commit and not reachable from any known `good` commit. It selects the commit that minimizes the worst-case remaining search space (splitting the remaining suspect subgraph as close to 50/50 as possible), checks it out in a **detached `HEAD`** state, and tracks internal state in `.git/BISECT_*` files and `refs/bisect/*`.

### Manual `git bisect` Workflow

Suppose `HEAD` fails `pytest tests/test_tax.py`, while `v2.1.0` passed.

```bash
# 1. Initialize bisect and declare known boundaries
git bisect start
git bisect bad                 # Marks current HEAD as bad
git bisect good v2.1.0         # Marks tag v2.1.0 as good

# Shortcut for all three commands in one line:
# git bisect start HEAD v2.1.0
```

Sample output:

```text
Bisecting: 511 revisions left to test after this (roughly 9 steps)
[8b4c9e12a3f04d198a77b3e12c09d443e19a01b2] feat(checkout): cache currency rates
```

Now Git has checked out commit `8b4c9e12`. You build and run your test:

```bash
pytest tests/test_tax.py
```

- If the test **passes**, tell Git this commit is good:
  ```bash
  git bisect good
  ```
- If the test **fails**, tell Git this commit is bad:
  ```bash
  git bisect bad
  ```

After each answer, Git cuts the remaining revisions in half:

```text
Bisecting: 255 revisions left to test after this (roughly 8 steps)
[3d91a044b2c7e19184a2f77199d04a11c3e8871a] refactor(billing): extract rate helper
```

When only one commit remains, Git prints the culprit:

```text
a41f9082c7d10e42f8831a1b5520e98c1033447b is the first bad commit
commit a41f9082c7d10e42f8831a1b5520e98c1033447b
Author: Priya Nair <priya@example.com>
Date:   Tue Oct 13 14:22:09 2026 -0500

    fix(tax): round subtotal before applying discount

:040000 040000 9a1e31... 2b7c18... M	src
```

Always clean up when finished so you return to your original branch and remove `.git/BISECT_*` files:

```bash
git bisect reset
```

### Handling Unbuildable Commits, Logs, and Custom Terms

Real histories contain broken intermediate commits (syntax errors, broken migrations, or temporary compile failures) where you cannot tell whether your specific bug is present.

```bash
# Skip the current commit; Git selects a nearby testable commit
git bisect skip

# Skip an entire known-broken range
git bisect skip v2.1.0..a1b2c3d
```

> **Note on skipped ranges:** If the true bad commit is adjacent to skipped commits, Git may finish with:
> `There are only 'skip'ped commits left to test. The first bad commit could be any of: ...`
> You can then inspect those few remaining commits manually with `git show`.

If you accidentally enter `good` instead of `bad` (or want to share a bisect session with a teammate), export and replay the bisect log:

```bash
# Inspect or save the bisect log
git bisect log > bisect.log

# Edit bisect.log to remove or fix a mistaken line, then replay it:
git bisect reset
git bisect replay bisect.log
```

If you are hunting for *when a bug was fixed* or *when a performance improvement landed*, using `good` and `bad` is mentally backwards. Customize the terms:

```bash
git bisect start --term-old=broken --term-new=fixed
git bisect fixed HEAD
git bisect broken v2.0.0
# Now answer with: git bisect fixed / git bisect broken
```

### Automated Bisect with `git bisect run`

Manual bisecting still requires you to type `good` or `bad` 10–15 times. `git bisect run` executes a command or script on every midpoint commit and interprets its **process exit code** automatically.

| Exit Code | Meaning to `git bisect run` | Action Taken |
|---|---|---|
| `0` | Commit is **good** | Marks `good` and moves toward newer commits |
| `1`–`127` (except `125`) | Commit is **bad** | Marks `bad` and moves toward older commits |
| `125` | Commit is **untestable** (e.g., fails to compile) | Runs `git bisect skip` automatically |
| `>= 128` (or signal kill) | Fatal error in test harness | Immediately aborts `git bisect run` |

**Critical operational rules for `git bisect run`:**
1. **Keep the test script untracked or outside the repo (e.g., `/tmp/test_bug.sh`).** If you commit or stage the script on `HEAD`, checking out older commits deletes it, and shell exit `127` ("command not found") falls inside `1..127`, causing Git to falsely mark older commits as `bad`!
2. **Watch out for exit code `126` (permission denied) and `127` (command not found).** Always `chmod +x /tmp/test_bug.sh` before running.
3. **Separate build failures (exit `125`) from test failures (exit `1`).**

Example of a robust automated bisect wrapper script:

```bash
#!/usr/bin/env bash
# Saved outside the repo at /tmp/check_regression.sh (chmod +x)

# Step 1: Compile or install; if the build itself fails, return 125 (skip)
make build >/dev/null 2>&1 || exit 125

# Step 2: Run the targeted regression test; non-zero (1) marks commit as bad
./bin/app_test --filter=TestTaxRounding >/dev/null 2>&1
```

Running it end to end:

```bash
git bisect start HEAD v2.1.0
git bisect run /tmp/check_regression.sh
```

Sample output:

```text
running '/tmp/check_regression.sh'
Bisecting: 127 revisions left to test after this (roughly 7 steps)
[71c3a81e...] chore: update readme
running '/tmp/check_regression.sh'
...
[9e01d4f2...] wip: partial refactor
running '/tmp/check_regression.sh'
Bisecting: 63 revisions left to test after this (roughly 6 steps) (skips: 1)
...
a41f9082c7d10e42f8831a1b5520e98c1033447b is the first bad commit
bisect found first bad commit
```

After inspecting `git show a41f9082`, reset with `git bisect reset`.

---

## 2. Forensic History and Code Archaeology

Finding *which* commit broke a feature is only half of software archaeology. Often you open a file, see a strange `sleep(0.2)` or a mysterious bitmask, and need to uncover the exact commit and rationale behind it—even if the file was renamed three times and reformatted twice.

### `git blame`: Attributing Lines Accurately

Naive `git blame src/payment.py` annotates every line with the last commit that touched it:

```bash
git blame -L 42,50 src/payment.py
```

```text
91d0e4a1 (Alex Chen  2026-09-02 11:04:12 -0500 42) def charge_card(order, token):
c88a12f9 (CI Bot     2026-10-01 02:15:00 +0000 43)     amount = normalize_cents(
c88a12f9 (CI Bot     2026-10-01 02:15:00 +0000 44)         order.total, order.currency
c88a12f9 (CI Bot     2026-10-01 02:15:00 +0000 45)     )
77b120e4 (Sam Rivera 2025-11-18 16:40:09 -0800 46)     if amount <= 0:
77b120e4 (Sam Rivera 2025-11-18 16:40:09 -0800 47)         raise ValueError("Invalid charge amount")
```

Notice lines 43–45 were attributed to `CI Bot` because an automated code formatter wrapped a long line! Git gives you surgical flags to look past cosmetic changes and code motion:

| Flag | Purpose | How It Works |
|---|---|---|
| `-L <start>,<end>` | Blame a specific line range | Reduces output to lines `start` through `end` (or `-L :funcName:file`) |
| `-w` | Ignore whitespace changes | Skips indentation/re-tabbing commits when attributing lines |
| `-M` | Detect moved/copied lines **within the same file** | Traces blocks reordered inside the file back to their original author |
| `-C` | Detect lines moved/copied from **other files in the same commit** | Essential after splitting a monolith file into modules |
| `-C -C` | Also search files in the commit that **created** the file | Finds origin even if source file wasn't modified in the copy commit |
| `-C -C -C` | Search **all files in all commits** | Most thorough cross-file archaeology, but slowest |

Example combining these flags:

```bash
git blame -w -M -C -L :charge_card:src/payment.py
```

#### Ignoring Mass Formatting Commits with `.git-blame-ignore-revs`

When a team runs Prettier, Black, `gofmt`, or `clang-format` across 2,000 files, `-w` only ignores whitespace—it cannot ignore added quotes, trailing commas, or wrapped lines. Instead, record those noisy commit SHAs in a tracked repository file named `.git-blame-ignore-revs`:

```text
# .git-blame-ignore-revs
# Apply Black 26.1 formatting across src/
c88a12f94b1e7802a99310f4c28311b0d72a91e4

# Convert tabs to spaces and standardize quotes in frontend
4f102938ab12cd34ef5678901234567890abcdef
```

Now run `git blame` with `--ignore-revs-file`, or set it once per repository:

```bash
# One-off invocation
git blame --ignore-revs-file .git-blame-ignore-revs -L 42,50 src/payment.py

# Persist locally for this repository
git config blame.ignoreRevsFile .git-blame-ignore-revs
git blame -L 42,50 src/payment.py
```

```text
91d0e4a1 (Alex Chen  2026-09-02 11:04:12 -0500 42) def charge_card(order, token):
19f440c2 (Mina Patel 2026-04-14 09:12:33 -0400 43)     amount = normalize_cents(
19f440c2 (Mina Patel 2026-04-14 09:12:33 -0400 44)         order.total, order.currency
19f440c2 (Mina Patel 2026-04-14 09:12:33 -0400 45)     )
77b120e4 (Sam Rivera 2025-11-18 16:40:09 -0800 46)     if amount <= 0:
```

Note that GitHub and GitLab automatically detect a `.git-blame-ignore-revs` file at the repository root and apply it in their web UI blame view as well. Always use full 40-character SHA-1 (or 64-char SHA-256) hashes in `.git-blame-ignore-revs`.

### Pickaxe Search: `git log -S` vs `git log -G`

`git blame` only shows lines that **currently exist**. When a function, config flag, or error string was **deleted** months ago—or when you want every commit that touched a symbol across the whole repo—use Git's **pickaxe** flags: `-S` and `-G`.

Understanding the exact difference between `-S` and `-G` saves hours of confusion:

- **`git log -S "<string>"`**: Counts how many times `<string>` appears in the file before and after a commit. It returns a commit **only if the occurrence count changed** (added or removed). If a commit merely edits a line containing `<string>` so that `<string>` still appears once before and once after, **`-S` ignores that commit**. (Add `--pickaxe-regex` to treat `<string>` as a regex for count comparison.)
- **`git log -G "<regex>"`**: Scans the **diff patch itself** (`+` and `-` lines) and returns every commit where at least one added or removed line matches `<regex>`, **even if the total count did not change**.

Consider this single commit diff in `src/config.py`:

```diff
-TIMEOUT_MS = normalize_timeout(3000)
+TIMEOUT_MS = normalize_timeout(5000)
```

Let's compare both commands against that commit:

```bash
# Count of "normalize_timeout" was 1 before and 1 after -> SKIPPED by -S!
git log -S "normalize_timeout" --oneline

# Patch lines contain "normalize_timeout" -> FOUND by -G!
git log -G "normalize_timeout" --oneline
```

When to choose which:
- Use **`-S`** when you want to know **when a symbol was introduced or completely deleted**, without getting buried in commits that merely refactored or moved lines containing it.
- Use **`-G`** when you want **every commit whose diff modified lines matching a pattern** (including changing parameters, values, or comments on those lines).

Combine either flag with `-p` (show patch), `--all` (search deleted branches/tags too), and `--stat`:

```bash
# Find when legacy flag was added and later removed
git log -S "ENABLE_V1_AUTH" -p

# Find any commit changing retry backoff constants
git log -G "RETRY_BACKOFF\s*=\s*[0-9]+" --oneline
```

### Line-Level and Function-Level Evolution (`git log -L`)

When you want the complete evolutionary biography of a specific block of code or a single function—even across line number shifts and file renames—use `git log -L`:

```bash
# Trace lines 10 through 25 of src/app.py backward through history
git log -L 10,25:src/app.py

# Trace a named function using Git's built-in language diff drivers
git log -L :calculateDiscount:src/billing.java
```

Sample output of `git log -L :calculateDiscount:src/billing.java`:

```text
commit 551e9a04b2d810c...
Author: Jordan Lee <jordan@example.com>
Date:   Mon Nov 02 10:15:44 2026 -0500

    fix(billing): cap VIP discount at 30 percent

diff --git a/src/billing.java b/src/billing.java
--- a/src/billing.java
+++ b/src/billing.java
@@ -44,4 +44,5 @@
     public BigDecimal calculateDiscount(User u, BigDecimal total) {
         if (u.isVip()) {
-            return total.multiply(new BigDecimal("0.40"));
+            return total.multiply(new BigDecimal("0.30"));
         }
         return BigDecimal.ZERO;
```

`-L` automatically implies `-p` (prints diffs) and tracks the target lines even when earlier commits renamed the file or inserted 200 lines above it. For optimal `:functionName:` detection in languages like Python, Rust, Java, Go, or JS, ensure `.gitattributes` maps extensions to diff drivers when needed (e.g., `*.py diff=python`).

### Revision Selection Syntax (`~`, `^`, `..`, `...`, `@{}`)

Mastering Git's revision syntax lets you precisely slice commits in `git log`, `git diff`, `git show`, and `git bisect`.

Consider this commit graph where `M` is a merge commit on `main` that merged `feature`:

```text
A <--- B <--- C <--- M   (main / HEAD)
        \           /
         D <------- E    (feature)
```

Here, `M` has **two parents**:
- Parent 1 (`M^1` or `M^`): `C` (the branch you were on when running `git merge`)
- Parent 2 (`M^2`): `E` (the branch that was merged in)

#### `~` (Tilde: First-Parent Ancestry) vs `^` (Caret: Parent Selection)

| Expression | Meaning on Graph Above | Notes |
|---|---|---|
| `HEAD~1` (or `HEAD~`) | `C` | 1st parent of `M` |
| `HEAD~2` | `B` | Follows **first-parent chain only** 2 steps back (`M -> C -> B`) |
| `HEAD~3` | `A` | Follows first-parent chain 3 steps back |
| `HEAD^` or `HEAD^1` | `C` | 1st parent of `M` |
| `HEAD^2` | `E` | **2nd parent** of `M` (tip of merged `feature` branch) |
| `HEAD^2^` or `HEAD^2~1` | `D` | 1st parent of `E` |
| `HEAD^2~2` | `B` | Walk to `E` (`^2`), then back 2 first-parent steps (`E -> D -> B`) |

Notice the crucial rule: **`~N` walks vertically along first parents; `^N` selects horizontally among parents of a merge commit.** `HEAD^2` on a non-merge commit fails with `fatal: ambiguous argument 'HEAD^2': unknown revision`.

#### Range Operators (`A..B` vs `A...B`)

```text
        D <--- E   (feature)
       /
A <--- B <--- C    (main)
```

1. **Two dots (`A..B`) — Set Difference ($B \setminus A$)**:
   Commits reachable from `B`, **excluding** commits reachable from `A` (identical to `B ^A`).
   ```bash
   # What commits are on feature that have NOT been merged into main yet?
   git log main..feature --oneline
   # Output: E, D
   ```

2. **Three dots (`A...B`) — Symmetric Difference ($(A \cup B) \setminus (A \cap B)$)**:
   Commits reachable from **either** `A` or `B`, **excluding** commits reachable from both (i.e., excluding their common ancestor `B` and `A`).
   ```bash
   # Show commits unique to either main or feature, tagged with < (left) or > (right)
   git log --left-right --oneline main...feature
   ```
   Output:
   ```text
   < c910a21 (main) fix: patch healthcheck endpoint
   > e482f10 (feature) feat: add OAuth callback handler
   > d109b88 (feature) feat: add token parser
   ```
   Add `--cherry-pick` (`git log --left-right --cherry-pick --oneline main...feature`) to omit commits whose patch contents were already cherry-picked onto the other branch!

   *(Warning: `git diff A..B` and `git diff A...B` behave differently from `git log`! `git diff A..B` compares the two endpoints `A` and `B`, while `git diff A...B` compares the **merge-base** of `A` and `B` against `B`—showing only changes introduced on `B` since branching from `A`.)*

#### Time-Based and Reflog Specifiers (`@{}`)

- `main@{yesterday}` / `HEAD@{2.hours.ago}` / `main@{"2026-10-01 09:00"}`: Where the ref pointed in **your local reflog** at that time.
- `HEAD@{2}`: Where `HEAD` was **2 local movements ago** (after checkout, reset, commit, or rebase)—completely distinct from `HEAD~2` (which traverses the immutable commit DAG).
- `@{u}` or `main@{upstream}`: The configured remote tracking branch (e.g., `origin/main`).
- `@{-1}`: The branch you were previously checked out on (`git switch -` uses this).

---

## 3. Customizing `git log` and Productivity Aliases

Default `git log` output spans 5–7 lines per commit, flooding your terminal. Custom `--pretty=format` strings turn `git log` into a compact, scannable timeline.

### Format Placeholders

```bash
git log --pretty=format:"%C(yellow)%h%Creset %ad | %s %C(green)[%an]%Creset" --date=short -n 5
```

Sample output:

```text
a41f908 2026-10-13 | fix(tax): round subtotal before applying discount [Priya Nair]
91d0e4a 2026-09-02 | feat(payment): add charge validation [Alex Chen]
77b120e 2025-11-18 | fix(payment): reject zero-cent charges [Sam Rivera]
```

Common placeholders:

| Placeholder | Expands To |
|---|---|
| `%H` / `%h` | Full / abbreviated commit hash |
| `%an` / `%ae` | Author name / email |
| `%ad` / `%ar` | Author date (formatted per `--date=`) / relative date (`3 days ago`) |
| `%s` | Commit subject (first line) |
| `%d` | Ref names (`(HEAD -> main, origin/main, tag: v2.1.0)`) |
| `%C(color)` / `%Creset` | ANSI terminal color (`yellow`, `green`, `bold blue`, `auto`) / reset |

### High-Signal Filtering Flags

```bash
# Commits by a specific author within a date window
git log --author="Priya" --after="2026-10-01" --before="2026-11-01" --oneline

# Search commit messages by regex (case-insensitive)
git log --grep="CVE-2026" -i --oneline

# Show only merge commits (e.g., PR merges onto main)
git log --merges --first-parent --oneline main

# Exclude merge commits to inspect pure work commits
git log --no-merges --oneline feature

# Track a file across renames and deletions
git log --follow --stat -- src/services/billing.py
```

`--first-parent` is particularly valuable on repositories using merge commits (GitHub PR "Create a merge commit" strategy): running `git log --first-parent main` gives a clean, chronological list of every PR merged into `main` without flattening in dozens of noisy individual feature commits.

### Essential Git Aliases

Configure aliases globally in `~/.gitconfig`:

```ini
[alias]
    # Pretty graph log showing branches, tags, relative dates, and authors
    lg = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(auto)%d%C(reset)'

    # Remove files from staging area without touching working directory
    unstage = restore --staged --

    # Show the most recent commit along with changed file stats
    last = log -1 HEAD --stat

    # Rank contributors by non-merge commit count
    who = shortlog -sn --no-merges

    # Shell alias (!) example: show local branches sorted by most recent commit
    recent = "!git for-each-ref --sort=-committerdate refs/heads/ --format='%(committerdate:short) %(refname:short)'"
```

You can also set any alias from the CLI:

```bash
git config --global alias.unstage "restore --staged --"
git config --global alias.last "log -1 HEAD --stat"
```

---

## 4. Git Hooks (Client-Side and Server-Side)

Git hooks are scripts that Git executes automatically before or after lifecycle events such as committing, rebasing, checking out branches, or receiving pushes.

### How Hooks Work Internally

- By default, hooks live in `.git/hooks/` (every new repo includes disabled `.sample` files like `pre-commit.sample`).
- A hook is activated when its filename matches the exact hook name (no `.sample` extension) and it has **executable permission** (`chmod +x .git/hooks/pre-commit`).
- **Pre-action hooks** can abort the Git operation by exiting with a **non-zero exit code** (`exit 1`). Exiting `0` permits Git to proceed.
- **Post-action hooks** (`post-commit`, `post-checkout`, `post-receive`) run after the action completes and **cannot abort** it.
- Hooks receive context via command-line arguments, `stdin`, or environment variables (`GIT_DIR`, `GIT_INDEX_FILE`).
- **Bypassing client hooks:** Developers can pass `--no-verify` (`-n`) to `git commit` or `git push` to skip `pre-commit`, `commit-msg`, and `pre-push`. Therefore, client-side hooks are **developer guardrails**, never security enforcement boundaries.

### Client-Side Hooks

| Hook | Arguments / Stdin | When It Fires | Common Production Use |
|---|---|---|---|
| `pre-commit` | None | After `git commit` is run, before message editor opens | Lint staged files, scan diffs for secrets, block large binaries |
| `prepare-commit-msg` | `$1` msg file, `$2` source (`message`, `template`, `merge`, `squash`), `$3` SHA | After default message is created, before editor opens | Auto-prepend ticket key (`PROJ-123`) extracted from branch name |
| `commit-msg` | `$1` path to temp commit message file | After user saves commit message | Enforce Conventional Commits regex or minimum line length |
| `post-commit` | None | Immediately after commit object is written | Trigger local notifications or update local tags/indexes |
| `pre-rebase` | `$1` upstream, `$2` branch being rebased (optional) | Before `git rebase` rewrites anything | Prevent rebasing branches already merged or protected |
| `post-checkout` | `$1` prev HEAD, `$2` new HEAD, `$3` flag (`1`=branch switch, `0`=file) | After `git checkout` or `git switch` | Warn when `package-lock.json` or `pyproject.toml` changed |
| `pre-push` | `$1` remote name, `$2` remote URL; `stdin` lines: `<local-ref> <local-oid> <remote-ref> <remote-oid>` | Before `git push` sends objects over the network | Run unit tests, prevent pushing `WIP` commits or direct pushes to `main` |

### Server-Side Hooks

Server-side hooks execute on the bare repository hosted by the Git server (`<repo>.git/hooks/`). Clients **cannot** bypass them with `--no-verify`.

| Hook | Arguments / Stdin | Scope & Abort Behavior | Common Production Use |
|---|---|---|---|
| `pre-receive` | `stdin`: `<old-oid> <new-oid> <refname>` (one line per pushed ref) | Runs **once** per push; non-zero exit rejects **the entire push** atomically | Reject pushes containing AWS secrets, force-pushes to `main`, or unsigned commits |
| `update` | `$1` refname, `$2` old-oid, `$3` new-oid | Runs **once per ref**; non-zero exit rejects **only that ref** while other refs may succeed | Per-branch ACLs (e.g., only release engineers can push `refs/heads/release/*`) |
| `post-receive` | `stdin`: `<old-oid> <new-oid> <refname>` | Runs once after refs update; **cannot abort** | Trigger CI/CD pipelines, update issue trackers, send Slack/email alerts |

*(Note: Managed platforms like GitHub, GitLab, and Bitbucket do not let tenants upload arbitrary bash scripts to `pre-receive` on shared multi-tenant cloud plans for isolation reasons; instead, they expose branch protection rules, push rulesets, secret scanning, and GitHub Actions / webhooks for `post-receive`. Self-hosted Git servers and GitHub Enterprise Server support custom `pre-receive` hooks directly.)*

### Sharing Hooks Across a Team

Because `.git/hooks/` lives inside the unversioned `.git/` metadata directory, **Git intentionally does not track or automatically run hooks on `git clone`**. Automatically executing scripts from an untrusted repo upon `git clone` or `git commit` would be a severe Remote Code Execution (RCE) vulnerability.

Teams use three standard mechanisms to share hooks reliably with explicit developer/project opt-in:

#### 1. `core.hooksPath` (Zero External Dependencies)

Commit a `.githooks/` directory inside the repository and instruct developers (or a repo Makefile/bootstrap script) to point Git to it:

```bash
git config core.hooksPath .githooks
```

Every team member running that command immediately shares the exact tracked scripts in `.githooks/`.

#### 2. Husky + `lint-staged` (JavaScript / TypeScript)

In Node.js repositories, `husky` wires `core.hooksPath` automatically during `npm install` via the `"prepare"` lifecycle script, and `lint-staged` runs formatters/linters **only on files currently staged in the index** (keeping commits sub-second even in huge repos).

```json
// package.json
{
  "scripts": {
    "prepare": "husky"
  },
  "devDependencies": {
    "eslint": "^9.0.0",
    "husky": "^9.1.0",
    "lint-staged": "^15.2.0",
    "prettier": "^3.3.0"
  },
  "lint-staged": {
    "*.{ts,tsx,js}": ["eslint --fix", "prettier --write"]
  }
}
```

`.husky/pre-commit`:

```sh
npx lint-staged
```

#### 3. Python `pre-commit` Framework (Multi-Language Standard)

The `pre-commit` framework (`pip install pre-commit` or `brew install pre-commit`) works across Python, Go, Rust, Terraform, and Node.js. It caches isolated virtual environments for each hook version so developers do not need tools installed globally.

`.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
        args: ["--maxkb=500"]

  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v3.6.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]
```

Developers activate both stages once after cloning:

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

### Real Runnable Hook Examples

#### Example A: `pre-commit` Secret Scanner (Inspecting Staged Index Only)

A classic hook bug is running `grep` on working-directory files instead of **staged changes**. If a developer edits `config.py` with a temporary key, stages only `README.md`, and commits, scanning the working directory causes a false positive—or worse, a developer fixes the working tree without re-staging, letting an old staged secret slip into the commit!

Always inspect the **staged index** using `git diff --cached`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Inspect only added lines (+) in staged changes (skipping binary diffs)
STAGED_ADDED_LINES=$(git diff --cached --unified=0 --no-color | grep -E '^\+[^+]' || true)

# Pattern checks for AWS Access Key IDs and PEM private keys
SECRET_REGEX='(AKIA[0-9A-Z]{16}|-----BEGIN (RSA|EC|OPENSSH|DSA|PGP) PRIVATE KEY-----)'

if echo "$STAGED_ADDED_LINES" | grep -qE "$SECRET_REGEX"; then
    echo "ERROR: Potential secret or private key detected in staged changes!" >&2
    echo "Remove the secret, unstage with 'git restore --staged <file>', and retry." >&2
    exit 1
fi

# Block accidentally staged .env files
if git diff --cached --name-only --diff-filter=ACM | grep -qE '(^|/)\.env(\.|$)'; then
    echo "ERROR: Attempted to commit a .env file. Add it to .gitignore instead." >&2
    exit 1
fi

exit 0
```

#### Example B: `commit-msg` Conventional Commits Validator

```bash
#!/usr/bin/env bash
set -euo pipefail

COMMIT_MSG_FILE="$1"
SUBJECT=$(head -n 1 "$COMMIT_MSG_FILE")

# Allow Git-generated merge/revert messages
if [[ "$SUBJECT" =~ ^(Merge|Revert)\  ]]; then
    exit 0
fi

PATTERN='^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9._-]+\))?!?: .{1,100}$'

if [[ ! "$SUBJECT" =~ $PATTERN ]]; then
    echo "ERROR: Invalid commit subject: '$SUBJECT'" >&2
    echo "Expected format: <type>(<scope>): <description>" >&2
    echo "Allowed types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert" >&2
    echo "Example: feat(auth): support hardware passkey login" >&2
    exit 1
fi

exit 0
```

---

## 5. Conventional Commits and Automated Releases

When every commit follows a machine-readable schema, Git history stops being passive prose and becomes structured metadata that drives changelogs, version bumps, and package publishing automatically.

### Specification Format

```text
<type>[optional (<scope>)][!]: <description>

[optional body]

[optional footer(s)]
```

Examples:

```text
fix(parser): prevent crash on empty JSON payload

feat(payments)!: require idempotency key on all POST /charges requests

BREAKING CHANGE: callers must provide an Idempotency-Key header.
Refs: #412
```

### Standard Commit Types and SemVer Mapping

Semantic Versioning uses `MAJOR.MINOR.PATCH` (e.g., `2.4.1`). Conventional Commits map deterministically onto SemVer:

| Commit Type / Signal | Intent | SemVer Bump | Included in Release Notes? |
|---|---|---|---|
| `fix` | Patches a bug | `PATCH` (`1.2.3 -> 1.2.4`) | Yes (Bug Fixes) |
| `feat` | Introduces a new backwards-compatible feature | `MINOR` (`1.2.3 -> 1.3.0`) | Yes (Features) |
| `<type>!:` or `BREAKING CHANGE:` footer | Incompatible API or behavioral change | `MAJOR` (`1.2.3 -> 2.0.0`) | Yes (Breaking Changes) |
| `perf` | Performance improvement | `PATCH` (or none, tool-dependent) | Yes |
| `docs`, `refactor`, `test`, `build`, `ci`, `chore`, `style` | Internal/non-functional maintenance | None (no release triggered alone) | Optional |

### Automated Release Pipelines: `semantic-release` vs `release-please`

1. **`semantic-release` (Fully Automated CI Release)**:
   Runs in CI whenever commits land on `main`:
   - Analyzes all commits since the latest SemVer tag (`v2.3.1`).
   - Determines the highest required bump (`MAJOR` > `MINOR` > `PATCH`).
   - Generates `CHANGELOG.md` entries grouped by type.
   - Updates `package.json` / version files, commits and creates Git tag `v2.4.0`, creates a GitHub/GitLab Release, and runs `npm publish` / `twine upload`.

   Sample `.releaserc.json`:
   ```json
   {
     "branches": ["main"],
     "plugins": [
       "@semantic-release/commit-analyzer",
       "@semantic-release/release-notes-generator",
       "@semantic-release/changelog",
       "@semantic-release/npm",
       "@semantic-release/github",
       "@semantic-release/git"
     ]
   }
   ```

2. **`release-please` (PR-Based Release Automation)**:
   Instead of pushing tags and changelog commits directly to a protected `main` branch, `release-please` opens and continuously updates an automated **Release PR** (e.g., `chore(main): release 2.4.0`). As engineers merge `feat:` and `fix:` PRs into `main`, the Release PR accumulates the bumped version and changelog preview. When maintainers are ready to ship, they simply **merge the Release PR**, which creates the tag and triggers artifact publishing. This pattern avoids CI bots needing bypass permissions on protected branches.

---

## 6. Scaling Git for Large Repositories and Monorepos

At scale—say 500,000 commits, 250,000 files, and tens of gigabytes of historical blobs—standard `git clone` and `git status` grind to a halt. Modern Git (2.30+) provides four complementary scaling primitives.

### 1. Shallow Clones (`--depth`)

```bash
git clone --depth 1 --single-branch https://github.com/org/huge-monorepo.git
```

A shallow clone truncates commit history so Git only downloads the snapshot and commit at `HEAD` (depth 1).
- **Ideal for:** Ephemeral CI runners that clone, compile, run tests, and discard the workspace.
- **Limitations:** `git log` shows only 1 commit, `git bisect` cannot walk history, `git blame` attributes every line to the grafted root commit, and older servers restricted pushing from shallow clones. If you later need full history, run `git fetch --unshallow`.

### 2. Partial Clones (Blobless vs Treeless)

Partial clones download a **filterable subset of objects** and register the origin as a **promisor remote** (`remote.origin.promisor = true`), fetching missing objects silently on demand over HTTPS/SSH.

| Clone Strategy | Command | What Downloads Upfront | What Fetches On Demand | Best Use Case |
|---|---|---|---|---|
| **Full Clone** | `git clone <url>` | All commits + all trees + all blobs | Nothing | Small/medium repos, offline work |
| **Blobless Clone** | `git clone --filter=blob:none <url>` | **All commits + all trees**; only `HEAD` blobs | Historical file contents (blobs) when running `blame`, `checkout`, `log -p` | **Daily developer workstations** on large repos |
| **Treeless Clone** | `git clone --filter=tree:0 <url>` | **All commits only**; `HEAD` trees & blobs | Historical trees & blobs (many round-trips if running `log <path>`) | Short-lived bots, automated CI tooling |

Why is `--filter=blob:none` the recommended default for developers? Because commit graphs and tree objects are relatively small, so `git log --oneline`, `git log --stat`, `git merge-base`, and `git branch` stay instantaneous offline while skipping gigabytes of historical binary/source blobs until needed!

### 3. Sparse Checkout (`--cone`)

Even with a blobless clone, checking out `HEAD` still writes all 250,000 files of a monorepo onto your SSD and forces `git status` to scan them. **Sparse checkout** tells Git to materialize only the directories your team owns.

```bash
# Combine blobless clone + no immediate checkout for an instant monorepo setup
git clone --filter=blob:none --no-checkout https://github.com/org/monorepo.git
cd monorepo

# Initialize cone mode and pick only the directories you need
git sparse-checkout init --cone
git sparse-checkout set services/payments libs/shared-auth

# Now check out HEAD (only root files + chosen directories appear on disk)
git checkout main
```

**Why `--cone` mode matters:**
- **Non-cone mode** parses `.gitignore`-style wildcard patterns against every path in the index ($O(N_{\text{files}} \times N_{\text{patterns}})$), which becomes painfully slow in large monorepos.
- **Cone mode** restricts rules to **whole directories** (automatically including files at the repo root and ancestor directories along the path). Git evaluates directory prefixes with $O(1)$ hash-table lookups, keeping checkout, `status`, and `merge` ultra-fast.

To inspect or expand your active workspace later:

```bash
git sparse-checkout list
git sparse-checkout add services/invoicing
# Or restore full checkout:
git sparse-checkout disable
```

### 4. Background Maintenance, GC, Commit-Graph, and FSMonitor

Even after cloning efficiently, local operations slow down over weeks of fetches and loose objects.

#### `git maintenance start`

```bash
git maintenance start
```

This registers the repository in your global Git config and installs an OS background scheduler (`cron`, `systemd` timers, `launchd`, or Windows Task Scheduler) running tasks automatically:
- **`prefetch`**: Periodically runs `git fetch` into hidden `refs/prefetch/remotes/*` namespaces without touching your `origin/*` refs, so your manual `git fetch` finishes near-instantly.
- **`commit-graph`**: Builds `.git/objects/info/commit-graph` containing pre-parsed commit parent pointers and topological **generation numbers**. Commands like `git log --graph`, `git merge-base`, and `git bisect` become 10x–50x faster without decompressing thousands of raw commit objects.
- **`loose-objects` & `incremental-repack`**: Packs newly created loose objects into multi-pack indexes (`MIDX`) in the background without blocking your terminal.
- **`pack-refs`**: Consolidates thousands of loose branch/tag files under `.git/refs/` into `.git/packed-refs`.

#### Inspecting Bloat and Garbage Collection (`git gc`)

```bash
# Check loose objects vs packed objects and total .git/objects disk size
git count-objects -vH
```

Sample output:

```text
count: 428
size: 3.12 MiB
in-pack: 184920
packs: 14
size-pack: 412.80 MiB
prune-packable: 0
garbage: 0
size-garbage: 0 bytes
```

Run `git gc` occasionally if needed, though `git maintenance` largely supersedes manual `gc`. Avoid running `git gc --aggressive` casually: `--aggressive` discards existing optimized pack deltas and recomputes deep delta windows from scratch using high CPU and memory; reserve it only for one-time cleanup after importing or rewriting a repository with `git filter-repo`.

#### Built-In FSMonitor (`core.fsmonitor`)

Without an FSMonitor daemon, every `git status` issues an `lstat()` system call on every single tracked file in the working tree ($O(N_{\text{files}})$). Enabling Git's built-in file system monitor (Git 2.37+) spawns a lightweight OS file-watcher daemon (`git fsmonitor--daemon`) so `git status` queries only the small list of directories modified since the last check:

```bash
git config core.fsmonitor true
git config core.untrackedCache true
```

In a 200,000-file repository, this typically cuts `git status` latency from 2–4 seconds down to under 50 milliseconds.

---

## 7. Hands-On Lab: Automated Bisect and Conventional Commit Enforcement

Run this self-contained lab in `/tmp` (or Git Bash on Windows) to practice both `git bisect run` (including exit code `125` for skipping an unbuildable commit) and a `commit-msg` hook.

### Part A: Pinpointing a Regression with `git bisect run`

#### Step 1: Create a sandbox repository with 10 commits

Notice we intentionally inject:
- A clean baseline (`v1.0.0`) and Commit 2
- A **buggy commit** (Commit 3) introducing an off-by-one pricing bug
- An **unbuildable syntax-broken commit** right at Commit 5 (the first binary-search midpoint!) so you actually watch `git bisect run` handle exit code `125` and skip cleanly

```bash
rm -rf /tmp/git-adv-lab /tmp/test_bug.sh
mkdir -p /tmp/git-adv-lab
cd /tmp/git-adv-lab
git init -b main
git config user.name "Lab User"
git config user.email "lab@example.com"

# Commit 1: Working baseline
cat <<'EOF' > calc.sh
#!/usr/bin/env bash
price=$1
qty=$2
echo $((price * qty))
EOF
chmod +x calc.sh
git add calc.sh && git commit -m "feat(calc): initial multiplier"
git tag v1.0.0

# Commit 2: Harmless docs addition
echo "release note 2" >> NOTES.md
git add NOTES.md && git commit -m "docs: add note 2"

# Commit 3: Inject subtle regression (+1 off-by-one bug)
cat <<'EOF' > calc.sh
#!/usr/bin/env bash
price=$1
qty=$2
echo $((price * qty + 1))
EOF
git add calc.sh && git commit -m "refactor(calc): tweak total calculation"

# Commit 4: Unrelated docs commit (still contains bug)
echo "release note 4" >> NOTES.md
git add NOTES.md && git commit -m "docs: add note 4"

# Commit 5 (midpoint!): Unbuildable / syntax error commit -> triggers exit 125!
cat <<'EOF' > calc.sh
#!/usr/bin/env bash
price=$1
if [ "$price" -gt 0 ]; then
  # missing 'fi' -> bash syntax error!
EOF
git add calc.sh && git commit -m "wip(calc): broken intermediate edit"

# Commit 6: Syntax fixed, but off-by-one regression remains
cat <<'EOF' > calc.sh
#!/usr/bin/env bash
price=$1
qty=$2
if [ "$price" -gt 0 ]; then
  echo $((price * qty + 1))
fi
EOF
git add calc.sh && git commit -m "fix(calc): restore closing fi"

# Commits 7-10: More unrelated commits
for i in 7 8 9 10; do
  echo "release note $i" >> NOTES.md
  git add NOTES.md && git commit -m "docs: add note $i"
done
```

#### Step 2: Write `/tmp/test_bug.sh` (outside the Git working tree)

```bash
cat <<'EOF' > /tmp/test_bug.sh
#!/usr/bin/env bash

# 1. Syntax/build check: if calc.sh fails syntax check, exit 125 (skip commit!)
bash -n ./calc.sh >/dev/null 2>&1 || exit 125

# 2. Functional regression check: 10 * 3 must equal 30
result=$(./calc.sh 10 3)
if [ "$result" -eq 30 ]; then
  exit 0   # good
else
  exit 1   # bad
fi
EOF
chmod +x /tmp/test_bug.sh
```

#### Step 3: Run automated bisect

```bash
git bisect start HEAD v1.0.0
git bisect run /tmp/test_bug.sh
```

Expected output (hashes will vary on your machine; observe how `wip(calc): broken intermediate edit` exits `125` and is automatically skipped to `fix(calc): restore closing fi`):

```text
Bisecting: 4 revisions left to test after this (roughly 2 steps)
[<hash-c5>] wip(calc): broken intermediate edit
running '/tmp/test_bug.sh'
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[<hash-c6>] fix(calc): restore closing fi
running '/tmp/test_bug.sh'
Bisecting: 1 revision left to test after this (roughly 1 step)
[<hash-c4>] docs: add note 4
running '/tmp/test_bug.sh'
Bisecting: 1 revision left to test after this (roughly 1 step)
[<hash-c2>] docs: add note 2
running '/tmp/test_bug.sh'
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[<hash-c3>] refactor(calc): tweak total calculation
running '/tmp/test_bug.sh'
<culprit-hash> is the first bad commit
commit <culprit-hash>
Author: Lab User <lab@example.com>

    refactor(calc): tweak total calculation
```

Clean up the bisect session:

```bash
git bisect reset
```

### Part B: Enforcing Conventional Commits via `.githooks/commit-msg`

Stay inside `/tmp/git-adv-lab`:

```bash
mkdir -p .githooks

cat <<'EOF' > .githooks/commit-msg
#!/usr/bin/env bash
set -euo pipefail

SUBJECT=$(head -n 1 "$1")
PATTERN='^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9._-]+\))?!?: .{1,100}$'

if [[ ! "$SUBJECT" =~ $PATTERN ]]; then
  echo "REJECTED: Commit message '$SUBJECT' does not follow Conventional Commits." >&2
  echo "Valid example: fix(calc): remove off-by-one offset" >&2
  exit 1
fi
EOF

chmod +x .githooks/commit-msg
git config core.hooksPath .githooks
```

Test both rejection and acceptance:

```bash
# Test 1: Fix calc.sh and try a bad commit message -> REJECTED
cat <<'EOF' > calc.sh
#!/usr/bin/env bash
price=$1
qty=$2
echo $((price * qty))
EOF
git add calc.sh
git commit -m "fixed the math bug"
```

Expected failure:

```text
REJECTED: Commit message 'fixed the math bug' does not follow Conventional Commits.
Valid example: fix(calc): remove off-by-one offset
```

Now commit using a compliant message:

```bash
# Test 2: Retry with a valid Conventional Commit -> ACCEPTED
git commit -m "fix(calc): remove off-by-one offset"
```

```text
[main 9c42e10] fix(calc): remove off-by-one offset
 1 file changed, 1 insertion(+), 4 deletions(-)
```

Clean up the sandbox when finished:

```bash
cd /tmp && rm -rf /tmp/git-adv-lab /tmp/test_bug.sh
```
