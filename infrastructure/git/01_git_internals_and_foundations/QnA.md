# Questions and Answers: Git Internals and Foundations

## 1. How does Git store data differently from SVN (snapshot model vs delta model)?

Centralized systems such as Subversion (SVN) and CVS model version history as a base version of each file followed by a chronological chain of line-by-line deltas (diffs). Whenever you request revision N of a file in SVN, the server or client has to walk the delta chain from the base version forward (or from HEAD backward) to reconstruct the file state, which makes branch comparisons and multi-revision checkouts computationally expensive and tightly coupled to server storage.

Git models every commit conceptually as a **complete snapshot of the entire project filesystem** at that moment in time. When you create a commit, Git builds a root `tree` object whose nested entries point to `blob` objects representing the exact bytes of every tracked file. If a file did not change between commit A and commit B, Git does **not** duplicate its bytes and does **not** record an empty diff; instead, commit B's tree simply points directly to the exact same immutable blob SHA-1 hash already referenced by commit A's tree. Checking out any historical commit or switching branches only requires reading that single commit's tree hierarchy, making local branch operations near-instantaneous regardless of history depth.

Only later, as an invisible storage optimization during `git gc` or network transfers, does Git compress similar objects using binary deltas inside packfiles (`.pack`), while preserving the full-snapshot abstraction across every user-facing and plumbing command:

```bash
# Inspect commit B's complete root tree snapshot directly
$ git ls-tree -r HEAD
100644 blob e7b75eb8e51d10edbc2983936df89c0df2d987b3	README.txt
100644 blob 55cf26846d810988ddf233d797d285aaabc0b8ab	src/app.js
```

Notice that `git ls-tree -r HEAD` lists every tracked file at its full snapshot hash even if `src/app.js` was last touched 500 commits ago. Because each snapshot is self-contained and content-addressed, Git never needs to replay historical patches to materialize a working tree.
You can verify cross-commit snapshot reuse directly by checking blob hashes across two commits:
```bash
$ git rev-parse HEAD:src/app.js
55cf26846d810988ddf233d797d285aaabc0b8ab
$ git rev-parse HEAD~1:src/app.js
55cf26846d810988ddf233d797d285aaabc0b8ab
```

## 2. Explain the four Git object types (blob, tree, commit, tag) and how they reference each other.

Git stores its entire data model inside `.git/objects/` using exactly four immutable, zlib-compressed, content-addressed object types identified by SHA-1 (or SHA-256) hashes:

1. **Blob (`blob`)**: Stores raw file content bytes (`blob <size>\0<bytes>`). Blobs contain **zero metadata**—no filename, no permissions, and no timestamps. Two identical files anywhere in history share the exact same blob object.
2. **Tree (`tree`)**: Represents a directory listing. Each entry maps `<mode> <type> <hash> <filename>`, where `<type>` is either `blob` (file or symlink) or `tree` (subdirectory). Trees store permissions (`100644`, `100755`, `040000`, `120000`, `160000`) and filenames, decoupling paths from file contents.
3. **Commit (`commit`)**: Wraps a single root `tree` hash along with zero or more `parent` commit hashes (forming a Directed Acyclic Graph), `author` and `committer` identities with UNIX timestamps, optional GPG/SSH signature, and the commit message.
4. **Annotated Tag (`tag`)**: Points to a target `object` (almost always a `commit`), records `type`, `tag` name, `tagger` identity/timestamp, release notes, and an optional cryptographic signature.

Reference hierarchy from top to bottom:
```text
[Annotated Tag] ---> [Commit] ---> [Root Tree] ---> [Subtree] ---> [Blob]
                        |
                        +---> parent [Commit] ---> [Previous Root Tree]
```
You can inspect the type and structured content of every layer directly with `git cat-file`:
```bash
$ git cat-file -t v1.0.0      # tag
$ git cat-file -p HEAD        # prints tree hash, parent hash(es), author, committer, message
$ git cat-file -p HEAD^{tree} # prints modes, types, hashes, and filenames in root directory
```

## 3. What is the Git Staging Area (Index) and why does it exist?

The **Staging Area**—technically named the **Index** and stored on disk as the binary file `.git/index`—is an intermediate tree sitting between your Working Directory and your Local Repository (`HEAD`). It holds the sorted list of tracked paths, file modes, filesystem `stat` cache metadata (`mtime`, `size`, `inode`), and the exact blob SHA-1 hashes that will form the **next commit's root tree**.

Without an Index, every commit would have to indiscriminately snapshot every modified file in your Working Directory (the behavior of `git commit -a` for tracked files). In real software engineering, working trees frequently accumulate unrelated changes simultaneously: a bug fix in `auth.py`, temporary `console.log` debugging statements in `server.js`, and formatting tweaks in `README.md`. The Staging Area lets you curate clean, atomic, single-purpose commits without discarding or stashing your remaining in-progress edits.

It also powers performance and conflict tracking:
- **Stat caching**: By recording `mtime` and file size in `.git/index`, `git status` skips re-hashing thousands of untouched files.
- **Partial staging**: Commands like `git add -p` write a modified slice of a file directly into `.git/objects/` as a new blob and update `.git/index`, leaving the Working Directory untouched.
- **3-way merge staging**: During conflicts, `.git/index` stores up to three versions of a conflicted path simultaneously under stage slots `1` (base), `2` (ours), and `3` (theirs).

```bash
$ git ls-files --stage
100644 e7b75eb8e51d10edbc2983936df89c0df2d987b3 0	README.txt
100644 55cf26846d810988ddf233d797d285aaabc0b8ab 0	src/app.js
```
Notice the stage number `0` indicates a clean, unconflicted entry ready to be written into the next commit's root tree via `git write-tree`.
If you later decide an added file should not belong in the next commit, `git restore --staged <file>` copies the previous entry from `HEAD` back into `.git/index` without modifying your Working Directory.

## 4. What is a branch in Git under the hood?

Under the hood, a branch in Git is nothing more than a **mutable 41-byte plain-text pointer file** (40 hexadecimal SHA-1 characters plus a trailing newline `\n`, or 65 bytes under SHA-256) located inside `.git/refs/heads/`. Unlike Subversion, where creating a branch copies directory trees on a central server, creating a Git branch neither copies files nor duplicates commit history—it simply writes one tiny file containing the hash of the commit where the branch starts.

Because branches are tiny pointers, branching in Git is an $O(1)$ constant-time, zero-bloat operation regardless of repository size. Git knows which branch you are actively advancing by reading `.git/HEAD`, which normally holds a symbolic pointer (`ref: refs/heads/main`). When you run `git commit`, Git creates a new commit pointing to the current branch tip as its `parent`, then overwrites the 41-byte branch file with the new commit hash.

Note that after `git gc` or `git pack-refs`, inactive or numerous branch files may be consolidated into `.git/packed-refs` as a single lookup file, though loose files in `.git/refs/heads/` always take precedence if present:

```bash
$ cat .git/refs/heads/main
bbd4d45e5f6462a080f36096afd9c0677e2aecd9
$ wc -c .git/refs/heads/main
41 .git/refs/heads/main
$ git show-ref --heads
bbd4d45e5f6462a080f36096afd9c0677e2aecd9 refs/heads/main
```

Deleting a branch (`git branch -d feat/old`) only deletes that 41-byte pointer file—any commits reachable exclusively from it remain in `.git/objects/` until reflog expiration and garbage collection.

## 5. What is Detached HEAD state, how do you get into it, and how do you recover if you made commits there?

Normally, `.git/HEAD` holds a symbolic reference pointing to a branch name (e.g., `ref: refs/heads/main`). **Detached HEAD state** occurs whenever `.git/HEAD` contains a **raw commit SHA-1 hash directly** instead of pointing to a local branch reference.

You enter Detached HEAD whenever you check out a target that is not a local branch, including:
- Checking out a specific historical commit: `git checkout 7188928` or `git switch --detach HEAD~3`
- Checking out a tag: `git checkout v1.0.0`
- Checking out a remote-tracking branch directly: `git checkout origin/main`
- Pausing mid-rebase (Git temporarily detaches `HEAD` while replaying commits)

You **can** edit files, stage changes, and create new commits in Detached HEAD state—Git creates normal commit objects and advances the raw SHA-1 inside `.git/HEAD`. However, because no branch file in `.git/refs/heads/` tracks those commits, switching back to `main` (`git switch main`) leaves your detached commits **orphaned** (unreachable from any branch or tag) and eligible for deletion after reflog expiry (30 days by default).

Recovery depends on whether you have already switched away:
```bash
# Case 1: Still in Detached HEAD — create a branch pointing at current HEAD
$ git switch -c rescue-branch

# Case 2: Already switched back to main — locate lost SHA via reflog and create a branch
$ git reflog -n 5
bbd4d45 (HEAD -> main) HEAD@{0}: checkout: moving from 9f8e1a2 to main
9f8e1a2 HEAD@{1}: commit: experimental caching fix
$ git branch rescue-branch 9f8e1a2
```

## 6. Explain the difference between `git diff`, `git diff --staged`, and `git diff HEAD`.

These three commands answer distinct questions by comparing different pairs among Git's **Three Trees** (Working Directory, Index/Staging Area, and `HEAD` commit):

1. **`git diff` (no flags)**: Compares **Working Directory vs. Index**. It shows only **unstaged modifications** to tracked files—changes you made in your editor since your last `git add` (or since checkout if never staged). Untracked files do not appear because they are absent from the Index.
2. **`git diff --staged` (synonym: `git diff --cached`)**: Compares **Index vs. `HEAD`**. It shows **staged changes**—the exact diff that will be recorded if you run `git commit` right now.
3. **`git diff HEAD`**: Compares **Working Directory vs. `HEAD`**. It combines **both staged and unstaged changes** on tracked files into a single unified diff relative to the latest commit.

Consider a file `app.js` committed at `v1`, edited to `v2` and staged with `git add`, then edited further in the editor to `v3` without re-staging:
```bash
$ git diff            # compares v3 (Working Dir) vs v2 (Index) -> shows v2 -> v3
$ git diff --staged   # compares v2 (Index)       vs v1 (HEAD)  -> shows v1 -> v2
$ git diff HEAD       # compares v3 (Working Dir) vs v1 (HEAD)  -> shows v1 -> v3
$ git diff --stat     # prints compact insertion/deletion counts per unstaged file
```
A great habit before committing is running `git diff --staged` to audit strictly what is entering history, independent of unready working-directory experiments shown by `git diff`. If `git diff` and `git diff --staged` both output lines for the same file, `git status -s` displays `MM` (modified in both columns).

## 7. What are Git plumbing vs porcelain commands? Give examples of each.

Git's architecture separates user-facing workflows from low-level database operations using two command categories (terminology borrowed from bathroom fixtures):

- **Porcelain commands** are high-level, human-friendly commands designed for daily developer ergonomics. They provide colorized output, safety prompts, editor integration, and combine multiple internal steps into one invocation. Examples include `git status`, `git add`, `git commit`, `git switch`, `git merge`, `git rebase`, `git log`, and `git pull`.
- **Plumbing commands** are low-level, composable primitives that read and mutate `.git/` objects, the `.git/index`, and `.git/refs/` directly. Their input/output formats are strictly machine-parseable and guaranteed backward-compatible across Git versions, making them ideal for automation scripts, CI tooling, and hooks.

Key plumbing commands paired with their porcelain counterparts:
```bash
# Write raw file into .git/objects/ (like the hashing half of `git add`)
$ git hash-object -w README.txt

# Register blob in .git/index (the index-updating half of `git add`)
$ git update-index --add --cacheinfo 100644,<blob-sha>,README.txt

# Freeze .git/index into tree objects and create commit (the internals of `git commit`)
$ TREE=$(git write-tree)
$ COMMIT=$(printf "feat: plumbing commit\n" | git commit-tree "$TREE" -p HEAD)

# Move branch pointer safely (what `git branch -f` or `git commit` does)
$ git update-ref refs/heads/main "$COMMIT"

# Inspect raw objects and symbolic refs
$ git cat-file -p HEAD
$ git symbolic-ref HEAD
```

## 8. How does Git handle identical files across commits or directories (deduplication)?

Git achieves automatic, zero-configuration deduplication across commits, branches, and directories because its object store is **content-addressed**. Every file's content is stored in a `blob` object whose filename inside `.git/objects/` is the cryptographic hash of `blob <size>\0<raw-content>`, with **zero path, filename, or timestamp metadata embedded inside the blob**.

Suppose you copy a 5 MB logo file `assets/logo.png` into `docs/logo.png`, or suppose 1,000 commits modify `server.go` while leaving `assets/logo.png` untouched:
1. When Git computes the SHA-1 hash of `docs/logo.png`, it arrives at the exact same 40-character digest as `assets/logo.png`.
2. Before writing to `.git/objects/`, Git checks if that hash path already exists. Finding it already on disk, Git **skips writing any new blob object**.
3. The parent `tree` objects for `assets/` and `docs/` simply point to the **same blob SHA-1** under different filenames.

The same deduplication extends recursively to **entire unmodified directory trees**: if commit 2 only modifies `README.txt` and leaves `src/` (containing 400 files) untouched, commit 2's root tree reuses the exact existing `src` subtree SHA-1 hash rather than writing 400 new entries:
```bash
$ git ls-tree HEAD
100644 blob 682f50488bde60ee937c720969418b889e6e8e37	README.txt   # new blob
040000 tree 0fba8723332b01f3323217ed1d2c29e90e2e967a	src          # identical tree SHA as HEAD~1!
```
You can prove this directly by comparing `git rev-parse HEAD:src` and `git rev-parse HEAD~1:src`, which emit the exact same 40-character tree hash.

## 9. What are packfiles and when does Git create them?

Initially, every new blob, tree, commit, and tag created by `git add` or `git commit` is stored as an individual zlib-compressed **loose object** at `.git/objects/<2-hex>/<38-hex>`. While fast for interactive commits, thousands of loose objects waste disk space (each tiny revision of a large file is stored in full rather than as a diff) and degrade filesystem performance.

A **packfile** consolidates loose objects into a single highly compressed binary archive `.git/objects/pack/pack-<hash>.pack` accompanied by a fast binary offset lookup table `.git/objects/pack/pack-<hash>.idx`. Inside the `.pack` file, Git groups similar objects (by path name heuristic and size) and stores older revisions as **reverse binary deltas** against newer full base objects, frequently cutting repository size by 70–95% while keeping `HEAD` fast to check out.

Git creates packfiles automatically in three primary situations:
1. **Manual or automatic garbage collection**: Running `git gc` (or `git maintenance run`), or automatically when loose object counts exceed `gc.auto` (default ~6,700 loose objects).
2. **Network transfers**: `git clone`, `git fetch`, and `git push` generate an on-the-fly packfile stream over HTTP/SSH containing only the missing objects.
3. **Explicit repacking**: Running `git repack -a -d` to consolidate multiple existing packs into one optimized pack.

```bash
$ git count-objects -v   # inspect loose vs packed object counts
$ git gc                 # pack loose objects and prune expired unreachable objects
$ git verify-pack -v .git/objects/pack/pack-*.idx  # inspect base objects and delta chain depths
```
Notice one smart engineering detail inside packfiles: Git stores the **newest** version (`HEAD`) in full and stores older revisions as **reverse deltas** pointing back from newer objects, ensuring checking out `HEAD` requires zero delta reconstruction.
Additionally, `git gc` runs `git pack-refs --all`, consolidating thousands of individual files in `.git/refs/` into `.git/packed-refs` for fast reference resolution.

## 10. Explain the three levels of `git config` (`--system`, `--global`, `--local`) and their precedence.

Git reads configuration settings hierarchically across three primary scopes (plus optional worktree configs and environment variables), with **narrower scopes overriding broader scopes**:

1. **`--system`** (`/etc/gitconfig` on Linux/macOS, or `<GitInstallDir>\etc\gitconfig` on Windows): Lowest precedence. Applies machine-wide across every OS user and repository. Requires administrator/root permissions to edit.
2. **`--global`** (`~/.gitconfig` or `$XDG_CONFIG_HOME/git/config`): Middle precedence. Applies to all repositories owned by the current OS user. Ideal for `user.name`, `user.email`, `init.defaultBranch`, `core.editor`, and personal aliases.
3. **`--local`** (`.git/config` inside a single repository — the default when writing without a scope flag): Highest precedence among the three config files. Applies solely to that repository, overriding global settings (for example, setting a work email only inside work repositories while keeping your personal email globally).

Note: Environment variables such as `GIT_AUTHOR_EMAIL` or `GIT_CONFIG_PARAMETERS` and `-c key=val` CLI flags override even `.git/config`.

You can inspect exact resolved settings and which file defined each key using `--show-origin`:
```bash
$ git config --global user.email "personal@example.com"
$ git config --local  user.email "alice@company.com"

$ git config --show-origin --get-all user.email
file:/home/alice/.gitconfig     personal@example.com
file:.git/config                alice@company.com

$ git config user.email
alice@company.com
```

## 11. What is the difference between a lightweight tag and an annotated tag?

Both tag types pin a memorable human label (such as `v1.4.2`) to a commit without moving like a branch does, but internally they are fundamentally different structures:

- **Lightweight tag** (`git tag v1.4.2-lw`): Creates **no Git object** in `.git/objects/`. It is merely a 41-byte ref file at `.git/refs/tags/v1.4.2-lw` storing the target commit SHA-1 directly—essentially an immutable branch bookmark. It carries no tagger name, no date, no message, and cannot be GPG-signed.
- **Annotated tag** (`git tag -a v1.4.2 -m "Release 1.4.2"`): Creates a **full `tag` object** inside `.git/objects/` storing the target commit SHA-1, object type, tag name, tagger identity (`name <email> timestamp tz`), release notes message, and optional GPG/SSH signature (`-s`), then points `.git/refs/tags/v1.4.2` to that tag object.

Key operational differences:
- Commands like `git describe` ignore lightweight tags by default (requiring `--tags` to include them) and rely on annotated tags for semantic versioning.
- `git push --follow-tags` pushes reachable annotated tags alongside commits while ignoring lightweight tags.

```bash
$ git tag v1.0-lw
$ git tag -a v1.0.0 -m "Production release v1.0.0"

$ git cat-file -t v1.0-lw   # prints: commit (dereferences straight to commit)
$ git cat-file -t v1.0.0    # prints: tag    (points to an annotated tag object)
$ git cat-file -p v1.0.0    # shows object, type, tag, tagger, and release message
```
Best practice: use **annotated tags** for all shared releases and milestones, and reserve lightweight tags for temporary local bookmarks.

## 12. How does `git add -p` work and why is it considered a best practice?

Running `git add -p` (`--patch`) launches an interactive hunk-by-hunk staging session over all **tracked** modified files (note: untracked files must first be added or registered with `git add -N <file>` to appear in patch mode). Git computes the diff between the Working Directory and the Index, splits changes into contiguous context blocks called **hunks**, and prompts you individually for each hunk.

Interactive prompt options include:
- `y` — stage this hunk into the Index
- `n` — skip this hunk (leave it unstaged in the Working Directory)
- `s` — automatically split a large hunk into smaller hunks separated by unchanged lines
- `e` — open the hunk in `$EDITOR` to stage individual lines inside a single contiguous hunk
- `q` — quit immediately, keeping already-staged hunks

```bash
$ git add -p src/app.js
@@ -10,4 +10,6 @@ function startServer() {
   listen(8080);
+  console.log("TEMP DEBUG");
+  enableGracefulShutdown();
 }
(1/1) Stage this hunk [y,n,q,a,d,s,e,?]? e   # edit out TEMP DEBUG, stage only graceful shutdown
```

Why it is a software engineering best practice:
1. **Self-review before committing**: You read every single changed line right before staging, catching accidental `console.log`/`print` statements, hardcoded credentials, or leftover debug flags.
2. **Atomic commits**: When a bug fix and an opportunistic refactor land in the same file, `git add -p` separates them into two clean, focused commits that are easy to review, revert, or cherry-pick independently.

## 13. What happens inside `.git/` when you run `git commit`?

Running `git commit` executes a deterministic sequence of object writes, hook checks, and reference updates inside `.git/` without touching your Working Directory:

1. **Hook & Message Preparation**: Git fires `.git/hooks/pre-commit` (aborting if non-zero). It opens your editor on `.git/COMMIT_EDITMSG` (or reads `-m`), invokes `prepare-commit-msg` and `commit-msg` hooks for validation.
2. **Tree Serialization (`write-tree`)**: Git reads `.git/index` and writes immutable `tree` objects into `.git/objects/` representing the root directory and every changed subdirectory (blobs were already written earlier by `git add`).
3. **Commit Object Creation (`commit-tree`)**: Git constructs a `commit` payload containing the root `tree` hash, the current `HEAD` commit hash as `parent` (or two parents if `.git/MERGE_HEAD` exists), `author` and `committer` headers, and the commit message; hashes the payload (`commit <size>\0...`); zlib-compresses it; and writes it to `.git/objects/<2-hex>/<38-hex>`.
4. **Reference & Reflog Update (`update-ref`)**: Git resolves `.git/HEAD` (e.g., `ref: refs/heads/main`), atomically updates `.git/refs/heads/main` (using a `.lock` file) to contain the new 40-char commit SHA-1, and appends log records to `.git/logs/HEAD` and `.git/logs/refs/heads/main`.
5. **Cleanup & Post-commit**: If merging, Git removes `.git/MERGE_HEAD` and `.git/MERGE_MSG`; finally, it executes `.git/hooks/post-commit`.

```bash
# Verify the newly created commit object and updated branch pointer
$ cat .git/refs/heads/main
bbd4d45e5f6462a080f36096afd9c0677e2aecd9
$ git log -n 1 --stat
```

## 14. Why does Git use SHA-1 (and now migrating to SHA-256) hashes for object IDs?

Git uses cryptographic hashes as object identifiers—not sequential integers like SVN (`r1`, `r2`, `r3`)—for three foundational distributed systems reasons:

1. **Decentralized collision-free naming**: Thousands of developers commit offline simultaneously without coordinating with a central ID server. Cryptographic hashing guarantees globally unique identifiers deterministically from content alone.
2. **Automatic deduplication**: Identical content always hashes to the exact same object path, saving disk space and network bandwidth (`git fetch` only asks for hashes the peer lacks).
3. **Cryptographic integrity (tamper-evidence)**: Because every commit hashes its root tree (which hashes all subtrees and blobs) *and* its parent commit hashes, history forms a **Merkle DAG**. Changing one single byte in an old file alters its blob hash, cascading through every ancestor tree and commit hash all the way to `HEAD`. Silent bit-rot or malicious historical tampering is mathematically detectable (`git fsck`).

**Why Git is migrating to SHA-256 (`--object-format=sha256`)**:
In 2017, researchers demonstrated practical chosen-prefix collision attacks against SHA-1 (SHAttered). Although Git employs a hardened SHA-1 implementation (`sha1dc`) that detects collision-attack artifacts, long-term cryptographic hygiene requires replacing 160-bit SHA-1 with 256-bit **SHA-256** (64-char hex object IDs). Git 2.29+ natively supports SHA-256 repositories and active interoperability tooling (`--object-format=sha256`) to transition the ecosystem safely:

```bash
$ git init --object-format=sha256 modern-repo
$ printf "hello\n" | git -C modern-repo hash-object --stdin
5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03
$ ls -la modern-repo/.git/objects
```
Notice that SHA-256 produces a 64-character hexadecimal digest instead of 40 characters, expanding collision resistance to 128 bits against birthday attacks while keeping the exact same `.git/objects/<2-hex>/<62-hex>` directory sharding layout.
Because SHA-1 and SHA-256 compute completely distinct object IDs, every commit and tree in a repository must agree on a single hash format unless bridged through interoperability mapping tables.

## 15. What is the difference between Author and Committer in a Git commit object?

Every Git `commit` object stores two distinct identity-and-timestamp fields: **`author`** and **`committer`**. While they appear identical when you run `git commit` on your own machine, they represent separate historical facts whenever commits are rewritten, transplanted, or applied from patches:

- **`author`**: The person who originally wrote the code change and the timestamp when they originally authored it.
- **`committer`**: The person (or automated bot) who most recently generated this exact commit object in the repository and the timestamp when that commit object was created.

Common situations where `author` and `committer` differ:
1. **Rebasing (`git rebase`)**: Suppose Alice authored commit `X` on Tuesday, and Bob rebases Alice's branch onto `main` on Thursday. Because commit hashes change during rebase, Git creates a new commit object preserving `author: Alice (Tuesday)` while setting `committer: Bob (Thursday)`.
2. **Cherry-picking (`git cherry-pick`)**: Backporting Alice's bugfix commit onto a release branch keeps Alice as `author` and records the release manager as `committer`.
3. **Applying email patches (`git am`) or GitHub Squash/Rebase merges**: The patch contributor stays `author`, while the maintainer or GitHub merge service becomes `committer`.

Standard `git log` hides `committer` by default; pass `--format=fuller` or `git cat-file -p` to inspect both fields:
```bash
$ git log -n 1 --format=fuller
commit bbd4d45e5f6462a080f36096afd9c0677e2aecd9 (HEAD -> main)
Author:     Alice Dev <alice@example.com>
AuthorDate: Mon Dec 14 09:30:00 2026 +0530
Commit:     Bob Reviewer <bob@example.com>
CommitDate: Mon Dec 14 10:15:00 2026 +0530

    Update README via plumbing
```
