# Demo 09 — Stashing, Cleaning & The Reflog

## Overview

Demo 08 gave you the tools for undoing something that already
happened — a reset, a revert, an amend. This demo covers the other half
of "what do I do with work that isn't ready yet": shelving it temporarily
(`git stash`), clearing out junk that was never tracked in the first
place (`git clean`), and generalizing what Demo 08 only showed narrowly —
using the reflog as a safety net for things that look completely gone,
including a **deleted branch**, not just a discarded commit.

This is the last demo in Section 2. After this, you have the complete
daily-workflow toolkit: stage, commit, inspect, undo, shelve, clean, and
recover. Section 3 starts with how branches work.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1 and 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder, so you can do
any of them, in any order, before or after the walkthrough.

**What this demo covers:**

- `git stash push` / `pop` / `apply` / `drop` / `list` / `branch` —
  shelving uncommitted work without committing it
- The `apply` vs `pop` distinction, and why it matters
- `git stash push -u` — including untracked files in a stash
- `git clean -n` / `-f` / `-d` / `-x` — removing untracked files and
  directories, safely
- The reflog as a general safety net — recovering a **deleted branch**,
  not just a bad `reset` (Demo 08 only covered the latter)

> **Branches:** this demo uses branches only as names for commits —
> `git branch -D <name>` removes the name, not the commits. How branches
> work is Demo 10's subject; `git checkout -b <name>` appears here as a
> black box.

> **Checkpoint note:** like Demo 08, this demo covers real depth across
> three tools. A checkpoint is marked after the stash commands — stopping
> there and resuming at `clean` loses nothing.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 08 complete | `reset`, `revert`, `amend`, and the narrow reflog recovery pattern understood | You can explain what `ORIG_HEAD` is from memory |
| Demo 06 complete | File lifecycle states — stash operates across all of them at once | `git status -s` reads cleanly |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 09 uses its own isolated repository — `src/taskflow-stash/`. It
> does not depend on any repo from a previous demo, though its project
> files continue the same `taskflow` app for narrative continuity. The
> walkthrough pins the Git clock, the same convention as Demo 08.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git stash push` | Shelves staged AND unstaged changes together, returning the working directory to match HEAD |
| `git stash push -u` | Also shelves untracked files — skipped by default |
| `git stash pop` | Reapplies the most recent stash AND removes it from the stash list — but only removes it on a clean apply |
| `git stash apply` | Reapplies a stash WITHOUT removing it from the list — the safer choice when you're not sure it'll apply cleanly |
| `git stash drop` | Removes a stash entry without applying it — no reflog backstop; recoverable by the printed hash (or `git fsck --lost-found`) until `gc` prunes it |
| `git stash branch` | Creates a new branch at the stash's original commit, then applies it there — avoids conflicts caused by intervening commits |
| `git branch -D` | Force-deletes a branch even if unmerged — bypasses the safety check plain `-d` enforces |
| `git clean -n` / `-f` / `-d` / `-x` | Preview, then actually remove, untracked files and/or directories — respects `.gitignore` unless `-x` is added |
| Reflog vs ref | A ref holds one current value; its reflog (`.git/logs/…`) holds that ref's history, one reflog per ref, local and expiring |
| Reflog as a general safety net | Recovering a **deleted branch**, not just a discarded commit — the reflog tracks HEAD movement, independent of what refs currently exist |

---

## Directory Structure

```
09-stashing-cleaning-reflog/
├── README.md                              # this file
├── 09-stashing-cleaning-reflog-anki.csv   # Anki flashcard deck
├── 09-stashing-cleaning-reflog-quiz.md    # standalone quiz
└── src/
    ├── try-it/                            # Try-it labs (created when you run one)
    ├── taskflow-stash/                    # isolated repo for this demo
    └── break-fix/                         # Break-Fix (created when run)
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-stash/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 08.*

1. `git reset --hard HEAD~1` discarded a commit you needed back.
   Which two places can you look to find its hash, and why does one of
   them survive even a `git gc --prune=now`?

2. `git commit --amend` replaced your last commit. Where can you still
   find the old one, and does `.git/ORIG_HEAD` hold it?

3. What does each of `git reset --soft`, `--mixed` and `--hard` leave
   alone?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `git reflog` (shows the commit hash from just before the reset,
e.g. `HEAD@{1}: commit: <message>`) and `.git/ORIG_HEAD` (holds the
pre-reset commit hash directly; `reset` writes it, and so do `merge` and
`rebase`, but `commit --amend` does not). The reflog
entry survives `git gc --prune=now` because HEAD's own reflog still
references the commit — `gc` never prunes an object something references,
regardless of how aggressively it's told to run.

**2.** The old commit is `HEAD@{1}` in `git reflog`. `.git/ORIG_HEAD` is
not updated by an amend, so the reflog is the only place to look.

**3.** `--soft` moves only the branch pointer; the index and working
directory are untouched. `--mixed` (the default) also resets the index
but keeps the working directory. `--hard` resets all three, so
uncommitted changes to tracked files are discarded.

</details>

---

## Part 1 — Where Stash, Clean, and Reflog Fit

All three tools in this demo deal with things that are NOT part of
committed history — or, for the reflog, things that recently stopped
being part of any ref's history. None of them touch `.git/objects/`
commits the way `reset`, `revert`, or `amend` do.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHAT EACH TOOL DEALS WITH                                               │
│                                                                          │
│  git stash    staged + unstaged changes to TRACKED files                 │
│               (+ untracked files, only with -u)                          │
│               Shelved OUT of the working directory, stored               │
│               as a special commit under refs/stash                       │
│                                                                          │
│  git clean    UNTRACKED files/directories only                           │
│               Never touches anything Git already tracks                  │
│               Respects .gitignore unless -x is added                     │
│                                                                          │
│  git reflog   every commit HEAD has pointed to, on ANY                   │
│               branch, whether or not a ref still points                  │
│               there now                                                  │
│               Demo 08: used narrowly, right after a reset                │
│               This demo: a deleted BRANCH is recoverable the             │
│               same way — the reflog remembers HEAD having                │
│               pointed at that commit, ref or no ref                      │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Notation** — the symbols used in the pictures below.

```
  ──▶   leads to / points to / moves to (read the label on it)
  ◀──   a commit's parent link:  c2 ◀── c3  means c3's parent is c2
  <-    a comment pointing at the line it explains
  M     status codes: 1st character = staged, 2nd = not staged
        ("M " staged edit, " M" unstaged edit, "A " staged new file)
  @{N}  position N in a reflog        ~N   N parents back in history
  ▲ ▼ │ a pointer: the label next to it names what points at that spot
  ├─ └─ the branches of a route (Part 4); ✗ marks a dead end (no way back)
```

> **Picture** — the same three tools drawn as moves between the places
> your work can live. The box above says *what* each tool deals with; this
> picture shows *where* each one acts.

```
 WORKING DIRECTORY           INDEX                     COMMITS
┌────────────────────┐       ┌──────────────┐          ┌───────────────────┐
│ edits to tracked   │─add──▶│ staged       │─commit──▶│ commits on a      │
│ files              │       │ changes      │          │ branch (HEAD)     │
└────────────────────┘       └──────────────┘          └───────────────────┘
   │           ▲                  │         ▲          reflog: a log of where
   │ stash     │ pop /            │ stash   │ pop /    HEAD has been (not a
   │ push      │ apply            │ push    │ apply    place, so no arrow)
   │           │                  │         │ --index
   ▼           │                  ▼         │
┌──────────────────────────────────────────────┐
│ SHELF  refs/stash                            │
└──────────────────────────────────────────────┘
      ▲ stash push -u        (pop / apply also returns these files)
┌────────────────────┐
│ untracked files    │
└────────────────────┘
      │ clean
      ▼
  removed: never a Git object, nothing to recover
```

### Why `git stash` needs its own storage, not just a commit

A stash entry is actually implemented as a special commit under
`refs/stash` — this is why `git stash list` shows entries that look like
compact commit summaries. The stash commit itself records the
working-directory version of **every tracked file**, so both your staged
and your unstaged edits are in it. It has two parents: the base commit
(HEAD at stash time) and a second commit that records only the **index**
(what was staged), which is how `git stash pop --index` can put the
staging back. With `-u`, a third parent holds the untracked files.

Here is a stash entry inspected directly, from the walkthrough's Step 2
(a modified tracked file plus a staged new file, stashed without `-u`):

```bash
git cat-file -p stash@{0}
# tree 9d60c2433994479daf1b0634d7c7f2945d106da2
# parent 1e5874da73e942b0732ca4e7aeaaef0785381e0a
# parent d9019a682224441a368d73107ea249e22ab5bdfb
# author demoit <demoit@lab.local> 1709283600 +0000
# committer demoit <demoit@lab.local> 1709283600 +0000
#
# On main: WIP: adding done() method
```

> **Picture** — what those lines mean. A stash is an ordinary commit
> with extra parents, which is why `cat-file` shows `parent` twice.

```
  stash@{0}  =  one commit, and refs/stash points at it
  ┌────────────────────────────────────────────────────────────────────┐
  │ tree    9d60c24…  working directory: ALL tracked files, with both  │
  │                   staged and unstaged edits                        │
  │ parent  1e5874d…  1st parent: the base commit (HEAD at stash time) │
  │ parent  d9019a6…  2nd parent: the index commit (what was staged)   │
  │ parent  (3rd)     untracked files — present only with -u           │
  └────────────────────────────────────────────────────────────────────┘
         │ 1st parent                          │ 2nd parent
         ▼                                     ▼
  ┌───────────────────┐                ┌──────────────────────┐
  │ 1e5874d           │◀───────────────│ d9019a6              │
  │ Initial project…  │                │ (index state)        │
  └───────────────────┘                └──────────────────────┘

  The arrow shows that 1e5874d is also the parent of d9019a6. Hashes are from
  the output above (Step 2 of the walkthrough).
```

Try it 1 builds a stash from exactly these kinds of edit and reads each
tree.

> **In short:** the stash commit = what the working directory held (staged
> plus unstaged edits of tracked files). Its second parent = what the index
> held. That is why a plain `pop` can bring back every edit (it reads only
> the stash commit's tree, plus the third parent after `-u`), and
> `pop --index` can also bring back which edits were staged (it also reads
> the second parent's tree). That tree is still a full snapshot of every
> tracked file; the unstaged edits are simply missing from it.

> **Table** — which tree holds what, and which command reads it.

```
  part                tree holds                         read by
  ──────────────────  ─────────────────────────────────  ──────────────────
  stash commit        every tracked file, ALL edits      pop / apply
  ^2  index commit    every tracked file, only the       pop / apply --index
                      STAGED edits (unstaged left out)   (rebuilds staging)
  ^3  untracked (-u)  only the untracked files           pop / apply, when
                                                         made with -u
```
> **The `stash@{N}` numbering** in `git stash list` is a position index,
> not a hash or timestamp — `{0}` always refers to the most recently
> created stash entry, `{1}` the one before it, and so on. A bare
> `git stash pop` or `git stash apply` (no argument) always operates on
> `stash@{0}`.

### Common question — why `stash@{0}` but `HEAD~1`?

The two spellings answer different questions. `~` and `^` walk the
**commit graph**: `HEAD~1` is the parent of `HEAD`, `HEAD^2` its second
parent. `@{N}` walks a **reflog**, the local log of where one reference
pointed over time: `stash@{1}` is where `refs/stash` pointed one stash
ago, and `git stash list` is that reflog. `~` and `^` only move from a
commit to its parents, and one stash is not the parent of another, so `~`
can never reach an older stash.

| Spelling | Walks | Means |
|---|---|---|
| `HEAD~1`, `HEAD~2` | parents (history) | one, two commits before `HEAD` |
| `stash@{0}^2`, `stash@{0}^3` | parents of the stash commit | the index commit; the untracked-files commit (only after `-u`) |
| `stash@{0}`, `stash@{1}` | reflog of `refs/stash` | newest stash; the one before it |
| `HEAD@{2}`, `main@{1}` | reflog of that ref | where it pointed two moves ago, one move ago |
| `@{-1}` | reflog of `HEAD` | the branch you were on before this one (`git switch -`) |
| `@` | — | shorthand for `HEAD` |

`~N` always follows **first parents**; `^N` chooses **which** parent (`^2` is
the second parent of a merge, or the second parent of a stash). Demo 07
teaches `~` and `^` on ordinary history, along with `HEAD:file` and
`:/text`. This demo needs only `@{N}`, plus `^2` and `^3` for stash
commits.

You can put `~` on a stash name, but it then means something else:
`stash@{0}~1` is the **parent of the newest stash**, which is the commit
it was made on (`c3` in the picture below). It is **not** the older
stash; that one is only reachable as `stash@{1}`. (So "`~` cannot reach
an older stash" and "`stash@{0}~1` is `c3`" are the same fact.) Reflogs
are local and expire (Demo 03), so `@{N}` means something different on
every machine, while `~N` is the same everywhere. Demo 05 introduced
`HEAD~N`; Demo 07 covers `~`, `^`, `HEAD:file` and `:/text`; Demo 11
covers `git switch -`.

> **Picture** — the two spellings side by side. Both stashes were made
> while `main` was at `c3`.

```
  ~ and ^ walk PARENTS (history)        @{N} walks the REFLOG of refs/stash
  c1 ◀── c2 ◀── c3                        stash@{0}  On main: two
                                          stash@{1}  On main: one

  Each stash is a commit whose 1st parent is c3:

     stash@{0}  (two) ── 1st parent ──▶ c3
     stash@{1}  (one) ── 1st parent ──▶ c3

  So   stash@{0}~1  =  c3        the parent of the newest stash
       stash@{1}    =  "one"     the older stash: only @{N} finds it
```

Try it 1 runs these spellings on real stashes (Task 4) and adds `-u` to read
the third parent (Task 5).

> **Picture** — which parent each spelling names.

```
  stash@{0}^1  ───▶  c2                  the commit the stash was made on
  stash@{0}^2  ───▶  index on main        the staged content
  stash@{0}^3  ───▶  untracked files      exists only after git stash push -u;
                     on main              its tree holds just the file  un

  ^1 and ^2 are always there. Without -u there is no ^3.
```

> **Try it 1 — what a stash commit holds, and how to name a stash** · about 8 minutes
>
> Nothing from the walkthrough is needed. Two tracked files get different
> kinds of edit, then a stash is opened up with the commands from Part 1.
> `git stash push` is explained in Part 2; here it only creates the entry.
> `<h1>`, `<h2>` stand for hashes (yours differ): the same label means the
> same commit.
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
> echo one > a.txt
> echo one > b.txt
> git add a.txt b.txt
> git commit -q -m "Add a and b"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add a and b
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ls
> # a.txt
> # b.txt
> ```
>
> **Task 1 — make three kinds of change**
>
> ```bash
> printf "one\nfour-UNSTAGED\n" > a.txt
> printf "one\ntwo-STAGED\n" > b.txt
> git add b.txt
> printf "one\ntwo-STAGED\nthree-UNSTAGED\n" > b.txt
> git status -s
> #  M a.txt
> # MM b.txt
> ```
>
> *Shows:* `a.txt` has an unstaged edit (`" M"`); `b.txt` has one staged
> edit and a second, unstaged one (`"MM"`).
>
> **Task 2 — the stash commit holds every tracked edit**
>
> ```bash
> git stash push -m s1
> # Saved working directory and index state On main: s1
> git show 'stash@{0}:b.txt'
> # one
> # two-STAGED
> # three-UNSTAGED
> git show 'stash@{0}:a.txt'
> # one
> # four-UNSTAGED
> ```
>
> *Shows:* the commit behind `stash@{0}` has the working-directory version
> of each tracked file: staged and unstaged edits together.
>
> **Task 3 — its second parent holds only the index**
>
> ```bash
> git show 'stash@{0}^2:b.txt'
> # one
> # two-STAGED
> git show 'stash@{0}^2:a.txt'
> # one
> git rev-list --parents -n 1 'stash@{0}'
> # <h3> <h1> <h4>
> ```
>
> *Shows:* `^2` has only what was staged: `b.txt` without `three-UNSTAGED`,
> and `a.txt` unchanged. The last line shows the commit and its two parents.
>
> **Task 4 — `stash@{N}` counts stashes, `~N` counts parents**
>
> ```bash
> echo two > b.txt
> git stash push -m s2
> # Saved working directory and index state On main: s2
> git stash list
> # stash@{0}: On main: s2
> # stash@{1}: On main: s1
> git log -1 --format=%s 'stash@{1}'
> # On main: s1
> git log -1 --format=%s 'stash@{0}~1'
> # Add a and b
> git reflog show refs/stash --format='%gd: %gs'
> # stash@{0}: On main: s2
> # stash@{1}: On main: s1
> ```
>
> *Shows:* `stash@{1}` is the older entry; `stash@{0}~1` is its first
> parent, the commit it was made on. The list is the reflog of `refs/stash`.
>
> **Task 5 — `-u` adds a third parent for untracked files**
>
> ```bash
> echo new > un
> git stash push -u -m s3 > /dev/null
> git log -1 --format=%s 'stash@{0}^3'
> # untracked files on main: <h1> Add a and b
> git ls-tree -r --name-only 'stash@{0}^3'
> # un
> ```
>
> *Shows:* the third parent exists only because of `-u`, and holds only the
> untracked file.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### A dropped stash is more fragile than a discarded commit

Demo 08 showed that `git reset --hard` and `git commit --amend` both
leave the old commit findable in the reflog, because **HEAD's own
reflog** keeps referencing it, and `git gc` never prunes an object
something references. Dropping a stash is different: it removes the
entry from `refs/stash`'s own reflog at the same time it removes the
list entry, so nothing — not HEAD's reflog, not `refs/stash`'s — points
at that commit any more. It becomes an *unreferenced* object (nothing at
all points to it), and `git gc` deletes unreferenced objects only once
they are older than `gc.pruneExpire` (two weeks by default). In Try it 5, a plain
`git gc` right after a drop kept the object, while `git gc
--prune=now` deleted it outright (`fatal: git cat-file: could not get
object info`), where the same `--prune=now` test on a `reset`-discarded
commit left it recoverable.

So the hash `git stash drop` prints is a short-lived record, not a
permanent one. Three commands decide what happens to a dropped stash:

| Command | Effect on a dropped stash |
|---|---|
| `git gc` | keeps it until it is two weeks old |
| `git gc --prune=now` | deletes it at once |
| `git fsck --lost-found` | lists it as `dangling commit <hash>`, if it still exists |

**Easy rule:** *drop it, note the hash.* Lost the hash? Run
`git fsck --lost-found`, then `git stash apply <hash>`. This works only
until `gc` prunes it. The whole sequence, with the exact commands and output, is Try it 5,
under `git stash drop` in Part 2. For `fsck`, "dangling" and `gc`, see Demo 03;
for recovering lost commits in general, see Demo 27.

> **Picture** — the dropped-stash recovery as a timeline.

```
  git stash push -m "second line"   stash made; refs/stash points at it
  git stash drop                    Dropped refs/stash@{0} (<hash>)
  git stash list                    (empty): nothing points at <hash> now
  git fsck --lost-found             dangling commit <hash>
  git stash apply <hash>          a.txt is modified again

  The same commit over time, once it is dropped:
  now ── git gc ───────────────────────────▶ kept until two weeks old
     └── git gc --prune=now ──▶ ✗ deleted at once; no way back
```

> **Clock note:** these `gc` results hold on the real clock. This demo pins
> `GIT_COMMITTER_DATE` to March 2024 so the hashes match, and a reflog
> entry carries that date: in a shell where the variables are still set,
> `git gc --prune=now` treats the entry as old, expires it, and deletes
> the `reset`-discarded commit too Run
> `unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE` before trying any `gc` test.

---

## Part 2 — Command Introductions

Six commands and one generalized concept are the subject of this demo.
Each block below introduces one command, then a **Try it** runs it in a
throwaway repository. Part 3 uses the same commands in one continuous
project.

### Command introduction — `git stash push`

```
NAME
  git stash push — save staged and unstaged changes to tracked files,
                   then return the working directory to match HEAD

SYNTAX
  git stash push                      stash tracked changes (staged/unstaged)
  git stash push -m "message"         stash with a descriptive message
  git stash push -u                   also stash untracked files
  git stash push -- <path>            stash changes to specific path(s) only

OPTIONS
  -m "<message>"   a description shown in git stash list
  -u, --include-untracked   include untracked files (skipped by default)
  -- <path>        limit the stash to one or more paths

WHY
  You're mid-way through something and need to switch context immediately
  — a production bug, a different branch, anything — without committing
  half-finished work. git stash push clears the working directory back
  to a clean HEAD-matching state while preserving everything you were
  doing, ready to bring back later.

PRECONDITION
  # Requires: at least some staged or unstaged change to tracked files
  #   (or untracked files present, if using -u)
  # Fails with "No local changes to save" if there is nothing matching
  #   what push would stash — including when the only change is an
  #   untracked file and -u was not given

SCENARIOS
  Real life: you are halfway through rewriting a report when your boss
  asks for a quick fix to a different file. You slide the messy pile
  into a drawer, do the fix on a clear desk, then take the pile back out.
  Quick shelve with no message (auto-generated one is used):
    git stash push
  Shelve with a descriptive message — always prefer this in practice:
    git stash push -m "WIP: adding done() method"
  Include untracked files (new files that would otherwise be skipped):
    git stash push -u -m "WIP including new file"
  Stash changes to only one specific file, leaving other modified
  tracked files exactly as they are:
    git stash push -- src/tasks.js

WHAT IT DOES
  Creates a special commit under refs/stash representing the current
  index and working directory state, relative to HEAD. Then resets the
  working directory and index to match HEAD exactly — as if you had run
  git reset --hard HEAD, except the discarded state is fully preserved
  in the stash entry rather than only reachable via reflog.
  Untracked files are NOT included by default — pass -u to include them.
```

Try it 2 runs this: a tracked edit and a staged new file are shelved
together, then an untracked file with `-u`. The walkthrough's Step 2 does
the same inside a project.

---

> **Try it 2 — `git stash push` and `git stash list`: what leaves the working directory** · about 6 minutes
>
> Nothing from the walkthrough is needed. A tracked file gets an unstaged
> edit and a new file is staged; both are shelved together. `<h1>`, `<h2>`
> stand for hashes (yours differ): the same label means the same commit.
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
> mkdir src
> echo "function add() {}" > src/tasks.js
> git add src
> git commit -q -m "Add tasks"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add tasks
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — make two kinds of change**
>
> ```bash
> echo "function done() {}" >> src/tasks.js
> echo notes > src/wip-notes.txt
> git add src/wip-notes.txt
> git status -s
> #  M src/tasks.js
> # A  src/wip-notes.txt
> ```
>
> *Shows:* one unstaged edit and one staged new file.
>
> **Task 2 — shelve them with a message**
>
> ```bash
> git stash push -m "WIP: adding done()"
> # Saved working directory and index state On main: WIP: adding done()
> git status -s   # prints nothing: matches HEAD
> git stash list
> # stash@{0}: On main: WIP: adding done()
> cat src/tasks.js
> # function add() {}
> ```
>
> *Shows:* the tree matches `HEAD` again, including the staged new file, and
> the entry is on the list.
>
> **Task 3 — untracked files stay behind**
>
> ```bash
> echo scratch > scratch.txt
> git stash push -m "scratch only"
> # No local changes to save
> git status -s
> # ?? scratch.txt
> ```
>
> *Shows:* with no tracked changes there is nothing to save, and
> `scratch.txt` is untouched.
>
> **Task 4 — `-u` takes them along**
>
> ```bash
> echo "function remove() {}" >> src/tasks.js
> git stash push -u -m "with untracked"
> # Saved working directory and index state On main: with untracked
> git status -s   # prints nothing: scratch.txt went too
> git stash list
> # stash@{0}: On main: with untracked
> # stash@{1}: On main: WIP: adding done()
> ```
>
> *Shows:* the newest entry is first (`stash@{0}`); `scratch.txt` was
> shelved with the edit and is gone from disk.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git stash pop` vs `git stash apply`

```
NAME
  git stash pop    — reapply the most recent stash AND remove it from
                      the stash list (only removed on a CLEAN apply)
  git stash apply  — reapply a stash WITHOUT removing it from the list

SYNTAX
  git stash pop                  reapply + remove the most recent stash
  git stash pop stash@{N}        reapply + remove a specific stash
  git stash apply                reapply the most recent stash, keep it listed
  git stash apply stash@{N}      reapply a specific stash, keep it listed
  git stash pop --index          put staged changes back as staged (below)
  git stash apply --index        the same, keeping the stash listed

OPTIONS
  stash@{N}   which stash to target; omitted means stash@{0} (most recent)
  --index     restore the index (the staging area) as well as the files.
              Without it, changes you had staged come back as plain
              working-directory edits (`"M "` becomes `" M"`); with it they
              come back staged again

WHY
  Both bring stashed changes back into the working directory. The
  difference is what happens to the stash entry afterward — and that
  difference matters most exactly when you're not sure the apply will
  go cleanly. apply is the safer default when there's any chance of a
  conflict, because a botched pop can leave you resolving a conflict
  while ALSO worrying whether the stash is still there as a backup.

PRECONDITION
  # Requires: at least one stash entry to exist. With none: "No stash
  #   entries found." on standard error.
  # A CONFLICT is possible if the working directory or a commit since
  #   the stash was made touches the same lines — resolved like any
  #   other conflict (edit, git add, then finish the operation)
  # Neither pop nor apply takes an argument by default — a bare call
  #   always targets stash@{0}, the most recently created entry, not
  #   necessarily "the one I'm currently thinking about" if more than
  #   one stash exists

SCENARIOS
  Real life: you take the half-finished pile back out of the drawer.
  `pop` hands it over and empties the drawer slot; `apply` hands you a
  copy and leaves the original in the drawer, just in case.
  Reapply and clean up in one step, when you're confident it's simple:
    git stash pop
  Reapply but keep the stash as a safety net, when unsure:
    git stash apply
    # ... confirm everything is correct, THEN:
    git stash drop

WHAT IT DOES
  pop:   applies the stash's changes to the working directory and index,
         then — ONLY if the apply succeeded without conflict — removes
         the stash entry from refs/stash.
  apply: applies the stash's changes the same way, but never removes
         the entry regardless of whether the apply succeeded.

  vs each other:
    pop is "apply, then drop, but only if it went well."
    apply never touches the stash list — dropping is always a separate,
    deliberate step.
```

> **Table** — what happens to the stash list.

```
  Before:  git stash list  →  stash@{0}: On main: WIP: adding done() method

  command            what happens to the apply      stash list afterwards
  ─────────────────  ─────────────────────────────  ─────────────────────
  git stash pop      applies cleanly                entry REMOVED (empty)
  git stash pop      conflicts                      entry KEPT, resolve it,
                                                    then drop it yourself
  git stash apply    applies cleanly or conflicts   entry KEPT
```

A clean `pop` removes the entry from the list; `apply` leaves it there, and
a separate `git stash drop` clears it. A `pop` that conflicts is not dropped
automatically either: resolve the conflict, then drop the entry yourself.
The conflict markers read `Updated upstream` and `Stashed changes` rather
than a branch name, because no second branch is involved, but the resolution
(edit, `git add`, finish the operation) is otherwise the same as for a merge
conflict. Try it 3 runs all three cases.

> **Try it 3 — `git stash pop` and `git stash apply`: the list, and a conflict** · about 8 minutes
>
> Nothing from the walkthrough is needed. `pop` and `apply` both bring a
> stash back; they differ in what happens to the entry afterwards, and when
> the stash conflicts. `<h1>`, `<h2>` stand for hashes (yours differ): the
> same label means the same commit.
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
> echo "line1" > f.txt
> git add f.txt
> git commit -q -m "Add f"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add f
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — `pop` removes the entry**
>
> ```bash
> echo "edit-1" >> f.txt
> git stash push -m one
> # Saved working directory and index state On main: one
> git stash pop
> # On branch main
> # Changes not staged for commit:
> #   (use "git add <file>..." to update what will be committed)
> #   (use "git restore <file>..." to discard changes in working directory)
> #     modified:   f.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> # Dropped refs/stash@{0} (<h3>)
> git stash list   # prints nothing: the entry is gone
> ```
>
> *Shows:* the edit is back and the list is empty.
>
> **Task 2 — `apply` keeps the entry**
>
> ```bash
> git stash push -m two
> # Saved working directory and index state On main: two
> git stash apply
> # On branch main
> # Changes not staged for commit:
> #   (use "git add <file>..." to update what will be committed)
> #   (use "git restore <file>..." to discard changes in working directory)
> #     modified:   f.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> git stash list
> # stash@{0}: On main: two
> git stash drop
> # Dropped refs/stash@{0} (<h4>)
> ```
>
> *Shows:* the edit is back and `stash@{0}` is still listed; `git stash
> drop` removes it. `drop` is covered in the next unit.
>
> **Task 3 — a conflicting `pop` keeps the entry**
>
> ```bash
> git restore f.txt
> echo "variant-A" >> f.txt
> git stash push -m "variant A"
> # Saved working directory and index state On main: variant A
> echo "variant-B" >> f.txt
> git commit -q -a -m "Commit variant B"
> git stash pop
> # Auto-merging f.txt
> # CONFLICT (content): Merge conflict in f.txt
> # On branch main
> # Unmerged paths:
> #   (use "git restore --staged <file>..." to unstage)
> #   (use "git add <file>..." to mark resolution)
> #     both modified:   f.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> # The stash entry is kept in case you need it again.
> git stash list
> # stash@{0}: On main: variant A
> ```
>
> *Shows:* the same line was changed in both places, so Git stops with a
> conflict and keeps the stash in case you need it again.
>
> **Task 4 — read the markers, then resolve**
>
> ```bash
> cat f.txt
> # line1
> # <<<<<<< Updated upstream
> # variant-B
> # =======
> # variant-A
> # >>>>>>> Stashed changes
> printf "line1\nresolved\n" > f.txt
> git add f.txt
> git stash drop
> # Dropped refs/stash@{0} (<h5>)
> git status -s
> # M  f.txt
> ```
>
> *Shows:* the two sides are labelled `Updated upstream` (the branch) and
> `Stashed changes` (the stash). After you resolve the file, `git stash
> drop` clears the entry yourself.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

**One more detail — staged changes.** `git stash push` shelves staged and
unstaged tracked changes together. A plain `pop` or `apply` puts the
*content* back but, by default, *unstages* it: a staged edit to a tracked
file returns as an unstaged edit. `--index` also restores the index, so
staged stays staged. In `git status --short` terms, `"M "` (staged) comes
back as `" M"` (unstaged) after a plain pop, and as `"M "` again with `--index`.

**One exception — newly added files.** A file you added with `git add`
but never committed exists in the stash only as an index entry. Git can
only recreate it by adding it again, so it comes back **staged** even
after a plain `pop` (this is why `src/wip-notes.txt` is still under
"Changes to be committed" in Step 3, while `src/tasks.js` is not).

Try it 4 runs these three changes.

> **Table** — what happens to the staged state.

| You staged… | Before the stash | After plain `pop` | After `pop --index` |
|---|---|---|---|
| an edit to a tracked file | `"M "` | `" M"` unstaged | `"M "` staged |
| the removal of a tracked file | `"D "` | `" D"` unstaged | `"D "` staged |
| a new file (`git add`) | `"A "` | `"A "` **still staged** | `"A "` staged |

The first character of each code is the index (the staged side), the second
is the working directory.

> **Observation:** the stash remembers the staged state, and only
> `--index` puts it all back. A plain `pop` unstages edits and deletions
> of tracked files; it cannot unstage a new file. The GUI "Pop Stash"
> buttons in Demos 12a–12c behave like the plain `pop`.

---

> **Try it 4 — `git stash pop --index`: getting the staging back** · about 6 minutes
>
> Nothing from the walkthrough is needed. Three kinds of change are staged:
> an edit, a deletion and a new file. A plain `pop` and `pop --index` put
> them back differently. `<h1>`, `<h2>` stand for hashes (yours differ): the
> same label means the same commit.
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
> echo one > mod.txt
> echo one > del.txt
> git add .
> git commit -q -m "Add mod and del"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add mod and del
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — stage three changes**
>
> ```bash
> echo two >> mod.txt
> git rm -q del.txt
> echo new > new.txt
> git add .
> git status --short
> # D  del.txt
> # M  mod.txt
> # A  new.txt
> ```
>
> *Shows:* an edit (`M`), a deletion (`D`) and a new file (`A`), all staged.
>
> **Task 2 — a plain `pop` unstages them, except the new file**
>
> ```bash
> git stash
> # Saved working directory and index state WIP on main: <h1> Add mod and del
> git stash pop > /dev/null
> git status --short
> #  D del.txt
> #  M mod.txt
> # A  new.txt
> ```
>
> *Shows:* the edit and the deletion are unstaged (`" M"`, `" D"`); the new
> file stays staged, because a new file has no other way back.
>
> **Task 3 — `pop --index` keeps the staging**
>
> ```bash
> git reset -q --hard
> echo two >> mod.txt
> git rm -q del.txt
> echo new > new.txt
> git add .
> git stash
> # Saved working directory and index state WIP on main: <h1> Add mod and del
> git stash pop --index > /dev/null
> git status --short
> # D  del.txt
> # M  mod.txt
> # A  new.txt
> ```
>
> *Shows:* all three are staged again, exactly as before.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git stash drop`

```
NAME
  git stash drop — remove a stash entry from the list without applying it

SYNTAX
  git stash drop              drop the most recent stash entry
  git stash drop stash@{N}    drop a specific stash entry

OPTIONS
  stash@{N}   which entry to drop; omitted means stash@{0} (most recent)

WHY
  You decide a shelved change is no longer needed, or you already applied
  it manually and just want to clear the list entry.

PRECONDITION
  # Requires: at least one stash entry to exist ("No stash entries
  #   found." on standard error otherwise)
  # Does NOT touch the working directory or index — only removes the
  #   refs/stash list entry
  # Unlike reset and amend (Demo 08), the dropped commit has no
  #   independent reflog trail once this runs — see Part 1

SCENARIOS
  Real life: you drop a sticky note into the office bin. The bin is not
  emptied until the cleaners come, so you can still dig the note out for
  a while — if you know roughly what to look for.
  Drop the most recent entry, after you have applied it:
    git stash drop
  Drop a specific older entry:
    git stash drop stash@{1}

WHAT IT DOES
  Removes the entry from the stash's internal list, along with the
  reflog entry under refs/stash that pointed to it. The underlying
  commit object is not deleted by this command itself, but nothing in
  Git references it any more, so gc can delete it once it is older than
  gc.pruneExpire (two weeks by default; at once with --prune=now). git
  stash drop PRINTS the dropped commit's hash — the quickest recovery
  path if you drop the wrong one. git fsck --lost-found is the fallback.
```

Try it 5 runs the whole sequence: stash, drop, find the commit with `fsck`,
apply it by hash, and see what `gc` does to it.

`git stash apply` accepts the hash because a stash is an ordinary commit.
`git fsck --lost-found` also copies what it finds into `.git/lost-found/`,
which is harmless here.

> **Always read the hash `git stash drop` prints, and note it down if
> there's any chance you'll want it back.** A dropped stash is not
> protected by any reflog. `git gc` deletes it once it is older than
> `gc.pruneExpire` (two weeks by default), or at once with
> `git gc --prune=now`. Until then `git fsck --lost-found` lists it.
> Try it 5 shows it: a plain `git gc` kept it, `--prune=now` did not.

---

> **Try it 5 — `git stash drop`: recovering a dropped stash** · about 8 minutes
>
> Nothing from the walkthrough is needed. Setup unsets the walkthrough's
> pinned clock, which matters here: with a 2024 clock `git gc --prune=now`
> would also delete commits that the reflog still holds. `<h1>`, `<h2>`
> stand for hashes (yours differ): the same label means the same commit.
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
> echo one > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo two >> a.txt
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
> **Task 1 — stash it and drop it**
>
> ```bash
> git stash push -m "second line"
> # Saved working directory and index state On main: second line
> git stash drop
> # Dropped refs/stash@{0} (<h3>)
> git stash list   # prints nothing
> ```
>
> *Shows:* `drop` prints the hash of the commit it removed; the list is
> empty and nothing points at that commit any more.
>
> **Task 2 — find it with `fsck`**
>
> ```bash
> git fsck --lost-found
> # dangling commit <h3>
> ```
>
> *Shows:* the stash commit is listed as a dangling commit: it exists, but
> no ref or reflog reaches it.
>
> **Task 3 — apply it by hash**
>
> ```bash
> h=$(git fsck --lost-found | awk '/dangling commit/ {print $3}')
> git stash apply "$h"
> # On branch main
> # Changes not staged for commit:
> #   (use "git add <file>..." to update what will be committed)
> #   (use "git restore <file>..." to discard changes in working directory)
> #     modified:   a.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> git status -s
> #  M a.txt
> ```
>
> *Shows:* `apply` accepts a hash because a stash is an ordinary commit; the
> edit is back.
>
> **Task 4 — a plain `gc` keeps it, `--prune=now` deletes it**
>
> ```bash
> git stash push -q -m again
> h=$(git rev-parse 'stash@{0}')
> git stash drop -q
> git gc -q
> git cat-file -t "$h"
> # commit
> git gc -q --prune=now
> git cat-file -t "$h"
> # fatal: git cat-file: could not get object info
> ```
>
> *Shows:* right after the drop a plain `gc` leaves the commit (it is
> younger than two weeks); `--prune=now` removes it for good, and the last
> command fails.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git stash branch`

```
NAME
  git stash branch <name> — create and check out a new branch at the
                             stash's original commit, then apply the
                             stash there

SYNTAX
  git stash branch <branch-name>              use the most recent stash
  git stash branch <branch-name> stash@{N}    use a specific stash

OPTIONS
  stash@{N}   which stash to use; omitted means stash@{0} (most recent)

WHY
  If commits have happened on your branch since you made a stash, and
  those commits touch the same lines the stash touches, a plain
  apply/pop will conflict. git stash branch sidesteps this by creating
  the new branch AT the commit that was HEAD when the stash was made —
  before the conflicting commits existed — so the stash applies cleanly.

PRECONDITION
  # Requires: the stash entry to exist
  # Requires: <branch-name> must not already exist

SCENARIOS
  Real life: your pile in the drawer was sorted for the desk as it stood
  last week, and the desk has been rearranged since. `stash branch`
  rebuilds last week's desk, lays the pile on it, and lets you carry on.
  Sidestep a conflicting pop by starting where the stash began:
    git stash branch feature/count-method

WHAT IT DOES
  Checks out a new branch pointing at the commit that was HEAD when the
  stash was created (not your current HEAD). Applies the stash there.
  If the apply succeeds, drops the stash entry automatically (same
  clean-apply-only behavior as pop).
```

Try it 6 builds this: a stash is made from one commit, the branch moves on
and changes the same line, and a plain `pop` conflicts. `stash branch`
avoids the conflict:

> `stash branch` avoids the conflict entirely by choosing a different
> starting point — not by resolving anything, but by never creating the
> conflict in the first place. It is the right tool whenever a plain
> `pop`/`apply` would hit exactly the kind of conflict Step 5 walked
> through.

> **Picture** — where `stash branch` starts: the commit the stash was made
> on (`c1`), not the branch tip.

```
  BEFORE (after the later commit)

    c1 ◀── c2          c1: the commit the stash was made on
    ▲      ▲           c2: the later commit
    │      │
    │      main, HEAD
    stash@{0}

  AFTER  git stash branch feature/count

    c1 ◀── c2
    ▲      ▲
    │      │
    │      main
    feature/count, HEAD   (stash applied here, then dropped)
```

> **Try it 6 — `git stash branch`: a stash that conflicts with the branch tip** · about 6 minutes
>
> Nothing from the walkthrough is needed. A stash is made from one commit,
> then the branch moves on and changes the same line, so a plain `pop`
> conflicts. `git stash branch` starts from the commit the stash was made
> on. (Branches are explained in Demo 10.) `<h1>`, `<h2>` stand for hashes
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
> printf "one\ntwo\n" > a.txt
> git add a.txt
> git commit -q -m "Add a.txt"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add a.txt
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ```
>
> **Task 1 — stash an edit, then move the branch on**
>
> ```bash
> echo stashed >> a.txt
> git stash push -m count
> # Saved working directory and index state On main: count
> echo committed >> a.txt
> git commit -q -a -m "Edit a.txt"
> git log --oneline
> # <h3> Edit a.txt
> # <h1> Add a.txt
> # <h2> Initial commit
> ```
>
> *Shows:* the stash was made on the earlier commit; the branch has since
> moved on.
>
> **Task 2 — a plain `pop` conflicts**
>
> ```bash
> git stash pop
> # Auto-merging a.txt
> # CONFLICT (content): Merge conflict in a.txt
> # On branch main
> # Unmerged paths:
> #   (use "git restore --staged <file>..." to unstage)
> #   (use "git add <file>..." to mark resolution)
> #     both modified:   a.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> # The stash entry is kept in case you need it again.
> git reset -q --hard
> git stash list
> # stash@{0}: On main: count
> ```
>
> *Shows:* the conflict leaves the stash in place; `git reset --hard` puts
> the tree back.
>
> **Task 3 — `stash branch` starts from the right commit**
>
> ```bash
> git stash branch feature/count
> # Switched to a new branch 'feature/count'
> # On branch feature/count
> # Changes not staged for commit:
> #   (use "git add <file>..." to update what will be committed)
> #   (use "git restore <file>..." to discard changes in working directory)
> #     modified:   a.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> # Dropped refs/stash@{0} (<h4>)
> git status -s
> #  M a.txt
> git stash list   # prints nothing: the entry was dropped
> git log --oneline
> # <h1> Add a.txt
> # <h2> Initial commit
> ```
>
> *Shows:* a new branch is made at the commit the stash was made on, the
> stash is applied there without a conflict and then dropped.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Common question:** Does `git stash push` save a brand-new file?
> Not by default: untracked files are skipped, and when an untracked
> file is the only change, Git prints `No local changes to save`. Add
> `-u` to include it (Step 8).

> **Common question:** Is a stash tied to the branch it was made on?
> No. The list says `On main` only as a label. A stash made on `main`
> can be listed and applied after switching to another branch.

> **Checkpoint:** the stash toolkit is fully covered — push (with and
> without `-u`), pop vs apply, drop and its recovery limits, and branch.
> The rest of Part 2 covers `clean` and the generalized reflog; you can
> stop here and resume without losing anything.

---

### Command introduction — `git clean`

```
NAME
  git clean — remove untracked files (and optionally directories) from
              the working directory

SYNTAX
  git clean -n            dry run — show what WOULD be removed (untracked
                          files; not whole untracked directories)
  git clean -nd           dry run — also whole untracked directories
  git clean -f            actually remove untracked files (not directories)
  git clean -fd           actually remove untracked files AND directories
  git clean -fdx          also remove files/directories matched by .gitignore

OPTIONS
  -n, --dry-run    show what would be removed; changes nothing
  -f, --force      required to actually remove anything (see PRECONDITION)
  -d               also consider whole untracked directories, which are
                   listed (and removed) as one entry such as `dist/`
  -x               also remove files matched by .gitignore

WHY
  Build artifacts, editor scratch files, and abandoned experiments pile
  up as untracked cruft. git clean removes exactly the things Git was
  never tracking — nothing that's staged, committed, or otherwise part
  of history is ever at risk.

PRECONDITION
  # SAFETY: git clean refuses to run at all unless -n, -i, or -f is
  #   given — clean.requireForce defaults to true specifically to
  #   prevent an accidental irreversible run (Try it 7 shows the message)
  # DESTRUCTIVE once -f is used without -n first — removed untracked
  #   files have no commit object, so there is NO reflog recovery path.
  #   Edits discarded by reset --hard or restore are the same unless
  #   they were staged first: a staged edit is a blob, and `git fsck
  #   --lost-found` can still list it (Demo 06, Demo 08)

SCENARIOS
  Real life: after a project the floor is covered in packing material
  and scrap paper that were never part of the product. You sweep it up —
  but nobody kept a copy, so whatever you sweep is gone for good.
  Always preview first:
    git clean -nd
  Remove untracked files only, leave untracked directories alone:
    git clean -f
  Remove untracked files AND directories:
    git clean -fd
  Also remove .gitignore'd files (e.g. clearing a node_modules/ folder):
    git clean -fdx

WHAT IT DOES
  Scans the working directory for anything NOT tracked by Git and not
  ignored by .gitignore (unless -x is given). Untracked files are found
  anywhere, including inside directories Git already tracks (such as
  src/). A directory that holds no tracked file at all is skipped
  completely unless -d is given; with -d it is listed and removed as one
  entry (dist/), not file by file. Never touches tracked files, staged
  content, or any commit.
```

`git clean -n` lists what would go and changes nothing. Without `-d`,
untracked directories are ignored entirely, not just their contents; with
`-d` a directory is one entry (`dist/`), not the files inside it. `-n` also
finds untracked files at any depth inside a tracked directory
(`src/notes.tmp`). Try it 7 runs each of these.

> **Picture** — three questions decide what `git clean` does with any
> item.

```
  Will `git clean` touch this item?

  1. Is it tracked by Git?
     yes ──▶ never touched.      no ──▶ go on to 2.

  2. Does it sit in a directory with nothing tracked in it?
     no  ──▶ it is a file: listed by -n, removed by -f
             (any depth, e.g. src/notes.tmp)
     yes ──▶ skipped without -d; with -d the whole directory is one
             entry (dist/), not file by file

  3. Is it matched by .gitignore?
     yes ──▶ it also needs -x. An ignored directory such as node_modules/
             needs -d as well, as in -fdx (checked: -nx lists an ignored
             file but not an ignored directory; -nxd lists both)
     no  ──▶ nothing more to add
```

> **Common question:** Does `git clean -f` delete files listed in
> `.gitignore`? No. Ignored files survive `-f` and `-fd`; only `-x`
> removes them. Try it 7 shows `node_modules/` staying until `-fdx`.

---

> **Try it 7 — `git clean`: dry run, directories, and ignored files** · about 8 minutes
>
> Nothing from the walkthrough is needed. `git clean` deletes untracked
> files and nothing in Git can bring them back, so always start with `-n`.
> `<h1>`, `<h2>` stand for hashes (yours differ): the same label means the
> same commit.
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
> mkdir src
> echo "function add() {}" > src/tasks.js
> echo "# project" > README.md
> echo "node_modules/" > .gitignore
> git add .
> git commit -q -m "Add project"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --all
> # <h1> Add project
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> ls
> # README.md
> # src
> ```
>
> **Task 1 — create some untracked items**
>
> ```bash
> echo log > debug.log
> mkdir dist
> echo js > dist/bundle.js
> mkdir empty-dir
> echo tmp > src/notes.tmp
> git status -s
> # ?? debug.log
> # ?? dist/
> # ?? src/notes.tmp
> ```
>
> *Shows:* `debug.log` and `src/notes.tmp` are listed as files; `dist/` is
> listed as a directory; `empty-dir/` is not listed, because Git does not
> track empty directories.
>
> **Task 2 — `-n` is a dry run, `-d` adds directories**
>
> ```bash
> git clean -n
> # Would remove debug.log
> # Would remove src/notes.tmp
> git clean -nd
> # Would remove debug.log
> # Would remove dist/
> # Would remove empty-dir/
> # Would remove src/notes.tmp
> ```
>
> *Shows:* without `-d` directories are skipped entirely; with it a
> directory is one entry. `src/notes.tmp` is found without `-d` because it
> sits inside a tracked directory.
>
> **Task 3 — `-f` removes; without `-d` the directories stay**
>
> ```bash
> git clean -f
> # Removing debug.log
> # Removing src/notes.tmp
> ls
> # README.md
> # dist
> # empty-dir
> # src
> git clean -fd
> # Removing dist/
> # Removing empty-dir/
> ls
> # README.md
> # src
> ```
>
> *Shows:* the files go first; `dist` and `empty-dir` go only with `-fd`.
>
> **Task 4 — `clean` refuses without `-f` or `-n`**
>
> ```bash
> echo scratch > scratch.txt
> git clean -d
> # fatal: clean.requireForce is true and -f not given: refusing to clean
> ```
>
> *Shows:* the default setting `clean.requireForce` is true: you must say
> `-n` or `-f`.
>
> **Task 5 — ignored files need `-x`**
>
> ```bash
> mkdir node_modules
> echo pkg > node_modules/pkg.js
> git clean -fd
> # Removing scratch.txt
> ls
> # README.md
> # node_modules
> # src
> git clean -nxd
> # Would remove node_modules/
> git clean -fdx
> # Removing node_modules/
> ls
> # README.md
> # src
> ```
>
> *Shows:* `node_modules/` is ignored, so `-fd` leaves it alone, just as
> `git status` does; `-x` removes ignored content too, so use it on purpose.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### The reflog, generalized — recovering a deleted branch

Demo 08 used `git reflog` narrowly: right after a `reset --hard`, to find
the commit that seemed to disappear. The reflog is actually broader than
that — it records every commit `HEAD` has pointed to, on every branch,
**regardless of whether any branch or tag currently points there.**

This means it can recover something `reset` never touched: a **deleted
branch**.

```
WHY THIS WORKS
  git log --oneline --all shows every commit reachable from every
  existing ref (branch or tag). Deleting a branch removes its ref —
  the branch's commits vanish from --all immediately, even though the
  commit objects still exist in .git/objects/.
  git reflog does not care about refs at all — it is a chronological
  record of "what HEAD pointed to, and when," so a commit that was
  HEAD (because you were on that branch) still shows up there even
  after the branch pointing to it is deleted.
```

Try it 8 runs the whole sequence: delete the branch, check that it is gone
from `--all`, find its commit in the reflog and make a branch there again.

In the walkthrough's Step 11, `6a69b85` is nowhere in `--all` after the
delete, but it is `HEAD@{1}` in the reflog — the reflog remembers HEAD having
pointed there, independent of the now-deleted branch ref. `git branch -d`
(lowercase) refused first, because the branch was unmerged; `-D` is the
explicit override that skips that check.

> **Time limit, same principle as Demo 08:** this works because HEAD's
> own reflog still references the commit, which keeps `git gc` from
> pruning it — the same protection a `reset`-discarded commit has, and
> unlike a dropped stash. That protection ends when the reflog entry
> expires (`gc.reflogExpireUnreachable`, 30 days by default); after
> that, `git gc` may delete the object once it is older than
> `gc.pruneExpire` (two weeks by default).

> **Try it 8 — the reflog: recovering a deleted branch** · about 7 minutes
>
> Nothing from the walkthrough is needed. A branch is deleted with its only
> commit on it, and the reflog finds the commit again. (`git checkout -b`
> makes a branch and switches to it; branches are explained in Demo 10.)
> `<h1>`, `<h2>` stand for hashes (yours differ): the same label means the
> same commit. Long output lines are wrapped.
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
> echo base > a.txt
> git add a.txt
> git commit -q -m "Add a"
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
> **Task 1 — make a branch with one commit, then go back**
>
> ```bash
> git checkout -q -b feature/reporting
> echo report > report.js
> git add report.js
> git commit -q -m "Add basic reporting"
> git checkout -q main
> ls
> # a.txt
> ```
>
> *Shows:* `report.js` exists only on the other branch, so it is gone from
> the folder.
>
> **Task 2 — `-d` refuses, `-D` forces**
>
> ```bash
> git branch -d feature/reporting
> # error: the branch 'feature/reporting' is not fully merged
> # hint: If you are sure you want to delete it, run 'git branch -D
> #   feature/reporting'
> # hint: Disable this message with "git config set advice.forceDeleteBranch
> #   false"
> git branch -D feature/reporting
> # Deleted branch feature/reporting (was <h3>).
> git log --oneline --all
> # <h1> Add a
> # <h2> Initial commit
> ```
>
> *Shows:* the lowercase delete refuses because the commit is not merged
> anywhere; `-D` overrides. The commit no longer shows in `--all`: no branch
> points at it. (Git 2.43.0 printed the advice without the `hint:` prefix
> and had no `advice.forceDeleteBranch` line.)
>
> **Task 3 — the reflog still remembers it**
>
> ```bash
> git reflog
> # <h1> HEAD@{0}: checkout: moving from feature/reporting to main
> # <h3> HEAD@{1}: commit: Add basic reporting
> # <h1> HEAD@{2}: checkout: moving from main to feature/reporting
> # <h1> HEAD@{3}: commit: Add a
> # <h2> HEAD@{4}: commit (initial): Initial commit
> ```
>
> *Shows:* the commit is `HEAD@{1}`: `HEAD` pointed at it, whatever happened
> to the branch.
>
> **Task 4 — make a branch there again**
>
> ```bash
> git branch feature/reporting 'HEAD@{1}'
> git log --oneline --all
> # <h3> Add basic reporting
> # <h1> Add a
> # <h2> Initial commit
> git show feature/reporting:report.js
> # report
> ```
>
> *Shows:* the branch is back and the file is readable. This works because
> `HEAD`'s reflog still holds the commit.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Where reflogs live, and how a reflog differs from a ref

> **Ref, in one line:** a ref is a name that points to a commit — a
> branch, a tag, `HEAD`, `refs/stash`. Demo 05 introduces refs, Demo 10 shows
> how a branch is stored and Demo 11b the rest of the ref store. This demo adds the other half: each ref can
> also have a **reflog**.

A ref holds **one value: where the name points now**. Its reflog holds
**many: where that same name pointed before**. They live in different
places, and each ref has its own:

| | Ref | Reflog |
|---|---|---|
| Holds | the current hash | the history of that ref's hashes |
| Stored in | `.git/refs/heads/<name>` (or `.git/packed-refs`), `.git/HEAD` | `.git/logs/refs/heads/<name>`, `.git/logs/HEAD`, `.git/logs/refs/stash` |
| One per | name | ref — `HEAD`, each branch and `refs/stash` each have their own |
| Tags | have a ref | have **no** reflog by default |
| `ORIG_HEAD` | a file, `.git/ORIG_HEAD` (Demo 08) | has **no** reflog: only `HEAD` and `refs/` sit under `.git/logs/` |
| Read with | `cat`, `git rev-parse`, `git show-ref` | `git reflog [show <ref>]`, `<ref>@{N}` |
| Shared by clone | yes — the ref names and values arrive | no — a clone starts its own reflog (`clone: from <url>`) |
| Expires | never | yes — `gc` removes old entries (windows above) |
| Stash | `refs/stash` = newest stash | `stash@{N}` **is** that reflog; `git stash list` prints it |

> **Picture** — the two storage places for the same three names, with
> the values from the block below.

```
  REF: where the name points NOW         REFLOG: where it pointed BEFORE
                                         (as `git reflog show` prints it,
                                         newest first)

  .git/refs/heads/feat                   .git/logs/refs/heads/feat
    <f1>                                   <f1>     commit: f1
                                           <c2>     branch: Created from HEAD

  .git/HEAD                              .git/logs/HEAD
    ref: refs/heads/main                   <c2>     reset: moving to HEAD
                                           <c2>     checkout: moving from
                                                    feat to main
                                           ... older lines not shown

  .git/refs/stash                        .git/logs/refs/stash
    <st>                                   <st>     WIP on main: <c2> c2

  Same names on both sides. Left: one value each. Right: one history each.
```

Try it 9 reads each of these files on a small repository.

Four things to notice:

- **Why `git stash` shows `reset: moving to HEAD` in HEAD's reflog.**
  `git stash push` finishes by resetting the working directory to `HEAD`,
  and that reset is recorded as a `HEAD` entry (the top line above). It is
  not an error and you did not run `git reset`. `git stash push` also
  writes `.git/ORIG_HEAD` (it holds the commit `HEAD` was on); Demo 08
  lists every command that does.
- **`HEAD`'s reflog and a branch's reflog are different files.** `HEAD`
  records every move you made, on every branch; `feat`'s file records only
  `feat`'s own changes. Switching branches writes to `HEAD`'s reflog, not
  to either branch's.
- **Deleting a branch deletes that branch's reflog, not `HEAD`'s.** After
  `git branch -D feat`, `.git/logs/refs/heads/feat` is gone, but the
  `HEAD@{N}` entries that mention `f1` remain. That is the safety net the
  recovery above relies on.
- **Reflogs are not history you can share.** They record what happened in
  this repository, on this machine, so `HEAD@{3}` differs between two
  clones of the same project while the same commit hash does not.

> **Table** — which reflog each action writes to. All rows are from
> the block above plus one `git switch main` and one `git branch -D`.

| Action | `HEAD`'s reflog | that branch's own reflog | `refs/stash`'s reflog |
|---|---|---|---|
| `git switch -c feat` | `checkout: moving from main to feat` | `feat`: `branch: Created from HEAD` | — |
| a commit on `feat` | `commit: f1` | `feat`: `commit: f1` | — |
| `git switch main` | `checkout: moving from feat to main` | nothing written | — |
| `git stash` on `main` | `reset: moving to HEAD` | nothing written | `WIP on main: <c2> c2` |
| `git branch -D feat` | unchanged | the file `logs/refs/heads/feat` is deleted | — |


> **Try it 9 — reflog files and refs: two different places for the same names** · about 7 minutes
>
> Nothing from the walkthrough is needed. A branch `feat` with one commit
> and a stash give three names to look at: `HEAD`, `feat` and `stash`.
> `<h1>`, `<h2>` stand for hashes (yours differ): the same label means the
> same commit.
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
> echo one > a
> git add a
> git commit -q -m c1
> echo two > b
> git add b
> git commit -q -m c2
> git switch -q -c feat
> echo f > f
> git add f
> git commit -q -m f1
> git switch -q main
> echo edit >> a
> git stash push -q -m "an edit"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --branches
> # <h1> f1
> # <h2> c2
> # <h3> c1
> # <h4> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h2>
> ```
>
> **Task 1 — each name has its own log file**
>
> ```bash
> find .git/logs -type f | sort
> # .git/logs/HEAD
> # .git/logs/refs/heads/feat
> # .git/logs/refs/heads/main
> # .git/logs/refs/stash
> ```
>
> *Shows:* one file for `HEAD`, one per branch that has been written to, and
> one for the stash.
>
> **Task 2 — a reflog file is a list of moves; a ref file holds one value**
>
> ```bash
> cut -f2 .git/logs/refs/heads/feat
> # branch: Created from HEAD
> # commit: f1
> git reflog show feat --format='%h %gd: %gs'
> # <h1> feat@{0}: commit: f1
> # <h2> feat@{1}: branch: Created from HEAD
> cat .git/refs/heads/feat .git/refs/stash
> # <h1>
> # <h5>
> ```
>
> *Shows:* the log lists every position `feat` has had;
> `.git/refs/heads/feat` holds only the current one.
>
> **Task 3 — `HEAD`'s reflog records every move**
>
> ```bash
> git reflog --format='%h %gd: %gs'
> # <h2> HEAD@{0}: reset: moving to HEAD
> # <h2> HEAD@{1}: checkout: moving from feat to main
> # <h1> HEAD@{2}: commit: f1
> # <h2> HEAD@{3}: checkout: moving from main to feat
> # <h2> HEAD@{4}: commit: c2
> # <h3> HEAD@{5}: commit: c1
> # <h4> HEAD@{6}: commit (initial): Initial commit
> ```
>
> *Shows:* switching branches writes to `HEAD`'s reflog, not to either
> branch's. The top line, `reset: moving to HEAD`, was written by `git stash
> push`: it finishes by resetting the working tree to `HEAD`.
>
> **Task 4 — deleting a branch deletes its reflog, not `HEAD`'s**
>
> ```bash
> git branch -D feat
> # Deleted branch feat (was <h1>).
> ls .git/logs/refs/heads
> # main
> git reflog --format='%h %gd: %gs' | grep f1
> # <h1> HEAD@{2}: commit: f1
> ```
>
> *Shows:* `.git/logs/refs/heads/feat` is gone, but `HEAD`'s entries that
> mention `f1` remain: that is the safety net the recovery in the previous
> unit relies on.
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Table** — a recap of the Part: what survives, how to get it back,
> and for how long.

| Lost thing | What still references it | Way back | Limit |
|---|---|---|---|
| Commit discarded by `reset --hard` or `amend` | HEAD's reflog entry | `git reflog`, then `git reset --hard <hash>` or `cherry-pick` | while the reflog entry lives; survives even `gc --prune=now` |
| Deleted branch | HEAD's reflog entry | `git reflog`, then `git branch <name> <hash>` | while the reflog entry lives (`gc.reflogExpireUnreachable`, default 30 days) |
| Dropped stash | nothing | the printed hash with `git stash apply <hash>`; `git fsck --lost-found` | until `gc` prunes it: two weeks, or at once with `--prune=now` |
| Untracked files removed by `git clean` | nothing: never a Git object | none | — |
| Edit to a tracked file discarded by `reset --hard` or `restore` | if staged first: nothing points at the blob it left; never staged: nothing at all | staged first: `git fsck --lost-found`; never staged: none | staged first: until `gc` prunes it (two weeks); never staged: — |

The `gc` results hold on the real clock (see the Clock note in Part 1).

---

## Part 3 — Walkthrough: Shelving, Cleaning, and Recovering in `taskflow-stash`

This walkthrough builds a fresh history in a new isolated repo. As in
Demo 08, the clock is pinned with `export` lines at each committing step
— repeat them if you resume in a new terminal.

### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/09-stashing-cleaning-reflog/src
mkdir taskflow-stash
cd taskflow-stash
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

export GIT_AUTHOR_DATE="2024-03-01T09:00:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T09:00:00+0000"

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

git log --oneline
```

**Expected:** `git init` prints `Initialized empty Git repository in
…/taskflow-stash/.git/`. The commit prints `[main (root-commit) 1e5874d]
Initial project structure` (2 files changed, 15 insertions). `git log
--oneline` lists `1e5874d Initial project structure`.

> **Black-box command:** `git init -b main` creates an empty repository
> whose first branch is named `main`. It is used here only to get one;
> the command is taught in Demo 02.

### Step 2 — Shelve mid-feature work with `git stash push`

```bash
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.done = function(id) {
  const task = this.tasks.find(t => t.id === id);
  if (task) task.done = true;
};
EOF
echo "started work" > src/wip-notes.txt
git add src/wip-notes.txt

git status -s

git stash push -m "WIP: adding done() method"

git status -s
git stash list

# Inspect the stash's structure: it is a commit with two parents,
# the base commit and a second commit for the index (staged) state.
git cat-file -p stash@{0}
```

**Expected:** `git status -s` prints `" M" src/tasks.js` and `"A " src/
wip-notes.txt`. The stash prints `Saved working directory and index state
On main: WIP: adding done() method`; the next `git status -s` prints
nothing — the tree matches HEAD. `git stash list` prints `stash@{0}: On
main: WIP: adding done() method`. `git cat-file -p stash@{0}` prints a
`tree` line, two `parent` lines, `author`/`committer` lines (`1709283600
+0000`, the pinned timestamp), and the message on its own line — see the
`git stash push` command introduction for the full text.

### Step 3 — Bring it back with `git stash pop`

```bash
git stash pop
git stash list

# Clean up the scratch file, finish the feature properly
rm src/wip-notes.txt
export GIT_AUTHOR_DATE="2024-03-01T09:30:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T09:30:00+0000"
git add -A
git commit -m "Add done() method to TaskManager"
```

**Expected:** `git stash pop` prints `On branch main`, `Changes to be
committed:` with `new file: src/wip-notes.txt`, `Changes not staged for
commit:` with `modified: src/tasks.js`, and `Dropped refs/stash@{0}
(af81e56…)`. `git stash list` then prints nothing. The commit prints
`[main 3f6c8f3] Add done() method to TaskManager` (1 file, 5 insertions).

> **Observation:** the new file `wip-notes.txt` is still staged after a
> plain `pop`, while the edit to `tasks.js` is not. A plain `pop` unstages
> edits to tracked files but cannot unstage a file Git has never tracked
> (see "One exception — newly added files" in the introduction).

> **Table** — Steps 2 and 3 as before, operation, after.
> Back-pointer: the staged-state table V6 in the `pop` introduction covers
> the general case.

| After… | HEAD | Index | Working directory | Stash list |
|---|---|---|---|---|
| Step 2, before `push` | `1e5874d` | `"A " src/wip-notes.txt` | `" M" src/tasks.js` | empty |
| Step 2, after `push` | `1e5874d` | same as HEAD | same as HEAD | `stash@{0}: On main: WIP: adding done() method` |
| Step 3, after plain `pop` | `1e5874d` | `"A " src/wip-notes.txt` (**still staged**) | `" M" src/tasks.js` | empty |


### Step 4 — Use `apply` instead of `pop` when unsure

```bash
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.remove = function(id) {
  this.tasks = this.tasks.filter(t => t.id !== id);
};
EOF
git stash push -m "WIP: adding remove() method"

git stash apply
git stash list

export GIT_AUTHOR_DATE="2024-03-01T10:00:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T10:00:00+0000"
git add -A
git commit -m "Add remove() method to TaskManager"

git stash drop
```

**Expected:** the stash prints `Saved working directory and index state
On main: WIP: adding remove() method`. `git stash apply` prints `On
branch main` and `Changes not staged for commit: modified: src/tasks.js`
— note there is no `Dropped` line. `git stash list` still shows
`stash@{0}: On main: WIP: adding remove() method`. The commit prints
`[main be2f5e8] Add remove() method to TaskManager` (1 file, 4
insertions), and the drop that follows prints `Dropped refs/stash@{0}
(c3ec6d2…)`.

> **See also** — back-pointer for Step 4: the `pop` / `apply` table V5
> in the `pop` introduction summarizes this choice.


### Step 5 — Hit a real stash conflict

```bash
# A stash whose base commit will fall behind the branch
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.clear = function() {
  this.tasks = []; // stashed variant
};
EOF
git stash push -m "modify clear - variant A"

# Meanwhile, a conflicting change lands on main
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.clear = function() {
  this.tasks = []; // committed variant
};
EOF
export GIT_AUTHOR_DATE="2024-03-01T10:30:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T10:30:00+0000"
git add -A
git commit -m "Add clear() method to TaskManager"

# Popping now conflicts, because both touched the same lines
git stash pop
git status
cat src/tasks.js

git stash list
```

**Expected:** the first stash prints `Saved working directory and index
state On main: modify clear - variant A`. The commit prints `[main
e326297] Add clear() method to TaskManager` (1 file, 4 insertions). `git
stash pop` then prints `Auto-merging src/tasks.js`, `CONFLICT (content):
Merge conflict in src/tasks.js`, `On branch main`, `Unmerged paths:` with
`both modified: src/tasks.js`, and `The stash entry is kept in case you
need it again.` `git status` repeats the unmerged-paths summary. `cat
src/tasks.js` shows the file with `<<<<<<< Updated upstream` /
`=======` / `>>>>>>> Stashed changes` markers around the two versions of
`clear()`. `git stash list` still shows `stash@{0}: On main: modify clear
- variant A`.

> **Picture** — where each side of the conflict markers comes from.

```
  <<<<<<< Updated upstream
    this.tasks = []; // committed variant    <- already on main (e326297)
  =======
    this.tasks = []; // stashed variant      <- from the stash (kept)
  >>>>>>> Stashed changes

  Edit so only the lines you want remain, delete the three marker lines,
  then `git add` the file. The stash entry stays until you drop it.
```

### Step 6 — Resolve the conflict and drop the stash

```bash
# The committed variant is correct — resolve by keeping it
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
cat >> src/tasks.js << 'EOF'
EOF
# Re-add the two earlier methods to the resolved file
python3 - << 'PYEOF'
import re
path = "src/tasks.js"
content = open(path).read()
content = content.replace(
    "module.exports = TaskManager;",
    """TaskManager.prototype.done = function(id) {
  const task = this.tasks.find(t => t.id === id);
  if (task) task.done = true;
};

TaskManager.prototype.remove = function(id) {
  this.tasks = this.tasks.filter(t => t.id !== id);
};

TaskManager.prototype.clear = function() {
  this.tasks = []; // committed variant
};

module.exports = TaskManager;"""
)
open(path, "w").write(content)
PYEOF
git add -A
git status -s

# A conflicted pop is never dropped automatically — drop it yourself
git stash drop
```

**Expected:** after writing the resolved file (the committed variant of
`clear()`, plus both earlier methods), `git status -s` prints `M
src/tasks.js`. `git stash drop` prints `Dropped refs/stash@{0}
(7d5bbe6…)` — this hash is now the *only* place that content exists; see
the "dropped stash" note in Part 1.

> **Reading note** — reading note for Step 6. The step writes the whole file
> in its resolved state instead of editing the markers by hand: the first
> heredoc recreates the file without the later methods, and the Python block
> puts both earlier methods and the committed variant of `clear()` back. The
> empty `cat >> … << 'EOF'` heredoc adds nothing.


### Step 7 — Commit the resolution

```bash
export GIT_AUTHOR_DATE="2024-03-01T11:00:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T11:00:00+0000"
git add -A
git commit -m "Resolve clear() conflict"
git log --oneline
```

**Expected:** the commit prints `[main 5021a73] Resolve clear() conflict`
(1 file changed, 2 insertions(+), 2 deletions(-)). `git log --oneline`
lists five commits: `5021a73`, `e326297`, `be2f5e8`, `3f6c8f3`, and
`1e5874d`.

> **Running state** — running state of Steps 1 to 7 (all values from the
> Expected lines above).

| Step | HEAD afterwards | Stash list | Working directory |
|---|---|---|---|
| 1 | `1e5874d` | empty | clean |
| 2 | `1e5874d` | `stash@{0}` (WIP: adding done()) | clean |
| 3 | `3f6c8f3` | empty | clean |
| 4 | `be2f5e8` | empty (applied, committed, dropped) | clean |
| 5 | `e326297` | `stash@{0}` (variant A), **kept** | conflicted: `both modified` |
| 6 | `e326297` | empty (hash `7d5bbe6…` is the only copy) | `"M " src/tasks.js` staged |
| 7 | `5021a73` | empty | clean |


### Step 8 — Include untracked files with `git stash push -u`

```bash
echo "// new module, not yet added" > src/scratch-idea.js
git status -s

git stash push -m "without -u"
git status -s
git stash drop

git stash push -u -m "with -u, includes untracked"
git status -s

git stash pop
git status -s
rm src/scratch-idea.js
```

**Expected:** `git status -s` prints `"??" src/scratch-idea.js`. `git stash
push -m "without -u"` prints `No local changes to save` — with no tracked
changes and no `-u`, there is nothing for it to stash — so the next
status still prints `"??" src/scratch-idea.js`. `git stash drop` prints
`No stash entries found.` on standard error, because nothing was actually
stashed. `git stash push -u -m "with -u, includes untracked"` prints
`Saved working directory and index state On main: with -u, includes
untracked`, and the next status prints nothing. `git stash pop` prints
`Already up to date.` (there is no tracked content to merge) followed by
`On branch main`, `Untracked files:` with `src/scratch-idea.js`, and
`Dropped refs/stash@{0} (…)`. The final status prints `"??" src/
scratch-idea.js` again.

### Step 9 — Preview and remove untracked cruft, then confirm `.gitignore`

```bash
mkdir dist
echo "compiled output" > dist/bundle.js
echo "debug output" > debug.log
mkdir empty-dir

git status -s

git clean -n
git clean -nd

git clean -f
ls

git clean -fd

echo "node_modules/" > .gitignore
git add .gitignore
export GIT_AUTHOR_DATE="2024-03-01T11:30:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T11:30:00+0000"
git commit -m "Add .gitignore for node_modules"

mkdir node_modules
echo "fake dep" > node_modules/pkg.js
echo "scratch" > scratch.txt

git clean -fd
ls

echo "scratch2" > scratch2.txt
git clean -fdx
ls
```

**Expected:** `git status -s` prints `"??" debug.log` and `"??" dist/`. `git
clean -n` prints only `Would remove debug.log` — `dist/` and `empty-dir/`
are skipped without `-d`. `git clean -nd` prints all three: `Would remove
debug.log`, `Would remove dist/`, `Would remove empty-dir/`. `git clean
-f` prints `Removing debug.log`; the `ls` that follows still lists `dist`
and `empty-dir` — `-f` alone never touches directories. `git clean -fd`
prints `Removing dist/` and `Removing empty-dir/`. The `.gitignore`
commit prints `[main 6c69058] Add .gitignore for node_modules` (1 file,
1 insertion, `create mode`). After creating `node_modules/pkg.js` and
`scratch.txt`, `git clean -fd` prints only `Removing scratch.txt` — the
following `ls` still lists `node_modules`, respected by `.gitignore`.
`git clean -fdx` then prints `Removing node_modules/` and `Removing
scratch2.txt`.

> **See also** — back-pointer for Step 9: the `clean` questions V7 in
> the `clean` introduction explain why `dist/` needed `-d` and
> `node_modules/` needed `-fdx`.


### Step 10 — Delete a branch and confirm it vanishes from `--all`

```bash
git checkout -b feature/reporting
cat > src/report.js << 'EOF'
function generateReport(tasks) {
  return tasks.filter(t => t.done).length + ' of ' + tasks.length + ' done';
}
module.exports = { generateReport };
EOF
git add -A
export GIT_AUTHOR_DATE="2024-03-01T12:00:00+0000" \
       GIT_COMMITTER_DATE="2024-03-01T12:00:00+0000"
git commit -m "Add basic reporting"
git log --oneline -1

git checkout main

# A branch with unmerged work refuses a plain delete
git branch -d feature/reporting

git branch -D feature/reporting

git log --oneline --all
```

> **Black-box command:** `git checkout -b <name>` creates and switches to
> a new branch in one step. It is used here only to build the scenario;
> `git switch` and branch mechanics are Demo 10's subject.

**Expected:** `git checkout -b feature/reporting` prints `Switched to a
new branch 'feature/reporting'`. The commit prints `[feature/reporting
6a69b85] Add basic reporting` (1 file, 4 insertions, `create mode`).
`git checkout main` prints `Switched to branch 'main'`. `git branch -d
feature/reporting` (lowercase) fails: `error: the branch
'feature/reporting' is not fully merged` and a `hint:` line to use `-D`
(Git 2.43.0 printed the advice without the `hint:` prefix). `git
branch -D feature/reporting` prints `Deleted branch feature/reporting
(was 6a69b85).` `git log --oneline --all` then lists six commits —
`6a69b85` is not among them.

### Step 11 — Recover the branch via the reflog

```bash
git reflog -6

git branch feature/reporting 6a69b85
git show feature/reporting:src/report.js
```

**Expected:** `git reflog -6` lists, newest first: `6c69058 HEAD@{0}:
checkout: moving from feature/reporting to main`, `6a69b85 HEAD@{1}:
commit: Add basic reporting`, `6c69058 HEAD@{2}: checkout: moving from
main to feature/reporting`, `6c69058 HEAD@{3}: commit: Add .gitignore for
node_modules`, `5021a73 HEAD@{4}: reset: moving to HEAD`, and `5021a73
HEAD@{5}: commit: Resolve clear() conflict`. `git branch feature/
reporting 6a69b85` prints nothing — the branch now exists again. `git
show feature/reporting:src/report.js` prints the file's three lines in
full, confirming the recovery.

> **Picture** — how to read the reflog output, then what the delete and
> the recovery did to the refs.

```
  git reflog -6  (newest first; decorations omitted)

  6c69058 HEAD@{0}: checkout: moving from feature/reporting to main
  6a69b85 HEAD@{1}: commit: Add basic reporting      <- the commit you need
  6c69058 HEAD@{2}: checkout: moving from main to feature/reporting
  6c69058 HEAD@{3}: commit: Add .gitignore for node_modules
  5021a73 HEAD@{4}: reset: moving to HEAD
  5021a73 HEAD@{5}: commit: Resolve clear() conflict

  Read it as: hash · position · what HEAD did. Copy the hash on the line
  that says commit: Add basic reporting, then give it a new branch name.
```

```
  BEFORE  git branch -D               AFTER  git branch -D
  ───────────────────────────         ──────────────────────────────────────
  HEAD ──▶ main ──▶ 6c69058           HEAD ──▶ main ──▶ 6c69058
  feature/reporting ──▶ 6a69b85       feature/reporting   (ref deleted)

  6c69058 ◀── 6a69b85      (6a69b85's parent is 6c69058)

  After the delete, only the reflog entry HEAD@{1} still names 6a69b85:
  git log --all no longer reaches it, git reflog does.

  THEN  git branch feature/reporting 6a69b85
  feature/reporting ──▶ 6a69b85    (a new ref; the commit never left)
```

### Step 12 — Verify final state

```bash
git checkout main
git status

git branch

git log --oneline
```

**Expected:** `git status` prints `On branch main` and `nothing to
commit, working tree clean`. `git branch` lists `feature/reporting` and
`* main`. `git log --oneline` lists six commits ending `1e5874d Initial
project structure`.

> **Running state** — running state of Steps 8 to 12 (all values from the
> Expected lines above).

| Step | HEAD afterwards | Stash list | Working directory |
|---|---|---|---|
| 8 | `5021a73` | empty | clean (the scratch file was removed at the end of the step) |
| 9 | `6c69058` | empty | clean (`debug.log`, `dist/`, `scratch*.txt` removed) |
| 10 | `6c69058` (on `main`) | empty | clean; `feature/reporting` created at `6a69b85`, then deleted |
| 11 | `6c69058` | empty | clean; `feature/reporting` recreated at `6a69b85` |
| 12 | `6c69058` | empty | clean |


---

## Part 4 — Decision Guide: Stash, Clean, or Reflog?

> **Picture** — the same choices as the table below, as a route, now
> including the cases with no way back. Use the table for the reason behind
> each command.

```
  What is the situation?

  ├─ Work I can't commit yet, want it out of the way
  │   ├─ includes a new file I never `git add`ed ──▶ git stash push -u
  │   ├─ only some files ──▶ git stash push -- <path>
  │   └─ all tracked changes ──▶ git stash push -m "message"
  ├─ I want the stash back
  │   ├─ sure it applies cleanly ──▶ git stash pop
  │   ├─ not sure ──▶ git stash apply, check, then git stash drop
  │   └─ commits since would conflict ──▶ git stash branch <name>
  ├─ Untracked junk ──▶ git clean -nd, then git clean -fd (-fdx: ignored too)
  └─ Something looks lost
      ├─ commit gone after reset or amend ──▶ git reflog, then
      │      git reset --hard <hash> or cherry-pick
      ├─ branch deleted ──▶ git reflog, then git branch <name> <hash>
      ├─ stash dropped ──▶ git stash apply <hash>; fsck --lost-found if lost
      ├─ ✗ untracked files removed by git clean ──▶ no way back
      │      (never a Git object)
      └─ ✗ edits never staged, discarded by reset --hard or restore
             ──▶ no way back (Demo 06, Demo 08); if you had staged the
                 edit first: git fsck --lost-found lists the blob
```

| Symptom / Goal | Command | Why this one |
|---|---|---|
| Shelve everything you're working on and get back to a clean tree | `git stash push -m "message"` | Staged and unstaged tracked changes, gone from the working directory, fully preserved |
| Shelve a new file you haven't `git add`ed yet | `git stash push -u` | Plain `push` skips untracked files entirely |
| Shelve only one file's changes, leave the rest alone | `git stash push -- <path>` | Scopes the stash to specific paths |
| Bring a stash back and you're confident it applies cleanly | `git stash pop` | Reapplies and removes the entry in one step |
| Bring a stash back but you're not sure it's conflict-free | `git stash apply`, confirm, then `git stash drop` | Never loses the stash if the apply goes wrong |
| A stash would conflict with commits made since it was created | `git stash branch <name>` | Starts a new branch where the stash's base commit was, avoiding the conflict entirely |
| Clear out build output, logs, or other junk before a fresh build | `git clean -nd` to preview, then `git clean -fd` | Removes untracked files and directories; respects `.gitignore` |
| Clear out `.gitignore`'d content too (e.g. `node_modules/`) | `git clean -fdx` | The only mode that also removes ignored paths |
| A `reset --hard` or `amend` discarded a commit you need | `git reflog`, then `git reset --hard <hash>` or `cherry-pick` | Demo 08 — HEAD's reflog still references it |
| A branch was deleted and its commits seem gone | `git reflog`, then `git branch <name> <hash>` | `--all` shows only existing refs; the reflog shows where HEAD has been, regardless |
| You dropped a stash and need it back | `git stash apply <hash>`, using the hash `drop` printed; `git fsck --lost-found` if you lost it | No reflog backstop; works until `gc` prunes the object |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# STASH
# ─────────────────────────────────────────────────────
git stash push -m "message"      # shelve staged + unstaged tracked changes
git stash push -u -m "message"   # also include untracked files
git stash push -- <path>         # shelve changes to one path only
git stash list                   # show all stash entries
git stash pop                    # reapply + remove (only removed if clean)
git stash apply                  # reapply, keep the entry regardless
git stash apply stash@{N}        # reapply a specific (not most recent) stash
git stash drop                   # remove an entry without applying it
git stash drop stash@{N}         # remove a specific entry
git stash branch <name>          # new branch at stash base + apply

# ─────────────────────────────────────────────────────
# CLEAN
# ─────────────────────────────────────────────────────
git clean -n                     # dry run — untracked files only
git clean -nd                    # dry run — files AND directories
git clean -f                     # remove untracked files (not directories)
git clean -fd                    # remove untracked files AND directories
git clean -fdx                   # also remove .gitignore'd content

# ─────────────────────────────────────────────────────
# REFLOG — GENERAL SAFETY NET
# ─────────────────────────────────────────────────────
git reflog                       # every commit HEAD has pointed to
git log --oneline --all          # reachable from EXISTING refs only
git branch -d <name>             # delete a branch — refuses if unmerged
git branch -D <name>             # force-delete a branch, even if unmerged
git branch <name> <hash>         # recreate a branch at a recovered commit
git reflog show <branch>         # one branch's own reflog
git reflog show refs/stash       # the stash's reflog (= git stash list)
cat .git/logs/HEAD               # HEAD's reflog, one line per move
```

---

## What You Learned

- ✅ Shelved and restored work with `git stash push` / `pop`, and told
  `pop` and `apply` apart by watching a stash stay listed after `apply`
- ✅ Hit a real stash conflict, read its "Updated upstream" / "Stashed
  changes" markers, and confirmed a conflicted `pop` never auto-drops
- ✅ Used `git stash branch` to sidestep a conflict by starting a new
  branch where the stash's base commit was
- ✅ Learned that a dropped stash has no reflog backstop — unlike a
  `reset`-discarded commit, it survives only as an unreachable object,
  findable by its printed hash or `git fsck --lost-found` until `gc`
  prunes it
- ✅ Previewed and removed untracked files and directories with `git
  clean`, and confirmed it respects `.gitignore` unless `-x` is added
- ✅ Recovered a deleted branch through the reflog, after confirming
  `git log --all` had nothing left to show for it
- ✅ Told a ref (one current value) from its reflog (that ref's history),
  found each on disk, and read a stash's `^2` and `^3` parents

---

## Key Takeaways

1. **`git stash push` shelves staged and unstaged changes to tracked files, but skips untracked files unless `-u` is given.** A new untracked file survives a plain `git stash push`: `git stash push -m "without -u"` even prints `No local changes to save` when that untracked file is the only thing present (Try it 2). This is the single most common stash surprise — always check `git status` after stashing if you expected a clean working directory.

2. **`git stash pop` only removes the stash entry on a clean apply — a conflicted pop leaves the entry in place.** This is a deliberate safety behavior, not a bug: Git prints "The stash entry is kept in case you need it again" specifically so a conflict never costs you the shelved work. Resolve the conflict, then `git stash drop` manually.

3. **`git stash apply` is the safer default whenever a clean pop isn't guaranteed.** It reapplies the stash without ever touching the stash list — dropping becomes a separate, deliberate step you take only after confirming everything is correct. `pop` is convenient when you're already confident; `apply` costs nothing extra when you're not.

4. **A dropped stash has no reflog backstop, unlike a `reset`-discarded commit.** Both are commit objects that survive briefly after becoming unreachable, but `reset` leaves the commit referenced by HEAD's own reflog, while dropping a stash removes `refs/stash`'s reflog entry at the same time. `git gc --prune=now` deletes a just-dropped stash's object outright, while the same test on a `reset`-discarded commit leaves it recoverable (Try it 5). A plain `git gc` keeps the dropped stash (default `gc.pruneExpire` is two weeks), and `git fsck --lost-found` still listed it as a dangling commit. The hash `git stash drop` prints is the quickest way back — save it.

5. **`git clean` never touches tracked files, and ignores whole untracked directories unless `-d` is given.** `git clean -n` (no `-d`) does not even list an untracked directory (it still lists untracked files inside tracked directories like `src/`), and `git clean -f` (no `-d`) leaves untracked directories on disk entirely untouched (Try it 7). `clean.requireForce` also refuses to run at all without `-n`, `-i`, or `-f` — one of the few Git safety defaults that blocks a destructive command outright rather than just warning.

6. **Files removed by `git clean` have no reflog recovery path at all.** Unlike commits discarded by `reset --hard` or `amend`, or even a dropped stash (recoverable briefly by its printed hash), untracked files were never written as Git objects in the first place — there is nothing for any Git mechanism to remember. Always run `git clean -n` (or `-nd`) before adding `-f`.

7. **The reflog tracks where HEAD has pointed, independent of whether any ref still exists — this recovers deleted branches, not just discarded commits.** `git log --oneline --all` shows nothing for a deleted branch's commit (no ref points to it), while `git reflog` still lists it as `HEAD@{1}` (Try it 8). Recreating a branch at that recovered hash restored it completely. This works while the reflog entry exists (`gc.reflogExpireUnreachable`, default 30 days); after that, `git gc` can remove the object.

8. **A ref holds one current value; its reflog holds that ref's history, in a different file.** `.git/refs/heads/feat` holds one hash, while `.git/logs/refs/heads/feat` holds one line per move (Try it 9). `HEAD`, each branch and `refs/stash` each have their own reflog, tags have none, and `git branch -D` deletes the branch's reflog but not `HEAD`'s.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git stash push -m "msg"` | Shelve staged + unstaged changes to tracked files |
| `git stash push -u -m "msg"` | Also shelve untracked files |
| `git stash push -- <path>` | Shelve changes to one path only |
| `git stash list` | Show all stash entries — `stash@{0}` is always most recent |
| `git stash pop` | Reapply the most recent stash; drops it only on a clean apply |
| `git stash apply` | Reapply the most recent stash; never drops it |
| `git stash apply stash@{N}` | Reapply a specific, not-most-recent stash |
| `git stash drop` | Remove an entry; prints the hash you need to recover it |
| `git fsck --lost-found` | List dangling commits, e.g. a dropped stash whose hash you lost |
| `git stash branch <name>` | New branch at the stash's original commit, then apply |
| `git clean -n` / `-nd` | Preview removal — files only / files and directories |
| `git clean -f` / `-fd` | Remove untracked files / files and directories |
| `git clean -fdx` | Also remove content matched by `.gitignore` |
| `git branch -d <name>` | Delete a branch — refuses if unmerged |
| `git branch -D <name>` | Force-delete a branch, even if unmerged |
| `git branch <name> <hash>` | Recreate a branch at a recovered commit |
| `git reflog` | Every commit HEAD has pointed to, on any branch |
| `git log --oneline --all` | Everything reachable from refs that exist right now |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git stash pop` says "No stash entries found." | Stash list is already empty | `git stash list` to confirm; nothing to pop |
| After a plain `git stash pop`, a new file is still staged but the edited files are not | A plain `pop` unstages edits to tracked files; a new file can only come back by being added again | Expected. `git restore --staged <file>` to unstage it; `git stash pop --index` to bring everything back staged |
| Stashed changes came back missing a new file | The file was untracked and `-u` wasn't used when stashing | Re-do with `git stash push -u`; check `git status` immediately after any stash |
| `git stash push -m "…"` printed "No local changes to save" | The only change present was an untracked file and `-u` was not given | Add `-u`, or check `git status` first to see what actually qualifies |
| `git stash pop` conflicts and you're not sure the stash is still safe | This is expected — a conflicted pop is never auto-dropped | `git stash list` to confirm it's still there; resolve the conflict, then `git stash drop` manually |
| `git clean -fd` didn't remove a folder you expected gone | The folder (or its contents) matched `.gitignore` | Add `-x` to also remove ignored content — but confirm with `git clean -ndx` first |
| `git clean` refuses to run with just `-d` | `clean.requireForce` defaults to true | Add `-f` (or `-n` to preview, or `-i` for interactive mode) |
| A branch was deleted and seems permanently gone | The branch ref was removed, but the commit object may still exist | `git reflog` to find the commit hash, then `git branch <name> <hash>` to recreate it — works until the reflog entry expires (30 days by default) and `git gc` prunes the object |
| A dropped stash needs to come back and the hash wasn't saved | Nothing references it any more — dropping removed `refs/stash`'s own reflog entry too | `git fsck --lost-found` lists it as a dangling commit; then `git stash apply <hash>`. Works until `gc` prunes it (two weeks by default, at once with `--prune=now`) |
| `git branch -d <name>` refuses with "not fully merged" | The branch has commits that don't exist on the branch you're merging into | Merge it first, or use `-D` to force the delete if you're sure |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/09-stashing-cleaning-reflog/src/break-fix
cd ~/git-mastery-labs/09-stashing-cleaning-reflog/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "line1" > app.js
git add -A
git commit -m "Initial commit"
```

Now run each broken command, diagnose the error from the output alone,
and fix it. No looking anything up.

```bash
# Command 1 — shelve an in-progress change, including a new file you
# just created, in one step
echo "line2" >> app.js
echo "new helper" > helper.js
git stash push -m "WIP"

# Command 2 — you stashed twice, and pop the wrong one by habit
echo "change A" >> app.js
git stash push -m "change A"
echo "change B" >> app.js
git stash push -m "change B"
git stash pop
git stash pop

# Command 3 — clear out build artifacts before a fresh build
mkdir build
echo "old build output" > build/out.js
echo "leftover.tmp" > leftover.tmp
git clean -d

# Command 4 — a teammate says a branch "disappeared" after they ran
# git branch -D by mistake; they ask if it's gone for good
git checkout -b feature/temp
echo "important work" > important.js
git add -A
git commit -m "Important work"
git checkout main
git branch -D feature/temp
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — `git stash push -m "WIP"` (forgot `-u`, silently skips the new file)**

This does not error. `git status -s` after the stash still shows
`"??" helper.js` — the new file was never included, because `-u` wasn't
given. The working directory looks "mostly" clean, which is exactly the
trap: nothing warns you that a file was left behind.

Fix: `git stash pop` to restore what was stashed, then redo with
`git stash push -u -m "WIP"`.

---

**Error 2 — two stashes, popped without checking which is which**

This does not error on the first `pop` — but it's worth tracing exactly
what happens. `git stash pop` always operates on `stash@{0}`, the MOST
RECENT entry — here, "change B." The first `pop` reapplies "change B"
and removes it. The second `pop` then reapplies "change A" (now
`stash@{0}`) on top. If both changes touch the same lines, the second
pop is likely to conflict, since it's applying on top of content that
already includes the first stash's change rather than the original HEAD
state.

This isn't a broken command — it's a sequencing assumption. `git stash
list` before popping anything would have shown both entries and let you
choose deliberately with `git stash pop stash@{1}` if "change A" was
actually needed first.

Fix: always run `git stash list` before popping when more than one entry
exists, and target a specific entry with `stash@{N}` rather than
assuming `stash@{0}` is the one you want.

---

**Error 3 — `git clean -d` (missing `-f`, refuses to run)**

Git returns:
```
fatal: clean.requireForce is true and -f not given: refusing to clean
```

This is not a bug — `clean.requireForce` is a deliberate safety default
specifically preventing an accidental destructive run.

Fix: `git clean -fd` (after previewing with `git clean -nd` first).

---

**Error 4 — "is a deleted branch gone for good?" (conceptual, not a
broken command)**

No — not immediately. `git branch -D` only removes the branch ref; the
commit object the branch pointed to is still in `.git/objects/` and is
still listed in `git reflog` (as a `commit:` entry from when it was
HEAD), even though `git log --oneline --all` no longer shows it (nothing
currently references it). Recovery: `git reflog` to find the commit
hash, then `git branch <name> <hash>` to recreate the branch pointing at
it. While that reflog entry exists (30 days by default for commits no branch
reaches), `git gc` will not remove the object — unlike a dropped stash,
which nothing protects.

</details>

---

## Interview Prep

**Q1. What's the practical difference between `git stash pop` and `git stash apply`, and when would you choose one over the other?**
Both reapply a stash's changes to the working directory and index the same way. The difference is what happens to the stash entry afterward: `pop` removes it from the stash list, but only if the apply succeeded cleanly — a conflicted pop leaves the entry in place as a safety net. `apply` never removes the entry regardless of outcome; dropping is always a separate, deliberate step. In practice, `apply` is the better default whenever there's any real chance of a conflict — for example, applying an older stash after other commits have landed — because it guarantees the stash is still there as a backup even if the apply doesn't go as expected. `pop` is fine, and more convenient, when you're confident the apply will be clean.

**Q2. A colleague ran `git branch -D` on a branch that had unmerged work, then panicked. Walk through what's actually recoverable and what isn't.**
The `-D` flag force-deletes a branch even if it's not merged into anything else — Git warns about this with the plain `-d` flag but `-D` skips that check entirely. Deleting the branch only removes the ref; it does not touch the commit objects those commits created, which still exist in `.git/objects/`. The recovery path is `git reflog`, which records every commit HEAD pointed to while that branch was checked out, independent of whether a branch ref still exists — `git log --oneline --all` won't show it (nothing currently references it), but `git reflog` will. Once the commit hash is found, `git branch <name> <hash>` recreates the branch exactly where it was. The caveat: the reflog entry expires (30 days by default for commits no branch reaches), after which `git gc` can clean the object up — it is not a substitute for actually checking work in before deleting a branch.

**Q3. Why does `git clean` have a `clean.requireForce` safety setting when other destructive commands like `git reset --hard` don't require an equivalent flag?**
`git reset --hard` and `git stash drop` both discard content that is, in most cases, still recoverable immediately afterward — a `reset`-discarded commit stays in HEAD's reflog, and a dropped stash's hash is printed right there in the output. `git clean` is different: it targets untracked files specifically, which by definition were never written as Git objects and have no reflog entry, no stash backup, nothing. Once removed, there is no Git-native way to get them back. `clean.requireForce` exists because this is the one command in the daily toolkit with a real permanent-deletion risk and zero built-in recovery path — the flag exists to force a deliberate, explicit choice rather than let a routine `git clean -d` (perhaps run out of habit or a copy-pasted alias) delete something valuable by accident.

**Q4. What's actually stored when you run `git stash push`, and why does dropping a stash behave differently from discarding a commit with `reset --hard`?**
`git stash push` creates a special commit (with a base parent and a second parent representing the index state, plus a third if `-u` was used) under `refs/stash`, then resets the working directory and index to match HEAD. Because it's an actual commit object, dropping a stash and discarding a commit with `reset` look similar at first — neither deletes the object outright. But they differ in what still references the object afterward: `reset` leaves the discarded commit in HEAD's own reflog, which survives even an explicit `git gc --prune=now`; dropping a stash removes `refs/stash`'s reflog entry at the same moment it removes the list entry, so nothing references the object at all. The hash `git stash drop` prints is the only pointer left to that content, and the object survives only until `gc` prunes unreachable objects — two weeks by default, immediately with `--prune=now`. If the hash was not saved, `git fsck --lost-found` can still list the dangling commit during that window.

**Q5. Someone stashed changes with `git stash push`, then later ran `git stash push -u` on a different set of changes, and now `git stash pop` brought back the wrong thing. What happened?**
`git stash pop` (with no argument) always operates on `stash@{0}` — the single most recently created stash entry — regardless of which one the person is currently thinking about. If two stash operations happened without popping in between, there are now two entries: `stash@{0}` (the most recent) and `stash@{1}` (the older one). Popping without checking `git stash list` first pops whichever is currently `stash@{0}` — likely the second, more recent one — not necessarily the one the person has in mind. The fix going forward is to run `git stash list` before popping whenever more than one entry might exist, and to target a specific entry explicitly with `git stash pop stash@{N}` rather than relying on the implicit "most recent" default.

---

## What's Next

**Section 2 is complete.** Before Section 3 begins, a milestone document
(`section-2-milestone.md`) consolidates Cold Recall, a Hands-On
Practical, a Command Quiz, and Pass Criteria across Demos 06–09.

**Next: Demo 10 — Branches: How They Work Internally.**
This demo used `git checkout -b` as a black box to build a scenario;
Demo 10 is where branches themselves become the subject, and opens
Section 3. It covers `git branch` for creating, renaming, and deleting
branches; `git switch -c`, the modern replacement for `checkout -b`; what
a branch actually is — a movable pointer to a commit, nothing more; and
reachability — `git merge-base`, `git branch --contains`, `--merged`, and
`--no-merged` — including a re-run of this demo's own deleted-branch
recovery, read through the reachability lens.

Following that: Demo 11 covers `HEAD` and detached HEAD state in
full, and Section 3 ends with the GUI tooling demos, 12a–12c.

---

## References

| Topic | Resource |
|---|---|
| git-stash documentation | https://git-scm.com/docs/git-stash |
| git-clean documentation | https://git-scm.com/docs/git-clean |
| git-reflog documentation | https://git-scm.com/docs/git-reflog |
| git-branch documentation | https://git-scm.com/docs/git-branch |
| Pro Git — Stashing and Cleaning | https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning |
| Pro Git — Data Recovery | https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery |

---

## Appendix — Anki Cards

**09-stashing-cleaning-reflog-anki.csv:**

```
#deck:git-mastery-labs::Section 2 - Core Daily Workflow::09-stashing-cleaning-reflog
#separator:Comma
#columns:Front,Back,Tags
"You run git stash push to shelve a modified tracked file, but you also had a new untracked file you wanted included. What happened to it?","Nothing was done to it — git stash push skips untracked files by default. It remains in the working directory exactly as it was, still showing as untracked in git status. To include untracked files in the stash, use git stash push -u.","demo09 stash stash-push untracked"
"What is the key difference between git stash pop and git stash apply?","Both reapply a stash's changes the same way. git stash pop additionally removes the stash entry from the list, but ONLY if the apply completes without conflict — a conflicted pop leaves the entry in place. git stash apply never removes the entry regardless of outcome; dropping is always a separate, deliberate step (git stash drop).","demo09 stash pop apply difference"
"A git stash pop results in a merge conflict. Is the stash entry removed from the list?","No. Git only drops a stash entry on a clean, conflict-free pop. A conflicted pop prints 'The stash entry is kept in case you need it again' and leaves it in git stash list. Resolve the conflict, then run git stash drop manually to remove it.","demo09 stash pop conflict safety"
"You ran git stash drop and want the dropped stash back. Is this possible?","For a limited time. Dropping removes the entry from the stash list and from refs/stash's reflog, so nothing references the commit, but the object stays until git gc prunes it: two weeks by default (gc.pruneExpire), or at once with git gc --prune=now. git stash apply <hash> works with the hash that drop printed. Unlike a reset-discarded commit, HEAD's reflog does not protect it.","demo09 stash drop recovery"
"Why would you use git stash branch instead of a plain git stash pop or apply?","When commits made since the stash was created touch the same lines the stash touches, applying directly to the current branch tip is likely to conflict. git stash branch <name> creates a new branch at the commit that was HEAD when the stash was made — before those later commits existed — then applies the stash there, avoiding the conflict entirely rather than resolving it.","demo09 stash stash-branch conflict-avoidance"
"git clean -n shows only one untracked file, but git clean -nd shows that file plus two directories. Why the difference?","Without -d, git clean skips every directory that holds nothing tracked, and lists only untracked files (including those inside tracked directories such as src/). Adding -d includes those whole directories, shown as one entry such as dist/ rather than file by file, in the preview and in the removal.","demo09 clean dry-run directories"
"git clean -f removed one file but left two untracked directories completely alone. Why?","-f alone only removes untracked FILES. Untracked directories are never touched unless -d is also given. git clean -fd removes both untracked files and untracked directories.","demo09 clean scope directories"
"Running git clean -d with no other flags fails immediately. What causes this, and how do you fix it?","clean.requireForce defaults to true, so git clean refuses to run unless -n (dry run), -i (interactive), or -f (force) is explicitly given. This is a deliberate safety default. Fix: add -f (after previewing with -n or -nd first).","demo09 clean requireforce safety"
"A directory in your project matches an entry in .gitignore. Does git clean -fd remove it?","No — git clean respects .gitignore by default, the same way git status does. Files and directories matched by .gitignore survive a plain -fd run. To also remove ignored content (e.g. clearing out node_modules/), add -x: git clean -fdx.","demo09 clean gitignore ignored-files"
"A teammate ran git branch -D on a branch with unmerged commits. Is that work permanently lost?","Not immediately. -D force-deletes the branch ref, but the commit objects those commits created still exist in .git/objects/. git log --oneline --all won't show them (no ref points there), but git reflog still lists them, since it tracks every commit HEAD has pointed to regardless of current refs. Recreate the branch with git branch <name> <hash> using the hash found in the reflog. Because HEAD's own reflog references the commit, this survives even an explicit git gc --prune=now, the same protection a reset-discarded commit gets.","demo09 reflog deleted-branch recovery"
"What is the key difference between what git reflog shows and what git log --oneline --all shows?","git log --all shows every commit reachable from an EXISTING ref (branch or tag) right now. git reflog shows every commit HEAD has pointed to over time, regardless of whether any ref currently points there — including commits on branches that have since been deleted. This is why reflog can recover a deleted branch's commits when --all shows nothing for them.","demo09 reflog log-all difference"
"Untracked files removed by git clean -f have no reflog recovery path. Why not, when a reset-discarded commit and a dropped stash both have at least some recovery window?","A reset-discarded commit and a dropped stash were both written as real Git commit objects at some point, so something can still point to them briefly (HEAD's reflog for reset; the printed hash for a dropped stash). Untracked files removed by git clean were never staged, committed, or stashed — they were never written as a Git object in the first place, so there is nothing for the reflog, a printed hash, or any Git mechanism to reference or recover.","demo09 clean reflog no-recovery untracked"
"You stage a change, run git stash, then git stash pop. Is the change still staged? What restores that?","No: a plain pop (or apply) restores an edit or a deletion of a tracked file as an unstaged change; git stash pop --index (or apply --index) restores the staged state as well. Exception: a new file you added but never committed stays staged after a plain pop. M  becomes  M after a plain pop, A  stays A .","demo09 stash pop index staged"
"Why does a dropped stash have a weaker recovery guarantee than a commit discarded by git reset --hard?","git reset leaves the discarded commit referenced by HEAD's own reflog, so it survives even an explicit git gc --prune=now. A dropped stash is referenced by nothing, so git gc --prune=now deletes it at once and a plain git gc deletes it after two weeks (gc.pruneExpire). Until then the printed hash, or git fsck --lost-found, can find it.","demo09 stash drop reset reflog comparison"
"A stash entry inspected with git cat-file -p shows two parent lines. What does the second parent represent, and what changes if the stash included untracked files with -u?","The first parent is the base commit (HEAD at stash time); the second parent is a commit of the index: a full snapshot of the tracked files with only the staged edits applied (unstaged edits are not in it). The stash commit itself holds the working-directory state of all tracked files, staged and unstaged. The extra parent is what lets pop --index restore the staging. If -u was used, a third parent is added, holding the untracked files that were included.","demo09 stash cat-file parents structure"
"You dropped a stash and did not save the hash. How can you still find it?","Run git fsck --lost-found. It lists unreachable commits as dangling commit <hash>, and a dropped stash shows up that way. Then run git stash apply <hash>. This works only until git gc prunes the object: two weeks by default, or immediately after git gc --prune=now.","demo09 stash drop fsck recovery"
"Why is it stash@{0} but HEAD~1? What is the difference between @{N} and ~N?","~N and ^ walk the commit graph (parents): HEAD~1 is the parent of HEAD. @{N} walks the reflog of one ref, the local log of where it pointed: stash@{1} is the previous stash, HEAD@{1} is where HEAD was one move ago, and @{-1} is the previous branch. Stashes are not parents of each other, so stash~1 is the commit the stash was made on, not the older stash. Reflogs are local and expire; ~N is the same on every machine.","demo09 stash reflog revision syntax"
"git clean -n lists src/notes.tmp but not dist/bundle.js. Why, and what changes with -d?","src/ is a tracked directory, so untracked files inside it are listed at any depth. dist/ holds nothing tracked, so without -d the whole directory is skipped. With -d it is listed as one entry, dist/, not file by file.","demo09 clean dry-run tracked directory"
"A ref and a reflog both exist for main. What does each hold, and where is each stored?","The ref holds one value, where main points now: .git/refs/heads/main (or .git/packed-refs after gc). The reflog holds the history of that value, one line per move: .git/logs/refs/heads/main. HEAD has its own pair: .git/HEAD and .git/logs/HEAD.","demo09 ref reflog storage"
"You delete a branch with git branch -D. Which reflog file disappears, and which keeps the commit findable?","The branch's own reflog, .git/logs/refs/heads/<name>, is deleted. HEAD's reflog (.git/logs/HEAD) keeps its entries, so git reflog still shows the commit and you can recreate the branch at its hash.","demo09 reflog branch delete"
"A stash was made with git stash push -u. Which revision names its third parent, and what does that commit contain?","stash@{0}^3. It holds a tree with only the untracked files and is described as 'untracked files on <branch>'. ^1 is the commit the stash was made on and ^2 is the index commit. Without -u there is no third parent.","demo09 stash parents untracked"
```

---

## Appendix — Quiz

**09-stashing-cleaning-reflog-quiz.md:**

````markdown
# Quiz — Demo 09: Stashing, Cleaning & The Reflog

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 2 milestone.

---

**Q1.** `git cat-file -p stash@{0}` shows two `parent` lines, unlike a
normal commit's one. What does the second parent represent?

- A) The base commit (what HEAD was) and a second parent capturing the index state at stash time
- B) A pointer to the previous stash entry in the list
- C) The stash entry always has two independent, unrelated commits merged together
- D) The stash entry has no parents at all — this is a decoding error

<details>
<summary>Answer</summary>

**A** — a stash entry has a base parent (HEAD at stash
time) and a second parent that is a commit of the index (the staged state: a
full snapshot with only the staged edits applied). The stash commit itself holds the working-directory state of all
tracked files, staged and unstaged. The extra parent is what lets
`git stash pop --index` restore the staging. A third parent is added when
`-u` includes untracked files.

</details>

---

**Q2.** During a `git stash pop` conflict, the conflict markers read
"Updated upstream" / "Stashed changes" instead of branch names. Why?

- A) This indicates the stash was created on a different machine
- B) It's an error indicating the stash is corrupted
- C) These labels only appear when `git pull` triggered the conflict
- D) Stash conflicts use different labels than a normal merge conflict, since there's no second branch involved — but the resolution process is otherwise identical

<details>
<summary>Answer</summary>

**D** — a stash conflict isn't between two branches, so
Git can't label the sides with branch names — "Updated upstream" and
"Stashed changes" are the generic labels used instead. Resolution is the
same as any conflict: edit to the correct content, `git add`, then
finish the operation.

</details>

---

**Q3.** `git branch -d feature-x` (lowercase) is run on a branch with
commits not merged anywhere else. What happens?

- A) It force-deletes anyway, same as `-D`
- B) It refuses with an error and suggests using `-D` if you're sure
- C) It silently stashes the unmerged commits first
- D) It only deletes the branch's local tracking reference, not the branch itself

<details>
<summary>Answer</summary>

**B** — `error: the branch 'feature-x' is not fully merged`, followed by a
`hint:` line saying to run `git branch -D feature-x`. Lowercase `-d` is the safety-checked form; `-D` is the
explicit override.

</details>

---

**Q4.** After two `git stash push` calls without popping in between,
which entry does a bare `git stash pop` (no argument) operate on?

- A) The oldest entry, `stash@{1}`
- B) Both entries at once
- C) The most recent entry, `stash@{0}`
- D) It requires you to specify one — bare `pop` fails

<details>
<summary>Answer</summary>

**C** — `stash@{0}` always refers to the most recently created entry. A
bare `pop` or `apply` with no argument always targets it — not
necessarily the one you're currently thinking about if more than one
stash exists. Check `git stash list` first when in doubt.

</details>

---

**Q5.** A commit discarded by `git reset --hard` and a stash entry
removed by `git stash drop` both leave the underlying object briefly
recoverable. What is the key difference in how durable that recovery is?

- A) A `reset`-discarded commit stays referenced by HEAD's own reflog and survives even `git gc --prune=now`; a dropped stash's reflog entry is removed at the same time, so nothing references it and `git gc --prune=now` deletes it
- B) There is no difference — both are governed by `gc.pruneExpire` alone
- C) A dropped stash is always safer, since Git prints its hash
- D) Neither survives any `git gc` run, prune or not

<details>
<summary>Answer</summary>

**A** — `git gc --prune=now` right after a stash drop
deleted the object, while a plain `git gc` kept it for the default two
weeks. The same `--prune=now` test on a `reset`-discarded commit left it
recoverable, because HEAD's reflog still referenced it.

</details>

---

**Q6.** In `git stash list` output like `stash@{0}: On main: WIP: adding
done() method`, what does `{0}` indicate?

- A) The stash's commit hash, abbreviated
- B) The number of files it contains
- C) A timestamp offset in hours
- D) Its position in the stash list — 0 is always the most recent entry

<details>
<summary>Answer</summary>

**D** — `stash@{N}` is a position index into the stash list, not a hash
or a time value. `{0}` is always the most recently pushed entry; higher
numbers are progressively older.

</details>

---

**Q7.** After `git stash push` creates the stash commit, what does it do
to the working directory and index?

- A) Leaves them untouched — the stash is purely additive
- B) Resets both to match HEAD exactly, as if `git reset --hard HEAD` had run — except the discarded state is fully preserved in the stash entry
- C) Only resets the index, leaving working directory changes in place
- D) Deletes all untracked files in the process

<details>
<summary>Answer</summary>

**B** — after capturing the current state as a stash commit, `git stash
push` clears the working directory and index back to HEAD, the same
visible effect as `reset --hard HEAD` — the crucial difference being
that the discarded state is fully preserved and retrievable via the
stash entry, not just gone.

</details>

---

**Q8.** A branch is deleted with `git branch -D`. Which command shows its
last commit, and which does not?

- A) Both `git log --oneline --all` and `git reflog` show it
- B) Neither shows it — the commit is gone as soon as the branch is deleted
- C) `git reflog` shows it (as a past HEAD position); `git log --oneline --all` does not (nothing currently references it)
- D) `git log --oneline --all` shows it; `git reflog` does not

<details>
<summary>Answer</summary>

**C** — `--all` only follows refs that exist right now, and the branch's
ref is gone. The reflog is a chronological record of where HEAD has
pointed, independent of current refs, so the commit is still listed
there — the basis for recovering it with `git branch <name> <hash>`.

</details>

---

**Q9.** `git clean -n` (no `-d`) is run in a directory with one untracked
file and one untracked directory. What does it report?

- A) Both the file and the directory
- B) Only the directory
- C) Neither, until `-f` is also given
- D) Only the file — the directory is skipped entirely without `-d`

<details>
<summary>Answer</summary>

**D** — without `-d`, `git clean` (and its `-n` preview)
considers untracked files only; a directory that holds nothing tracked,
and everything inside it, is skipped completely until `-d` is added.
With `-d` it appears as one entry such as `dist/`.

</details>

---

**Q10.** Why does `git clean` require an explicit `-f` (or `-n`/`-i`)
before it will remove anything, when `git reset --hard` runs immediately
with no such flag?

- A) Untracked files removed by `git clean` have no reflog or other Git-side recovery path at all, unlike content `reset --hard` discards; the flag forces a deliberate choice
- B) `clean.requireForce` is a historical accident with no real justification
- C) `git clean` is slower, so the flag prevents accidental long-running jobs
- D) `git reset --hard` also requires a flag; the demo is describing an old Git version

<details>
<summary>Answer</summary>

**A** — a `reset`-discarded commit is still a Git object referenced by
HEAD's reflog for a while. Untracked files were never written as Git
objects, so removing them is unrecoverable through Git. `clean.requireForce`
exists specifically because this command has zero built-in safety net.

</details>

---

**Q11.** You stash twice without popping in between (`stash@{0}` is the
newer, `stash@{1}` the older), then run `git stash pop` once. What ends
up applied to the working directory?

- A) Only `stash@{1}`, the older one
- B) Both stashes, merged together
- C) Only `stash@{0}`, the newer one — the older stash remains in the list
- D) Nothing — `pop` requires an explicit `stash@{N}` when more than one exists

<details>
<summary>Answer</summary>

**C** — a bare `pop` always targets `stash@{0}`. After it runs, that
entry is removed (assuming a clean apply) and what was `stash@{1}`
becomes the new `stash@{0}`. Checking `git stash list` first avoids
popping the wrong one by habit.

</details>

---

**Q12.** `git stash push -u` is used instead of plain `git stash push`.
What changes about the resulting stash commit's structure?

- A) Nothing changes — `-u` only affects what is later restored on pop
- B) The stash gets a third parent, holding the untracked files that were included
- C) The stash's message is automatically annotated with "untracked"
- D) Untracked files are stored outside the commit object, in a separate index file

<details>
<summary>Answer</summary>

**B** — as `git cat-file -p` shows, a plain stash has two
parents (base commit, index state); with `-u`, a third parent is added
holding the untracked files. All of it is still one ordinary commit
object under `refs/stash`.

</details>

---

**Q13.** A stash entry is dropped and the hash Git printed was not
saved. No `git gc` has run since. Which command can still find it?

- A) `git stash list`, which keeps dropped entries until `gc` runs
- B) `git reflog`, exactly as for a `reset`-discarded commit
- C) `git fsck --lost-found`, which lists the unreachable stash commit as a dangling commit
- D) None — once dropped, the printed hash is the only way back

<details>
<summary>Answer</summary>

**C** — the dropped stash is unreachable but not yet
pruned, and `git fsck --lost-found` printed it as `dangling commit
<hash>`. `git stash list` and `git reflog` no longer mention it. Once
`gc` prunes the object (two weeks by default, at once with `--prune=now`)
nothing can find it.

</details>

---

**Q14.** A stash holds an edit to a tracked file (staged) and a brand-new
file you added with `git add`. What does a plain `git stash pop` leave?

- A) The edit unstaged, the new file still staged
- B) Both unstaged
- C) Both staged
- D) Neither — a plain `pop` refuses when the index has changes

<details>
<summary>Answer</summary>

**A** — a plain `pop` unstages edits and
deletions of tracked files (`"M "` becomes `" M"`), but a new file can only
come back by being added again, so it stays staged (`"A "`). `--index`
would also restore the staged edit.

</details>

---

**Q15.** `git reflog show feat` and `git reflog` (no argument) print
different lists. Why?

- A) `git reflog` shows every branch's reflog merged together
- B) `git reflog` shows `HEAD`'s reflog; `feat` has its own file under
  `.git/logs/refs/heads/`
- C) They are the same list; `feat` is only a filter on `HEAD`'s
- D) `feat` has no reflog because it is not the current branch

<details>
<summary>Answer</summary>

**B** — each ref has its own reflog: `HEAD` in `.git/logs/HEAD`, each
branch in `.git/logs/refs/heads/<name>`, the stash in
`.git/logs/refs/stash`. `git reflog` with no argument shows `HEAD`'s.
Switching branches writes to `HEAD`'s reflog, not to the branches'.

</details>

---

**Q16.** After `git stash push -u`, what does `git ls-tree -r --name-only
'stash@{0}^3'` list?

- A) Every file in the repository
- B) Only the files that were staged
- C) Only the untracked files that `-u` included
- D) Nothing — a stash has only two parents

<details>
<summary>Answer</summary>

**C** — `-u` adds a third parent whose tree holds only the untracked files
(described as `untracked files on <branch>`). `^1` is the commit the stash
was made on and `^2` is the index commit. Without `-u` there is no `^3`.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (16/16) | Import the Anki cards and move to the Section 2 milestone document |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````