# Demo 08 — Undoing Changes: Every Scenario

## Overview

In Demo 06 you learned the four file lifecycle states and how `git restore`
and `git restore --staged` move a file between them. In Demo 07 you learned
to read history without changing it. This demo closes the loop: what do you
do when something in that history — or in your staged/working changes — is
wrong, and you need to undo it?

"Undo" is not one command in Git. It is a family of commands, and they
operate at different depths: the working directory, the index, the most
recent commit, or an arbitrary point in history. Reaching for the wrong one
either fails loudly (safe) or succeeds silently while destroying more than
you intended (dangerous). This demo builds a precise mental model of what
each command touches, so the choice stops being guesswork.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1 and 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder, so you can do
any of them, in any order, before or after the walkthrough.

**What this demo covers:**

- `git restore` / `git restore --staged` — revisited briefly, now placed
  correctly inside the full undo toolkit (full mechanics: Demo 06)
- The OLD/NEW split — why `git checkout -- <file>` was broken up into
  dedicated modern commands, and what `git restore` replaced
- `git reset --soft` / `--mixed` / `--hard` — three depths of rewinding
  the branch pointer
- `git revert` — undoing a commit by creating a new one, safe for shared history
- `git commit --amend` — replacing the most recent commit entirely
- `git rm` (plain) — removing a file from the index and the disk
- `ORIG_HEAD` — the bookmark `reset` leaves behind, and which commands
  write it
- A comparison of `revert`, `reset` and `amend`: what each does to
  history, and which is safe once a commit is shared
- A decision guide: given a symptom, which command actually fixes it

> **Scope:** this demo reverts an ordinary commit. Reverting a *merge*
> commit and resolving a revert *conflict* need ideas from Section 4
> (merges and conflicts), so they appear here only as forward references.

> **Checkpoint note:** this demo is longer than most Section 2 demos. Two
> checkpoints are marked — after Part 1 (the concepts) and after Step 6 of
> the walkthrough (the three `reset` modes). Stopping at either and
> resuming later loses nothing.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 07 complete | `git log --graph --all --decorate` (used to read branch tips) | You can read a `--graph` listing |
| Demo 06 complete | `git restore` and `git restore --staged` mechanics understood | You can explain the difference from memory |
| Demo 05 complete | HEAD/branch refs, `git update-ref`, `git rev-parse` | `git rev-parse HEAD` works |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 08 uses its own isolated repository — `src/taskflow-undo/`. It does
> not depend on any repo from a previous demo, though its project files are
> the same `taskflow` app used since Demo 06 for narrative continuity. The
> walkthrough pins the Git clock (two `export` lines), so every commit hash
> you see is identical on every machine.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| OLD/NEW command split | Why `git checkout` was split into `git switch` and `git restore`, and what problem the split solves |
| `git reset --soft` | Moves the branch pointer only — index and working directory untouched |
| `git reset --mixed` (default) | Moves the branch pointer and resets the index to match — working directory untouched |
| `git reset --hard` | Moves the branch pointer, index, AND working directory to match — destructive |
| `git revert` | Creates a **new** commit that undoes a previous commit's changes — original commit stays in history |
| `git commit --amend` | Replaces the most recent commit with a new one (new hash) — only safe before sharing |
| `git rm` (plain, no `--cached`) | Removes a file from both the index AND the working directory — contrasted with Demo 04's `git rm --cached` |
| Reflog | Why a "destroyed" commit is often still recoverable right after a reset or amend, and where to find it (forward reference: Demo 09) |
| `ORIG_HEAD` | A one-slot bookmark file written by `reset` (also `merge`, `rebase`, `pull`, `stash push`) but not by `amend` or `revert`; the one-step undo for a reset. It is a pseudo-ref with no reflog (Demo 10 lists it with the other pseudo-refs; Demo 09 teaches the reflog) |
| `revert` vs `reset` vs `amend` | What each does to history, how many commits each reaches, and which is safe once a commit is shared |
| Decision guide | Matching an undo scenario to the one command that actually solves it |

---

## Directory Structure

```
08-undoing-changes/
├── README.md                     # this file
├── 08-undoing-changes-anki.csv   # Anki flashcard deck
├── 08-undoing-changes-quiz.md    # standalone quiz
└── src/
    ├── try-it/                   # Try-it labs (created when you run one)
    ├── taskflow-undo/            # isolated repo for this demo
    └── break-fix/                # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-undo/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 07.*

1. You need to find the exact commit that introduced the literal string
   `"MAX_RETRIES"` into the codebase. Which `git log` flag do you use, and
   what does it match?

2. You run `git log --grep="urgent" --grep="fix" --all-match`. What does
   `--all-match` change about how the two `--grep` patterns are combined?

3. You want a one-line-per-commit summary of everything one author
   committed since March 1st. Which flags combine to do this, and what
   should the date look like?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `git log -S "MAX_RETRIES"` — the pickaxe flag. It finds commits where
the number of occurrences of that exact string changed (added or removed),
not just commits whose diff happens to mention it.

**2.** Without `--all-match`, multiple `--grep` patterns are OR'd together
— a commit matching *either* pattern is shown. `--all-match` changes this
to AND — a commit must match *every* `--grep` pattern given to be shown.

**3.** `git log --oneline --author="name" --since="2026-03-01 00:00"`.
`--author` matches the Author field only (`--committer` is a separate
flag), `--since` filters by committer date, and `--oneline` compresses each
commit to one line. The date carries an explicit time because a date with
no time of day borrows the current time of day (Demo 07).

</details>

---

## Part 1 — Where Each Undo Command Operates

Every undo command touches some combination of three places: the branch
pointer (which commit HEAD resolves to), the index (staged content), and
the working directory (files on disk). Knowing which of the three a
command touches — and which it leaves alone — is the entire model.

**The three places.** Demo 06 (Part 1) pictured them as a **desk**
(the working directory), an **outbox tray** (the index, or staging area)
and a **filing cabinet** (the commits, with a "you are here" marker on
the newest one: the branch pointer). That picture applies here
unchanged. Every undo command either moves changes between these places
or slides the marker backward.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHERE EACH UNDO COMMAND OPERATES                                        │
│                                                                          │
│                        BRANCH POINTER  INDEX          WORKING DIR        │
│  git restore <file>    —               —              from index         │
│  git restore --staged  —               from HEAD      —                  │
│  git reset --soft      moves           —              —                  │
│  git reset --mixed     moves           to new HEAD    —                  │
│  git reset --hard      moves           to new HEAD    to new HEAD        │
│  git revert            adds a commit   updated        updated            │
│  git commit --amend    replaces tip    unchanged      —                  │
│                                                                          │
│  Read the three reset rows top to bottom: each mode does everything the  │
│  one above it does, plus one more thing. --hard is the only one that     │
│  touches the working directory.                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

Every output block below uses the short status format, `git status -s`.
Demo 06 explains its two columns: the left one compares the index with
`HEAD` (what is staged), the right one compares the working directory with
the index (what is not). In the text a code is written in quotes, such as
`"A "`, `" M"` or `"??"`, so that the blank column stays visible; the
output blocks print it as Git does.

### `git reset` moves the branch pointer — the same mechanism as `git update-ref`

In Demo 05 you used `git update-ref refs/heads/main <hash>` directly to move
a branch pointer. `git reset <commit>` does exactly that under the hood —
it points the current branch at a different commit — and then, depending
on the flag, also updates the index and/or working directory to match. The
target can be any commit: an earlier one, or one you reset away from a
moment ago. `git reset` also records the branch's previous position in
`.git/ORIG_HEAD` before it moves (explained below).

> **Notation** — the two notations the pictures in this demo use.

```
  C ◄── D     D's parent is C (the arrow points back in time)
  main → D    the branch `main` points at commit D
  "A " " M" "??"   git status -s codes (Demo 06 explains the columns)
```

Picture a three-commit history with the branch on the newest commit, `C`.
After `git reset <mode> B` the branch points at `B`. Commit `C` is not
deleted — it is still stored — but no branch points to it any more:

```
┌──────────────────────────────────────────────────────────────────────────┐
│ BEFORE   A ◄── B ◄── C        main → C                                   │
│                                                                          │
│ git reset <mode> B                                                       │
│                                                                          │
│ AFTER    A ◄── B              main → B      ORIG_HEAD → C                │
│                   C is still stored, but no branch points to it          │
└──────────────────────────────────────────────────────────────────────────┘
```

**Why three modes exist, not just one:** the three flags answer three
different real questions:

- *"I want to go back to an earlier commit, but keep everything I've
  since done as one staged change I can re-commit cleanly."* → `--soft`
- *"I want to go back to an earlier commit and re-decide what to stage
  from scratch, but keep my files as they are on disk."* → `--mixed` (the
  default when no flag is given)
- *"I want to go back to an earlier commit and throw away everything
  since then — completely."* → `--hard`

The same reset, run in each mode, leaves the three places in different
states. Suppose commit `C` was the one that added a new file, `notes.txt`:

```
┌──────────────────────────────────────────────────────────────────────────┐
│ You are on C, which added a new file notes.txt.  Run: git reset <mode> B │
│                                                                          │
│           branch    staging area    working         git status -s        │
│           pointer   (index)         directory       afterwards shows     │
│ --soft    → B       has notes.txt   has notes.txt   "A " notes.txt       │
│ --mixed   → B       no notes.txt    has notes.txt   "??" notes.txt       │
│ --hard    → B       no notes.txt    no notes.txt    (nothing printed)    │
└──────────────────────────────────────────────────────────────────────────┘
```

**`git reset` with no arguments at all** is a fourth, narrower form worth
knowing separately: it means `--mixed HEAD` — the branch pointer doesn't
move anywhere (the target is the *current* HEAD, not an earlier commit),
and only the index is reset to match it. In practice this simply unstages
everything currently staged, with the working directory left untouched.

> **Try it 1 — what each reset mode leaves in the three places** · about 6 minutes
>
> Nothing from the walkthrough is needed. The last commit, "Add notes",
> added `notes.txt`; each task resets back over it in a different mode. `git
> branch keep` bookmarks the starting commit so every task can start from it
> again (branches: Demo 10; here it only adds a label). `<h1>`, `<h2>` stand
> for hashes (yours differ): the same label means the same commit.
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo b > b.txt
> git add b.txt
> git commit -q -m "Add b"
> echo notes > notes.txt
> git add notes.txt
> git commit -q -m "Add notes"
> git branch keep
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add notes
> # <h2> Add b
> # <h3> Add a
> # <h4> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — `--soft`: only the pointer moves**
>
> ```bash
> git reset --soft HEAD~1
> cat .git/refs/heads/main
> # <h2>
> git status -s
> # A  notes.txt
> ls
> # a.txt
> # b.txt
> # notes.txt
> ```
>
> *Shows:* the branch file holds the earlier commit; `notes.txt` is still
> staged (`"A "`) and still on disk.
>
> **Task 2 — `--mixed`: the pointer and the index move**
>
> ```bash
> git reset -q --hard keep
> git reset --mixed HEAD~1
> git status -s
> # ?? notes.txt
> ls
> # a.txt
> # b.txt
> # notes.txt
> ```
>
> *Shows:* the index no longer has `notes.txt`, so it is untracked (`"??"`);
> the file is still on disk.
>
> **Task 3 — `--hard`: the pointer, the index and the files move**
>
> ```bash
> git reset -q --hard keep
> git reset --hard HEAD~1
> # HEAD is now at <h2> Add b
> git status -s   # prints nothing
> ls
> # a.txt
> # b.txt
> ```
>
> *Shows:* nothing is left to report, and `notes.txt` is gone from disk.
>
> **Task 4 — a bare `git reset` leaves the branch where it is**
>
> ```bash
> git reset -q --hard keep
> echo more >> a.txt
> git add a.txt
> git status -s
> # M  a.txt
> git reset
> # Unstaged changes after reset:
> # M    a.txt
> git status -s
> #  M a.txt
> cat .git/refs/heads/main
> # <h1>
> ```
>
> *Shows:* the target is `HEAD` itself: the branch file is unchanged and
> only the index is reset, so the edit is now unstaged.
>
> **Task 5 — the same pointer move by hand**
>
> ```bash
> git reset -q --hard keep
> git update-ref refs/heads/main main~1
> cat .git/refs/heads/main
> # <h2>
> git status -s
> # A  notes.txt
> ```
>
> *Shows:* `git update-ref` (Demo 05) moves only the pointer, which is what
> `--soft` does; `notes.txt` is still staged.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### `ORIG_HEAD` — the bookmark `reset` leaves behind

Before `git reset` moves the branch, it writes the commit the branch was
on into a small file, `.git/ORIG_HEAD`. If the reset was a mistake,
`git reset --hard ORIG_HEAD` puts the branch back where it was. Think of
it as a bookmark you drop before taking a big step: one slot, holding the
position you just left.

`ORIG_HEAD` is written by more than `reset`. Git's manual (gitrevisions)
describes it as created by commands that move `HEAD` "in a drastic way"
and names `am`, `merge`, `rebase` and `reset`; `pull` runs a merge or a
rebase, and `stash push`. In practice:

| Command | Writes `ORIG_HEAD`? | Taught in |
|---|---|---|
| `git reset` (all three modes, and even a bare `git reset`) | yes | this demo |
| `git merge` (even a fast-forward) | yes | Demo 13 |
| `git rebase` | yes | Demo 15 |
| `git pull` | yes | Demo 17 |
| `git stash push` | yes | Demo 09 |
| `git commit --amend` | no | this demo |
| `git revert` | no | this demo |
| `git switch` | no | Demo 10 |
| `git cherry-pick` | no | Demo 16 |

**Why only some commands?** The manual's wording is the only reason Git
gives: `ORIG_HEAD` is for commands that move `HEAD` in a drastic way, and
it does not explain the omissions. What you can rely on instead: after a
`revert` nothing needs bookmarking, because the commit it undid is still in
the branch, one step down (`HEAD~1`); after an `amend` the old commit is
one step down in the reflog (`HEAD@{1}`, shown in Part 2).

**Is it a ref, like `HEAD`?** Partly. `ORIG_HEAD` is a **pseudo-ref**: a
file directly under `.git/` that holds one hash, and you can write it
wherever Git expects a commit (`git reset --hard ORIG_HEAD`,
`git show ORIG_HEAD`). Unlike a branch it does not live under
`.git/refs/`, and `git show-ref` does not list it. Unlike `HEAD` and
branches it has **no reflog**: `.git/logs` holds only `HEAD` and
`refs/`, and `git reflog show ORIG_HEAD` prints nothing. The history of
where it pointed is only what `HEAD`'s reflog records, as
`reset: moving to …` lines.

**One slot, and it swaps.** The next command that writes it replaces the
old value, even `git reset --hard ORIG_HEAD` itself: afterwards
`ORIG_HEAD` holds the commit you just left, so the same command goes back
again (shown under `git reset --hard` in Part 2). For older positions use
the reflog.

**Where else to read about it.** Backward: Demo 05 (what a ref is). Forward:
Demo 09 (the reflog), Demo 11b ("Anatomy of the ref store" lists the
pseudo-refs), Demo 27 (undoing a merge or a rebase with `ORIG_HEAD`). This
demo uses it for `reset` and shows in Part 2 why an amend leaves it
untouched.

> **Try it 2 — `ORIG_HEAD`: the bookmark `reset` leaves behind** · about 6 minutes
>
> Nothing from the walkthrough is needed. `ORIG_HEAD` is a small file
> directly under `.git/` that holds one commit. `git reset --hard ORIG_HEAD`
> goes back to it. `<h1>`, `<h2>` stand for hashes (yours differ): the same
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo b > b.txt
> git add b.txt
> git commit -q -m "Add b"
> echo notes > notes.txt
> git add notes.txt
> git commit -q -m "Add notes"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add notes
> # <h2> Add b
> # <h3> Add a
> # <h4> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> test -f .git/ORIG_HEAD && echo present || echo absent
> # absent
> ```
>
> **Task 1 — a reset writes it**
>
> ```bash
> git reset --soft HEAD~1
> cat .git/ORIG_HEAD
> # <h1>
> cat .git/refs/heads/main
> # <h2>
> ```
>
> *Shows:* `ORIG_HEAD` holds the commit the branch stood on before the
> reset; the branch file holds the new position.
>
> **Task 2 — go back, and watch it swap**
>
> ```bash
> git reset --hard ORIG_HEAD
> # HEAD is now at <h1> Add notes
> cat .git/refs/heads/main
> # <h1>
> cat .git/ORIG_HEAD
> # <h2>
> ```
>
> *Shows:* the branch is back on the old tip, and `ORIG_HEAD` now holds the
> commit you just left: one slot, and it swaps.
>
> **Task 3 — `revert` and `amend` do not write it**
>
> ```bash
> git reset -q --hard HEAD~1
> cat .git/ORIG_HEAD
> # <h1>
> git revert --no-edit HEAD > /dev/null
> cat .git/ORIG_HEAD
> # <h1>
> git commit -q --amend -m "Revert notes (reworded)"
> cat .git/ORIG_HEAD
> # <h1>
> ```
>
> *Shows:* all three lines are the same hash, the one the last `reset`
> wrote: neither command touched it.
>
> **Task 4 — it is a file, not a branch**
>
> ```bash
> git show-ref | grep ORIG_HEAD
> ls .git/logs
> # HEAD
> # refs
> ```
>
> *Shows:* `git show-ref` does not list it (no output above), and
> `.git/logs` has no `ORIG_HEAD` entry: it has no reflog.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### The OLD/NEW split — why `git checkout` needed to be broken up

This section is about the fourth tool in the box above, `git restore`
(Demo 06), and where it came from. The same split returns twice: `git switch
-c` against `git checkout -b` in Demo 10, and `git switch --detach` against
`git checkout <hash>` in Demo 11.

Before Git 2.23 (August 2019), `git checkout` did three unrelated things
depending on its arguments:

```bash
git checkout <branch>        # switch to a different branch
git checkout <commit-hash>   # detach HEAD (Demo 11)
git checkout -- <file>       # discard working directory changes to a file
```

These three behaviors share no conceptual thread — switching branches and
discarding a file's edits are unrelated operations that happened to be
bolted onto the same command name. That made `git checkout` a frequent
source of mistakes: a name that is not a branch is treated as a *file*, so
a mistyped branch name that happens to match a filename silently discards
that file's edits instead of failing with "branch not found."

Git 2.23 introduced two dedicated replacements:

```bash
git switch <branch>          # NEW — replaces checkout for branch switching
                              #        (full coverage: Demo 10)
git restore <file>            # NEW — replaces `checkout -- <file>`
                              #        (full coverage: Demo 06)
```

The old command still exists and still works; each new command does one
job and cannot be mistaken for the other.

> **`git checkout -- <file>` vs `git restore <file>`:** they produce the
> same result today, but `checkout` keeps its branch-switching ambiguity as
> a live footgun (an argument can be read as a branch or as a file);
> `restore` cannot be confused with switching branches because it does
> nothing else.

> **Try it 3 — `git checkout <file>` versus `git restore <file>`, and the branch-name trap** · about 6 minutes
>
> Nothing from the walkthrough is needed. `git restore` (Demo 06) replaced
> one of the three jobs of the old `git checkout`; the other two are `git
> switch` jobs (Demo 10). `<h1>`, `<h2>` stand for hashes (yours differ):
> the same label means the same commit.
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
> echo v1 > app.js
> git add app.js
> git commit -q -m "Add app"
> echo v1 > release
> git add release
> git commit -q -m "Add release notes"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add release notes
> # <h2> Add app
> # <h3> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — the OLD way: `git checkout <file>`**
>
> ```bash
> echo edit >> app.js
> git status -s
> #  M app.js
> git checkout app.js
> # Updated 1 path from the index
> git status -s   # prints nothing: clean
> ```
>
> *Shows:* the edit is gone; Git says it updated one path from the index.
>
> **Task 2 — the NEW way: `git restore <file>`**
>
> ```bash
> echo edit >> app.js
> git restore app.js
> git status -s   # prints nothing: clean
> ```
>
> *Shows:* the same result, from a command that cannot be read as a branch
> switch.
>
> **Task 3 — the trap: a branch name that is also a file name**
>
> ```bash
> echo "my edit" >> release
> git checkout release
> # Updated 1 path from the index
> git status -s
> cat release
> # v1
> ```
>
> *Shows:* there is no branch `release`, so `checkout` took the word as a
> file and silently discarded the edit.
>
> **Task 4 — `switch` fails loudly**
>
> ```bash
> echo "my edit" >> release
> git switch release
> # fatal: invalid reference: release
> git status -s
> #  M release
> ```
>
> *Shows:* `git switch` only takes branches, so it refuses and the edit
> stays (`" M"`).
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> How `reset` compares with `revert` and `amend` is covered at the end of
> Part 2, once you have met all three.

> **Checkpoint:** Part 1 covers the concepts — you can stop here and
> resume at Part 2 without losing anything. Parts 2–4 are hands-on: the
> command introductions, the walkthrough, and the decision guide.

---

## Part 2 — Command Introductions

Six commands are the subject of this demo. Each introduction is followed
by a picture of what the command does to the branch, and by a **Try it**
block that builds a small repository of its own, so you can run the
command without the walkthrough. `git reflog` appears in several blocks:
it is a black box here (Demo 09 teaches it), used only to find a hash.
After the six commands, a comparison subsection puts `revert`, `reset` and
`amend` side by side.

### Command introduction — `git reset --soft`

```
NAME
  git reset --soft <commit> — move the branch pointer to <commit>;
                              leave the index and working directory untouched

SYNTAX
  git reset --soft HEAD~1        move back one commit
  git reset --soft HEAD~N        move back N commits
  git reset --soft <hash>        move to a specific commit

OPTIONS
  --soft      move the branch pointer only
  <commit>    where to move it: HEAD~N, a hash, ORIG_HEAD, a branch name
  HEAD~N      the commit N steps back from HEAD: HEAD~1 is its parent,
              HEAD~2 its grandparent (legend in Demo 05; against `git
              log` in Demo 07)

WHY
  You made several small, messy "wip" commits while exploring an approach,
  and now want to combine them into one clean commit — without losing any
  of the actual content. --soft rewinds "what commit are we on" while
  leaving every changed line already staged, ready for one clean commit.

PRECONDITION
  # Requires: a valid commit. It does NOT have to be an ancestor of the
  #   current tip — a commit you reset away from is a valid target too.
  # No error if index/working dir have uncommitted changes — those are
  #   simply preserved as-is; --soft never touches them
  # Before moving, reset saves the old position in .git/ORIG_HEAD

SCENARIOS
  Real life: you saved a report as "draft", "draft2" and "draft-final"
  over one afternoon. Before emailing it you want ONE clean file, not
  three. --soft folds the three saves back into a single one.
  Squash the last 2 "wip" commits into one clean commit:
    git reset --soft HEAD~2
    # → branch pointer moves back 2 commits
    # → all changes from both commits are now staged (the staging area
    #   still holds the finished feature; HEAD simply moved back, so Git
    #   now reports the whole feature as "staged, not yet committed")
    git commit -m "Add priority levels with validation"

WHAT IT DOES
  Moves the current branch's ref to point at <commit> — same underlying
  mechanism as git update-ref (Demo 05). Does NOT touch the index. Does
  NOT touch the working directory. Since the index still holds whatever
  was staged before, and HEAD now points further back, the difference
  between the old commits' combined content and the new (earlier) HEAD
  shows up as staged changes ready to commit. Like every reset, it first
  writes the old position to .git/ORIG_HEAD (Part 1).
```

A picture of squashing the two "wip" commits into one (only the last
three commits are drawn):

```
┌───────────────────────────────────────────────────────────────────┐
│ BEFORE    c56875b ◄── 856e961 ◄── 368ce2e        main → 368ce2e   │
│                       wip: add     wip: validate                  │
│                       priority     priority level                 │
│                                                                   │
│ git reset --soft HEAD~2                                           │
│                                                                   │
│ AFTER     c56875b                                main → c56875b   │
│           ORIG_HEAD → 368ce2e (where main stood before reset)     │
│           staging area still holds priority.js (both wip commits) │
│                                                                   │
│ git commit -m "Add priority levels with validation"               │
│                                                                   │
│ NOW       c56875b ◄── c54c700                    main → c54c700   │
│                       one clean commit                            │
│           ORIG_HEAD → 368ce2e (a commit does not change it)       │
└───────────────────────────────────────────────────────────────────┘
```

> **Observation:** the two wip commits' combined changes are staged as one
> clean addition — nothing was lost, nothing needs re-editing.

`reset --soft` can also move the branch *forward*, to a commit that is not
an ancestor of the current tip. That needs a commit that was just
discarded, so it is shown under `git reset --hard` below.

---

> **Try it 4 — `git reset --soft`: squash two "wip" commits into one** · about 5 minutes
>
> Nothing from the walkthrough is needed. Two small commits build one
> feature; `--soft` folds them back into a single staged change. `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit.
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo one > priority.txt
> git add priority.txt
> git commit -q -m "wip: add priority"
> echo two >> priority.txt
> git add priority.txt
> git commit -q -m "wip: validate priority"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> wip: validate priority
> # <h2> wip: add priority
> # <h3> Add a
> # <h4> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — rewind two commits, keep the work staged**
>
> ```bash
> git reset --soft HEAD~2
> git log --oneline
> # <h3> Add a
> # <h4> Initial commit
> git status -s
> # A  priority.txt
> git diff --cached --stat
> #  priority.txt | 2 ++
> #  1 file changed, 2 insertions(+)
> ```
>
> *Shows:* both commits' changes are staged as one change; nothing was lost
> and nothing needs re-editing.
>
> **Task 2 — commit it once**
>
> ```bash
> git commit -q -m "Add priority levels"
> git log --oneline
> # <h5> Add priority levels
> # <h3> Add a
> # <h4> Initial commit
> ```
>
> *Shows:* one clean commit replaces the two.
>
> **Task 3 — undo the squash**
>
> ```bash
> git reset --soft ORIG_HEAD
> git log --oneline
> # <h1> wip: validate priority
> # <h2> wip: add priority
> # <h3> Add a
> # <h4> Initial commit
> git status -s   # prints nothing: clean
> ```
>
> *Shows:* `--soft` can also move the branch forward, to the commit it just
> left; index and files already match it, so the tree is clean.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git reset --mixed` (the default)

```
NAME
  git reset --mixed <commit> — move the branch pointer to <commit> and
                                reset the index to match; leave the
                                working directory untouched
                                (this is the default when no flag is given)

SYNTAX
  git reset HEAD~1               same as --mixed HEAD~1 (default flag)
  git reset --mixed HEAD~1       explicit form
  git reset                      unstage everything, keep HEAD where it is
                                  (equivalent to --mixed HEAD — the target
                                  is HEAD itself, so the branch pointer
                                  doesn't move anywhere; only the index
                                  changes)

OPTIONS
  --mixed     move the pointer and reset the index (the default mode)
  <commit>    where to move it; omitted means HEAD

WHY
  You staged something and want to reconsider from scratch — either
  unstage everything without moving HEAD at all, or move HEAD back and
  get that commit's changes back as unstaged edits you can re-review
  before re-committing (as opposed to --soft, which leaves them staged).

PRECONDITION
  # Requires: a valid commit (any commit, as with --soft)
  # Working directory files are never touched — this is what
  #   distinguishes --mixed from --hard

SCENARIOS
  Real life: you committed in a hurry and then notice the commit
  includes a file that does not belong in it. Step back one commit, and
  choose again what goes into the next one.
  Unstage everything currently staged, HEAD stays put:
    git reset
  Move HEAD back one commit, get its changes back as unstaged edits:
    git reset --mixed HEAD~1
    # equivalent, explicit form

WHAT IT DOES
  Moves the branch pointer to <commit> (same as --soft). Additionally
  resets the index to match that commit exactly — any files that were
  staged relative to the OLD HEAD are now compared against the NEW
  (earlier) HEAD instead. If the target commit didn't have a file that
  the old HEAD had, the index entry for that file is removed entirely —
  it becomes untracked (see the picture below and Try it 5). The working directory is
  never touched by any reset mode below --hard. Like every reset, it
  first writes the old position to .git/ORIG_HEAD (Part 1).

  vs git reset --soft:
    --soft:  index unchanged, everything is staged
    --mixed: index reset to match new HEAD, changes become UNSTAGED
    Same branch-pointer move; different treatment of the index only.
```

A picture of stepping back one commit over a commit that added a new file:

```
┌──────────────────────────────────────────────────────────────────────────┐
│ BEFORE    c54c700 ◄── ccc0c69                    main → ccc0c69          │
│                       Add task tagging support                           │
│                                                                          │
│ git reset --mixed HEAD~1                                                 │
│                                                                          │
│ AFTER     c54c700                                main → c54c700          │
│           ccc0c69 is still stored                ORIG_HEAD → ccc0c69     │
│           index: no src/tags.js     disk: src/tags.js still there        │
│           git status -s shows  "??"  for src/tags.js                     │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Table** — `git reset --mixed HEAD~1` in the three places of Part 1: what
> moved and what did not.

```
  git reset --mixed HEAD~1

            branch    index (staged)     working directory   status -s
  BEFORE    ccc0c69   same as HEAD       src/tags.js         (clean)
  AFTER     c54c700   same as HEAD:      src/tags.js         "??" src/tags.js
                      no src/tags.js     (untouched)
            ORIG_HEAD → ccc0c69   (every reset writes it)

  Moved: the branch pointer and the index. Not moved: the file on disk.
```

> **Observation:** a bare `git reset` moves nothing: `HEAD` stays on the same
> commit and only the index changes, so a newly staged file goes back to
> untracked. Try it 5 runs it.

> **Observation:** `src/tags.js` is untracked, NOT modified — because the
> commit being undone was the one that first added this file; the new HEAD
> never had it, so the index has no entry for it at all. The file content
> is fully intact on disk — `--mixed` never touches the working directory.

> **Common question:** Are `git reset` and `git restore --staged` the same?
> Both unstage, and either accepts a path (`git reset <path>` or
> `git restore --staged <path>`), but they differ in scope. A bare
> `git reset` unstages everything in the repository, even when you run it
> from a subdirectory. `git restore --staged .` unstages only the current
> directory and below; `git restore --staged :/` covers the whole
> repository, and a bare `git restore --staged` fails with `fatal: you
> must specify path(s) to restore`. In a repository with no commits,
> `git reset` works but `restore --staged` fails (Demo 06). `git reset`
> can also move the branch pointer; `git restore` never does.

---

> **Try it 5 — `git reset` and `git reset --mixed`: unstage, or step back and keep the files** · about 6 minutes
>
> Nothing from the walkthrough is needed. `src/tags.js` is a new file that
> gets staged, committed and then un-committed. `<h1>`, `<h2>` stand for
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo tag > tags.js
> git add tags.js
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add a
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — a bare `git reset` unstages everything**
>
> ```bash
> git reset
> git status -s
> # ?? tags.js
> cat .git/refs/heads/main
> # <h1>
> ```
>
> *Shows:* the branch file did not change; only the index did, so the new
> file is untracked (`"??"`).
>
> **Task 2 — step back one commit and keep the file**
>
> ```bash
> git add tags.js
> git commit -q -m "Add tagging"
> git reset --mixed HEAD~1
> git log --oneline -1
> # <h1> Add a
> git status -s
> # ?? tags.js
> cat tags.js
> # tag
> ```
>
> *Shows:* the file is untracked, not modified: the commit being undone was
> the one that added it, so the new `HEAD` has no entry for it. The content
> is intact on disk.
>
> **Task 3 — when the undone commit only changed a file**
>
> ```bash
> git add tags.js
> git commit -q -m "Add tagging"
> echo edit >> tags.js
> git commit -q -a -m "Edit tags"
> git reset --mixed HEAD~1
> # Unstaged changes after reset:
> # M    tags.js
> git status -s
> #  M tags.js
> ```
>
> *Shows:* this time the new `HEAD` has the file, so the change comes back
> as an unstaged edit (`" M"`).
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git reset --hard`

```
NAME
  git reset --hard <commit> — move the branch pointer, index, AND
                               working directory to match <commit>

SYNTAX
  git reset --hard HEAD          discard uncommitted changes; HEAD stays put
  git reset --hard HEAD~1        discard the last commit AND all its changes
  git reset --hard <hash>        jump to any commit, discard all since

OPTIONS
  --hard      move the pointer, reset the index, and overwrite tracked files
  <commit>    where to move to; HEAD means "stay here and discard changes"

WHY
  Sometimes you want to throw away an entire line of work completely —
  not keep it staged (--soft), not keep it on disk (--mixed), but make
  the working directory look exactly like it did at some earlier point.

PRECONDITION
  # DESTRUCTIVE for uncommitted work. Edits you never staged or committed
  #   are not stored anywhere in Git, so nothing can bring them back — the
  #   same way git restore discards them (Demo 06). Run git diff first.
  # COMMITTED work is different: a commit you reset away from is still
  #   in the object store and in the reflog, so it can be recovered right
  #   afterward (full recovery workflows: Demo 27).

SCENARIOS
  Real life: you spent an hour on an experiment, it turned out to be a
  dead end, and you want the project to look exactly like it did at your
  last good commit.
  Discard all uncommitted changes, keep HEAD where it is:
    git reset --hard HEAD
  Discard the most recent commit entirely, including its content:
    git reset --hard HEAD~1

WHAT IT DOES
  Moves the branch pointer to <commit> (same as --soft/--mixed).
  Resets the index to match (same as --mixed). Additionally overwrites
  every tracked file in the working directory to match <commit> exactly.
  Untracked files are NOT touched — reset --hard only affects files Git
  is already tracking. Like every reset, it first writes the old position
  to .git/ORIG_HEAD (Part 1).

  vs git reset --mixed:
    --mixed: working directory left as-is, however messy
    --hard:  working directory forcibly overwritten to match
    This is the only reset mode that touches the working directory.
```

> **Table** — what `git reset --hard HEAD` touched: a tracked file with an
> edit, and an untracked file.

```
  git reset --hard HEAD               HEAD stays at 26fbb58

  item                         before            after
  src/tasks.js  (tracked)      " M" edited       the edit is gone
  scratch.txt   (untracked)    "??" present      "??" present, untouched

  --hard overwrites tracked files only. Untracked files are left alone.
  ORIG_HEAD → 26fbb58   (every reset writes it, even --hard HEAD)
```

> **Observation:** the edit to the tracked file is gone; the untracked
> file was not touched.

Discarding an entire commit works the same way, with `HEAD~1` as the target:

A picture of discarding the newest commit:

```
┌──────────────────────────────────────────────────────────────────────────┐
│ BEFORE    26fbb58 ◄── a5f6ba1                    main → a5f6ba1          │
│                       wip: broken experimental feature                   │
│                                                                          │
│ git reset --hard HEAD~1                                                  │
│                                                                          │
│ AFTER     26fbb58                                main → 26fbb58          │
│           a5f6ba1 is still stored                ORIG_HEAD → a5f6ba1     │
│           index and disk now match 26fbb58; experimental-feature.js gone │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `reset --hard` overwrote the working directory to match the
> new `HEAD`, so a file that only the discarded commit had is gone from disk
> entirely.

> **The commit isn't actually destroyed yet.** The reflog still lists it,
> and `.git/ORIG_HEAD` points at it directly — a second way to find the
> pre-reset commit:
> ```bash
> git reflog -4
> # 26fbb58 HEAD@{0}: reset: moving to HEAD~1
> # a5f6ba1 HEAD@{1}: commit: wip: broken experimental feature
> # 26fbb58 HEAD@{2}: reset: moving to HEAD
> # 26fbb58 HEAD@{3}: commit: Add task tagging support
> cat .git/ORIG_HEAD
> # a5f6ba118da54766858feb4827a09219bbcbefa6
> git cat-file -t ORIG_HEAD
> # commit
> ```
> Reading a reflog line: `26fbb58` = the resulting commit hash,
> `HEAD@{0}` = position in the reflog (`{0}` is the most recent entry,
> `{1}` the one before it, and so on), `reset: moving to HEAD~1` = the
> action that produced the entry. Full reflog mechanics are Demo 09's
> subject — this is just enough to locate a hash right now.
>
> **How long does it last?** Commits the reflog still references are not
> removed by `git gc`; by default the reflog keeps entries for commits no
> longer on any branch for 30 days (`gc.reflogExpireUnreachable`). The
> two-week `gc.pruneExpire` applies to objects *nothing* references —
> such as the unstaged blob left by `git restore --staged`. Both settings
> are explained in Demo 03.
> For this demo the takeaway is narrower: `reset --hard` is reversible
> right afterward, via the reflog, for anything that was actually
> committed — but it gives you no such safety net for edits you never
> staged, which were never written as a Git object in the first place.
> (An edit you had staged first is the exception: staging wrote it as a
> blob that nothing points to, and `git fsck --lost-found` can still
> list it until `gc` prunes it, as Demo 03 explains.)

The forward-move case for `git reset --soft` (a target that is not an
ancestor) belongs here, because it needs the discarded commit above.

*Starting state:* `main` is back on `26fbb58` and `ORIG_HEAD` points at `a5f6ba1`, the commit just discarded. `git reset --soft ORIG_HEAD` moves the branch *forward* to it, even though it is not an ancestor of the tip (Try it 6 runs this):

```
┌──────────────────────────────────────────────────────────────────────────┐
│ BEFORE    26fbb58                  main → 26fbb58   ORIG_HEAD → a5f6ba1  │
│           a5f6ba1 is still stored, and its parent is still 26fbb58       │
│                                                                          │
│ git reset --soft ORIG_HEAD                                               │
│                                                                          │
│ AFTER     26fbb58 ◄── a5f6ba1                    main → a5f6ba1          │
│           a5f6ba1 → 26fbb58 (its parent link) was never touched;         │
│           only the label moved                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `ORIG_HEAD` was the commit just reset away from, so the branch
> moved *forward* to it. The staged deletion appears because the index and
> working directory did not follow.

> **Common question:** Why does `git status -s` show a staged delete
> (`"D " src/experimental-feature.js`) when I only moved the branch?
> `git status` compares the index with HEAD. After `reset --hard HEAD~1`
> the file is gone from the index and from disk. `reset --soft ORIG_HEAD`
> then moves HEAD forward to `a5f6ba1`, a commit that contains the file,
> and leaves the index and working directory alone. HEAD now has the file
> and the index does not, so the left-hand column reports a deletion
> waiting to be committed. The right-hand column is blank because the
> working directory and the index agree: neither has the file.

```
┌─────────────────────────────────────────────────────────────────────────┐
│ After  git reset --hard HEAD~1  and then  git reset --soft ORIG_HEAD    │
│                                                                         │
│                              HEAD (a5f6ba1)   index       working dir   │
│ src/experimental-feature.js  has the file     no file     no file       │
│                                                                         │
│ git status compares:                                                    │
│   index vs HEAD         HEAD has it, index lacks it  → D  (left column) │
│   working dir vs index  neither has it               → blank (right)    │
└─────────────────────────────────────────────────────────────────────────┘
```

**Going forward with `--hard`, and undoing the undo.** `--soft` is used
above to show the branch label moving on its own. Every mode accepts any
commit, an ancestor or not, so `--hard` can go forward too. *Starting
state:* a fresh throwaway repository (this block carries its own setup)
with five commits, each adding one file; the dates are pinned, so the
hashes match:

```bash
d() { export GIT_AUTHOR_DATE="2024-03-0$1T09:00:00+0000" \
             GIT_COMMITTER_DATE="2024-03-0$1T09:00:00+0000"; }
git init -q -b main r5 && cd r5
git config user.name "demoit" && git config user.email "demoit@lab.local"
d 1; echo a > a.txt; git add a.txt; git commit -qm "Add a"
d 2; echo b > b.txt; git add b.txt; git commit -qm "Add b"
d 3; echo c > c.txt; git add c.txt; git commit -qm "Add c"
d 4; echo d > d.txt; git add d.txt; git commit -qm "Add d"
d 5; echo e > e.txt; git add e.txt; git commit -qm "Add e"

git log --oneline
# 12886fb Add e
# 540cca2 Add d
# 2b78c42 Add c
# 169eed8 Add b
# 1235ff4 Add a

git reset --soft HEAD~3          # back to "Add b"; ORIG_HEAD = 12886fb
git log --oneline
# 169eed8 Add b
# 1235ff4 Add a
git status -s
# A  c.txt
# A  d.txt
# A  e.txt

git reset --hard ORIG_HEAD       # forward again, index and files too
# HEAD is now at 12886fb Add e
git status -s
#                                <- nothing printed: the tree is clean
git rev-parse --short ORIG_HEAD
# 169eed8                        <- the bookmark swapped: it holds "Add b" now
```

```
┌──────────────────────────────────────────────────────────────────────────┐
│ BEFORE    1235ff4 ◄── 169eed8 ◄── 2b78c42 ◄── 540cca2 ◄── 12886fb        │
│                                                     main → 12886fb       │
│                                                                          │
│ git reset --soft HEAD~3                                                  │
│                                                                          │
│ AFTER     1235ff4 ◄── 169eed8                       main → 169eed8       │
│           2b78c42 ◄── 540cca2 ◄── 12886fb are still stored,              │
│           still linked to each other;  ORIG_HEAD → 12886fb               │
│           index holds c, d, e (staged)                                   │
│                                                                          │
│ git reset --hard ORIG_HEAD                                               │
│                                                                          │
│ NOW       1235ff4 ◄── 169eed8 ◄── 2b78c42 ◄── 540cca2 ◄── 12886fb        │
│                                                     main → 12886fb       │
│           index and disk match 12886fb;  ORIG_HEAD → 169eed8             │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Common question:** Could the first step have used `--hard` instead of
> `--soft`? Yes: `git reset --hard HEAD~3` moves `main` to the same place
> and also sets `ORIG_HEAD` to `12886fb`, but it deletes the staged files
> from the index and the disk. `--soft` keeps them as staged changes.
> Going back is the same either way: `git reset --hard ORIG_HEAD`. No
> commit is "stitched back": every commit stores its own parent link, and
> a reset never changes one, so `2b78c42 ◄── 540cca2 ◄── 12886fb` stays
> intact while no branch points at it, and moving `main` to `12886fb`
> makes the whole chain reachable again.

---

> **Try it 6 — `git reset --hard`: discard edits, discard a commit, get it back** · about 8 minutes
>
> Nothing from the walkthrough is needed. `reset --hard` overwrites tracked
> files: an edit you never committed cannot be brought back, a commit can.
> `git reflog` is a black box here (Demo 09); it only lists where `HEAD` has
> been. `<h1>`, `<h2>` stand for hashes (yours differ): the same label means
> the same commit.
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo b > b.txt
> git add b.txt
> git commit -q -m "Add b"
> echo notes > notes.txt
> git add notes.txt
> git commit -q -m "Add notes"
> git branch keep
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add notes
> # <h2> Add b
> # <h3> Add a
> # <h4> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — discard uncommitted edits**
>
> ```bash
> echo oops >> a.txt
> echo scratch > scratch.txt
> git status -s
> #  M a.txt
> # ?? scratch.txt
> git reset --hard HEAD
> # HEAD is now at <h1> Add notes
> git status -s
> # ?? scratch.txt
> rm scratch.txt
> ```
>
> *Shows:* the edit to the tracked file is gone; the untracked file was not
> touched.
>
> **Task 2 — discard a whole commit**
>
> ```bash
> echo x > exp.js
> git add exp.js
> git commit -q -m "wip: experiment"
> git reset --hard HEAD~1
> # HEAD is now at <h1> Add notes
> git log --oneline -2
> # <h1> Add notes
> # <h2> Add b
> ls
> # a.txt
> # b.txt
> # notes.txt
> ```
>
> *Shows:* `exp.js` is gone from disk: `--hard` made the working directory
> match the new `HEAD`.
>
> **Task 3 — the commit is still there**
>
> ```bash
> git reflog -3
> # <h1> HEAD@{0}: reset: moving to HEAD~1
> # <h5> HEAD@{1}: commit: wip: experiment
> # <h1> HEAD@{2}: reset: moving to HEAD
> git reset --hard ORIG_HEAD
> # HEAD is now at <h5> wip: experiment
> ls
> # a.txt
> # b.txt
> # exp.js
> # notes.txt
> ```
>
> *Shows:* the reflog still lists the discarded commit and `ORIG_HEAD`
> points at it; resetting to it brings `exp.js` back.
>
> **Task 4 — move forward with `--soft`**
>
> ```bash
> git reset -q --hard HEAD~1
> git reset --soft ORIG_HEAD
> git status -s
> # D  exp.js
> git reset -q --hard keep
> ```
>
> *Shows:* the branch moves forward to a commit that is not an ancestor of
> the tip; the staged deletion (`"D "`) appears because the index and the
> disk did not follow. The last line puts the repository back.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git revert`

```
NAME
  git revert <commit> — create a NEW commit that undoes <commit>'s changes

SYNTAX
  git revert <commit>              revert, opening an editor for the message
  git revert --no-edit <commit>    revert with the auto-generated message
  git revert --no-edit HEAD~2      revert an older commit; later ones stay
  git revert --no-edit HEAD~3..HEAD  revert the newest three, one undo each
  git revert -n HEAD~3..HEAD       stage the undo of all three; commit once

OPTIONS
  --no-edit       accept the generated message without opening an editor
  -n              (--no-commit) stage the undo but do not commit it yet
  (-m <parent> for merge commits, and --continue / --skip / --abort for a
   revert that stopped on a conflict, belong to Section 4 — see the note
   under the first picture)

WHY
  Once a commit has been shared (pushed, pulled by someone else), you
  cannot safely use reset or amend on it — that would rewrite history
  other people already have. git revert undoes the change while adding
  to history instead of rewriting it, which is safe regardless of who
  else has already seen the original commit. It works on any commit you
  name, not only the newest one.

PRECONDITION
  # Requires: the target commit must exist and be reachable
  # A range such as HEAD~3..HEAD means the commits AFTER HEAD~3, up to
  #   HEAD; HEAD~3 itself is not reverted
  # If later commits touched the same lines, the revert can stop on a
  #   conflict — conflicts are Section 4 (Demo 14)
  # Reverting a merge commit needs -m (merge commits: Demo 13)
  # If the target commit's change was already undone, the inverse diff is
  #   empty: git revert creates NO commit, prints "nothing to commit,
  #   working tree clean", and exits 1 — nothing is left in progress

SCENARIOS
  Real life: a bug-causing commit was pushed and your teammates have
  already pulled it. You cannot pretend it never happened. Like a bank
  issuing a reversing entry instead of erasing a transaction, you add a
  new "undo" commit on top.
  Undo the most recent commit, shared or not:
    git revert --no-edit HEAD
  Undo an older commit; the commits after it stay:
    git revert --no-edit HEAD~2
  Undo the newest three, one undo commit each:
    git revert --no-edit HEAD~3..HEAD
  Undo the newest three, but record them as a single commit:
    git revert -n HEAD~3..HEAD
    git commit -m "Revert c, d, e together"
  Undo an undo (the original change comes back):
    git revert --no-edit <the revert commit>

WHAT IT DOES
  For each commit you name, computes the inverse of that commit's diff
  and applies it on top of the current HEAD as a brand new commit. The
  original commit is untouched and stays exactly where it was in history
  — git log shows both the original commit and the new revert commit, in
  that order. Given a range, it does this once per commit, newest first,
  so every commit gets its own undo commit. With -n it applies the
  inverse changes to the index and working directory and stops, so
  several undos can be recorded as one commit. Reverting a revert commit
  brings the original change back; its message reads Reapply "...".
```

A picture of reverting the newest commit — the original commit stays, and the
undo is added on top:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ BEFORE    26fbb58 ◄── 89b5aa7 (buggy)                    main → 89b5aa7 │
│                                                                         │
│ git revert --no-edit HEAD                                               │
│                                                                         │
│ AFTER     26fbb58 ◄── 89b5aa7 (buggy) ◄── 7e73b28        main → 7e73b28 │
│                                           Revert "Add return value…"    │
│           ORIG_HEAD → a5f6ba1   unchanged: revert never writes it       │
│                                                                         │
│ 89b5aa7 is still in history; 7e73b28 adds the inverse change on top.    │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Where the rest of `git revert` lives.** Two parts of `git revert`
> depend on ideas this demo has not taught yet, so they are not run
> here. Reverting a *merge* commit needs `-m <parent>`: merge commits are
> introduced in Demo 13. A revert that touches lines changed by a later
> commit can stop on a *conflict*, resolved like any other conflict
> (Demo 14) and finished with `--continue`, `--skip` or `--abort` — the
> same three words you will meet for rebase in Demo 15 and cherry-pick in
> Demo 16.

**Which commits can you revert, and how do the undo commits join the
history?** A revert is not limited to the newest commit. It undoes the
commit you name by adding **one new commit on top**; the commits between
are left alone, and nothing is rewritten. Try it 7 runs each of these cases.

```
┌──────────────────────────────────────────────────────────────────────────┐
│ BEFORE    a ◄── b ◄── c ◄── d ◄── e                    main → e          │
│                                                                          │
│ git revert --no-edit HEAD~2         (HEAD~2 is "Add c")                  │
│                                                                          │
│ AFTER     a ◄── b ◄── c ◄── d ◄── e ◄── R(c)           main → R(c)       │
│           R(c) removes what c added; d and e are untouched               │
│                                                                          │
│ git revert --no-edit HEAD~3..HEAD  (from the same BEFORE)                │
│                                                                          │
│ AFTER     a ◄── b ◄── c ◄── d ◄── e ◄── R(e) ◄── R(d) ◄── R(c)           │
│                                                       main → R(c)        │
│           one undo commit each, newest first                             │
│ ORIG_HEAD is unchanged by both: revert never writes it                   │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** in a range the undo commits are made newest first (`e`, then
> `d`, then `c`), so `git log` lists `Revert "Add c"` on top. The range
> `HEAD~3..HEAD` means the three commits after `HEAD~3`; `HEAD~3` itself
> (`Add b`) is not included. Reverting a revert undoes the undo: the original
> change comes back and the message reads `Reapply "Add e"`.

| You want to… | Command | Result |
|---|---|---|
| Undo the newest commit | `git revert HEAD` | one new commit on top |
| Undo one older commit | `git revert <hash>` or `HEAD~2` | one new commit on top; the commits after it stay. If a later commit changed the same lines, the revert stops on a conflict (Demo 14) |
| Undo the newest three | `git revert HEAD~3..HEAD` | three new commits, newest undone first |
| Undo several, record one commit | `git revert -n HEAD~3..HEAD`, then `git commit` | all undone changes staged, one commit |
| Undo an undo | `git revert <the revert commit>` | a new commit, message `Reapply "…"` |
| Undo a merge commit | `git revert -m 1 <merge>` | needs `-m` (Demo 13) |

`git revert` does not write `ORIG_HEAD` (Part 1): it only adds commits on
top, so the tip from before the revert is still in the branch.

---

> **Try it 7 — `git revert`: the newest commit, an older one, a range, one commit, an undo of an undo** · about 9 minutes
>
> Nothing from the walkthrough is needed. Five commits each add one file.
> After every case `git reset -q --hard keep` puts the repository back on
> the starting commit (`keep` is a label on it: branches, Demo 10). `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit.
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo b > b.txt
> git add b.txt
> git commit -q -m "Add b"
> echo c > c.txt
> git add c.txt
> git commit -q -m "Add c"
> echo d > d.txt
> git add d.txt
> git commit -q -m "Add d"
> echo e > e.txt
> git add e.txt
> git commit -q -m "Add e"
> git branch keep
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add e
> # <h2> Add d
> # <h3> Add c
> # <h4> Add b
> # <h5> Add a
> # <h6> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ls
> # a.txt
> # b.txt
> # c.txt
> # d.txt
> # e.txt
> ```
>
> **Task 1 — the newest commit**
>
> ```bash
> git revert --no-edit HEAD > /dev/null
> git log --oneline | head -2
> # <h7> Revert "Add e"
> # <h1> Add e
> ls
> # a.txt
> # b.txt
> # c.txt
> # d.txt
> ```
>
> *Shows:* a new commit is added on top; the original stays one step below
> it in history.
>
> **Task 2 — an older commit**
>
> ```bash
> git reset -q --hard keep
> git revert --no-edit HEAD~2 > /dev/null
> git log --oneline | head -2
> # <h8> Revert "Add c"
> # <h1> Add e
> ls
> # a.txt
> # b.txt
> # d.txt
> # e.txt
> ```
>
> *Shows:* only `c.txt` is undone; `d` and `e` stay.
>
> **Task 3 — the newest three, one undo each**
>
> ```bash
> git reset -q --hard keep
> git revert --no-edit HEAD~3..HEAD > /dev/null
> git log --oneline | head -4
> # <h9> Revert "Add c"
> # <h10> Revert "Add d"
> # <h11> Revert "Add e"
> # <h1> Add e
> ls
> # a.txt
> # b.txt
> ```
>
> *Shows:* the range `HEAD~3..HEAD` is the three commits after `HEAD~3`,
> undone newest first, so `Revert "Add c"` ends on top.
>
> **Task 4 — the same three as one commit**
>
> ```bash
> git reset -q --hard keep
> git revert -n HEAD~3..HEAD
> git status -s
> # D  c.txt
> # D  d.txt
> # D  e.txt
> git commit -q -m "Revert c, d, e together"
> git log --oneline | head -2
> # <h12> Revert c, d, e together
> # <h1> Add e
> ```
>
> *Shows:* `-n` stages the undo and stops, so the three can be recorded as
> one commit.
>
> **Task 5 — undo the undo**
>
> ```bash
> git reset -q --hard keep
> git revert --no-edit HEAD > /dev/null
> git revert --no-edit HEAD > /dev/null
> git log --oneline | head -3
> # <h13> Reapply "Add e"
> # <h14> Revert "Add e"
> # <h1> Add e
> ls
> # a.txt
> # b.txt
> # c.txt
> # d.txt
> # e.txt
> ```
>
> *Shows:* reverting the revert brings the change back; the message reads
> `Reapply "Add e"`.
>
> **Task 6 — `revert` does not write `ORIG_HEAD`**
>
> ```bash
> git reset -q --hard HEAD~1
> cat .git/ORIG_HEAD
> # <h13>
> git revert --no-edit HEAD > /dev/null
> cat .git/ORIG_HEAD
> # <h13>
> ```
>
> *Shows:* both lines are the same hash: the `reset` wrote it, the `revert`
> left it alone.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git commit --amend`

```
NAME
  git commit --amend — replace the most recent commit with a new one

SYNTAX
  git commit --amend                    open editor to edit the message
  git commit --amend -m "new message"   replace message without an editor
  git commit --amend --no-edit          keep the message, add staged changes

OPTIONS
  -m "<message>"   the replacement message
  --no-edit        keep the existing message (use instead of -m, not with it)

WHY
  You just committed, and immediately noticed either a typo in the
  message or a forgotten file that should have been part of the same
  commit. --amend folds a correction into the previous commit instead of
  creating a separate "fix typo" commit that clutters history.

PRECONDITION
  # Only ever amends the SINGLE most recent commit (HEAD) — cannot
  #   amend anything further back directly
  # UNSAFE if the commit being amended has already been pushed/shared —
  #   amend produces a NEW commit hash; anyone who already has the old
  #   hash now has a diverged branch (shown below with a stand-in
  #   teammate branch; the real push rejection is Demo 17)
  # Any currently staged changes are folded into the amended commit
  # Works with NOTHING staged too — git commit --amend -m "new message"
  #   with no staged changes replaces only the message; the tree content
  #   is identical to the original commit, just wrapped in a new commit
  #   object with the new message
  # Without -m or --no-edit it opens your editor and waits for you

SCENARIOS
  Real life: you send a message and spot a typo a second later. Fixing
  it before anyone has read it is harmless; fixing it after they have
  replied creates two versions of the conversation.
  Fix a typo in the last commit's message, nothing else changed:
    git commit --amend -m "correct message"
  Add a forgotten file to the last commit, keep the same message:
    git add <forgotten-file>
    git commit --amend --no-edit

WHAT IT DOES
  Creates an entirely new commit object combining: the parent of the
  current HEAD, the current index content (including anything staged
  since the original commit), and either the same message or a new one.
  Moves the branch pointer to this new commit. The OLD commit object is
  not deleted — it becomes unreachable from any branch, and stays in the
  reflog as the entry just below "commit (amend)". Unlike reset, amend
  does NOT write .git/ORIG_HEAD.
```

A picture of amending: the old commit is not edited, it is left behind:

```
┌────────────────────────────────────────────────────────────────────────┐
│ BEFORE    7e73b28 ◄── c61188a "Add cofnig module…"      main → c61188a │
│                                                                        │
│ git add src/config.test.js                                             │
│ git commit --amend -m "Add config module for task limits"              │
│                                                                        │
│ AFTER     7e73b28 ◄── 228505e "Add config module…"      main → 228505e │
│                       new commit, new hash, both files                 │
│           ORIG_HEAD → a5f6ba1   unchanged: amend never writes it       │
│                                                                        │
│           c61188a is left behind: no branch points to it, but the      │
│           reflog still lists it as HEAD@{1}.                           │
└────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** an amend is a genuinely new commit: its hash differs from the
> old one, which is left behind with no branch pointing at it. The new
> commit keeps the old commit's author date. `ORIG_HEAD` is not written by an
> amend, so the way back to the pre-amend commit is the reflog: it is the
> entry just below `commit (amend)`.

> **Reading each branch.** `git log <branch>` lists only the history that
> branch can reach. Read the two lists side by side: below the first line
> they are identical, because both commits sit on `7e73b28`. Only the tip
> differs: `main` ends in the amended-again commit and `teammate` in the
> first amend. The graph above shows the same fact as a fork.

> **Reading the graph.** An amend does not add a commit on top of the old
> one: it builds a new commit from the old commit's **parent** (`7e73b28`)
> and moves only the branch you are on. So `1df3070` sits beside `228505e`,
> not above it, `main` moves to it, and `teammate` (just another label)
> stays on `228505e`. `git branch teammate` only added a label and created
> no commit; the amend is what made the history fork.

> **This is not "amend is broken" — it is amend doing exactly what it's
> documented to do.** `main` now points at `1df3070`, a different commit
> built on the same parent as `228505e`. The teammate's commit is no
> longer in `main`'s history, and neither tip contains the other: the
> branch has forked. On a real team that is the situation `git push`
> refuses (a non-fast-forward rejection); you reproduce that rejection
> with a real second clone in Demo 17 (the "golden rule" of rebasing in
> Demo 15 rests on the same fork).

```
┌────────────────────────────────────────────────────────────────────────┐
│ BEFORE    7e73b28 ◄── 228505e     main and teammate both → 228505e     │
│                                                                        │
│ git commit --amend -m "Add config module … (amended again)"            │
│                                                                        │
│ AFTER     7e73b28 ◄── 228505e     teammate → 228505e                   │
│               └──────◄ 1df3070     main     → 1df3070                  │
│                                   ORIG_HEAD → a5f6ba1 (unchanged)      │
│                                                                        │
│ Same parent, different last commit, and neither contains the other:    │
│ the branch has forked. A push can only ADD commits on top, so a remote │
│ that holds 228505e would refuse 1df3070 (non-fast-forward, Demo 17).   │
└────────────────────────────────────────────────────────────────────────┘
```

---

> **Try it 8 — `git commit --amend`: fix the message, add a forgotten file, and what it does to shared history** · about 9 minutes
>
> Nothing from the walkthrough is needed. A commit has a typo in its message
> and a forgotten file. `git branch teammate` stands in for a colleague who
> already has the commit (branches: Demo 10; here it only adds a label).
> `git reflog` is a black box here (Demo 09). `<h1>`, `<h2>` stand for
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
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo cfg > config.js
> git add config.js
> git commit -q -m "Add cofnig module"
> echo test > config.test.js
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add cofnig module
> # <h2> Add a
> # <h3> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — fix the message and fold in the forgotten file**
>
> ```bash
> git add config.test.js
> git commit -q --amend -m "Add config module"
> git reflog -2
> # <h4> HEAD@{0}: commit (amend): Add config module
> # <h1> HEAD@{1}: commit: Add cofnig module
> test -f .git/ORIG_HEAD && echo present || echo absent
> # absent
> ```
>
> *Shows:* the amend is a new commit with a new hash and contains both
> files; the old commit is the entry just below `commit (amend)` in the
> reflog. No `ORIG_HEAD` was written.
>
> **Task 2 — keep the message, add one more change**
>
> ```bash
> echo more >> config.js
> git add config.js
> git commit -q --amend --no-edit
> git log --oneline -2
> # <h5> Add config module
> # <h2> Add a
> ```
>
> *Shows:* `--no-edit` keeps the message and folds in what is staged.
>
> **Task 3 — amending a commit someone else has**
>
> ```bash
> git branch teammate
> git commit -q --amend -m "Add config module (amended again)"
> git log --oneline --graph --all --decorate
> # * <h6> (HEAD -> main) Add config module (amended again)
> # | * <h5> (teammate) Add config module
> # |/
> # * <h2> Add a
> # * <h3> Initial commit
> ```
>
> *Shows:* the amend builds a new commit on the old one's parent and moves
> only `main`: the branch has forked, and `teammate` still holds the old
> commit.
>
> **Task 4 — the old commit is only left behind**
>
> ```bash
> git log --oneline -2 teammate
> # <h5> Add config module
> # <h2> Add a
> git log --oneline -2 main
> # <h6> Add config module (amended again)
> # <h2> Add a
> ```
>
> *Shows:* below their tips the two lists are identical; only the last
> commit differs.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git rm` (plain)

> **Why this is here.** `git rm` deletes a tracked file and stages the
> deletion in one step, and its safety check and its undo (`git restore`)
> belong with the other undo tools. No other demo teaches the plain form:
> Demo 04 and Demo 06 use only `git rm --cached`.

```
NAME
  git rm — remove a file from the index AND the working directory

SYNTAX
  git rm <file>             remove from the index and delete from disk
  git rm --cached <file>    remove from the index only (Demo 04)
  git rm -f <file>          force removal even with local changes

OPTIONS
  --cached    keep the file on disk; only stop tracking it (Demo 04)
  -f          force: remove even if the file has unstaged or staged changes

WHY
  When a file should stop existing — not just stop being tracked — git rm
  deletes it from disk and stages the deletion in one step, so you do not
  delete in a file manager and then tell Git separately.

PRECONDITION
  # Requires: a TRACKED file — a path that is in the index. An untracked
  #   path fails with "fatal: pathspec '<file>' did not match any files"
  #   (exit 128), with or without --cached.
  # Refuses when the file holds work that Git has no other copy of; the
  #   table after this box shows which state gives which
  #   message.

SCENARIOS
  Real life: an old config file is obsolete. You want it gone from the
  project and the deletion recorded, in one step, instead of deleting it
  in a file manager and then telling Git separately.
  Delete a file and record the deletion for the next commit:
    git rm src/old.js

WHAT IT DOES
  Removes the file's entry from the index and deletes the file from the
  working directory. git status then shows a staged deletion ("D "). The
  file's content stays in earlier commits and in .git/objects/.

  vs git rm --cached: --cached leaves the file on disk; plain git rm
  deletes it. Plain git rm refuses when that would discard edits; --cached
  keeps the file, so it refuses less often.
```

*Starting state:* one tracked file, `README.md`, with one edit that is not committed. Each option is tried from that same state; Try it 9 runs all four cases.

| Command | `README.md` on disk | `git status -s` shows | The "wip edit" |
|---|---|---|---|
| `git rm README.md` (with the edit) | unchanged | `" M"`, so nothing happened | still there; Git refused |
| `git rm --cached README.md` | kept | `"D "` and `"??"` | kept, on disk |
| `git rm -f README.md` | deleted | `"D "` | destroyed; no copy exists |
| `git rm README.md` (clean file) | deleted | `"D "` | nothing to lose |

**What to do next.**

- **After `--cached`:** `git commit` records "stop tracking `README.md`".
  Add the file to `.gitignore` as well, or `git status` keeps listing it as
  untracked (Demo 04). To undo it and keep the edit: `git restore --staged
  README.md` (Demo 06).
- **After `-f`, or a plain `git rm` on a clean file:** `git commit`
  records the deletion. To undo it before committing: `git reset --hard`,
  which brings back the committed file; an edit that `-f` destroyed does
  not come back. `git reset --hard` also discards any other uncommitted
  work, so in a busy repository use `git restore --staged README.md`
  followed by `git restore README.md` (Demo 06) instead.

**When does `git rm` refuse?** The state of the file decides. (`-f`
removes it in every tracked case and discards whatever was not committed.)

| State of the tracked file | `git rm <file>` | `git rm --cached <file>` |
|---|---|---|
| Clean: same in `HEAD`, index and disk | removes it from index and disk | removes it from the index, keeps the file |
| Unstaged edit only (`" M"`) | refused: `has local modifications` | works; the edited file stays on disk |
| Staged edit only (`"M "`) | refused: `has changes staged in the index` | works |
| Staged edit, then a further unstaged edit (`"MM"`) | refused: `staged content different from both the file and the HEAD` (only `-f` is offered) | refused with the same message |
| Not tracked (`"??"`) | `fatal: pathspec '<file>' did not match any files` (exit 128) | same |

> **Observation:** the refusal is a safety check, not an error to work
> around. `--cached` is the gentle way out: the file and its edit stay on
> disk. `-f` is the destructive one: the edit is gone and nothing in Git
> can bring it back.

> **Common question:** Can `git rm` remove a file that Git is not
> tracking?
> No. `git rm` works on paths in the index. On a file Git has never
> been told about it fails with `fatal: pathspec '<file>' did not match
> any files` and exit status 128 — with or without `--cached`. To delete
> an untracked file use plain `rm`, or `git clean` for several at once
> (Demo 09).

---

> **Try it 9 — `git rm`: when it refuses, and how to keep the file** · about 8 minutes
>
> Nothing from the walkthrough is needed. `README.md` is tracked and has an
> edit that is not committed; the state of the file decides what `git rm`
> does. `<h1>`, `<h2>` stand for hashes (yours differ): the same label means
> the same commit.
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
> echo base > README.md
> git add README.md
> git commit -q -m "Add README"
> echo "wip edit" >> README.md
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add README
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — with an unstaged edit Git refuses**
>
> ```bash
> git rm README.md
> # error: the following file has local modifications:
> #     README.md
> # (use --cached to keep the file, or -f to force removal)
> git status -s
> #  M README.md
> ```
>
> *Shows:* Git changes nothing: the file has work that exists nowhere else.
>
> **Task 2 — `--cached` stops tracking and keeps the file**
>
> ```bash
> git rm --cached README.md
> # rm 'README.md'
> git status -s
> # D  README.md
> # ?? README.md
> cat README.md
> # base
> # wip edit
> ```
>
> *Shows:* the index no longer has the file (`"D "`), the file is still on
> disk (`"??"`) with its edit.
>
> **Task 3 — `-f` removes the file and the edit**
>
> ```bash
> git add README.md
> git rm -f README.md
> # rm 'README.md'
> git status -s
> # D  README.md
> ls   # prints nothing: the file is gone
> git reset -q --hard
> cat README.md
> # base
> ```
>
> *Shows:* the committed file comes back, but the edit does not: nothing in
> Git had a copy.
>
> **Task 4 — a clean file is removed without a fuss**
>
> ```bash
> git rm README.md
> # rm 'README.md'
> git status -s
> # D  README.md
> git reset -q --hard
> ls
> # README.md
> ```
>
> *Shows:* nothing to lose, so no refusal; `reset --hard` brings it back.
>
> **Task 5 — a staged edit is refused too**
>
> ```bash
> echo staged >> README.md
> git add README.md
> git rm README.md
> # error: the following file has changes staged in the index:
> #     README.md
> # (use --cached to keep the file, or -f to force removal)
> git status -s
> # M  README.md
> ```
>
> *Shows:* the refusal names the staged change; `--cached` or `-f` are the
> ways out.
>
> **Task 6 — an untracked file cannot be removed with `git rm`**
>
> ```bash
> git reset -q --hard
> echo scratch > scratch.txt
> git rm scratch.txt
> # fatal: pathspec 'scratch.txt' did not match any files
> echo "exit status: $?"
> # exit status: 128
> ```
>
> *Shows:* `git rm` works on paths in the index; use plain `rm` for a file
> Git has never seen.
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### `git revert`, `git reset` and `git commit --amend` — what each does to history, and which is safe on shared history

You have now met all three, so this is the place to compare them. They
look alike — each one fixes a mistake in recorded history — but they work
in different ways and are safe in different situations.

**A real-life picture.** You send an email with a mistake in it. *Amend* is
editing the message after sending: anyone who already opened the old text
now disagrees with you. *Reset* is deleting it from your own Sent folder:
your copy is gone, but your colleagues still have theirs. *Revert* is
sending a second email, "please ignore my last message": everyone ends up
with both emails, and nobody's copy has changed.

Now the same picture in Git. Alice and Bob both hold the history
`A ◄── B ◄── C`, and `C` has a bug:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Alice and Bob both hold  A ◄── B ◄── C  (C has a bug). Alice acts:      │
│                                                                         │
│                            Alice's history      Bob's history           │
│ git reset --hard B         A ◄── B              A ◄── B ◄── C           │
│                            Bob has a commit Alice's branch lacks        │
│                            ORIG_HEAD → C (reset writes it)              │
│ git commit --amend (C→C')  A ◄── B ◄── C'       A ◄── B ◄── C           │
│                            two different "C"s: the history has forked   │
│                            ORIG_HEAD unchanged (amend never writes it)  │
│ git revert C               A ◄── B ◄── C ◄── U  A ◄── B ◄── C           │
│                            Bob just adds U on top: nothing is rewritten │
│                            ORIG_HEAD unchanged (revert never writes it) │
│                                                                         │
│ (C' = the amended commit, U = the commit that undoes C)                 │
└─────────────────────────────────────────────────────────────────────────┘
```

**What is the same, what differs:**

| | `git commit --amend` | `git revert <commit>` | `git reset` |
|---|---|---|---|
| Which commit(s) | Only the newest | Any one you name | Drops everything after the target |
| What happens to history | Replaces the commit (new hash, the old one is left behind) | Adds a new commit that undoes it | Moves the branch back; later commits leave the branch |
| `git log` afterwards | One commit (the fixed one) | Two commits: the bad one and its undo | Fewer commits |
| Safe once shared | No | Yes | No |
| Writes `ORIG_HEAD` | No | No | Yes |
| Original still reachable | Through the reflog (`HEAD@{1}`) | Yes — it stays in the branch | Through the reflog and `ORIG_HEAD` |
| Typical use | Typo or forgotten file in the commit you just made | Undo a bad commit your team already has | Discard or redo commits that exist only locally |

- **Same:** all three correct a mistake in recorded history, and none
  deletes a commit object right away.
- **Differ:** how many commits they can reach, whether they rewrite
  history, and whether they are safe once someone else has the commit.

> **Common question:** `git commit --amend` and `git revert` both seem to
> fix a commit. Are they the same?
> They fix the same kind of mistake in opposite ways. `amend` replaces
> the newest commit, so the mistake disappears from history and the hash
> changes. `revert` keeps the mistake and adds a new commit that undoes
> it, for any commit you name. Use `amend` only before anyone else has
> the commit; once it is shared, use `revert`.

**Which one do I use?** Ask one question first — *has anyone else got this
commit?*

```
┌────────────────────────────────────────────────────────────────────────┐
│ Has anyone else got this commit?   (pushed, pulled, cloned)            │
│   │                                                                    │
│   ├── yes ──► git revert <commit>            adds an undo commit       │
│   │                                                                    │
│   └── no                                                               │
│        │                                                               │
│        ├── only the newest commit, a small fix? ──► git commit --amend │
│        │                                                               │
│        └── several commits, or throw them away?  ──► git reset         │
│               │                                                        │
│               ├── keep the work, re-commit it cleanly ──► --soft       │
│               ├── keep the files, re-choose what to stage ► --mixed    │
│               └── throw everything away ────────────────► --hard       │
└────────────────────────────────────────────────────────────────────────┘
```

*Starting state:* a repository whose newest commit, "Add bug", is the mistake, and a branch `teammate` standing in for a colleague who already has it. Try it 10 builds it and applies each method in turn.

> **Observation:** in Try it 10, read where `main` and `teammate` end up. After
> `amend` the two have **forked** — two different "Add bug" commits on
> the same parent. After `revert` the history is still **one straight
> line**: `teammate` is simply behind `main`, so it can catch up by
> adding one commit. After `reset`, `main` has gone **backwards** and
> `teammate` is ahead of it — the teammate holds a commit your branch no
> longer has. Only `revert` leaves a history the teammate can build on
> without reconciling anything.

> **Try it 10 — the same bad commit handled with `amend`, `revert` and `reset`** · about 8 minutes
>
> Nothing from the walkthrough is needed. The newest commit, "Add bug", is
> the mistake. `git branch teammate` stands in for a colleague who already
> has it (branches: Demo 10). After each method `git reset -q --hard
> teammate` puts the repository back. `<h1>`, `<h2>` stand for hashes (yours
> differ): the same label means the same commit.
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
> echo v1 > app.txt
> git add app.txt
> git commit -q -m "Add app"
> echo v2 >> app.txt
> git commit -q -a -m "Add feature"
> echo bug >> app.txt
> git commit -q -a -m "Add bug"
> git branch teammate
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add bug
> # <h2> Add feature
> # <h3> Add app
> # <h4> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git log --oneline --graph --all --decorate
> # * <h1> (HEAD -> main, teammate) Add bug
> # * <h2> Add feature
> # * <h3> Add app
> # * <h4> Initial commit
> ```
>
> **Task 1 — amend: replace the newest commit**
>
> ```bash
> git commit -q --amend -m "Add bug (reworded)"
> git log --oneline --graph --all --decorate
> # * <h5> (HEAD -> main) Add bug (reworded)
> # | * <h1> (teammate) Add bug
> # |/
> # * <h2> Add feature
> # * <h3> Add app
> # * <h4> Initial commit
> ```
>
> *Shows:* a new commit beside the old one; `teammate` still has the old
> commit, so the history has forked.
>
> **Task 2 — revert: add an undo on top**
>
> ```bash
> git reset -q --hard teammate
> git revert --no-edit HEAD > /dev/null
> git log --oneline --graph --all --decorate
> # * <h6> (HEAD -> main) Revert "Add bug"
> # * <h1> (teammate) Add bug
> # * <h2> Add feature
> # * <h3> Add app
> # * <h4> Initial commit
> ```
>
> *Shows:* the old commit stays in history and the undo is added after it;
> `teammate` is simply behind.
>
> **Task 3 — reset: move the branch back**
>
> ```bash
> git reset -q --hard teammate
> git reset --hard HEAD~1
> # HEAD is now at <h2> Add feature
> git log --oneline --graph --all --decorate
> # * <h1> (teammate) Add bug
> # * <h2> (HEAD -> main) Add feature
> # * <h3> Add app
> # * <h4> Initial commit
> ```
>
> *Shows:* `main` moves back; `teammate` still points at the commit that
> `main` dropped, so the two now disagree about history.
>
> ---
> *End of Try it 10. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Undoing Real Mistakes in `taskflow-undo`

This walkthrough builds a fresh history in a new isolated repo and
deliberately makes the kinds of mistakes each command exists to fix. Every
step that creates a commit starts with two `export` lines that pin the
clock; if you close your terminal and resume later, run them again before
continuing so your hashes keep matching.

> **Map** — which picture and which Try it in Part 2 belong to which step.

| Step | Command | Picture or explanation |
|---|---|---|
| 2 | `git restore` | Part 1 box, first row (full coverage: Demo 06) |
| 3 | `git reset --soft HEAD~2` | `reset --soft` picture; Try it 4 |
| 4 | `git reset`, `git reset --mixed HEAD~1` | `reset --mixed` picture and table; Try it 5 |
| 5 | `git reset --hard HEAD` | the `reset --hard` table; Try it 6 |
| 6 | `git reset --hard HEAD~1` | the `reset --hard` pictures, the forward-move box and the two status boxes; Try it 6 |
| 7 | `git revert --no-edit HEAD` | `git revert` picture; Try it 7 |
| 8 | `git commit --amend` | the first `git commit --amend` picture; Try it 8 |
| 9 | amend again (shared history) | the second `git commit --amend` picture (the fork); Try it 8 |
| all | which command, which risk | comparison picture and the route at the end of Part 2; Try it 10 |


### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/08-undoing-changes/src
mkdir taskflow-undo
cd taskflow-undo
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

# Pin the clock so every hash in this demo is identical on every machine.
# Repeat these two lines whenever you open a new terminal.
export GIT_AUTHOR_DATE="2024-02-01T09:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T09:00:00+0000"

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
  list() {
    return this.tasks;
  }
}

module.exports = TaskManager;
EOF

git add -A
git commit -m "Initial project structure

Add README and core TaskManager implementation."

cat >> src/tasks.js << 'EOF'

TaskManager.prototype.done = function(id) {
  const task = this.tasks.find(t => t.id === id);
  if (task) task.done = true;
};
EOF
git add -A
git commit -m "Add done() method to TaskManager"

cat > src/storage.js << 'EOF'
const fs = require('fs');
const FILE = '.tasks.json';

function load() {
  if (!fs.existsSync(FILE)) return [];
  return JSON.parse(fs.readFileSync(FILE, 'utf8'));
}

function save(tasks) {
  fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
}

module.exports = { load, save };
EOF
git add -A
git commit -m "Add file-based storage layer"

git log --oneline
```

> **Black-box command:** `git init` creates an empty repository. It is
> used here only to get one; the command is taught in Demo 02.

**Expected:** `git init` prints `Initialized empty Git repository in
…/taskflow-undo/.git/`. The three commits print `[main (root-commit)
acb062c] Initial project structure` (2 files changed, 15 insertions),
`[main e020789] Add done() method to TaskManager` (1 file, 5 insertions),
and `[main c56875b] Add file-based storage layer` (1 file, 13 insertions,
one `create mode` line). Because both dates are pinned, those hashes are
identical on every machine. `git log --oneline` lists `c56875b Add
file-based storage layer`, `e020789 Add done() method to TaskManager`, and
`acb062c Initial project structure`.

### Step 2 — Recap: `git restore` in the new toolkit

You already know this from Demo 06 — here it simply sits alongside the new
commands you're about to use, as the "working directory only" end of the
same spectrum `reset` occupies with more force.

```bash
echo "// temp debug line" >> src/tasks.js
git status -s

git restore src/tasks.js
git status -s
```

**Expected:** the first `git status -s` prints `" M" src/tasks.js`. After
`git restore`, the second prints nothing — the tree is clean. See Demo 06
for the full mechanics.

### Step 3 — Squash two "wip" commits with `git reset --soft`

```bash
export GIT_AUTHOR_DATE="2024-02-01T10:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T10:00:00+0000"

cat > src/priority.js << 'EOF'
function assignPriority(task, level) {
  task.priority = level;
  return task;
}

module.exports = { assignPriority };
EOF
git add -A
git commit -m "wip: add priority stuff"

cat > src/priority.js << 'EOF'
function assignPriority(task, level) {
  const VALID = ['low', 'medium', 'high'];
  if (!VALID.includes(level)) throw new Error('invalid priority level');
  task.priority = level;
  return task;
}

module.exports = { assignPriority };
EOF
git add -A
git commit -m "wip: validate priority level"

git log --oneline

# Squash both into one clean commit
git reset --soft HEAD~2
git log --oneline
git status -s
git diff --cached --stat

git commit -m "Add priority levels with validation

Tasks can be assigned low/medium/high priority.
Invalid levels throw an error rather than silently accepting bad data."

git log --oneline
```

**Expected:** the two wip commits print `[main 856e961] wip: add priority
stuff` (6 insertions, `create mode`) and `[main 368ce2e] wip: validate
priority level` (2 insertions). The first `git log --oneline` lists five
commits with `368ce2e` on top. After `git reset --soft HEAD~2` (no
output), the log is back to three commits ending `c56875b Add file-based
storage layer`; `git status -s` prints `"A " src/priority.js` and `git diff
--cached --stat` prints `src/priority.js | 8 ++++++++` and `1 file
changed, 8 insertions(+)` — both wip commits' combined content, staged as
one change. The final commit prints `[main c54c700] Add priority levels
with validation`, and the last log has four commits with `c54c700` on top.

### Step 4 — Unstage and reconsider with `git reset` and `--mixed`

```bash
export GIT_AUTHOR_DATE="2024-02-01T11:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T11:00:00+0000"

cat > src/tags.js << 'EOF'
function addTag(task, tag) {
  task.tags = task.tags || [];
  task.tags.push(tag);
}
EOF
git add -A
git status -s

# Bare git reset: unstage everything, HEAD does not move
git reset
git status -s

# Stage it again and commit
git add -A
git commit -m "Add task tagging support"

# Second-guessing: undo the commit but keep the file on disk
git reset --mixed HEAD~1
git log --oneline -1
git status -s
cat src/tags.js

# Time passes. Decide it was fine after all and recommit as-is.
export GIT_AUTHOR_DATE="2024-02-01T11:30:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T11:30:00+0000"
git add -A
git commit -m "Add task tagging support"
git log --oneline -3
```

**Expected:** after `git add -A`, `git status -s` prints `"A " src/tags.js`.
Bare `git reset` prints nothing; the next `git status -s` prints `"??" src/
tags.js` — HEAD did not move, only the index changed. The commit prints
`[main ccc0c69] Add task tagging support` (4 insertions, `create mode`).
After `git reset --mixed HEAD~1`, `git log --oneline -1` prints `c54c700
Add priority levels with validation`, `git status -s` prints `"??" src/
tags.js` (untracked, because the undone commit was the one that added it),
and `cat` prints the file's four lines — intact on disk. The recommit
prints `[main 26fbb58] Add task tagging support`: the same tree and
message as `ccc0c69`, but a later timestamp, so a new hash. The last log
lists `26fbb58`, `c54c700`, and `c56875b`.

### Step 5 — Discard an abandoned experiment with `git reset --hard`

```bash
cat >> src/tasks.js << 'EOF'

// experimental: broken sorting attempt, abandon entirely
TaskManager.prototype.sortByBroken = function() {
  return this.tasks.sort((a, b) => undefined);
};
EOF
echo "scratch notes" > scratch.txt
git status -s

# Always look at what you are about to throw away
git diff

git reset --hard HEAD
git status -s
ls

rm scratch.txt
```

**Expected:** `git status -s` prints `" M" src/tasks.js` and `"??" scratch.txt`.
`git diff` shows one hunk, `@@ -16,3 +16,8 @@ TaskManager.prototype.done =
function(id) {`, adding five lines (a blank line, the comment, and the
three lines of `sortByBroken`). `git reset --hard HEAD` prints `HEAD is now
at 26fbb58 Add task tagging support`. The next `git status -s` prints only
`"??" scratch.txt` — the edit to the tracked file is gone but the untracked
file survived — and `ls` lists `README.md`, `scratch.txt`, and `src`.

> **WARNING:** this step discarded uncommitted edits permanently from
> Git's perspective — there is no reflog entry for content that was never
> staged or committed. Always run `git diff` first, same as with plain
> `git restore` (Demo 06).

### Step 6 — Discard an entire bad commit with `git reset --hard HEAD~1`

```bash
export GIT_AUTHOR_DATE="2024-02-01T12:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T12:00:00+0000"

cat > src/experimental-feature.js << 'EOF'
module.exports = function totallyBroken() { throw new Error('nope'); };
EOF
git add -A
git commit -m "wip: broken experimental feature"
git log --oneline -2

git reset --hard HEAD~1
git log --oneline -2
ls src

# The commit is gone from the branch, but not from Git
git reflog -4
cat .git/ORIG_HEAD
git cat-file -t ORIG_HEAD
```

> **Black-box command:** `git reflog` lists where HEAD has pointed over
> time, including positions no branch points to any more. It is taught in
> Demo 09; here it only helps you find a hash.

**Expected:** the commit prints `[main a5f6ba1] wip: broken experimental
feature` (1 insertion, `create mode`), and the first `git log --oneline -2`
lists it above `26fbb58`. `git reset --hard HEAD~1` prints `HEAD is now at
26fbb58 Add task tagging support`; the next log shows `26fbb58` above
`c54c700`. `ls src` lists `priority.js`, `storage.js`, `tags.js`, and
`tasks.js` — `experimental-feature.js` is gone from disk, not just
unstaged. `git reflog -4` lists four entries: `26fbb58 HEAD@{0}: reset:
moving to HEAD~1`, `a5f6ba1 HEAD@{1}: commit: wip: broken experimental
feature`, `26fbb58 HEAD@{2}: reset: moving to HEAD`, and `26fbb58 HEAD@{3}:
commit: Add task tagging support`. `cat .git/ORIG_HEAD` prints
`a5f6ba118da54766858feb4827a09219bbcbefa6` — the discarded commit — and
`git cat-file -t ORIG_HEAD` prints `commit`: the object still exists.

> **Aside (optional):** to prove the discarded commit is still usable, run
> `git reset --soft ORIG_HEAD` and then `git reset --hard 26fbb58` — see
> the forward-move case under `git reset --hard` (Try it 6).

> **Checkpoint:** you have now used all three `reset` modes for real
> mistakes. The rest of this Part covers `revert`, `amend`, and the
> shared-history danger — you can stop here and pick up the walkthrough
> fresh (re-run the two `export` lines first); nothing so far depends on
> what comes next.

### Step 7 — Undo a shared bug the safe way with `git revert`

```bash
export GIT_AUTHOR_DATE="2024-02-01T13:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T13:00:00+0000"

cat > src/storage.js << 'EOF'
const fs = require('fs');
const FILE = '.tasks.json';

function load() {
  if (!fs.existsSync(FILE)) return [];
  return JSON.parse(fs.readFileSync(FILE, 'utf8'));
}

function save(tasks) {
  // BUG: overwrites with empty array if tasks is undefined
  fs.writeFileSync(FILE, JSON.stringify(tasks || [], null, 2));
  return true;
}

module.exports = { load, save };
EOF
git add -A
git commit -m "Add return value to save()"

# Imagine this commit has been pushed. Undo it safely:
git revert --no-edit HEAD
git log --oneline -3
cat src/storage.js
```

**Expected:** the buggy commit prints `[main 89b5aa7] Add return value to
save()` (1 file changed, 3 insertions(+), 1 deletion(-)). The revert
prints `[main 7e73b28] Revert "Add return value to save()"`, a `Date:` line
of `Thu Feb 1 13:00:00 2024 +0000` (present because the clock is pinned),
and `1 file changed, 1 insertion(+), 3 deletions(-)`. `git log --oneline
-3` lists `7e73b28 Revert "Add return value to save()"`, `89b5aa7 Add
return value to save()` — still there, nothing rewritten — and `26fbb58`.
`cat src/storage.js` shows `save()` back in its original form: no `BUG`
comment, no `return true`.

### Step 8 — Fix a typo and a forgotten file with `git commit --amend`

```bash
export GIT_AUTHOR_DATE="2024-02-01T15:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T15:00:00+0000"

cat > src/config.js << 'EOF'
module.exports = { maxTasks: 100 };
EOF
git add src/config.js
git commit -m "Add cofnig module for task limits"

cat > src/config.test.js << 'EOF'
// placeholder test file for config module
EOF
git status -s

git add src/config.test.js
git commit --amend -m "Add config module for task limits"
git log --oneline -1

# The old commit is in the reflog; ORIG_HEAD was not touched by the amend
git reflog -3
cat .git/ORIG_HEAD
```

**Expected:** the first commit prints `[main c61188a] Add cofnig module for
task limits` (1 insertion, `create mode`). `git status -s` prints `??
src/config.test.js`. The amend prints `[main 228505e] Add config module for
task limits`, ` Date: Thu Feb 1 15:00:00 2024 +0000` (the original author
date), `2 files changed, 2 insertions(+)`, and two `create mode` lines.
`git log --oneline -1` prints `228505e Add config module for task limits`.
`git reflog -3` lists `228505e HEAD@{0}: commit (amend): …`, `c61188a
HEAD@{1}: commit: Add cofnig module for task limits`, and `7e73b28
HEAD@{2}: revert: Revert "Add return value to save()"`. `cat
.git/ORIG_HEAD` still prints `a5f6ba118da54766858feb4827a09219bbcbefa6` —
the commit from Step 6's reset — because the amend did not touch it.

### Step 9 — See why amending shared history forks it

```bash
export GIT_AUTHOR_DATE="2024-02-01T16:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-01T16:00:00+0000"

# A teammate "already has" the amended commit: a branch stands in for them
git branch teammate
git log --oneline --graph --all --decorate

# You amend the commit again
git commit --amend -m "Add config module for task limits (amended again)"
git log --oneline --graph --all --decorate
git branch -v

# Each branch on its own:
git log --oneline -3 main
git log --oneline -3 teammate
```

> **Black-box command:** `git branch <name>` creates a branch pointer at
> the current commit without switching to it. It is used here only to
> mark a commit a teammate pretends to hold; the command is taught in
> Demo 10.

**Expected:** `git branch teammate` prints nothing. The first graph is one
straight line of eight commits, with `(HEAD -> main, teammate)` after
`228505e Add config module for task limits` at the top. The second amend
prints `[main 1df3070] Add config module for task limits (amended
again)`, ` Date: Thu Feb 1 15:00:00 2024 +0000` (the author date is kept),
`2 files changed, 2 insertions(+)`, and two `create mode` lines. The
second graph has forked: `1df3070 (HEAD -> main)` and `228505e
(teammate)` are two tips that share the parent `7e73b28 Revert "Add
return value to save()"`. `git branch -v` lists `* main     1df3070 Add
config module for task limits (amended again)` and `  teammate 228505e
Add config module for task limits`. `git log --oneline -3 main` lists `1df3070 Add config module for task
limits (amended again)`, `7e73b28 Revert "Add return value to save()"` and
`89b5aa7 Add return value to save()`; `git log --oneline -3 teammate`
lists the same two older commits under `228505e Add config module for task
limits`. Amending created a commit the "teammate" does not have, on the
same parent as the one they do.

> **Do not amend a commit you have already shared.** If a collaborator (or
> your own pushed remote) already has the previous hash, amending creates
> a diverged history. The real push rejection that follows is Demo 17.

### Step 10 — Verify the final state

```bash
git status
git log --oneline
ls src

unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
```

**Expected:** `git status` prints `On branch main` and `nothing to commit,
working tree clean`. `git log --oneline` lists eight commits, newest
first: `1df3070 Add config module for task limits (amended again)`,
`7e73b28 Revert "Add return value to save()"`, `89b5aa7 Add return value
to save()`, `26fbb58 Add task tagging support`, `c54c700 Add priority
levels with validation`, `c56875b Add file-based storage layer`, `e020789
Add done() method to TaskManager`, and `acb062c Initial project
structure`. `ls src` lists `config.js`, `config.test.js`, `priority.js`,
`storage.js`, `tags.js`, and `tasks.js` — `experimental-feature.js` never
survived Step 6. The `teammate` branch still exists, pointing at
`228505e`.

> **Running state** — after each step of this walkthrough.

| Step | `main` afterwards | status printed in the step | `ORIG_HEAD` afterwards |
|---|---|---|---|
| 1 | `c56875b` | — | none yet |
| 2 | `c56875b` | `" M" src/tasks.js`, then nothing | none yet |
| 3 | `c54c700` | `"A " src/priority.js` | `368ce2e…` |
| 4 | `26fbb58` | `"A " src/tags.js`, `"??" src/tags.js`, `"??" src/tags.js` | `c54c700…` after the bare `reset`, then `ccc0c69…` after `--mixed HEAD~1` |
| 5 | `26fbb58` | `" M" src/tasks.js` + `"??" scratch.txt`, then `"??" scratch.txt` | `26fbb58…`: each reset overwrites it |
| 6 | `26fbb58` (passed through `a5f6ba1`) | — | `a5f6ba1…` |
| 7 | `7e73b28` | — | unchanged: `revert` never writes it |
| 8 | `228505e` | `"??" src/config.test.js` | `a5f6ba1…`: `amend` never writes it |
| 9 | `1df3070`; `teammate` at `228505e` | — | unchanged |
| 10 | `1df3070` | clean (`git status`) | unchanged |


---

## Part 4 — Decision Guide: Which Command Do You Actually Need?

| Symptom / Goal | Command | Why this one |
|---|---|---|
| Discard uncommitted edits to one file, keep everything else | `git restore <file>` | Touches working directory only (Demo 06) |
| Unstage a file, keep its edits on disk | `git restore --staged <file>` | Touches index only (Demo 06) |
| Unstage everything in the repository, from whichever directory you are in | `git reset` (no arguments) | Repository-wide; `git restore --staged .` covers only the current directory (use `:/` for all). Equivalent to `--mixed HEAD` — no branch pointer movement at all |
| Combine several unpushed "wip" commits into one clean commit | `git reset --soft HEAD~N` | Moves HEAD, keeps everything staged for one clean recommit |
| Undo a commit but re-decide what to stage from its changes | `git reset --mixed HEAD~N` | Moves HEAD, unstages, working dir untouched |
| Throw away an entire unpushed commit and its content completely | `git reset --hard HEAD~N` | Moves HEAD, resets index AND working dir — destructive |
| You just ran the wrong `git reset` | `git reset --hard ORIG_HEAD` | `ORIG_HEAD` holds where the branch was before the reset; the next reset, merge, rebase, pull or stash push replaces it |
| Undo a commit that has already been pushed/shared | `git revert <commit>` | Adds a new commit; never rewrites shared history |
| Fix a typo or add a forgotten file to the commit you JUST made, and it hasn't been shared yet | `git commit --amend` | Replaces only the most recent commit; unsafe once shared |
| Delete a tracked file and stage the deletion | `git rm <file>` | Removes from index and disk; refuses if it would lose edits. For an untracked file use plain `rm` |
| You discarded a commit with `reset --hard` or `amend` and need it back | `git reflog`, then `git reset --hard <hash>` | The reflog lists the old position; `ORIG_HEAD` helps for a reset until it is overwritten (full recovery workflow: Demo 27) |

**The one-line filter:** *"Has this been shared with anyone else?"* If
yes → `revert` only. If no → `reset` or `amend` are both safe, and the
choice between them is about scope (one commit vs. several) rather than
safety. The side-by-side comparison and the flow diagram are at the end
of Part 2.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# INSPECT BEFORE ACTING (always run this first)
# ─────────────────────────────────────────────────────
git status                    # what's staged, unstaged, untracked
git log --oneline -5          # recent history at a glance
git log --oneline --graph --all --decorate   # every branch tip, as a graph
git diff                      # unstaged: what reset --hard discards
git diff --cached             # staged: what --soft/--mixed unstage

# ─────────────────────────────────────────────────────
# RESET — three depths
# ─────────────────────────────────────────────────────
git reset --soft HEAD~N       # back N commits; keep everything staged
git reset --mixed HEAD~N      # back N commits; unstage, keep files
git reset HEAD~N              # same as --mixed (the default)
git reset                     # unstage everything; HEAD does not move at all
git reset --hard HEAD~N       # back N commits; discard EVERYTHING
git reset --hard HEAD         # discard uncommitted changes; HEAD stays
git reset --hard ORIG_HEAD    # undo the reset you just ran

# ─────────────────────────────────────────────────────
# REVERT — safe for shared history
# ─────────────────────────────────────────────────────
git revert <commit>           # undo a commit via a new commit (opens editor)
git revert --no-edit <commit> # same, with the auto-generated message

# ─────────────────────────────────────────────────────
# AMEND — only before sharing
# ─────────────────────────────────────────────────────
git commit --amend -m "message"   # replace last commit's message
git commit --amend --no-edit      # keep message, fold in newly staged changes

# ─────────────────────────────────────────────────────
# RECOVERY SAFETY NET
# ─────────────────────────────────────────────────────
git reflog                    # where HEAD has pointed over time
cat .git/ORIG_HEAD            # where the branch was before the last reset
git cat-file -t ORIG_HEAD     # confirm the object still exists ("commit")

# ─────────────────────────────────────────────────────
# UNSTAGING SCOPE
# ─────────────────────────────────────────────────────
git restore --staged <path>   # unstage one path
git restore --staged .        # unstage the current directory and below
git restore --staged :/       # unstage the whole repository

# ─────────────────────────────────────────────────────
# REMOVING A FILE ENTIRELY (contrast with Demo 04's --cached)
# ─────────────────────────────────────────────────────
git rm <file>                 # tracked files only; index AND disk
git rm --cached <file>        # index only; file stays (Demo 04)
```

---

## What You Learned

- ✅ Told the three `reset` modes apart by watching the same commits end up
  staged (`--soft`), unstaged (`--mixed`), or gone from disk (`--hard`),
  and used the bare `git reset` to unstage without moving HEAD
- ✅ Squashed two wip commits into one clean commit, and saw that an
  untracked file survives `git reset --hard`
- ✅ Found a discarded commit again through the reflog and `ORIG_HEAD`,
  learned which commands write `ORIG_HEAD`, and saw that an amend leaves
  only the reflog trail
- ✅ Undid a shared commit with `git revert` and saw the original commit
  stay in history with the undo on top
- ✅ Replaced a commit with `git commit --amend`, then watched history
  fork when a stand-in teammate already held the commit
- ✅ Compared `revert`, `reset` and `amend` on the same bad commit and
  read where each leaves `main` and `teammate`
- ✅ Matched each undo scenario to the one command that fixes it, using
  "has this been shared?" as the deciding question

---

## Key Takeaways

1. **The three `reset` modes are a strict hierarchy: `--soft` ⊂ `--mixed` ⊂ `--hard`.** Each mode does everything the one before it does, plus one more thing. `--soft` moves only the branch pointer. `--mixed` (the default) also resets the index. `--hard` also overwrites the working directory. Knowing this hierarchy means you never have to memorize three unrelated behaviors — just where each one stops.

2. **`git revert` is the only undo command safe on already-shared history.** It adds a new commit instead of moving the branch pointer backward, so nobody who already has the original commit is surprised by a rewritten history. `reset` and `amend` both change what a branch pointer resolves to for existing commits — Try it 10 shows it with a stand-in teammate branch: after an amend the two tips forked (two commits on one parent, neither containing the other), after a reset the teammate was ahead of `main`, and after a revert the history stayed one straight line.

3. **`git commit --amend` creates a brand new commit object — it does not edit the old one in place.** In practice the hash always changes (the message, tree, or timestamp differ). The previous commit becomes unreachable from any branch but is not immediately deleted, exactly like a commit discarded by `reset` — both are recoverable via `git reflog`.

4. **`reset --hard` only overwrites tracked files — untracked files are never touched.** This is a common source of false confidence: assuming `reset --hard` "cleans everything" when it actually leaves stray untracked files behind (cleaning those specifically is `git clean`, covered in Demo 09).

5. **Uncommitted, unstaged working directory changes have no reflog safety net.** `git reflog` and `ORIG_HEAD` recover commits — objects Git already wrote to `.git/objects/`. Edits that were never staged or committed were never written as objects in the first place, so `reset --hard` and `restore` (Demo 06) both discard them with no Git-side recovery path, ever. (An edit you had staged first is the exception: staging wrote a blob, and `git fsck --lost-found` can list it until `gc` prunes it, Demo 03.)

6. **`git checkout` was split into `git switch` and `git restore` because it did unrelated things under one name.** It switched branches, detached HEAD, and discarded file edits, so an argument read as a filename instead of a branch could silently throw work away. The old command still works exactly as before; each new command does one job.

7. **The decision between `reset`, `revert`, and `amend` is a single question: has this been shared?** If yes, `revert` is the only safe option. If no, the choice is about scope and intent (fix the last commit only → `amend`; rewind several commits → `reset`), not about safety — both are equally safe on purely local, unshared history.

8. **The reflog, not `ORIG_HEAD`, is the general safety net.** `ORIG_HEAD` is a one-slot bookmark: `git reset` writes it before it moves, but `git commit --amend` does not, so after an amend the old commit is only in the reflog (`HEAD@{1}`, under the `commit (amend)` entry). Commits the reflog still references are not pruned by `git gc`, and unreachable entries are kept 30 days by default; the two-week `gc.pruneExpire` covers objects nothing references (`git gc` and both settings: Demo 03).

9. **`ORIG_HEAD` is written by more than `reset`.** On Git 2.56.1: `reset` (all three modes, even a bare `git reset`), `merge` (even a fast-forward), `rebase`, `pull` and `stash push` write it; `commit --amend`, `revert`, `switch` and `cherry-pick` do not. It holds one value, so the next writer replaces the old one. `git reset --hard ORIG_HEAD` undoes the last reset; undoing a merge or rebase this way is Demo 27.

10. **`git reset` and `git restore --staged` both unstage, but their scope differs.** A bare `git reset` unstages everything in the repository from any directory; `git restore --staged .` unstages only the current directory and below (`:/` means the whole repository); both accept a single path. `git reset` also works in a repository with no commits, where `restore --staged` fails with `fatal: could not resolve HEAD`, and given a commit it moves the branch pointer, which `git restore` never does.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git init` | Initialize a new empty repository (taught in Demo 02) |
| `git status -s` | Short status: index column, working tree column, filename |
| `git diff` / `git diff --cached` | Unstaged changes / staged changes — look before you discard |
| `git reset --soft HEAD~N` | Move HEAD back; keep everything staged for one clean recommit |
| `git reset --mixed HEAD~N` / `git reset HEAD~N` | Move HEAD back; unstage; working dir untouched |
| `git reset` (no args) | Unstage everything in the repository; HEAD does not move |
| `git reset <path>` | Unstage one path |
| `git reset --hard HEAD` | Discard all uncommitted changes to tracked files |
| `git reset --hard HEAD~N` | Move HEAD back; discard index AND working dir changes — destructive |
| `git reset --soft ORIG_HEAD` | Move forward again to where the last reset started from |
| `git reset --hard ORIG_HEAD` | Put the branch, index and files back to where they were before the last reset |
| `git reset -q --hard <branch>` | Quietly move the current branch, index and files to another branch's tip |
| `git revert --no-edit <commit>` | Undo a commit via a new commit — safe on shared history |
| `git commit --amend -m "msg"` | Replace the most recent commit's message — unsafe once shared |
| `git commit --amend --no-edit` | Keep the message, fold newly staged changes into the last commit |
| `git rm <file>` | Remove a tracked file from index AND disk; refuses if it would lose edits |
| `git rm --cached <file>` | Remove from the index only; keep the file on disk (Demo 04) |
| `git restore <file>` / `git restore --staged <file>` | Discard working dir edits / unstage (Demo 06) |
| `git restore --staged .` / `git restore --staged :/` | Unstage the current directory and below / the whole repository |
| `git reflog` | List where HEAD has pointed (black box here; Demo 09) |
| `cat .git/ORIG_HEAD` | Commit the branch pointed to before the last `reset` (or merge, rebase, pull, stash push) |
| `git cat-file -t <rev>` | Print an object's type — confirms a discarded commit still exists |
| `git log --oneline -N` | Last N commits, one line each |
| `git log --oneline --graph --all --decorate` | Every branch tip as a graph, with labels (Demo 07) |
| `git branch <name>` | Create a branch pointer at the current commit, without switching (black box here; Demo 10) |
| `git branch -v` | List branches with their tip commit and subject |
| `git commit -a -m "msg"` | Stage already-tracked modified files and commit (Demo 05) |
| `git rev-parse HEAD` | Print the full hash HEAD points to (Demo 05) |
| `git update-ref refs/heads/main <hash>` | Move a branch pointer directly — what `reset` does underneath (Demo 05) |
| `git switch <branch>` | Switch branches; the job `git checkout <branch>` still does (black box here; Demo 10) |
| `git cherry-pick <hash>` | Copy one commit onto the current branch — an alternative recovery from the reflog (black box here) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git rset` / similar typo returns "is not a git command" | Command name misspelled | Git suggests the closest match ("The most similar command is reset") — read the hint before retyping from scratch |
| `git reset --hard` deleted more than expected | `--hard` discards ALL uncommitted tracked changes, not just the one file you meant to fix | Use `git restore --staged <file>` or `git restore <file>` for single-file scope instead |
| `git push` is rejected as "non-fast-forward" after `git commit --amend` | The commit being amended was already pushed or pulled elsewhere, so your branch and theirs have forked (Step 9 shows the fork locally) | Don't amend shared commits; if already done, coordinate with collaborators before force-pushing (Demos 17–18) |
| `git revert` prints "nothing to commit, working tree clean" and creates no commit | The change being reverted was already undone by an earlier revert or edit — the inverse diff is empty | Not an error — check `git log` to confirm the content is already in the desired state |
| `git revert` stops with `CONFLICT` and `git status` says "You are currently reverting commit …" | A later commit touched the same lines as the commit you are reverting | `git revert --abort` returns to the state before the revert; resolving the conflict instead is Section 4 (conflicts: Demo 14) |
| `git rm <file>` fails: "the following file has local modifications" | The file has unstaged edits, and plain `git rm` will not discard them silently | Commit or `git restore` the edits first, or use `--cached` to keep the file, or `-f` to force |
| `git rm <file>` fails: `fatal: pathspec '<file>' did not match any files` | The file is untracked — `git rm` only works on files in the index | Delete it with plain `rm`, or `git add` it first if you meant to track it |
| `git commit --amend` opens an editor and waits | No `-m` and no `--no-edit` was given | Edit and save the message, or re-run with `-m "message"` / `--no-edit` |
| `cat .git/ORIG_HEAD` shows an old commit after an amend | `git commit --amend` does not write `ORIG_HEAD`; `reset`, `merge`, `rebase`, `pull` and `stash push` do | `git reflog` — the pre-amend commit is the entry below `commit (amend)` |
| Reset went too far and lost a commit you needed | Wrong `HEAD~N` count, or `--hard` used when `--soft`/`--mixed` was meant | Right away: `git reset --hard ORIG_HEAD`. Later: `git reflog` to find the commit's hash, then `git reset --hard <hash>` (full recovery: Demo 27) |
| `git restore --staged .` left some files staged | `.` covers only the current directory and below | Run it from the repository root, or use `git restore --staged :/` |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/08-undoing-changes/src/break-fix
cd ~/git-mastery-labs/08-undoing-changes/src/break-fix
export GIT_AUTHOR_DATE="2024-02-02T09:00:00+0000" \
       GIT_COMMITTER_DATE="2024-02-02T09:00:00+0000"
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "line1" > app.js
echo "line1" > utils.js
git add -A
git commit -m "Initial commit"
echo "line2" >> app.js
git add -A
git commit -m "Add line2"

# A teammate who already has both commits (a branch stands in for them;
# git branch <name> is taught in Demo 10)
git branch teammate
```

Now run each broken command, diagnose the error or unexpected output from
the output alone, and fix it. No looking anything up. Run the five
commands in order, in the same terminal (the hashes in the answers assume
the two `export` lines from the setup are still in effect).

```bash
# Command 1 — undo the last commit
git rset --hard HEAD~1

# Command 2 — unstage app.js, keeping the unrelated edit to utils.js
echo "unrelated WIP edit, not ready to commit" >> utils.js
echo "line3 staged edit" >> app.js
git add app.js
git reset --hard

# Command 3 — reword a commit your teammate already has
git commit --amend -m "changed message on an already-shared commit"
git log --oneline --graph --all --decorate

# Command 4 — undo the most recent commit, then undo the same change again
git revert --no-edit HEAD
git revert --no-edit HEAD~1

# Command 5 — delete a scratch file Git has never seen
echo "scratch" > scratch.txt
git rm scratch.txt
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — `git rset --hard HEAD~1` (typo'd command name)**

Git returns:
```
git: 'rset' is not a git command. See 'git --help'.

The most similar command is
	reset
```

Git suggests the correct command by edit-distance and exits 1. This is not
a Git behavior bug — it's a typo. Fix: `git reset --hard HEAD~1`.

---

**Error 2 — `git reset --hard` used to unstage one file (wrong tool, destroys unrelated work)**

This does not error — and that's the danger. The goal was to unstage
`app.js` only. Before the reset, `git status -s` shows `"M " app.js` (staged)
and `" M" utils.js` (unstaged). `git reset --hard` resets the ENTIRE working
directory and index to match HEAD, so it also wipes `utils.js`'s unrelated
WIP edit. Afterward `git status -s` prints nothing, `cat utils.js`
shows only `line1`, and `cat app.js` shows only `line1` and `line2` — both
the staged and the unstaged edit are silently gone, with no error and no
warning.

The goal ("unstage app.js only") required `git restore --staged app.js`
(Demo 06) — scoped to one file and only the index. On fresh
edits it turns `"M " app.js` into `" M" app.js` and leaves the unrelated
`" M" utils.js` untouched.

Fix: `git restore --staged app.js` — and always run `git diff` before any
`--hard` operation to see everything it's about to discard.

---

**Error 3 — amending a commit someone else already has (silent fork)**

Not a bug — and no error at all. The amend succeeds, and the graph shows
what it did:
```
[main b8d40fe] changed message on an already-shared commit
 Date: Fri Feb 2 09:00:00 2024 +0000
 1 file changed, 1 insertion(+)
* b8d40fe (HEAD -> main) changed message on an already-shared commit
| * 78dd3c1 (teammate) Add line2
|/
* 92457e7 Initial commit
```

The amend built a new commit (`b8d40fe`) on the same parent as the one the
teammate holds (`78dd3c1`), so the two branches have forked: neither
contains the other. With a real remote, the next `git push` would be
rejected as non-fast-forward (Demo 17), and forcing it would overwrite the
commit your teammate has (Demo 18).

Fix: don't amend a commit someone else has — add a follow-up commit, or
`git revert` it. To undo this particular amend, `git reset --hard teammate`
puts `main` back on the teammate's commit.

---

**Error 4 — reverting an already-reverted change (silent no-op)**

The first `git revert --no-edit HEAD` succeeds: `1 file changed, 1
deletion(-)`. The second, `git revert --no-edit HEAD~1`, does not error
with a message about the revert itself — it creates no commit and prints:
```
On branch main
nothing to commit, working tree clean
```
with exit code 1. `HEAD~1` is the commit whose change the first revert
already undid; the inverse diff `git revert` would apply is empty, so
there is nothing to commit. No revert is left in progress
(`git status` shows a clean tree, and there is nothing to `--abort`).

This is not a bug to "fix" — it's confirmation the state you wanted
already exists. Check with `git log --oneline` and `git diff` between the
relevant commits before assuming a revert needs to be retried.

---

**Error 5 — `git rm` on an untracked file**

Git returns:
```
fatal: pathspec 'scratch.txt' did not match any files
```
with exit status 128. `git rm` works only on paths in the index, and
`scratch.txt` has never been staged — adding `--cached` fails the same
way.

Fix: `rm scratch.txt` — or `git add scratch.txt` first if you meant to
track it.

</details>

---

## Interview Prep

**Q1. A junior developer asks: "What's the actual difference between `git reset --hard` and `git revert`? They both undo a commit, right?"**
They both can remove a commit's changes from the current state, but they work in opposite directions. `git reset --hard` moves the branch pointer backward and makes the commit disappear from `git log` on that branch — it rewrites what history *is*. `git revert` leaves the original commit exactly where it was and adds a new commit on top that contains the inverse changes — it adds to history rather than rewriting it. The practical rule: `reset` is fine on commits that exist only locally and have never been shared; `revert` is the only safe option once a commit has been pushed or pulled by anyone else, because it never changes a hash anyone already has.

**Q2. Someone ran `git reset --hard HEAD~3` and immediately realized they needed one of those commits back. Walk through the recovery.**
Nothing is destroyed by `reset --hard` right away: the commits are still in `.git/objects/`, and the reflog still lists them. Commits the reflog references are not removed by `git gc`, and by default reflog entries for commits no longer on any branch are kept 30 days. The recovery path is `git reflog`, which records every point HEAD has pointed to, including right before the reset. Run `git reflog`, find the entry showing the commit hash from just before the reset (labeled something like `HEAD@{1}: commit: <message>`), then `git reset --hard <that-hash>` to return to it — a reset to a commit you reset away from works, because the target need not be an ancestor — or `git cherry-pick <that-hash>` if only that one commit's changes are needed rather than the whole state. `.git/ORIG_HEAD` also holds the pre-reset commit directly, as a shortcut (it is written by `reset`, and by `merge`, `rebase`, `pull` and `stash push` — not by `amend`). This only works for content that was actually committed — edits `reset --hard` discarded that were never staged were never written as Git objects and have no such recovery path (an edit you had staged first left a blob that `git fsck --lost-found` can still list until `gc` prunes it).

**Q3. When would you choose `git reset --soft` over just making a new commit on top of the mess?**
When several small, exploratory commits build toward one coherent change and you want the final history to read as one clean commit rather than a trail of "wip", "fix typo in wip", "actually fix it now". `reset --soft HEAD~N` moves the branch pointer back N commits while leaving everything already staged, so the combined diff of all those commits becomes one ready-to-commit change — you write one clean message and commit once. The alternative — leaving all the wip commits in place — works, but leaves permanent noise in a shared history that every future reader of `git log` has to wade through.

**Q4. What actually happens, mechanically, when you run `git commit --amend`? Is the old commit "edited"?**
No — nothing is edited in place; Git creates an entirely new commit object. That new commit has the same parent as the original, but combines the current index content (including anything newly staged) with either the same message or a new one, and gets its own new hash because a commit's hash is derived from its content. The branch pointer moves to point at this new commit. The old commit object still physically exists in `.git/objects/` — it's simply no longer reachable from any branch or tag — and appears in the reflog just below the `commit (amend)` entry, so it survives until the reflog entry expires. Amend does not write `ORIG_HEAD`, so the reflog is the place to look.

**Q5. A teammate asks: "I need to fix my last commit — should I amend, revert, or reset?" How do you answer?**
Start with one question: has anyone else got that commit? If yes — pushed, pulled, or cloned — only `git revert` is safe, because it adds an undo commit and rewrites nothing. `amend` and `reset` both change what a branch points to, which leaves everyone who has the old commit out of step: in this demo's comparison the amended `main` forked away from the stand-in `teammate` branch, and after a reset `main` fell behind it. If nobody else has it, choose by scope: `commit --amend` fixes only the newest commit (a typo, a forgotten file); `reset --soft` or `--mixed` rewinds several commits and keeps or re-stages the work; `reset --hard` throws the work away. Afterward, `git log --oneline --graph --all --decorate` shows what you actually did, and `ORIG_HEAD` (after a reset) or the reflog (after an amend) can bring the old commit back.

---

## What's Next

**Next: Demo 09 — Stashing, Cleaning & The Reflog.**
You can now undo work you have committed; Demo 09 is about work you have
not. It covers `git stash` — push, pop, list, drop, apply, and branch — for
shelving work in progress, and `git clean -fd` for removing untracked files
and directories, the job `git reset --hard` deliberately leaves alone. It
then turns to `git reflog` as a general safety net, built on what this demo
introduced, and to recovering commits and branches that a `reset --hard` or
a deleted branch seemed to lose entirely.

Demo 09 is the last demo in Section 2. Section 3 starts with Demo 10,
where branches become the subject.

---

## References

| Topic | Resource |
|---|---|
| git-reset documentation | https://git-scm.com/docs/git-reset |
| git-revert documentation | https://git-scm.com/docs/git-revert |
| git-commit documentation | https://git-scm.com/docs/git-commit |
| git-restore documentation | https://git-scm.com/docs/git-restore |
| git-rm documentation | https://git-scm.com/docs/git-rm |
| git-reflog documentation | https://git-scm.com/docs/git-reflog |
| `ORIG_HEAD` and revision syntax (`HEAD~N`, `@{N}`) | https://git-scm.com/docs/gitrevisions |
| Pro Git — Undoing Things | https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things |
| Pro Git — Reset Demystified | https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified |

---

## Appendix — Anki Cards

**08-undoing-changes-anki.csv:**

```
#deck:git-mastery-labs::Section 2 - Core Daily Workflow::08-undoing-changes
#separator:Comma
#columns:Front,Back,Tags
"You made 3 'wip' commits building the same feature and want them as one clean commit before anyone sees the history. Which command, and what happens to your changes?","git reset --soft HEAD~3. The branch pointer moves back 3 commits; the index is completely untouched, so the combined content of all 3 commits is now staged and ready for one clean git commit. Nothing is lost or needs re-editing.","demo08 reset reset-soft squash"
"What is the difference between git reset --mixed and git reset --hard?","Both move the branch pointer and reset the index to match the target commit. --mixed (the default) stops there — the working directory is left completely untouched, so any files that differed are left as unstaged modifications. --hard additionally overwrites the working directory to match the target commit exactly — this is destructive and the only reset mode that touches files on disk.","demo08 reset reset-mixed reset-hard difference"
"Why is git revert safe to use on a commit that has already been pushed, while git reset --hard is not?","git revert creates a NEW commit containing the inverse of the target commit's changes — the original commit and its hash are untouched, so anyone who already has that commit sees no rewritten history. git reset --hard moves the branch pointer backward, meaning the branch no longer points to a commit that others may have already fetched — this creates a diverged history the next time anyone tries to push or pull.","demo08 revert reset shared-history safety"
"You run git commit --amend --no-edit after staging a forgotten file. Does this edit the original commit in place?","No. git commit --amend creates a brand new commit object combining the original commit's parent with the current index content, producing a new hash. The branch pointer moves to this new commit. The old commit object still exists in .git/objects/ but becomes unreachable from any branch — recoverable via git reflog (it is the entry just below 'commit (amend)'), same idea as a commit discarded by reset.","demo08 amend commit-object hash"
"You already pushed a commit, then ran git commit --amend on it, then tried to push again. What happens and why?","The push is rejected as non-fast-forward. Amending created a new commit with a different hash built on the same parent as the original — the remote's branch still points to the old commit. Neither branch is a simple ancestor of the other anymore; they diverged. Force-pushing would overwrite the original commit for anyone else who already has it. You see the same fork locally in Step 9; the real push rejection is Demo 17.","demo08 amend push non-fast-forward diverged"
"git reset --hard HEAD~1 removed a commit. What Git mechanism can recover it, and what are the limits of that recovery?","git reflog records every position HEAD has pointed to, including the commit immediately before the reset — find its hash there (or in .git/ORIG_HEAD, which reset writes) and run git reset --hard <hash>, or cherry-pick it if only that commit's changes are needed. Limits: this only recovers committed content, since the reflog tracks ref movements, not discarded working directory edits. Commits the reflog still references are not pruned by git gc, and entries for unreachable commits are kept 30 days by default; the two-week gc.pruneExpire covers objects nothing references (git gc and both settings: Demo 03).","demo08 reset reflog orig-head recovery"
"Why was git checkout split into git switch and git restore in Git 2.23?","git checkout historically did three unrelated things depending on its arguments: switch branches, detach HEAD at a specific commit, and discard working directory changes to a file. This made mistakes easy — an argument that is not a branch is treated as a file, so a mistyped branch name matching a filename silently discards that file's edits ('Updated 1 path from the index') instead of erroring. git switch now handles branch switching; git restore now handles discarding file changes. git checkout itself still works exactly as before — it was not removed, just given more specific alternatives.","demo08 checkout switch restore old-new-split"
"git reset --hard was used to unstage a single staged file, but it also silently discarded an unrelated unstaged edit in a different tracked file. Why did this happen, and what should have been used instead?","git reset --hard resets the ENTIRE index and working directory to match HEAD — it has no concept of 'just this file.' Any tracked file with uncommitted changes, staged or not, is reset, regardless of whether it was the intended target. The correct scoped tool for unstaging one file without touching anything else is git restore --staged <file> (Demo 06), which only touches the index for that specific file.","demo08 reset-hard restore-staged wrong-tool scope"
"What is the one-question test for choosing between git reset/amend and git revert?","Has this commit already been shared with anyone else (pushed, pulled, fetched)? If yes, only git revert is safe — it adds a new commit without rewriting anything already-shared. If no, both git reset and git commit --amend are safe, and the choice between them is about scope and intent rather than safety.","demo08 decision-guide revert reset amend shared-history"
"You run git reset --hard HEAD~1 in a directory that also has an untracked file. What happens to the untracked file?","Nothing — git reset --hard only overwrites files Git is already tracking; untracked files are left completely alone, on disk, unchanged. This is a common false assumption: reset --hard does not 'clean' a directory of stray untracked files. Removing untracked files specifically is git clean -fd (Demo 09), a separate command.","demo08 reset-hard untracked scope"
"What does a bare git reset (no arguments) do?","It means --mixed HEAD: the target is the current HEAD, so the branch pointer does not move anywhere and only the index is reset to match it. In practice it unstages everything currently staged, and the working directory is left untouched (a newly staged file goes back to untracked).","demo08 reset reset-mixed unstage no-args"
"You run git rm <file> on a file that has unstaged local modifications. What happens?","Git refuses: 'error: the following file has local modifications' (or '... has changes staged in the index' if the staged version differs from HEAD) and suggests --cached to keep the file or -f to force removal. Plain git rm removes a file from the index AND the disk, so it will not silently throw away edits.","demo08 rm rm-cached safety"
"Does git commit --amend update .git/ORIG_HEAD? Where do you find the commit HEAD pointed to before the amend?","No — git reset writes ORIG_HEAD, git commit --amend does not, so ORIG_HEAD still holds whatever the last reset left there. After an amend the previous commit is in the reflog: git reflog lists it as HEAD@{1}, directly below the 'commit (amend)' entry at HEAD@{0}.","demo08 amend orig-head reflog"
"You run git revert on a commit whose change was already undone by an earlier revert. What happens?","No commit is created. The inverse diff is empty, so Git prints 'On branch main / nothing to commit, working tree clean' and exits with status 1. Nothing is left in progress, so there is nothing to abort. It is confirmation that the state you wanted already exists.","demo08 revert no-op break-fix"
"You ran git reset --hard HEAD~3 by mistake a minute ago. What one command puts the branch, index and files back, and what makes it possible?","git reset --hard ORIG_HEAD. Before every reset Git writes the commit the branch was on into .git/ORIG_HEAD, a one-slot bookmark. The next command that writes it replaces the old value, so use it right away; for older positions use the reflog.","demo08 orig-head reset undo"
"Which commands write .git/ORIG_HEAD, and which do not?","git reset (all modes, even a bare git reset), git merge (even a fast-forward), git rebase, git pull and git stash push write it. git commit --amend, git revert, git switch and git cherry-pick do not. It holds one value, so the next writer replaces the old one.","demo08 orig-head writers"
"You are inside src/ and run git restore --staged . but files in other directories are still staged. Why, and what unstages the whole repository?","'.' means the current directory and below, so only src/ was unstaged. From anywhere, git restore --staged :/ unstages the whole repository, and a bare git reset does the same. A bare git restore --staged with no path fails with 'fatal: you must specify path(s) to restore'.","demo08 restore-staged reset scope"
"After git reset --hard HEAD~1 and then git reset --soft ORIG_HEAD, git status -s shows ""D "" src/experimental-feature.js. Why a staged delete when you only moved the branch?","git status compares the index with HEAD. --soft moved HEAD forward to a commit that contains the file but left the index and working directory without it. HEAD has the file and the index does not, so the left column reports a staged deletion. The right column is blank because the working directory and the index agree.","demo08 reset-soft orig-head status staged-delete"
"git rm notes.txt fails with 'fatal: pathspec ... did not match any files'. What is wrong?","notes.txt is untracked. git rm only works on paths in the index, with or without --cached, and exits with status 128 otherwise. Delete an untracked file with plain rm (or git clean, Demo 09); git add it first if you meant to track it.","demo08 rm untracked break-fix"
"git commit --amend and git revert both seem to fix a commit. What is the difference and when do you use each?","amend replaces the newest commit (new hash, the mistake leaves the history), so use it only before anyone else has the commit. revert keeps the mistake and adds a new commit that undoes any commit you name, so it is safe on shared history. In the comparison, amend forked main from the teammate branch, reset left main behind it, and revert kept one straight line.","demo08 amend revert comparison shared-history"
"Is ORIG_HEAD a ref like a branch or HEAD? Does it have a reflog?","It is a pseudo-ref: one file directly under .git/ holding one hash, usable wherever a commit is expected (git reset --hard ORIG_HEAD). It is not under .git/refs/, git show-ref does not list it, and it has no reflog (.git/logs has only HEAD and refs/). It is a single slot: the next write replaces it, even git reset --hard ORIG_HEAD itself, which leaves the commit you just left in it. ","demo08 orig_head pseudo-ref reflog"
"Which commands write ORIG_HEAD, and which do not?","Written by reset (all modes), merge, rebase, pull and stash push. Not written by commit --amend, revert, switch or cherry-pick. Git's manual describes it as created by commands that move HEAD in a drastic way. After a revert the undone commit is still in the branch (HEAD~1); after an amend the old commit is HEAD@{1} in the reflog.","demo08 orig_head writers revert amend"
"How do you revert an older commit, and how do you revert the newest three in one go?","git revert <hash> (or HEAD~2) adds one undo commit on top; the commits after it stay. git revert HEAD~3..HEAD adds three undo commits, newest undone first; git revert -n HEAD~3..HEAD stages all three undos so you can commit once. Reverting a revert gives a commit titled Reapply.","demo08 revert range older no-commit"
"git rset --hard HEAD~1 prints 'is not a git command'. What does Git suggest, and did anything change?","Git suggests the closest command ('The most similar command is reset') and exits with status 1. Nothing was changed. Fix the typo: git reset --hard HEAD~1.","demo08 reset break-fix typo"
```

---

## Appendix — Quiz

**08-undoing-changes-quiz.md:**

````markdown
# Quiz — Demo 08: Undoing Changes: Every Scenario

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 09.

---

**Q1.** You run `git reset` with no arguments at all (no target commit).
What does this do?

- A) Nothing — a target commit is required
- B) Discards all uncommitted changes, staged and unstaged
- C) Unstages everything currently staged; HEAD does not move
- D) Moves HEAD back one commit and discards its changes

<details>
<summary>Answer</summary>

**C** — Bare `git reset` is equivalent to `--mixed HEAD` — the target is
HEAD itself, so the branch pointer doesn't move anywhere. Only the index
is reset to match HEAD, which in practice means: whatever was staged
becomes unstaged. The working directory is untouched.

</details>

---

**Q2.** You run plain `git rm <file>` (no `--cached`) on a tracked file that
has unstaged local modifications. What happens?

- A) Git refuses: "error: the following file has local modifications" — `--cached` or `-f` is required to force it
- B) It succeeds silently, discarding the unstaged changes
- C) It removes the file from the index only, keeping it on disk
- D) It automatically stashes the local modifications first

<details>
<summary>Answer</summary>

**A** — Plain `git rm` protects against silently discarding uncommitted
work: if the file has local modifications not yet staged, it refuses
outright rather than deleting them along with the file. `--cached`
(index only, keeps the file) or `-f` (force full deletion) are required
to proceed.

</details>

---

**Q3.** What does `git reset <commit>` actually do to the branch pointer,
mechanically?

- A) It creates a new branch and switches to it
- B) It deletes all commits after `<commit>` from `.git/objects/`
- C) It only works if `<commit>` is an earlier commit on the current branch
- D) It moves the current branch's ref to point at `<commit>` — any commit, the same mechanism as `git update-ref` — and nothing is deleted from `.git/objects/`

<details>
<summary>Answer</summary>

**D** — `git reset` moves the current branch's ref file to point at a
different commit — the exact mechanism you used directly with
`git update-ref` in Demo 05. The target can be any commit, including one
you just reset away from (`git reset --soft ORIG_HEAD` moves forward
again). Nothing is deleted from `.git/objects/`; commits "removed" from
the branch's history just become unreachable.

</details>

---

**Q4.** After `git commit --amend`, where do you find the commit HEAD
pointed to just before the amend?

- A) In `.git/ORIG_HEAD`, which every history-rewriting command updates
- B) In the reflog — `git reflog` lists it as `HEAD@{1}`, below the `commit (amend)` entry; `ORIG_HEAD` is not updated by an amend
- C) In `.git/refs/heads/backup`
- D) Nowhere — amend discards the old commit immediately

<details>
<summary>Answer</summary>

**B** — `git reset` writes `.git/ORIG_HEAD`, but `git commit --amend`
does not: after an amend it still holds whatever the last reset left
there. The pre-amend commit is still in `.git/objects/` and is listed in
the reflog just below the `commit (amend)` entry.

</details>

---

**Q5.** You run `git revert` on a commit whose change was already undone
by an earlier revert. What happens?

- A) Git creates an empty commit anyway, as a record
- B) Git refuses with an error and requires `--force`
- C) It leaves a revert in progress that you must `--abort`
- D) No commit is created — the inverse diff is empty; Git prints "nothing to commit, working tree clean" and exits 1

<details>
<summary>Answer</summary>

**D** — If the content the revert would restore is already the current
state, the computed inverse diff has nothing to apply, so no new commit
is created and nothing is left in progress. This isn't an error to fix —
it's confirmation that the desired state already exists.

</details>

---

**Q6.** Can `git commit --amend` be used to fix only a commit's message,
with nothing newly staged?

- A) Yes — `git commit --amend -m "new message"` replaces just the message; the tree stays identical to the original commit, but the commit gets a new hash
- B) No — `--amend` always requires staged changes to fold in
- C) No — message-only changes require `git commit --reword`
- D) Yes, but only if `--no-edit` is also passed

<details>
<summary>Answer</summary>

**A** — `--amend` works with or without staged changes. With nothing
newly staged, it produces a new commit object with the exact same tree
as before (same files, same content) but a new message and a new hash.
`--no-edit` keeps the old message, so it is the opposite of what a
message fix needs. `--reword` is not a Git flag — it is a verb in
`git rebase -i`'s todo list.

</details>

---

**Q7.** After `git reset --soft HEAD~2`, why does `git status` show the
combined changes of both undone commits as staged, even though nothing
was explicitly re-added?

- A) `git reset --soft` runs `git add -A` internally
- B) Git recreates the index from the commit messages
- C) The index's content never changed — only what it's compared against (the new, earlier HEAD) changed, so the difference now shows up as staged
- D) `--soft` triggers an automatic recommit

<details>
<summary>Answer</summary>

**C** — `--soft` never touches the index at all. What changes is HEAD —
it moves back to an earlier commit. Since `git status` compares the
(unchanged) index against the (now earlier) HEAD, the difference between
them — which is exactly the combined content of the commits you moved
past — appears as staged changes, without any `git add` having run.

</details>

---

**Q8.** You run `git reset --hard HEAD~1` in a directory that also
contains an untracked file, `notes.txt`. What happens to `notes.txt`?

- A) It is deleted, because `--hard` cleans the working directory
- B) Nothing — `--hard` overwrites only tracked files; untracked files stay (`git clean` removes them, Demo 09)
- C) It is staged automatically
- D) Git refuses to run until you delete it

<details>
<summary>Answer</summary>

**B** — `git reset --hard` rewrites the files Git already tracks so they
match the target commit. An untracked file is not in the index or in any
commit, so reset has nothing to compare it against and leaves it alone.
Removing untracked files is `git clean`, a separate command.

</details>

---

**Q9.** Which command is safe to use on a commit that has already been
pushed to a shared branch, and why?

- A) `git reset --hard HEAD~1` — collaborators re-fetch automatically
- B) `git commit --amend` — it edits the commit in place, so the hash is unchanged
- C) `git reset --soft HEAD~1` — it never touches the working directory
- D) `git revert` — it adds a new commit that undoes the change and rewrites nothing others already have

<details>
<summary>Answer</summary>

**D** — `git revert` adds to history instead of rewriting it, so nobody
who already has the original commit ends up with a diverged branch.
`reset` and `amend` both change what the branch points to for an existing
commit; in Step 9 the amended `main` forked away from the `teammate`
branch.

</details>

---

**Q10.** What does `git commit --amend` do to the commit being amended?

- A) Creates a brand new commit object (new hash) with the same parent; the old commit becomes unreachable from the branch but stays in the reflog
- B) Edits the commit object in place, keeping its hash
- C) Deletes the old commit from `.git/objects/` immediately
- D) Creates a second commit on top that contains the correction

<details>
<summary>Answer</summary>

**A** — Commits are immutable: their hash is derived from their content.
Amend builds a new commit from the parent, the current index, and the new
or kept message, and moves the branch to it. The old object stays in
`.git/objects/` and in the reflog until the reflog entry expires.

</details>

---

**Q11.** You edit a tracked file, never stage or commit the edit, and then
run `git reset --hard HEAD`. Can Git recover the edit?

- A) Yes — `git reflog` shows the discarded edit
- B) Yes — `.git/ORIG_HEAD` points to it
- C) No — an edit that was never staged or committed was never written as a Git object, so no reflog entry or `ORIG_HEAD` can bring it back
- D) Yes, for two weeks, until `git gc` runs

<details>
<summary>Answer</summary>

**C** — The reflog and `ORIG_HEAD` recover commits, which are objects Git
already wrote. An unstaged edit exists only in the working directory, so
`reset --hard` (like `git restore`) overwrites it with no Git-side way
back.

</details>

---

**Q12.** Why was `git checkout` split into `git switch` and `git restore`
in Git 2.23?

- A) `git checkout` was removed, and these two replace it
- B) `git checkout` did unrelated jobs under one name — switching branches and discarding file edits — so a mistyped argument could do the wrong one; each new command does one job, and `checkout` still works
- C) `git checkout` was too slow on large repositories
- D) The new commands add features `git checkout` cannot have, such as stashing

<details>
<summary>Answer</summary>

**B** — An argument that is not a branch name is read as a file, so a
mistyped branch that matches a filename silently discards that file's
edits ("Updated 1 path from the index"). The split gives each job its own
command; the old command was not removed.

</details>

---

**Q13.** A commit exists only on your laptop — nobody else has ever seen
it — and you want it gone from history entirely. Which command is
appropriate, and what is the deciding question?

- A) `git reset --hard HEAD~1` — safe because the commit has not been shared; if it had been, `git revert` would be the safe choice
- B) `git revert HEAD` — it is the only command that ever removes a commit
- C) `git commit --amend` — it deletes the previous commit
- D) None — commits can never be removed from a branch

<details>
<summary>Answer</summary>

**A** — The deciding question is "has this been shared?" On purely local
history `reset` is safe. Once a commit is shared, only `revert` avoids
rewriting history others already have. `revert` does not remove a commit
at all — it adds one — and `amend` replaces the latest commit rather than
deleting it.

</details>

---

**Q14.** Which of these commands writes `.git/ORIG_HEAD`?

- A) `git commit --amend`
- B) `git revert`
- C) `git merge` — even when it only fast-forwards
- D) `git switch`

<details>
<summary>Answer</summary>

**C** — On Git 2.56.1: `reset`, `merge` (including a
fast-forward), `rebase`, `pull` and `stash push` write `ORIG_HEAD`;
`commit --amend`, `revert`, `switch` and `cherry-pick` do not. After an
amend the old commit is only in the reflog.

</details>

---

**Q15.** You are in the subdirectory `src/` and run
`git restore --staged .`. What gets unstaged?

- A) Everything in the repository
- B) Nothing — a commit must be named
- C) Only the files you edited most recently
- D) Only `src/` and below — `git restore --staged :/` or a bare `git reset` covers the whole repository

<details>
<summary>Answer</summary>

**D** — `.` means the current directory and everything under it. A bare
`git reset` unstages the whole repository from any directory, and
`git restore --staged :/` does the same. A bare `git restore --staged`
with no path fails with `fatal: you must specify path(s) to restore`.

</details>

---

**Q16.** `git rm notes.txt` fails with `fatal: pathspec 'notes.txt' did not
match any files`. What is the most likely cause?

- A) The file has unstaged edits and needs `-f`
- B) `notes.txt` is untracked — `git rm` only works on paths in the index
- C) `git rm` can only delete files that are staged
- D) The file is too large for `git rm`

<details>
<summary>Answer</summary>

**B** — `git rm` removes paths from the index, so a file Git has never
tracked is not a valid target (with or without `--cached`). A tracked
file with unstaged edits fails with a different message — "the following
file has local modifications". Delete an untracked file with plain `rm`.

</details>

---

**Q17.** A teammate already has your newest commit, and you spot a typo in
its message. What is the safest choice?

- A) Leave it or add a follow-up commit; amending would fork your branch from your teammate's copy
- B) `git commit --amend` — it only changes the message, so nothing else is affected
- C) `git reset --hard HEAD~1`, then commit again
- D) `git reset --soft HEAD~1`, then commit again

<details>
<summary>Answer</summary>

**A** — An amend (or any reset) gives the commit a new hash, so your
branch and your teammate's copy no longer share it: in the comparison the
amended `main` forked away from `teammate`. A message typo is rarely
worth that; if the content were wrong, `git revert` would be the safe
tool.

</details>

---

**Q18.** Your branch has five commits, "Add a" to "Add e". You run
`git reset --soft HEAD~3` and then realise it was a mistake. Which command
puts `main`, the index and the files back exactly as they were?

- A) `git revert HEAD`
- B) `git reset --hard ORIG_HEAD`
- C) `git commit --amend`
- D) `git reflog` — it restores the commits itself

<details>
<summary>Answer</summary>

**B** — `reset` saved the old tip in `ORIG_HEAD` before moving. The three
commits were never changed or deleted, so moving `main` back to `ORIG_HEAD`
makes them reachable again; `--hard` also resets the index and the files.
`ORIG_HEAD` now holds the commit you left, so the same command would undo
that move too. `git reflog` only lists positions; it restores nothing.

</details>

---

**Q19.** You want to undo the third-newest commit ("Add c") and keep the
two commits made after it. What does `git revert HEAD~2` do?

- A) Deletes "Add c" from the history
- B) Adds one new commit on top that removes what "Add c" added; the other commits stay
- C) Moves `main` back to "Add c"
- D) Fails, because only the newest commit can be reverted

<details>
<summary>Answer</summary>

**B** — `revert` can name any commit. It adds one new commit on top that
applies the inverse of that commit's change; nothing already in the history
is rewritten. If a later commit changed the same lines, the revert stops on
a conflict instead (Demo 14).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (19/19) | Import the Anki cards and move to Demo 09 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````