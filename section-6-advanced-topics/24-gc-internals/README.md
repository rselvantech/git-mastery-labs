# Demo 24 — GC & Internals Maintenance

## Overview

`git gc --prune=now` was a cleanup step in Demos 23a and 23b, and plain `git gc`
was mentioned in earlier demos, without ever being explained. This demo explains
it: what garbage collection does (it packs, and it prunes, and those are two
separate questions), why a commit you dropped with `reset --hard` survives a
plain `git gc`, why it can survive even after the reflog is expired, and what
finally deletes it.

Every behaviour below was **replayed** on Git 2.56.1 (and on 2.43.0, with the
same output). The default time limits (90 days, 30 days, 2 weeks) are
**documentation-based**: the demo says where to read them and does not claim to
have waited that long.

> **Back to Demo 03:** Demo 03 first showed `git count-objects`, `git gc`, `git fsck` and `git verify-pack` on a small repository. This demo goes further into what `gc` and `prune` delete and why.

**What this demo covers:**

- What `git gc` does to loose objects, and what it leaves alone (Try it 1)
- Why a dropped commit survives `gc`: the reflog, then a grace period, and the
  one command that skips the grace period (Try it 2)
- `git prune` on its own: what it deletes and what it cannot touch (Try it 3)
- `git gc --auto` and its threshold (Try it 4)
- `git verify-pack` and a look inside a pack (Try it 5)
- The documented defaults, and why removing a big file in a later commit does not
  shrink the repository (Part 1, Break-Fix)

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 03 complete | `count-objects`, `gc`, `fsck` and `verify-pack` on a small repository | You can say what `in-pack` and `dangling` mean |
| Demo 09 complete | The reflog, and why a dropped object survives for a while (its Try it 5) | You can say what the reflog records |
| Demo 23a complete | Used `reflog expire` and `gc --prune=now` as a cleanup step | You can say why `git log --all` clean does not mean the object is gone |
| Demo 23b complete | The same cleanup line after BFG's rewrite; a push does not clean the server's copy | You can say why a tag kept the object |
| Git version | 2.56.1 (the version this series uses); the Try it units gave the same output on 2.43.0 | `git --version` |

> Everything here runs in throwaway repositories. Nothing in this demo changes
> your own Git configuration or any repository you own.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Packing | `git gc` combines loose objects into one pack file and an index; nothing is deleted by that (Try it 1) |
| What keeps an object alive | A ref or a reflog entry does; `ORIG_HEAD` does not (Try it 2) |
| The grace period | After the reflog is gone, a plain `gc` still keeps unreachable objects, in a separate pack, for two weeks by default; `--prune=now` skips that (Try it 2) |
| `git prune` | Deletes unreachable **loose** objects only; packed ones are not touched (Try it 3) |
| `gc --auto` | Does nothing below a threshold, and `gc.auto=0` turns it off (Try it 4) |
| Inspecting a pack | `git verify-pack -v` lists every object in a pack by type (Try it 5) |
| Documented defaults | 90 days, 30 days and 2 weeks (documentation-based, Part 1) |
| Reachable is not the same as wanted | A big file removed in a later commit is still in history, so nothing prunes it (Break-Fix 2) |

---

## Directory Structure

```
24-gc-internals/
├── README.md                    # this file
├── 24-gc-internals-anki.csv     # Anki flashcard deck
├── 24-gc-internals-quiz.md      # standalone quiz
└── src/
    ├── try-it/                  # created by the Try it units
    ├── taskflow/                # the walkthrough's repository
    └── break-fix/               # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 23b.*

1. What does BFG do with the blobs in your latest commit by default?
2. Does BFG's source require a mirror clone?
3. You pushed cleaned history to the server. Does the server still hold the
   old object?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** It protects them: the blobs in the latest commit of `HEAD` stay, and its
report lists them. `--protect-blobs-from` changes which refs, and
`--no-blob-protection` turns it off (BFG's source; BFG was not run in Demo 23b).

**2.** No. BFG's usage page recommends a fresh `--mirror` clone, but nothing in
the source checks for one.

**3.** Yes, until the server runs its own cleanup. A push moves its refs and
does not delete its objects (Demo 23b, Part 3, Step 6).

</details>

---

## Part 1 — Packing and Pruning Are Different Questions (Documentation-based defaults)

*Sources for the defaults: the git-gc manual page (git-scm.com/docs/git-gc, "last
updated in 2.52.0", changelog lists no change through 2.56.1, read 2026-12-21)
and `Documentation/config/gc.adoc` at tag v2.56.0 (read 2026-12-21). Everything
that is not a default value was replayed in a Try it.*

"Garbage collection" sounds like one operation. It answers two questions with
different rules:

1. **How is what is reachable stored?** Loose objects (one small file each under
   `.git/objects/`) are combined into a pack: a compressed file plus an index.
   Nothing is deleted. (Try it 1.)
2. **When is something unreachable deleted?** Only when nothing reaches it and
   it is old enough. (Try it 2 and 3.)

The manual page also says `gc` does other housekeeping in the same run:
"packing refs, pruning reflog, rerere metadata or stale working trees".

### What keeps an object alive

| What | Keeps the object? | Where shown |
|---|---|---|
| A branch or tag that reaches it | Yes | Demo 10, Demo 23b Try it 5 |
| A reflog entry | Yes: `gc` and `prune` both leave it | Try it 2 Task 1, Try it 3 Task 1 |
| `ORIG_HEAD` naming the commit | **No** | Try it 2 Task 3 |
| Nothing, but younger than the grace period | Kept, in a separate pack | Try it 2 Task 2 |

### The three clocks and their documented defaults

| Setting | Default | What it controls |
|---|---|---|
| `gc.reflogExpire` | 90 days | `git reflog expire` removes reflog entries older than this |
| `gc.reflogExpireUnreachable` | 30 days | the same, for entries whose commit is not reachable from the current tip |
| `gc.pruneExpire` | 2 weeks (`2.weeks.ago`) | `gc` prunes unreachable objects only when older than this |

All three print nothing from `git config` when you have not set them: the
default lives in Git, not in a config file (Try it 4 shows `git config --get`
exiting with status 1 for `gc.auto`, which is the same situation).

The manual page gives the reason for the grace period: it "helps prevent
corruption when `git gc` runs concurrently with another process writing to the
repository". It warns that `--prune=now` "increases the risk of corruption if
another process is writing to the repository concurrently".

The page also says unreachable objects are packed "separately into a cruft pack
instead of storing them as loose objects", and "`--cruft` is on by default"; it
does not say since which version. Try it 2 shows what that looks like on 2.56.1
and on 2.43.0.

> **Not replayed: the 90-day and 30-day boundaries.** They are the documented
> defaults, and this demo makes no claim about the exact day an entry expires.
> Use the manual page for the numbers, and `--expire=now` (as here) when you need
> the entries gone.

`git gc --aggressive` is documented as "probably not worth it" without
"tailored performance benchmarks" and "not using this at all is the right
trade-off for most users". It is not used in this demo.

---

## Part 2 — Command Introductions

### Command introduction — `git count-objects` and `git gc`

```
NAME
  git count-objects, git gc — count loose and packed objects; pack the loose ones

SYNTAX
  git count-objects -v
  git gc

OPTIONS
  -v   verbose: count (loose objects), in-pack, packs, and sizes in KiB

WHY
  Loose objects accumulate with every commit. Packing stores them in one
  compressed file that is smaller and faster to read.

PRECONDITION
  # None: a plain `git gc` is safe to run. It deletes unreachable objects only
  #   after their grace period (Try it 2).

SCENARIOS
  Routine maintenance on a repository with many loose objects.

WHAT IT DOES
  Packs loose objects into one pack with an index, and prunes what is
  unreachable and old enough. Nothing reachable is removed.
```

> **Try it 1 — pack the loose objects** · about 5 minutes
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
> for i in $(seq 1 10); do echo "content $i" > "file$i.txt"; git add -A; git commit -q -m "commit $i"; done
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git count-objects -v | grep -E '^(count|in-pack|packs):'
> # count: 30
> # in-pack: 0
> # packs: 0
> ```
>
> **Task 1 — what the 30 objects are**
>
> ```bash
> git rev-list --objects --all | wc -l
> # 30
> ```
>
> *Shows:* ten commits, ten trees and ten blobs: 30 loose objects, one file each.
>
> **Task 2 — pack them**
>
> ```bash
> git gc -q
> git count-objects -v | grep -E '^(count|in-pack|packs):'
> # count: 0
> # in-pack: 30
> # packs: 1
> ls .git/objects/pack | sed 's/pack-[0-9a-f]*/pack-<h>/'
> # pack-<h>.idx
> # pack-<h>.pack
> # pack-<h>.rev
> git log --oneline | wc -l
> # 10
> ```
>
> *Shows:* all 30 objects are now inside one pack (with its index and a reverse
> index), none are loose, and nothing was deleted: the history is intact.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git reflog expire` and `git gc --prune=now`

```
NAME
  git reflog expire, git gc --prune=now — drop the reflog, then delete what is
  unreachable now

SYNTAX
  git reflog expire --expire=now --all
  git gc --prune=now

OPTIONS
  --expire=now   drop all reflog entries (not only old ones)
  --prune=now    prune unreachable objects regardless of their age

WHY
  Demos 23a and 23b ended with this pair. This is why both halves are needed.

PRECONDITION
  # No branch or tag may reach the object (Demo 23b, Try it 5).
  # Use --prune=now only when nothing else is writing to the repository; the
  #   manual page warns about corruption otherwise (Part 1).

SCENARIOS
  A deliberate cleanup after a history rewrite, where you do not want to wait
  for the grace period.

WHAT IT DOES
  The first command removes the reflog's claim on the object. The second deletes
  unreachable objects at once, instead of keeping them for two weeks.
```

> **Try it 2 — a dropped commit, and what finally deletes it** · about 8 minutes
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
> echo "base" > file.txt && git add -A && git commit -q -m "base"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 1
> ```
>
> **Task 1 — drop a commit, run a plain `gc`**
>
> ```bash
> echo "important work" > important.txt && git add -A && git commit -q -m "important work"
> L=$(git rev-parse HEAD)
> git reset -q --hard HEAD~1
> git log --oneline | wc -l
> # 1
> git reflog | sed 's/^[0-9a-f]* //'
> # HEAD@{0}: reset: moving to HEAD~1
> # HEAD@{1}: commit: important work
> # HEAD@{2}: commit (initial): base
> git gc -q && git cat-file -t $L
> # commit
> ```
>
> *Shows:* the commit is gone from the log, but the reflog still names it, and a
> plain `gc` keeps what the reflog names.
>
> **Task 2 — expire the reflog, run a plain `gc` again**
>
> ```bash
> git reflog expire --expire=now --all
> git reflog | wc -l
> # 0
> git gc -q
> git cat-file -t $L
> # commit
> ls .git/objects/pack/*.mtimes | wc -l
> # 1
> ```
>
> *Shows:* with the reflog empty, the commit is unreachable, and it is **still
> there**. A plain `gc` keeps unreachable objects for the grace period (two weeks
> by default, Part 1), in a separate pack that records each object's age in a
> `.mtimes` file. Your `ls` is the evidence of that second pack.
>
> **Task 3 — skip the grace period**
>
> ```bash
> [ "$(git rev-parse ORIG_HEAD)" = "$L" ] && echo "ORIG_HEAD names it"
> # ORIG_HEAD names it
> git gc -q --prune=now
> git cat-file -e $L 2>/dev/null || echo gone
> # gone
> ls .git/objects/pack/*.mtimes 2>/dev/null | wc -l
> # 0
> ```
>
> *Shows:* `ORIG_HEAD` named the commit the whole time and did not keep it:
> `--prune=now` deleted it, and the pack that held unreachable objects is gone
> too. That is the pair from Demos 23a and 23b, in order: expire the reflog,
> then prune now.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git prune`

```
NAME
  git prune — delete unreachable loose objects, with no packing

SYNTAX
  git prune --dry-run
  git prune

OPTIONS
  --dry-run   list what would be deleted (hash and type), delete nothing

WHY
  To preview, or to run only the deleting half of `gc`.

PRECONDITION
  # The objects must be unreachable, and loose. Reflog entries protect them
  #   (Try it 3, Task 1). Objects already in a pack are not touched (Task 4).
  # There is no undo.

SCENARIOS
  Seeing exactly what a cleanup would remove before you run it.

WHAT IT DOES
  Deletes unreachable loose objects immediately.
```

> **Try it 3 — preview and prune** · about 7 minutes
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
> echo "base" > file.txt && git add -A && git commit -q -m "base"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 1
> ```
>
> **Task 1 — the reflog protects from `prune` too**
>
> ```bash
> echo "throwaway" > throwaway.txt && git add -A && git commit -q -m "throwaway"
> T=$(git rev-parse HEAD)
> git reset -q --hard HEAD~1
> git prune --dry-run | wc -l
> # 0
> ```
>
> *Shows:* the commit is dropped, but the reflog still names it, so nothing is
> listed.
>
> **Task 2 — expire the reflog, then preview**
>
> ```bash
> git reflog expire --expire=now --all
> git prune --dry-run | awk '{print $2}' | sort
> # blob
> # commit
> # tree
> git cat-file -t $T
> # commit
> ```
>
> *Shows:* three objects, one of each type, are now listed by type, and the
> preview deleted nothing. (Each listed line starts with the object's hash; the
> order of the lines follows the hashes, so the `sort` makes it stable.)
>
> **Task 3 — prune**
>
> ```bash
> git prune
> git cat-file -e $T 2>/dev/null || echo gone
> # gone
> ```
>
> *Shows:* `git prune` deleted the three loose objects, with no packing step.
>
> **Task 4 — `prune` cannot touch a packed object**
>
> ```bash
> echo "packed" > packed.txt && git add -A && git commit -q -m "packed"
> P=$(git rev-parse HEAD)
> git gc -q
> git reset -q --hard HEAD~1
> git reflog expire --expire=now --all
> git prune --dry-run | wc -l
> # 0
> git prune
> git cat-file -t $P
> # commit
> git gc -q --prune=now
> git cat-file -e $P 2>/dev/null || echo gone
> # gone
> ```
>
> *Shows:* the object was already packed by the `gc`, so `git prune` found
> nothing to delete and the commit survived it. Only `gc --prune=now` removed
> it. If you want an unreachable object gone, `gc --prune=now` is the reliable
> command.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git gc --auto`

```
NAME
  git gc --auto — run housekeeping only when it is needed

SYNTAX
  git gc --auto
  git -c gc.auto=<n> gc --auto

OPTIONS
  gc.auto   when there are approximately more than this many loose objects,
            `gc --auto` packs them (default 6700, documentation-based);
            0 disables it, and the other automatic checks too

WHY
  Some commands run it for you from time to time, so a repository tidies itself.

PRECONDITION
  # None. Below the threshold it exits at once with no output.

SCENARIOS
  Knowing why a repository with a few hundred loose objects is not tidied, and
  how to turn the automatic run off.

WHAT IT DOES
  Checks the loose-object count (an estimate) against `gc.auto` and, only if it
  is over, runs the housekeeping.
```

> **Try it 4 — the threshold** · about 6 minutes
>
> `gc.autoDetach` is set to `false` only so that the message of an automatic run
> prints here instead of from a background process.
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
> git config gc.autoDetach false
> echo "base" > base.txt && git add -A && git commit -q -m "base"
> mkdir many && for i in $(seq 1 1500); do echo $i > many/f$i; done
> git add -A
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git count-objects -v | grep -E '^(count|packs):'
> # count: 1503
> # packs: 0
> git config --get gc.auto; echo "exit $?"
> # exit 1
> ```
>
> **Task 1 — the default threshold**
>
> ```bash
> git gc --auto; echo "exit $?"
> # exit 0
> git count-objects -v | grep -E '^(count|packs):'
> # count: 1503
> # packs: 0
> ```
>
> *Shows:* 1503 loose objects (1500 staged files, plus the base commit's three)
> is below the default threshold of 6700: no output, no work.
>
> **Task 2 — `gc.auto=0`**
>
> ```bash
> git -c gc.auto=0 gc --auto; echo "exit $?"
> # exit 0
> git count-objects -v | grep -E '^(count|packs):'
> # count: 1503
> # packs: 0
> ```
>
> *Shows:* zero turns the automatic check off.
>
> **Task 3 — a lower threshold**
>
> ```bash
> git -c gc.auto=256 gc --auto 2>&1
> # Auto packing the repository for optimum performance.
> # See "git help gc" for manual housekeeping.
> git count-objects -v | grep -E '^(count|packs):'
> # count: 0
> # packs: 1
> ```
>
> *Shows:* with the threshold below the repository's count, the same command
> packs everything. The count is an estimate ("approximately", per the manual
> page), which is why this demo uses numbers far from the line.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git verify-pack`

```
NAME
  git verify-pack — check a pack file and list what is in it

SYNTAX
  git verify-pack [-v] <pack>.idx

OPTIONS
  -v   list every object in the pack: hash, type, sizes, offset

WHY
  To check a pack's integrity, or to see what a `gc` produced.

PRECONDITION
  # Give it the `.idx` file, not the `.pack`.

SCENARIOS
  Checking a pack after a copy or a repair, or counting objects by type.

WHAT IT DOES
  Verifies the pack against its index; with `-v`, prints one line per object and
  `<pack>: ok`.
```

> **Try it 5 — look inside a pack** · about 4 minutes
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
> for i in 1 2 3 4 5; do echo "content $i" > "file$i.txt"; git add -A; git commit -q -m "commit $i"; done
> git gc -q
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git count-objects -v | grep -E '^(count|packs):'
> # count: 0
> # packs: 1
> ```
>
> **Task 1 — count the objects by type**
>
> ```bash
> git verify-pack -v .git/objects/pack/*.idx | awk '$2=="commit" || $2=="tree" || $2=="blob" {print $2}' | sort | uniq -c | sed 's/^ *//'
> # 5 blob
> # 5 commit
> # 5 tree
> ```
>
> *Shows:* five commits, five trees, five blobs: the same 15 objects `rev-list
> --objects --all` would list (Try it 1).
>
> **Task 2 — the integrity check**
>
> ```bash
> git verify-pack .git/objects/pack/*.idx; echo "exit $?"
> # exit 0
> git verify-pack -v .git/objects/pack/*.idx | grep ': ok$' | sed 's#.*/##; s/pack-[0-9a-f]*/pack-<h>/'
> # pack-<h>.pack: ok
> ```
>
> *Shows:* without `-v` it prints nothing and exits 0 when the pack is sound.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: A Dropped Commit, Start to Finish

One continuous run in `src/`, as `demoit`. It follows one commit from the moment
you drop it to the moment it is gone, with the counts from Part 2. Each step's
block holds commands only; the **Expected:** line says what to look for.

### Step 1 — Make the repository

```bash
cd ~/git-mastery-labs/24-gc-internals/src
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
for i in 1 2 3 4 5 6; do echo "task $i" > "task$i.txt"; git add -A; git commit -q -m "Add task $i"; done
git count-objects -v | grep -E '^(count|in-pack|packs):'
```

**Expected:** `count: 18`, `in-pack: 0`, `packs: 0`: six commits, six trees, six
blobs, all loose.

### Step 2 — Pack

```bash
git gc -q
git count-objects -v | grep -E '^(count|in-pack|packs):'
git log --oneline | wc -l
```

**Expected:** `count: 0`, `in-pack: 18`, `packs: 1`, then `6`. Packed, not
deleted.

### Step 3 — Drop a commit and run a plain `gc`

```bash
echo "important work" > important.txt && git add -A && git commit -q -m "Important work"
LOST=$(git rev-parse HEAD)
git reset -q --hard HEAD~1
git gc -q
git cat-file -t $LOST
```

**Expected:** `commit`. The reflog still names it, and `gc` keeps what the
reflog names (Try it 2, Task 1).

### Step 4 — Expire the reflog, run a plain `gc` again

```bash
git reflog expire --expire=now --all
git gc -q
git cat-file -t $LOST
ls .git/objects/pack/*.mtimes | wc -l
```

**Expected:** `commit`, then `1`. Unreachable, but inside the grace period, so
it sits in the second pack (Try it 2, Task 2).

### Step 5 — Skip the grace period

```bash
git gc -q --prune=now
git cat-file -e $LOST 2>/dev/null || echo gone
ls .git/objects/pack/*.mtimes 2>/dev/null | wc -l
```

**Expected:** `gone`, then `0`.

### Step 6 — Preview and prune a loose object

```bash
echo "throwaway" > throwaway.txt && git add -A && git commit -q -m "Throwaway"
THROWAWAY=$(git rev-parse HEAD)
git reset -q --hard HEAD~1
git reflog expire --expire=now --all
git prune --dry-run | awk '{print $2}' | sort
git prune
git cat-file -e $THROWAWAY 2>/dev/null || echo gone
```

**Expected:** `blob`, `commit`, `tree` (the preview), then `gone`. These objects
were loose, so `prune` could delete them (Try it 3).

### Step 7 — `gc --auto` below its threshold

```bash
git count-objects -v | grep '^count:'
git gc --auto; echo "exit $?"
```

**Expected:** `count: 0`, then `exit 0` with no other output. Below the default
threshold (6700, documentation-based) there is nothing to do.

---

## Part 4 — Decision Guide

| You want to | Use | Why |
|---|---|---|
| Tidy a repository | `git gc` | Packs; deletes only what is unreachable and past the grace period |
| Delete a dropped commit now | `git reflog expire --expire=now --all`, then `git gc --prune=now` | The reflog holds it, then the grace period does (Try it 2) |
| See what a prune would remove | `git prune --dry-run` | Names the loose unreachable objects by type; packed ones are not listed (Try it 3) |
| Stop automatic housekeeping | `git config gc.auto 0` | Zero disables the automatic check (Try it 4; documented) |
| Check a pack | `git verify-pack` | Exit 0 and no output when sound (Try it 5) |
| Shrink a repository after a big file | Rewrite history first (Demo 23a), then expire and `gc --prune=now` | The blob is reachable until no commit has it (Break-Fix 2) |

**When not to use `--prune=now`:** while anyone or any tool may be writing to the
repository, and when you may still want to recover a recent mistake. Both
reasons are in Part 1.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# INSPECT
# ─────────────────────────────────────────────────────
git count-objects -v                       # loose count, in-pack, packs, sizes (KiB)
git rev-list --objects --all | wc -l       # how many objects the refs reach
git verify-pack -v .git/objects/pack/*.idx # list a pack's objects by type
ls .git/objects/pack/*.mtimes              # exists when a pack holds unreachable objects
du -sk .git                                # size on disk (KiB)

# ─────────────────────────────────────────────────────
# PACK AND PRUNE
# ─────────────────────────────────────────────────────
git gc                                     # pack; prune what is unreachable and past the grace period
git gc --prune=now                         # prune unreachable objects regardless of age
git gc --auto                              # only when over the gc.auto threshold
git prune --dry-run                        # list unreachable loose objects
git prune                                  # delete them

# ─────────────────────────────────────────────────────
# REFLOG
# ─────────────────────────────────────────────────────
git reflog expire --expire=now --all       # drop every reflog entry
git config --get gc.pruneExpire            # prints nothing, exit 1, when unset
```

---

## What You Learned

- ✅ Watched `git gc` pack 30 loose objects into one pack with nothing deleted
- ✅ Saw a dropped commit survive a plain `gc` twice: first because of the
  reflog, then because of the grace period, and saw `--prune=now` delete it
- ✅ Saw that `ORIG_HEAD` did not keep the object alive
- ✅ Saw that `git prune` deletes loose objects only and leaves a packed one
- ✅ Saw `gc --auto` do nothing at the default threshold and pack at a lower one
- ✅ Read the documented defaults (90 days, 30 days, 2 weeks) and learned that
  this demo did not wait that long to check them

---

## Key Takeaways

1. **`gc` packs; it does not delete what is reachable.** Ten commits, thirty loose objects, one pack, history intact (Try it 1).

2. **Two things protect a dropped commit from a plain `gc`.** The reflog, and then the grace period; `ORIG_HEAD` is not one of them (Try it 2).

3. **Deleting it takes two steps, in this order.** `reflog expire --expire=now --all`, then `gc --prune=now` (Try it 2; Demos 23a and 23b).

4. **`git prune` handles loose objects only.** An object already packed survives it; use `gc --prune=now` (Try it 3).

5. **`gc --auto` does nothing below its threshold.** Default 6700 (documented), 0 disables it (Try it 4).

6. **Reachable is not the same as wanted.** A big file removed in a later commit is still in history, so no `gc` frees it (Break-Fix 2).

7. **The defaults are documented, not checked here.** 90 days, 30 days and two weeks come from the manual page (Part 1).

---

## Quick Commands Reference

| Command | What it does |
|---|---|
| `git count-objects -v` | Loose and packed counts |
| `git gc` | Pack; prune unreachable objects past the grace period |
| `git gc --prune=now` | Prune unreachable objects now |
| `git gc --auto` | Only over the `gc.auto` threshold |
| `git prune --dry-run` | List unreachable loose objects |
| `git prune` | Delete them |
| `git reflog expire --expire=now --all` | Drop the reflog |
| `git verify-pack -v <idx>` | List a pack's objects |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A commit dropped with `reset --hard` is still found after `gc` | The reflog names it | Expected; recover it with the reflog, or expire the reflog if you mean to delete it |
| Still found after `reflog expire` and a plain `gc` | Inside the grace period, kept in a separate pack | `git gc --prune=now` |
| `git prune` deleted nothing | The object is already packed, or a reflog entry names it | `git reflog expire --expire=now --all`, then `git gc --prune=now` |
| The repository did not shrink after removing a big file | Earlier commits still contain it | Rewrite history (Demo 23a), then expire and `gc --prune=now` |
| `gc --auto` does nothing | Below `gc.auto` (default 6700), or `gc.auto` is 0 | Run `git gc` yourself |
| `git config gc.pruneExpire` prints nothing | Not set; the default applies | Nothing to fix |

---

## Break-Fix Scenario

All four commands were replayed. The `src/break-fix` repository is its own; it
does not touch the walkthrough's.

```bash
mkdir -p ~/git-mastery-labs/24-gc-internals/src/break-fix
cd ~/git-mastery-labs/24-gc-internals/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > file.txt && git add -A && git commit -q -m "base"
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — drop a commit, run gc, expect it to be gone
echo "risky" > risky.txt && git add -A && git commit -q -m "risky"
RISKY=$(git rev-parse HEAD)
git reset -q --hard HEAD~1
git gc -q
git cat-file -t $RISKY

# Command 2 — remove a big file in a later commit, prune now, expect a smaller repository
head -c 3000000 /dev/urandom > big.bin
git add -A && git commit -q -m "oops, big file"
BIG=$(git rev-parse HEAD:big.bin)
git rm -q --cached big.bin && git commit -q -m "stop tracking the big file"
git reflog expire --expire=now --all
git gc -q --prune=now
[ $(du -sk .git | cut -f1) -gt 2900 ] && echo "still big"
git cat-file -e $BIG && echo present

# Command 3 — drop a commit that was already packed, then prune it
echo "another" > another.txt && git add -A && git commit -q -m "another"
ANOTHER=$(git rev-parse HEAD)
git gc -q
git reset -q --hard HEAD~1
git reflog expire --expire=now --all
git prune
git cat-file -t $ANOTHER

# Command 4 — expect gc --auto to pack three new commits
for i in 1 2 3; do echo $i > "n$i.txt"; git add -A; git commit -q -m "n$i"; done
git gc --auto
[ "$(git count-objects -v | awk '/^count:/ {print $2}')" -gt 0 ] && echo "still loose"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Command 1 — a plain `gc` does not delete a dropped commit**

```
commit
```

The reflog still names the commit, and `gc` keeps what the reflog names (Try it
2, Task 1).

Fix: `git reflog expire --expire=now --all`, then `git gc --prune=now`, if you
mean to delete it.

---

**Command 2 — the repository did not shrink**

```
still big
present
```

`gc --prune=now` deletes only unreachable objects. The big blob is reachable: the
commit "oops, big file" is still in history, and removing the file from the next
commit does not remove it from that one.

Fix: remove the commit that added it. In this lab, with no one else's history to
protect, that is a reset:

```bash
git reset -q --hard HEAD~2
git reflog expire --expire=now --all
git gc -q --prune=now
[ $(du -sk .git | cut -f1) -gt 2900 ] || echo "small"
git cat-file -e $BIG 2>/dev/null || echo gone
```

which prints `small` and `gone`. In a real repository, rewrite with
`git filter-repo` (Demo 23a) so the other commits stay, then expire and prune.

---

**Command 3 — `prune` did not delete a packed object**

```
commit
```

The `gc` had already packed the commit, and `git prune` handles loose objects
only (Try it 3, Task 4).

Fix: `git gc --prune=now`.

---

**Command 4 — `gc --auto` did nothing**

```
still loose
```

Three commits are far below the default threshold of 6700 (documented), so the
check exits without work (Try it 4).

Fix: run `git gc`, or lower `gc.auto` for one run with `git -c gc.auto=<n> gc
--auto`.

</details>

---

## Interview Prep

**Q1. A teammate ran `git reset --hard` to drop a commit, then ran `git gc` and assumes it is gone for good. Should they worry?**
Not for the reason they think. The reflog still names the commit, and a plain `gc` keeps what the reflog names (Try it 2, Task 1), so it is recoverable with `git reflog`. Even after the reflog is expired, a plain `gc` keeps unreachable objects for the grace period, two weeks by default (documented), in a separate pack (Task 2). It is gone only after `reflog expire` and `gc --prune=now` (Task 3).

**Q2. Why does `gc` wait before deleting unreachable objects?**
The manual page says the grace period helps prevent corruption when `gc` runs at the same time as another process writing to the repository. `--prune=now` skips it, and the page warns that this increases the risk, so use it when you know nothing else is writing (Part 1).

**Q3. What is the difference between `git prune` and `git gc`?**
`gc` packs loose objects and prunes what is unreachable and past its grace period; it also does other housekeeping (Part 1). `git prune` only deletes unreachable loose objects, now, and cannot touch an object that is already packed (Try it 3, Task 4). `--dry-run` lists what it would delete.

**Q4. Why does automatic `gc` rarely interrupt you?**
`gc --auto` compares an estimated loose-object count with `gc.auto` (default 6700, documented) and exits with no output below it (Try it 4, Task 1). `gc.auto=0` turns the automatic check off (Task 2).

**Q5. You removed a big file in a later commit and ran `gc --prune=now`, but the repository is the same size. Why?**
The blob is still reachable through the earlier commit that added it (Break-Fix 2). `gc` deletes only what no commit reaches. Rewrite history to drop the file (Demo 23a), then expire the reflog and prune.

**Q6. After a history rewrite, why do the cleanup steps come in this order?**
The reflog is the first claim on the old objects, so it must be expired first. Then the objects are unreachable but inside the grace period, so `gc --prune=now` is needed to delete them at once (Try it 2). If a tag or a branch still reaches them, neither step helps (Demo 23b, Try it 5).

---

## What's Next

**Next: Demo 25a — Git Hooks Fundamentals.** `pre-commit`, `commit-msg` and
`pre-push` hooks, what `--no-verify` skips, and why hooks are not shared by
`clone`.

After it, Section 6 is expected to close with Demo 25b (Husky, lint-staged and
commitlint), followed by the Section 6 milestone (Cold Recall, Hands-On
Practical, Command Quiz, Pass Criteria across Demos 21a–25b). Neither has been
reviewed, so this is unchecked.

---

## References

| Topic | Resource |
|---|---|
| git-gc documentation (grace period, cruft packs, `--auto`, `--aggressive`) | https://git-scm.com/docs/git-gc |
| `gc.*` configuration at v2.56.0 | https://github.com/git/git/blob/v2.56.0/Documentation/config/gc.adoc |
| git-prune documentation | https://git-scm.com/docs/git-prune |
| git-count-objects documentation | https://git-scm.com/docs/git-count-objects |
| git-reflog documentation (`expire`) | https://git-scm.com/docs/git-reflog |
| git-verify-pack documentation | https://git-scm.com/docs/git-verify-pack |

---

## Appendix — Anki Cards

**24-gc-internals-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::24-gc-internals
#separator:Comma
#columns:Front,Back,Tags
"What does git gc do to loose objects?","It packs them into one pack file with an index and deletes nothing that is reachable. Replayed: 10 commits, 30 loose objects, then count 0, in-pack 30, packs 1.","demo24 gc packing"
"Why does a commit dropped with reset --hard survive a plain git gc?","The reflog still names it, and gc keeps what the reflog names (Try it 2, Task 1).","demo24 gc reflog"
"The reflog is expired. Does a plain git gc delete the dropped commit?","No. It is unreachable but inside the grace period (two weeks by default, documented), so gc keeps it in a separate pack with a .mtimes file.","demo24 gc grace-period cruft"
"What deletes a dropped commit immediately?","git reflog expire --expire=now --all, then git gc --prune=now.","demo24 gc prune-now"
"Does ORIG_HEAD keep a dropped commit alive?","No. It named the commit the whole time in Try it 2 and gc --prune=now still deleted it.","demo24 gc orig-head"
"What does git prune --dry-run list?","The unreachable loose objects that would be deleted, one line each starting with the hash and followed by the type.","demo24 prune dry-run"
"Does git prune delete an object that is already packed?","No. It handles loose objects only; use gc --prune=now.","demo24 prune packed"
"Why did git prune --dry-run list nothing right after a reset --hard?","The reflog still names the dropped commit, so it is not unreachable yet.","demo24 prune reflog"
"What are the documented defaults of gc.reflogExpire, gc.reflogExpireUnreachable and gc.pruneExpire?","90 days, 30 days and 2 weeks (git-gc manual page; not waited out in this demo).","demo24 gc defaults documentation"
"What does git config gc.pruneExpire print when you never set it?","Nothing, with exit status 1. The default lives in Git.","demo24 config unset"
"When does git gc --auto do work?","When the estimated loose-object count is over gc.auto (default 6700, documented). Replayed: 1503 loose objects did nothing by default and packed with gc.auto=256.","demo24 gc auto"
"What does gc.auto=0 do?","It turns off the automatic check. Replayed: gc --auto did nothing with 1503 loose objects.","demo24 gc auto-zero"
"Why does removing a big file in a later commit not shrink the repository?","The earlier commit that added it still reaches the blob, so gc has nothing unreachable to delete.","demo24 gc reachable big-file"
"Which file do you give git verify-pack?","The .idx file of the pack, not the .pack.","demo24 verify-pack idx"
```

---

## Appendix — Quiz

**24-gc-internals-quiz.md:**

````markdown
# Quiz — Demo 24: GC & Internals Maintenance

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 25a.

---

**Q1.** Ten commits give 30 loose objects. After `git gc`, what changed?

- A) The 30 objects are in one pack and none are loose
- B) Twenty of the objects were deleted
- C) The commit hashes changed
- D) The working directory was compressed

<details>
<summary>Answer</summary>

**A** — Try it 1: count 0, in-pack 30, packs 1.

</details>

---

**Q2.** You drop a commit with `reset --hard` and run a plain `git gc`. Is the commit still in the object database?

- A) No, `gc` deletes it at once
- B) Only if the repository is small
- C) Yes, because the reflog still names it
- D) Yes, because `ORIG_HEAD` names it

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 1.

</details>

---

**Q3.** The reflog is expired, and you run a plain `git gc`. The dropped commit is still there. Why?

- A) The expiry did not work
- B) It is unreachable but inside the grace period
- C) Plain `gc` never deletes commits
- D) The commit is a tag

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2: kept in a separate pack until it is old enough.

</details>

---

**Q4.** Which command deletes it at once?

- A) `git gc --auto`
- B) `git prune --dry-run`
- C) `git reflog`
- D) `git gc --prune=now`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 3.

</details>

---

**Q5.** `ORIG_HEAD` names the dropped commit. Does that keep it alive through `gc --prune=now`?

- A) Yes, any file under `.git` keeps it
- B) No; it was deleted although `ORIG_HEAD` named it
- C) Only for a day
- D) Only on a bare repository

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 3.

</details>

---

**Q6.** Right after `reset --hard`, `git prune --dry-run` lists nothing. Why?

- A) `--dry-run` never lists anything
- B) The commit was already packed
- C) The reflog still names the commit
- D) `prune` needs a branch name

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 1.

</details>

---

**Q7.** A dropped commit was packed by an earlier `gc`. What does `git prune` do to it?

- A) Deletes it
- B) Nothing: `prune` handles loose objects only
- C) Unpacks it
- D) Moves it to a branch

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 4.

</details>

---

**Q8.** What does `git gc --auto` do with 1503 loose objects at the default settings?

- A) Packs them
- B) Deletes the oldest 1000
- C) Asks you to confirm
- D) Nothing: it is below the default threshold of 6700

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 1. The default is documentation-based.

</details>

---

**Q9.** What does `gc.auto=0` do?

- A) Packs everything every time
- B) Turns the automatic check off
- C) Deletes the reflog
- D) Sets the grace period to zero

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 2.

</details>

---

**Q10.** `git config gc.pruneExpire` prints nothing and exits with 1. What does that mean?

- A) The grace period is zero
- B) `gc` will never prune
- C) It is not set; Git's default (2 weeks, documented) applies
- D) The command failed

<details>
<summary>Answer</summary>

**C** — Part 1.

</details>

---

**Q11.** You removed `big.bin` in a later commit and ran `gc --prune=now`. The repository is still big. Why?

- A) The earlier commit that added it still reaches the blob
- B) `--prune=now` only works on tags
- C) `gc` cannot delete files over 1 MB
- D) The reflog was empty

<details>
<summary>Answer</summary>

**A** — Break-Fix 2.

</details>

---

**Q12.** Which file do you pass to `git verify-pack`?

- A) The `.pack` file
- B) The `.rev` file
- C) The `.idx` file
- D) The `.mtimes` file

<details>
<summary>Answer</summary>

**C** — Try it 5.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 25a |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
````