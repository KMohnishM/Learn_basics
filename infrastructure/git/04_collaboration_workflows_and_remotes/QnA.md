# Q&A: Collaboration Workflows, Remotes, and Repository Hygiene

**1. What is the difference between `git fetch` and `git pull`?**
- `git fetch` contacts the remote repository (`origin`), downloads all new commit, tree, blob, and tag objects, and updates your **remote-tracking branches** (such as `origin/main`).
- Crucially, `git fetch` **never** modifies your Working Tree, Index, or local branches (`main`, `feat/*`), so it can never cause merge conflicts and is always safe to run at any time—even with dirty uncommitted files.
- After fetching, you can inspect incoming changes safely with `git log --oneline main..origin/main` or `git diff main...origin/main` before deciding how to integrate them.
- `git pull` is a two-step compound command: it runs `git fetch` **and immediately** integrates the fetched remote-tracking branch into your currently checked-out local branch.
- That second step is either `git merge` (default in classic Git) or `git rebase` (when passing `--rebase` or configuring `pull.rebase true`).
- Because `git pull` modifies your active local branch and Working Tree, it can trigger merge conflicts immediately if you and a teammate changed overlapping lines.
- Note also that `git fetch --all --prune` fetches every configured remote (`origin` and `upstream`) at once and removes stale remote-tracking branches deleted on the server.
- Experienced developers often prefer running `git fetch --prune` first to review incoming commits, followed by an intentional `git rebase origin/main` or `git merge --ff-only origin/main`.
```bash
git fetch --prune origin              # Safe: downloads updates, prunes deleted remote branches
git log --oneline main..origin/main   # Preview incoming commits before touching local main
git diff main...origin/main           # Review exact file diff introduced remotely
git merge --ff-only origin/main       # Or: git pull --rebase origin main
```

**2. Why is `git push --force-with-lease` much safer than `git push --force`?**
- When you rebase or amend commits on an already-pushed PR branch, your local branch diverges from `origin/<branch>`, causing standard `git push` to reject with `non-fast-forward`.
- Running `git push --force` blindly overwrites the remote branch pointer with your local tip—regardless of what happened on the remote since your last fetch.
- If a teammate or CI automation pushed a new commit (or auto-formatting fix) to that branch ten minutes ago, `git push --force` **silently deletes their commit from the remote branch**.
- `git push --force-with-lease` enforces an optimistic concurrency lock: before updating the remote branch, Git checks whether the remote tip still matches the exact SHA of your local remote-tracking ref (`origin/<branch>`).
- If nobody else pushed to the branch since you last fetched, the lease matches and the force-push succeeds.
- If someone else pushed new work, the remote tip no longer matches your local `origin/<branch>`, so the server rejects the push with `stale info`, preventing accidental data loss.
- You can even specify an explicit expected SHA via `--force-with-lease=<branch>:<expected-sha>` in scripts.
- For maximum safety when IDE background auto-fetching is enabled, combine it with `--force-if-includes` (Git 2.30+), which also verifies the remote tip appears in your local reflog.
- Even with `--force-with-lease`, only force-push branches you own (such as personal PR branches), never shared `main`.
```bash
git push --force origin feat/api                                  # DANGEROUS: blindly overwrites remote
git push --force-with-lease origin feat/api                       # SAFE: checks remote ref hasn't moved
git push --force-with-lease --force-if-includes origin feat/api   # SAFEST: defeats background fetch race
```

**3. Compare GitHub Flow, GitFlow, and Trunk-Based Development — when should a team pick each?**
- **GitHub Flow** maintains one permanent branch (`main`) that is always deployable; developers create short-lived feature branches, open PRs with CI + code review, merge into `main`, and deploy immediately.
- Pick **GitHub Flow** for SaaS web applications, microservices, and APIs practicing continuous deployment with a single live production version.
- **GitFlow** maintains two permanent branches (`main` for tagged production releases and `develop` for integration) alongside `feature/*`, `release/*`, and `hotfix/*` branches.
- Pick **GitFlow** only for versioned packaged software, mobile apps gated by App Store review cycles, embedded firmware, or SDKs supporting multiple parallel major versions (`v1.x`, `v2.x`).
- For continuously deployed web apps, GitFlow's extra `develop` branch and double-merges add ceremony and merge conflict overhead without real benefit.
- **Trunk-Based Development (TBD)** requires everyone to integrate tiny commits into `main` at least daily—either directly (small senior teams) or via ultra-short (<1 day) branches—hiding incomplete work behind **feature flags** or branch-by-abstraction.
- In TBD, if release stabilization branches are needed, they are cut *from* `main` and fixes land on `main` first before being `cherry-pick`ed onto the release branch.
- Pick **TBD** when high-velocity CI/CD teams have strong automated tests and want to eliminate long-lived branch merge hell entirely.
```text
GitHub Flow:  main + short feature PRs + deploy on merge  (Web SaaS / APIs)
GitFlow:      main + develop + release/* + hotfix/*       (Mobile / versioned packages)
Trunk-Based:  main + <1-day PRs + feature flags + CI      (High-cadence DevOps teams)
# Release fix in TBD: fix on main first, then cherry-pick to release branch:
git switch release/2.4 && git cherry-pick <fix-sha-from-main>
```

**4. What is a remote-tracking branch (`origin/main`) and how is it different from a local branch (`main`)?**
- A local branch like `main` is a mutable pointer stored at `.git/refs/heads/main` that advances whenever you run `git commit`, `git merge`, `git rebase`, or `git reset`.
- A remote-tracking branch like `origin/main` is a **local, read-only cache** stored at `.git/refs/remotes/origin/main` representing where `main` pointed on the `origin` server at the moment of your last network sync.
- `origin/main` is **not** a live query over the network—if a teammate pushes to GitHub, your local `origin/main` stays stale until you run `git fetch`, `git pull`, or `git push`.
- You cannot check out `origin/main` to commit directly onto it; running `git switch --detach origin/main` (or `git checkout origin/main`) places you in **detached HEAD** mode.
- Linking your local branch to its remote-tracking counterpart (`git branch -u origin/main` or `git push -u origin main`) enables `git status` and `git branch -vv` to compute ahead/behind commit counts locally without network access.
- When remote branches are deleted on the server after a PR merges, stale `origin/*` references remain cached locally until pruned via `git fetch --prune` or `git remote prune origin`.
- You can also inspect all remote-tracking references explicitly using `git branch -r` or `git show-ref`.
```bash
git branch -vv                        # Shows local branches + [origin/branch: ahead X, behind Y]
git branch -r                         # List all cached remote-tracking branches
cat .git/refs/heads/main              # Local branch SHA
cat .git/refs/remotes/origin/main     # Cached remote-tracking SHA
git fetch --prune                     # Sync remote-tracking refs & remove deleted branches
```

**5. You added a file to `.gitignore` but Git still tracks changes to it — why, and how do you fix it?**
- `.gitignore` rules apply **exclusively to untracked files** (`??` in `git status`); they prevent `git add` from staging new files and suppress untracked noise.
- Once a file has already been staged and committed, its path exists inside the Index (`.git/index`) and `HEAD` tree, so Git continues tracking modifications to it even if you later add its pattern to `.gitignore`.
- To stop tracking the file without deleting your local working copy on disk, remove it from the Index only using **`git rm --cached <file>`** (or `-r --cached <dir>` for a directory).
- Commit that removal alongside your updated `.gitignore` so teammates' clones also untrack the path upon pulling.
- Note an important caveat for teammates: when collaborators pull that commit, Git will delete the file from *their* working directories unless they back it up first (for config files like `.env`, always commit a template `.env.example`!).
- Do not rely on `git update-index --assume-unchanged` for shared config files—that hack is purely local, breaks on branch switches/rebases, and does not stop teammates from modifying the file.
- Also remember that `git rm --cached` only untracks the file from `HEAD` onward—if the file contained a leaked secret, it still exists in older commits and must be purged with `git filter-repo`.
```bash
echo ".env" >> .gitignore
git rm --cached .env                  # Removes from Index, keeps .env on local disk
git add .gitignore
git commit -m "chore: untrack .env and ignore future changes"
git check-ignore -v .env              # Verify matching rule in .gitignore
```

**6. Explain `git worktree` and give a practical scenario where it beats `git stash`.**
- `git worktree` allows you to attach **multiple independent working directories** to a single `.git` repository database, each checked out to a different branch simultaneously.
- All linked worktrees share the same local commit history, objects, remotes, and reflogs—so committing in one worktree makes the commit instantly visible to the others with zero `fetch`/`push` overhead.
- **Practical scenario where it beats `git stash`:** You are halfway through refactoring a feature on `feat/payments` with uncommitted edits, open IDE tabs, and a long-running test suite or dev server compiling in that folder.
- An urgent production bug arrives requiring immediate testing on `main`. Using `git stash` forces you to tear down your dirty working tree, switch branches (invalidating build caches and IDE indices), fix the bug, and pop the stash back later.
- With `git worktree`, you leave `feat/payments` completely untouched and spawn a sibling folder for `hotfix/billing` in one second, fix and push the hotfix there, and delete the temporary worktree afterward.
- Another great use case is side-by-side comparison: checking out a colleague's PR in a `--detach` worktree to run tests or benchmarks while keeping your own branch running in another terminal.
- Remember two rules: you cannot check out the same branch in two worktrees at once (use `--detach` if needed), and linked worktrees start without gitignored folders like `node_modules/`.
- Always remove finished worktrees with `git worktree remove <dir>` (or `git worktree prune` if you deleted the folder manually) so Git releases the branch lock.
```bash
git worktree add -b hotfix/billing ../repo-hotfix main   # New folder + branch from main
git worktree add --detach ../repo-review origin/pr-42    # Read-only PR inspection worktree
git worktree list                                        # View all active worktrees
git worktree remove ../repo-hotfix                       # Clean removal when finished
```

**7. What are the pros and cons of Squash-and-Merge vs Merge Commit vs Rebase-and-Merge on PRs?**
- **Merge Commit (`--no-ff`):** Retains every individual commit from the PR and joins them to `main` via a 2-parent merge commit.
  - *Pros:* Preserves complete branch context and granular commits; trivial to revert an entire multi-commit PR via `git revert -m 1 <merge-sha>`.
  - *Cons:* Graph becomes cluttered with noisy "wip", "fix lint", and "address review" commits if authors do not clean up beforehand.
- **Squash and Merge:** Collapses all commits in the PR into **a single brand-new commit** placed linearly on `main`.
  - *Pros:* Keeps `main` crystal-clean (1 PR = 1 commit), ensures every commit on `main` builds/passes CI, and makes single-commit `git revert` and `git bisect` effortless.
  - *Cons:* Discards granular commit history inside the PR; **trap:** if you keep committing to the same source branch after squashing, future merges hit duplicate conflicts because Git never sees the original PR commits as ancestors of `main`.
- **Rebase and Merge:** Replays every individual PR commit sequentially onto `main` with fresh SHAs and no merge commit.
  - *Pros:* Maintains a strictly linear `main` history while preserving logical multi-commit breakdowns inside big features.
  - *Cons:* Requires authors to craft clean atomic commits prior to merge; harder to revert a 10-commit PR as one unit.
```bash
git merge --no-ff feat/auth    # Merge Commit topology
git merge --squash feat/auth   # Squash (must manually run `git commit` & delete feat/auth)
git rebase main && git merge --ff-only feat/auth  # Rebase and Merge linear history
```

**8. How does Git LFS work under the hood?**
- Standard Git struggles with large binaries (ML weights, videos, `.psd` assets) because delta compression fails on compressed binary formats and every `git clone` downloads all historical versions of every large file.
- **Git LFS (Large File Storage)** intercepts large files via Git's `clean` and `smudge` attribute filters registered in `.gitattributes` (for example `*.safetensors filter=lfs diff=lfs merge=lfs -text`).
- When you run `git add` on an LFS-tracked file, the **`clean` filter** hashes the binary (SHA-256), stages the binary in `.git/lfs/objects/` for upload to a dedicated LFS HTTP server on `git push`, and writes only a tiny **~130-byte text pointer** into Git's object database.
- That pointer records only three fields: the LFS spec version, the `oid sha256:<hash>`, and `size <bytes>`.
- When a teammate runs `git checkout` or `git pull`, the **`smudge` filter** reads the pointer file from Git and transparently fetches the matching binary from the LFS server (or local `.git/lfs` cache) into the Working Tree.
- Consequently, the core Git repository stays tiny and fast to clone, while large binary payloads are downloaded lazily only for the checked-out revisions.
- Crucially, `.gitattributes` must be committed into the repo so every teammate runs the LFS filters; to skip downloading huge binaries in CI when unnecessary, pass `GIT_LFS_SKIP_SMUDGE=1`.
```bash
git lfs install
git lfs track "*.psd" "*.safetensors"     # Updates .gitattributes
git add .gitattributes models/model.safetensors
git show HEAD:models/model.safetensors    # Inspect 3-line pointer stored in Git DB
git lfs ls-files                          # Verify LFS-managed files in current commit
```

**9. What is a Git refspec and how do you interpret `refs/heads/*:refs/remotes/origin/*`?**
- A **refspec** is a mapping rule telling Git how reference names in a remote repository correspond to reference names in your local repository (or vice versa during `git push`).
- Its general syntax is `[+]<src>:<dst>`, where `<src>` is the source ref pattern, `<dst>` is the destination ref pattern, and an optional leading `+` allows non-fast-forward updates (force overwrites).
- In `.git/config`, the default fetch line `fetch = +refs/heads/*:refs/remotes/origin/*` breaks down into three parts:
  - `+`: Allow updating local remote-tracking refs even when history on the remote was rebased or force-pushed.
  - `refs/heads/*` (`<src>`): Match **every branch** on the remote server (`origin`).
  - `refs/remotes/origin/*` (`<dst>`): Store them locally under the read-only remote-tracking namespace `origin/<branch>`.
- Notice how refspecs also support custom subsets (e.g., fetching only a specific release branch or fetching GitHub PR refs via `+refs/pull/*/head:refs/remotes/origin/pr/*`).
- On `git push`, `<src>` is your local ref and `<dst>` is the remote ref—letting you push a local branch to a differently named remote branch (`git push origin my-wip:feat/oauth`) or delete a remote branch by pushing an empty `<src>` (`git push origin :feat/old`).
```bash
git config --get remote.origin.fetch      # +refs/heads/*:refs/remotes/origin/*
git push origin local-branch:remote-branch
git push origin :stale-branch             # Push empty src -> deletes remote branch
git fetch origin +refs/pull/42/head:refs/heads/pr-42  # Fetch specific PR head locally
```

**10. Compare `git submodule` vs `git subtree` — why do teams often dislike submodules?**
- A **`git submodule`** links an external repository at a fixed **commit SHA** (stored as a `160000` gitlink entry in the parent tree alongside `.gitmodules`), keeping the external repository's objects completely separate from the parent repo.
- A **`git subtree`** merges the actual files and commit history of the external repository directly into a subdirectory of the parent repository, with no `.gitmodules` metadata.
- **Why teams frequently dislike submodules:**
  1. **Detached HEAD trap:** `git submodule update` checks out the pinned commit in detached `HEAD` state; developers who edit code inside the submodule without checking out a branch risk losing commits.
  2. **Clone/Pull friction:** Forgetting `--recurse-submodules` on `git clone` leaves empty directories; switching branches or running `git pull` in the parent does *not* automatically sync submodule contents unless `--recurse-submodules` is passed or `submodule.recurse true` is configured.
  3. **Broken-build push hazard:** Committing a bumped submodule SHA in the parent and pushing *without* first pushing inside the submodule leaves teammates pointing at a commit hash that doesn't exist remotely.
- `git subtree` eliminates all three client-side issues (collaborators use normal `git clone` and `git pull`), at the cost of enlarging the parent repository's history and making bidirectional upstream pushes slightly slower.
- For most application codebases, package managers (`npm`, `pip`, `cargo`) or monorepos are preferred over both submodules and subtrees.
```bash
git clone --recurse-submodules git@github.com:org/app.git                     # Submodule clone
git submodule update --init --recursive                                       # Fix forgotten flag
git subtree add --prefix=libs/sdk git@github.com:org/sdk.git main --squash    # Subtree add
git subtree pull --prefix=libs/sdk git@github.com:org/sdk.git main --squash   # Subtree sync
```

**11. How do you configure `git pull` to avoid accidental merge commits (`pull.ff = only` vs `pull.rebase = true`)?**
- When your local branch (`main` or `feat/x`) and `origin/<branch>` both have new commits since diverging, plain `git pull` historically defaulted to creating an automatic `"Merge branch 'main' of ..."` commit.
- Those accidental sync merge commits pollute `git log` with noise and tangle linear commit histories—modern Git actually prints a reconciliation hint and aborts diverged pulls until you pick a mode.
- **`pull.ff = only`** (the safest, most conservative choice): instructs `git pull` to proceed **only** if your local branch can fast-forward cleanly (meaning you have zero unpushed diverged commits).
- If histories diverged under `pull.ff = only`, `git pull` aborts safely so you can inspect `git log --oneline ..@{u}` and choose `git rebase` or `git merge` deliberately.
- **`pull.rebase = true`** (the cleanest workflow for active feature branches): instructs `git pull` to fetch incoming remote commits and automatically replay your unpushed local commits linearly on top of `origin/<branch>`, yielding zero merge commits.
- Bonus tip: enable `rebase.autoStash = true` alongside `pull.rebase = true` if you want Git to stash and restore uncommitted local changes automatically during a pull-rebase.
- Remember you can always override your global default per invocation via `git pull --rebase`, `git pull --ff-only`, or `git pull --no-rebase`.
```bash
git config --global pull.ff only        # Conservative: never creates surprise merges or rebases
# OR for linear feature branch workflows:
git config --global pull.rebase true
git config --global rebase.autoStash true
git pull --ff-only origin main          # Explicit one-off override
```

**12. How do `.gitattributes` and `core.autocrlf` prevent cross-platform Windows/Linux line-ending chaos?**
- Windows defaults to CRLF (`\r\n`) line endings while Linux and macOS use LF (`\n`); unchecked mixing causes phantom full-file diffs in PRs and breaks Linux shell scripts (`\r` causes `bad interpreter` errors).
- `core.autocrlf` is a **local per-developer** setting (`true` on Windows converts LF->CRLF on checkout and CRLF->LF on commit; `input` on macOS/Linux converts CRLF->LF on commit only). Relying solely on `core.autocrlf` fails whenever one teammate misconfigures it.
- **`.gitattributes`** solves this reliably because it is **committed inside the repository** and overrides individual developers' `core.autocrlf` guesses uniformly across Windows, macOS, Linux, and CI runners.
- Adding `* text=auto` tells Git to detect text files and store canonical **LF** endings inside the Git object database regardless of OS.
- Explicit rules such as `*.sh text eol=lf` ensure shell scripts check out with LF even on Windows (e.g., for WSL/Docker mounts), while `*.bat text eol=crlf` preserves CRLF for Windows batch scripts, and `*.png binary` stops Git from corrupting binary bytes.
- After adding `.gitattributes` to an existing repo, run `git add --renormalize .` and commit to fix legacy line endings across all tracked files cleanly.
```gitattributes
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
*.png binary
```
```bash
git add --renormalize .
git commit -m "chore: normalize line endings per .gitattributes"
```

**13. How do you sync a forked repository with the original `upstream` repo?**
- In a fork workflow, `origin` points to **your personal fork**, while the original project repository should be registered once under a second remote named **`upstream`**.
- Verify your remotes with `git remote -v`; if `upstream` is missing, add it with `git remote add upstream <canonical-repo-url>`.
- To pull changes from the original repository into your local `main`, first download `upstream`'s latest branches without touching local files using `git fetch upstream`.
- Switch to your local `main` branch (`git switch main`) and fast-forward or merge `upstream/main` into `main` (`git merge --ff-only upstream/main`).
- Never commit directly onto `main` in a fork—keeping `main` strictly clean guarantees `upstream/main` always fast-forwards with zero conflicts!
- Finally, push the updated `main` up to your personal fork (`git push origin main`) and rebase any open feature branches onto the fresh `main` (`git switch feat/x && git rebase main`).
- If you accidentally committed directly to your fork's `main`, create a feature branch at that commit first (`git branch feat/accidental`), reset `main` to `upstream/main`, and force-push `main` to `origin`.
```bash
git remote add upstream https://github.com/org/project.git
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
git switch feat/x && git rebase main    # Keep PR branch up to date with upstream
```

**14. Why should teams sign commits (SSH or GPG) and how does SSH signing work in modern Git?**
- Git's `user.name` and `user.email` fields are completely unverified plaintext strings—anyone can configure `git config user.email "cto@company.com"` and push forged commits unless commit signing is enforced.
- Cryptographic signing embeds a signature inside the commit object (`gpgsig` header) created using a private key controlled solely by the author, allowing GitHub, GitLab, and CI policies to verify **"Verified"** identity and block unsigned commits on protected branches.
- Since **Git 2.34**, teams no longer need complex GPG keyrings: you can sign commits and tags using standard **SSH keys** (`~/.ssh/id_ed25519.pub`) already used for Git authentication (or hardware FIDO2 `ed25519-sk` keys).
- Enable it globally with three settings: `gpg.format = ssh`, `user.signingkey = ~/.ssh/id_ed25519.pub`, and `commit.gpgsign = true` (plus `tag.gpgsign = true`).
- Upload your public key to GitHub/GitLab as a **Signing Key** (separate from your Authentication Key) to display the platform "Verified" badge.
- Locally, configure `gpg.ssh.allowedSignersFile` mapping `<email> <public-key>` so `git log --show-signature` verifies teammate signatures without GPG.
```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
git log --show-signature -n 1
```

**15. What are stacked PRs and how do you manage them cleanly with Git?**
- **Stacked PRs** break a large feature (e.g., 1,200 lines spanning schema -> service -> API -> UI) into a linear dependency chain of small, focused pull requests (`pr-1-schema` -> `pr-2-service` -> `pr-3-api`).
- Each branch targets the branch immediately below it rather than `main` directly, keeping each PR under ~300 lines so reviewers give faster, higher-quality feedback and you keep coding without waiting for PR #1 to merge.
- The historical pain point of stacked PRs was cascading rebases: if review feedback changed `pr-1-schema`, you had to manually rebase `pr-2-service` onto `pr-1-schema`, then `pr-3-api` onto `pr-2-service`.
- Modern **Git 2.38+** eliminates that manual toil with **`git rebase --update-refs`** (or `git config --global rebase.updateRefs true`).
- When you check out the top branch (`pr-3-api`) and run `git rebase main` (or `git rebase -i` to fix a commit in `pr-1-schema`), Git detects every intermediate branch pointer (`pr-1-schema`, `pr-2-service`) along the chain and **updates all of them in one single rebase**!
- Afterward, push all updated stack branches safely in one command with `git push --force-with-lease --force-if-includes origin pr-1-schema pr-2-service pr-3-api`.
- Once `pr-1-schema` merges into `main`, change PR #2's base branch from `pr-1-schema` to `main` on GitHub/GitLab and rebase the remaining stack onto `main`.
- Keep stacks shallow (2–4 PRs max) and make each layer compile and pass unit tests independently so reviewers can approve bottom-up without blocking.
```bash
git config --global rebase.updateRefs true
git switch pr-3-api
git rebase main                        # Automatically updates pr-1-schema, pr-2-service, pr-3-api!
git push --force-with-lease --force-if-includes origin pr-1-schema pr-2-service pr-3-api
```
