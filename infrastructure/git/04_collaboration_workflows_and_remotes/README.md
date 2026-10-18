# Module 4: Collaboration Workflows, Remotes, and Repository Hygiene

Software engineering is rarely a solo sport. While local Git commits, branches, and reflogs live inside your own `.git` directory, real engineering teams synchronize snapshots across distributed repositories, enforce branch policies, review pull requests, normalize cross-platform files, store large assets, and coordinate simultaneous bug fixes without stepping on each other's toes.

This module bridges local Git mastery with team-scale collaboration: how remotes and refspecs work under the hood, safe syncing and force-pushing (`--force-with-lease`), comparing GitHub Flow, GitFlow, and Trunk-Based Development, pull request merge strategies and stacked PRs, `.gitignore` and `.gitattributes`, Git LFS, SSH/GPG commit signing, `git worktree`, and managing multi-repo dependencies with submodules and subtrees.

---

## 1. Remotes and Tracking Branches

In a distributed version control system (DVCS), there is no special technical distinction between your local clone and a server on GitHub, GitLab, or Bitbucket—every clone holds the full commit graph. A **remote** is simply a named bookmark in `.git/config` pointing to another repository URL.

### 1.1 `origin` vs. `upstream` Conventions

By universal convention:
- **`origin`:** The primary remote repository you cloned from (in a company repo, the shared team repo; in a fork-and-pull workflow, **your personal fork**).
- **`upstream`:** The original canonical repository that your fork was created from (used in open-source and strict-fork workflows so you can pull the latest mainline commits while pushing feature branches to `origin`).

```text
  [ upstream ] (canonical org/project)
       |
       |  git fetch upstream
       v
  [ Local Clone ] <--- git push origin feat/x ---> [ origin ] (your personal fork)
                                                        |
                                                        +--- Open Pull Request ---> [ upstream ]
```

### 1.2 Managing Remotes

```bash
# List configured remotes with fetch and push URLs
$ git remote -v
origin	git@github.com:alice/webapp.git (fetch)
origin	git@github.com:alice/webapp.git (push)

# Add an upstream remote pointing to the canonical project
$ git remote add upstream https://github.com/acme-org/webapp.git

# Inspect detailed tracking and push/pull configuration for a remote
$ git remote show origin
* remote origin
  Fetch URL: git@github.com:alice/webapp.git
  Push  URL: git@github.com:alice/webapp.git
  HEAD branch: main
  Remote branch:
    main tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main (up to date)

# Change remote URL (e.g., switching HTTPS to SSH)
$ git remote set-url origin git@github.com:alice/webapp.git

# Rename or remove a remote
$ git remote rename origin my-fork
$ git remote remove my-fork

# Remove stale remote-tracking branches already deleted on the server
$ git remote prune origin
```

### 1.3 Local Branches vs. Remote-Tracking Branches

A major source of confusion for beginners is conflating `main` with `origin/main`. They are **two completely separate pointers** stored in different namespaces inside `.git/refs/`:

| Branch Type | Internal Ref Path | Editable Locally? | Updated By |
| :--- | :--- | :--- | :--- |
| **Local branch** (`main`) | `.git/refs/heads/main` | Yes (`commit`, `reset`, `merge`) | Local commits, `merge`, `rebase`, `pull` |
| **Remote-tracking branch** (`origin/main`) | `.git/refs/remotes/origin/main` | **No** (read-only cache) | `git fetch`, `git pull`, `git push` |

`origin/main` is **not** a live network connection to GitHub—it is a local read-only snapshot representing where `main` stood on `origin` the **last time** you communicated with the server. If you try to check it out directly (`git checkout origin/main`), Git puts you in **detached HEAD** mode because you cannot commit directly onto a remote-tracking reference.

### 1.4 Upstream Tracking Links (`-u` / `--track`)

Linking a local branch to a remote-tracking branch enables zero-argument `git status`, `git pull`, and `git push`, and tells Git to compute ahead/behind counts automatically:

```bash
# Create & push a new branch while establishing the upstream link (-u = --set-upstream-to)
$ git push -u origin feat/oauth
branch 'feat/oauth' set up to track 'origin/feat/oauth'.

# Link an already existing local branch to a remote-tracking branch
$ git branch -u origin/feat/oauth

# Create a local branch tracking an existing remote branch fetched from origin
$ git switch -c feat/oauth --track origin/feat/oauth
# Or shorthand when local name matches remote name:
$ git switch feat/oauth

# Inspect upstream links and ahead/behind counts across all local branches
$ git branch -vv
* feat/oauth 48c19e2 [origin/feat/oauth: ahead 2] feat: validate PKCE verifier
  main       923dc41 [origin/main: behind 3] chore: initial commit

$ git status -sb
## feat/oauth...origin/feat/oauth [ahead 2]
```

---

## 2. `git fetch` vs. `git pull`

Understanding the difference between `fetch` and `pull` eliminates almost all surprise merge conflicts when syncing with teammates.

```text
  Remote Server (origin)
           |
           |  git fetch origin          <-- Downloads objects & updates origin/main ONLY
           v
  Remote-tracking ref (origin/main)
           |
           |  git merge / git rebase    <-- Integrates origin/main into local main
           v
  Local branch (main) + Working Tree

  [ git pull = git fetch + (git merge OR git rebase) ]
```

### 2.1 Why `git fetch` Is Always Safe

`git fetch` contacts the remote repository, downloads any new commits, trees, blobs, and tags you do not have yet, and advances your **remote-tracking branches** (`origin/main`, `origin/feat/*`).
Crucially:
- It **never** touches your Working Tree or Index.
- It **never** moves your local branches (`main`, `feat/*`).
- It **never** triggers merge conflicts.

You can run `git fetch` at any moment—even with dirty uncommitted work—to inspect what teammates have pushed:

```bash
# Download updates from origin and clean up deleted remote branches
$ git fetch --prune origin

# Inspect commits on origin/main that are NOT yet on your local main
$ git log --oneline main..origin/main
a42c191 (origin/main) fix: patch rate limit off-by-one
88b0e12 feat: add metrics middleware

# Inspect the full diff before integrating
$ git diff main...origin/main
```

Tip: Make pruning automatic on every fetch and pull:
```bash
$ git config --global fetch.prune true
```

### 2.2 `git pull` Modes: Merge vs. Rebase vs. Fast-Forward Only

`git pull` is a compound convenience command: it runs `git fetch` and immediately runs a second integration step on your currently checked-out branch. If your local branch and `origin/<branch>` have **diverged** (both have new commits since their common ancestor), Git must know how to reconcile them:

| Config / Flag | Behavior When Branches Diverge | Resulting Graph |
| :--- | :--- | :--- |
| `git pull --ff-only` (`pull.ff = only`) | Succeeds only if local branch can fast-forward cleanly; **aborts** on divergence | Strictly linear; zero accidental merge commits |
| `git pull --rebase` (`pull.rebase = true`) | Replays your unpushed local commits **on top of** incoming `origin/<branch>` | Clean linear history without noisy "Merge branch 'main'" commits |
| `git pull --no-rebase` (`pull.rebase = false`) | Creates a merge commit tying local work and `origin/<branch>` together | Preserves exact branch topology; creates merge commits on sync |

Modern Git (2.27+) prints a hint and refuses `git pull` on diverged branches unless you configure a default strategy:

```bash
# Recommended Option A (linear feature branches): rebase local unpushed commits on pull
$ git config --global pull.rebase true

# Recommended Option B (strict safety): refuse non-fast-forward pulls so you decide explicitly
$ git config --global pull.ff only
```

When using `pull.ff only`, if `git pull` aborts due to divergence, you calmly choose `git rebase origin/main` or `git merge origin/main` after inspecting `git log --oneline main..origin/main`.

---

## 3. Pushing Safely: Refspecs, `--force-with-lease`, and `--force-if-includes`

### 3.1 How Refspecs Work

A **refspec** defines a mapping between references in a source repository and references in a destination repository using the format:

```text
[+]<src>:<dst>
```

- `<src>`: The reference in the source repository.
- `<dst>`: The reference in the destination repository.
- `+` (optional): Allows non-fast-forward updates (the equivalent of `--force` for that refspec).

When you configure `origin`, Git writes a default **fetch refspec** inside `.git/config`:

```ini
[remote "origin"]
    url = git@github.com:org/webapp.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```

Read this literally: *"Fetch every branch under `refs/heads/*` on `origin` and store it locally under `refs/remotes/origin/*`, overwriting even if history was rebased (`+`)."*

Common `git push` refspec examples:

```bash
# Standard push (src and dst match local branch name)
$ git push origin feat/login

# Push local branch `wip-auth` to a DIFFERENT remote branch name `feat/auth`
$ git push origin wip-auth:feat/auth

# Push a specific local commit hash directly to remote main
$ git push origin 923dc41:refs/heads/main

# Delete a remote branch (modern syntax)
$ git push origin --delete feat/old-experiment

# Delete a remote branch (classic refspec syntax: push "nothing" to dst)
$ git push origin :feat/old-experiment
```

### 3.2 Why `--force` Is Dangerous vs. `--force-with-lease`

After rewriting a personal PR branch locally (with `git commit --amend` or `git rebase -i`), your local history diverges from `origin/feat/x`, so a normal `git push` is rejected:

```bash
$ git push origin feat/x
 ! [rejected]        feat/x -> feat/x (non-fast-forward)
error: failed to push some refs to 'github.com:org/webapp.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart.
```

**Never blindly run `git push --force`!**
`--force` unconditionally overwrites the remote branch pointer with your local commit—even if a teammate pushed new commits to `feat/x` five minutes ago that you haven't even seen! Their commits are silently wiped off the remote branch.

Instead, always use **`--force-with-lease`**:

```bash
$ git push --force-with-lease origin feat/x
```

**How `--force-with-lease` protects you:**
Before overwriting `feat/x` on the server, Git checks: *"Does the remote's `feat/x` currently point to the exact same commit SHA as my local `origin/feat/x`?"*
- If **yes**, nobody else pushed to `feat/x` since your last fetch—the push proceeds safely.
- If **no** (a teammate or CI bot pushed a commit to `feat/x`), the server rejects the push with `stale info`, forcing you to `git fetch` and integrate their changes first.

### 3.3 Going Further: `--force-if-includes`

There is one subtle edge case with `--force-with-lease`: if you have automated background fetching enabled (e.g., an IDE plugin or cron job runs `git fetch`), your local `origin/feat/x` silently advances to match the server even though you never inspected or merged your teammate's commit! `--force-with-lease` would then succeed and overwrite work you never saw.

Git 2.30+ introduced **`--force-if-includes`**, which additionally verifies that the current tip of `origin/<branch>` is recorded in your local branch's reflog as having been integrated before allowing the force-push:

```bash
$ git push --force-with-lease --force-if-includes origin feat/x
```

You can set a handy alias for safe force-pushing:
```bash
$ git config --global alias.pushf "push --force-with-lease --force-if-includes"
```

---

## 4. Branching Workflows

Teams choose a branching strategy based on their deployment cadence, release model, team size, and test automation maturity.

### 4.1 GitHub Flow (Continuous Deployment / Web SaaS)

GitHub Flow is lightweight, fast, and optimized for web applications and services deployed continuously multiple times per day.

```text
main       --- A --------------- M1 ------------ M2 ---> (Always deployable)
                \               /  \            /
feat/login       +--- B --- C -+    \          /
                                     \        /
fix/header                            +-- D -+
```

**Core rules:**
1. Anything on `main` is **always deployable** (passing CI, tested, production-ready).
2. To work on anything new (feature or bug fix), create a descriptive short-lived branch off `main` (`feat/oauth-pkce`, `fix/timeout-retry`).
3. Commit locally and push regularly to `origin`.
4. Open a **Pull Request** early for discussion, automated CI checks, and peer code review.
5. Once approved and green, merge into `main` and deploy immediately (often automatically via CD).

**Best for:** SaaS web apps, microservices, internal tools, and APIs with single production versions.

### 4.2 GitFlow (Versioned / Scheduled Releases)

Introduced by Vincent Driessen in 2010, GitFlow uses two permanent branches (`main` and `develop`) plus three supporting branch types (`feature/*`, `release/*`, `hotfix/*`).

```text
main        --- v1.0 ------------------------- M_rel ------- M_hotfix (v1.1.1) --->
                 |                            /       \     /        \
hotfix/sec       |                           |         +---+          \
                 v                           |                         v
develop     --- D1 --- F1 --- F2 --- M_feat -+--- R1 ---------------- M_back --->
                        \           /       /
feature/ui               +--- C1 --+       /
                                          /
release/1.1                              +--- bugfix ---+
```

**Branch roles:**
- `main`: Holds official tagged production releases only (`v1.0.0`, `v1.1.0`).
- `develop`: Integration branch where completed features meet for the next upcoming release.
- `feature/*`: Branched off `develop`, merged back into `develop`.
- `release/*`: Branched off `develop` when feature-frozen for QA hardening; merged into both `main` (and tagged) and `develop`.
- `hotfix/*`: Branched off `main` for urgent production patches; merged into both `main` and `develop`.

**When GitFlow makes sense:** Packaged enterprise software, mobile apps waiting on App Store review cycles, embedded firmware, or SDKs maintaining multiple supported versions (`v2.x`, `v3.x`) simultaneously.
**When it is overkill:** Continuously deployed SaaS apps—the long-lived `develop` branch and constant double-merges create unnecessary ceremony and merge conflicts.

### 4.3 Trunk-Based Development (TBD)

Trunk-Based Development minimizes branch lifetimes to prevent painful "merge hell" and maximize Continuous Integration velocity.

```text
trunk (main) --- A --- B --- C --- M1 --- D --- E ---> (Protected, CI always green)
                              \   /
short branch (< 1 day)         +F+
```

**Core rules:**
1. All developers integrate into a single shared trunk (`main`) **at least once per day**.
2. Small teams commit tiny, verified changes directly to `main` (or via short-lived branches lasting a few hours, never days).
3. Incomplete multi-week features are merged incrementally behind **Feature Flags** (runtime toggles) or **Branch by Abstraction**, keeping the code inert in production until ready.
4. Release branches (if needed for packaged releases) are cut *from* `main` (`release/2026.12`) and never merged back—fixes land on `main` first and are `cherry-pick`ed onto the release branch.

**Best for:** High-performing agile/DevOps teams with strong automated test suites and CI pipelines.

---

## 5. Pull Request and Code Review Best Practices

### 5.1 Crafting High-Signal Pull Requests

Code review speed and defect detection drop sharply when PRs grow too large:
- **Keep PRs small and focused (< 300–400 changed lines):** Reviewers catch far more bugs in a 150-line focused PR than in a 2,000-line mega-PR. Split refactorings ("prep commit/PR") from behavioral feature changes.
- **Atomic commits:** Each commit should build cleanly, pass tests, and represent one logical unit of change with a clear commit message (e.g., Conventional Commits: `feat:`, `fix:`, `refactor:`, `docs:`).
- **Write helpful PR descriptions:** Summarize *why* the change is needed, *what* changed, how it was tested (commands/screenshots), and any database migrations or rollback risks.
- **Use Draft PRs early:** Open a Draft PR to trigger CI tests and get architecture feedback before investing hours polishing edge cases.

### 5.2 Stacked PRs Strategy (and Git 2.38 `--update-refs`)

When building a large feature (for instance, database schema -> backend service -> REST endpoint -> frontend UI), instead of opening one massive 1,500-line PR, break it into **stacked PRs**:

```text
main <--- feat/1-schema (PR #101) <--- feat/2-service (PR #102) <--- feat/3-api (PR #103)
```

- PR #101 targets `main` (200 lines, reviewed quickly).
- PR #102 targets `feat/1-schema` (250 lines).
- PR #103 targets `feat/2-service` (200 lines).

**Managing stack rebases cleanly with `--update-refs`:**
When a reviewer requests changes on `feat/1-schema`, normally rebasing `feat/3-api` onto updated `main` leaves `feat/2-service` pointing at old commits. Git 2.38+ solves this automatically with `--update-refs`:

```bash
# Enable globally so intermediate branch pointers move together on rebase!
$ git config --global rebase.updateRefs true

# Check out the top of the stack and rebase onto main;
# Git updates feat/1-schema, feat/2-service, and feat/3-api pointers automatically!
$ git switch feat/3-api
$ git rebase main

# Force-push updated stack branches safely
$ git push --force-with-lease origin feat/1-schema feat/2-service feat/3-api
```

### 5.3 PR Merge Strategies Compared

Platforms like GitHub and GitLab offer three strategies when clicking "Merge Pull Request":

| Strategy | How It Integrates PR Commits | History Shape | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Create a Merge Commit** (`--no-ff`) | Keeps all individual PR commits and adds a 2-parent merge commit on `main` | True branching topology | Preserves full context and per-commit history; easy `git revert -m 1` of whole PR | Graph gets noisy with "WIP" / "address review" commits if not cleaned up |
| **Squash and Merge** | Combines all commits from the PR into **one** single commit on `main` | Clean linear `main` (1 commit = 1 PR) | Zero WIP noise on `main`; easy single-commit `git revert`; fast `git bisect` | Loses granular commit history inside PR; **warning:** reusing the source branch afterward causes duplicate conflict traps because Git doesn't know the PR merged—always delete the PR branch after squashing! |
| **Rebase and Merge** | Replays each PR commit cleanly on top of `main` with new SHAs, no merge commit | Linear `main` preserving individual commits | Clean linear history while keeping fine-grained atomic commits | Requires authors to maintain clean commits before merge; harder to revert a multi-commit PR at once |

---

## 6. `.gitignore` and `.gitattributes`

### 6.1 Mastering `.gitignore` Pattern Syntax

`.gitignore` tells Git which **untracked** files should never be staged by `git add .` or reported by `git status`.

| Pattern | Matches |
| :--- | :--- |
| `*.log` | Any file ending in `.log` in any directory |
| `/build/` | Only a `build/` directory at the **same level** as the `.gitignore` file (leading `/` anchors it) |
| `logs/` | Any directory named `logs` anywhere (trailing `/` restricts to directories only, not a file named `logs`) |
| `**/temp/*.tmp` | Any `.tmp` file inside any `temp/` directory at any depth (`**` matches zero or more directories) |
| `doc?.txt` | `doc1.txt`, `docA.txt` (`?` matches one character except `/`) |
| `!important.log` | **Negation:** re-include `important.log` even though `*.log` matched earlier |

**Crucial negation caveat:** If you ignore an entire parent directory (`logs/`), Git stops traversing inside `logs/` for performance, so `!logs/keep.log` will **not** work! You must ignore contents (`logs/*`) instead of the directory itself:

```gitignore
# WRONG: Git never scans inside logs/
logs/
!logs/keep.log

# RIGHT: Ignore everything inside logs/, except keep.log
logs/*
!logs/keep.log
```

### 6.2 Three Scopes of Ignore Files and Debugging

1. **`.gitignore` (Committed in repo):** Shared team rules (build outputs, `node_modules/`, `.env`, `*.pyc`).
2. **`.git/info/exclude` (Local per-repo, not committed):** Personal ignore rules specific to this repo (your custom scratch scripts).
3. **Global excludes (`core.excludesfile`):** Personal OS/IDE files across all repositories (`.DS_Store`, `Thumbs.db`, `.vscode/`, `*.swp`).

```bash
# Configure a global ignore file
$ git config --global core.excludesfile ~/.gitignore_global
```

#### Debugging why a file is ignored (`git check-ignore -v`)
```bash
$ git check-ignore -v debug.log
.gitignore:1:*.log	debug.log
```

#### Untracking an already-tracked file added to `.gitignore`
`.gitignore` **only applies to untracked files**. If `.env` was committed previously, adding `.env` to `.gitignore` will **not** stop Git from tracking changes to `.env`! You must remove it from the Index while keeping the file on disk (`--cached`):

```bash
$ echo ".env" >> .gitignore
$ git rm --cached .env
rm '.env'

$ git status -s
D  .env
 M .gitignore

$ git commit -m "chore: stop tracking .env and ignore it"
```
(Note: Remember that `.env` still exists in *older* commits unless scrubbed via `git filter-repo`.)

### 6.3 `.gitattributes` (Cross-Platform Hygiene, Diffs, and Merges)

While `core.autocrlf` is a per-machine config setting that teammates often misconfigure, **`.gitattributes`** is committed directly into the repository so **every developer and CI runner** gets identical behavior.

#### Normalizing Line Endings (Windows CRLF vs. Linux/macOS LF)
Checking in mixed `\r\n` (CRLF) and `\n` (LF) creates phantom diffs touching every single line of a file and breaks Linux shell scripts (`\r` causes `bash: /usr/bin/env: bad interpreter`).

Best-practice `.gitattributes`:
```gitattributes
# Auto-detect text files and normalize all line endings to LF in the Git object database
* text=auto

# Force LF in the working tree for scripts and config even on Windows
*.sh        text eol=lf
*.py        text eol=lf
Dockerfile  text eol=lf

# Force CRLF in the working tree for Windows-specific scripts
*.bat       text eol=crlf
*.ps1       text eol=crlf

# Explicitly mark binary files so Git never alters bytes or computes text diffs
*.png       binary
*.jpg       binary
*.pdf       binary
*.zip       binary
```

(Note: `binary` is a built-in macro equivalent to `-diff -merge -text`.)

#### Customizing Diffs and Merges in `.gitattributes`
```gitattributes
# Enable language-aware function headers in `git diff` hunk headers (`@@ ... @@ def foo():`)
*.py        diff=python
*.rs        diff=rust

# Suppress huge noisy diffs on generated lockfiles
package-lock.json  -diff
yarn.lock          -diff

# Always keep our branch's version during merges (requires enabling merge driver or custom)
*.min.css   binary
```

If you add `.gitattributes` to an existing repo with messy line endings, renormalize all tracked files cleanly:
```bash
$ git add --renormalize .
$ git status
$ git commit -m "chore: normalize line endings per .gitattributes"
```

---

## 7. Git LFS (Large File Storage)

### 7.1 Why Standard Git Struggles with Large Binaries

Standard Git assumes source files are compressible text where small line diffs delta-compress well. Large binary assets (ML model weights `.safetensors`, `.psd` designs, `.mp4` videos, `.zip` archives, `.wav` audio) break down in standard Git for two reasons:
1. **Poor delta compression:** Changing one pixel or retraining a model changes compressed binary bytes wildly, causing each commit to store near-full copies.
2. **Full history downloads:** Every `git clone` downloads **every historical version** of every huge binary ever committed, bloating a 50 MB project into a multi-gigabyte clone.

### 7.2 How Git LFS Works Under the Hood

**Git LFS** solves this via Git's `clean` and `smudge` filter hooks defined in `.gitattributes`:

```text
  Working Tree (250 MB model.bin)
       |
       |  [git add] ---> LFS clean filter uploads 250 MB binary to LFS server
       v                 & writes 130-byte pointer text into Git Index/Object DB
  Git Object DB (130-byte pointer file)
       |
       |  [git checkout] ---> LFS smudge filter reads pointer & downloads 250 MB
       v                      blob (or pulls from .git/lfs/objects cache)
  Working Tree (250 MB model.bin)
```

Inside the Git commit itself, Git stores only a tiny plain-text pointer file:
```text
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a214614ab2935c943f9e0ff69d22eadbb8f32b1258daaa5e2ca24d17e2393
size 262144000
```

### 7.3 Essential Git LFS Commands

```bash
# 1. Install LFS hooks globally (run once per user machine)
$ git lfs install
Git LFS initialized.

# 2. Track large binary extensions (creates/updates .gitattributes)
$ git lfs track "*.psd" "*.safetensors" "assets/*.mp4"
Tracking "*.psd"
Tracking "*.safetensors"
Tracking "assets/*.mp4"

# 3. Commit BOTH .gitattributes AND your tracked files!
$ git add .gitattributes models/weights.safetensors
$ git commit -m "chore: track model weights with Git LFS"

# 4. Inspect which files in the repo are managed by LFS
$ git lfs ls-files
4d7a214614 * models/weights.safetensors

# 5. Inspect the exact pointer stored in Git rather than the working tree file
$ git show HEAD:models/weights.safetensors
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a214614ab2935c943f9e0ff69d22eadbb8f32b1258daaa5e2ca24d17e2393
size 262144000

# 6. Migrate binaries already accidentally committed into regular Git history into LFS
$ git lfs migrate import --include="*.psd,*.zip" --everything
```

**Important LFS tips:**
- Never forget to commit `.gitattributes`—without it, collaborators won't trigger LFS filters and will commit raw binaries straight into Git!
- Use `GIT_LFS_SKIP_SMUDGE=1 git clone <url>` or `git lfs clone` / `git lfs pull --include="subset/"` in CI when you don't need every gigabyte of binary assets.

---

## 8. Commit Signing (GPG and SSH)

### 8.1 Why Sign Commits?

By default, Git trusts whatever strings you put in `git config`:
```bash
$ git config user.name "Linus Torvalds"
$ git config user.email "torvalds@linux-foundation.org"
```
Nothing in plain Git prevents anyone from forging commits with someone else's name and email. Cryptographic commit signing attaches a digital signature inside the commit object header (`gpgsig`) generated with a private key only you possess, allowing GitHub, GitLab, CI pipelines, and teammates to verify **"Verified"** authorship.

### 8.2 Configuring SSH Commit Signing (Modern Git 2.34+)

Historically, developers had to manage complex GPG keyrings (`gpg --full-generate-key`, `gpg-agent`, key expiration). Since Git 2.34, you can sign commits and tags directly using standard **SSH keys** (`~/.ssh/id_ed25519.pub`)—the exact same key type you already use to authenticate with GitHub/GitLab!

```bash
# 1. Tell Git to use SSH instead of OpenPGP for signing
$ git config --global gpg.format ssh

# 2. Point to your SSH public key (Git delegates signing to ssh-agent / private key)
$ git config --global user.signingkey ~/.ssh/id_ed25519.pub

# 3. Sign all commits and annotated tags automatically
$ git config --global commit.gpgsign true
$ git config --global tag.gpgsign true
```

On GitHub/GitLab, upload your public key **twice** (or mark it as both an **Authentication Key** and a **Signing Key**) in SSH settings so the platform displays the "Verified" badge on signed commits.

#### Verifying SSH signatures locally (`allowedSignersFile`)
Unlike GPG's web-of-trust keyring, SSH requires an explicit mapping of email addresses to trusted public keys so `git log --show-signature` can verify commits locally:

```bash
# Create ~/.ssh/allowed_signers containing:
# alice@example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI...
$ echo "alice@example.com $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers

$ git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers

# Verify signatures locally
$ git log --show-signature -n 1
commit 7f92a11c3e8b...
Good "git" signature for alice@example.com with ED25519 key SHA256:...
Author: Alice Dev <alice@example.com>
```

For organizations requiring GPG (`gpg.format = openpgp`), configure `user.signingkey <KEY_ID>` and `commit.gpgsign true` instead. Hardware security keys (YubiKeys) support both GPG smartcards and FIDO2 SSH keys (`ed25519-sk`).

---

## 9. `git worktree` (Multiple Branches Checked Out Simultaneously)

Suppose you are deep into a large refactor on `feat/checkout` with half-edited files and a running dev server, when a critical production bug drops. Normally you would either:
- Run `git stash push -u`, switch to `main`, fix the bug, switch back, and `git stash pop` (disrupting your editor state and build caches), **or**
- Re-clone the repository into a second folder (wasting disk space and losing visibility into local branches).

**`git worktree`** solves this natively: it lets you attach **multiple separate working directories** to the **same `.git` repository database**, each checked out to a different branch at the same time!

```text
  ~/projects/webapp/             (main worktree: checked out to `feat/checkout`, holds .git/)
  ~/projects/webapp-hotfix/      (linked worktree: checked out to `hotfix/urgent`, shares .git/)
  ~/projects/webapp-review/      (linked worktree: detached at `origin/pr-42`, shares .git/)
```

### 9.1 Practical `git worktree` Commands

```bash
# 1. Create a new linked worktree and a new branch `hotfix/urgent` branched from `main`
$ git worktree add -b hotfix/urgent ../webapp-hotfix main
Preparing worktree (new branch 'hotfix/urgent')
HEAD is now at 923dc41 chore: initial commit

# 2. Or check out an existing branch in a sibling directory
$ git worktree add ../webapp-docs docs/api-v2

# 3. Inspect all active worktrees
$ git worktree list
C:/projects/webapp         48c19e2 [feat/checkout]
C:/projects/webapp-hotfix  923dc41 [hotfix/urgent]
C:/projects/webapp-docs    77b12a0 [docs/api-v2]

# 4. Work inside ../webapp-hotfix, commit, push, then return and remove the worktree cleanly
$ cd ../webapp-hotfix
$ git commit -am "fix: prevent double charge on retry"
$ git push -u origin hotfix/urgent
$ cd ../webapp
$ git worktree remove ../webapp-hotfix

# 5. If you manually deleted a worktree directory with `rm -rf`, clean stale metadata:
$ git worktree prune
```

### 9.2 Key Rules and Caveats

1. **One branch per worktree:** Git refuses to let two worktrees check out the **exact same branch** simultaneously (preventing conflicting updates to the same `refs/heads/<branch>` pointer). For quick read-only inspection or running tests against `main`, pass `--detach`: `git worktree add --detach ../webapp-test main`.
2. **Shared `.git` database:** Commits made in one worktree are immediately visible to all sibling worktrees without fetching or pushing, and `git gc` respects `HEAD` and indexes across *every* linked worktree.
3. **Separate dependencies/ignored files:** Because ignored folders (`node_modules/`, `.venv/`, `target/`) are not tracked in Git, a fresh worktree starts without them—you will need to run `npm ci` or symlink caches if testing inside the new worktree.

---

## 10. Submodules vs. Subtrees

When one repository needs to include source code from another Git repository (such as shared protobuf schemas, internal SDKs, or vendored C libraries), Git offers two built-in mechanisms—and it is vital to understand their trade-offs versus package managers (`npm`, `pip`, `cargo`) or monorepos.

### 10.1 `git submodule` (Pinned Commit Pointer)

A **submodule** embeds a reference to an external repository at an **exact commit SHA**. The parent repository does **not** store the submodule's files; instead:
- `.gitmodules` records the submodule's path and remote URL.
- The parent tree stores a special `160000` (`commit` / gitlink) entry pointing to the exact pinned commit SHA of the sub-repository.

```bash
# Add a submodule into libs/schemas
$ git submodule add git@github.com:org/proto-schemas.git libs/schemas
$ git commit -m "chore: add proto-schemas submodule"

# Cloning a repo that contains submodules (don't forget --recurse-submodules!)
$ git clone --recurse-submodules git@github.com:org/webapp.git

# If you forgot --recurse-submodules on clone, initialize and fetch submodules afterward:
$ git submodule update --init --recursive

# Update a submodule to the latest remote commit and pin the new SHA in the parent repo
$ git submodule update --remote libs/schemas
$ git add libs/schemas
$ git commit -m "chore: bump proto-schemas submodule"
```

**Why teams often dislike submodules:**
- **Detached HEAD trap:** By default, `git submodule update` checks out submodules in **detached HEAD** mode. Developers who edit files inside a submodule without first checking out a branch risk creating orphaned commits.
- **Extra friction for every clone/pull:** Switching branches in the parent repo does *not* automatically update submodule directories unless you pass `--recurse-submodules` (`git switch --recurse-submodules`, `git pull --recurse-submodules`, or configure `submodule.recurse true`).
- **Two-step push hazard:** Pushing the parent repo after updating a submodule without pushing inside the submodule first breaks everyone else's build because the parent points to a commit SHA that doesn't exist on the submodule's remote!

### 10.2 `git subtree` (Merged History Copy)

A **subtree** copies the external repository's actual files and commit history directly into a subdirectory of the parent repository—no `.gitmodules`, no special gitlink entries, and **zero special commands required by collaborators** when cloning or pulling!

```bash
# Add an external repo into libs/schemas (using --squash to keep parent history compact)
$ git subtree add --prefix=libs/schemas git@github.com:org/proto-schemas.git main --squash

# Pull updates from the external repo later
$ git subtree pull --prefix=libs/schemas git@github.com:org/proto-schemas.git main --squash

# Push changes made inside libs/schemas back upstream to the external repo
$ git subtree push --prefix=libs/schemas git@github.com:org/proto-schemas.git feat/new-msg
```

### 10.3 Submodules vs. Subtrees vs. Package Managers / Monorepos

| Criteria | `git submodule` | `git subtree` | Package Registry / Monorepo |
| :--- | :--- | :--- | :--- |
| **How stored in parent** | Pointer to exact commit SHA (`160000`) | Actual files + squashed/merged commits | Versioned package tarball or shared workspace dir |
| **Clone / Pull friction** | High (`--recurse-submodules` needed) | **None** (normal `git clone` / `git pull`) | Standard package install or single repo clone |
| **Pushing edits back upstream** | Direct (inside submodule repo) | Possible (`git subtree push`), slower on large repos | Explicit package publish or atomic monorepo PR |
| **Repository size impact** | Minimal in parent repo | Increases parent repo size | Minimal (`node_modules` ignored) or single repo |
| **Best suited for** | Huge external assets/C++ libs pinned strictly by SHA | Vendored code teams read/edit together with zero tooling friction | Most application dependencies and multi-service orgs |

---

## 11. Hands-On Lab: Fork Syncing, Worktrees, and Safe Force-Pushing

In this hands-on lab, you will simulate a realistic multi-remote collaboration workflow using bare local Git repositories: syncing a forked clone (`origin`) with `upstream`, handling an urgent bug fix in parallel using `git worktree`, and safely force-pushing a rebased PR branch with `--force-with-lease`.

### Step 1: Create simulated `upstream`, `origin` (fork), and local clone

```bash
$ mkdir git-collab-lab && cd git-collab-lab
$ git init --bare -b main upstream.git
$ git clone upstream.git temp-seed && cd temp-seed
$ git config user.name "Maintainer" && git config user.email "maint@org.com"
$ echo "v1.0" > VERSION && git add VERSION && git commit -m "chore: release v1.0"
$ git push origin main
$ cd .. && rm -rf temp-seed

# Create a bare fork (origin.git) mirroring upstream, then clone your fork locally
$ git clone --bare upstream.git origin.git
$ git clone origin.git my-workspace && cd my-workspace
$ git config user.name "Alice Dev" && git config user.email "alice@example.com"
$ git remote add upstream ../upstream.git
$ git remote -v
origin	/tmp/git-collab-lab/origin.git (fetch)
origin	/tmp/git-collab-lab/origin.git (push)
upstream	/tmp/git-collab-lab/upstream.git (fetch)
upstream	/tmp/git-collab-lab/upstream.git (push)
```

### Step 2: Build a feature branch and simulate `upstream` moving ahead

```bash
$ git switch -c feat/search
Switched to a new branch 'feat/search'
$ echo "def search(): pass" > search.py
$ git add search.py && git commit -m "feat: scaffold search module"
$ git push -u origin feat/search
branch 'feat/search' set up to track 'origin/feat/search'.

# Simulate another maintainer merging an unrelated commit into upstream/main
$ git clone ../upstream.git ../teammate && cd ../teammate
$ git config user.name "Bob Dev" && git config user.email "bob@org.com"
$ echo "README v1" > README.md && git add README.md && git commit -m "docs: add README"
$ git push origin main
$ cd ../my-workspace && rm -rf ../teammate
```

### Step 3: Handle an urgent bug fix using `git worktree` without losing context

While your `my-workspace` stays untouched on `feat/search` (even with uncommitted edits!), spin up a temporary worktree for `main`:

```bash
$ echo "# wip notes" >> search.py   # Dirty working tree in my-workspace

$ git fetch upstream
From ../upstream
 * [new branch]      main       -> upstream/main

$ git worktree add -b fix/version ../hotfix-wt upstream/main
Preparing worktree (new branch 'fix/version')
HEAD is now at 6b2d41e docs: add README

$ cd ../hotfix-wt
$ echo "v1.0.1" > VERSION && git commit -am "fix: bump patch version"
$ git push -u origin fix/version
$ cd ../my-workspace
$ git worktree remove ../hotfix-wt
```

Verify your dirty edits in `search.py` inside `my-workspace` were never disturbed:
```bash
$ git status -s
 M search.py
```

### Step 4: Sync fork `main`, rebase `feat/search`, and safely force-push

```bash
# Commit your WIP cleanly and sync local main with upstream/main
$ git commit -am "feat: add search todo note"
$ git switch main
$ git merge --ff-only upstream/main
$ git push origin main

# Rebase your PR branch onto the updated main
$ git switch feat/search
$ git rebase main
Successfully rebased and updated refs/heads/feat/search.

# Inspect what would happen on push: diverged from origin/feat/search!
$ git branch -vv
* feat/search 9e41b02 [origin/feat/search: ahead 2, behind 2] feat: add search todo note
  main        6b2d41e [origin/main] docs: add README

# Safely update your PR branch on origin using --force-with-lease
$ git push --force-with-lease --force-if-includes origin feat/search
To /tmp/git-collab-lab/origin.git
 + 3d10a44...9e41b02 feat/search -> feat/search (forced update)
```

This complete lifecycle—separate `upstream`/`origin` remotes, parallel `git worktree` execution, fast-forward `main` syncing, rebasing onto fresh `main`, and `--force-with-lease --force-if-includes`—forms the daily backbone of professional Git collaboration.
