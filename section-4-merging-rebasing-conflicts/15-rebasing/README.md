# Demo 15 — Rebasing: How It Actually Works

## Overview

Demo 13 covered merging — combining two histories via a new commit that
records both parents. Rebase is a fundamentally different answer to the
same underlying problem: instead of recording that two histories
diverged and reconverged, it rewrites one side's commits as if they'd
been made on top of the other all along.

This is the same "new object, new hash" pattern from Demo 08's `amend`
and Demo 13's `--squash`, just applied to an entire sequence of commits
at once — and it carries the same shared-history risk `amend` did,
scaled up.

> **Back to the object model:** a rebase writes new commits that keep the original author and record whoever ran the rebase as committer. The two fields are explained in Demo 05 (Part 3).

**What this demo covers:**

- Basic `git rebase` — replaying commits onto a new base, and why every
  replayed commit gets a new hash
- Interactive rebase (`git rebase -i`) — squash, reword, drop, reorder —
  the exact mechanics behind SourceTree's Interactive Rebase panel from
  Demo 12a
- Rebase conflicts — using the exact same markers and resolution
  mechanics as Demo 14, just mid-replay
- The golden rule of rebasing — shown with a real push rejection and a
  real pull failure, not just stated as a warning
- `git rebase --onto` — replaying only a specific range of commits onto
  a different base entirely

> **Checkpoint note:** basic rebase, interactive rebase, the golden
> rule, and `--onto` are each substantial — longer than standard
> budget. One checkpoint is marked below.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 14 complete | Conflict markers, stages 1/2/3 | You can read `<<<<<<< HEAD` markers without looking anything up |
| Demo 08 complete | `amend`'s new-hash-on-same-parent pattern, shared-history risk | You can explain why amending a pushed commit diverges history |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 15 uses its own isolated repository — `src/taskflow-rebase/` — for
> the walkthrough. The Try it units build their own throwaway repositories
> in `src/try-it/`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git rebase <branch>` | Replays the current branch's unique commits, one at a time, onto the tip of `<branch>` — each replayed commit gets a new hash |
| Interactive rebase (`-i`) | Edit the plan before replaying: `pick`, `squash`, `reword`, `drop`, or reorder each commit |
| Rebase conflicts | Can occur mid-replay, using the exact same markers/stages from Demo 14 — resolved with `git add` then `git rebase --continue` (or `--skip`, or `--abort`) |
| The golden rule | Never rebase commits that have already been pushed/shared — shown with a real push rejection and pull divergence, not just stated |
| `git rebase --onto` | Replay only a specific commit range onto a different base entirely, excluding everything before that range |

---

## Directory Structure

```
15-rebasing/
├── README.md                              # this file
├── 15-rebasing-anki.csv                   # Anki flashcard deck
├── 15-rebasing-quiz.md                    # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── taskflow-rebase/                   # walkthrough repo
    ├── taskflow-shared.git/               # bare "server" (Step 5)
    ├── taskflow-teammate/                 # teammate clone for Step 5
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-rebase/
src/taskflow-shared.git/
src/taskflow-teammate/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 14.*

1. What does the index hold for a conflicted path — how many stages,
   and what does each represent?
2. Why can't a binary file conflict use markers, and how is it resolved
   instead?
3. What is a real, documented limitation of VS Code's "Accept Current
   Change" button?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Up to three: stage 1 (common ancestor), stage 2 (`HEAD`/"ours"),
stage 3 (the merged-in branch/"theirs") — instead of the normal single
stage-0 entry.

**2.** Markers are literal text inserted between lines; binary data has
no line concept, so inserting text would corrupt it. Resolved wholesale
with `git checkout --ours` or `--theirs`, then `git add`.

**3.** Per VS Code's documentation, it applies per conflict block, not per
individual line — a block with several intermixed changes is all-or-nothing
for that button; finer control needs manual editing in the Result pane.

</details>

---

## Part 1 — Rebase vs Merge: Same Goal, Different History Shape

```
┌─────────────────────────────────────────────────────────────────────────┐
│  SAME STARTING POINT, TWO DIFFERENT RESULTS                             │
│                                                                         │
│  MERGE (Demo 13):                                                       │
│    *   Merge commit — two parents, records BOTH histories exactly       │
│    |\    as they happened                                               │
│    | *  feature commit (original hash, unchanged)                       │
│    * |  main commit                                                     │
│    |/                                                                   │
│    *  common ancestor                                                   │
│                                                                         │
│  REBASE:                                                                │
│    *  feature commit — REPLAYED, brand new hash                         │
│    *  main commit                                                       │
│    *  common ancestor                                                   │
│    (completely linear — no trace a separate branch ever existed,        │
│     same "no trace" property as a fast-forward from Demo 13)            │
└─────────────────────────────────────────────────────────────────────────┘
```

Try it 1 shows the same commit before and after a rebase:

> **Try it 1 — the same commit before and after a rebase** · about 5 minutes
>
> `feature/x` has one commit on top of the starting commit, and `main` has
> moved on with its own commit since. `feature/x` is checked out. The setup
> commits use fixed dates, so the output is the same for everyone. `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit. A terminal also prints branch and tag names in parentheses after
> some hashes in `git log` output, for example `(HEAD -> main)`; the output
> here shows them only where the command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/x
> echo "feature line" >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'Add feature line'
> git switch -q main
> echo "main line" > readme.md
> git add readme.md
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Add main line'
> git switch -q feature/x
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/feature/x
> git log --oneline --all --graph
> # * <h1> Add main line
> # | * <h2> Add feature line
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — note the commit's hash**
>
> ```bash
> git rev-parse HEAD
> # <h2>
> ```
>
> *Shows:* `HEAD` is the "Add feature line" commit; the hash is its
> identity.
>
> **Task 2 — rebase onto `main` and look again**
>
> ```bash
> git rebase main
> # Rebasing (1/1)
> # Successfully rebased and updated refs/heads/feature/x.
> git rev-parse HEAD
> # <h4>
> git log --oneline --graph --all
> # * <h4> Add feature line
> # * <h1> Add main line
> # * <h3> Initial project structure
> ```
>
> *Shows:* the commit has a different hash: replaying it on top of `main`'s
> new tip created a new commit object. The graph is a single straight line
> and `feature/x` sits right after `main`, as if the work had been done
> after `main`'s commit all along.
>
> **Task 3 — the old commit still exists for now**
>
> ```bash
> git rev-parse ORIG_HEAD
> # <h2>
> ```
>
> *Shows:* `ORIG_HEAD` is where `HEAD` was before the rebase: the first hash
> from Task 1. The original commit is unreachable from any branch but not
> deleted (Demo 09 covers how such commits are found and eventually cleaned
> up).
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 2 — Command Introductions

### Command introduction — `git rebase` (basic)

```
NAME
  git rebase <branch> — replay the current branch's unique commits
                         onto the tip of <branch>

SYNTAX
  git rebase main             replay current branch's commits onto main
  git rebase --continue        resume after resolving a conflict
  git rebase --skip            skip the current commit entirely
  git rebase --abort           cancel, return to the pre-rebase state

OPTIONS
  -q                 quiet: hides the "Rebasing (1/1)" progress lines
                      (the Try it units use it to keep output short)
  --continue/--skip/--abort, shown in SYNTAX, are the conflict-recovery
  commands. Interactive mode (-i) is covered in its own dedicated
  introduction below.

WHY
  Same motivation as Demo 13's --no-ff vs fast-forward choice, from the
  opposite direction: instead of recording that history diverged and
  reconverged, rebase makes it look like it never diverged at all.

PRECONDITION
  # Requires a clean working directory
  # Each replayed commit is a NEW commit object — same "new hash on
  #   same content" pattern as Demo 08's amend

SCENARIOS
  Bringing a purely local, unshared branch up to date with main without
  a merge commit. Keeping a long-lived branch's diff small and
  reviewable by periodically replaying it onto main's latest tip.
  Preparing a branch to land as a clean, linear patch before opening a
  pull request.

WHAT IT DOES
  For each commit unique to the current branch (found the same way
  Demo 10's merge-base computes divergence), Git computes that commit's
  diff, then re-applies it on top of the target branch's tip as a brand
  new commit. The original commits become unreachable from the branch
  (same "unreachable but not yet deleted" pattern from Demo 08/09) —
  recoverable via reflog until git gc runs.
```

---

### Command introduction — interactive rebase

```
NAME
  git rebase -i <base> — edit the plan before replaying

SYNTAX
  git rebase -i HEAD~3         interactively rebase the last 3 commits
  git rebase -i <base-hash>    interactively rebase everything since
                                 that commit

OPTIONS
  none beyond the in-editor plan actions (pick/squash/reword/drop) —
  these are written into the interactive plan itself, not passed as
  command-line flags.

WHY
  Same use case as Demo 08's reset --soft squash pattern, but with full
  control over EVERY commit in the range, not just squashing them all
  into one — reword messages, drop unwanted commits, reorder them, all
  in the same operation.

PRECONDITION
  # Requires a clean working directory, same as any rebase. Each
  #   rewritten commit gets a new hash — same as any rebase (Demo 08's
  #   amend pattern), doubly true here since potentially several
  #   commits change at once.

SCENARIOS
  Squashing a string of "wip" commits into one meaningful commit before
  a PR review. Fixing a typo in an old commit message without touching
  its content. Dropping a debug or scratch commit that never should
  have been committed. Reordering commits so a later refactor lands
  before the feature that depends on it.

WHAT IT DOES
  Presents a plan — one line per commit, oldest first, each prefixed
  "pick" by default. Changing "pick" to "squash" combines that commit
  into the one above it. "reword" stops to let you edit just the
  message. "drop" (or deleting the line) excludes that commit entirely.
  Reordering the lines replays commits in the new order. Git then
  executes this plan commit by commit, same replay mechanism as a
  basic rebase.
```

Try it 2 shows the plan, then squashes two "wip" commits and rewords a third:

> **Try it 2 — interactive rebase: the plan, `squash` and `reword`** · about 8 minutes
>
> `main` holds the starting commit followed by three commits: two "wip"
> attempts and one with a typo in its message. A real interactive rebase
> opens your editor on the plan. So this lab can run anywhere, it edits the
> plan with a command instead: `GIT_SEQUENCE_EDITOR` names the program Git
> runs on the plan file, and `GIT_EDITOR` the one it runs on a message file
> (`true` accepts the message as it is). `sed -i.bak` edits a file in place
> and works on both Linux and macOS. `-q` keeps Git's progress output out of
> the way. The setup commits use fixed dates, so the output is the same for
> everyone. `<h1>`, `<h2>` stand for hashes (yours differ): the same label
> means the same commit. A terminal also prints branch and tag names in
> parentheses after some hashes in `git log` output, for example
> `(HEAD -> main)`; the output here shows them only where the command has
> `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> echo "wip: attempt 1" >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'wip: attempt 1'
> echo "wip: attempt 2" >> app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am 'wip: attempt 2'
> echo "fix tpyo in message" >> app.js
> at 2024-01-10T10:03:00+0000 git commit -q -am 'fix tpyo in message'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline
> # <h1> fix tpyo in message
> # <h2> wip: attempt 2
> # <h3> wip: attempt 1
> # <h4> Initial project structure
> ```
>
> **Task 1 — look at the plan**
>
> ```bash
> GIT_SEQUENCE_EDITOR="head -n 3" git rebase -q -i HEAD~3
> # pick <h3> # wip: attempt 1
> # pick <h2> # wip: attempt 2
> # pick <h1> # fix tpyo in message
> ```
>
> *Shows:* `head -n 3` printed the first three lines of the plan Git wrote,
> oldest commit first, each starting with `pick`. It changed nothing, so
> every commit was kept as it was.
>
> **Task 2 — squash the second commit into the first**
>
> ```bash
> GIT_SEQUENCE_EDITOR="sed -i.bak '2s/^pick/squash/'" \
>   GIT_EDITOR=true git rebase -q -i HEAD~3
> # [detached HEAD <h5>] wip: attempt 1
> #  Date: Wed Jan 10 10:01:00 2024 +0000
> #  1 file changed, 2 insertions(+)
> git log --oneline
> # <h6> fix tpyo in message
> # <h5> wip: attempt 1
> # <h4> Initial project structure
> git log -n 1 --format=%B HEAD~1
> # wip: attempt 1
> #
> # wip: attempt 2
> #
> ```
>
> *Shows:* line 2 of the plan became `squash`: "attempt 2" was folded into
> "attempt 1". Three commits became two, and the squashed commit's message
> is both messages joined (a real editor would open here so you can tidy
> it).
>
> **Task 3 — reword the last commit**
>
> ```bash
> GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/reword/'" \
>   GIT_EDITOR="sed -i.bak '1s/.*/Fix typo in commit message/'" \
>   git rebase -q -i HEAD~1
> # [detached HEAD <h7>] Fix typo in commit message
> #  Date: Wed Jan 10 10:03:00 2024 +0000
> #  1 file changed, 1 insertion(+)
> git log --oneline
> # <h7> Fix typo in commit message
> # <h5> wip: attempt 1
> # <h4> Initial project structure
> ```
>
> *Shows:* `reword` kept the commit's content and stopped to let the message
> be edited: here the editor command replaced the first line of the message.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Rebase conflicts — the same mechanics as Demo 14, mid-replay

Try it 3 drops a commit that a later commit depends on, then leaves the
conflict two ways:

> **Try it 3 — a rebase conflict: continue or abort** · about 8 minutes
>
> `main` holds the starting commit and then three commits that each add a
> line to `app.js`: "keep1", then an accidental "drop me" line, then
> "keep2". The plan will drop the middle commit, but the last commit was
> written on top of it, so replaying it conflicts. `GIT_SEQUENCE_EDITOR`
> edits the plan with a command, as in the previous lab. The setup commits
> use fixed dates, so the output is the same for everyone. `<h1>`, `<h2>`
> stand for hashes (yours differ): the same label means the same commit. A
> terminal also prints branch and tag names in parentheses after some hashes
> in `git log` output, for example `(HEAD -> main)`; the output here shows
> them only where the command has `--decorate`. Long output lines are wrapped.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> echo keep1 >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'keep this one'
> echo 'drop me' >> app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am 'accidental debug commit'
> echo keep2 >> app.js
> at 2024-01-10T10:03:00+0000 git commit -q -am 'keep this too'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline
> # <h1> keep this too
> # <h2> accidental debug commit
> # <h3> keep this one
> # <h4> Initial project structure
> ```
>
> **Task 1 — drop the middle commit**
>
> ```bash
> GIT_SEQUENCE_EDITOR="sed -i.bak '2s/^pick/drop/'" git rebase -q -i HEAD~3
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # error: could not apply <h1>... keep this too
> # hint: Resolve all conflicts manually, mark them as resolved with
> # hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
> # hint: You can instead skip this commit: run "git rebase --skip".
> # hint: To abort and get back to the state before "git rebase", run "git
> #   rebase --abort".
> # hint: Disable this message with "git config set advice.mergeConflict false"
> # Could not apply <h1>... # keep this too
> git status
> # interactive rebase in progress; onto <h4>
> # Last commands done (3 commands done):
> #    drop <h2> # accidental debug commit
> #    pick <h1> # keep this too
> #   (see more in file .git/rebase-merge/done)
> # No commands remaining.
> # You are currently rebasing branch 'main' on '<h4>'.
> #   (fix conflicts and then run "git rebase --continue")
> #   (use "git rebase --skip" to skip this patch)
> #   (use "git rebase --abort" to check out the original branch)
> #
> # Unmerged paths:
> #   (use "git restore --staged <file>..." to unstage)
> #   (use "git add <file>..." to mark resolution)
> #     both modified:   app.js
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> cat app.js
> # base
> # keep1
> # <<<<<<< HEAD
> # =======
> # drop me
> # keep2
> # >>>>>>> <h1> (keep this too)
> ```
>
> *Shows:* replaying "keep this too" conflicts, because it expected the
> "drop me" line to be there. Same markers as Demo 14. `git status` says you
> are in the middle of a rebase and names the three ways out: `--continue`,
> `--skip` and `--abort`.
>
> **Task 2 — get out with `--abort`**
>
> ```bash
> git rebase --abort
> git log --oneline
> # <h1> keep this too
> # <h2> accidental debug commit
> # <h3> keep this one
> # <h4> Initial project structure
> git status -sb
> # ## main
> ```
>
> *Shows:* `--abort` restores the branch exactly as it was before the
> rebase: all four commits, with the original hashes.
>
> **Task 3 — try again, resolve and continue**
>
> ```bash
> GIT_SEQUENCE_EDITOR="sed -i.bak '2s/^pick/drop/'" \
>   git rebase -q -i HEAD~3 2>/dev/null
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> printf '%s\n' base keep1 keep2 > app.js
> git add app.js
> GIT_EDITOR=true git rebase --continue
> # [detached HEAD <h5>] keep this too
> #  1 file changed, 1 insertion(+)
> git log --oneline
> # <h5> keep this too
> # <h3> keep this one
> # <h4> Initial project structure
> ```
>
> *Shows:* same conflict, resolved by writing the file you want, then `git
> add` and `git rebase --continue` (not `git commit`). `GIT_EDITOR=true`
> accepts the commit message that a real `--continue` would show you in your
> editor. The dropped commit is gone from the history.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Three ways out of a rebase conflict**, as Git's own hint text lists
> them at the moment of the conflict: `git rebase --continue` (after
> resolving and staging), `git rebase --skip` (drop this specific commit
> entirely and move to the next; Try it 3 does not run it) and `git rebase
> --abort` (cancel everything, return to the exact pre-rebase state: same
> safety net as `merge --abort`; Task 2 shows it).

---

> **Checkpoint:** basic rebase, interactive rebase, and rebase conflicts
> are covered. The golden rule and `--onto` remain — independent enough
> to stop here and resume without losing anything.

---

### The golden rule of rebasing

```
THE RULE
  Never rebase commits that other people already have.

WHY THIS IS THE SAME RISK AS DEMO 08's AMEND, JUST AT SCALE
  Rebase gives every replayed commit a new hash on a new parent chain
  — exactly what amend does to a single commit. If anyone already has
  the original commits, their history and yours now diverge, the same
  way an amended-and-pushed commit diverged in Demo 08 — except a rebase
  can rewrite many commits at once instead of one.
```

Try it 4 uses a bare repository standing in for a server plus two clones,
the same two-copies idea as Demo 08's amend test:

> **Try it 4 — the golden rule: rebase what is already shared** · about 8 minutes
>
> Three folders: `shared.git` is a bare repository standing in for a server,
> `alice` is your clone and `bob` is a teammate's clone. `feature/x` has
> been pushed and bob has it; `main` has moved on since. You are alice, on
> `feature/x`, and the lab runs commands in bob's folder with `git -C
> ../bob`. Pushing and cloning are covered later in the series; here they
> only provide a second copy of the history. The setup commits use fixed
> dates, so the output is the same for everyone. `<h1>`, `<h2>` stand for
> hashes (yours differ): the same label means the same commit. A terminal also
> prints branch and tag names in parentheses after some hashes in `git log`
> output, for example `(HEAD -> main)`; the output here shows them only where
> the command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> git init -q --bare -b main shared.git
> git init -q -b main alice
> cd alice
> git config user.name alice && git config user.email alice@lab.local
> echo base > app.js && git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git remote add origin ../shared.git && git push -q -u origin main
> git switch -q -c feature/x && echo "feature line" >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'Add feature line'
> git push -q -u origin feature/x
> git switch -q main && echo "main line" > readme.md && git add readme.md
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Add main line'
> git push -q
> git switch -q feature/x
> cd .. && git clone -q shared.git bob
> cd alice
> git -C ../bob config user.name bob
> git -C ../bob config user.email bob@lab.local
> git -C ../bob switch -q feature/x
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/feature/x
> git log --oneline --all --graph
> # * <h1> Add main line
> # | * <h2> Add feature line
> # |/
> # * <h3> Initial project structure
> git -C ../bob log --oneline
> # <h2> Add feature line
> # <h3> Initial project structure
> ```
>
> **Task 1 — check whether the commits are shared, then rebase them**
>
> ```bash
> git log --oneline origin/feature/x..feature/x
> git rebase -q main
> git log --oneline --graph --all
> # * <h4> Add feature line
> # * <h1> Add main line
> # | * <h2> Add feature line
> # |/
> # * <h3> Initial project structure
> ```
>
> *Shows:* the first command lists the commits that exist only on your side:
> it prints nothing, so everything on `feature/x` is already on the server
> (shared). The rebase replaces "Add feature line" with a new commit: the
> graph shows the new copy on top of `main` and `origin/feature/x` still
> pointing at the old one.
>
> **Task 2 — push the rewritten history**
>
> ```bash
> git push
> # To ../shared.git
> #  ! [rejected]        feature/x -> feature/x (non-fast-forward)
> # error: failed to push some refs to '../shared.git'
> # hint: Updates were rejected because the tip of your current branch is behind
> # hint: its remote counterpart. If you want to integrate the remote changes,
> # hint: use 'git pull' before pushing again.
> # hint: See the 'Note about fast-forwards' in 'git push --help' for details.
> ```
>
> *Shows:* the server refuses: `non-fast-forward`. Its `feature/x` ends with
> the old commit, which your branch no longer contains.
>
> **Task 3 — force it, and see what your teammate gets**
>
> ```bash
> git push --force
> # To ../shared.git
> #  + <h2>...<h4> feature/x -> feature/x (forced update)
> git -C ../bob pull 2>&1 | tail -n 1
> # fatal: Need to specify how to reconcile divergent branches.
> ```
>
> *Shows:* `--force` overwrites the server's branch with the rewritten one
> (do not do this on shared branches). Now bob's `git pull` fails: his
> `feature/x` ends with the old commit, the server's with its replacement,
> and Git cannot tell which history is right. Git also prints hints (not
> shown) that list the choices: `pull.rebase false` (merge), `pull.rebase
> true` (rebase) or `pull.ff only`.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

> **Both failure modes appear in Try it 4 — push-side (Task 2) and
> pull-side (Task 3).** This is not a hypothetical caution; it is the same
> divergence mechanism as Demo 08's amend, triggered by rewriting a whole
> commit range instead of one commit.

---

### Command introduction — `git rebase --onto`

```
NAME
  git rebase --onto <new-base> <old-base> <branch>

SYNTAX
  git rebase --onto main feature-base feature-topic

OPTIONS
  none beyond the three positional arguments already shown in SYNTAX —
  <new-base>, <old-base>, and <branch>.

WHY
  A plain `git rebase main` replays EVERYTHING unique to the current
  branch. Sometimes only a portion of that — commits made on top of an
  intermediate branch, say — should move to a new base, excluding
  whatever came before them.

PRECONDITION
  # Requires: <old-base> to actually be an ancestor of <branch>, and
  #   <new-base> to be a valid ref. If <old-base> isn't reachable from
  #   <branch>, Git has nothing to compute the range from and refuses.

SCENARIOS
  A topic branch was accidentally built on top of another
  work-in-progress branch, and that intermediate work shouldn't be part
  of the topic branch's history once it merges. Moving a branch off an
  abandoned intermediate branch directly onto main, without replaying
  the abandoned commits too.

WHAT IT DOES
  Replays only the commits reachable from <branch> but NOT reachable
  from <old-base> (the exact reachability computation from Demo 10),
  onto <new-base> instead. Everything at or before <old-base> is
  excluded entirely — not just left out of this operation, genuinely
  absent from the resulting branch.
```

Try it 5 excludes an intermediate branch's commit entirely:

> **Try it 5 — `--onto`: move only the topic commits** · about 5 minutes
>
> `feature-topic` was started on top of `feature-base`, which holds a
> "shared infra commit" that should not travel with the topic. `main` has
> moved on separately. The setup commits use fixed dates, so the output is
> the same for everyone. `<h1>`, `<h2>` stand for hashes (yours differ): the
> same label means the same commit. A terminal also prints branch and tag
> names in parentheses after some hashes in `git log` output, for example
> `(HEAD -> main)`; the output here shows them only where the command has
> `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature-base
> echo infra > infra.js
> git add infra.js
> at 2024-01-10T10:01:00+0000 git commit -q -m 'shared infra commit'
> git switch -q -c feature-topic
> echo "topic content 1" > topic1.js
> git add topic1.js
> at 2024-01-10T10:02:00+0000 git commit -q -m 'topic work 1'
> echo "topic content 2" > topic2.js
> git add topic2.js
> at 2024-01-10T10:03:00+0000 git commit -q -m 'topic work 2'
> git switch -q main
> echo "main content" > mainfile.js
> git add mainfile.js
> at 2024-01-10T10:04:00+0000 git commit -q -m 'main moved on'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> main moved on
> # | * <h2> topic work 2
> # | * <h3> topic work 1
> # | * <h4> shared infra commit
> # |/
> # * <h5> Initial project structure
> ```
>
> **Task 1 — rebase only the topic commits onto `main`**
>
> ```bash
> git rebase -q --onto main feature-base feature-topic
> git log --oneline --all --graph
> # * <h6> topic work 2
> # * <h7> topic work 1
> # * <h1> main moved on
> # | * <h4> shared infra commit
> # |/
> # * <h5> Initial project structure
> ```
>
> *Shows:* `git rebase --onto main feature-base feature-topic` re-applied only
> the commits reachable from `feature-topic` but not from `feature-base`
> (the two topic commits) onto `main`. `feature-base` and its infra commit
> are untouched.
>
> **Task 2 — the infra commit is not in the topic branch**
>
> ```bash
> ls
> # app.js
> # mainfile.js
> # topic1.js
> # topic2.js
> ```
>
> *Shows:* `infra.js` is absent: the commit that created it was never
> replayed. `feature-topic` is now checked out, with `main`'s file and the
> two topic files.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Rebasing in `taskflow-rebase`

### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/15-rebasing/src
mkdir taskflow-rebase && cd taskflow-rebase
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "base" > app.js
git add -A
git commit -m "Initial project structure"
```

### Step 2 — Basic rebase, confirm the hash changes

```bash
git switch -c feature/x
echo "feature line" >> app.js
git add -A
git commit -m "Add feature line"
git rev-parse HEAD
# note this hash

git switch main
echo "main line" >> readme.md
git add -A
git commit -m "Add main line"

git switch feature/x
git rebase main
git rev-parse HEAD
# different hash — same content, now on top of main's new tip

git log --oneline --graph --all
# fully linear for feature/x; the old "Add feature line" commit is no
# longer on any branch
```

### Step 3 — Interactive rebase: squash and reword

```bash
git switch main
echo "wip1" >> app.js
git add -A
git commit -m "wip: attempt 1"
echo "wip2" >> app.js
git add -A
git commit -m "wip: attempt 2"
echo "typo fx" >> app.js
git add -A
git commit -m "fix tpyo in message"

git rebase -i HEAD~3
# in the editor: change the second line's "pick" to "squash",
# the third line's "pick" to "reword", save and close
# a message editor opens for the squash: keep or tidy it, save and close
# a message editor opens for the reword: fix the typo, save and close

git log --oneline
```

### Step 4 — A real rebase conflict, resolved

```bash
echo "keep1" >> app.js
git add -A
git commit -m "keep this one"
echo "drop me" >> app.js
git add -A
git commit -m "accidental debug commit"
echo "keep2" >> app.js
git add -A
git commit -m "keep this too"

git rebase -i HEAD~3
# change "accidental debug commit"'s line to "drop", save and close

# CONFLICT (content): Merge conflict in app.js
git status
# interactive rebase in progress, and the three ways out
cat app.js
# resolve by hand, same markers as Demo 14
```

The last commit was written on top of the dropped one, so the file you
want is everything except the "drop me" line. `app.js` currently holds
`base`, `wip1`, `wip2`, `typo fx`, then the conflict block for `keep1`,
`drop me` and `keep2`. Write the six lines you want:

```bash
printf '%s\n' base wip1 wip2 "typo fx" keep1 keep2 > app.js
git add -A
git rebase --continue
# your editor opens on the commit message: save and close it as it is
git log --oneline
```

### Step 5 — The golden rule: rewrite a branch that others already have

A bare repository stands in for the server and a second clone for a
teammate (pushing and cloning get their own demos later; here they just
provide a second copy of the history):

```bash
cd ..
git init -q --bare -b main taskflow-shared.git
cd taskflow-rebase

git remote add origin ../taskflow-shared.git
git push -q -u origin main
git switch -c feature/shared
echo "shared work" >> app.js
git add -A
git commit -m "Shared feature work"
git push -q -u origin feature/shared

git switch main
echo "main moved on" >> readme.md
git add -A
git commit -m "Main moved on"
git push -q

cd ..
git clone -q taskflow-shared.git taskflow-teammate
git -C taskflow-teammate config user.name teammate
git -C taskflow-teammate config user.email teammate@lab.local
git -C taskflow-teammate switch -q feature/shared
cd taskflow-rebase
```

Now rewrite the shared branch and see both failures:

```bash
git switch feature/shared
git log --oneline origin/feature/shared..feature/shared
# nothing printed: every commit here is already on the server (shared)
git rebase main
git push
# ! [rejected] feature/shared -> feature/shared (non-fast-forward)

git push --force
git -C ../taskflow-teammate pull
# fatal: Need to specify how to reconcile divergent branches.
```

### Step 6 — `--onto`

```bash
git switch main
git switch -c feature-base
echo "infra content" > infra.js
git add -A
git commit -m "shared infra commit"

git switch -c feature-topic
echo "topic content 1" > topic1.js
git add -A
git commit -m "topic work 1"
echo "topic content 2" > topic2.js
git add -A
git commit -m "topic work 2"

git switch main
echo "main content" > mainfile.js
git add -A
git commit -m "main moved on again"

git rebase --onto main feature-base feature-topic
git log --oneline --all --graph
ls
# infra.js absent — genuinely excluded, not just hidden
```

### Step 7 — Verify final state

```bash
git status
# On branch feature-topic
# nothing to commit, working tree clean
```

---

## Part 4 — Decision Guide: Rebase, Merge, or Something Else?

Demo 13 gave you a decision guide for which *merge* type fits a given
situation. This one spans both demos' toolsets together, since "should
I rebase or merge at all" is the decision that actually comes first.

| Symptom / Goal | Command | Why this one |
|---|---|---|
| Branch is purely local, never pushed or shared anywhere | `git rebase main`, then fast-forward into `main` | No one else has the original commits — rewriting them is safe, and you end up with clean linear history |
| Branch has already been pushed, or anyone else might have pulled it | `git merge` (Demo 13), never `git rebase` | Rebasing here is the golden-rule violation Try it 4 shows — a real divergence, not a style choice |
| Several messy "wip" commits need cleaning up before merging or pushing | `git rebase -i` (squash/reword/drop) | Full control over every individual commit — not just one combined squash |
| Need to combine an entire branch into one clean commit at merge time instead | `git merge --squash` (Demo 13) | Same "one clean commit" outcome as interactive rebase, but applied at merge time to someone else's branch, not your own history in place |
| A topic branch was built on top of another branch whose commits shouldn't be in the final history | `git rebase --onto <new> <old> <branch>` | The only tool in either demo that can exclude a specific range while keeping everything after it |
| History needs to explicitly record that a branch existed and was merged (audit trail, "when did this land") | `git merge --no-ff` (Demo 13) | Rebase erases this by design; `--no-ff` is the merge-side tool built specifically to preserve it |
| Mid-operation, a conflict feels wrong or the whole thing needs to be undone | `git rebase --abort` or `git merge --abort` | Identical safety net either way — exact pre-operation state restored, nothing partial left behind |

**The one-question shortcut:** has this branch been shared with anyone
else yet? No → rebase is safe and gives you the cleaner history. Yes →
merge, full stop, regardless of how appealing a linear history looks —
this is the same divergence risk Demo 08 proved for `amend`, just
scaled to a whole branch.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# BASIC REBASE
# ─────────────────────────────────────────────────────
git rebase <branch>              # replay this branch onto <branch>
git rebase --continue            # resume after resolving a conflict
git rebase --skip                # drop the current commit, continue
git rebase --abort               # cancel, return to pre-rebase state exactly

# ─────────────────────────────────────────────────────
# INTERACTIVE
# ─────────────────────────────────────────────────────
git rebase -i HEAD~N             # interactively rebase the last N commits
git rebase -i <base-hash>        # interactively rebase all since <hash>
#   pick    = keep as-is
#   squash  = combine into the commit above
#   reword  = keep content, edit the message
#   drop    = exclude entirely (or delete the line)

# ─────────────────────────────────────────────────────
# ONTO
# ─────────────────────────────────────────────────────
git rebase --onto <new-base> <old-base> <branch>   # replay only the
                                                     # range after <old-base>

# ─────────────────────────────────────────────────────
# BEFORE REBASING SHARED HISTORY — CHECK FIRST
# ─────────────────────────────────────────────────────
git log origin/<branch>..<branch>   # commits NOT yet pushed: safe to rewrite
                                     # anything older is already on the server
                                     # (nothing printed = all of it is shared)
git log <branch>..origin/<branch>   # commits the remote has that I don't
                                     # (only says the remote moved on; it does
                                     # not say what is safe to rewrite)
```

---

## What You Learned

- ✅ Saw that a rebased commit gets a genuinely new hash on
  identical content — the same "new object, new hash" pattern from
  Demo 08's `amend`, now applied to a whole sequence of commits at once
- ✅ Squashed and reworded commits in a single interactive rebase pass,
  confirming this is the exact mechanism behind SourceTree's Interactive
  Rebase panel from Demo 12a
- ✅ Resolved a real rebase conflict using the identical marker
  mechanics as Demo 14, finished it with `git rebase --continue` rather
  than `git commit`, and backed out of the same conflict with `--abort`
- ✅ Reproduced both real failure modes the golden rule warns about —
  a push-side non-fast-forward rejection and a pull-side divergence
  error — using a bare "server" repository and a second clone standing
  in for a teammate
- ✅ Confirmed `git rebase --onto` genuinely excludes a specified commit
  range, not just hides it — a file introduced only by that commit was
  completely absent afterward
- ✅ Built a Decision Guide spanning both this demo's tools and Demo
  13's, reducing "rebase or merge" to one shareable question: has this
  branch been shared yet?

---

## Key Takeaways

1. **Rebase replays commits, giving each one a genuinely new hash — the same "new object, new hash" pattern from Demo 08's amend, applied to a whole sequence at once.** Try it 1: the same logical change had a completely different hash before and after rebasing, with identical file content.

2. **A rebased history is completely linear — no trace a branch ever diverged, the same "no trace" property a fast-forward merge has (Demo 13).** This is a genuine trade-off, not a strict improvement: a merge commit records that divergence happened; a rebase makes it look like it never did.

3. **Interactive rebase's `squash`, `reword`, and `drop` are the exact mechanics behind SourceTree's Interactive Rebase panel from Demo 12a.** Try it 2: squashing two commits and rewording a third, which is what that panel's point-and-click UI does underneath.

4. **Rebase conflicts use the identical markers and resolution mechanics as Demo 14 — `git add` then `git rebase --continue`, not a separate skill.** Try it 3: dropping a commit whose removal changed the context a later commit expected produced a real conflict, resolved exactly like any merge conflict, and `--abort` undid it completely.

5. **The golden rule isn't a stylistic preference — it's the same divergence mechanism Demo 08 proved for `amend`, shown again here for a rebased branch.** Try it 4: after rebasing a commit that was already on the server, a plain `git push` is rejected as non-fast-forward, and after a forced push the teammate's `git pull` fails with a divergence error.

6. **`git rebase --onto` genuinely excludes the specified range — not hidden, not marked, absent.** Try it 5: a file introduced only by the excluded commit didn't exist in the rebased branch's working directory afterward.

7. **The rebase-or-merge decision reduces to one question: has this branch been shared yet?** Everything else in Part 4's guide is a secondary refinement (which merge type, which rebase mode) once that first question is answered — unshared favors rebase's cleaner history, shared requires merge, no exceptions.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git rebase <branch>` | Replays the current branch's commits onto `<branch>` |
| `git rebase -i HEAD~N` | Interactively rebase the last N commits — pick, squash, reword, drop |
| `git rebase --onto <new-base> <old-base> <branch>` | Replays only the range after `<old-base>` onto `<new-base>` |
| `git rebase --continue` | Resumes a rebase after resolving a conflict |
| `git rebase --skip` | Drops the current commit and continues |
| `git rebase --abort` | Cancels the rebase, returning to the exact pre-rebase state |
| `git log origin/<branch>..<branch>` | Lists the commits not yet pushed: only those are safe to rewrite; if nothing prints, everything is already shared |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A rebased commit's hash changed and a script/tool that referenced the old hash broke | Expected — every replayed commit gets a new hash | Update anything referencing specific commit hashes after a rebase; this is inherent to how rebase works, not a bug |
| Mid-rebase, unsure how to get out | A real conflict, or second thoughts about the whole operation | `git rebase --abort` returns to the exact pre-rebase state, no partial changes left behind |
| `git push` rejected as non-fast-forward after a rebase | The commits being rebased were already shared/pushed — the golden rule violation | Don't rebase already-shared commits; if already done, coordinate with anyone else who has the old history before force-pushing |
| Interactive rebase plan looks intimidating with many commits | Normal for a long-lived branch | Squash/reword/drop can all be combined in one pass — no need to do them as separate rebases |
| `--onto` didn't seem to include a commit that should have been there | The `<old-base>` argument was set too high (excluding more than intended) | Re-check exactly which commit should be the boundary — everything at or before `<old-base>` is excluded |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/15-rebasing/src/break-fix
cd ~/git-mastery-labs/15-rebasing/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "base" > app.js
git add -A
git commit -m "base commit"
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — expect the original commit's hash to survive a rebase
git switch -c feature/keep-hash
echo "work" >> app.js
git add -A
git commit -m "feature work"
ORIGINAL_HASH=$(git rev-parse HEAD)
git switch main
echo "main work" >> readme.md
git add -A
git commit -m "main work"
git switch feature/keep-hash
git rebase main
echo "original: $ORIGINAL_HASH"
echo "current:  $(git rev-parse HEAD)"

# Command 2 — try to continue a rebase without resolving anything
git switch -c feature/lazy
echo "a" >> app.js
git add -A
git commit -m "commit a"
git switch main
echo "b" >> app.js
git add -A
git commit -m "commit b"
git switch feature/lazy
git rebase main
git rebase --continue

# (clean up the stopped rebase before Command 3)
git rebase --abort

# Command 3 — assume --onto includes the boundary commit
git switch main
git switch -c base-branch
echo "boundary content" > boundary.js
git add -A
git commit -m "boundary commit"
git switch -c topic-branch
echo "topic content" > topic.js
git add -A
git commit -m "topic commit"
git switch main
git rebase --onto main base-branch topic-branch
ls
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — expecting the original hash to survive**

The hashes are different (`original` and `current` print different
values) — this is not a bug, it's rebase's defining behavior. Every
replayed commit is a new object; the content is identical, the hash is
not.

Fix: nothing to fix — if the same hash needs to survive, a merge (Demo
13) is the right tool, not a rebase.

---

**Error 2 — `git rebase --continue` without resolving a conflict**

This scenario genuinely conflicts: `feature/lazy` carries two commits
that append to `app.js` and `main` appended a different line to the same
spot, so the rebase stops at the first replayed commit with real conflict
markers, exactly like Demo 14. Running `git rebase --continue` before
resolving it returns:
```
app.js: needs merge
You must edit all merge conflicts and then
mark them as resolved using git add
```

Fix: resolve the markers in `app.js`, `git add app.js`, then
`git rebase --continue` will actually proceed (or `git rebase --abort`
to back out, which the break-fix script does before Command 3, since
`git switch main` is refused in the middle of a rebase).

---

**Error 3 — assuming `--onto`'s middle argument is included**

`ls` shows `boundary.js` is absent from the rebased `topic-branch` —
the boundary commit itself is excluded, along with everything before
it. Only commits strictly AFTER `<old-base>` are replayed.

Fix: if the boundary commit's content is actually needed too, pick an
earlier `<old-base>` argument — one commit further back than intended.

</details>

---

## Interview Prep

**Q1. A teammate asks "should we merge or rebase this feature branch into main?" What's the actual decision, not just a preference?**
It depends on whether the branch has been shared/pushed anywhere else, and whether the team wants history to record that divergence happened. If the branch is purely local and unshared, either is safe — rebase gives a clean, linear history at the cost of losing the record that a branch existed; merge preserves that record at the cost of a merge commit. The moment the branch has been pushed and anyone else might have pulled it, rebasing becomes the golden-rule violation Try it 4 shows — a real divergence, not a style choice, the same mechanism Demo 08 proved for `amend`. The actual decision tree: local and unshared → either is fine, team preference; already shared → merge, full stop.

**Q2. What's the practical difference between `git rebase -i` squashing two commits and Demo 13's `git merge --squash`?**
Both end up combining multiple commits' changes into one. Interactive rebase's squash operates on commits already on your current branch — you're cleaning up your own branch's history in place, and everything else about the branch (its relationship to where it started) is unaffected. `git merge --squash` operates at merge time, combining an entire *other* branch's commits into a single staged change on the branch you're merging into, with zero record that branch even existed afterward. Interactive rebase is "clean up my branch before it goes anywhere"; squash merge is "combine that whole other branch's work into one commit as I bring it in."

**Q3. Why does `git rebase --onto` need three arguments instead of just a target branch?**
A plain `git rebase <branch>` only has one degree of freedom — where to replay commits to. `--onto` has two: where to replay *to* (`<new-base>`), and where the replayed range *starts* (`<old-base>`), independent of the target branch's own starting point. This matters specifically when a branch was built on top of another branch that shouldn't be part of the final history — as Try it 5 shows, a topic branch built on top of a shared infrastructure branch could be moved directly onto `main`, excluding the infrastructure commit entirely, which a plain `git rebase main` couldn't have done on its own (it would have replayed the infrastructure commit too).

**Q4. Someone force-pushed after a rebase and broke a teammate's local branch. What actually happened, mechanically?**
The teammate's local branch still points at the original, pre-rebase commit hashes. After the force-push, the remote's branch points at entirely different, newly-created commit objects with the same logical content but different hashes — the two histories no longer share the commits their branches are named after, even though they represent the "same" work conceptually. When the teammate tries to pull, Git can't fast-forward (Try it 4 shows this: "Need to specify how to reconcile divergent branches"), and if they push before pulling, it's rejected outright as non-fast-forward. Recovery generally means the teammate resets their local branch to match the new remote history, potentially losing any local commits built on the old hashes unless those are separately salvaged — exactly why the golden rule exists.

---

## What's Next

**Next: Demo 16 — Cherry-pick & Bisect.**
Demo 16 covers two more surgical history tools: `git cherry-pick` for
applying a single commit's changes onto a different branch (and a
range of commits at once), and `git bisect` for binary-searching
through history to find exactly which commit introduced a bug — both
manual and fully automated with a pass/fail script.

Section 4 will be complete after Demo 16.

---

## References

| Topic | Resource |
|---|---|
| git-rebase documentation | https://git-scm.com/docs/git-rebase |
| Pro Git — Rebasing | https://git-scm.com/book/en/v2/Git-Branching-Rebasing |
| Pro Git — The Perils of Rebasing (the golden rule) | https://git-scm.com/book/en/v2/Git-Branching-Rebasing#_rebase_peril |

---

## Appendix — Anki Cards

**15-rebasing-anki.csv:**

```
#deck:git-mastery-labs::Section 4 - Merging, Rebasing & Conflict Resolution::15-rebasing
#separator:Comma
#columns:Front,Back,Tags
"When git rebase replays a commit onto a new base, does the replayed commit keep its original hash?","No — Try it 1 shows it: the same logical change (identical file content) had a completely different hash before and after rebasing. This is the same 'new object, new hash' pattern as Demo 08's amend, applied to a whole sequence of commits at once.","demo15 rebase new-hash amend-parallel"
"What does a fully rebased history look like compared to a merged one, in terms of what's visible in git log --graph?","Completely linear — no branching, no merge commit, no visible trace that a separate branch ever diverged and reconverged. This is the same 'no trace' property a fast-forward merge has (Demo 13); a real merge commit, by contrast, explicitly records that divergence happened.","demo15 rebase linear-history fast-forward-parallel"
"In an interactive rebase plan, what do 'squash', 'reword', and 'drop' each do to a commit?","squash combines that commit into the one directly above it in the plan. reword keeps the commit's content but stops to let you edit its message. drop excludes that commit entirely (same effect as deleting its line from the plan). All three are executed as part of the same replay mechanism a basic rebase uses.","demo15 interactive-rebase squash reword drop"
"A rebase produces a conflict mid-replay. Is this resolved differently from a merge conflict?","No — identical mechanics to Demo 14: the same conflict markers, the same stage 1/2/3 index behavior, resolved by editing the file and running git add. The only difference is the follow-up command: git rebase --continue instead of git commit, since the rebase is still mid-sequence.","demo15 rebase-conflict demo14-parallel continue"
"During Demo 15's Break-Fix, git rebase --continue was run before the conflict was resolved and staged. What happens?","Git refuses: 'app.js: needs merge / You must edit all merge conflicts and then mark them as resolved using git add.' The markers must actually be edited and git add run before --continue will proceed — the command doesn't skip or force through an unresolved conflict.","demo15 rebase-conflict break-fix continue-precondition"
"What are the three ways out of a rebase conflict, and what does each do?","git rebase --continue resumes after you've resolved and staged the conflict. git rebase --skip drops the current commit entirely and moves to the next one in the plan. git rebase --abort cancels the whole operation, returning to the exact pre-rebase state — the same safety net as git merge --abort.","demo15 rebase-conflict continue skip abort"
"Why is the golden rule of rebasing described as 'the same risk as amend, at scale' rather than a separate warning?","Because the underlying mechanism is identical: rebase gives every replayed commit a new hash on a new parent chain, exactly what amend does to a single commit. If anyone already has the original commits, their history and yours diverge the same way an amended-and-pushed commit diverged in Demo 08 — a rebase just does this to many commits in one operation instead of one.","demo15 golden-rule amend-parallel shared-history"
"What two real failures follow when a rebased, already-shared branch is pushed or pulled?","Push side: '! [rejected] feature/x -> feature/x (non-fast-forward)' — the same rejection pattern as amend in Demo 08, since the local and remote histories no longer share the commits their branches are named after. Pull side (after a forced push): 'fatal: Need to specify how to reconcile divergent branches' — Git can't tell which history is correct.","demo15 golden-rule push-rejected pull-diverged"
"What does git rebase --onto main feature-base feature-topic actually do, and what happens to feature-base's own commit?","It replays only the commits reachable from feature-topic but NOT reachable from feature-base, onto main instead. feature-base's own commit is excluded entirely — Try it 5: a file introduced only by that commit was genuinely absent from feature-topic's working directory afterward, not just hidden or unstaged.","demo15 rebase-onto exclusion reachability"
"According to Demo 15's Decision Guide, what is the single question that decides rebase vs. merge before any other consideration?","Has this branch already been shared with anyone else (pushed, pulled by a teammate, etc.)? No means rebase is safe and gives cleaner history. Yes means merge, full stop, regardless of how appealing a linear history looks — this is the golden rule, not a style preference.","demo15 decision-guide rebase-vs-merge golden-rule"
```

---

## Appendix — Quiz

**15-rebasing-quiz.md:**

````markdown
# Quiz — Demo 15: Rebasing: How It Actually Works

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 16.

---

**Q1.** After `git rebase main`, does the replayed commit keep its
original hash?

- A) No — every replayed commit gets a new hash, even with identical content
- B) Yes, hashes are preserved during a rebase
- C) Only the first commit in the range keeps its hash
- D) Only if `--keep-hash` is passed

<details>
<summary>Answer</summary>

**A** — Try it 1: identical file content produced a completely
different hash before and after rebasing, the same pattern as `amend`
from Demo 08.

</details>

---

**Q2.** What does a fully rebased branch's history look like in
`git log --graph`, compared to a merged one?

- A) Identical — no visible difference
- B) Completely linear — no trace a branch ever diverged
- C) It shows a special "rebased" marker
- D) It always has more commits than a merge would

<details>
<summary>Answer</summary>

**B** — the same "no trace" property as a fast-forward merge (Demo 13);
a real merge commit, by contrast, explicitly records the divergence.

</details>

---

**Q3.** In an interactive rebase plan, what does changing a commit's
action to "drop" do?

- A) Marks it for a future rebase
- B) Reverts it with a new commit
- C) Excludes it entirely from the resulting history
- D) Squashes it into the very first commit only

<details>
<summary>Answer</summary>

**C** — Try it 3: the dropped commit is completely gone from the
resulting history, not just hidden.

</details>

---

**Q4.** A rebase produces a conflict mid-replay. How is it resolved?

- A) A completely different mechanism from merge conflicts
- B) `git rebase --fix` is required
- C) Rebase conflicts cannot be resolved; only `--abort` works
- D) The identical marker/staging mechanics as Demo 14 — edit, `git add`, then `git rebase --continue`

<details>
<summary>Answer</summary>

**D** — Try it 3: identical conflict markers and stage behavior;
only the follow-up command differs (`--continue` instead of `commit`).

</details>

---

**Q5.** Why is the golden rule of rebasing described as the same risk as
`amend`, just at scale?

- A) Both give commits new hashes on the same/new parent chain — anyone who already has the originals ends up with a diverged history
- B) They are unrelated risks that happen to share a warning
- C) Rebase is always more dangerous than amend, for unrelated reasons
- D) The golden rule only applies to rebase, not amend

<details>
<summary>Answer</summary>

**A** — the identical divergence mechanism, shown for `amend` in
Demo 08 and again in Try it 4 for a rebased branch with a real second clone.

</details>

---

**Q6.** What two real failure modes occur when a rebased, already-shared
history is pushed or pulled?

- A) Both fail with the exact same generic error
- B) Pull fails with a "divergent branches" message; push is rejected as non-fast-forward
- C) Neither fails — Git merges them automatically
- D) Only push fails; pull always succeeds silently

<details>
<summary>Answer</summary>

**B** — both shown in Try it 4: the push is rejected, and after a force
push the teammate's pull fails.

</details>

---

**Q7.** `git rebase --onto main feature-base feature-topic` — what
happens to `feature-base`'s own commit?

- A) It's included in the rebased result
- B) It becomes the new base for `main`
- C) It's excluded entirely — genuinely absent from the resulting branch
- D) It's merged in as a separate commit

<details>
<summary>Answer</summary>

**C** — Try it 5: a file introduced only by `feature-base`'s
commit was completely absent from `feature-topic`'s working directory
after the `--onto` rebase.

</details>

---

**Q8.** What are the three ways to exit a rebase conflict?

- A) `--fix`, `--resolve`, `--done`
- B) `--merge`, `--rebase`, `--reset`
- C) Only `--abort` exists for rebase
- D) `--continue`, `--skip`, `--abort`

<details>
<summary>Answer</summary>

**D** — `--continue` resumes after resolving, `--skip` drops the
current commit and moves on, `--abort` cancels entirely back to the
pre-rebase state.

</details>

---

**Q9.** Per Demo 15's Decision Guide, what is the single question that
decides rebase vs. merge before any other factor?

- A) Which command has fewer keystrokes
- B) Has this branch already been shared with anyone else?
- C) How many commits are on the branch
- D) Whether the branch has a merge conflict already

<details>
<summary>Answer</summary>

**B** — shared branches require merge, full stop (the golden rule);
unshared branches can safely use either, rebase giving the cleaner
history.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import the Anki cards and move to Demo 16 |
| 80–99% (8/9) | Review the wrong answers, then proceed |
| 60–79% (6–7/9) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/9) | Re-read this demo and redo the walkthrough before proceeding |
````