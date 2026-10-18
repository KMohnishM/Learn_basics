# Module 1: Git Internals and Foundations

Most engineers learn Git by memorizing a handful of surface-level commands: `git add`, `git commit`, `git push`, `git pull`. That approach works right up until something unexpected happens—a detached `HEAD`, a botched rebase, a mysteriously lost commit, or a repository bloated by a stray binary file. When you understand Git as a **content-addressable filesystem** with a simple directed acyclic graph (DAG) layered on top, every command stops feeling like magic and becomes completely predictable.

This module builds your mental model from the storage layer upward. First, you will learn why Git was invented and how its snapshot architecture differs fundamentally from older version control systems. Next, you will examine the Three Trees, dissect the `.git/` directory byte by byte, construct Git objects manually with low-level plumbing commands, trace references and packfiles, and finally map those internals directly onto the daily porcelain workflow.

---

## 1. Why Git Exists and Distributed Version Control

### Historical Context and Design Goals

In 2005, the Linux kernel community lost free access to BitKeeper, the proprietary distributed version control system (DVCS) it had used since 2002. Existing open-source tools—most notably CVS and Subversion (SVN)—could not handle the Linux kernel's scale, patch velocity, or decentralized maintainer hierarchy. Linus Torvalds designed Git in roughly two weeks around five strict engineering requirements:

1. **Speed**: Operations like branching, diffing, and viewing history had to execute locally in milliseconds rather than making network round-trips.
2. **Simple, Transparent Architecture**: Every state transition should rest on clean, composable data structures rather than complex server-side databases.
3. **Strong Support for Non-Linear Development**: Thousands of independent contributors working simultaneously on divergent topic branches required fast merging and cheap branching.
4. **Fully Distributed Topology**: Every developer clone had to be a complete, self-sufficient backup of the full project history, eliminating single points of failure.
5. **Scale**: The system needed to manage tens of thousands of files and hundreds of thousands of commits efficiently.

### Centralized VCS (CVS, SVN) vs. Distributed VCS (Git, Mercurial)

In a **Centralized Version Control System (CVCS)** such as Subversion (SVN) or CVS, a single central server holds the authoritative repository and complete commit history. Developer workstations check out only a single working snapshot (usually the latest revision).

```text
CENTRALIZED VCS (SVN / CVS)
===========================
                 +--------------------------+
                 |   Central VCS Server     |
                 |  [Rev 1 -> Rev 2 -> R3]  |
                 +--------------------------+
                    /          |           \
           Network /   Network |    Network \
                  v            v             v
          +-----------+  +-----------+  +-----------+
          | Dev A     |  | Dev B     |  | Dev C     |
          | (Working  |  | (Working  |  | (Working  |
          |  Copy R3) |  |  Copy R3) |  |  Copy R3) |
          +-----------+  +-----------+  +-----------+
```

Consequences of the centralized model:
- **Network dependency**: Committing, inspecting history (`svn log`), creating branches, and comparing revisions require network access to the central server.
- **Single point of failure**: If the central server's disk corrupts without backups, project history is lost.
- **Expensive branching**: In SVN, creating a branch copies directory trees on the server, discouraging frequent experimental branches.

In a **Distributed Version Control System (DVCS)** such as Git or Mercurial, cloning a repository downloads the **entire object database and full commit history** onto the developer's local machine.

```text
DISTRIBUTED VCS (Git)
=====================
                 +--------------------------+
                 |   Shared Remote (Origin) |
                 |  [Full Repo + History]   |
                 +--------------------------+
                    ^          ^           ^
         push/fetch |          |           | push/fetch
                    v          v           v
          +-----------+  +-----------+  +-----------+
          | Dev A     |  | Dev B     |  | Dev C     |
          | [Full DB] |  | [Full DB] |  | [Full DB] |
          | [Working] |  | [Working] |  | [Working] |
          +-----------+  +-----------+  +-----------+
```

Consequences of the distributed model:
- **Offline capability**: Commits, diffs, logs, branches, and merges run entirely against local disk storage at native I/O speed.
- **Built-in redundancy**: Every clone holds a cryptographically verified replica of the entire history.
- **Flexible collaboration workflows**: Teams can use a central hub (GitHub/GitLab), hierarchical lieutenant trees (Linux kernel), or peer-to-peer fetches without changing the underlying tool.

### Snapshot Model vs. Delta-Based Model

The single most important conceptual distinction in Git is **how versions are modeled**.

Traditional systems like CVS, Subversion, and Perforce store changes as **file-level deltas (diffs)**. They track a base version of each file and store a list of line-by-line patches applied over time:

```text
DELTA-BASED VCS (SVN / CVS)
===========================
File A: [Base v1] ---> (+delta 1) ---> (+delta 2) ---> (+delta 3)
File B: [Base v1] ---> (+delta 1) --->  (unchanged) ---> (+delta 2)
File C: [Base v1] ---> (unchanged) ---> (+delta 1) ---> (unchanged)
         Rev 1           Rev 2            Rev 3           Rev 4
```

To reconstruct `File A` at Revision 4 in a delta-based system, the VCS must start from the base and sequentially apply every intervening delta (or reverse deltas from HEAD). Checking out or comparing two distant branches becomes computationally expensive.

Git, conceptually, **does not store data as a series of file changesets**. Instead, Git models every commit as a **complete snapshot of the entire project filesystem** at that point in time. To avoid wasting disk space when files do not change between commits, Git simply **links the new snapshot directly to the existing identical file object** stored previously.

```text
SNAPSHOT-BASED VCS (Git Conceptual Model)
=========================================
Commit 1          Commit 2          Commit 3
--------          --------          --------
[Tree 1]          [Tree 2]          [Tree 3]
  |-- File A (v1)   |-- File A (v2)   |-- File A (v2) --+ (points to same object)
  |-- File B (v1)   |-- File B (v1)   |-- File B (v1) --+
  |-- File C (v1)   |-- File C (v1)   |-- File C (v2)
        ^                 |                 |
        +-----------------+ (reuses v1) ----+
```

Note the deliberate word *conceptually*: at the object-model level, every commit points to a full directory tree of complete file snapshots, meaning checking out any arbitrary commit in history is an immediate lookup rather than a chain of delta reconstructions. Later, when Git writes **packfiles** during garbage collection (`git gc`), it applies binary delta compression under the hood strictly as a storage optimization (covered in Section 6), while preserving the snapshot abstraction everywhere in the user and plumbing interfaces.

---

## 2. The Three Trees (States)

To work fluently with Git, you must keep track of three distinct "trees" (collections of files and directory hierarchies) that exist inside every local repository:

```text
+-----------------------+     git add      +-----------------------+    git commit    +-----------------------+
|   Working Directory   | ---------------> |   Staging Area        | ---------------> |   Local Repository    |
|   (Working Tree)      |                  |   (Index: .git/index) |                  |   (.git/objects+refs) |
+-----------------------+                  +-----------------------+                  +-----------------------+
           ^                                          |                                          |
           |             git restore <file>           |                                          |
           +<-----------------------------------------+                                          |
           |                                                                                     |
           |                     git restore --staged <file> (copies HEAD -> Index)              |
           |                                          +<-----------------------------------------+
           |                                                                                     |
           |             git switch / git checkout / git restore --source=HEAD                   |
           +<------------------------------------------------------------------------------------+
```

### 1. The Working Directory (Working Tree)

The Working Directory is the sandbox on your OS filesystem containing the checked-out files you open, edit, compile, and delete in your editor. Every file in the Working Directory falls into one of two categories from Git's perspective:
- **Tracked**: Files that were present in the last snapshot (`HEAD`) or have been staged in the Index. They can be unmodified, modified, or deleted.
- **Untracked**: Files present on disk that do not exist in the Index or `HEAD` (and are not ignored by `.gitignore`).

### 2. The Staging Area (The Index)

The Staging Area—technically called the **Index** and stored as a binary file at `.git/index`—is a draft buffer representing **the exact snapshot that the next commit will record**.

When you initialize or clone a repository and check out `main`, Git populates both the Index and the Working Directory with the snapshot pointed to by `HEAD`. When you modify `server.go` in your editor, only the Working Directory changes; `.git/index` still points to the old version of `server.go`. Running `git add server.go` does two things immediately:
1. Hashes and writes the updated file contents into `.git/objects/` as a compressed blob object.
2. Updates the entry for `server.go` inside `.git/index` with the new blob's SHA-1 hash, file mode, size, and filesystem `stat` metadata (`mtime`, `ctime`, `inode`).

Why does Git have an Index at all? Because developers rarely make clean, single-purpose edits on disk. While fixing a bug in `auth.py`, you might also notice and fix a typo in `README.md` and add temporary debug prints in `config.py`. The Index lets you craft clean, atomic commits by selectively staging only `auth.py` (or even individual hunks inside `auth.py` via `git add -p`) without committing work-in-progress edits sitting in your Working Directory.

### 3. The Local Repository (`.git/objects` + `refs`)

The Local Repository is the permanent, immutable object database inside `.git/`. When you run `git commit`:
1. Git converts the current contents of `.git/index` into a hierarchy of **tree objects**.
2. Git creates a **commit object** pointing to the root tree, the current `HEAD` commit as its parent, author/committer metadata, and your commit message.
3. Git advances the branch reference file (for example, `.git/refs/heads/main`) so it contains the newly created commit's SHA-1 hash.

At the moment right after `git commit` completes cleanly (assuming everything modified was staged), **all three trees match identically**: `HEAD`, the Index, and the Working Directory contain the exact same file versions.

### Data Flow Between the Three Trees

Understanding commands as movements between the three trees eliminates guesswork:

- **`git add <file>`**: Working Directory -> Index (writes blob to object store, updates Index pointer).
- **`git commit`**: Index -> Local Repository (`HEAD`) (creates tree + commit objects, advances current branch ref).
- **`git restore --staged <file>`** (or `git reset HEAD <file>`): Local Repository (`HEAD`) -> Index (resets staged change without altering Working Directory).
- **`git restore <file>`** (or `git checkout -- <file>`): Index -> Working Directory (overwrites unstaged edits in Working Directory with what is currently in the Index; irreversible for unstaged data!).
- **`git restore --source=HEAD --staged --worktree <file>`**: Local Repository (`HEAD`) -> Index AND Working Directory.

---

## 3. Inside the `.git/` Directory

Every non-bare Git repository stores its entire brain inside a single hidden directory named `.git/` at the project root. Deleting `.git/` turns a versioned repository back into an ordinary folder of files; backing up `.git/` preserves the complete project history.

Let us initialize a fresh repository and inspect what Git creates immediately:

```bash
$ mkdir demo-internals && cd demo-internals
$ git init -b main
Initialized empty Git repository in /tmp/demo-internals/.git/

$ ls -la .git
total 24
drwxr-xr-x 1 user group   0 Dec 14 09:00 .
drwxr-xr-x 1 user group   0 Dec 14 09:00 ..
-rw-r--r-- 1 user group  21 Dec 14 09:00 HEAD
-rw-r--r-- 1 user group 130 Dec 14 09:00 config
-rw-r--r-- 1 user group  73 Dec 14 09:00 description
drwxr-xr-x 1 user group   0 Dec 14 09:00 hooks
drwxr-xr-x 1 user group   0 Dec 14 09:00 info
drwxr-xr-x 1 user group   0 Dec 14 09:00 objects
drwxr-xr-x 1 user group   0 Dec 14 09:00 refs
```

Once you stage files, make commits, add remotes, or run merges, additional state files appear inside `.git/`. Here is the complete anatomy of every critical file and directory:

### Core Files and Directories in `.git/`

- **`.git/HEAD`**: A tiny text file indicating what you currently have checked out. Normally it holds a **symbolic reference** to a branch:
  ```bash
  $ cat .git/HEAD
  ref: refs/heads/main
  ```
  When you check out a commit hash or tag directly (detached `HEAD`), `.git/HEAD` contains a raw 40-character hexadecimal SHA-1 hash instead of `ref: ...`.

- **`.git/config`**: The repository-local INI-format configuration file. It overrides global (`~/.gitconfig`) and system (`/etc/gitconfig`) settings. It stores core repository flags (`bare`, `filemode`, `ignorecase`), remote URLs (`[remote "origin"]`), fetch refspecs, and branch tracking relationships (`[branch "main"]`):
  ```ini
  [core]
      repositoryformatversion = 0
      filemode = true
      bare = false
      logallrefupdates = true
  ```

- **`.git/description`**: A plain text file containing a human-readable repository description, unused by modern Git CLI commands except legacy web viewers like `gitweb`.

- **`.git/hooks/`**: Contains client-side and server-side executable hook scripts triggered at lifecycle events (`pre-commit`, `prepare-commit-msg`, `commit-msg`, `post-commit`, `pre-push`, `pre-rebase`, `post-merge`). By default, Git populates this folder with inactive `.sample` scripts; removing the `.sample` suffix and setting executable permissions (`chmod +x`) activates a hook.

- **`.git/info/`**: Houses auxiliary metadata, most importantly **`.git/info/exclude`**. It follows identical syntax to `.gitignore` and prevents matching untracked files from being staged or shown in `git status`, **without being tracked or shared in the repository**. Use `.git/info/exclude` for personal IDE artifacts or local scratch notes that do not belong in the team's `.gitignore`.

- **`.git/objects/`**: The content-addressable object database storing every blob, tree, commit, and annotated tag ever created in this repository.
  - Loose objects reside under two-character hexadecimal subdirectories: `.git/objects/ab/cdef1234...` (the first 2 characters of the SHA-1 hash form the directory name, preventing filesystem performance degradation from having tens of thousands of files in a single directory; the remaining 38 characters form the filename).
  - **`.git/objects/pack/`**: Stores compressed binary packfiles (`.pack`) and their fast-lookup offset index files (`.idx`) created by `git gc` or received during `git fetch`/`git clone`.
  - **`.git/objects/info/`**: Holds auxiliary object-store hints such as `alternates` (paths to shared object databases on disk) and `packs` manifests.

- **`.git/refs/`**: Stores human-readable pointers (references) to commit hashes (and tag objects).
  - **`.git/refs/heads/`**: Local branch pointers. Each branch `feature/auth` is a file at `.git/refs/heads/feature/auth` containing 41 bytes (40-char SHA-1 + `\n`).
  - **`.git/refs/tags/`**: Local tag pointers (both lightweight tags pointing directly to commits and annotated tags pointing to tag objects).
  - **`.git/refs/remotes/`**: Remote-tracking branch pointers synchronized during `git fetch` or `git pull` (e.g., `.git/refs/remotes/origin/main`). Never modified by local commits directly.

- **`.git/index`**: Created on your first `git add`. A structured binary cache storing the sorted list of staged file paths, file permissions, timestamps (`mtime`/`ctime`), file size, stage number (0 for normal files, 1/2/3 during merge conflicts), and each file's blob SHA-1 hash. Inspect it human-readably with `git ls-files --stage`.

- **`.git/COMMIT_EDITMSG`**: A temporary file containing the most recent commit message edited by your text editor during `git commit` or `git commit --amend`. If a commit aborts (for example, due to a failing `commit-msg` hook or empty message), your drafted message often remains recoverable here.

- **`.git/ORIG_HEAD`**: Automatically written right before potentially destructive or history-rewriting operations (`git reset`, `git merge`, `git rebase`, `git am`). It captures the previous `HEAD` commit SHA-1 so you can immediately undo an unwanted merge or reset with `git reset --hard ORIG_HEAD`.

- **`.git/logs/`**: Stores **reflogs** (`.git/logs/HEAD`, `.git/logs/refs/heads/main`), append-only local audit trails tracking every time `HEAD` or a branch pointer moved, enabling recovery of unreachable commits for at least 30–90 days by default.

- **Transient operation state files**: When a multi-step command pauses on conflicts, Git tracks state in `.git/MERGE_HEAD`, `.git/MERGE_MSG`, `.git/CHERRY_PICK_HEAD`, or the `.git/rebase-merge/` directory until you `--continue` or `--abort`.

---

## 4. The Git Object Model (Content-Addressable Filesystem)

At its core, Git is not a version control system—it is a **content-addressable key-value database** wrapped in a version control interface. Whenever you hand Git a piece of data, it computes a cryptographic hash (traditionally 160-bit **SHA-1**, rendered as 40 hexadecimal characters; Git 2.29+ also supports **SHA-256** via `git init --object-format=sha256`), compresses the payload with **zlib**, and writes it to `.git/objects/`.

Every object stored in `.git/objects/` follows an exact binary framing before compression:

```text
<object-type> <byte-size>\0<raw-content>
```

Because the hash depends strictly on the header and raw content:
- Identical content **always** produces the exact same 40-character object ID anywhere in the world.
- Changing a single bit anywhere in a file, directory tree, parent pointer, timestamp, or commit message alters the hash completely (avalanche effect), making history **cryptographically tamper-evident**.

Git defines exactly **four object types**:

```text
+-------------------------------------------------------------------------+
|                        GIT OBJECT GRAPH (DAG)                           |
|                                                                         |
|   [Annotated Tag] ---> [Commit 2] ---> [Root Tree 2]                    |
|     "v1.0.0"             |               |-- README.txt -> [Blob B3]    |
|     tagger: Alice        | parent        |-- src/       -> [Subtree]    |
|                          v                                   |          |
|                        [Commit 1] ---> [Root Tree 1]         |          |
|                          author: Alice   |-- README.txt -> [Blob B1]    |
|                                          |-- src/       -> [Subtree] ---+
|                                                             (reused!)   |
|                                                              |          |
|                                                              v          |
|                                                     app.js -> [Blob B2] |
+-------------------------------------------------------------------------+
```

### 1. Blob (`blob`)

A **blob** (binary large object) stores the raw bytes of a single file. Crucially, a blob contains **no filename, no directory path, no file permissions, and no timestamps**—purely content.

If `docs/intro.txt` and `backup/copy.txt` contain the exact same bytes `"version 1 content\n"`, Git stores **one single blob** in `.git/objects/` and both directory trees simply point to that same SHA-1 hash.

Header format: `blob 18\0version 1 content\n` (18 bytes excluding the header).

You can verify how Git computes this hash using standard hashing or `git hash-object`:

```bash
$ printf 'version 1 content\n' | git hash-object --stdin
e7b75eb8e51d10edbc2983936df89c0df2d987b3
```

Adding `-w` actually writes the compressed object to `.git/objects/e7/b75eb8e51d10edbc2983936df89c0df2d987b3`.

### 2. Tree (`tree`)

A **tree** solves the problem of filenames, permissions, and directory hierarchy—equivalent to a UNIX directory listing. Each entry inside a tree object contains four fields:

```text
<file-mode> <object-type> <40-char-sha1> <entry-name>
```

Standard Git file modes (a tiny subset of POSIX `stat` modes):
- **`100644`**: Normal non-executable regular file (`blob`).
- **`100755`**: Executable regular file (`blob`)—used for shell scripts and binaries.
- **`040000`**: Subdirectory (`tree`).
- **`120000`**: Symbolic link (`blob` whose content is the link target path string).
- **`160000`**: Gitlink (`commit` pointer used by Git submodules).

Notice that Git **does not store full `chmod` permissions** like `750` or `600`, nor does it store file ownership (`uid`/`gid`). Only the executable bit (`644` vs `755`) is tracked in Git trees. Also note that Git **cannot track empty directories** because tree entries only point to blobs or non-empty subtrees; this is why teams place an empty `.gitkeep` file inside otherwise empty directories.

Inspecting a tree with `git cat-file -p`:

```bash
$ git cat-file -p 060fff53265174b5156795574c4d3f1997ffc088
100644 blob e7b75eb8e51d10edbc2983936df89c0df2d987b3	README.txt
040000 tree 0fba8723332b01f3323217ed1d2c29e90e2e967a	src
```

### 3. Commit (`commit`)

A **commit** wraps a snapshot (`tree`) with historical lineage and human metadata. A commit object stores:
- **`tree`**: The SHA-1 hash of the single root tree representing the project directory at that moment.
- **`parent`** (0, 1, or more):
  - **0 parents**: A root commit (initial commit in a history).
  - **1 parent**: A normal linear commit.
  - **2+ parents**: A merge commit (2 parents for a standard merge; 3+ parents for an octopus merge).
- **`author`**: Name, email, UNIX epoch timestamp, and timezone offset of the person who originally wrote the change.
- **`committer`**: Name, email, UNIX epoch timestamp, and timezone offset of the person (or tool) who last created/applied this commit object (for example, when rebasing, cherry-picking, or applying someone else's patch via `git am`, `author` stays the original developer while `committer` updates to you).
- **`gpgsig`** (optional): PGP/SSH cryptographic signature block verifying commit authenticity.
- **Blank line + Commit message**: Free-form UTF-8 text explaining *why* the change was made.

Inspecting a commit object with `git cat-file -p`:

```bash
$ git cat-file -p ed1e5ba746831a265a1998ac4277395914d51e97
tree 7d57c9e2b796292bef774f9de9035ee07c9f9fb2
parent 0b48cc7de156146fa113c69a91a9dee37de6a70c
author Alice Dev <alice@example.com> 1797221574 +0530
committer Alice Dev <alice@example.com> 1797221574 +0530

Update README via plumbing
```

### 4. Annotated Tag (`tag`)

Git supports two completely different kinds of tags:
- **Lightweight Tag** (`git tag v1.0-lw`): Not an object at all—just a static 41-byte ref file `.git/refs/tags/v1.0-lw` storing a commit SHA-1 directly. It holds no message, no tagger name, and no timestamp.
- **Annotated Tag** (`git tag -a v1.0.0 -m "Release 1.0.0"`): Creates a full **tag object** inside `.git/objects/`, hashes it, and points `.git/refs/tags/v1.0.0` at the tag object's SHA-1.

An annotated tag object contains:
- `object`: SHA-1 of the target (usually a commit, though technically any object type can be tagged)
- `type`: Type of target (`commit`)
- `tag`: Tag name (`v1.0.0`)
- `tagger`: Name, email, UNIX epoch timestamp, timezone
- Blank line + release notes message + optional GPG/SSH signature

Inspecting an annotated tag:

```bash
$ git tag -a v1.0.0 -m "Release 1.0.0"
$ git cat-file -t v1.0.0
tag
$ git cat-file -p v1.0.0
object ed1e5ba746831a265a1998ac4277395914d51e97
type commit
tag v1.0.0
tagger Alice Dev <alice@example.com> 1797221900 +0530

Release 1.0.0
```

### Plumbing Commands Reference Walkthrough

Git divides commands into **porcelain** (user-friendly commands like `add`, `commit`, `status`, `log`) and **plumbing** (low-level primitives that expose `.git/` directly and are guaranteed stable for scripting):

| Plumbing Command | Purpose | Example |
|------------------|---------|---------|
| `git hash-object` | Compute SHA-1 of content; `-w` writes blob to `.git/objects/` | `git hash-object -w file.txt` |
| `git cat-file` | Inspect objects: `-t` (type), `-s` (byte size), `-p` (pretty-print), `-e` (exists check) | `git cat-file -p HEAD` |
| `git update-index` | Insert/update/remove entries in `.git/index` directly | `git update-index --add --cacheinfo 100644,<sha>,path` |
| `git write-tree` | Snapshot current `.git/index` into immutable tree objects and return root tree SHA-1 | `git write-tree` |
| `git commit-tree` | Create a commit object from a tree SHA-1, `-p <parent>`, and stdin message | `echo "msg" \| git commit-tree <tree> -p <parent>` |
| `git ls-tree` | List entries of a tree object (`-r` recurses into subtrees) | `git ls-tree -r HEAD` |
| `git update-ref` | Safely create/update/delete files under `.git/refs/` | `git update-ref refs/heads/main <commit-sha>` |
| `git symbolic-ref` | Read or modify symbolic refs such as `HEAD` | `git symbolic-ref HEAD refs/heads/main` |

---

## 5. References (`HEAD`, Branches, and Tags)

Navigating commit history by typing 40-character hashes like `ed1e5ba746831a265a1998ac4277395914d51e97` is unworkable. Git therefore introduces **references (refs)**—friendly human names stored as plain files under `.git/refs/`.

### What a Branch Actually Is

A branch in Git is **not** a container holding copies of commits, nor a folder of files. A branch is **literally a mutable 41-byte file containing a 40-character commit SHA-1 hash plus a trailing newline**:

```bash
$ cat .git/refs/heads/main
ed1e5ba746831a265a1998ac4277395914d51e97
$ wc -c .git/refs/heads/main
41 .git/refs/heads/main
```

Creating a new branch (`git branch feat/login`) simply writes that exact 41-byte file at `.git/refs/heads/feat/login` pointing to the current commit. That is why Git branching is an **$O(1)$ constant-time operation**: whether your repository has 5 files or 500,000 files, creating a branch takes a single tiny file write.

```text
BEFORE COMMIT ON feat/login:
  [0b48cc7] <--- [ed1e5ba] <--- main (refs/heads/main)
                     ^
                     +--------- feat/login (refs/heads/feat/login)
                     +--------- HEAD -> ref: refs/heads/feat/login

AFTER COMMIT 9c210f4 ON feat/login:
  [0b48cc7] <--- [ed1e5ba] <--- main
                     ^
                      \
                       [9c210f4] <--- feat/login <--- HEAD
```

### Symbolic References (`HEAD`)

How does Git know *which* branch pointer to advance when you run `git commit`? Via `.git/HEAD`, which normally acts as a **symbolic reference**—a pointer to another reference rather than directly to a commit:

```bash
$ git symbolic-ref HEAD
refs/heads/main
```

When you run `git switch feat/login`, Git performs three steps:
1. Resolves `.git/refs/heads/feat/login` to its commit SHA-1.
2. Updates `.git/index` and the Working Directory to match that commit's root tree.
3. Rewrites `.git/HEAD` to `ref: refs/heads/feat/login`.

When you subsequently run `git commit`, Git reads `HEAD`, follows `ref: refs/heads/feat/login`, writes the new commit with the old `feat/login` commit as its parent, and overwrites the 41 bytes inside `.git/refs/heads/feat/login` with the new commit hash.

### Detached `HEAD` State

If you check out something that is **not a local branch**—such as a raw commit SHA-1 (`git switch --detach 0b48cc7`), a tag (`git checkout v1.0.0`), or a remote-tracking branch (`git checkout origin/main`)—Git cannot advance a branch pointer because no local branch is selected. Instead, Git writes the raw 40-character commit hash directly into `.git/HEAD`:

```bash
$ git checkout 0b48cc7
Note: switching to '0b48cc7'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

$ cat .git/HEAD
0b48cc7de156146fa113c69a91a9dee37de6a70c
```

What happens if you make commits while in Detached `HEAD` state?
- Git **allows you to commit normally**! Each commit sets the previous `HEAD` hash as its parent and updates `.git/HEAD` directly to the new commit hash.
- However, **no branch ref points to those new commits**.
- If you run `git switch main`, `.git/HEAD` switches back to `ref: refs/heads/main`, leaving your detached commits **unreachable from any branch**. Eventually (once reflog entries expire, typically after 30 days for unreachable commits), `git gc` will garbage-collect and permanently delete them.

**How to keep or recover commits made in Detached `HEAD`:**
- **Before switching away**: Run `git switch -c saved-work` (or `git branch saved-work`) to anchor a new branch pointer to the current `HEAD` commit.
- **After already switching away**: Look up the orphaned commit hash in `git reflog` and anchor a branch to it:
  ```bash
  $ git reflog -n 5
  ed1e5ba (HEAD -> main) HEAD@{0}: checkout: moving from f4a912c to main
  f4a912c HEAD@{1}: commit: experimental fix made in detached HEAD
  0b48cc7 HEAD@{2}: checkout: moving from main to 0b48cc7

  $ git branch recovered-work f4a912c
  ```

---

## 6. Packfiles and Delta Compression

Storing every revision of every modified file as a separate zlib-compressed loose object works brilliantly for fast commits, **but creates a serious disk-bloat problem over time**. Suppose a `server.c` file is 50 KB and you make 1,000 one-line edits across 1,000 commits. As loose objects, Git stores 1,000 separate ~20 KB compressed blobs (~20 MB total) for one file, plus thousands of tiny loose files strain filesystem inodes.

Git solves this cleanly using **Packfiles**, while preserving the conceptual snapshot model.

### Loose Objects vs. Packfiles (`.pack` and `.idx`)

When you run `git gc` (garbage collection—which Git also triggers automatically in the background when loose object counts exceed thresholds, or during `git clone`/`git push` network transfers), Git sweeps loose objects into a binary pair inside `.git/objects/pack/`:

1. **`pack-<hash>.pack`**: A single contiguous binary archive holding thousands of objects. Objects with similar names and sizes are sorted and stored using **delta compression** (storing only the binary instructions to reconstruct one object from another).
2. **`pack-<hash>.idx`**: A sorted binary index mapping object SHA-1 hashes directly to byte offsets inside the `.pack` file, enabling $O(\log n)$ binary-search lookups.

### Reverse Delta Storage Optimization

Notice a clever engineering twist in how Git builds deltas inside a `.pack` file:
- Older VCSs stored `v1` in full and forward deltas `v1 -> v2 -> v3 -> v4`, making the **most frequently checked-out version (`HEAD`) slowest to reconstruct**.
- Git **stores the newest version (`HEAD`) in full** and stores older versions as **reverse deltas** pointing back from newer versions (`v4` full, `v3` as delta from `v4`, `v2` as delta from `v3`). Checking out the latest code requires zero delta reconstruction!

Inspecting loose vs. packed objects with `git count-objects -v` and `git verify-pack -v`:

```bash
$ git count-objects -v
count: 8
size: 32
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

$ git gc
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (8/8), done.
Total 8 (delta 1), reused 0 (delta 0), pack-reused 0

$ git count-objects -v
count: 0
size: 0
in-pack: 8
packs: 1
size-pack: 2
prune-packable: 0
garbage: 0
size-garbage: 0

$ git verify-pack -v .git/objects/pack/pack-*.idx
ed1e5ba746831a265a1998ac4277395914d51e97 commit 234 247 12
0b48cc7de156146fa113c69a91a9dee37de6a70c commit 187 200 259
...
b2bad5197eab3e65fcc33551c019d16badb6c8e1 blob   19 32 740
f3831924950654a9b4113412f8b55bec8ec2d5e7 blob   19 21 772 1 b2bad5197eab3e65fcc33551c019d16badb6c8e1
chain length = 1: 1 object
pack-d92b3cb73c8ed90f190e401fc24cbe072083a634.pack: ok
```

Look closely at the last two object lines above:
- `b2bad519...` is stored as a full base blob (size 19, compressed size 32 bytes at offset 740).
- `f3831924...` has depth `1` and points to base `b2bad519...`—Git stored it as a delta against the similar blob! Yet calling `git cat-file -p f3831924...` still transparently emits the complete snapshot file.

Note: Git also executes `git pack-refs --all` during `git gc`, consolidating thousands of individual files in `.git/refs/` into a single `.git/packed-refs` text file for faster lookup.

---

## 7. Core Porcelain Workflow

Having mapped `.git/` internals, every everyday porcelain command maps cleanly onto object and ref operations.

### `git init` and `git config`

Initialize a repository with an explicit default branch name:
```bash
$ git init -b main my-project
```
For a server-side shared repository with no Working Directory, pass `--bare`:
```bash
$ git init --bare /srv/git/my-project.git
```

Git reads configuration from three hierarchical levels (plus worktree/env overrides), where **later/more specific levels override earlier ones**:

1. **System (`--system`)**: `/etc/gitconfig` (or `C:\Program Files\Git\etc\gitconfig` on Windows) — applies to every user on the machine.
2. **Global (`--global`)**: `~/.gitconfig` or `~/.config/git/config` — applies to all repositories for your OS user account.
3. **Local (`--local`, default inside a repo)**: `.git/config` — applies only to the current repository and overrides global/system settings.

Inspect effective values and exactly which file set each key using `--show-origin`:
```bash
$ git config --list --show-origin
file:/home/alice/.gitconfig     user.name=Alice Dev
file:/home/alice/.gitconfig     user.email=alice@example.com
file:/home/alice/.gitconfig     init.defaultbranch=main
file:.git/config                core.repositoryformatversion=0
```

Essential configuration baseline for professional engineering:
```bash
git config --global user.name "Alice Dev"
git config --global user.email "alice@example.com"
git config --global init.defaultBranch main
git config --global core.editor "vim"          # or "code --wait"
git config --global core.autocrlf input        # "input" on Linux/macOS; "true" on Windows if cross-platform
git config --global diff.algorithm histogram   # cleaner diffs for moved/braced blocks
git config --global pull.rebase true           # avoid noisy automatic merge commits on pull
```

### `git status`

`git status` compares **HEAD vs. Index** (reported as "Changes to be committed") and **Index vs. Working Directory** (reported as "Changes not staged for commit" and "Untracked files"):

```bash
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   README.md

Changes not staged for commit:
  (use "git restore <file>..." to discard changes)
        modified:   src/app.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        notes.txt
```

Compact machine/terminal-friendly format (`-s` short, `-b` shows branch):
```bash
$ git status -sb
## main
M  README.md
 M src/app.js
?? notes.txt
```
Notice the two-column alignment in `-s`: the **left column** is Index vs. `HEAD` (`M` in column 1 = staged), and the **right column** is Working Directory vs. Index (`M` in column 2 = unstaged). A file modified both before and after staging displays `MM`.

### `git add` (Patch Staging `-p`, `-A`, `-u`)

- **`git add <path>`**: Stages new, modified, and deleted paths under `<path>`.
- **`git add -u`** (`--update`): Stages modifications and deletions of **already tracked files only**; ignores untracked files.
- **`git add -A`** (`--all`): Stages all changes (new, modified, deleted) across the entire repository regardless of current subdirectory.
- **`git add -p`** (`--patch`): Interactively walks through every diff hunk in tracked files so you can stage cleanly without committing unrelated debug edits:

```bash
$ git add -p src/app.js
diff --git a/src/app.js b/src/app.js
index 3335935..8b14c01 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,5 @@
 console.log("hello git");
+console.log("DEBUG: inspecting payload");
+export const VERSION = "1.0.0";
(1/1) Stage this hunk [y,n,q,a,d,s,e,?]? s
Split into 2 hunks.
@@ -1,2 +1,3 @@
 console.log("hello git");
+console.log("DEBUG: inspecting payload");
(1/2) Stage this hunk [y,n,q,a,d,j,J,g,/,e,?]? n
@@ -1,2 +1,3 @@
 console.log("hello git");
+export const VERSION = "1.0.0";
(2/2) Stage this hunk [y,n,q,a,d,K,g,/,e,?]? y
```
Key interactive keys: `y` (stage), `n` (skip), `s` (split hunk smaller), `e` (manually edit diff hunk in editor), `q` (quit).

### `git commit`

- **`git commit -m "<subject>"`**: Records a commit using the Index snapshot without opening an editor.
- **`git commit -v`** (`--verbose`): Opens your editor with the complete staged diff appended below the scissor line (`# ------------------------ >8 ------------------------`), helping you verify every line before saving and write accurate messages.
- **`git commit --amend`**: Replaces the current `HEAD` commit with a new commit pointing to the current `HEAD`'s parent, combining staged Index changes and allowing message edits (generates a brand-new commit SHA-1).

### `git diff` (Comparing the Three Trees)

Each invocation of `git diff` compares two specific points across your trees or history:

| Command | Compares What? |
|---------|----------------|
| `git diff` | Working Directory vs. Index (unstaged changes) |
| `git diff --staged` (alias `--cached`) | Index vs. `HEAD` (what the next commit will record) |
| `git diff HEAD` | Working Directory vs. `HEAD` (both staged and unstaged changes combined) |
| `git diff <c1> <c2>` | Tree of commit `<c1>` vs. tree of commit `<c2>` |
| `git diff <c1>..<c2>` | Same as `git diff <c1> <c2>` |
| `git diff <c1>...<c2>` | Merge base of `<c1>` and `<c2>` vs. `<c2>` (what changed on `<c2>` since branching) |

Useful formatting flags:
- `git diff --stat`: File-level insertion/deletion summary bars.
- `git diff --name-only` / `--name-status`: Lists changed file paths (and `A`/`M`/`D` status).
- `git diff --word-diff`: Inline word-by-word changes (`[-old-]{+new+}`), invaluable for prose, JSON, and SQL queries.

### `git log` (Traversing the Commit DAG)

- **`git log --oneline --graph --decorate --all`**: Renders a compact ASCII DAG of all branches and tags:
  ```bash
  $ git log --oneline --graph --decorate --all
  * 9c210f4 (HEAD -> feat/login) feat: add JWT validation
  | * a845de5 (main) ops: update port config
  |/
  * ed1e5ba (tag: v1.0.0) Update README via plumbing
  * 0b48cc7 Initial commit via plumbing
  ```
- **`git log -n 5`**: Limits output to the 5 most recent commits.
- **`git log --stat`**: Shows file insertion/deletion summary per commit.
- **`git log -p -n 2`**: Shows the full unified patch diff introduced by the last 2 commits.
- **`git log --follow -- src/new_name.js`**: Traces a single file's history backward **across file renames** (without `--follow`, log stops at the rename commit).
- **`git log -S "authenticateUser" -p`**: Pickaxe search—finds commits where the number of occurrences of `"authenticateUser"` changed (showing exactly when a function or string was added or removed).

---

## 8. Hands-On Lab: Building Commits from Scratch with Plumbing Commands

In this lab, you will create a repository and record two linked commits **without ever calling `git add` or `git commit`**. Every object, index entry, tree, commit, and branch pointer will be constructed explicitly using Git plumbing commands, proving that Git history is purely a DAG of four simple object types.

### Step 1: Initialize an Empty Repository

```bash
$ mkdir git-plumbing-lab && cd git-plumbing-lab
$ git init -b main
Initialized empty Git repository in /tmp/git-plumbing-lab/.git/

$ git config user.name "Alice Dev"
$ git config user.email "alice@example.com"
```

Verify that `.git/objects/` contains only empty `info/` and `pack/` directories, and `.git/refs/heads/` is completely empty (the branch `main` does not exist yet because no commit exists for it to point to!).

```bash
$ find .git/objects .git/refs -type f
(no output)
$ cat .git/HEAD
ref: refs/heads/main
```

### Step 2: Create Blob Objects Directly

Hash two file payloads directly from standard input into `.git/objects/`:

```bash
$ B1=$(printf "version 1 content\n" | git hash-object -w --stdin)
$ B2=$(printf "console.log('hello git');\n" | git hash-object -w --stdin)

$ echo "Blob 1: $B1"
Blob 1: e7b75eb8e51d10edbc2983936df89c0df2d987b3
$ echo "Blob 2: $B2"
Blob 2: 55cf26846d810988ddf233d797d285aaabc0b8ab
```

Verify object types, sizes, and contents using `git cat-file`:

```bash
$ git cat-file -t "$B1"
blob
$ git cat-file -s "$B1"
18
$ git cat-file -p "$B1"
version 1 content
```

Notice that `.git/objects/` now contains two compressed loose object files, yet your Working Directory is still completely empty!

### Step 3: Populate the Staging Area (Index) and Build Trees

Register both blobs into `.git/index` at specific paths and modes using `git update-index`:

```bash
$ git update-index --add --cacheinfo 100644,"$B1",README.txt
$ git update-index --add --cacheinfo 100644,"$B2",src/app.js

$ git ls-files --stage
100644 e7b75eb8e51d10edbc2983936df89c0df2d987b3 0	README.txt
100644 55cf26846d810988ddf233d797d285aaabc0b8ab 0	src/app.js
```

Now convert `.git/index` into immutable tree objects using `git write-tree`:

```bash
$ T1=$(git write-tree)
$ echo "Root Tree 1: $T1"
Root Tree 1: 060fff53265174b5156795574c4d3f1997ffc088
$ git cat-file -p "$T1"
100644 blob e7b75eb8e51d10edbc2983936df89c0df2d987b3	README.txt
040000 tree 0fba8723332b01f3323217ed1d2c29e90e2e967a	src

$ git ls-tree -r "$T1"
100644 blob e7b75eb8e51d10edbc2983936df89c0df2d987b3	README.txt
100644 blob 55cf26846d810988ddf233d797d285aaabc0b8ab	src/app.js
```

Notice `git write-tree` automatically created two trees: the subtree for `src/` (`0fba8723...`) and the root tree (`$T1`) pointing to both `README.txt` and `src`.

### Step 4: Create the First Commit and Anchor `main`

Wrap `$T1` inside a root commit using `git commit-tree`:

```bash
$ C1=$(printf "Initial commit via plumbing\n" | git commit-tree "$T1")
$ echo "Commit 1: $C1"
$ git cat-file -p "$C1"
tree ...
author Alice Dev <alice@example.com> ...
committer Alice Dev <alice@example.com> ...

Initial commit via plumbing
```

Notice there is no `parent` header because `$C1` is a root commit. Also notice `git log` still fails because no branch ref points to `$C1` yet! Let us update `refs/heads/main` with `git update-ref`:

```bash
$ git update-ref refs/heads/main "$C1"
$ cat .git/refs/heads/main
... (prints $C1)
$ git log --oneline --decorate
... (HEAD -> main) Initial commit via plumbing
```

### Step 5: Build a Second Snapshot and Link Parent Lineage

Create a new blob for an updated `README.txt`, update the Index (leaving `src/app.js` untouched so its tree and blob are reused), write a new root tree `$T2`, and create commit `$C2` with `-p "$C1"`:

```bash
$ B3=$(printf "version 2 content\n" | git hash-object -w --stdin)
$ git update-index --add --cacheinfo 100644,"$B3",README.txt
$ T2=$(git write-tree)
$ C2=$(printf "Update README via plumbing\n" | git commit-tree "$T2" -p "$C1")
$ git update-ref refs/heads/main "$C2"

$ git cat-file -p "$C2"
tree ...
parent ... (equals $C1)
author Alice Dev <alice@example.com> ...
committer Alice Dev <alice@example.com> ...

Update README via plumbing
```

Observe that `$T2` (`6c00d8dfcc9c30d22d4af2a0063289a14ef84dde`) points to the **brand-new blob `$B3`** (`682f50488bde60ee937c720969418b889e6e8e37`) for `README.txt`, **and points directly to the exact same subtree `0fba8723...`** for `src/`! Zero duplication occurred for unchanged directories or files.

### Step 6: Materialize the Working Directory and Inspect the Final DAG

Because we constructed everything directly in `.git/objects/` and `.git/index`, `git status` currently thinks you deleted `README.txt` and `src/app.js` from the Working Directory! Populate the Working Directory cleanly from `HEAD` (`git restore .` or `git checkout -- .`), then inspect the repository state:

```bash
$ git restore .
$ ls -R
.:
README.txt  src

./src:
app.js

$ git log --oneline --graph --decorate --stat
* ... (HEAD -> main) Update README via plumbing
|  README.txt | 2 +-
|  1 file changed, 1 insertion(+), 1 deletion(-)
* ... Initial commit via plumbing
   README.txt | 1 +
   src/app.js | 1 +
   2 files changed, 2 insertions(+)
```

Finally, verify repository integrity with `git fsck` and pack the loose objects with `git gc`:

```bash
$ git fsck --full
Checking object directories: 100% (256/256), done.
dangling blob ... (none if no unreferenced blobs exist)
$ git gc
$ ls -la .git/objects/pack
```

You have now built, inspected, linked, checked out, and packed an entire Git commit history from raw bytes—demystifying everything `git add`, `git commit`, and `git log` perform automatically every day.
