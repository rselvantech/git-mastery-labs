# Demo 25a — Git Hooks Fundamentals

## Overview

A Git hook is a program that Git runs at a fixed point in its own workflow. In
the default setup it is an executable file in `.git/hooks/` with an exact name;
Git runs it and looks at the exit status. This demo covers that raw mechanism
before Demo 25b puts Husky, `lint-staged` and commitlint on top of it: how a
hook blocks a commit, a message or a push; what `--no-verify` skips and what it
does not; why a `pre-push` hook that asks for `@{u}` can miss the first push of a
branch; and why hooks are not shared by `clone`, and the one setting that can
share them.

Everything about Git's behaviour was **replayed** on Git 2.56.1 (and on 2.43.0,
with the same output). The statements about what each hook receives come from the
`githooks` manual page and are labelled as such; the ones you can see in your own
terminal are replayed in a Try it.

> **Back to the object model:** `git commit` takes what is staged and writes the message to `.git/COMMIT_EDITMSG`. The index is in Demo 04 (Part 2); the first commit is made in Demo 05.

**What this demo covers:**

- Installing a hook and the executable bit, which Git does check (Try it 1)
- `commit-msg` and the file it is given (Try it 2)
- `--no-verify`: what it bypasses on a commit, and why `-n` does not bypass
  anything on a push (Try it 3 and 4)
- `pre-push` and what Git sends it (Try it 4)
- The first-push gap in a hook that uses `@{u}`, and a hook that does not (Try it 5)
- Why `clone` does not copy hooks, and `core.hooksPath` (Try it 6)

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 17 complete | Remotes, `push`, and upstream tracking | You can say what `@{u}` means |
| Git version | 2.56.1 (the version this series uses); the Try it units gave the same output on 2.43.0 | `git --version` |
| A POSIX shell | The hooks are `#!/bin/sh` scripts; use Git Bash on Windows (unchecked, see Part 1) | `sh -c 'echo ok'` prints `ok` |

> Everything here runs in throwaway repositories. Nothing in this demo changes
> your own Git configuration or any repository you own.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Exit status is the mechanism | A non-zero exit from `pre-commit`, `commit-msg` or `pre-push` aborts the command; zero lets it go on (Try it 1, 2, 4) |
| The executable bit | A hook without it does not run, and Git prints a hint saying so (Try it 1) |
| `commit-msg` | Receives the name of the file that holds the message (Try it 2) |
| `--no-verify` | Skips `pre-commit` and `commit-msg` on a commit, and `pre-push` on a push; `git commit -n` is the same flag, `git push -n` is a dry run and does not skip the hook (Try it 3, 4) |
| `pre-push` input | Two arguments (remote name and location) and one line per ref on standard input (Try it 4) |
| The first-push gap | A `pre-push` hook that uses `@{u}` checks nothing while the branch has no upstream; reading the standard input does not have that gap (Try it 5) |
| Hooks are local | `clone` does not copy `.git/hooks`; `core.hooksPath` can point at a tracked directory (Try it 6) |

---

## Directory Structure

```
25a-git-hooks/
├── README.md                # this file
├── 25a-git-hooks-anki.csv   # Anki flashcard deck
├── 25a-git-hooks-quiz.md    # standalone quiz
└── src/
    ├── try-it/              # created by the Try it units
    ├── taskflow/            # the walkthrough's repository
    ├── remote.git/          # a bare repository standing in for a server
    ├── fresh-clone/         # a clone, to show hooks are not copied
    └── break-fix/           # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/remote.git/
src/fresh-clone/
src/break-fix/
src/break-fix-remote.git/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 24.*

1. You dropped a commit with `reset --hard` and ran a plain `git gc`. Is the
   commit still in the repository, and why?
2. Which two commands, in which order, delete it at once?
3. Does `git prune` delete an object that an earlier `gc` already packed?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Yes. The reflog still names it, and `gc` keeps what the reflog names.

**2.** `git reflog expire --expire=now --all`, then `git gc --prune=now`. Even
with the reflog empty, a plain `gc` keeps the object for the grace period.

**3.** No. `git prune` handles loose objects only.

</details>

---

## Part 1 — Hooks Are Programs With an Exit Status (Documentation-based)

*Source: the `githooks` manual page (git-scm.com/docs/githooks.html, "last updated
in 2.54.0", changelog lists no change through 2.56.1, read 2026-12-21). What you
can see in a terminal was replayed in a Try it; the rest is the page's wording.*

The page opens: "Hooks are programs you can place in a hooks directory to
trigger actions at certain points in git's execution. Hooks that don't have the
executable bit set are ignored."

| Hook | Runs | Arguments | Non-zero exit |
|---|---|---|---|
| `pre-commit` | Before Git asks for the message | none | aborts the commit before it is created |
| `commit-msg` | After the message is written; also from `git merge` | one: the name of the file that holds the proposed message | aborts the command |
| `pre-push` | Before a push transfers anything | two: the name and location of the remote; one line per ref on standard input | aborts the push, nothing is pushed |

The page says `pre-commit` and `commit-msg` "can be bypassed with the
`--no-verify` option".

- **Where Git runs a hook from:** its working directory is the root of the
  working tree in a non-bare repository (hooks triggered on the receiving side of
  a push run in `$GIT_DIR`).
- **Where the hooks directory is:** `$GIT_DIR/hooks` "by default", changeable with
  `core.hooksPath` (Try it 6).
- **What `pre-push` is sent:** lines of the form
  `<local-ref> <local-object-name> <remote-ref> <remote-object-name>`. A ref that
  does not exist on the remote yet has the all-zeroes name as its remote object
  name. A ref being deleted has `(delete)` as its local ref and the all-zeroes
  name as its local object name.

**Not checked in this demo:** Windows (the executable bit, line endings of the
script), and every hook other than the three here.

---

## Part 2 — Command Introductions

### Command introduction — installing a hook and `pre-commit`

```
NAME
  .git/hooks/pre-commit — a program Git runs before it creates a commit

SYNTAX
  .git/hooks/<hook-name>        exact name, no extension
  chmod +x .git/hooks/<hook-name>

OPTIONS
  none — a hook takes no options; its behaviour is its script and its exit status

WHY
  To refuse a commit that breaks a team rule (a leftover marker, a failing
  check) before it exists.

PRECONDITION
  # The file must be executable. If it is not, Git does not run it and prints a
  #   hint that it was ignored (Try it 1, Task 1).
  # New repositories contain disabled `*.sample` hooks; a hook only runs when
  #   it has the exact name, without `.sample`.

SCENARIOS
  Blocking a commit that adds a debug marker.

WHAT IT DOES
  Git runs the file; exit status 0 lets the commit go on, anything else aborts it.
```

> **Try it 1 — a hook that blocks a commit** · about 7 minutes
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo "base" > app.js && git add -A && git commit -q -m "base"
> cat > .git/hooks/pre-commit << 'EOF'
> #!/bin/sh
> if git diff --cached -U0 | grep '^+' | grep -v '^+++' | grep -q "TODO"; then
>   echo "pre-commit: found TODO in staged changes, commit blocked"
>   exit 1
> fi
> exit 0
> EOF
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 1
> ls -l .git/hooks/pre-commit | cut -c4
> # -
> ```
>
> The second line shows the owner's execute permission: `-` means there is none.
>
> **Task 1 — a hook without the executable bit**
>
> ```bash
> echo "// TODO: one" > app.js && git add -A
> git commit -q -m "first todo" 2>&1 | grep -c "was ignored because it's not set as executable"
> # 1
> git log --oneline | wc -l
> # 2
> ```
>
> *Shows:* the commit went through, and Git said why: it printed a hint that the
> hook was ignored. (The hint is on standard error; `grep -c` counts the line.)
>
> **Task 2 — make it executable**
>
> ```bash
> chmod +x .git/hooks/pre-commit
> echo "// TODO: two" > app.js && git add -A
> git commit -q -m "second todo" 2>&1; echo "exit $?"
> # pre-commit: found TODO in staged changes, commit blocked
> # exit 1
> git log --oneline | wc -l
> # 2
> git status --short
> # M  app.js
> ```
>
> *Shows:* a non-zero exit stopped the commit before it was created: the log is
> still two commits and the change is still staged. (`exit` shows `git commit`'s
> own status, not the hook's directly, but the two agree here.)
>
> **Task 3 — a hook that looks only at added lines**
>
> ```bash
> echo "app v2" > app.js && git add -A
> git diff --cached | grep -q TODO && echo "a check of the whole diff would block this"
> # a check of the whole diff would block this
> git commit -q -m "remove the todo"; echo "exit $?"
> # exit 0
> git log --oneline | wc -l
> # 3
> ```
>
> *Shows:* this commit removes the TODO line, and the whole diff still contains
> the word (as a removed line). The hook greps only the added lines, so it lets
> the cleanup through. A hook that greps `git diff --cached` as a whole would
> block the commit that fixes the problem.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `commit-msg`

```
NAME
  .git/hooks/commit-msg — a program Git runs with the proposed commit message

SYNTAX
  .git/hooks/commit-msg <file>      Git passes the file name as the one argument

OPTIONS
  none

WHY
  To enforce a message convention before the commit is recorded.

PRECONDITION
  # Read the file; the argument is a path, not the message text (Try it 2,
  #   and Break-Fix 4).

SCENARIOS
  Requiring `feat:`, `fix:` and similar prefixes.

WHAT IT DOES
  Exit status 0 lets the commit finish; non-zero aborts it. It also runs when
  `git merge` creates a commit (githooks page).
```

> **Try it 2 — the message file** · about 6 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo "base" > app.js && git add -A && git commit -q -m "base"
> cat > .git/hooks/commit-msg << 'EOF'
> #!/bin/sh
> echo "commit-msg argument: $1"
> if ! head -n 1 "$1" | grep -qE "^(feat|fix|docs|chore|refactor):"; then
>   echo "commit-msg: message must start with feat:, fix:, docs:, chore: or refactor:"
>   exit 1
> fi
> exit 0
> EOF
> chmod +x .git/hooks/commit-msg
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 1
> ```
>
> **Task 1 — a message that fails the check**
>
> ```bash
> echo "v2" > app.js && git add -A
> git commit -q -m "just a random message" 2>&1; echo "exit $?"
> # commit-msg argument: .git/COMMIT_EDITMSG
> # commit-msg: message must start with feat:, fix:, docs:, chore: or refactor:
> # exit 1
> git log --oneline | wc -l
> # 1
> ```
>
> *Shows:* the argument is a file name (`.git/COMMIT_EDITMSG` here, relative to
> the working tree root, where the hook runs), and the hook reads the message
> from it. The check failed and nothing was committed.
>
> **Task 2 — a message that passes**
>
> ```bash
> git commit -q -m "feat: add v2" 2>&1; echo "exit $?"
> # commit-msg argument: .git/COMMIT_EDITMSG
> # exit 0
> git log --oneline | wc -l
> # 2
> ```
>
> *Shows:* the same staged change committed once the message fit.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `--no-verify` on a commit

```
NAME
  git commit --no-verify (-n) — skip the commit hooks

SYNTAX
  git commit --no-verify
  git commit -n

OPTIONS
  --no-verify, -n   do not run `pre-commit` and `commit-msg`

WHY
  For a real exception: a work-in-progress commit you must save now, or a hook
  that is itself broken.

PRECONDITION
  # It is one flag for both hooks; there is no way to skip only one (Try it 3).
  # On `git push`, `-n` is something else (Try it 4).

SCENARIOS
  Saving a half-finished state on a private branch.

WHAT IT DOES
  Git does not run the two hooks for that one commit. The hooks stay installed.
```

> **Try it 3 — one flag, two hooks** · about 6 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo "base" > app.js && git add -A && git commit -q -m "base"
> cat > .git/hooks/pre-commit << 'EOF'
> #!/bin/sh
> if git diff --cached -U0 | grep '^+' | grep -v '^+++' | grep -q "TODO"; then
>   echo "pre-commit: found TODO in staged changes, commit blocked"
>   exit 1
> fi
> exit 0
> EOF
> cat > .git/hooks/commit-msg << 'EOF'
> #!/bin/sh
> if ! head -n 1 "$1" | grep -qE "^(feat|fix|docs|chore|refactor):"; then
>   echo "commit-msg: message must start with feat:, fix:, docs:, chore: or refactor:"
>   exit 1
> fi
> exit 0
> EOF
> chmod +x .git/hooks/pre-commit .git/hooks/commit-msg
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 1
> ```
>
> **Task 1 — both rules broken, no flag**
>
> ```bash
> echo "// TODO: skip hooks" > app.js && git add -A
> git commit -q -m "no prefix at all" 2>&1; echo "exit $?"
> # pre-commit: found TODO in staged changes, commit blocked
> # exit 1
> ```
>
> *Shows:* `pre-commit` stopped the commit first, so `commit-msg` never ran.
>
> **Task 2 — the same commit with `--no-verify`**
>
> ```bash
> git commit -q -m "no prefix at all" --no-verify; echo "exit $?"
> # exit 0
> git log --oneline | wc -l
> # 2
> ```
>
> *Shows:* neither hook ran: the TODO and the bad message both went in.
>
> **Task 3 — `-n` is the same flag on a commit, and the hooks are still there**
>
> ```bash
> git commit -q --allow-empty -m "bad prefix" 2>&1; echo "exit $?"
> # commit-msg: message must start with feat:, fix:, docs:, chore: or refactor:
> # exit 1
> git commit -q --allow-empty -m "bad prefix" -n; echo "exit $?"
> # exit 0
> ```
>
> *Shows:* without a flag the message hook still blocks; `-n` skips it for that
> one commit. `--no-verify` changes one command, not the repository.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `pre-push`

```
NAME
  .git/hooks/pre-push — a program Git runs before a push transfers anything

SYNTAX
  .git/hooks/pre-push <remote-name> <remote-location>    plus lines on standard input
  git push --no-verify

OPTIONS
  --no-verify   do not run the `pre-push` hook (`git push -h`: "bypass pre-push hook")
  -n            NOT a bypass: it is `--dry-run` (Try it 4, Task 2)

WHY
  To refuse to push commits that fail a local check, before they reach a shared
  remote.

PRECONDITION
  # The standard input holds one line per ref: local ref, local object name,
  #   remote ref, remote object name (githooks page; Try it 4 prints it).

SCENARIOS
  Refusing to push commits with a work-in-progress marker.

WHAT IT DOES
  Non-zero exit aborts the push and nothing is pushed.
```

> **Try it 4 — what the hook receives** · about 7 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q --bare -b main remote.git
> git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> echo "base" > app.js && git add -A && git commit -q -m "base"
> git remote add origin ../remote.git
> cat > .git/hooks/pre-push << 'EOF'
> #!/bin/sh
> zero=0000000000000000000000000000000000000000
> echo "pre-push ran: $1 $2"
> while read local_ref local_oid remote_ref remote_oid; do
>   if [ "$remote_oid" = "$zero" ]; then state=new; else state=existing; fi
>   echo "stdin: $local_ref -> $remote_ref ($state)"
> done
> exit 1
> EOF
> chmod +x .git/hooks/pre-push
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git ls-remote --heads origin | wc -l
> # 0
> ```
>
> **Task 1 — a push the hook refuses**
>
> ```bash
> git push origin main 2>&1
> # pre-push ran: origin ../remote.git
> # stdin: refs/heads/main -> refs/heads/main (new)
> # error: failed to push some refs to '../remote.git'
> git ls-remote --heads origin | wc -l
> # 0
> ```
>
> *Shows:* two arguments (the remote's name and location) and one standard-input
> line for the one ref being pushed, whose remote object name is all zeroes
> because the branch does not exist there yet. The non-zero exit meant nothing
> was pushed.
>
> **Task 2 — `-n` is not a bypass**
>
> ```bash
> git push -n origin main 2>&1
> # pre-push ran: origin ../remote.git
> # stdin: refs/heads/main -> refs/heads/main (new)
> # error: failed to push some refs to '../remote.git'
> ```
>
> *Shows:* `git push -n` is `--dry-run`, and the hook still ran and still
> refused. People carry `-n` over from `git commit`; here it skips nothing.
>
> **Task 3 — `--no-verify`**
>
> ```bash
> git push -q --no-verify origin main; echo "exit $?"
> # exit 0
> git ls-remote --heads origin | wc -l
> # 1
> ```
>
> *Shows:* the hook did not run, and the push happened.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — a `pre-push` hook that does not depend on `@{u}`

```
NAME
  a pre-push hook that reads standard input — checks what is about to be pushed

SYNTAX
  while read local_ref local_oid remote_ref remote_oid; do ... done

OPTIONS
  none

WHY
  A hook that asks for `@{u}` (the upstream of the current branch) has nothing to
  look at while the branch has no upstream (Try it 5, Task 1 and 3).

PRECONDITION
  # For a ref that is new on the remote the remote object name is all zeroes:
  #   check only the commits no remote-tracking ref has (`--not --remotes`).
  # For a delete, the local object name is all zeroes: there is nothing to check.

SCENARIOS
  Any content check on pushed commits that has to work on a branch's first push.

WHAT IT DOES
  Looks at the commits each ref is about to send, whether or not tracking exists.
```

> **Try it 5 — the first-push gap** · about 10 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once. The hook in
> `.git/hooks` refuses a push that contains a commit whose message has "WIP",
> using `@{u}`. Setup also saves a second hook, `better-hook`, that reads
> standard input; Task 4 installs it.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q --bare -b main remote.git
> git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> echo "base" > app.js && git add -A && git commit -q -m "base"
> git remote add origin ../remote.git
> cat > .git/hooks/pre-push << 'EOF'
> #!/bin/sh
> if git log @{u}.. 2>/dev/null | grep -qi "wip"; then
>   echo "pre-push: refusing to push a commit with WIP in its message"
>   exit 1
> fi
> exit 0
> EOF
> chmod +x .git/hooks/pre-push
> cat > ../better-hook << 'EOF'
> #!/bin/sh
> zero=0000000000000000000000000000000000000000
> while read local_ref local_oid remote_ref remote_oid; do
>   [ "$local_oid" = "$zero" ] && continue
>   if [ "$remote_oid" = "$zero" ]; then
>     msgs=$(git log --format=%s "$local_oid" --not --remotes)
>   else
>     msgs=$(git log --format=%s "$remote_oid..$local_oid")
>   fi
>   if echo "$msgs" | grep -qi "wip"; then
>     echo "pre-push: refusing to push a commit with WIP in its message ($remote_ref)"
>     exit 1
>   fi
> done
> exit 0
> EOF
> chmod +x ../better-hook
> git commit -q --allow-empty -m "feat: WIP first"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git rev-parse @{u} 2>&1
> # fatal: no upstream configured for branch 'main'
> ```
>
> **Task 1 — the first push is not checked**
>
> ```bash
> git push -q origin main; echo "exit $?"
> # exit 0
> git ls-remote --heads origin | wc -l
> # 1
> ```
>
> *Shows:* the commit with "WIP" in its message was pushed. With no upstream,
> `git log @{u}..` fails (its error is hidden by `2>/dev/null`), the `grep` has
> nothing to match, and the hook exits 0: no error, no check.
>
> **Task 2 — once tracking exists, it works**
>
> ```bash
> git branch -q -u origin/main
> git commit -q --allow-empty -m "feat: WIP again"
> git push -q origin main 2>&1; echo "exit $?"
> # pre-push: refusing to push a commit with WIP in its message
> # error: failed to push some refs to '../remote.git'
> # exit 1
> ```
>
> *Shows:* the same hook blocks as soon as `main` has an upstream.
>
> **Task 3 — a new branch has the gap again**
>
> ```bash
> git reset -q --hard origin/main
> git switch -q -c feature
> git commit -q --allow-empty -m "feat: WIP on feature"
> git push -q -u origin feature; echo "exit $?"
> # exit 0
> git ls-remote --heads origin | wc -l
> # 2
> ```
>
> *Shows:* `main` has an upstream and `feature` does not, so the push of `feature`
> was unchecked. `-u` sets the upstream as part of this same push, so it does not
> help the hook on that push.
>
> **Task 4 — replace the hook with the one that reads standard input** (`better-hook`)
>
> ```bash
> cp ../better-hook .git/hooks/pre-push
> git switch -q main
> git switch -q -c feature2
> git commit -q --allow-empty -m "feat: WIP two"
> git push -q -u origin feature2 2>&1; echo "exit $?"
> # pre-push: refusing to push a commit with WIP in its message (refs/heads/feature2)
> # error: failed to push some refs to '../remote.git'
> # exit 1
> git ls-remote --heads origin | wc -l
> # 2
> ```
>
> *Shows:* the same new-branch push that slipped through in Task 3 is now
> refused, because the hook reads what Git says is being pushed and checks the
> commits no remote-tracking ref has.
>
> **Task 5 — a clean push and a delete still go through**
>
> ```bash
> git commit -q --amend --allow-empty -m "feat: two"
> git push -q -u origin feature2; echo "exit $?"
> # exit 0
> git push -q origin --delete feature2; echo "exit $?"
> # exit 0
> git ls-remote --heads origin | wc -l
> # 2
> ```
>
> *Shows:* a message without "WIP" passes, and a delete (whose local object name
> is all zeroes) is skipped by the hook's `continue`.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — `core.hooksPath` and sharing hooks

```
NAME
  core.hooksPath — the directory Git looks in for hooks

SYNTAX
  git config core.hooksPath <directory>

OPTIONS
  none

WHY
  `.git/hooks` is not part of what `clone` copies, so a rule enforced only there
  protects one machine. A tracked directory travels with the repository.

PRECONDITION
  # Each person still has to run the `git config` once per clone: the setting is
  #   local configuration, and `clone` does not copy that either (Try it 6).
  # With the setting in place, hooks in `.git/hooks` are no longer used (Try it 6).

SCENARIOS
  A team keeping its hook scripts in `.githooks/` in the repository.

WHAT IT DOES
  Changes where Git looks for hooks. The githooks page names it as the way to
  change the default `$GIT_DIR/hooks`.
```

> **Try it 6 — a clone has no hooks, a tracked directory can have them** · about 8 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q --bare -b main remote.git
> git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> echo "base" > app.js && git add -A && git commit -q -m "base"
> git remote add origin ../remote.git
> printf '#!/bin/sh\necho "pre-commit: not shared"\n' > .git/hooks/pre-commit
> chmod +x .git/hooks/pre-commit
> mkdir .githooks
> printf '#!/bin/sh\necho "shared hook ran"\n' > .githooks/pre-commit
> chmod +x .githooks/pre-commit
> git add .githooks && git commit -q --no-verify -m "Add shared hooks"
> git push -q origin main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> ls .git/hooks | grep -vc '\.sample$'
> # 1
> ```
>
> **Task 1 — a clone gets the files, not the hook**
>
> ```bash
> cd .. && git clone -q remote.git copy && cd copy
> git config user.name tryit && git config user.email tryit@lab.local
> ls .git/hooks | grep -vc '\.sample$'
> # 0
> ls .githooks
> # pre-commit
> echo "x" > x.txt && git add -A && git commit -q -m "x"; echo "exit $?"
> # exit 0
> ```
>
> *Shows:* the clone has no hook of its own: `.git/hooks` holds only the samples.
> The tracked `.githooks/pre-commit` came across like any file, but nothing runs
> it, so the commit printed nothing.
>
> **Task 2 — point Git at it**
>
> ```bash
> git config core.hooksPath .githooks
> echo "y" > y.txt && git add -A && git commit -q -m "y"; echo "exit $?"
> # shared hook ran
> # exit 0
> ```
>
> *Shows:* now it runs. The executable bit travelled with the file (Git records
> it), so only the setting was missing.
>
> **Task 3 — the old directory is no longer used**
>
> ```bash
> printf '#!/bin/sh\necho "old hook"\n' > .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
> echo "z" > z.txt && git add -A && git commit -q -m "z"
> # shared hook ran
> ```
>
> *Shows:* only the hook in the configured directory ran; the one in `.git/hooks`
> did not.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Hooks in `taskflow`

One continuous run in `src/`, as `demoit`. It builds the hooks from Part 2 in one
repository, meets the first-push gap, fixes it, and ends with a clone. Each step's
block holds commands only; the **Expected:** line says what to look for.

### Step 1 — Make the repository and the "server"

```bash
cd ~/git-mastery-labs/25a-git-hooks/src
git init -q --bare -b main remote.git
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A && git commit -q -m "base commit"
git remote add origin ../remote.git
ls .git/hooks | grep -c '\.sample$'
```

**Expected:** a count of the disabled sample hooks (`14` here; it depends on
the templates your Git was installed with). Samples never run.

### Step 2 — A `pre-commit` hook

```bash
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh
if git diff --cached -U0 | grep '^+' | grep -v '^+++' | grep -q "TODO"; then
  echo "pre-commit: found TODO in staged changes, commit blocked"
  exit 1
fi
exit 0
EOF
echo "// TODO: fix this later" > app.js
git add -A
git commit -q -m "add app with a todo" 2>&1 | grep -c "was ignored because it's not set as executable"
chmod +x .git/hooks/pre-commit
git reset -q --soft HEAD~1
git commit -q -m "add app with a todo" 2>&1; echo "exit $?"
git log --oneline | wc -l
```

**Expected:** `1` (the hint, and the commit went through), then, after
`chmod +x` and undoing that commit, the block message and `exit 1`, then `1`
commit in the log (only the base commit).

### Step 3 — A `commit-msg` hook

```bash
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/sh
if ! head -n 1 "$1" | grep -qE "^(feat|fix|docs|chore|refactor):"; then
  echo "commit-msg: message must start with feat:, fix:, docs:, chore: or refactor:"
  exit 1
fi
exit 0
EOF
chmod +x .git/hooks/commit-msg
echo "app v1" > app.js && git add -A
git commit -q -m "just a random message" 2>&1; echo "exit $?"
git commit -q -m "feat: add app v1"; echo "exit $?"
```

**Expected:** the `commit-msg` message and `exit 1`, then `exit 0`.

### Step 4 — Skip both with `--no-verify`

```bash
echo "// TODO: skip hooks" > app.js && git add -A
git commit -q -m "no prefix at all" --no-verify; echo "exit $?"
git log --oneline | wc -l
```

**Expected:** `exit 0`, then `3`. A TODO and a bad message went in, because one flag
skipped both hooks.

### Step 5 — A `pre-push` hook that uses `@{u}`

```bash
cat > .git/hooks/pre-push << 'EOF'
#!/bin/sh
if git log @{u}.. 2>/dev/null | grep -qi "wip"; then
  echo "pre-push: refusing to push a commit with WIP in its message"
  exit 1
fi
exit 0
EOF
chmod +x .git/hooks/pre-push
git commit -q --allow-empty -m "feat: WIP work in progress" --no-verify
git rev-parse @{u} 2>&1
git push -q origin main; echo "exit $?"
```

**Expected:** `fatal: no upstream configured for branch 'main'`, then `exit 0`. The
push with "WIP" in a message was not blocked (Try it 5, Task 1).

### Step 6 — With tracking, it works

```bash
git branch -q -u origin/main
git commit -q --allow-empty -m "feat: WIP still figuring this out" --no-verify
git push -q origin main 2>&1; echo "exit $?"
```

**Expected:** the refusal message, `error: failed to push some refs to
'../remote.git'`, and `exit 1`.

### Step 7 — A hook that reads standard input

```bash
cat > .git/hooks/pre-push << 'EOF'
#!/bin/sh
zero=0000000000000000000000000000000000000000
while read local_ref local_oid remote_ref remote_oid; do
  [ "$local_oid" = "$zero" ] && continue
  if [ "$remote_oid" = "$zero" ]; then
    msgs=$(git log --format=%s "$local_oid" --not --remotes)
  else
    msgs=$(git log --format=%s "$remote_oid..$local_oid")
  fi
  if echo "$msgs" | grep -qi "wip"; then
    echo "pre-push: refusing to push a commit with WIP in its message ($remote_ref)"
    exit 1
  fi
done
exit 0
EOF
git reset -q --hard origin/main
git switch -q -c experiment
git commit -q --allow-empty -m "feat: WIP experiment" --no-verify
git push -q -u origin experiment 2>&1; echo "exit $?"
git ls-remote --heads origin | wc -l
```

**Expected:** the refusal (naming `refs/heads/experiment`) and `exit 1`, then `1`
branch on the server. The new-branch push that would have slipped through is
refused.

### Step 8 — A clone does not get the hooks

```bash
cd ..
git clone -q remote.git fresh-clone
ls fresh-clone/.git/hooks | grep -vc '\.sample$'
```

**Expected:** `0`. `.git/hooks` is not copied by `clone`; Try it 6 shows
`core.hooksPath` for sharing them.

---

## Part 4 — Decision Guide

| You want to | Use | Why |
|---|---|---|
| Stop a commit by its content | `pre-commit` | Aborts before the commit exists (Try it 1) |
| Enforce a message format | `commit-msg`, read the file in `$1` | The argument is a file name (Try it 2) |
| Skip the commit hooks once | `git commit --no-verify` (or `-n`) | One flag, both hooks (Try it 3) |
| Skip `pre-push` once | `git push --no-verify` | `git push -n` is a dry run and does not skip it (Try it 4) |
| Check what is being pushed | `pre-push`, reading standard input | Works on a branch's first push (Try it 5) |
| Check what is being pushed, quick version | `git log @{u}..` | Only when the branch already has an upstream (Try it 5) |
| Share hooks with a team | Tracked directory plus `core.hooksPath` | `clone` does not copy `.git/hooks` (Try it 6) |

**When not to use `--no-verify`:** as a habit. It defeats the rule the hook
exists for, and a hook that people skip routinely is a hook to fix.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# INSTALL AND CHECK
# ─────────────────────────────────────────────────────
ls .git/hooks | grep -v '\.sample$'          # hooks that are actually installed
ls -l .git/hooks/pre-commit                  # is there an x in the permissions?
chmod +x .git/hooks/pre-commit               # required; otherwise Git ignores it and prints a hint
git config --get core.hooksPath              # empty (exit 1) means .git/hooks is used

# ─────────────────────────────────────────────────────
# BYPASS (one command only)
# ─────────────────────────────────────────────────────
git commit --no-verify                       # skips pre-commit and commit-msg (-n too)
git push --no-verify                         # skips pre-push (-n is --dry-run here)

# ─────────────────────────────────────────────────────
# WHAT THE HOOKS RECEIVE
# ─────────────────────────────────────────────────────
# commit-msg: $1 is the message file's name      (.git/COMMIT_EDITMSG in Try it 2)
# pre-push:   $1 remote name, $2 remote location; stdin: <local-ref> <local-oid> <remote-ref> <remote-oid>
git rev-parse @{u}                           # fails while the branch has no upstream
```

---

## What You Learned

- ✅ Blocked a commit, a message and a push with an exit status
- ✅ Saw that a hook without the executable bit does not run, and that Git says so
- ✅ Saw that `--no-verify` skips both commit hooks, and that `git push -n` is a
  dry run that still runs `pre-push`
- ✅ Watched a `pre-push` hook that uses `@{u}` check nothing on a branch's first
  push, and replaced it with one that reads what Git sends
- ✅ Saw that `clone` copies no hooks, and that `core.hooksPath` points Git at a
  tracked directory

---

## Key Takeaways

1. **Exit status is the whole mechanism.** Zero lets the command go on; non-zero aborts it before the commit or push happens (Try it 1, 4).

2. **A hook needs the executable bit, and Git tells you when it is missing.** It prints a hint and carries on without the hook (Try it 1).

3. **`commit-msg` gets a file name, not the message.** Read the file (Try it 2, Break-Fix 4).

4. **`--no-verify` skips both commit hooks in one flag, for that one command.** On a push, `-n` is a dry run, not a bypass (Try it 3, 4).

5. **A `pre-push` hook that uses `@{u}` checks nothing on a branch's first push.** Read the standard input instead (Try it 5).

6. **A hook that checks a diff should look at added lines only.** Otherwise it blocks the commit that fixes the problem (Try it 1, Task 3).

7. **Hooks are local.** `clone` does not copy `.git/hooks`; `core.hooksPath` plus a tracked directory is the way to share them (Try it 6).

---

## Quick Commands Reference

| Command | What it does |
|---|---|
| `chmod +x .git/hooks/<name>` | Make a hook runnable |
| `git commit --no-verify` / `-n` | Skip `pre-commit` and `commit-msg` |
| `git push --no-verify` | Skip `pre-push` |
| `git push -n` | A dry run (the hook still runs) |
| `git rev-parse @{u}` | The upstream of this branch; fails if none |
| `git push -u origin <branch>` | Push and set the upstream (after the hook ran) |
| `git config core.hooksPath <dir>` | Look for hooks in `<dir>` |
| `ls .git/hooks \| grep -v '\.sample$'` | List installed hooks |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A hook never runs, and Git printed `hint: ... was ignored because it's not set as executable` | No executable bit | `chmod +x .git/hooks/<name>` |
| A hook never runs and no hint appears | Wrong name (for example, still `.sample`), or `core.hooksPath` points elsewhere | `ls .git/hooks`; `git config --get core.hooksPath` |
| A `pre-push` check never blocks the first push of a branch | The hook uses `@{u}`, which does not exist yet | Read the standard input (Try it 5) |
| `git push -n` still ran the hook | `-n` is `--dry-run` on push | `git push --no-verify` |
| A `commit-msg` hook rejects every message | It tests `$1` as text, but `$1` is a file name | Read the file: `head -n 1 "$1"` (Break-Fix 4) |
| A teammate does not get the hooks | `clone` does not copy `.git/hooks` | Track a directory and set `core.hooksPath` (Try it 6) |
| A hook blocks the commit that removes the thing it checks for | It greps the whole diff | Check added lines only (Try it 1, Task 3) |

---

## Break-Fix Scenario

All four commands were replayed. The `src/break-fix` repository is its own; it
does not touch the walkthrough's.

```bash
mkdir -p ~/git-mastery-labs/25a-git-hooks/src/break-fix
cd ~/git-mastery-labs/25a-git-hooks/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js && git add -A && git commit -q -m "base"
git init -q --bare -b main ../break-fix-remote.git
git remote add origin ../break-fix-remote.git
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — a pre-commit hook that should block everything
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh
echo "checking..."
exit 1
EOF
echo "change" >> app.js && git add -A
git commit -q -m "should be blocked" 2>&1 | grep -c "was ignored"
git log --oneline | wc -l
rm .git/hooks/pre-commit

# Command 2 — a pre-push hook with @{u}, tested on a new branch
git switch -q -c feature-branch
cat > .git/hooks/pre-push << 'EOF'
#!/bin/sh
if git log @{u}.. 2>/dev/null | grep -qi "temp"; then
  exit 1
fi
exit 0
EOF
chmod +x .git/hooks/pre-push
git commit -q --allow-empty -m "temp debugging commit"
git push -q -u origin feature-branch; echo "exit $?"
git ls-remote --heads origin | wc -l

# Command 3 — skip a hook that blocks every push, with -n
printf '#!/bin/sh\necho "pre-push: blocked"\nexit 1\n' > .git/hooks/pre-push
git push -n origin feature-branch 2>&1; echo "exit $?"

# Command 4 — a commit-msg hook that tests "$1" as text
rm .git/hooks/pre-push
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/sh
if ! echo "$1" | grep -qE "^(feat|fix):"; then
  echo "commit-msg: message must start with feat: or fix:"
  exit 1
fi
exit 0
EOF
chmod +x .git/hooks/commit-msg
git commit -q --allow-empty -m "feat: add something" 2>&1; echo "exit $?"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Command 1 — the hook did not run**

```
1
2
```

The first line is the count of Git's "was ignored" hint (the other hint line
mentions `advice.ignoredHook`); the second shows the commit was made. The hook
file had no executable bit, so Git skipped it (Try it 1, Task 1).

Fix: `chmod +x .git/hooks/pre-commit`. After it, the same commit prints
`checking...` and is aborted.

---

**Command 2 — the hook did not block the first push of the branch**

```
exit 0
1
```

The push went through with "temp" in a message. `feature-branch` had no upstream
when the hook ran (`-u` sets it as part of this push), so `git log @{u}..` failed
silently and the check found nothing (Try it 5).

Fix: read the standard input, as in Try it 5, Task 4. With that hook the same push
is refused.

---

**Command 3 — `-n` did not skip the hook**

```
pre-push: blocked
error: failed to push some refs to '../break-fix-remote.git'
exit 1
```

`git push -n` is `--dry-run`, so the hook still ran (Try it 4, Task 2).

Fix: `git push --no-verify origin feature-branch`.

---

**Command 4 — every message is rejected**

```
commit-msg: message must start with feat: or fix:
exit 1
```

`$1` is the name of the message file (`.git/COMMIT_EDITMSG`), not the message,
so `grep` tested the file name and never matched (Try it 2).

Fix: read the file: `head -n 1 "$1" | grep -qE "^(feat|fix):"`.

</details>

---

## Interview Prep

**Q1. A commit that a `pre-commit` hook should have blocked went through. What do you check first?**
The executable bit (`ls -l .git/hooks/pre-commit`). A hook without it is not run (githooks page), and Git printed a hint saying so, which is easy to miss in a script's output (Try it 1, Task 1). Then the hook's name (no `.sample`), then `git config --get core.hooksPath`: if it is set, `.git/hooks` is not used (Try it 6, Task 3).

**Q2. A `pre-push` hook worked in testing but did not catch a bad commit on a new branch. Why?**
It looked at `@{u}`, which does not exist until the branch has an upstream, and `-u` sets that as part of the push, after the hook ran. The `git log @{u}..` failed, the error was hidden, and the hook exited 0 (Try it 5, Task 1 and 3). Read the lines Git sends on standard input and check the commits each ref is about to send (Task 4).

**Q3. Why can't a team rely on `.git/hooks`?**
`clone` does not copy it (Try it 6, Task 1). Keep the scripts in a tracked directory and have each person set `core.hooksPath` once, or use a tool that does that on install (Demo 25b). The setting is local configuration, so a fresh clone is unprotected until it is set.

**Q4. What does `--no-verify` do, and what does `-n` mean?**
On a commit it skips `pre-commit` and `commit-msg` for that one command, with the hooks still installed (Try it 3). `git commit -n` is the same flag. On a push, `--no-verify` skips `pre-push`, and `git push -n` is `--dry-run`, which still runs the hook (Try it 4, Task 2).

**Q5. Your `pre-commit` hook greps `git diff --cached` for "TODO" and blocks the commit that removes the last one. Why?**
The whole diff includes removed lines, so it still contains the word. Look at added lines only (`git diff --cached -U0 | grep '^+' | grep -v '^+++'`) (Try it 1, Task 3).

---

## What's Next

**Next: Demo 25b — Husky, lint-staged & commitlint.** Husky automates what
Try it 6 did by hand (a tracked hooks directory and `core.hooksPath`); lint-staged
and commitlint are tools called from the hooks.

It closes Section 6, after which the Section 6 milestone (Cold Recall, Hands-On
Practical, Command Quiz, Pass Criteria across Demos 21a–25b) is due.

---

## References

| Topic | Resource |
|---|---|
| githooks documentation | https://git-scm.com/docs/githooks |
| Git Hooks (Pro Git) | https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks |
| git-push documentation (`--no-verify`, `--dry-run`) | https://git-scm.com/docs/git-push |
| git-commit documentation (`--no-verify`) | https://git-scm.com/docs/git-commit |
| git-config documentation (`core.hooksPath`) | https://git-scm.com/docs/git-config |

---

## Appendix — Anki Cards

**25a-git-hooks-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::25a-git-hooks
#separator:Comma
#columns:Front,Back,Tags
"What decides whether a hook stops the command it is attached to?","Its exit status: non-zero aborts the command, zero lets it go on. Replayed: a pre-commit hook exiting 1 left the log unchanged and the change staged.","demo25a hooks exit-status"
"What happens when a hook file is not executable?","Git does not run it and prints a hint that it was ignored because it is not set as executable. The commit goes through. Replayed on 2.56.1 and 2.43.0.","demo25a hooks executable-bit"
"What does a commit-msg hook receive as its argument?","The name of the file that holds the message (.git/COMMIT_EDITMSG in the replay), not the message text. Read it with head -n 1 ""$1"".","demo25a hooks commit-msg-argument"
"What does git commit --no-verify skip?","pre-commit and commit-msg together, for that one commit. There is no flag to skip only one. -n is the same flag on commit.","demo25a hooks no-verify"
"What does git push -n do?","It is --dry-run, not a bypass. Replayed: the pre-push hook still ran and refused. Use git push --no-verify to skip it.","demo25a hooks push-n-dry-run"
"What does Git pass to a pre-push hook?","Two arguments (remote name and location) and, on standard input, one line per ref: local ref, local object name, remote ref, remote object name (githooks page; replayed).","demo25a hooks pre-push-input"
"What is the remote object name for a branch that is new on the remote?","All zeroes. A ref being deleted has (delete) as local ref and an all-zeroes local object name.","demo25a hooks pre-push-zero"
"Why does a pre-push hook that uses @{u} miss the first push of a branch?","The branch has no upstream yet (-u sets it as part of the push), so git log @{u}.. fails silently and the check finds nothing. Replayed: a WIP commit was pushed unchecked.","demo25a hooks first-push-gap"
"How can a pre-push hook check a branch's first push?","Read standard input; for a new ref (zero remote object name) check the commits no remote-tracking ref has: git log <local-oid> --not --remotes.","demo25a hooks stdin-robust"
"Why should a pre-commit hook check added lines only?","git diff --cached also contains removed lines, so a whole-diff grep for TODO blocks the commit that removes the TODO. Use grep '^+' and drop '^+++'.","demo25a hooks added-lines"
"Are hooks copied by git clone?","No. A fresh clone had only the .sample files (0 other hooks). Tracked files in the repository, including a hooks directory, are copied.","demo25a hooks not-cloned"
"How do you point Git at a tracked hooks directory?","git config core.hooksPath .githooks, run once per clone. Replayed: the shared hook ran, and the hook in .git/hooks no longer did.","demo25a hooks hooks-path"
"Where does Git run a hook from?","The root of the working tree in a non-bare repository (githooks page). Hooks on the receiving side of a push run in the git directory.","demo25a hooks working-directory"
```

---

## Appendix — Quiz

**25a-git-hooks-quiz.md:**

````markdown
# Quiz — Demo 25a: Git Hooks Fundamentals

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 25b.

---

**Q1.** What decides whether a hook stops the command it is attached to?

- A) Its file name alone
- B) Whether it prints anything
- C) A setting per hook in `.git/config`
- D) Its exit status: non-zero aborts, zero allows

<details>
<summary>Answer</summary>

**D** — Try it 1: exit 1 left the log unchanged.

</details>

---

**Q2.** A hook file exists but has no executable bit. What happens on `git commit`?

- A) The commit is blocked as a precaution
- B) Git runs it through a default shell
- C) Git skips it and prints a hint that it was ignored
- D) Git deletes the file

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 1.

</details>

---

**Q3.** What is `$1` in a `commit-msg` hook?

- A) The commit message text
- B) The name of the file that holds the message
- C) The commit hash
- D) The branch name

<details>
<summary>Answer</summary>

**B** — Try it 2: `.git/COMMIT_EDITMSG`.

</details>

---

**Q4.** A staged change breaks both a `pre-commit` rule and a `commit-msg` rule. You run `git commit` with no flags. What do you see?

- A) Both hooks' messages
- B) Only the `pre-commit` message, because it aborted first
- C) Only the `commit-msg` message
- D) Nothing; the commit succeeds

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 1.

</details>

---

**Q5.** What does `git commit --no-verify` skip?

- A) Only `pre-commit`
- B) Only `commit-msg`
- C) Every hook, permanently
- D) Both `pre-commit` and `commit-msg`, for that commit

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2 and 3.

</details>

---

**Q6.** You run `git push -n` hoping to skip a `pre-push` hook. What happens?

- A) It is a dry run and the hook still runs
- B) The hook is skipped
- C) The push is forced
- D) Git asks for confirmation

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 2.

</details>

---

**Q7.** What is on a `pre-push` hook's standard input?

- A) Nothing
- B) The commit messages being pushed
- C) One line per ref: local ref, local object name, remote ref, remote object name
- D) The remote's URL

<details>
<summary>Answer</summary>

**C** — Part 1 (githooks page); Try it 4, Task 1.

</details>

---

**Q8.** Why can a `pre-push` hook that uses `@{u}` miss the first push of a branch?

- A) `pre-push` does not run on a first push
- B) `-u` is implied
- C) The branch has no upstream yet, so `git log @{u}..` fails and the check finds nothing
- D) First pushes are always forced

<details>
<summary>Answer</summary>

**C** — Try it 5, Task 1 and 3.

</details>

---

**Q9.** For a branch that is new on the remote, what is the remote object name on the hook's standard input?

- A) The local object name
- B) Empty
- C) The previous commit
- D) All zeroes

<details>
<summary>Answer</summary>

**D** — Part 1; Try it 4, Task 1 printed `(new)`.

</details>

---

**Q10.** Your `pre-commit` hook greps all of `git diff --cached` for "TODO". Why is that a problem?

- A) It is too slow
- B) It also matches removed lines, so it blocks the commit that removes the TODO
- C) `grep` cannot read diffs
- D) It ignores added lines

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 3.

</details>

---

**Q11.** A fresh `git clone` of a repository whose owner has three hooks installed in `.git/hooks` contains:

- A) All three hooks
- B) Only `pre-commit`
- C) The hooks, but not executable
- D) Only the `.sample` hooks

<details>
<summary>Answer</summary>

**D** — Try it 6, Task 1.

</details>

---

**Q12.** What does `git config core.hooksPath .githooks` do?

- A) Copies the hooks into `.git/hooks`
- B) Makes Git look for hooks in `.githooks` (and no longer in `.git/hooks`)
- C) Makes hooks run on the server
- D) Disables all hooks

<details>
<summary>Answer</summary>

**B** — Try it 6, Task 2 and 3.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 25b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
````