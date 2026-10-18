# Module 5: Advanced Git Debugging and Automation Cheatsheet

## Binary Search Debugging (`git bisect`)

| Command / Exit Code | Purpose / Meaning | Notes |
|---|---|---|
| `git bisect start [<bad> <good>]` | Start bisect session | Optionally specify bad and good commits upfront |
| `git bisect bad [<rev>]` | Mark current (or `<rev>`) as broken | Narrows search to older half |
| `git bisect good [<rev>]` | Mark current (or `<rev>`) as working | Narrows search to newer half |
| `git bisect skip [<rev>...]` | Skip untestable/unbuildable commit | Git picks a nearby commit to test |
| `git bisect log` / `replay <file>` | Export or replay bisect history | Useful for resuming or editing mistakes |
| `git bisect run <cmd> [args]` | Automate bisect with test script | Repeats until first bad commit is found |
| `git bisect reset [<rev>]` | End bisect and restore original `HEAD` | Cleans up `.git/BISECT_*` state files |
| Exit code `0` (`bisect run`) | Current commit is **good** | Continues binary search forward |
| Exit codes `1`–`127` (not `125`) | Current commit is **bad** | Continues binary search backward |
| Exit code `125` (`bisect run`) | Current commit is **untestable (skip)** | Equivalent to `git bisect skip` |
| Exit code `>= 128` (`bisect run`) | Fatal error; abort bisect immediately | Stops automated run cleanly |

## History Archaeology & Custom `git log`

| Command / Flag | What It Does | Example |
|---|---|---|
| `git log -S "<str>"` | Commits changing occurrence count of `<str>` | `git log -S "MAX_RETRIES" -p` |
| `git log -G "<regex>"` | Commits whose diff patch lines match `<regex>` | `git log -G "timeout\s*=\s*\d+" -p` |
| `git log -L <s,e>:<file>` | Evolution of line range across edits and renames | `git log -L 15,40:src/auth.py` |
| `git log -L :<fn>:<file>` | Evolution of a single named function | `git log -L :calculateTax:billing.js` |
| `git log --follow <file>` | Track file history across renames | `git log --follow --stat -- src/new.py` |
| `git log --first-parent` | Follow only main branch / merge commits | `git log --first-parent --oneline main` |
| `git blame -w -M -C <file>` | Ignore whitespace; detect moves/copies | `git blame -w -M -C -L 10,30 app.py` |
| `git blame --ignore-revs-file` | Skip formatting/lint commits in blame | `git config blame.ignoreRevsFile .git-blame-ignore-revs` |

```bash
# Useful forensic log format & aliases (~/.gitconfig)
git log --pretty=format:"%C(yellow)%h%Creset %ad | %s %C(green)[%an]%Creset%C(auto)%d%Creset" --date=short
git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(auto)%d%C(reset)'"
git config --global alias.unstage "restore --staged"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.who "shortlog -sn --no-merges"
```

## Revision Range & Ancestry Syntax

| Syntax | Meaning | Example Use Case |
|---|---|---|
| `<rev>~N` | Follow **first parent** back `N` generations | `HEAD~3` (great-grandparent on main line) |
| `<rev>^N` | Select **`N`-th parent** of a merge commit | `HEAD^2` (tip of merged-in feature branch) |
| `A..B` | Commits reachable from `B`, not from `A` | `git log main..feature` (unmerged work) |
| `A...B` | Symmetric difference (in `A` or `B`, not both) | `git log --left-right main...feature` |
| `<branch>@{time}` | Branch position in local reflog at time | `git diff main@{yesterday}..main` |
| `HEAD@{N}` | `N`-th prior position of local `HEAD` reflog | `git show HEAD@{2}` |

## Git Hooks Lifecycle

| Hook | Scope | Trigger Point | Can Abort? | Typical Use Case |
|---|---|---|---|---|
| `pre-commit` | Client | Before commit message editor opens | Yes | Lint staged files, scan for secrets |
| `prepare-commit-msg` | Client | After default message, before editor | Yes | Inject Jira/issue ID from branch name |
| `commit-msg` | Client | After commit message is written | Yes | Enforce Conventional Commits regex |
| `post-commit` | Client | Immediately after commit completes | No | Desktop notifications, local indexing |
| `pre-rebase` | Client | Before `git rebase` starts | Yes | Block rebasing shared/released branches |
| `post-checkout` | Client | After `checkout` or `switch` | No | Warn when lockfiles or deps changed |
| `pre-push` | Client | Before objects are sent to remote | Yes | Run fast test suite, block push to `main` |
| `pre-receive` | Server | Once per push before any ref updates | Yes (all) | Enforce policies, block secrets/force-push |
| `update` | Server | Once per updated ref during push | Yes (per ref) | Per-branch permissions (ACL) |
| `post-receive` | Server | After all refs update on server | No | Trigger CI/CD pipelines, webhooks, alerts |

```bash
# Team hook sharing options
git config core.hooksPath .githooks          # Tracked directory with chmod +x scripts
npx husky init && npx lint-staged            # JS/TS ecosystem via package.json prepare
pre-commit install --hook-type pre-commit --hook-type commit-msg  # Python pre-commit framework
```

## Conventional Commits to SemVer Mapping

| Commit Format / Footer | Meaning | SemVer Bump | Example |
|---|---|---|---|
| `fix[(scope)]: <desc>` | Bug fix | `PATCH` (`0.0.+1`) | `fix(auth): handle expired refresh token` |
| `feat[(scope)]: <desc>` | New backwards-compatible feature | `MINOR` (`0.+1.0`) | `feat(api): add cursor pagination` |
| `<type>[(scope)]!: <desc>` | Breaking change (exclamation mark) | `MAJOR` (`+1.0.0`) | `refactor(cli)!: drop --legacy flag` |
| `BREAKING CHANGE: <text>` | Breaking change in commit footer | `MAJOR` (`+1.0.0`) | Footer inside multi-line commit body |
| `docs`, `chore`, `refactor`, `test`, `ci` | Non-user-facing maintenance | None | `chore(deps): bump pytest to 8.3.0` |

## Scaling Git for Large Repositories & Monorepos

| Technique / Command | What It Skips or Optimizes | Best Use Case |
|---|---|---|
| `git clone --depth 1 <url>` | Truncates history to latest commit | Ephemeral CI builds (breaks `blame`/`bisect`) |
| `git clone --filter=blob:none <url>` | Downloads commits/trees; fetches blobs lazily | Daily dev in repos with huge file history |
| `git clone --filter=tree:0 <url>` | Downloads commits only; trees/blobs lazy | Bots, automation, ultra-fast shallow-like clones |
| `git sparse-checkout init --cone` | Materializes only selected dirs + root files | Monorepo devs working on 1–2 microservices |
| `git sparse-checkout set svc/pay` | Restricts working tree to `svc/pay` | Switching active subprojects cleanly |
| `git maintenance start` | Schedules prefetch, `commit-graph`, repack | Keeps `log`, `fetch`, and `merge-base` fast |
| `git config core.fsmonitor true` | Watches FS events instead of `lstat` scan | Sub-second `git status` on 100k+ files |
| `git count-objects -vH` | Reports loose vs packed objects and size | Diagnosing repo bloat before `git gc` |
