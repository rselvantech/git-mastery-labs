# Demo 27 — Scenario: Recovering Lost Work

## Overview

Demos 08, 09 and 24 each touched recovery: `ORIG_HEAD` and the reflog in
passing, the dropped stash and the grace period on their own. This demo puts them
together and adds the last one, `git fsck --lost-found`. It answers one
question four ways: *I lost a commit; where do I look first, and when is it
really gone?*

Every Git behaviour below was **replayed** on Git 2.56.1 (and the Try it units
on 2.43.0 with the same output). The default time limits (90 days, 30 days, two
weeks) are **documentation-based**: Demos 09 and 24 name the pages, and this
demo does not claim to have waited that long.

> **Back to the object model:** a lost commit is usually unreachable, not deleted, so the object is still there until `gc` removes it. Unreachable objects are in Demo 03 (Part 4); refs and `HEAD` are in Demo 05 (Part 2).

**What this demo covers:**

- `ORIG_HEAD` after `reset`, `merge` and `rebase`, and what a merge or rebase
  with nothing to do does (Try it 1)
- Recovering a force-deleted branch from `HEAD`'s reflog (Steps 5–8)
- `git fsck --lost-found`: what it lists, what it writes, why it ignores the
  reflog, and the trap that makes it unnecessary when `ORIG_HEAD` still holds
  the commit (Try it 2, Steps 9–12)
- What survives `gc --prune=now` after `reset --hard`, an amend, `branch -D`
  and `stash drop` (Try it 3)
- A decision order, and a table of what to look at first

> **Checkpoint note:** Part 3's walkthrough runs 12 steps in one repository. A
> natural stopping point is after Step 8, once the force-deleted branch is
> recovered; a matching marker sits there. Steps 9–12 continue in the same
> repository.

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 03 complete | `git fsck` and the word "dangling" | You can say what a dangling object is |
| Demo 08 complete | The `ORIG_HEAD` table: which commands write it | You can name three commands that write it and two that do not |
| Demo 09 complete | The reflog, and recovering a deleted branch by hash (its Try it 5) | You can say what a reflog entry records |
| Demo 15 complete | `git rebase <branch>` | You can say what a rebase does to commit hashes |
| Demo 24 complete | `reflog expire`, `gc --prune=now`, and the grace period | You can say why a plain `gc` keeps a dropped commit |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 27 uses its own repositories: `src/recovery-lab/` for the walkthrough and
> `src/break-fix/`. It does not depend on any repository from an earlier demo.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `ORIG_HEAD` | One slot, written by `reset`, `merge` and a rebase that has commits to replay; a merge that was already up to date still writes it, a rebase that was already up to date does not (Try it 1) |
| One reflog per ref | `HEAD` has a reflog and so does each branch; a deleted branch's own reflog goes with it, but `HEAD`'s keeps the commits made while it was checked out (Steps 5–8) |
| Reading the reflog for a branch | The checkout lines name the branch, so a search for its name finds the commit it held while it was checked out (Step 7) |
| `git fsck --lost-found` | Lists dangling commits whatever the reflog says, writes each hash under `.git/lost-found/`, and recovers nothing by itself (Try it 2) |
| The `ORIG_HEAD` trap | After `reset --hard`, `ORIG_HEAD` holds the discarded commit, so `fsck` is only needed once something else has overwritten it (Try it 2, Step 9) |
| More than one candidate | `fsck` lists every dangling commit; the message is the only way to tell them apart (Step 11) |
| What survives `gc --prune=now` | `reset --hard`, an amend and `branch -D` leave a reflog entry; a dropped stash leaves none (Try it 3) |
| Decision order | `ORIG_HEAD`, then the reflog, then `fsck --lost-found`, each with its own limit (Part 4) |

---

## Directory Structure

```
27-recovering-lost-work/
├── README.md                         # this file
├── 27-recovering-lost-work-anki.csv  # Anki flashcard deck
├── 27-recovering-lost-work-quiz.md   # standalone quiz
└── src/
    ├── try-it/                       # created by the Try it units
    ├── recovery-lab/                 # the walkthrough's repository (Part 3)
    └── break-fix/                    # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/recovery-lab/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 26.*

1. `git merge --no-ff b` is followed by `git branch -d b`. How do you still
   reach `b`'s last commit?
2. What does `git merge --ff-only` print when the branches have diverged, and
   what is its exit status?
3. `git commit -am "..."` is run with only a new, never-added file. What
   happens?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `main^2`, the merge commit's second parent (Demo 26, Try it 1).

**2.** `fatal: Not possible to fast-forward, aborting.`, with exit status 128
(Demo 26, Try it 3).

**3.** It fails with `nothing added to commit but untracked files present`,
exit status 1: `-a` stages only files Git already tracks (Demo 26, Try it 4).

</details>

---

## Part 1 — Three Tools, Three Scopes

Each recovery tool finds a lost commit by a different route, so each has a
different limit:

| Tool | How it finds the commit | Its limit |
|---|---|---|
| `ORIG_HEAD` | One file, `.git/ORIG_HEAD`, holding what `HEAD` was before the last `reset`, `merge`, `rebase` (and `pull`, `stash push`: Demo 08) | One slot: the next such command overwrites it |
| `git reflog` | A log kept for each ref: `HEAD` has one and every branch has its own, and a reflog belongs to one ref | An entry lasts until it expires (90 days, 30 days for an unreachable commit: documentation-based, Demo 09) |
| `git fsck --lost-found` | Walks the object database itself, so it needs no ref and no reflog entry | The object must still exist: not after `gc --prune=now` (Demo 24) |

`ORIG_HEAD` is a pseudo-ref: a file under `.git/` that you can use wherever a
commit is expected, with no reflog of its own (Demo 08). Demo 08's table lists
which commands write it; this demo replays the three that matter for recovery.

> **Try it 1 — which commands write `ORIG_HEAD`** · about 6 minutes
>
> `<h>` would stand for a hash; none are printed here. Commit subjects stand in
> for them.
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
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m c1 && git commit -q --allow-empty -m c2
> git switch -q -c topic && git commit -q --allow-empty -m t1
> git switch -q main && git commit -q --allow-empty -m c3
> git switch -q -c side && git commit -q --allow-empty -m s1
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # c3
> # c2
> # c1
> # Initial commit
> test -f .git/ORIG_HEAD && echo set || echo absent
> # absent
> ```
>
> **Task 1 — `reset --hard`**
>
> ```bash
> git reset -q --hard HEAD~1
> git log --format=%s -1 ORIG_HEAD
> # c3
> git reset -q --hard ORIG_HEAD
> git log --format=%s -1
> # c3
> ```
>
> *Shows:* `ORIG_HEAD` held the commit `main` stood on before the reset, and
> `git reset --hard ORIG_HEAD` put it back with no hash typed.
>
> **Task 2 — `merge`**
>
> ```bash
> git merge -q --no-ff side -m "merge side"
> git log --format=%s -1 ORIG_HEAD
> # c3
> git reset -q --hard ORIG_HEAD
> git rev-list --merges --count HEAD
> # 0
> ```
>
> *Shows:* a merge writes `ORIG_HEAD` too (the tip before the merge), and the
> same command undoes the merge.
>
> **Task 3 — `rebase`, on a branch that has diverged**
>
> ```bash
> git switch -q topic
> P=$(git rev-parse HEAD)
> git rebase -q main
> [ "$(git rev-parse ORIG_HEAD)" = "$P" ] && echo same
> # same
> git reset -q --hard ORIG_HEAD
> [ "$(git rev-parse HEAD)" = "$P" ] && echo back
> # back
> ```
>
> *Shows:* a rebase that replays a commit writes `ORIG_HEAD` (the branch's tip
> before the rebase), and resetting to it puts the old commit back.
>
> **Task 4 — nothing to do**
>
> ```bash
> git switch -q -c flat main
> rm -f .git/ORIG_HEAD
> git rebase -q main
> test -f .git/ORIG_HEAD && echo set || echo absent
> # absent
> git merge -q main
> test -f .git/ORIG_HEAD && echo set || echo absent
> # set
> ```
>
> *Shows:* a rebase onto a branch the current one already contains writes
> nothing, but a merge of one already merged still writes `ORIG_HEAD`.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 2 — Command Introduction

### Command introduction — `git fsck --lost-found`

```bash
NAME
  git fsck --lost-found -- list dangling objects, whatever the reflog says,
  and write each one under .git/lost-found/

SYNTAX
  git fsck                    check the object database; dangling objects
                              that nothing reaches (reflogs count as
                              reaching) are not listed
  git fsck --lost-found       list dangling commits, tags and blobs, ignoring
                              the reflogs, and write them under .git/lost-found/

OPTIONS
  --lost-found     Print every dangling object as `dangling <type> <hash>`
                   and write it under .git/lost-found/: a commit's hash goes
                   in a file named for the hash under commit/; a tag's under
                   other/; a blob's contents under other/. In the replays here
                   the option also made the reflogs not count as reaching an
                   object, as `git fsck --no-reflogs` does.
  (no further flags used in this demo; see `git help fsck` for more)

WHY
  When neither `ORIG_HEAD` nor the reflog still names a commit, the object may
  still be in the database. fsck lists what is there so you can look at each.

PRECONDITION
  # The object must still exist. A plain `gc` after the reflog is expired
  # keeps it for two weeks in a cruft pack, and fsck still finds it there;
  # `gc --prune=now` deletes it (Demo 24; Try it 2, Task 7).

SCENARIOS
  Real life: a coat checked into a cloakroom and the ticket lost. The coat is
  still there; you walk the rails and read each label.
  A commit was dropped and neither ORIG_HEAD nor the reflog names it.

WHAT IT DOES
  Walks every object directly. A commit nothing reaches is "dangling". With
  --lost-found it writes a file per dangling object so there is a list to work
  through. It recovers nothing: recovery is `git switch -c <name> <hash>`.
```

> **Try it 2 — `fsck --lost-found`, and the `ORIG_HEAD` trap** · about 8 minutes
>
> `<h>` stands for a hash (yours differs).
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> git commit -q --allow-empty -m "lost one"
> git reset -q --hard HEAD~1
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # Initial commit
> git reflog | wc -l | tr -d ' '
> # 3
> ```
>
> **Task 1 — plain `fsck` and `--lost-found`**
>
> ```bash
> git fsck; echo "exit $?"
> # exit 0
> git fsck --lost-found | sed 's/ [0-9a-f]*$/ <h>/'
> # dangling commit <h>
> ```
>
> *Shows:* plain `fsck` lists nothing, because the reflog still reaches the
> dropped commit; with `--lost-found` the same commit is listed. `--lost-found`
> does not count reflogs.
>
> **Task 2 — what it wrote**
>
> ```bash
> ls .git/lost-found
> # commit
> [ "$(cat .git/lost-found/commit/*)" = "$(ls .git/lost-found/commit)" ] && echo same
> # same
> ```
>
> *Shows:* one file per dangling commit, named by the hash and containing it.
>
> **Task 3 — the `ORIG_HEAD` trap**
>
> ```bash
> L=$(ls .git/lost-found/commit)
> [ "$(git rev-parse ORIG_HEAD)" = "$L" ] && echo "ORIG_HEAD holds it"
> # ORIG_HEAD holds it
> git reset -q --hard HEAD
> [ "$(git rev-parse ORIG_HEAD)" = "$L" ] && echo "ORIG_HEAD holds it" || echo overwritten
> # overwritten
> ```
>
> *Shows:* right after `reset --hard HEAD~1`, `ORIG_HEAD` held the dropped
> commit, so `git reset --hard ORIG_HEAD` was the fastest recovery. Another
> `reset` overwrote it.
>
> **Task 4 — expire the reflog, then plain `fsck`**
>
> ```bash
> git reflog expire --expire=now --all
> git reflog | wc -l | tr -d ' '
> # 0
> git fsck | sed 's/ [0-9a-f]*$/ <h>/'
> # dangling commit <h>
> ```
>
> *Shows:* with the reflog empty nothing reaches the commit, so even plain
> `fsck` lists it.
>
> **Task 5 — recover it**
>
> ```bash
> git switch -q -c back "$L"
> git log --format=%s -1
> # lost one
> ```
>
> *Shows:* `fsck` found the commit; `git switch -c <name> <hash>` recovered it.
>
> **Task 6 — a dangling blob**
>
> ```bash
> echo hi | git hash-object -w --stdin > /dev/null
> git fsck --lost-found | sed 's/ [0-9a-f]*$/ <h>/'
> # dangling blob <h>
> cat .git/lost-found/other/*
> # hi
> ```
>
> *Shows:* a blob nothing reaches is listed too, and its contents (not its
> hash) are written under `other/`.
>
> **Task 7 — the deadline**
>
> ```bash
> git switch -q main
> git commit -q --allow-empty -m "second lost"
> git reset -q --hard HEAD~1
> git reflog expire --expire=now --all
> git gc -q
> git fsck --lost-found | grep -c commit
> # 1
> git gc -q --prune=now
> git fsck --lost-found | grep -c commit
> # 0
> ```
>
> *Shows:* a plain `gc` kept the unreachable commit (the grace period, Demo 24),
> so `fsck` still listed it; `gc --prune=now` deleted it and `fsck` found
> nothing. (`grep -c` prints `0` and exits 1 when nothing matches.)
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Recovering Lost Work

One continuous run in `src/recovery-lab/`, as `demoit`, starting from an empty
directory. Steps 1–4 use `ORIG_HEAD` across three operations; Steps 5–8 recover a
force-deleted branch from the reflog; Steps 9–12 build and recover a commit that
only `fsck` can find. Each step's block holds commands only; the **Expected:**
line says what to look for.

> **Note:** As in Demos 07–09 and 26, every committing step begins with two
> `export` lines pinning the author and committer dates, each with an explicit
> `+0000` offset, so every hash quoted here is identical on your machine. When
> you finish, run `unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE`.

### Step 1 — Create the repository with three commits

```bash
mkdir -p ~/git-mastery-labs/27-recovering-lost-work/src
cd ~/git-mastery-labs/27-recovering-lost-work/src
mkdir recovery-lab && cd recovery-lab
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
export GIT_AUTHOR_DATE="2024-04-02T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:00:00+0000"
printf 'v1\n' > app.js
git add app.js
git commit -m "Initial commit"
export GIT_AUTHOR_DATE="2024-04-02T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:05:00+0000"
printf 'v2\n' >> app.js
git commit -am "second commit"
export GIT_AUTHOR_DATE="2024-04-02T09:10:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:10:00+0000"
printf 'v3\n' >> app.js
git commit -am "third commit"
```

**Expected:** Three commits on `main`: `Initial commit` (`164b838`), `second
commit` (`7d9d7f4`) and `third commit` (`8bb21ab`).

### Step 2 — `reset --hard` writes `ORIG_HEAD`, and undoes with it

```bash
git reset --hard HEAD~1
cat .git/ORIG_HEAD
git reset --hard ORIG_HEAD
git log --oneline
```

**Expected:** `HEAD is now at 7d9d7f4 second commit`; `.git/ORIG_HEAD` holds
`8bb21abb87bd454d42db890779a13d52f38371e7`, the hash `third commit` had; then
`HEAD is now at 8bb21ab third commit` and the log lists all three commits.

> **Observation:** `git reset --hard ORIG_HEAD` needs no hash lookup, but it
> undoes only the most recent `reset`, `merge` or `rebase`: the next one
> overwrites `ORIG_HEAD` (Try it 1).

### Step 3 — A `merge` writes it too

```bash
export GIT_AUTHOR_DATE="2024-04-02T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:15:00+0000"
git switch -c feature
printf 'feature work\n' > feature.js
git add feature.js
git commit -m "feat: add feature work"
export GIT_AUTHOR_DATE="2024-04-02T09:20:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:20:00+0000"
git switch main
git merge --no-ff feature -m "merge feature"
cat .git/ORIG_HEAD
```

**Expected:** `Merge made by the 'ort' strategy.`, a merge commit (`e4293f3`),
and `.git/ORIG_HEAD` holding `8bb21abb87bd454d42db890779a13d52f38371e7`, the tip
of `main` from just before the merge.

### Step 4 — A `rebase` that replays a commit writes it too

```bash
export GIT_AUTHOR_DATE="2024-04-02T09:25:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:25:00+0000"
git switch -c topic
printf 'topic work\n' > topic.js
git add topic.js
git commit -m "feat: topic work"
export GIT_AUTHOR_DATE="2024-04-02T09:30:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:30:00+0000"
git switch main
printf 'v4\n' >> app.js
git commit -am "chore: main moved on"
export GIT_AUTHOR_DATE="2024-04-02T09:35:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T09:35:00+0000"
git switch topic
git rebase main
cat .git/ORIG_HEAD
git switch main
git merge --ff-only topic
git branch -d topic
```

**Expected:** `topic` is replayed onto `main`'s new tip (`e962230`) and gets a new
hash, `8d164ac`. The rebase prints `Successfully rebased and updated
refs/heads/topic.` (a terminal overwrites its `Rebasing (1/1)` progress line in
place). `.git/ORIG_HEAD` holds `4fae47e8a3e81f498574ab390f765f7c397f7047`, the
hash `feat: topic work` had before the rebase. The fast-forward prints `Updating
e962230..8d164ac`, and `Deleted branch topic (was 8d164ac).`

> **Observation:** The old `feat: topic work` commit (`4fae47e`) still exists
> in the object database. No branch points at it any more, so it is the
> dangling leftover Step 11 meets.

> **Checkpoint:** The `ORIG_HEAD` part is complete. The next steps force-delete
> a branch and recover it: a fresh scenario in the same repository.

### Step 5 — Make a branch with real work, then force-delete it

```bash
export GIT_AUTHOR_DATE="2024-04-02T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T10:00:00+0000"
git switch -c to-delete
printf 'important work\n' > important-file.js
git add -A
git commit -m "critical work on to-delete branch"
git switch main
git branch -D to-delete
```

**Expected:** `[to-delete 5e9263a] critical work on to-delete branch`, then
`Deleted branch to-delete (was 5e9263a).` `-D` is the forced form of `-d`
(Demo 09).

### Step 6 — Confirm `log --all` shows nothing

```bash
git log --all --oneline | grep "critical work"
```

**Expected:** No output, and exit status 1: `log --all` walks only existing
refs, and this branch's ref is exactly what is gone.

### Step 7 — Read `HEAD`'s reflog

```bash
git reflog
git reflog | grep to-delete
```

**Expected:** `HEAD`'s reflog, newest first; the block below is the real
output. The second command prints three lines: the checkout onto the branch,
the commit made there and the checkout away.

**Verified live** — `HEAD`'s reflog:

```bash
git reflog
# 8d164ac HEAD@{0}: checkout: moving from to-delete to main
# 5e9263a HEAD@{1}: commit: critical work on to-delete branch
# 8d164ac HEAD@{2}: checkout: moving from main to to-delete
# 8d164ac HEAD@{3}: merge topic: Fast-forward
# e962230 HEAD@{4}: checkout: moving from topic to main
# 8d164ac HEAD@{5}: rebase (finish): returning to refs/heads/topic
# 8d164ac HEAD@{6}: rebase (pick): feat: topic work
# e962230 HEAD@{7}: rebase (start): checkout main
# 4fae47e HEAD@{8}: checkout: moving from main to topic
# e962230 HEAD@{9}: commit: chore: main moved on
# e4293f3 HEAD@{10}: checkout: moving from topic to main
# 4fae47e HEAD@{11}: commit: feat: topic work
# e4293f3 HEAD@{12}: checkout: moving from main to topic
# e4293f3 HEAD@{13}: merge feature: Merge made by the 'ort' strategy.
# 8bb21ab HEAD@{14}: checkout: moving from feature to main
# 1689cab HEAD@{15}: commit: feat: add feature work
# 8bb21ab HEAD@{16}: checkout: moving from main to feature
# 8bb21ab HEAD@{17}: reset: moving to ORIG_HEAD
# 7d9d7f4 HEAD@{18}: reset: moving to HEAD~1
# 8bb21ab HEAD@{19}: commit: third commit
# 7d9d7f4 HEAD@{20}: commit: second commit
# 164b838 HEAD@{21}: commit (initial): Initial commit
```

> **Observation:** The commit is `HEAD@{1}`. Searching for the branch name works
> here because `HEAD`'s reflog records each `checkout` with both branch names
> (`moving from main to to-delete`), and `branch -D` removed the branch's own
> reflog but not `HEAD`'s. It would not work for a branch that was never
> checked out: a commit then reaches `HEAD`'s reflog only if you made it from
> there. When the name finds nothing, read the entries or search for the
> message you remember.

### Step 8 — Recover it by hash

```bash
git switch -c to-delete-recovered 5e9263a
git log --oneline -1
```

**Expected:** `Switched to a new branch 'to-delete-recovered'`, then `5e9263a
critical work on to-delete branch`.

> **Observation:** The hash in Step 5's `Deleted branch ... (was <hash>)` line
> was enough on its own. The reflog is the next place to look if it has
> scrolled away.

> **Checkpoint:** The reflog recovery is complete. Steps 9–12 build a harder
> case in the same repository: a commit nothing but the object database names.

### Step 9 — Drop a commit, and see where `ORIG_HEAD` points

```bash
git switch main
export GIT_AUTHOR_DATE="2024-04-02T10:30:00+0000"
export GIT_COMMITTER_DATE="2024-04-02T10:30:00+0000"
printf 'orphan work\n' > orphan.js
git add -A
git commit -m "orphaned commit, about to lose all refs"
git reset --hard HEAD~1
cat .git/ORIG_HEAD
```

**Expected:** `[main 2a31310] orphaned commit, about to lose all refs`, then
`HEAD is now at 8d164ac feat: topic work`. `.git/ORIG_HEAD` holds
`2a3131056b9a8070d44a0b5b70f67b7ddf5f0266`: the commit just discarded.

> **Observation:** At this point `git reset --hard ORIG_HEAD` would bring the
> commit straight back, and so would the reflog (`HEAD@{1}`). To practise the
> last resort, take both away: Step 10 overwrites `ORIG_HEAD` and expires the
> reflog.

### Step 10 — Remove every other trace

```bash
git reset --hard HEAD
cat .git/ORIG_HEAD
git reflog expire --expire=now --all
git reflog | grep -i orphan
git reflog | wc -l
```

**Expected:** `HEAD is now at 8d164ac feat: topic work`; `.git/ORIG_HEAD` now
holds `8d164ace2be8b533766431a754de0c7e2ec0d7bf`, the current tip, not the
dropped commit. The `grep` prints nothing (exit status 1) and `wc -l` prints
`0`: the reflog is empty. `--all` expired every ref's reflog, including the
entries left by Step 4's rebase.

### Step 11 — `fsck` finds it, among more than one candidate

```bash
git fsck --lost-found | LC_ALL=C sort -k3
git fsck --lost-found | LC_ALL=C sort -k3 | while read _ _ h; do echo "$h  $(git log -1 --format=%s "$h")"; done
```

**Expected:** Two dangling commits, listed here by hash order (the order `fsck`
prints is not fixed), then each with its message. The block below is the real
output.

**Verified live** — the candidates:

```bash
git fsck --lost-found | LC_ALL=C sort -k3
# dangling commit 2a3131056b9a8070d44a0b5b70f67b7ddf5f0266
# dangling commit 4fae47e8a3e81f498574ab390f765f7c397f7047
git fsck --lost-found | LC_ALL=C sort -k3 | while read _ _ h; do echo "$h  $(git log -1 --format=%s "$h")"; done
# 2a3131056b9a8070d44a0b5b70f67b7ddf5f0266  orphaned commit, about to lose all refs
# 4fae47e8a3e81f498574ab390f765f7c397f7047  feat: topic work
```

> **Observation:** `fsck` reports every commit nothing reaches and cannot say
> which one you want. `feat: topic work` is Step 4's pre-rebase leftover; the
> message `orphaned commit, about to lose all refs` identifies the target. (Step
> 8's commit is not listed: the recovered branch reaches it.)

### Step 12 — Recover it

```bash
git switch -c orphan-recovered 2a3131056b9a8070d44a0b5b70f67b7ddf5f0266
git log --oneline -1
```

**Expected:** `Switched to a new branch 'orphan-recovered'`, then `2a31310
orphaned commit, about to lose all refs`.

> **Observation:** This worked after the reflog was empty because the object was
> still in `.git/objects/`. Once `git gc --prune=now` deletes it, this last
> resort is gone too (Demo 24, Try it 2 Task 7).

---

## Part 4 — Decision Guide: Which Recovery Tool?

| Symptom or Goal | Tool | Why this one |
|---|---|---|
| The mistake was the most recent `reset`, `merge` or `rebase`, and none has run since | `git reset --hard ORIG_HEAD` | No hash lookup (Steps 2–4) |
| The mistake was a few operations ago, or `ORIG_HEAD` was overwritten | `git reflog` | `HEAD`'s reflog keeps each place it pointed until the entry expires (Steps 5–8) |
| A branch was force-deleted | The hash in `branch -D`'s output, or `git reflog` | `HEAD`'s reflog still has the commits made while it was checked out (Steps 5–8) |
| The reflog entry is gone and `gc --prune=now` has not run | `git fsck --lost-found` | It needs no ref or reflog entry (Steps 9–12) |
| `fsck --lost-found` lists more than one commit | `git log -1 --format=%s <hash>` on each | Only the message tells them apart (Step 11) |
| `git gc --prune=now` has already run | Nothing | The object is deleted (Demo 24) |

### Can I get it back? What each destructive command leaves

| You ran | What was discarded | Survives `gc --prune=now`? | Where to look |
|---|---|---|---|
| `reset --hard` | A committed change | Yes, while `HEAD`'s reflog entry lasts (Try it 3, Task 1) | `ORIG_HEAD`, then `git reflog` |
| `commit --amend` | The old commit | Yes, same reflog entry (Task 2) | `git reflog` (`HEAD@{1}`); not `ORIG_HEAD` (Demo 08) |
| `branch -D` | The branch name | Yes, if `HEAD`'s reflog recorded the commit (Task 3) | The printed hash, then `git reflog` |
| `stash drop` | The stash commit | No: `stash drop` removes the stash's reflog entry, and `--prune=now` deletes the commit (Task 4) | The hash `drop` printed, until then `git fsck --lost-found` (Demo 09) |
| `reset --hard`, `clean -f` | Edits or files never staged or committed | Never an object | Nowhere (Demo 09) |

The reflog windows (90 days, and 30 days for an unreachable commit) and the
two-week grace period are documentation-based: Demos 09 and 24 name where they
are read.

> **Try it 3 — what survives `gc --prune=now`** · about 7 minutes
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo a > a && git add a && git commit -q -m "Initial commit"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # Initial commit
> ```
>
> **Task 1 — `reset --hard` on a commit**
>
> ```bash
> git commit -q --allow-empty -m keep
> K=$(git rev-parse HEAD)
> git reset -q --hard HEAD~1
> git gc -q --prune=now
> git cat-file -e $K && echo present || echo gone
> # present
> ```
>
> *Shows:* `gc --prune=now` does not expire the reflog, so the reflog entry kept
> the commit.
>
> **Task 2 — `commit --amend`**
>
> ```bash
> git commit -q --allow-empty -m old
> O=$(git rev-parse HEAD)
> git commit -q --amend --allow-empty -m new
> git gc -q --prune=now
> git cat-file -e $O && echo present || echo gone
> # present
> ```
>
> *Shows:* the replaced commit is still there, through `HEAD@{1}`.
>
> **Task 3 — `branch -D`**
>
> ```bash
> git switch -q -c br && git commit -q --allow-empty -m "br work"
> B=$(git rev-parse HEAD)
> git switch -q main && git branch -D -q br
> git gc -q --prune=now
> git cat-file -e $B && echo present || echo gone
> # present
> git reflog | grep -c "br work"
> # 1
> ```
>
> *Shows:* the branch is gone, but `HEAD`'s reflog still names its commit.
>
> **Task 4 — `stash drop`**
>
> ```bash
> echo x >> a && git stash push -q
> S=$(git rev-parse stash@{0})
> git stash drop -q
> git cat-file -e $S && echo present || echo gone
> # present
> git gc -q --prune=now
> git cat-file -e $S && echo present || echo gone
> # gone
> ```
>
> *Shows:* a dropped stash is still an object until `gc` prunes it, and
> `--prune=now` deletes it at once, because nothing, not even a reflog entry,
> reaches it.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# ORIG_HEAD (fastest, single most recent operation only)
# ─────────────────────────────────────────────────────
cat .git/ORIG_HEAD                # inspect directly
git reset --hard ORIG_HEAD        # undo the last reset/merge/rebase

# ─────────────────────────────────────────────────────
# REFLOG (broader window, one log per ref)
# ─────────────────────────────────────────────────────
git reflog                        # HEAD's reflog
git reflog show <branch>          # one branch's own reflog
git reflog show refs/stash        # the stash's reflog
git reflog | grep <term>          # a branch name, or a message you remember
git switch -c <name> <hash>       # recreate a branch from a recovered hash

# ─────────────────────────────────────────────────────
# FSCK (last resort, needs no ref and no reflog entry)
# ─────────────────────────────────────────────────────
git fsck --lost-found             # list dangling objects, write .git/lost-found/
ls .git/lost-found/commit/        # dangling commit hashes as file names
git fsck --lost-found | while read _ _ h; do
  echo "$h  $(git log -1 --format=%s "$h")"   # read each candidate's message
done
git switch -c <name> <hash>       # recover it once identified
```

---

## What You Learned

- ✅ Saw `ORIG_HEAD` written by `reset`, `merge` and a rebase that replays a
  commit, and that a rebase with nothing to replay writes nothing while a merge
  that is already up to date still does (Steps 2–4, Try it 1)
- ✅ Force-deleted a branch, found nothing in `git log --all`, and recovered the
  commit from `HEAD`'s reflog (Steps 5–8)
- ✅ Found that `ORIG_HEAD` still held a "lost" commit after `reset --hard`, and
  how to build a case only `fsck` can solve (Steps 9–10, Try it 2)
- ✅ Used `fsck --lost-found`, sorted two candidates by message and recovered the
  right one (Steps 11–12)
- ✅ Learned what survives `gc --prune=now` after four destructive commands, and
  which tool to try first (Part 4, Try it 3)

---

## Key Takeaways

1. **`ORIG_HEAD` is a general safety pointer, not a `reset` detail.** Try it 1 and Steps 2–4: `reset`, `merge` and a rebase that replays a commit write the tip from before the operation. A rebase with nothing to replay writes nothing; a merge that was already up to date does.

2. **`ORIG_HEAD` holds only the last operation, and a later `reset` overwrites it.** Try it 2, Task 3: right after `reset --hard HEAD~1` it held the discarded commit; after `reset --hard HEAD` it did not.

3. **A force-deleted branch's last commit is still in `HEAD`'s reflog.** Steps 5–8: `git log --all` shows nothing because the branch ref is gone, and the hash from `branch -D`'s own output or from `git reflog` recreates the branch.

4. **Searching the reflog for a branch name works because checkouts record it.** Step 7: three lines matched `to-delete`. A branch you never checked out leaves no such line.

5. **`fsck --lost-found` does not count reflogs, and plain `fsck` does.** Try it 2, Task 1: the dropped commit was listed by `--lost-found` while the reflog still held it, and by plain `fsck` only after `reflog expire`.

6. **`fsck` lists everything nothing reaches and cannot say which you want.** Step 11: a rebase's leftover came up beside the target; read each message.

7. **`fsck` works only while the object exists.** After a plain `gc` the commit was still found (kept for two weeks, Demo 24); after `gc --prune=now` it was gone (Try it 2, Task 7; Demo 24).

8. **After `gc --prune=now`, only a dropped stash is lost of the four.** Try it 3: `reset --hard`, an amend and `branch -D` left a reflog entry; a dropped stash had none.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `cat .git/ORIG_HEAD` | Inspect the pointer directly |
| `git reset --hard ORIG_HEAD` | Undo the most recent reset, merge or rebase |
| `git reflog` | `HEAD`'s reflog |
| `git reflog show <ref>` | One ref's own reflog |
| `git reflog \| grep <term>` | Search `HEAD`'s reflog for a branch name or a message |
| `git switch -c <name> <hash>` | Recreate a branch from a recovered commit |
| `git reflog expire --expire=now --all` | Expire every reflog (used here to build the last-resort case) |
| `git fsck --lost-found` | List dangling objects and write them under `.git/lost-found/` |
| `ls .git/lost-found/commit/` | Dangling commit hashes as file names |
| `git log -1 --format=%s <hash>` | Read a candidate commit's message |
| `git branch -D <branch>` | Force-delete a branch (Demo 09) |
| `git cat-file -e <hash>` | Exit 0 if the object exists, non-zero if not |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git reset --hard ORIG_HEAD` does not undo the mistake | Another `reset`, `merge` or rebase wrote `ORIG_HEAD` since | Use `git reflog` for anything further back |
| A deleted branch's commits are not in `git log --all` | Expected: `log --all` walks existing refs only | Read `git reflog`, or use the hash `branch -D` printed |
| `git reflog \| grep <branch>` finds nothing | The branch was never checked out, so `HEAD`'s reflog has no line naming it | Search for a commit message you remember, or read the entries |
| A commit is not in the reflog | The entry expired, or `reflog expire` removed it | `git fsck --lost-found` |
| `fsck --lost-found` lists several commits | Any earlier rebase, amend or reset leaves its own dangling commit | `git log -1 --format=%s <hash>` on each (Step 11) |
| `fsck --lost-found` does not list the commit | `git gc --prune=now` deleted it, or it is still reachable | Nothing to recover if deleted; if reachable, `git log --all` finds it |
| A "lost" commit is listed in `ORIG_HEAD` | `ORIG_HEAD` still holds it after a `reset` | `git reset --hard ORIG_HEAD` is faster than `fsck` (Step 9) |
| Later demos show odd commit dates | `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` are still exported | `unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/27-recovering-lost-work/src/break-fix
cd ~/git-mastery-labs/27-recovering-lost-work/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
export GIT_AUTHOR_DATE="2024-05-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:00:00+0000"
printf 'base\n' > app.js
git add -A
git commit -m "base commit"
```

Now run each scenario block in order, diagnose it, and name the recovery tool.
No looking anything up.

```bash
# Scenario 1 — a rebase that squashed the wrong commit, immediately regretted
export GIT_AUTHOR_DATE="2024-05-01T09:04:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:04:00+0000"
printf 'setup\n' >> app.js
git commit -am "chore: pre-work setup"
export GIT_AUTHOR_DATE="2024-05-01T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:05:00+0000"
printf 'work\n' > work.js
git add -A
git commit -m "some work"
export GIT_AUTHOR_DATE="2024-05-01T09:06:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:06:00+0000"
# the next line squashes "some work" into the commit before it, headlessly
GIT_SEQUENCE_EDITOR="sed -i.bak '2s/^pick/squash/'" GIT_EDITOR=true git rebase -i HEAD~2
git log --oneline
# What is the FASTEST recovery here, and why?

# Scenario 2 — a branch deleted several operations ago
export GIT_AUTHOR_DATE="2024-05-01T09:10:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:10:00+0000"
git switch -c old-feature
printf 'old feature\n' > old.js
git add -A
git commit -m "feat: old feature work"
git switch main
git branch -D old-feature
export GIT_AUTHOR_DATE="2024-05-01T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:15:00+0000"
printf 'unrelated 1\n' >> app.js
git commit -am "chore: unrelated change 1"
export GIT_AUTHOR_DATE="2024-05-01T09:20:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:20:00+0000"
git switch -c another
printf 'another\n' > another.js
git add -A
git commit -m "feat: another change"
git switch main
git merge --no-ff another -m "merge another"
git log --format='%H %s' -1 ORIG_HEAD
# Does ORIG_HEAD help get old-feature back? What does?

# Scenario 3 — a discarded commit, a later reset, the reflog expired, and
# git gc --prune=now has NOT been run
export GIT_AUTHOR_DATE="2024-05-01T09:25:00+0000"
export GIT_COMMITTER_DATE="2024-05-01T09:25:00+0000"
printf 'needed later\n' > needed.js
git add -A
git commit -m "feat: needed later, oops discarded"
git reset --hard HEAD~1
git reset --hard HEAD
git reflog expire --expire=now --all
git fsck --lost-found | LC_ALL=C sort -k3
# More than one line prints here. How do you tell them apart, and what is the
# time limit?
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — a rebase that squashed the wrong commit**

```bash
git log --oneline
# 3d262d0 chore: pre-work setup
# c488b1f base commit
```

`git reset --hard ORIG_HEAD` is the fastest recovery: the rebase was the most
recent operation and a rebase that replays commits writes `ORIG_HEAD` (Step 4).

```bash
git reset --hard ORIG_HEAD
# HEAD is now at f6786cf some work
git log --oneline
# f6786cf some work
# 54e41d5 chore: pre-work setup
# c488b1f base commit
```

The squashed commit `3d262d0` is now dangling; it is one of Scenario 3's
candidates.

---

**Error 2 — a branch deleted several operations ago**

```bash
git log --format='%H %s' -1 ORIG_HEAD
# 2c1d1924988e646e53935f7933f7c992e45d8786 chore: unrelated change 1
```

`ORIG_HEAD` does not help: the merge of `another` overwrote it, and it never
held the deleted branch's commit. `git reflog` does: `HEAD`'s reflog recorded
the commit while `old-feature` was checked out.

```bash
git reflog | grep old-feature
# f6786cf HEAD@{5}: checkout: moving from old-feature to main
# f6786cf HEAD@{7}: checkout: moving from main to old-feature
git reflog | grep "old feature"
# f1d2641 HEAD@{6}: commit: feat: old feature work
```

Fix: `git switch -c old-feature-recovered f1d2641`. The branch name matches the
two checkout lines but not the commit; the message finds the commit.

---

**Error 3 — reflog expired, `gc --prune=now` not run**

```bash
git fsck --lost-found | LC_ALL=C sort -k3
# dangling commit 3d262d03711d53368643077940ce6f78bd3e0f2c
# dangling commit 8933c0b8ccb78b93ffd9c0a907a6894cc0aef9e6
# dangling commit f1d26410ec53f811dd79efceb97bcf5d9610dc85
git fsck --lost-found | LC_ALL=C sort -k3 | while read _ _ h; do echo "$h  $(git log -1 --format=%s "$h")"; done
# 3d262d03711d53368643077940ce6f78bd3e0f2c  chore: pre-work setup
# 8933c0b8ccb78b93ffd9c0a907a6894cc0aef9e6  feat: needed later, oops discarded
# f1d26410ec53f811dd79efceb97bcf5d9610dc85  feat: old feature work
```

`git fsck --lost-found` is the tool, because the later `reset --hard HEAD`
overwrote `ORIG_HEAD` (without that line `git reset --hard ORIG_HEAD` would
have been faster) and the reflog is empty. Three commits are listed: the target
(`feat: needed later, oops discarded`), Scenario 1's squashed commit and
Scenario 2's never-recovered branch. Tell them apart by message.

Fix: `git switch -c needed-recovered 8933c0b8ccb78b93ffd9c0a907a6894cc0aef9e6`.

The time limit: this works while the objects exist. `git gc --prune=now` would
delete all three at once (Demo 24).

</details>

---

## Interview Prep

**Q1. A teammate ran `git reset --hard` by mistake and noticed at once. What is the fastest fix, and why does it work?**
`git reset --hard ORIG_HEAD`. `reset` wrote the commit `HEAD` pointed at before it into `ORIG_HEAD` (Step 2), so the same command undoes it with no hash lookup. The limit: only the latest `reset`, `merge` or rebase that wrote it; another such command overwrites it (Try it 2, Task 3), and `git reflog` is the next place to look.

**Q2. Someone force-deleted a branch and `git log --all` shows nothing. Is the work gone?**
No. `log --all` walks existing refs, and the branch's ref is what was deleted (Step 6). The commits are still in the object database. `branch -D` printed the hash (`was <hash>`), and `HEAD`'s reflog still has the commits made while the branch was checked out; `git switch -c <name> <hash>` recreates the branch (Steps 7–8). It stays recoverable until the reflog entry expires and `gc` prunes the object (Demo 24).

**Q3. What is the difference in scope between `git reflog` and `git fsck --lost-found`?**
A reflog is kept per ref: `HEAD` has one and each branch has its own, and deleting a branch removes its own reflog but not `HEAD`'s (Steps 5–7). It lists commits that passed through a ref, until the entry expires. `fsck --lost-found` walks the object database and ignores reflogs, so it finds a commit with no entry anywhere (Steps 9–12, Try it 2), as long as the object still exists.

**Q4. Is there a deadline for `fsck --lost-found`?**
Yes: the object must still exist. After the reflog is expired a plain `gc` keeps it for two weeks (the grace period), and `fsck` still finds it; `gc --prune=now` deletes it (Demo 24; Try it 2, Task 7). Fully expiring the reflog is not what removes it.

**Q5. `git fsck --lost-found` printed three dangling commits. How do you find the one you want?**
Read each one's message: `git log -1 --format=%s <hash>` (Step 11, Break-Fix 3). `fsck` lists everything nothing reaches and cannot say which you want; a rebase or an earlier recovery leaves its own dangling commit.

---

## What's Next

**Next: Demo 28 — Scenario: Debugging with Git.**

Section 7 continues with debugging: `git blame` (`-w`, the three `-C` levels),
`-S` against `-G`, and `bisect run` with a script that exists at every checkout.

---

## References

| Topic | Resource |
|---|---|
| git-reflog | https://git-scm.com/docs/git-reflog |
| git-fsck | https://git-scm.com/docs/git-fsck |
| git-reset (`ORIG_HEAD`) | https://git-scm.com/docs/git-reset |
| Git Internals — Maintenance and Data Recovery (Pro Git) | https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery |

---

## Appendix — Anki Cards

**27-recovering-lost-work-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::27-recovering-lost-work
#separator:Comma
#columns:Front,Back,Tags
"Which commands write ORIG_HEAD, and which cases do not?","reset, merge and a rebase that replays commits all write the tip from before the operation. A rebase with nothing to replay writes nothing; a merge that was already up to date still writes it (Try it 1).","demo27 recovery orig-head writers"
"What is the limit of ORIG_HEAD as a recovery tool?","It holds one value: the next reset, merge or rebase overwrites it, so it only undoes the most recent one.","demo27 recovery orig-head single-slot"
"After git reset --hard HEAD~1, where is the commit you just discarded?","Still in ORIG_HEAD (and in HEAD's reflog). git reset --hard ORIG_HEAD brings it back; fsck is needed only once ORIG_HEAD is overwritten and the reflog is gone.","demo27 recovery orig-head-trap"
"Does git log --all show a force-deleted branch's commits?","No: it walks existing refs only. The commits stay in the object database; the hash printed by branch -D, or HEAD's reflog, recovers them with git switch -c <name> <hash>.","demo27 recovery deleted-branch"
"Why does git reflog | grep <branch-name> find a deleted branch's commit?","HEAD's reflog records each checkout as moving from X to <branch>, so the name appears in the checkout lines (and in the commit message if it repeats it). It finds nothing for a branch that was never checked out.","demo27 recovery reflog-grep"
"Does git fsck --lost-found count reflog entries as reaching a commit?","No. It lists a dropped commit while the reflog still holds it. Plain git fsck counts reflogs, so it lists the commit only after reflog expire.","demo27 recovery fsck-reflogs"
"What does git fsck --lost-found write to disk?","One file per dangling object under .git/lost-found/: a commit's hash in commit/<hash>; a tag's hash and a blob's contents in other/<hash>.","demo27 recovery lost-found-files"
"fsck --lost-found lists several dangling commits. How do you choose?","git log -1 --format=%s <hash> on each; fsck cannot say which you want, and a rebase or an earlier recovery leaves its own dangling commit.","demo27 recovery fsck-candidates"
"Until when can fsck --lost-found find a dropped commit?","While the object exists: a plain gc keeps it two weeks in a cruft pack after the reflog is expired; gc --prune=now deletes it.","demo27 recovery fsck-deadline"
"After gc --prune=now, which of reset --hard, amend, branch -D and stash drop is lost?","Only the dropped stash: the other three leave a reflog entry in HEAD's reflog, and stash drop removes the stash's own reflog entry (Try it 3).","demo27 recovery prune-now-survivors"
"What is the recovery decision order?","1) git reset --hard ORIG_HEAD for the last reset, merge or rebase. 2) git reflog for anything recent. 3) git fsck --lost-found when no entry remains, before gc --prune=now.","demo27 recovery decision-order"
```

---

## Appendix — Quiz

**27-recovering-lost-work-quiz.md:**

````markdown
# Quiz — Demo 27: Recovering Lost Work

> One correct answer per question unless stated otherwise.
> Target: 9 of 11 or better before moving to Demo 28.

---

**Q1.** Which commands write `ORIG_HEAD`?

- A) Only `reset`
- B) `reset`, `merge` and a rebase that replays commits
- C) Only `merge`
- D) Only `rebase`

<details>
<summary>Answer</summary>

**B** — Try it 1 and Steps 2–4.

</details>

---

**Q2.** What is the limit of `ORIG_HEAD` as a recovery tool?

- A) It expires after 24 hours
- B) It needs a network
- C) It holds one value, so the next reset, merge or rebase overwrites it
- D) It works only on `main`

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 3.

</details>

---

**Q3.** Does `git log --all` show a force-deleted branch's commits?

- A) No: it walks existing refs, and the branch's ref is gone
- B) Only for annotated commits
- C) Only within 24 hours
- D) Yes, always

<details>
<summary>Answer</summary>

**A** — Step 6; the commits are still in the object database.

</details>

---

**Q4.** Why did `git reflog | grep to-delete` find the branch's commit in Step 7?

- A) The reflog stores branch names next to every commit hash
- B) `grep` reads the object database
- C) The branch was merged first
- D) `HEAD`'s reflog records each checkout with the branch name, and the commit was made while it was checked out

<details>
<summary>Answer</summary>

**D** — Three lines matched. A branch never checked out leaves no such line.

</details>

---

**Q5.** A dropped commit is still named by `HEAD`'s reflog. What does `git fsck --lost-found` do?

- A) Lists it as dangling, because it does not count reflog entries
- B) Lists nothing, as plain `git fsck` does
- C) Deletes it
- D) Recovers it into a new branch

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 1. Plain `fsck` counts reflogs and lists nothing.

</details>

---

**Q6.** You run `git reset --hard HEAD~1` and regret it at once. What is the fastest fix?

- A) `git fsck --lost-found`
- B) `git reflog expire`
- C) `git reset --hard ORIG_HEAD`
- D) There is none

<details>
<summary>Answer</summary>

**C** — `ORIG_HEAD` holds the discarded commit until another reset, merge or rebase overwrites it (Step 9).

</details>

---

**Q7.** What does `git fsck --lost-found` write for a dangling commit?

- A) A new branch
- B) A file under `.git/lost-found/commit/` named by the hash and containing it
- C) An entry in the reflog
- D) Nothing; it only prints

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2. Blob contents and tag hashes go under `other/`.

</details>

---

**Q8.** Until when can `fsck --lost-found` find a dropped commit?

- A) Only 24 hours
- B) Only while the reflog has an entry
- C) Always
- D) While the object exists: a plain `gc` keeps it for the grace period and `gc --prune=now` deletes it

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 7, and Demo 24.

</details>

---

**Q9.** What is the order of the recovery tools, fastest and narrowest first?

- A) `fsck` → `reflog` → `ORIG_HEAD`
- B) `reflog` → `ORIG_HEAD` → `fsck`
- C) `ORIG_HEAD` → `reflog` → `fsck --lost-found`
- D) All three are equal

<details>
<summary>Answer</summary>

**C** — Part 4.

</details>

---

**Q10.** After `gc --prune=now`, which discarded thing is lost?

- A) A dropped stash
- B) A commit discarded by `reset --hard`
- C) An amended commit
- D) A force-deleted branch's commit made while it was checked out

<details>
<summary>Answer</summary>

**A** — Try it 3: the other three had a reflog entry in `HEAD`'s reflog.

</details>

---

**Q11.** What does a rebase onto a branch the current one already contains do to `ORIG_HEAD`?

- A) It sets it to the branch tip
- B) It leaves it as it was: nothing is replayed, so nothing is written
- C) It deletes it
- D) It sets it to the root commit

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 4. A merge that was already up to date does write it.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 11/11 | Import the Anki cards and move to Demo 28 |
| 9–10 | Review the wrong answers, then proceed |
| 7–8 | Re-read the relevant sections, retry those questions |
| Below 7 | Re-read this demo and redo the walkthrough before proceeding |
````