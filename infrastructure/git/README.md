# Git

A comprehensive, hands-on curriculum for mastering Git—from its content-addressable object database to branching internals, history recovery, team collaboration workflows, forensic debugging, and monorepo scaling.

## Module Map

| Module | Directory | Focus Areas |
|---|---|---|
| 01 | [Git Internals and Foundations](./01_git_internals_and_foundations/) | `.git` storage, blobs, trees, commits, index, refs, snapshots |
| 02 | [Branching, Merging, and Rebasing](./02_branching_merging_and_rebasing/) | Branch pointers, fast-forward vs three-way merge, rebasing, conflicts |
| 03 | [Undoing, Rewriting, and Recovery](./03_undoing_rewriting_and_recovery/) | `reset`, `restore`, `revert`, interactive rebase, `reflog`, `filter-repo` |
| 04 | [Collaboration Workflows and Remotes](./04_collaboration_workflows_and_remotes/) | Remotes, `fetch` vs `pull`, tracking branches, Git Flow, trunk-based dev |
| 05 | [Advanced Git Debugging and Automation](./05_advanced_git_debugging_and_automation/) | `bisect`, `blame`, pickaxe search, hooks, Conventional Commits, scaling |

## Recommended Study Order

Work through the modules sequentially; each folder contains three complementary files:
- `README.md` — deep conceptual explanations, runnable CLI examples, and hands-on labs.
- `QnA.md` — 15 interview-grade questions with detailed answers and commands.
- `CHEATSHEET.md` — dense flag tables and copy-ready snippets for quick lookup.

1. **Module 01 — Internals First**: Build a solid mental model of Git's Directed Acyclic Graph (DAG) and object store so every higher-level command feels predictable.
2. **Modules 02 and 03 — History Mechanics**: Practice branching, merging, rebasing, and safe history recovery using `git reflog` inside disposable local repositories.
3. **Module 04 — Team Collaboration**: Apply those DAG mechanics across remote tracking branches, pull requests, and trunk-based or release branching workflows.
4. **Module 05 — Debugging and Automation**: Master binary-search regression hunting (`git bisect`), code archaeology, hook-based quality gates, Conventional Commits, and large-repository scaling.

## Prerequisites

- **Git 2.30 or newer**: Verify your installed version and configure baseline identity settings before running local lab exercises (`git switch`, `git restore`, `git maintenance`, and `git sparse-checkout --cone` require modern Git):
  ```bash
  git --version
  git config --global init.defaultBranch main
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  ```
- **POSIX-compatible shell**: Bash, Zsh, or Git Bash / WSL2 on Windows for executing shell scripts, bisect wrappers, and Git hooks.
- **Text editor and CLI basics**: Comfort inspecting unified diffs, resolving merge conflict markers, and checking process exit codes.
- **Remote Git host (optional)**: A free GitHub, GitLab, or Gitea account for practicing remote workflows, branch protections, and CI release automation.

All labs run cleanly inside isolated temporary directories (`/tmp`) so you can experiment freely without modifying real repositories.
