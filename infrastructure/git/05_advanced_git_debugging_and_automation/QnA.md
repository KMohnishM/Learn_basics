# Module 5: Advanced Git Debugging and Automation QnA

## 1. How does `git bisect` work and why is it O(log N)?
`git bisect` locates the single commit that introduced a regression by performing a binary search across the commit Directed Acyclic Graph (DAG) between a known `good` commit and a known `bad` commit.
Rather than testing $N$ commits sequentially ($O(N)$ builds and test runs), each test eliminates roughly half of the remaining suspect commits, guaranteeing convergence in $\lceil \log_2 N \rceil$ steps (for example, 1,024 commits require at most 10 checks; 1,000,000 commits require roughly 20).
Because Git history often contains merge branches rather than a flat array, `git bisect` computes each candidate commit's weight—defined by the number of suspect ancestors reachable from `bad` and not `good`—and selects the midpoint commit that splits the suspect subgraph most evenly.
Git checks out that midpoint in a detached `HEAD` state while storing state in `.git/BISECT_*` and `refs/bisect/*`.
```bash
git bisect start
git bisect bad HEAD            # Current commit has the bug
git bisect good v2.4.0         # Tag v2.4.0 did not have the bug
# Git outputs: Bisecting: 255 revisions left to test after this (roughly 8 steps)
pytest tests/test_checkout.py  # Run your test
git bisect good                # Or: git bisect bad
# Repeat until Git reports "<sha> is the first bad commit"
git bisect reset               # Return to original branch and clean up .git/BISECT_*
```
If you encounter an intermediate commit that cannot be built or tested, `git bisect skip` moves to a nearby testable commit, and `git bisect log` / `git bisect replay` let you save or correct mistakes mid-session.

## 2. Explain the exit codes in `git bisect run` (0, non-zero, and especially 125).
When automating a bisect with `git bisect run <command>`, Git executes `<command>` on every midpoint commit and classifies the commit solely from the process exit code:
- **Exit `0`**: The commit is **good**. Git records `git bisect good` and narrows the search toward newer commits.
- **Exit `1` through `127` (except `125`)**: The commit is **bad**. Git records `git bisect bad` and narrows the search toward older commits.
- **Exit `125`**: The commit is **untestable** (equivalent to `git bisect skip`). This exists specifically for commits where the build fails, dependencies are missing, or database migrations crash before the target test can even run.
- **Exit `>= 128` (or termination by signal)**: Indicates a fatal test-runner failure (such as a missing binary, interrupted run, or syntax crash in the harness) and immediately aborts `git bisect run`.
Watch out for a common shell pitfall: shell exit codes `126` (permission denied) and `127` (command not found) lie inside `1..127`, so forgetting `chmod +x` or committing your test script inside the repo (where it vanishes on older commits) causes Git to mislabel commits as `bad`!
```bash
#!/usr/bin/env bash
# Store outside the repo at /tmp/test_bug.sh (chmod +x)
make build >/dev/null 2>&1 || exit 125   # Skip unbuildable intermediate commits
pytest tests/test_auth.py -q             # 0 = good, 1 = bad
```
```bash
git bisect start HEAD v3.0.0
git bisect run /tmp/test_bug.sh
git bisect reset
```

## 3. What is the difference between `git log -S` and `git log -G` (pickaxe searches)?
Both `-S` and `-G` search commit history for changes involving code text (even code that has since been deleted), but they evaluate commits differently:
- **`git log -S "<string>"`** compares the **total number of occurrences** of `<string>` in a file before and after each commit. It matches a commit **only if the occurrence count changed** (a symbol was added, removed, or duplicated). If a line containing `<string>` was merely edited while keeping the count identical (e.g., 1 before and 1 after), `-S` ignores that commit. Adding `--pickaxe-regex` lets `<string>` be a regular expression while preserving count-change semantics.
- **`git log -G "<regex>"`** inspects the **diff patch lines** (`+` and `-` lines) and matches every commit where at least one added or removed line satisfies `<regex>`, regardless of whether the total count changed.
Consider a commit that edits `RETRY_LIMIT = parse_int(3)` to `RETRY_LIMIT = parse_int(5)`:
```bash
# Count of "parse_int" was 1 before and 1 after -> NOT matched by -S
git log -S "parse_int" --oneline

# Diff lines contain "parse_int" -> MATCHED by -G
git log -G "parse_int" --oneline -p

# Use -S when hunting who originally introduced or finally deleted a flag:
git log -S "ENABLE_LEGACY_CHECKOUT" --all --oneline
```
In practice, `-S` filters out noisy refactors and parameter tweaks, whereas `-G` captures every modification touching lines matching a pattern.

## 4. How does `.git-blame-ignore-revs` prevent mass formatting commits from ruining `git blame`?
Running a repository-wide code formatter (such as Prettier, Black, `gofmt`, or `clang-format`) modifies thousands of lines in a single commit, causing naive `git blame` to attribute almost every line in the codebase to the formatting commit or CI bot instead of the engineer who actually wrote the logic.
Unlike `git blame -w` (which only ignores whitespace changes), a formatter often wraps lines, swaps single quotes for double quotes, or adds trailing commas—changes that `-w` still attributes to the formatting commit.
To preserve real authorship, teams commit a `.git-blame-ignore-revs` file at the repository root listing the full 40-character SHA-1 (or 64-character SHA-256) hashes of noisy formatting commits, along with `#` comments explaining each entry:
```text
# .git-blame-ignore-revs
# Reformat Python backend with Black 26.1
c88a12f94b1e7802a99310f4c28311b0d72a91e4
# Normalize trailing commas and quotes in JS frontend
4f102938ab12cd34ef5678901234567890abcdef
```
When Git runs `git blame` with `--ignore-revs-file`, it skips those commits and walks backward to attribute each modified line to the earlier commit that last meaningfully edited it:
```bash
# One-off command
git blame --ignore-revs-file .git-blame-ignore-revs src/payment.py

# Persist locally so every `git blame` uses it automatically
git config blame.ignoreRevsFile .git-blame-ignore-revs
git config blame.markIgnoredLines true   # Marks reassigned lines with '?'
```
Major platforms such as GitHub and GitLab also natively recognize `.git-blame-ignore-revs` in their web blame views.

## 5. Explain the difference between `HEAD~2` and `HEAD^2` in Git revision syntax.
Although both tilde (`~`) and caret (`^`) traverse backward in the commit DAG, they move along completely different axes:
- **`~N` (Tilde)** walks backward `N` generations along the **first parent (`^1`)** only. `HEAD~2` is identical to `HEAD~1~1` or `HEAD^^`—meaning the grandparent of `HEAD` on the primary mainline.
- **`^N` (Caret)** selects the **`N`-th parent** of a single commit (used to inspect branches joined at a merge commit). On a merge commit `M`, `M^1` (or `M^`) is the branch you merged *into*, while `M^2` is the tip of the branch that was merged *in*.
Consider a merge commit `M` on `main` whose first parent is `C` (prior `main` commit, preceded by `B`) and whose second parent is `E` (tip of `feature`, preceded by `D`):
```text
B <--- C <--- M   (HEAD / main)
 \           /
  D <------- E    (feature)
```
```bash
git show HEAD~2     # Resolves to B (M -> first parent C -> first parent B)
git show HEAD^2     # Resolves to E (the 2nd parent of merge commit M)
git show HEAD^2~1   # Resolves to D (2nd parent of M, then back 1 generation)
```
If `HEAD` is a normal single-parent commit (not a merge), `HEAD^2` fails with `fatal: ambiguous argument 'HEAD^2': unknown revision`, whereas `HEAD~2` still succeeds as long as two generations of history exist.

## 6. What is the difference between `git log A..B` and `git log A...B`?
The two-dot (`..`) and three-dot (`...`) range operators express fundamentally different set operations on the commit graph in `git log`:
- **`A..B` (Two dots — Set Difference, $B \setminus A$)**: Lists commits **reachable from `B` and NOT reachable from `A`** (equivalent to `git log B ^A`). It is directional: `main..feature` shows commits on `feature` not yet merged into `main`, whereas `feature..main` shows commits on `main` that `feature` does not yet have.
- **`A...B` (Three dots — Symmetric Difference, $(A \cup B) \setminus (A \cap B)$)**: Lists commits reachable from **either `A` or `B`, excluding commits reachable from both** (all commits down to and below their common ancestor / merge-base are excluded). It is ideal for reviewing everything that diverged between two branches.
```bash
# Commits waiting on feature to be merged into main
git log main..feature --oneline

# Commits on main that feature has not pulled in yet
git log feature..main --oneline

# All diverged commits on BOTH main and feature, tagged '<' (left) or '>' (right)
git log --left-right --oneline main...feature

# Add --cherry-pick to hide commits already cherry-picked across branches
git log --left-right --cherry-pick --oneline main...feature
```
Be careful not to confuse `git log` with `git diff`: in `git diff A..B`, Git compares the two snapshots `A` and `B` directly, whereas `git diff A...B` diffs `merge-base(A, B)` against `B` (showing only what changed on `B` since branching from `A`, just like a pull request diff).

## 7. How do `pre-commit`, `commit-msg`, and `pre-push` hooks differ, and why aren't `.git/hooks/` tracked by Git?
Each of these three client-side hooks guards a distinct stage of the local developer workflow and inspects different inputs:
1. **`pre-commit`**: Fires after `git commit` is invoked, *before* the commit message editor opens. It receives no arguments and should inspect the **staged index** (`git diff --cached`), never unstaged working-tree files, to run fast linters, formatters, or secret scanners. Exiting non-zero aborts before creating any commit object.
2. **`commit-msg`**: Fires *after* the user writes and saves the commit message, receiving the path to the temporary commit message file as `$1`. It validates message policy (such as Conventional Commits syntax or issue ticket references like `JIRA-123`) and aborts if the message fails validation.
3. **`pre-push`**: Fires during `git push` *after* remote refs are checked but *before* any Git objects transfer over the network. It receives the remote name (`$1`) and remote URL (`$2`), plus pushed ref lines (`<local-ref> <local-oid> <remote-ref> <remote-oid>`) on `stdin`, making it well-suited for slower unit test suites or blocking direct pushes to `main`.
```bash
# Lifecycle order during local development:
git commit -m "feat: add cache"   # Runs: pre-commit -> prepare-commit-msg -> commit-msg -> post-commit
git push origin feature/cache     # Runs: pre-push

# Developers can explicitly bypass client-side hooks when needed:
git commit --no-verify -m "wip: save work before switching branches"
```
Git intentionally keeps `.git/hooks/` **untracked** for security: if hooks lived inside tracked files and executed automatically upon `git clone` or `git commit`, cloning an untrusted repository would immediately cause Remote Code Execution (RCE) on the developer's workstation. Because `--no-verify` also bypasses client hooks, treat them as helpful guardrails rather than security enforcement.

## 8. How can a team enforce Git hooks across all developers' machines reliably?
Because `.git/hooks/` is never synced by `git clone` or `git pull`, teams combine explicit local setup tools with server-side verification to make hooks reliable across workstations:
1. **Tracked hooks directory via `core.hooksPath`**: Store executable scripts in a versioned `.githooks/` directory inside the repo and instruct developers (or a repo `make setup` script) to run:
   ```bash
   git config core.hooksPath .githooks
   ```
2. **Husky + `lint-staged` (JavaScript / TypeScript)**: Running `npm install` automatically invokes `"prepare": "husky"` in `package.json`, configuring `core.hooksPath` without manual steps while `lint-staged` scans only staged files:
   ```json
   {
     "scripts": { "prepare": "husky" },
     "lint-staged": { "*.{ts,js}": ["eslint --fix", "prettier --write"] }
   }
   ```
3. **Python `pre-commit` framework (Multi-language)**: Commit `.pre-commit-config.yaml` pinning exact hook versions (`ruff`, `gitleaks`, `conventional-pre-commit`) in isolated virtual environments, then activate with `pre-commit install && pre-commit install --hook-type commit-msg`.
4. **CI and Server-Side Backstops**: Because any developer can pass `--no-verify` or skip installing local hooks, reliable enforcement always duplicates the same checks (linting, Conventional Commit validation, secret scanning) in CI pull-request checks and server-side `pre-receive` hooks.

## 9. Explain Conventional Commits and how they automate Semantic Versioning (SemVer).
Conventional Commits is a lightweight, machine-parseable specification for commit messages structured as `<type>[optional (<scope>)][!]: <description>`, followed by an optional body and footers:
```text
feat(billing): support multi-currency invoices

BREAKING CHANGE: invoice.currency is now a required field.
```
Semantic Versioning (`MAJOR.MINOR.PATCH`) defines strict rules for version increments, and Conventional Commits map commits directly onto those increments:
- **`fix`**: Signals a bug patch and triggers a **`PATCH`** bump (`1.4.2` -> `1.4.3`).
- **`feat`**: Signals a backwards-compatible feature and triggers a **`MINOR`** bump (`1.4.2` -> `1.5.0`).
- **`!` after type/scope OR `BREAKING CHANGE:` footer**: Signals an incompatible API change and triggers a **`MAJOR`** bump (`1.4.2` -> `2.0.0`).
- **`docs`, `refactor`, `test`, `ci`, `chore`**: Non-user-facing maintenance; triggers no version bump on its own.
```bash
# Example automated release sequence analyzed from commits since tag v1.4.2:
# - docs: update README           -> no bump
# - fix(auth): trim trailing space -> PATCH
# - feat(api): add /v2/invoices    -> MINOR (highest wins -> v1.5.0)
npx semantic-release   # Calculates v1.5.0, updates CHANGELOG.md, tags, and publishes
```
Tools like **`semantic-release`** (fully automated CI publishing) and **`release-please`** (maintains a rolling Release PR on `main`) parse commits since the last Git tag, compute the highest required SemVer bump, generate structured release notes grouped by type, tag the release, and publish packages with zero manual versioning edits.

## 10. Compare `--depth 1` (shallow clone) vs `--filter=blob:none` (blobless partial clone).
Both flags shrink massive clone transfers, yet they omit different layers of the Git object database and serve completely different workflows:
- **`git clone --depth 1 <url>` (Shallow Clone)** truncates the **commit history graph**, downloading only the single latest commit, its tree objects, and its blobs (implying `--single-branch` by default). It transfers the bare minimum bytes needed to build `HEAD`, making it ideal for **ephemeral CI/CD runners** that compile, test, and discard the workspace. However, shallow clones break history-dependent commands (`git log`, `git bisect`, `git blame` all stop at depth 1) until you run `git fetch --unshallow`.
- **`git clone --filter=blob:none <url>` (Blobless Partial Clone)** downloads the **entire commit graph and all tree objects**, omitting historical file contents (**blobs**) except those needed for the checked-out `HEAD`. The origin is recorded as a *promisor remote* that lazily fetches missing blobs on demand whenever you inspect an older revision.
- By contrast, **`--filter=tree:0` (treeless clone)** omits trees as well as blobs, fetching both lazily and serving short-lived automation rather than interactive debugging.
```bash
# CI build job: needs only HEAD files, zero history
git clone --depth 1 --single-branch https://github.com/org/monorepo.git

# Developer workstation: full history graph offline, blobs fetched lazily
git clone --filter=blob:none https://github.com/org/monorepo.git
git log --oneline -n 5000     # Instant (uses downloaded commits/trees only)
git blame src/server.go       # Fetches only required historical blobs on demand
git fetch --unshallow         # Converts a shallow clone into a full clone later
```
Choose `--depth 1` for disposable CI pipelines and `--filter=blob:none` for everyday human development on repositories with deep or binary-heavy history.

## 11. How does `git sparse-checkout` (cone mode) help teams working in huge monorepos?
While a blobless clone (`--filter=blob:none`) avoids downloading old file versions, checking out `HEAD` in a 200,000-file monorepo still writes hundreds of thousands of files to disk and forces `git status`, `git diff`, and IDE indexers to traverse massive directory trees.
`git sparse-checkout` solves working-tree bloat by checking out **only the directories you actively work on**, leaving the rest of the repository absent from disk while keeping full Git history intact.
In modern Git (`--cone` mode), patterns are restricted to **whole directory paths** (plus root-level files and ancestor directories along the path). Unlike legacy non-cone mode—which evaluated `.gitignore`-style wildcards against every path in $O(N_{\text{files}} \times N_{\text{patterns}})$ time—cone mode uses $O(1)$ hash-table directory prefix lookups, keeping checkout and status operations instantaneous.
```bash
# Optimal monorepo clone workflow: blobless + sparse cone checkout
git clone --filter=blob:none --no-checkout https://github.com/org/monorepo.git
cd monorepo
git sparse-checkout init --cone
git sparse-checkout set services/payments libs/auth-sdk
git checkout main

# Later, expand workspace to include another service or verify active rules:
git sparse-checkout add services/billing
git sparse-checkout list
```
As a result, a payments engineer only materializes `services/payments` and `libs/auth-sdk` on SSD, cutting disk usage, `git status` latency, and IDE indexing time dramatically.

## 12. What does `git maintenance start` do to keep large repositories fast?
As a repository accumulates thousands of commits, remote branches, and loose objects over weeks of work, routine commands like `git log`, `git fetch`, and `git status` slow down. `git maintenance start` registers the repository in global Git configuration and schedules an OS-native background job (`cron`, `systemd` timers, `launchd`, or Windows Task Scheduler) to run non-blocking optimization tasks automatically:
1. **`prefetch` (hourly)**: Fetches updates from remotes into hidden `refs/prefetch/remotes/*` refs without mutating your `origin/*` tracking branches, so running `git fetch` later downloads almost nothing.
2. **`commit-graph` (hourly)**: Builds and updates `.git/objects/info/commit-graph` containing pre-parsed parent links and topological **generation numbers**, accelerating `git log --graph`, `git merge-base`, and `git bisect` by 10x–50x.
3. **`loose-objects` & `incremental-repack` (daily)**: Consolidates loose objects into packfiles and updates the multi-pack-index (`MIDX`) incrementally in the background without locking the repository during your workday.
4. **`pack-refs` (daily)**: Combines thousands of individual ref files under `.git/refs/` into `.git/packed-refs`.
```bash
cd /path/to/large-repo
git maintenance start                  # Registers repo and installs OS schedule
git config --global --get-all maintenance.repo
git maintenance run --task=commit-graph  # Run a specific task manually if needed
git maintenance stop                   # Unregisters scheduled background jobs
```
Pair `git maintenance start` with `git config core.fsmonitor true` for sub-second `git status` and `git log` performance in large monorepos.

## 13. How do you track the full history of a single function across renames and edits using `git log -L`?
Standard `git log --follow <file>` tracks changes to an *entire file* across renames, forcing you to wade through dozens of unrelated edits to other functions in the same file. `git log -L` focuses exclusively on a **line range** or a **named function**, automatically adjusting line offsets backward through history and following file renames.
Its two forms are:
- **`git log -L <start>,<end>:<file>`**: Traces a specific line range (e.g., lines 40 to 65).
- **`git log -L :<funcname>:<file>`**: Matches `<funcname>` using Git's language-aware `funcname` regular expressions and traces that entire function from its creation to `HEAD`.
```bash
# Track a Python function's full evolution, including diffs (-L implies -p)
git log -L :calculate_shipping:src/orders/pricing.py

# Track lines 120..145 of a Java class across prior renames
git log -L 120,145:src/main/java/com/acme/BillingService.java

# Limit output to the 5 most recent edits of that function
git log -n 5 -L :processRefund:src/refunds.ts
```
Git uses built-in diff drivers for common languages; if a language's function headers are not recognized automatically, map its extension in `.gitattributes` (for example, `*.py diff=python` or `*.rs diff=rust`) so `:funcname:` anchors accurately.

## 14. What is the difference between `git blame -w`, `-M`, and `-C`?
These three `git blame` flags peel away superficial edits so line attribution points to the **original semantic author** instead of whoever indented, reordered, or extracted a block of code:
- **`-w` (Ignore Whitespace)**: Ignores whitespace-only modifications (tabs vs spaces, trailing spaces, or re-indentation inside a newly added `if` or `try` block) when determining which commit last changed a line.
- **`-M` (Detect Intra-File Moves/Copies)**: Detects when lines were moved or copied **within the same file** in a commit (for example, sorting helper functions alphabetically or moving a block above a guard clause) and traces them back to their original commit. You can pass a minimum character threshold such as `-M20`.
- **`-C` (Detect Cross-File Moves/Copies)**: Detects lines moved or copied **from other files**, essential after splitting a large module into smaller files. Repeating `-C` widens how aggressively Git searches:
  - `-C` (once): Checks other files modified in the **same commit**.
  - `-C -C` (twice): Checks all files in the commit that **created** the file.
  - `-C -C -C` (three times): Searches **every commit** in repository history (thorough, though slower on huge histories).
```bash
# Look past indentation changes, intra-file reordering, and cross-file extraction:
git blame -w -M -C -C -L 15,45 src/services/tax_calculator.py

# Combine with an ignore-revs file to also skip formatting-only commits:
git blame -w -M -C --ignore-revs-file .git-blame-ignore-revs src/services/tax_calculator.py
```
Used together, `-w -M -C` reveals true code authorship even through multi-step refactors and module splits.

## 15. What are server-side hooks (`pre-receive`, `update`) and why are they needed even when client-side hooks exist?
Client-side hooks (`pre-commit`, `commit-msg`, `pre-push`) execute on the developer's laptop and **cannot serve as security or compliance boundaries** because anyone can skip them with `git commit --no-verify`, clone without configuring `core.hooksPath`, or craft raw commits with another Git client.
Server-side hooks execute inside the bare repository on the central Git server (`<repo>.git/hooks/`), where clients cannot disable or tamper with them:
- **`pre-receive`**: Runs **once per `git push`**, receiving every updated ref via `stdin` as `<old-oid> <new-oid> <refname>`. Because it runs once for the whole push, a non-zero exit code rejects **every ref in the push atomically**. It is ideal for scanning pushed blobs for leaked secrets, rejecting force-pushes, or requiring GPG-signed commits across the repository.
- **`update`**: Runs **once per pushed branch or tag**, receiving `$1=refname`, `$2=old-oid`, and `$3=new-oid`. Rejecting one ref fails *only that ref* while allowing other refs in the same push to succeed, making it ideal for **per-branch access control** (e.g., permitting pushes to `feature/*` while blocking `release/*` unless the user is a release manager).
```bash
#!/usr/bin/env bash
# Example server-side pre-receive hook: block direct force-pushes to main
while read -r oldrev newrev refname; do
  if [ "$refname" = "refs/heads/main" ]; then
    # If oldrev is not an ancestor of newrev, the push rewrites history!
    if [ "$oldrev" != "0000000000000000000000000000000000000000" ] && \
       ! git merge-base --is-ancestor "$oldrev" "$newrev"; then
      echo "ERROR: Non-fast-forward (force) push to main is forbidden." >&2
      exit 1
    fi
  fi
done
```
On managed cloud platforms (GitHub, GitLab), branch protection rules, rulesets, and push secret scanning fulfill the exact role of `pre-receive` and `update`, while CI webhooks mirror `post-receive`.
