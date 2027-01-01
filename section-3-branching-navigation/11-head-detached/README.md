# Demo 11 — HEAD & Detached HEAD State

## Overview

Demo 10 built the porcelain layer for branches and went deep into
reachability. This demo goes deep into the other half of that picture:
`HEAD` itself — precisely what changes, in which file, on every commit
and every switch, and what it means when `HEAD` stops pointing at a
branch at all.

You've used `HEAD` since Demo 05. This demo makes the mechanic fully
explicit: normal commits never touch `.git/HEAD` — they touch the
*branch's* ref file. Detached HEAD is the one state where `.git/HEAD`
itself is the thing that changes on every commit, because there's no
branch ref to update instead.

**What this demo covers:**

- `HEAD` mechanics in full — exactly which file changes, attached vs. detached
- Detached HEAD — entering it deliberately, what it means, `git status` and
  `git branch`'s explicit naming of the state
- Making experimental commits safely, and the smarter pattern: deciding to
  keep them **before** switching away, not scrambling to recover after
- `git switch -` — the "go back" shortcut, like `cd -`
- Recovery when a detached-HEAD commit wasn't saved before switching away
- What happens to uncommitted edits and untracked files when you enter or
  leave detached HEAD — the same rule as branches (Demo 10)
- Closing the OLD/NEW split: `git checkout <hash>` vs. `git switch --detach`,
  including the verbose advisory text the OLD command prints and the modern
  equivalent's quieter, more explicit form

> **How to use the labs:** the walkthrough in Part 3 is the continuous lab.
> The **Try it** blocks are optional, independent practice: each builds its
> own throwaway repository in a `try-it` folder, so you can do any of them,
> in any order, before or after the walkthrough. In a terminal, `git log`
> also prints branch names in parentheses after some hashes, for example
> `(HEAD -> main)`; the output shown has them only where the command has
> `--decorate`.

> **Checkpoint note:** Part 1 covers what changes in `.git/HEAD` and
> nothing else. Part 2 covers detaching, the OLD/NEW split, the safer
> experimental-commit pattern, and edits and untracked files while
> switching. A checkpoint after Part 1 marks a natural place to stop and
> resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 10 complete | Branches as pointers, reachability | You can explain why a branch deletion doesn't touch commit objects |
| Demo 05 complete | `.git/HEAD`, `git update-ref` | `cat .git/HEAD` shows `ref: refs/heads/main` |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 11 uses its own isolated repository — `src/taskflow-head/`. It
> does not depend on any repo from a previous demo, though its project
> files continue the same `taskflow` app for narrative continuity.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `.git/HEAD`, attached | Contains `ref: refs/heads/<branch>` — committing here changes the BRANCH's ref file, not `HEAD` itself |
| `.git/HEAD`, detached | Contains a raw commit hash directly — committing here changes `HEAD`'s own content, since no branch ref exists to update instead |
| `git switch --detach <commit>` | The modern, explicit way to enter detached HEAD — also works on tags and remote branches, not just raw hashes |
| `git switch -` | Return to your previous branch — works like `cd -`; a second call toggles back to where you were before that (a previous detached commit needs `git switch --detach -`) |
| Experimental commits, the safer pattern | Create a branch (`git switch -c`) **while still detached**, before switching away — avoids the "leaving commits behind" scramble entirely |
| `git branch`'s detached pseudo-entry | Shows `* (HEAD detached at <hash>)` as a non-branch marker of current position |
| `advice.detachedHead` | The config controlling whether Git prints its full detached-HEAD explanation |
| Uncommitted edits and untracked files while detached | The same rule as switching branches (Demo 10): only files that differ between the two commits are rewritten; edits to other files (staged or not) and untracked files stay; a clash makes Git refuse and change nothing |
| OLD `git checkout <hash>` vs NEW `git switch --detach` | Same result; OLD prints a long first-time advisory naming `switch -c` and `switch -` as the two escape hatches, NEW is quieter because the flag already states the intent explicitly |

---

## Directory Structure

```
11-head-detached/
├── README.md                   # this file
├── 11-head-detached-anki.csv   # Anki flashcard deck
├── 11-head-detached-quiz.md    # standalone quiz
└── src/
    ├── try-it/                 # Try-it labs (created when you run one)
    ├── taskflow-head/          # isolated repo for this demo
    └── break-fix/              # Break-Fix (created when run)
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-head/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 10.*

1. `git branch --merged` is run while on `feature-x`. Is the result the
   same as if it were run while on `main`? Why or why not?

2. A branch was force-deleted with `git branch -D`. What happened to its
   commit objects, and what changed in the ref graph?

3. `git merge-base branchA branchB` prints nothing and exits 1. What
   does this actually mean?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** No — `--merged`/`--no-merged` are always relative to the CURRENT
branch (`HEAD`), not some fixed reference point. The same command run
from a different branch can give a different answer, since it's asking
"what's reachable from where I am right now," not "what's reachable from
main specifically."

**2.** Nothing happened to the commit objects — they remain untouched in
`.git/objects/`, as `git cat-file -t` still returning
`commit` shows. What changed is the ref graph: the one ref that let you reach
those commits by walking parent pointers no longer exists, so `git log
--all` stops showing them.

**3.** The two branches share no common ancestor at all — a valid
outcome (e.g. two genuinely independent histories), not an error.
`merge-base` reports this via silence and a non-zero exit rather than an
error message.

</details>

---

## Part 1 — What Actually Changes in `.git/HEAD`

This is the exact mechanic underlying everything else in this demo.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHAT CHANGES ON A COMMIT, ATTACHED vs. DETACHED                         │
│                                                                          │
│  ATTACHED (normal): .git/HEAD contains "ref: refs/heads/main"            │
│    git commit ->  .git/refs/heads/main CHANGES to the new hash           │
│                   .git/HEAD itself is UNTOUCHED — still says             │
│                   "ref: refs/heads/main"                                 │
│                                                                          │
│  DETACHED: .git/HEAD contains a raw commit hash directly                 │
│    git commit ->  .git/HEAD's OWN CONTENT changes to the new hash        │
│                   No branch ref file changes AT ALL — there isn't        │
│                   one currently in play                                  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Picture** — the notations the pictures in this demo use.

```
  C1 ◄── C2       C2's parent is C1 (the arrow points back in time)
  main ──▶ C2     the file .git/refs/heads/main holds C2's hash
  HEAD ══▶ main   .git/HEAD holds the name  ref: refs/heads/main  (attached)
  HEAD ──▶ C2     .git/HEAD holds C2's hash itself                (detached)
  <-  note        a comment on that line         …  a hash cut short
  HEAD ══▶ main ──▶ C2   a chain reads left to right (HEAD names main; main
                         holds C2)
```

> **Picture** — a commit on `main`, before and after: only the branch file changes.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   93a3581                                                        │
│           HEAD ══▶ main ──▶ 93a3581                                      │
│                                                                          │
│           git commit -m "Second commit"        (attached)                │
│                                                                          │
│  AFTER    93a3581 ◄── 4c9b5dd                                            │
│           HEAD ══▶ main ──▶ 4c9b5dd                                      │
│                                                                          │
│  Changed: .git/refs/heads/main.   Unchanged: .git/HEAD (ref: ... main)   │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Observation:** `.git/HEAD` is unchanged — still points AT `main`,
> doesn't contain a hash. `.git/refs/heads/main` is what actually moved.

> **Version and `git gc` note:** after `git gc` (its `pack-refs` step),
> `.git/refs/heads/<branch>` can disappear and the hash moves into
> `.git/packed-refs`; `git rev-parse <branch>` still works. For example,
> after `git branch x` and `git gc`, `.git/refs/heads/` is empty,
> `.git/packed-refs` holds the value, and `git rev-parse x` prints it.
> Every `cat .git/refs/heads/…` in this demo assumes no `git gc` has run
> in that repository.

> **Picture** — a commit while detached, before and after; compare the previous picture: this time `HEAD` itself changes.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   93a3581 ◄── 4c9b5dd                                            │
│           HEAD ──▶ 93a3581                     (detached)                │
│           main ──▶ 4c9b5dd                                               │
│                                                                          │
│           git commit -m "Experimental change"                            │
│                                                                          │
│  AFTER    93a3581 ◄── 4c9b5dd                                            │
│           93a3581 ◄── 3a7c5d3                                            │
│           HEAD ──▶ 3a7c5d3      <- .git/HEAD changed                     │
│           main ──▶ 4c9b5dd      <- unchanged                             │
│           (one commit, 93a3581, now has two children)                    │
│                                                                          │
│  Same two files as above. This time the commit moved HEAD itself.        │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Observation:** `.git/HEAD`'s own file content changed this time;
> `main`'s ref file is unchanged — it has no idea this commit exists.

> **This is the entire mechanic.** "HEAD moves on every commit" is true
> in both states — the only question is *which file* actually receives
> that movement: the branch's ref file (attached) or `HEAD` itself
> (detached).

> **Try it 1 — what moves when you commit, attached and detached** · about 3 minutes
>
> Nothing from the walkthrough is needed. `git switch --detach` (Part 2)
> puts `HEAD` on a commit instead of a branch. `<h1>`, `<h2>` stand for
> hashes (yours differ): the same label means the same commit.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m "second"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> second
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — commit while attached**
>
> ```bash
> git commit -q --allow-empty -m "third"
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h3>
> git rev-parse HEAD
> # <h3>
> ```
>
> *Shows:* `HEAD` did not change; the branch file received the new commit.
>
> **Task 2 — detach at the previous commit**
>
> ```bash
> git switch -q --detach main~1
> cat .git/HEAD
> # <h1>
> git branch
> # * (HEAD detached at <h1>)
> #   main
> ```
>
> *Shows:* when detached, `HEAD` holds a commit hash directly.
>
> **Task 3 — commit while detached**
>
> ```bash
> git commit -q --allow-empty -m "experiment"
> cat .git/HEAD
> # <h4>
> git log --oneline --graph --all --decorate
> # * <h4> (HEAD) experiment
> # | * <h3> (main) third
> # |/
> # * <h1> second
> # * <h2> Initial commit
> ```
>
> *Shows:* now `HEAD`'s own file moved and `main` did not: no branch knows
> the new commit. (If every commit was made within one second, Git may list
> `main` above `HEAD`; the graph is the same.)
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Checkpoint:** Part 1 covers the mechanic in full — you can stop here
> and resume at Part 2 without losing anything. Part 2 covers detaching
> deliberately, the OLD/NEW split, and the safer experimental-commit
> pattern.

---

## Part 2 — Detached HEAD: Entering It, Working In It, Leaving It Safely

### Command introduction — `git switch --detach`

```
NAME
  git switch --detach <commit> — enter detached HEAD at a specific commit

SYNTAX
  git switch --detach <commit-hash>
  git switch --detach <tag>
  git switch --detach <remote-branch>

OPTIONS
  --detach   put HEAD directly on the target commit instead of a branch

WHY
  Sometimes you want to look at, or experiment from, an old commit
  without creating or disturbing any branch. --detach makes this
  explicit — the flag itself states the intent, rather than relying on
  Git to infer "this argument isn't a branch name, so detach" the way
  the OLD checkout command does.

PRECONDITION
  # Entering detached HEAD is always safe by itself
  # The only risk is committing while detached and then leaving without
  #   saving those commits to a branch first (covered below)

SCENARIOS
  Real life: you open an old photo of your desk to see how it looked
  last month. You can look, or even rearrange the photo's desk, without
  touching your real desk.
  Look at, or experiment from, an old commit:
    git switch --detach 93a3581

WHAT IT DOES
  Rewrites .git/HEAD to contain the target commit's hash directly,
  instead of a ref to a branch. Updates the working directory and index
  to match that commit's tree. git status and git branch both name the
  state explicitly afterward. Works identically whether the target is a
  raw commit hash, a tag, or a remote-tracking branch — any of these
  puts you in detached HEAD the same way.
```

> **Picture** — what `git switch --detach` changes.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   HEAD ══▶ main ──▶ 4c9b5dd    .git/HEAD = ref: refs/heads/main  │
│                                                                          │
│           git switch --detach 93a3581                                    │
│                                                                          │
│  AFTER    HEAD ──▶ 93a3581             .git/HEAD = 93a358163fc…          │
│           main ──▶ 4c9b5dd (untouched) working files = those of 93a3581  │
│                                                                          │
│  The target can also be a tag (v0) or a remote-tracking branch           │
│  (origin/main): same picture, and "git status" then prints               │
│  "HEAD detached at v0" or "HEAD detached at origin/main" instead of      │
│  a hash.                                                                 │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Observation:** once detached, `git branch` lists a pseudo-entry
> `* (HEAD detached at <hash>)`, and `git status` prints `HEAD detached at
> <hash>`. The short hash there is deliberately useful: it is ready to use
> in a recovery command without a separate lookup.

> **Try it 2 — `git switch --detach` at a commit, a tag and a remote-tracking branch** · about 4 minutes
>
> Three kinds of target, one mechanism. `<h1>`, `<h2>` stand for hashes
> (yours differ): the same label means the same commit.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m "second"
> git tag v0 main~1
> # stands in for a fetched origin/main (real ones: Demos 17-18)
> git update-ref refs/remotes/origin/main main~1
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> # * main
> git log --oneline --all
> # <h1> second
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — detach at a commit**
>
> ```bash
> git switch --detach main~1
> # HEAD is now at <h2> Initial commit
> cat .git/HEAD
> # <h2>
> git status
> # HEAD detached at <h2>
> # nothing to commit, working tree clean
> git branch
> # * (HEAD detached at <h2>)
> #   main
> ```
>
> *Shows:* both `git status` and `git branch` name the state, and the short
> hash is ready for a recovery command.
>
> **Task 2 — detach at a tag**
>
> ```bash
> git switch -q main
> git switch -q --detach v0
> git status | head -1
> # HEAD detached at v0
> ```
>
> *Shows:* a tag detaches the same way; Git prints the tag name instead of a
> hash.
>
> **Task 3 — detach at a remote-tracking branch**
>
> ```bash
> git switch -q main
> git switch -q --detach origin/main
> git branch
> # * (HEAD detached at origin/main)
> #   main
> ```
>
> *Shows:* the same again; `git branch` shows the name `origin/main`.
>
> **Task 4 — go back: nothing was committed, so nothing is left behind**
>
> ```bash
> git switch main
> # Previous HEAD position was <h2> Initial commit
> # Switched to branch 'main'
> ```
>
> *Shows:* no warning: entering and leaving detached `HEAD` is safe until
> you commit.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### The OLD/NEW split, closed — `git checkout <hash>` vs `git switch --detach`

Demo 08 introduced this pattern for `git restore`; Demo 10 used `switch
-c` for branch creation. This is the last piece: entering detached HEAD.

> **Picture** — the OLD and the NEW command reach the same state.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   HEAD ══▶ main ──▶ 4c9b5dd    .git/HEAD = ref: refs/heads/main  │
│                                                                          │
│           OLD   git checkout 93a3581                                     │
│           NEW   git switch --detach 93a3581                              │
│                                                                          │
│  AFTER    HEAD ──▶ 93a3581             .git/HEAD = 93a358163fc…          │
│           main ──▶ 4c9b5dd (untouched)       the same for both commands  │
│                                                                          │
│  Printed  OLD  the advisory (about 15 lines), then "HEAD is now at …"    │
│           NEW  "HEAD is now at …" only                                   │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Observation:** same end state, no advisory text — `switch --detach`'s
> flag already says exactly what's happening. `checkout` infers "you gave
> me something that isn't a branch name, so I'll detach" — the same kind
> of implicit inference Demo 10 showed can go wrong with file/branch name
> collisions. `switch --detach` states the intent directly via the flag;
> there's nothing to infer.

> **The advisory text itself is worth reading once.** It's Git's own
> explanation of detached HEAD, and it names exactly two escape hatches:
> `git switch -c <new-branch-name>` to keep commits, and `git switch -`
> to undo the detach entirely. It also states directly that detached
> HEAD is a fully supported state for looking around and experimenting
> — the only actual risk it names is making commits there and leaving
> without saving them. Setting `git config advice.detachedHead false`
> silences this text entirely for future detaches — useful once you no
> longer need the reminder. It does **not** silence the separate warning
> for leaving unsaved commits behind, covered next (that
> warning still names the abandoned commit, but its "how to keep it"
> hint lines are dropped).

| | `git checkout <hash>` | `git switch --detach <hash>` |
|---|---|---|
| End state | detached at the hash | the same |
| Advisory text | printed (until `advice.detachedHead` is false) | not printed |
| Intent | inferred from the argument | stated by the flag |
| Other jobs | switches branches, restores files | switching only |

> **Try it 3 — `git checkout <hash>` versus `git switch --detach`** · about 5 minutes
>
> The OLD and the NEW command reach the same state. The difference is what
> Git prints. `<h1>`, `<h2>` stand for hashes (yours differ): the same label
> means the same commit.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m "second"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> # * main
> git log --oneline --all
> # <h1> second
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — the OLD way prints the advisory**
>
> ```bash
> git checkout main~1
> # Note: switching to 'main~1'.
> #
> # You are in 'detached HEAD' state. You can look around, make experimental
> # changes and commit them, and you can discard any commits you make in this
> # state without impacting any branches by switching back to a branch.
> #
> # If you want to create a new branch to retain commits you create, you may
> # do so (now or later) by using -c with the switch command. Example:
> #
> #   git switch -c <new-branch-name>
> #
> # Or undo this operation with:
> #
> #   git switch -
> #
> # Turn off this advice by setting config variable advice.detachedHead to false
> #
> # HEAD is now at <h2> Initial commit
> ```
>
> *Shows:* detached `HEAD`, plus Git's full first-time advisory.
>
> **Task 2 — the NEW way prints one line**
>
> ```bash
> git switch -q main
> git switch --detach main~1
> # HEAD is now at <h2> Initial commit
> cat .git/HEAD
> # <h2>
> ```
>
> *Shows:* the same end state; the flag already states the intent, so there
> is no advisory.
>
> **Task 3 — silence the advisory**
>
> ```bash
> git switch -q main
> git config advice.detachedHead false
> git checkout main~1
> # HEAD is now at <h2> Initial commit
> ```
>
> *Shows:* `advice.detachedHead false` removes the entering advisory.
>
> **Task 4 — the leaving warning stays**
>
> ```bash
> git commit -q --allow-empty -m "experiment"
> git switch main
> # Warning: you are leaving 1 commit behind, not connected to
> # any of your branches:
> #
> #   <h3> experiment
> #
> # Switched to branch 'main'
> ```
>
> *Shows:* the leaving-behind warning still names the commit; only its "how
> to keep it" hint lines are dropped.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### `git switch -` — the "go back" shortcut

```
NAME
  git switch - — switch to the branch you were on immediately before this

SYNTAX
  git switch -

OPTIONS
  (none — the literal `-` is the argument; `--detach -` goes back to a
  detached commit)

WHY
  Works exactly like `cd -` in a shell. Useful for a quick round trip —
  check something on another branch or a detached commit, then return
  without having to remember or retype the branch name.

PRECONDITION
  # Requires: a genuine previous switch to have happened in this
  #   session; fails with "fatal: invalid reference: @{-1}" otherwise

SCENARIOS
  Real life: you walk to another desk to check one thing and press a
  button that sends you straight back to where you were.
  Quick round trip to another branch and back:
    git switch experiment/rescued
    git switch -

WHAT IT DOES
  Switches to the branch you were on immediately before the current
  position. Calling it twice in a row toggles back to wherever you were
  before the first call — it does not walk further back through a
  longer history than that single previous position. If the previous
  position was a detached commit, plain `-` refuses (fatal: a branch is
  expected, got commit '<hash>'); `git switch --detach -` goes back to it.
```

> **Picture** — what `git switch -` does with the position before the last switch.

```
  BEFORE   HEAD ══▶ experiment/rescued       @{-1} = main

           git switch -

  AFTER    HEAD ══▶ main                     @{-1} = experiment/rescued

  Again: the two swap back. Two positions, not a history.
  If @{-1} is a detached commit (a bare hash), plain  git switch -  stops:
    fatal: a branch is expected, got commit '…'
  and  git switch --detach -  goes back to it.
```

> **Try it 4 — `git switch -`: back to where you were** · about 4 minutes
>
> `-` stands for `@{-1}`, the position before the last switch. `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit. Long output lines are wrapped.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m "second"
> git branch experiment/rescued
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> #   experiment/rescued
> # * main
> git log --oneline --all
> # <h1> second
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — before any switch there is nothing to go back to**
>
> ```bash
> git switch -
> # fatal: invalid reference: @{-1}
> ```
>
> *Shows:* with no earlier switch, `-` has nothing to resolve to.
>
> **Task 2 — a round trip**
>
> ```bash
> git switch experiment/rescued
> # Switched to branch 'experiment/rescued'
> git switch -
> # Switched to branch 'main'
> git branch --show-current
> # main
> ```
>
> *Shows:* `-` returned to `main`.
>
> **Task 3 — it toggles, it does not walk back further**
>
> ```bash
> git switch -
> # Switched to branch 'experiment/rescued'
> git branch --show-current
> # experiment/rescued
> git switch -
> # Switched to branch 'main'
> git branch --show-current
> # main
> ```
>
> *Shows:* each call swaps the two positions.
>
> **Task 4 — from a detached commit**
>
> ```bash
> git switch -q --detach main~1
> git switch -q main
> git switch -
> # fatal: a branch is expected, got commit '<h2>'
> # hint: If you want to detach HEAD at the commit, try again with the --detach
> #   option.
> git switch --detach -
> # HEAD is now at <h2> Initial commit
> git rev-parse --short HEAD
> # <h2>
> ```
>
> *Shows:* plain `-` goes back only to a branch; `--detach -` returns to a
> detached commit.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Table** — where `git switch -` goes after each command in the
> run below.

| Command | You are on | `git switch -` would go to |
|---|---|---|
| (start: `switch main`, then `switch --detach`) | `93a3581` detached | `main` |
| `git switch main` | `main` | `93a3581` (only `git switch --detach -` goes there) |
| `git switch experiment/rescued` | `experiment/rescued` | `main` |
| `git switch main` | `main` | `experiment/rescued` |
| `git switch -` (toggle) | `experiment/rescued` | `main` |
| `git switch -` (toggle) | `main` | `experiment/rescued` |

*The last column is not printed by Git. It is the result of `git rev-parse --abbrev-ref '@{-1}'`, except in the second row, where the previous position is a detached commit and `git rev-parse --short '@{-1}'` prints `93a3581`.*


> **Observation:** each call toggles to the immediately-previous
> position — calling it a second time here returns to `main`, undoing
> the first call, rather than continuing further back through switch
> history.

---

### Experimental commits — the safer pattern

The risky version of this workflow is: detach, commit, forget, switch
away, get surprised by the warning. The better version decides to keep
the work **before** ever leaving the detached state.

> **Picture** — leaving a detached commit behind, then rescuing it with a branch.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   93a3581 ◄── 3a7c5d3                                            │
│           HEAD ──▶ 3a7c5d3                     (detached)                │
│           main ──▶ 4c9b5dd                                               │
│                                                                          │
│           git switch main                                                │
│                                                                          │
│  AFTER    HEAD ══▶ main ──▶ 4c9b5dd                                      │
│           3a7c5d3: no branch and no HEAD points at it, so Git            │
│           prints the warning with its hash                               │
│                                                                          │
│           git branch experiment/rescued 3a7c5d3                          │
│                                                                          │
│  NOW      experiment/rescued ──▶ 3a7c5d3       (reachable again)         │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Picture** — keeping detached work by creating a branch before leaving.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   93a3581 ◄── 1c4d047 ◄── 58216e8                                │
│           HEAD ──▶ 58216e8                     (detached)                │
│                                                                          │
│           git switch -c experiment/approach-a                            │
│                                                                          │
│  AFTER    93a3581 ◄── 1c4d047 ◄── 58216e8                                │
│           experiment/approach-a ──▶ 58216e8                              │
│           HEAD ══▶ experiment/approach-a                                 │
│                                                                          │
│  Nothing is left behind, so no warning.                                  │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Observation:** no warning at all — the branch was created while
> still detached, so nothing was ever left behind.

> **Try it 5 — leaving a detached HEAD: warning, recovery, and the safer pattern** · about 7 minutes
>
> The risk is committing while detached and leaving without a branch. Tasks
> run in order. `<h1>`, `<h2>` stand for hashes (yours differ): the same
> label means the same commit.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m "second"
> git switch -q --detach main~1
> git commit -q --allow-empty -m "experiment"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> # * (HEAD detached from <h1>)
> #   main
> git log --oneline --all | LC_ALL=C sort -k2
> # <h1> Initial commit
> # <h2> experiment
> # <h3> second
> cat .git/HEAD
> # <h2>
> cat .git/refs/heads/main
> # <h3>
> ```
>
> **Task 1 — leave without saving**
>
> ```bash
> git switch main
> # Warning: you are leaving 1 commit behind, not connected to
> # any of your branches:
> #
> #   <h2> experiment
> #
> # If you want to keep it by creating a new branch, this may be a good time
> # to do so with:
> #
> #  git branch <new-branch-name> <h2>
> #
> # Switched to branch 'main'
> ```
>
> *Shows:* Git warns and switches anyway; nothing is deleted.
>
> **Task 2 — recover it from the reflog**
>
> ```bash
> git reflog
> # <h3> HEAD@{0}: checkout: moving from <h2> to main
> # <h2> HEAD@{1}: commit: experiment
> # <h1> HEAD@{2}: checkout: moving from main to main~1
> # <h3> HEAD@{3}: commit: second
> # <h1> HEAD@{4}: commit (initial): Initial commit
> git branch rescued 'HEAD@{1}'
> git log --oneline -1 rescued
> # <h2> experiment
> ```
>
> *Shows:* `HEAD@{1}` is where `HEAD` stood before the last switch: the
> detached commit; if your list differs, use the hash on the `commit:
> experiment` line.
>
> **Task 3 — a commit you do not keep**
>
> ```bash
> git switch -q --detach main~1
> git commit -q --allow-empty -m "throwaway"
> git switch -q main 2>/dev/null  # warning hidden; Task 1 showed it
> lost=$(git rev-parse 'HEAD@{1}')
> git gc -q --prune=now
> git cat-file -t $lost
> # commit
> ```
>
> *Shows:* nothing needs deleting: the commit is unreachable but `HEAD`'s
> reflog keeps it, so even `gc --prune=now` left it in place.
>
> **Task 4 — branch before leaving**
>
> ```bash
> git switch -q --detach main~1
> git commit -q --allow-empty -m "experiment 2"
> git switch -c experiment/approach-a
> # Switched to a new branch 'experiment/approach-a'
> git switch main
> # Switched to branch 'main'
> ```
>
> *Shows:* deciding to keep the work before leaving means there is nothing
> to recover.
>
> **Task 5 — `commit -a` does not pick up a new file**
>
> ```bash
> git switch -q --detach main
> printf "a\n" > tracked.txt
> git add tracked.txt
> git commit -q -m "add tracked"
> echo more >> tracked.txt
> echo new > untracked.txt
> git commit -q -am "edit tracked"
> git status -s
> # ?? untracked.txt
> ```
>
> *Shows:* `-a` stages only files Git already tracks; the new file still
> shows as `"??"`.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> Compare this to the recovery-after-the-fact pattern in Step 5: that
> still works, and the warning message gives you the exact hash — but
> deciding to keep the work before switching away means there's nothing
> to recover in the first place. If a detached commit genuinely isn't
> worth keeping, the simplest path is doing nothing special at all:
> switch to a branch, note (or ignore) the warning, and let the commit
> become unreachable — no explicit delete command is needed. HEAD's own
> reflog still references it for 30 days by default (it
> survives `git gc --prune=now`), after which `git gc` can reclaim it.

> **Common question:** Does leaving detached HEAD delete my commits? No.
> Git prints a warning and switches anyway. The commit stays reachable
> through the reflog, so `git reflog` and `git branch <name> <hash>`
> bring it back.

> **Common question:** Does `git commit -am` include a new file? Not if
> the file is untracked. `-a` stages only files Git already tracks, in
> attached or detached state alike; the new file still needs `git add`.

> **Picture** — `git commit -am` takes tracked files only.

```
  BEFORE   tracked.txt     edited, not staged         " M"
           untracked.txt   new, never added           "??"

           git commit -am "edit tracked"              (a = tracked files)

  AFTER    tracked.txt     committed
           untracked.txt   still new, never added     "??"

  Attached or detached makes no difference: -a only looks at files Git
  already tracks.
```

> **Common question:** Does `git status` always print a hash when
> detached? No. Detaching at a hash prints the hash; detaching at a
> remote-tracking branch printed its name (`git branch` showed `* (HEAD
> detached at origin/main)`).

### Uncommitted edits and untracked files — entering and leaving detached `HEAD`

Entering and leaving detached `HEAD` is a `git switch`, so it follows the
same rule as switching between branches. Demo 10 ("Common question — can
I switch branches with uncommitted changes?") has the full reasoning;
this section applies it to detached `HEAD`.

**The rule.** A switch compares the commit you are leaving with the
commit you are going to, and rewrites only the files that differ between
them, in the index and in the working directory. Everything else stays
where it is: edits to files that are the same in both commits, staged or
not, and every untracked file. The check looks at commits, not at branch
names, so a detached commit behaves like a branch tip.

| What you have | Entering or leaving detached `HEAD` |
|---|---|
| an edit, staged or not, to a file that is the same in both commits | comes along; a staged edit stays staged |
| an edit, staged or not, to a file that differs between the commits | refused: `Aborting`, nothing changes |
| an untracked file, and the other commit has no file at that path | stays where it is |
| an untracked file, and the other commit tracks a file at that path | refused, nothing changes: move or remove your file |

**Two details that are specific to detached `HEAD`.**

- After you commit while detached, the files those commits changed now
  differ from the branch you want to return to. An uncommitted edit to
  one of them blocks the switch back (the last example below): commit it
  (one more detached commit to keep or rescue) or stash it.
- The "leaving commits behind" warning (Step 5) is about commits only.
  An uncommitted edit is in no commit, so a switch never loses it and
  that warning never mentions it: Git either carries the edit along or
  refuses.

> **Picture** — the same rule as Demo 10, entering detached `HEAD`: files that differ between the two commits are rewritten; edits to other files and untracked files stay.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE  on main     HEAD commit  index    working directory             │
│          a.txt       a2           a2       a2                            │
│          b.txt       b            b        b + your edit                 │
│          new.txt     n            n        n                             │
│          notes.txt   (none)       (none)   notes   (untracked)           │
│                                                                          │
│  git switch --detach main~1                                              │
│                                                                          │
│  AFTER   detached    HEAD commit  index    working directory             │
│          a.txt       a            a        a               rewritten     │
│          b.txt       b            b        b + your edit   kept          │
│          new.txt     (none)       (none)   (gone)           removed      │
│          notes.txt   (none)       (none)   notes           kept          │
│          main~1 is the first commit: no new.txt, a.txt = a               │
└──────────────────────────────────────────────────────────────────────────┘
```


> **Observation:** a switch rewrites only the files that differ between
> the two commits; everything else stays. Where rewriting would destroy
> something (an edit to a differing file, or an untracked file at a path
> the other commit tracks), Git refuses, changes nothing, and `HEAD`
> stays where it was. The detached-specific case is leaving after a
> detached commit: the files that commit changed now differ from `main`,
> so an uncommitted edit to one of them blocks the switch back.

> **Try it 6 — edits and untracked files while entering and leaving detached `HEAD`** · about 7 minutes
>
> The same rule as switching between branches (Demo 10): a switch rewrites
> only files that differ between the two commits. `main` has two commits:
> the second changes `a.txt` and adds `new.txt`. `<h1>`, `<h2>` stand for
> hashes (yours differ): the same label means the same commit. Long output
> lines are wrapped.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> printf "a\n" > a.txt
> printf "b\n" > b.txt
> git add a.txt b.txt
> git commit -q -m "Add a and b"
> echo a2 >> a.txt
> echo n > new.txt
> git add a.txt new.txt
> git commit -q -m "Change a, add new.txt"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Change a, add new.txt
> # <h2> Add a and b
> # <h3> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — an edit to a file both commits share**
>
> ```bash
> echo y >> b.txt
> git switch -q --detach main~1
> git status -s
> #  M b.txt
> git switch -q main
> git status -s
> #  M b.txt
> ```
>
> *Shows:* `b.txt` is the same in both commits, so the edit comes along when
> you enter and when you leave detached `HEAD`.
>
> **Task 2 — an edit to a file the commits differ on**
>
> ```bash
> git restore b.txt
> echo local >> a.txt
> git switch --detach main~1
> # error: Your local changes to the following files would be overwritten by
> #   checkout:
> #     a.txt
> # Please commit your changes or stash them before you switch branches.
> # Aborting
> cat .git/HEAD
> # ref: refs/heads/main
> git status -s
> #  M a.txt
> ```
>
> *Shows:* `a.txt` differs between the commits, so Git refuses, changes
> nothing and `HEAD` stays on `main`.
>
> **Task 3 — a staged edit**
>
> ```bash
> git restore a.txt
> echo z >> b.txt
> git add b.txt
> git switch -q --detach main~1
> git status -s
> # M  b.txt
> git switch -q main
> git status -s
> # M  b.txt
> ```
>
> *Shows:* a staged edit to a shared file stays staged (`"M "`) in both
> directions.
>
> **Task 4 — an untracked file that neither commit has**
>
> ```bash
> git restore --staged --worktree b.txt   # drop Task 3's edit completely
> echo notes > notes.txt
> git switch -q --detach main~1
> git status -s
> # ?? notes.txt
> git switch -q main
> git status -s
> # ?? notes.txt
> ```
>
> *Shows:* an untracked file belongs to no commit, so it stays through both
> switches.
>
> **Task 5 — an untracked file at a path the other commit tracks**
>
> ```bash
> git switch -q --detach main~1
> echo mine > new.txt
> git switch main
> # error: The following untracked working tree files would be overwritten by
> #   checkout:
> #     new.txt
> # Please move or remove them before you switch branches.
> # Aborting
> git status -s
> # ?? new.txt
> # ?? notes.txt
> cat new.txt
> # mine
> rm new.txt
> ```
>
> *Shows:* `main` tracks `new.txt`, so writing it would destroy your file:
> Git refuses and changes nothing.
>
> **Task 6 — leaving after a detached commit**
>
> ```bash
> echo b3 >> b.txt
> git commit -q -am "detached change"
> echo y >> b.txt
> git switch main
> # error: Your local changes to the following files would be overwritten by
> #   checkout:
> #     b.txt
> # Please commit your changes or stash them before you switch branches.
> # Aborting
> git status -s
> #  M b.txt
> # ?? notes.txt
> ```
>
> *Shows:* the detached commit changed `b.txt`, so `b.txt` now differs from
> `main` and the uncommitted edit blocks the switch back: commit or stash it
> first.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*


---

## Part 3 — Walkthrough: HEAD Mechanics and Detached Work in `taskflow-head`

> **Map** — which picture belongs to which step.

| Step | What happens | Picture or table |
|---|---|---|
| 2 | commit while attached | the attached-commit picture in Part 1 |
| 3 | `switch --detach` | the `switch --detach` picture in Part 2 |
| 4 | commit while detached | the detached-commit picture in Part 1 |
| 5 | leave without saving, recover | the leaving-a-detached-commit picture in Part 2 |
| 6 | `checkout <hash>` vs `switch --detach` | comparison table in Part 2 |
| 7 | `git switch -` | the `git switch -` pictures in Part 2 |
| 8 | branch before leaving | the branch-before-leaving picture in Part 2 |
| 9 | final state | S1 at the end of this Part |


### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/11-head-detached/src
mkdir taskflow-head && cd taskflow-head
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

export GIT_AUTHOR_DATE="2024-05-01T09:00:00+0000" \
       GIT_COMMITTER_DATE="2024-05-01T09:00:00+0000"

mkdir src
cat > README.md << 'EOF'
# taskflow
A lightweight task management CLI.
EOF

cat > src/tasks.js << 'EOF'
class TaskManager {
  constructor() {
    this.tasks = [];
  }
  add(title) {
    this.tasks.push({ id: this.tasks.length + 1, title, done: false });
  }
}
module.exports = TaskManager;
EOF
git add -A
git commit -m "Initial project structure"

git log --oneline
```

**Expected:** `git init` prints `Initialized empty Git repository in
…/taskflow-head/.git/`. The commit prints `[main (root-commit) 93a3581]
Initial project structure` (2 files changed, 11 insertions). `git log
--oneline` lists `93a3581 Initial project structure`.

> **Black-box command:** `git init -b main` creates an empty repository
> whose first branch is named `main`. It is used here only to get one;
> the command is taught in Demo 02.

### Step 2 — Confirm HEAD's mechanics while attached

```bash
cat .git/HEAD

echo "// v2" >> src/tasks.js
git add -A
export GIT_AUTHOR_DATE="2024-05-01T09:30:00+0000" \
       GIT_COMMITTER_DATE="2024-05-01T09:30:00+0000"
git commit -m "Second commit"

cat .git/HEAD
cat .git/refs/heads/main
```

**Expected:** the first `cat .git/HEAD` prints `ref: refs/heads/main`.
The commit prints `[main 4c9b5dd] Second commit` (1 file, 1 insertion).
`cat .git/HEAD` afterward is unchanged; `cat .git/refs/heads/main` prints
`4c9b5dd218409e306fb56f6af96dddc5ce2536bb` — this is what moved.

### Step 3 — Detach deliberately, and confirm the reverse

The clock is pinned, so the hashes below match yours.

```bash
git log --oneline

git switch --detach 93a3581
cat .git/HEAD

git status
git branch
```

**Expected:** `git log --oneline` lists `4c9b5dd Second commit` and
`93a3581 Initial project structure`. `git switch --detach 93a3581`
prints `HEAD is now at 93a3581 Initial project structure`; `cat
.git/HEAD` prints the raw hash `93a358163fc76ab21e279e9a7de41c9cfcb2523d`,
no `ref:` prefix. `git status` prints `HEAD detached at 93a3581` and
`nothing to commit, working tree clean`. `git branch` lists `* (HEAD
detached at 93a3581)` and `main`.

### Step 4 — Commit while detached, watch HEAD itself move

```bash
echo "// experimental" >> src/tasks.js
git add -A
export GIT_AUTHOR_DATE="2024-05-01T10:00:00+0000" \
       GIT_COMMITTER_DATE="2024-05-01T10:00:00+0000"
git commit -m "Experimental change"

cat .git/HEAD
cat .git/refs/heads/main
```

**Expected:** the commit prints `[detached HEAD 3a7c5d3] Experimental
change` (1 file, 1 insertion). `cat .git/HEAD` now prints
`3a7c5d3a9abbe8c9ab5a676a29c00f948e13d43e`; `cat .git/refs/heads/main`
still prints the Step 2 hash — unchanged.

### Step 5 — Leave without saving, read the warning, recover

```bash
git switch main

git branch experiment/rescued 3a7c5d3
git log --oneline experiment/rescued -1
```

**Expected:** `git switch main` prints `Warning: you are leaving 1
commit behind, not connected to`, `any of your branches:`, a blank line,
`  3a7c5d3 Experimental change`, a blank line, `If you want to keep it by
creating a new branch, this may be a good time`, `to do so with:`, a
blank line, ` git branch <new-branch-name> 3a7c5d3`, a blank line, and
`Switched to branch 'main'`. `git branch experiment/rescued 3a7c5d3`
prints nothing. `git log --oneline experiment/rescued -1` prints `3a7c5d3
Experimental change`.

### Step 6 — Compare OLD `checkout <hash>` and NEW `switch --detach`

```bash
git checkout 93a3581

git switch main
git switch --detach 93a3581
```

**Expected:** `git checkout 93a3581` prints the full advisory block (see
the command introduction above) ending `HEAD is now at 93a3581 Initial
project structure`. After returning to `main`, `git switch --detach
93a3581` prints only `HEAD is now at 93a3581 Initial project structure`
— no advisory text.

### Step 7 — Use `git switch -` to round-trip

```bash
git switch main
git switch experiment/rescued
git switch main
git switch -
git branch --show-current
git switch -
git branch --show-current
```

**Expected:** after the four switches, the first `git branch
--show-current` prints `experiment/rescued` and the second prints
`main` — each `switch -` toggles to the position immediately before it.

### Step 8 — The safer experimental pattern: branch before leaving

```bash
git switch --detach 93a3581
echo "// experiment 1" >> src/tasks.js
export GIT_AUTHOR_DATE="2024-05-01T10:30:00+0000" \
       GIT_COMMITTER_DATE="2024-05-01T10:30:00+0000"
git commit -am "Experiment: try approach A"
echo "// experiment 2" >> src/tasks.js
export GIT_AUTHOR_DATE="2024-05-01T11:00:00+0000" \
       GIT_COMMITTER_DATE="2024-05-01T11:00:00+0000"
git commit -am "Experiment: refine approach A"

git switch -c experiment/approach-a

git log --oneline -3
```

**Expected:** the two commits print `[detached HEAD 1c4d047] Experiment:
try approach A` and `[detached HEAD 58216e8] Experiment: refine approach
A` (1 insertion each). `git switch -c experiment/approach-a` prints
`Switched to a new branch 'experiment/approach-a'` — no warning. `git log
--oneline -3` lists `58216e8`, `1c4d047`, and `93a3581`.

### Step 9 — Verify final state

```bash
git switch main
git branch -v
git status

# the walkthrough is done: stop pinning the clock
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
```

**Expected:** `git branch -v` lists `experiment/approach-a 58216e8
Experiment: refine approach A`, `experiment/rescued 3a7c5d3 Experimental
change`, and `* main 4c9b5dd Second commit`. `git status` prints `nothing
to commit, working tree clean`.

> **Running state** — Steps 1 to 9.

| Step | `.git/HEAD` after the step | `main` | other branches |
|---|---|---|---|
| 1 | `ref: refs/heads/main` | `93a3581` | — |
| 2 | `ref: refs/heads/main` | `4c9b5dd` | — |
| 3 | `93a358163fc…` (raw hash) | `4c9b5dd` | — |
| 4 | `3a7c5d3a9ab…` (raw hash) | `4c9b5dd` (unchanged) | — |
| 5 | `ref: refs/heads/main` | `4c9b5dd` | `experiment/rescued` → `3a7c5d3` |
| 6 | `93a3581…` (detached again) | `4c9b5dd` | same |
| 7 | `ref: refs/heads/main` | `4c9b5dd` | same |
| 8 | `ref: refs/heads/experiment/approach-a` | `4c9b5dd` | + `experiment/approach-a` → `58216e8` |
| 9 | `ref: refs/heads/main` | `4c9b5dd` | `experiment/approach-a` → `58216e8`, `experiment/rescued` → `3a7c5d3` |


---

## Part 4 — Decision Guide: Working With and Around Detached HEAD

> **Picture** — the decision guide below as a path.

```
  Did you commit while detached?
   ├─ no  ──▶ nothing to save: git switch <branch>
   └─ yes ──▶ still detached?
               ├─ yes ──▶ git switch -c <name>      no warning at all
               └─ no  ──▶ do you have the hash?    (the warning prints it)
                          ├─ yes ──▶ git branch <name> <hash>
                          └─ no  ──▶ git reflog, then git branch <name> <hash>

  Not worth keeping?  Switch to a branch and ignore the warning. The reflog
  keeps the commit for 30 days by default; then git gc can reclaim it.
```

| Situation | Command | Why this one |
|---|---|---|
| Look at an old commit without disturbing any branch | `git switch --detach <commit>` | Explicit, no advisory text |
| Look at what a tag or remote branch pointed to | `git switch --detach <tag>` or `<remote-branch>` | Same mechanism — any of these detaches |
| You're about to experiment and might want to keep the result | `git switch --detach <commit>`, then `git switch -c <name>` before doing anything else risky | Nothing is ever left behind — the safer pattern |
| You already committed while detached and want to keep it | `git switch -c <name>` while still detached, or `git branch <name> <hash>` after leaving | Either works; the first avoids the warning entirely |
| You already left detached HEAD and saw the warning | `git branch <name> <hash>` using the printed hash | Makes the commit reachable again |
| You missed the warning entirely | `git reflog` to find the hash, then `git branch <name> <hash>` | Same recovery, one extra lookup step |
| You want a quick round trip to another branch and back | `git switch -` | Toggles to the immediately-previous branch, like `cd -` |
| The detached commit genuinely isn't worth keeping | Do nothing — switch to a branch and ignore the warning | It becomes unreachable; the reflog keeps it 30 days, then `git gc` can reclaim it |
| The advisory text is no longer useful to you | `git config advice.detachedHead false` | Silences the entering advisory; the leaving warning still names the commit |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# INSPECT
# ─────────────────────────────────────────────────────
cat .git/HEAD                     # ref: refs/heads/<branch>, or a raw hash
git status                        # names detached state, with the short hash
git branch                        # detached shows as * (HEAD detached...)

# ─────────────────────────────────────────────────────
# ENTER / LEAVE DETACHED HEAD
# ─────────────────────────────────────────────────────
git switch --detach <commit>      # enter detached HEAD (hash, tag, remote)
git checkout <commit-hash>        # OLD equivalent — still works, more verbose
git switch <branch>               # leave detached HEAD, return to a branch
git switch -                      # back to the previous BRANCH (toggles)
git switch --detach -             # back to a previous detached commit

# ─────────────────────────────────────────────────────
# SAVE EXPERIMENTAL WORK
# ─────────────────────────────────────────────────────
git switch -c <name>              # create+switch while detached — no warning
git branch <name> <hash>          # recover AFTER already switching away

# ─────────────────────────────────────────────────────
# CONFIG
# ─────────────────────────────────────────────────────
git config advice.detachedHead false   # silence the entering advisory only
```

---

## What You Learned

- ✅ Read `.git/HEAD` directly before and after a commit in both states,
  and confirmed exactly one file moves each time — never both
- ✅ Entered detached HEAD deliberately, and read `git status` and `git
  branch` naming the state explicitly with the exact short hash
- ✅ Compared OLD `git checkout <hash>` and NEW `git switch --detach`
  side by side and confirmed they reach the identical state
- ✅ Used `git switch -` to round-trip between two positions, and saw it
  toggle rather than walk further back on a second call
- ✅ Left a detached commit behind on purpose, read the exact warning
  text, and recovered it with `git branch <name> <hash>`
- ✅ Switched in and out of detached `HEAD` with edits and untracked files,
  and predicted which switches Git allows and which it refuses
- ✅ Used the safer pattern — branching before switching away — and
  confirmed no warning appears when nothing is ever left behind

---

## Key Takeaways

1. **`.git/HEAD` itself only changes when there's no branch ref to update instead.** A normal commit while attached left `.git/HEAD` completely unchanged (`ref: refs/heads/main`) and only moved `.git/refs/heads/main`. A commit while detached did the reverse — `.git/HEAD`'s own content changed, and no branch ref file was touched at all.

2. **Detached HEAD means `.git/HEAD` holds a raw commit hash instead of a symbolic ref.** Direct file inspection shows it, and both `git status` ("HEAD detached at ...") and `git branch` (`* (HEAD detached at ...)`) name the state explicitly rather than leaving it ambiguous. `git status` printing the exact short hash is deliberately useful — it's immediately available for a recovery command with no separate lookup needed.

3. **The safer experimental-commits pattern is deciding to keep the work before switching away, not after.** Creating a branch with `git switch -c` while still detached produced no warning at all, because nothing was ever left unreachable — compare this to the after-the-fact recovery, which works but requires reading a warning and acting on it correctly. If the work genuinely isn't worth keeping, no special delete command is needed either — switching away and ignoring the warning lets the commit become unreachable; HEAD's reflog keeps it for 30 days by default.

4. **`git switch -` toggles back to your immediately-previous position, the same way `cd -` does in a shell — and toggles again, not walks further back, on a second call.** With two consecutive branches, each call switched to whichever position was current just before it, and a second `switch -` undid the first rather than continuing back through a longer history. Plain `-` returns only to a branch; a previous detached commit needs `git switch --detach -`.

5. **`git checkout <hash>` and `git switch --detach <hash>` reach the identical end state — the difference is entirely in how much Git has to explain.** `checkout` printed Git's full first-time detached-HEAD advisory, which names exactly two escape hatches (`switch -c` to keep commits, `switch -` to undo) and states plainly that the state itself is fully supported; `switch --detach` reached the same state silently, because the flag already states the intent.

6. **`advice.detachedHead false` silences the entering advisory — but not the leaving-behind warning, which still names the abandoned commit.** These are two distinct messages triggered by two distinct events (entering detached HEAD vs. leaving unsaved commits behind). With the setting `false`, `git switch main` still printed `Warning: you are leaving 1 commit behind...` and the commit's hash; only the "how to keep it" hint lines were dropped.

7. **Leaving detached HEAD with unsaved commits produces an explicit warning, not a silent loss — and the commit is still recoverable via the reflog even if the warning is missed.** This is the same reachability mechanism from Demo 10: the commit object is untouched, only its reachability from any ref changes.

8. **A switch never discards an edit silently: it carries it, or it refuses.** Edits (staged or not) to files that are identical in both commits come along; if the target commit changes that file, the switch is refused and names the file. An untracked file survives unless the target commit tracks a file at that path, which also refuses. The rule is the same attached or detached (Demo 10).

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `cat .git/HEAD` | Raw content — `ref: refs/heads/<branch>` if attached, a hash if detached |
| `git switch --detach <commit\|tag\|remote-branch>` | Enter detached HEAD explicitly |
| `git checkout <hash>` | OLD equivalent — same result, prints the full advisory |
| `git switch -` | Return to the immediately-previous branch — toggles on repeat; a previous detached commit needs `git switch --detach -` |
| `git switch -c <name>` | Create + switch while still detached — the safer save pattern |
| `git branch <name> <hash>` | Recover a detached commit after already switching away |
| `git status` | Names detached state explicitly, with the short hash |
| `git branch` | Detached shows as `* (HEAD detached at <hash>)` |
| `git config advice.detachedHead false` | Silence the entering advisory only — not the leaving warning |
| `git commit -am "msg"` | Stage all tracked, modified files and commit — skips new untracked files |
| `git reflog` | Find a detached commit's hash if the warning was missed |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `cat .git/refs/heads/<branch>` says "No such file" but the branch exists | `git gc` packed the ref: the value now lives in `.git/packed-refs` | `git rev-parse <branch>` still works; read `.git/packed-refs` instead |
| `git status` says "HEAD detached at ..." and it's unclear what that means | Normal state, not an error — you checked out a commit, tag, or hash directly rather than a branch | `git switch <branch-name>` to return to a branch; `git switch -c <name>` first if you made commits worth keeping |
| A commit made while detached seems to have vanished | Left detached HEAD without saving it to a branch first | Check the warning Git printed for the exact hash and command; if missed, `git reflog` still has it |
| `git checkout <hash>` prints a long block of text every time | `advice.detachedHead` is still enabled (the default) | `git config advice.detachedHead false` to silence it, once you no longer need the reminder |
| `git switch -` fails with "fatal: invalid reference: @{-1}" | No prior switch has happened yet in this session | Use `git switch <branch-name>` explicitly the first time; `switch -` becomes usable after that |
| `git switch -` fails with "fatal: a branch is expected, got commit …" | The previous position was a detached commit, and plain `-` only goes back to a branch | `git switch --detach -` returns to that commit; `git switch <branch-name>` to go elsewhere |
| `git switch -` didn't go where expected | It only remembers the single immediately-previous position, not a full history | Use `git switch <branch-name>` explicitly, or `git reflog` to find an older position |
| Switching away from detached HEAD is refused with "local changes would be overwritten" | Uncommitted tracked edits exist and would be lost by the switch | Commit, `git restore`, or stash the changes first — this protection applies regardless of attached or detached state (full explanation: Demo 10, "Common question") |
| `git switch` refuses with "The following untracked working tree files would be overwritten by checkout" | The other commit tracks a file at the path of an untracked file of yours | Move or remove your file, then switch; the rule is the one from Demo 10 |
| Forgot whether a branch was created before or after leaving detached HEAD | — | `git log --oneline --all` and `git branch --contains <hash>` (Demo 10) to confirm the commit is reachable from somewhere |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/11-head-detached/src/break-fix
cd ~/git-mastery-labs/11-head-detached/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "base" > app.js
git add -A
git commit -m "base commit"
echo "main-only change" >> app.js
git add -A
git commit -m "second commit on main"
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — detach at an older commit, make an uncommitted edit, then
# switch to a branch whose version of the same file is genuinely different
git switch --detach HEAD~1
echo "detached uncommitted edit" >> app.js
git switch main

# (Error 1's fix first: discard the edit and go back to main)
git restore app.js
git switch main

# Command 2 — commit while detached, switch away without reading the
# warning carefully, then try to find the commit
git switch --detach HEAD
echo "important experiment" >> app.js
git add -A
git commit -m "Important experimental commit"
git switch main
git log --oneline --all | grep "Important experimental commit"
echo "found in --all: $?"

# Command 3 — try git switch - with no prior switch in this session
cd "$(mktemp -d)"
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "x" > f.txt && git add -A && git commit -m "only commit"
git switch -

# Command 4 — assume advice.detachedHead false also suppresses the
# leaving-commits-behind warning
cd ~/git-mastery-labs/11-head-detached/src/break-fix
git config advice.detachedHead false
git switch --detach HEAD
git commit -am "another experimental commit" --allow-empty
git switch main
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — uncommitted changes while detached, then switching away
(not actually silent — Git protects this)**

This does not silently discard anything. Uncommitted changes to a
tracked file block the switch outright if they'd be overwritten:
```
error: Your local changes to the following files would be overwritten by
checkout:
	app.js
Please commit your changes or stash them before you switch branches.
Aborting
```
(Wrapped here to fit; Git prints the first line unwrapped.)
This is the identical protection `switch`/`checkout` give you regardless
of attached or detached state — uncommitted tracked changes are never
silently discarded by a switch.
Demo 10 ("Common question — can I switch branches with uncommitted
changes?") covers the same rule on ordinary branches, including when the
edit is carried across instead.

Fix: commit or stash the change first, or `git restore app.js` if it
wasn't meant to be kept.

---

**Error 2 — committed while detached, `grep` finds nothing in `--all`
(expected, not a bug)**

The `grep` correctly finds nothing (`found in --all: 1`) — the commit
was left behind without being saved to a branch, exactly as the warning
described. This is Demo 10's reachability lesson applied directly: no
ref currently reaches this commit.

Fix: re-read the warning text from when `git switch main` ran — it
contains the exact hash. If that's gone, `git reflog` still has it;
`git branch <name> <hash>` restores reachability.

---

**Error 3 — `git switch -` with no prior switch in this session**

Git returns:
```
fatal: invalid reference: @{-1}
```
`@{-1}` is the internal syntax `switch -` expands to — "the position
before the current one." `switch -` only works if there IS a genuinely
previous position recorded in this session — a brand new repo with only
one commit and no switches yet has nothing for `@{-1}` to resolve to.

Fix: use `git switch <branch-name>` explicitly the first time; `switch
-` becomes usable after at least one real switch has happened.

---

**Error 4 — assuming `advice.detachedHead` also suppresses the
leaving-commits-behind warning**

Not quite — even with `advice.detachedHead` set to
`false`, `git switch main` after committing on a detached HEAD still
printed `Warning: you are leaving 1 commit behind, not connected to any
of your branches:` and the commit's hash. What disappeared were the
"If you want to keep it..." hint lines. `advice.detachedHead` controls
the FIRST-TIME explanatory text when *entering* detached HEAD; the
leaving warning is a separate message and still names the commit you
would otherwise lose track of.

Fix: nothing to repair. Read the hash in the warning and run
`git branch <name> <hash>` if the commit is worth keeping.

</details>

---

## Interview Prep

**Q1. Explain exactly what "HEAD moves" means, precisely enough that someone could predict which file changes on any given commit.**
"HEAD moves" is really shorthand for one of two different things happening, depending on whether you're attached to a branch. While attached, `.git/HEAD` contains a symbolic reference like `ref: refs/heads/main` — a commit updates the referenced branch's own file (`.git/refs/heads/main`) to the new hash, while `.git/HEAD` itself never changes, since it's still correctly pointing at `main` by name. While detached, `.git/HEAD` contains a raw commit hash directly, with no branch involved — a commit here has to update `.git/HEAD`'s own content, because there's no branch ref sitting in between to absorb the change instead. The general rule: whichever file is the "last hop" before you land on a commit is the one that moves.

**Q2. What's actually different, mechanically, between `git checkout <hash>` and `git switch --detach <hash>`?**
Nothing about the resulting state — both rewrite `.git/HEAD` to the raw commit hash and update the working directory to match. The difference is entirely in intent-signaling and the resulting user experience. `checkout` accepts many different kinds of arguments (branches, commits, even file paths for its other job) and infers what you meant; the first time it detects you're detaching, it prints a long explanatory block warning you about the state and your options, because it can't assume you knew that's what would happen. `switch --detach` requires the flag explicitly, so Git already knows you understand you're detaching — it reaches the identical `HEAD` state with no advisory text at all.

**Q3. A developer says "I made some experimental commits, and now Git is warning me I'm about to lose them." What's actually happening, and what's the better way they should have handled this from the start?**
They committed while in detached HEAD and are now trying to switch to a branch without having saved those commits anywhere first. Git's warning is not a refusal — it names the exact commit hash being left behind and the exact `git branch <name> <hash>` command to save it, then completes the switch regardless. Nothing is silently lost; the commit remains a real object and is recoverable via that hash, or via `git reflog` if the warning text itself is gone. The better pattern, though, is to never reach that warning at all: decide whether the experimental work is worth keeping *before* switching away, using `git switch -c <name>` while still detached. That creates the branch at the current position and switches to it in one step — there's nothing left behind because nothing was ever abandoned mid-flight.

**Q4. Why does `git switch -` work, and what are its limits?**
It's implemented the same way `cd -` works in a shell: Git records the position you were at immediately before your most recent switch, and `switch -` returns you there. Its limits are exactly what that description implies — it only remembers one prior position, not a history, so calling it twice in a row toggles between the same two spots rather than walking further back; it returns only to a branch (after a detached commit use `git switch --detach -`; plain `-` fails with `fatal: a branch is expected, got commit …`); and it requires a genuine previous switch to have happened in the session, failing with `fatal: invalid reference: @{-1}` on a fresh repo where nothing has been switched yet. For anything beyond a single quick round-trip, `git switch <branch-name>` explicitly, or `git reflog` for a fuller history, is the more reliable tool.

**Q5. Is detached HEAD a dangerous state to be in? How would you explain the actual risk to someone nervous about using it?**
No — it's a fully supported, ordinary way to look at history, and Git tells you so directly in its own advisory text. The actual risk is narrow and specific: making new commits while detached, and then switching to a branch without saving them first. Even that isn't silent data loss — Git warns explicitly with the exact recovery command, and the commit is further recoverable via the reflog for a period after that even if the warning is missed. The state itself carries no risk at all; the only thing to be careful about is remembering that new work made here needs a branch to stay easily reachable, and the safest habit is deciding that before leaving, not after.

---

## What's Next

**Next: Demo 11b — Refs: Names, Storage and the Ref Commands.**
Demos 10 and 11 built the CLI's full mental model of branches, reachability,
and `HEAD`. Demo 11b steps back and looks at the whole store those names
live in: every kind of ref, loose and packed storage, the rules for ref
names, and the commands that read or pack refs.

Following that: Demo 12a/12b/12c — GUI Tooling: SourceTree, VS Code, and
GitLens. Demo 12 maps the same model onto three visual tools. 12a covers
SourceTree's Branches, Stashes, and History panels; 12b covers VS Code's
native Source Control panel, with no extension required; 12c covers GitLens
— inline blame, the Commit Graph, AI-assisted conflict resolution — plus a
cross-tool comparison across all three. The goal throughout is recognizing
the exact same branch/HEAD/reachability concepts from Demos 10–11 inside
each interface, not learning new Git behavior.

**Section 3 is complete after Demo 12c.**

---

## References

| Topic | Resource |
|---|---|
| git-switch documentation | https://git-scm.com/docs/git-switch |
| git-checkout documentation | https://git-scm.com/docs/git-checkout |
| Pro Git — Detached HEAD | https://git-scm.com/docs/git-checkout#_detached_head |
| Git Internals — HEAD | https://git-scm.com/book/en/v2/Git-Internals-Git-References |
| git-gc — reflog expiry (`gc.reflogExpire` 90 days, `gc.reflogExpireUnreachable` 30 days) | https://git-scm.com/docs/git-gc |

---

## Appendix — Anki Cards

**11-head-detached-anki.csv:**

```
#deck:git-mastery-labs::Section 3 - Branching & Navigation::11-head-detached
#separator:Comma
#columns:Front,Back,Tags
"While on a branch, you make a commit. Does .git/HEAD change, or does something else change?",".git/HEAD itself does NOT change — it still contains ref: refs/heads/<branch>. What changes is the branch's own ref file (.git/refs/heads/<branch>), which is updated to the new commit hash. HEAD only changes directly when there's no branch ref to update instead (i.e. detached HEAD).","demo11 head internals attached"
"While in detached HEAD, you make a commit. What changes this time?",".git/HEAD's own content changes directly to the new commit hash, since there is no branch ref currently in play to absorb the update instead. No branch ref file changes at all in this case.","demo11 head internals detached"
"What does .git/HEAD contain in detached HEAD state, and how do git status and git branch each name this state?","A raw commit hash directly, with no 'ref:' prefix — unlike the attached state's ref: refs/heads/<branch>. git status shows 'HEAD detached at <hash>'. git branch shows a pseudo-entry: '* (HEAD detached at <hash>)' alongside the real branches. Printing the exact short hash in git status is deliberately useful for an immediate recovery command.","demo11 detached-head status branch-display"
"What is the safer pattern for keeping experimental commits made in detached HEAD, compared to recovering them after switching away?","Create a branch with git switch -c <name> WHILE still detached, before switching to anything else. This produces no warning at all, since nothing is ever left unreachable. The after-the-fact pattern (switch away, read the warning, git branch <name> <hash>) also works, but requires correctly reading and acting on a warning rather than avoiding the situation entirely.","demo11 experimental-commits switch-c best-practice"
"What is the practical difference between git checkout <hash> and git switch --detach <hash>?","Both reach the identical detached HEAD state. checkout infers your intent from the argument (not a branch name, so detach) and prints a long first-time advisory explaining detached HEAD. switch --detach requires the flag explicitly, so Git already knows you understand the intent — it reaches the same state silently, with no advisory text.","demo11 checkout switch-detach old-new-split"
"What does git switch - do, and what are its limits?","Switches to the branch you were on immediately before the current position — the same behavior as cd - in a shell. It only remembers a single previous position, not a history, so calling it twice toggles between the same two positions. If the previous position was a detached commit it fails with 'fatal: a branch is expected, got commit' and you need git switch --detach - instead. It also fails with 'fatal: invalid reference: @{-1}' if no switch has happened yet in the session.","demo11 switch switch-dash shortcut"
"You commit while detached, then switch to a branch without saving the commit first. Does Git block the switch?","No — it's a warning, not a refusal. Git prints the exact commit hash being left behind and the exact git branch <name> <hash> command to recover it, then completes the switch anyway. The commit is not deleted; only its reachability from any ref changes (same mechanism as Demo 10's branch-deletion reachability lesson).","demo11 detached-head warning not-a-refusal"
"Does git config advice.detachedHead false suppress the 'leaving N commit(s) behind' warning when switching away from unsaved detached-HEAD commits?","No, the warning still prints and names the abandoned commit. advice.detachedHead controls the first-time explanatory text printed when ENTERING detached HEAD. With the setting false, the leaving warning and the commit hash still appeared; only the 'how to keep it' hint lines were dropped.","demo11 advice-detachedhead leaving-warning distinct-settings"
"A file has uncommitted changes and you're in detached HEAD. You try to switch to a branch that would overwrite that file. What happens?","The switch is refused with an error: 'Your local changes to the following files would be overwritten by checkout... Please commit your changes or stash them before you switch branches.' This protection applies regardless of attached or detached state — uncommitted tracked changes are never silently discarded by a switch.","demo11 switch uncommitted-changes protection"
"While in detached HEAD, git commit -am 'message' is used. Does this include a brand-new untracked file also present in the working directory?","No — -a only stages already-tracked, modified files. A separately created untracked file still shows as ?? in git status afterward and needs an explicit git add, regardless of whether HEAD is attached or detached.","demo11 commit-am untracked detached"
"You have an untracked file and an unstaged edit to a shared file, and you run git switch --detach to another commit. What happens to each, and when does Git refuse?","Both stay: a switch rewrites only files that differ between the two commits, and an untracked file belongs to no commit. A staged edit to a shared file also stays staged. Git refuses (and changes nothing) only for an edit to a file that differs between the commits, or for an untracked file at a path the other commit tracks. Same rule as switching branches (Demo 10).","demo11 detached uncommitted untracked"
"What are the two escape hatches Git's detached-HEAD advisory text names, and what does each do?","git switch -c <new-branch-name>, to create a branch at the current detached position and keep any commits made there; and git switch -, to undo the detach and return to wherever you were before it. The advisory also states plainly that detached HEAD is a fully supported state for looking around and experimenting.","demo11 advisory-text switch-c switch-dash escape-hatches"
```

---

## Appendix — Quiz

**11-head-detached-quiz.md:**

````markdown
# Quiz — Demo 11: HEAD & Detached HEAD State

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 11b.

---

**Q1.** While in detached HEAD, you run `git commit -am "message"`. Does
this include a brand-new untracked file you also created?

- A) No — `-a` only stages already-tracked modified files; new untracked files still need an explicit `git add`
- B) Only if the file is smaller than the largest tracked file
- C) `-a` cannot be used while detached at all
- D) Yes — `-a` stages everything, tracked or not

<details>
<summary>Answer</summary>

**A** — after `git commit -am` while detached, a
separately created untracked file still showed as `"??"` in `git status`
afterward — `-a` never picks up new, never-before-tracked files,
regardless of whether HEAD is attached or detached.

</details>

---

**Q2.** Besides a raw commit hash, what else can `git switch --detach`
target?

- A) Only commit hashes — tags and remote branches require `checkout`
- B) Tags and remote branches too — any of these puts you in detached HEAD the same way
- C) Nothing else — detach only works on the initial commit
- D) Only the current branch's own history

<details>
<summary>Answer</summary>

**B** — `git switch --detach` accepts anything that resolves to a
commit: a raw hash, a tag, or a remote-tracking branch. All three land
you in the identical detached HEAD state.

</details>

---

**Q3.** You run `git switch -` twice in a row. What happens the second
time?

- A) It walks two positions back in history
- B) It fails — `switch -` only works once per session
- C) It detaches HEAD
- D) It toggles back to wherever you were before the first `switch -`, effectively undoing it

<details>
<summary>Answer</summary>

**D** — `switch -` only remembers a single immediately-
previous position, not a stack of history. Calling it a second time
toggles back to where you were before the first call, rather than
continuing to walk further back.

</details>

---

**Q4.** Git's detached-HEAD advisory text (printed by `git checkout
<hash>`) names two specific commands as ways out of the state. What are
they?

- A) `git merge` and `git rebase`
- B) `git reset --hard` and `git clean`
- C) `git switch -c <name>` (to keep commits) and `git switch -` (to undo the detach)
- D) `git stash` and `git stash pop`

<details>
<summary>Answer</summary>

**C** — the advisory text names exactly these two escape hatches:
`switch -c <new-branch-name>` if you want to keep any commits made while
detached, and `switch -` to simply undo the detach and return to where
you were.

</details>

---

**Q5.** According to this demo (and Git's own advisory text), is
detached HEAD itself a risky state to be in?

- A) No — it's a fully supported way to look at history; the only actual risk is committing there and leaving without saving to a branch first
- B) Yes — any commit made there is immediately lost
- C) It depends on which Git version is installed
- D) Yes — it should be avoided whenever possible

<details>
<summary>Answer</summary>

**A** — Git's own advisory text states this directly: you can look
around and make experimental commits safely. The one specific risk named
is leaving unsaved commits behind when switching away — and even that is
a warning with a recovery path, not silent data loss.

</details>

---

**Q6.** What exact content does `.git/HEAD` contain while attached to a
branch named `main`?

- A) The 40-character hash of the latest commit on `main`
- B) Just the word `main`
- C) The literal text `ref: refs/heads/main`
- D) An empty file — attached state means HEAD has no content

<details>
<summary>Answer</summary>

**C** — `.git/HEAD`
while attached always contains the symbolic reference string
`ref: refs/heads/main`, never a raw hash. Only detached HEAD contains a
raw hash directly.

</details>

---

**Q7.** You made a detached-HEAD commit that turned out to be worthless
and you don't want it. What's the simplest way to discard it?

- A) `git branch -D` targeting the commit hash
- B) `git reset --hard` is required first
- C) It cannot be discarded — once committed, it's permanent
- D) Just `git switch` to a branch — the warning appears, but if you don't act on it, the commit naturally becomes unreachable and is eventually cleaned up

<details>
<summary>Answer</summary>

**D** — no special delete command is needed. Switching to a branch
without saving the detached commit leaves it unreachable from any ref;
it stays recoverable (via the printed hash or the reflog, which keeps it
30 days by default) and requires no action at all if you genuinely don't
want it — `git gc` can reclaim it once the reflog entry expires.

</details>

---

**Q8.** Why is it useful that `git status` prints "HEAD detached at
93a3581" rather than just "detached HEAD"?

- A) It isn't useful — the hash is redundant information
- B) It gives you the exact short hash immediately, without needing a separate command to look it up before recovering or referencing that position
- C) The hash shown is randomly generated each time for security
- D) It's required for `git commit` to function while detached

<details>
<summary>Answer</summary>

**B** — having the exact hash on hand in the status output means you can
immediately reference or recover that position (e.g. `git branch
<name> 93a3581`) without a separate lookup step.

</details>

---

**Q9.** You set `git config advice.detachedHead false`, then commit while
detached and switch away without saving. What happens?

- A) Nothing is printed at all — both the entering and leaving messages are silenced by this one setting
- B) The switch is blocked entirely, since the advisory can no longer warn you
- C) The commit is deleted immediately instead of becoming unreachable
- D) The leaving-behind warning still prints and names the abandoned commit — `advice.detachedHead` only controls the entering advisory, a separate message

<details>
<summary>Answer</summary>

**D** — with `advice.detachedHead` set to `false`, `git
switch main` after a detached commit still printed "Warning: you are
leaving 1 commit behind..." and the commit's hash; only the "how to keep
it" hint lines were dropped. The two messages are controlled
independently, and the leaving warning is not suppressed by this
setting.

</details>

---

**Q10.** You're in detached HEAD with an uncommitted edit to a tracked
file, and you try to `git switch main`, which would overwrite that file.
What happens?

- A) The edit is silently discarded and the switch proceeds
- B) The switch is refused with an error naming the file, asking you to commit or stash first
- C) Git automatically stashes the edit and proceeds
- D) The switch proceeds, but the edit is merged into `main` automatically

<details>
<summary>Answer</summary>

**B** — `error: Your local changes to the following files
would be overwritten by checkout: ... Please commit your changes or
stash them before you switch branches.` This protection is the same
whether HEAD is attached or detached — uncommitted tracked changes are
never silently discarded by a switch.

</details>

---

**Q11.** You are detached at an old commit and have a new, untracked file
`notes.txt`. The commit you want to switch to **tracks** a file named
`notes.txt`. What happens on `git switch main`?

- A) The untracked file is silently overwritten
- B) The switch is refused: "The following untracked working tree files would be overwritten by checkout"
- C) Git stashes your file and proceeds
- D) The switch proceeds and the file is deleted

<details>
<summary>Answer</summary>

**B** — Git never overwrites an untracked file silently. Move or remove
your file, then switch. Untracked files that the target commit does *not*
track simply stay in place.

</details>

---

**Q12.** You ran `git switch --detach <hash>` and then `git switch main`.
Which command takes you back to that detached commit?

- A) `git switch -`
- B) `git switch --detach -`
- C) `git checkout main`
- D) `git reset --hard -`

<details>
<summary>Answer</summary>

**B** — plain `git switch -` only returns to a previous *branch* and
refuses a commit (`a branch is expected, got commit`); `--detach -` goes
back to the previous position, detached or not.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 11b |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````