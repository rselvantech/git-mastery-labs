# Demo 30a — Git Worktree & Sparse-Checkout

## Overview

Two problems, both solved without a second full clone.

- **Two branches at once.** You are in the middle of a feature and a hotfix
  needs a branch checked out now. `git worktree` gives the repository a second
  working directory on another branch, so nothing has to be stashed or
  committed half-done.
- **Less than the whole tree on disk.** In a large repository where you only
  work in one directory, `git sparse-checkout` writes only the directories you
  ask for into the working directory.

Everything below was **replayed** on Git 2.56.1 (and the Try it units on 2.43.0
with the same output). Where the demo says what a command is *for* or what the
documentation promises, the text is marked **documentation-based** and names the
page and the day it was read.

> **Back to the object model:** a linked worktree shares the main repository's history: the objects live once, in the main `.git`. The layout of a `.git` folder is in Demo 02 (Part 2).

**What this demo covers:**

- `git worktree add`, with an existing branch and with `-b` for a new one; where
  the history lives (Try it 1, Steps 1–3, 5)
- The refusal to check one branch out in two worktrees (Try it 1, Step 4)
- `git worktree list`, `remove` and `prune`: what refuses, what leaves a branch
  behind, and a worktree directory deleted by hand (Try it 2, Step 6, Break-Fix)
- `git sparse-checkout` in cone mode: `set`, `add`, `list`, `disable`, and what
  stays tracked (Try it 3, Steps 7–10)

> **Checkpoint note:** Part 3's walkthrough runs 10 steps in one repository.
> A natural stopping point is after Step 6, once the worktree steps are done; a
> matching marker sits there. Steps 7–10 continue in the same repository.

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 09 complete | `git stash`: the other answer to "I need another branch now" | You can say what a stash does with an untracked file |
| Demo 10 complete | A branch is a movable name for a commit | You can say what `git switch -c` creates |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 30a uses its own repositories: `src/taskflow/` with a worktree beside it
> in `src/hotfix-work/`, and `src/break-fix/`. It does not depend on any
> repository from an earlier demo.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git worktree add <path> <branch>` | A second working directory on another branch; its `.git` is a small file pointing into the main repository's `.git` (Try it 1, Steps 1–3) |
| One branch, one worktree | `add` and `switch` refuse a branch that another worktree has checked out (Try it 1, Step 4) |
| `git worktree add -b <new> <path>` | Creates the branch and the worktree in one command (Try it 1, Step 5) |
| `git worktree remove` | Refuses a worktree with modified or untracked files unless `--force`; leaves the branch behind (Try it 2, Step 6) |
| `git worktree prune` | Forgets a worktree whose directory was deleted by hand (Try it 2) |
| `git sparse-checkout set <dir>` | Cone mode (the default): the chosen directories, plus the files at the top level, are written to disk (Try it 3, Step 8) |
| Sparse is a working-directory matter | The files left out stay in the index and in history (Try it 3, Step 9) |
| `add`, `list`, `disable` | Extend, show, and undo the sparse set (Try it 3, Step 10) |

---

## Directory Structure

```
30a-worktree-sparse/
├── README.md                          # this file
├── 30a-worktree-sparse-anki.csv       # Anki flashcard deck
├── 30a-worktree-sparse-quiz.md        # standalone quiz
└── src/
    ├── try-it/                        # created by the Try it units
    ├── taskflow/                      # the walkthrough's main working tree
    ├── hotfix-work/                   # its second worktree (Step 1)
    └── break-fix/                     # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/hotfix-work/
src/break-fix/
```

`new-feature/` appears for one step of the walkthrough (Steps 5–6) and
`tmp-work/` in the Break-Fix; both are created and removed within the session.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 29.*

1. A required status check stays "Pending" on a pull request. What is the first
   thing to look at in the workflow?
2. Why does `git describe` find no tag in a depth-1 checkout?
3. Which commit types does `semantic-release`'s default analyzer release for?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** A path or branch filter that skipped the workflow: GitHub's page says a
skipped workflow's checks remain "Pending" (Demo 29, Part 2).

**2.** The checkout took one commit, and a tag on an older commit did not come
with it (Demo 29, Try it 1).

**3.** Breaking change: major; `feat`: minor; `fix` and `perf`: patch. A commit
that matches no rule, such as `chore` or `docs`, gets none (Demo 29, Part 3).

</details>

---

## Part 1 — `git worktree`: A Second Working Directory

**The problem it solves:** you are partway through a feature and need to look
at, or fix, another branch without committing the half-finished work or
stashing it.

**Documentation-based.** Source: the `git worktree` page,
https://git-scm.com/docs/git-worktree (stored copy retrieved 2026-12-25). It
opens: "Manage multiple working trees attached to the same repository."

### Command introduction — `git worktree`

```bash
NAME
  git worktree -- manage multiple working trees attached to one repository

SYNTAX
  git worktree add <path> <branch>      a new working tree on an existing branch
  git worktree add -b <new> <path>      create the branch and the tree together
  git worktree list                     every working tree, its commit, its branch
  git worktree remove <path>            delete a working tree
  git worktree prune                    forget working trees whose directory is gone

OPTIONS
  -b <new-branch>   Create <new-branch> at the commit the worktree starts from
                    (the current HEAD unless another commit-ish is given).
  -f, --force       For `add`: override the refusal described below.
                    For `remove`: remove a worktree that has modified or
                    untracked files.

WHY
  Each worktree has its own working files, index and checked-out branch, and
  they all share one history. You can leave a feature half-done in one
  directory and fix a bug in another.

PRECONDITION
  A repository with at least one commit. The branch you name must not already
  be checked out in another worktree.

SCENARIOS
  A hotfix in the middle of feature work; comparing two versions side by side;
  running a long build or test on one branch while you edit another.

WHAT IT DOES
  `add` creates the directory, checks the branch out into it and registers it
  under the main repository's `.git/worktrees/`. The new directory's `.git` is a
  file, not a folder. `remove` deletes the directory and the registration.
  The branch and its commits stay.
```

The page's own words for the three behaviours this demo shows:

- `add`: "By default, `add` refuses to create a new worktree when
  *<commit-ish>* is a branch name and is already checked out by another
  worktree, or if *<path>* is already assigned to some worktree but is missing
  (for instance, if *<path>* was deleted manually). This option overrides these
  safeguards."
- `remove`: "Remove a worktree. Only clean worktrees (no untracked files and no
  modification in tracked files) can be removed. Unclean worktrees or ones with
  submodules can be removed with `--force`. The main worktree cannot be
  removed."
- `prune`: "Remove worktree information in `$GIT_DIR/worktrees` for worktrees
  whose working trees are missing. Useful after manually removing a working tree
  that is no longer needed (but use "git worktree remove" next time you want to
  do so)."

> **Try it 1 — a second worktree, shared history, one branch at a time** ·
> about 7 minutes
>
> The `short` function cuts a path in a message down to its last part. A small
> `wl` function prints each worktree as its folder name and branch,
> sorted by name, so the output is the same on every machine.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it` folder
> there; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main main
> cd main
> git config user.name tryit && git config user.email tryit@lab.local
> short() { sed "s|'[^']*/\([^/']*\)'|'\1'|"; }
> wl() { git worktree list | awk '{n=split($1,a,"/"); s=a[n] " " $3;
>   if (NF>3) s=s " " $4; print s}' | sort; }
> echo base > app.js && git add app.js && git commit -q -m "base commit"
> git switch -q -c hotfix
> echo fix > hotfix.js && git add hotfix.js && git commit -q -m "hotfix work"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch --format='%(refname:short)'
> # hotfix
> # main
> wl
> # main [main]
> ```
>
> **Task 1 — add a worktree on an existing branch**
>
> ```bash
> git worktree add -q ../hotfix-wt hotfix
> wl
> # hotfix-wt [hotfix]
> # main [main]
> git -C ../hotfix-wt branch --show-current
> # hotfix
> ```
>
> *Shows:* a second directory, `hotfix-wt`, beside the repository, on `hotfix`.
> The first one is still on `main`.
>
> **Task 2 — the history is shared, not copied**
>
> ```bash
> test -d .git && echo "main/.git is a folder"
> # main/.git is a folder
> test -f ../hotfix-wt/.git && echo "hotfix-wt/.git is a file"
> # hotfix-wt/.git is a file
> git -C ../hotfix-wt rev-parse --git-common-dir | sed 's|.*/||'
> # .git
> git -C ../hotfix-wt log --format=%s
> # hotfix work
> # base commit
> ```
>
> *Shows:* the worktree's `.git` is a file, not a copy of the repository. Its
> common directory is the main repository's `.git`, and it sees the whole
> history. (`rev-parse --git-common-dir` prints a full path; the `sed` keeps its
> last part.)
>
> **Task 3 — one branch, one worktree**
>
> ```bash
> git switch hotfix 2>&1 | short
> # fatal: 'hotfix' is already used by worktree at 'hotfix-wt'
> git worktree add ../again hotfix 2>&1 | tail -1 | short
> # fatal: 'hotfix' is already used by worktree at 'hotfix-wt'
> ```
>
> *Shows:* both `switch` and `add` refuse a branch that another worktree holds,
> and name the worktree. (The `sed` shortens the path in the message.)
>
> **Task 4 — a new branch and its worktree together**
>
> ```bash
> git worktree add -q -b feature/new ../new-wt
> wl
> # hotfix-wt [hotfix]
> # main [main]
> # new-wt [feature/new]
> git -C ../new-wt log --format=%s -1
> # base commit
> ```
>
> *Shows:* `-b` made the branch and the worktree in one step. It started where
> the current `HEAD` is: the commit `main` points at.
>
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

> **Try it 2 — removing a worktree** · about 6 minutes
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main main
> cd main
> git config user.name tryit && git config user.email tryit@lab.local
> short() { sed "s|'[^']*/\([^/']*\)'|'\1'|"; }
> wl() { git worktree list | awk '{n=split($1,a,"/"); s=a[n] " " $3;
>   if (NF>3) s=s " " $4; print s}' | sort; }
> echo base > app.js && git add app.js && git commit -q -m "base commit"
> git worktree add -q -b topic ../topic-wt
> git worktree add -q -b scratch ../scratch-wt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> wl
> # main [main]
> # scratch-wt [scratch]
> # topic-wt [topic]
> ```
>
> **Task 1 — `remove` refuses a worktree with changes**
>
> ```bash
> echo wip >> ../topic-wt/app.js
> git worktree remove ../topic-wt 2>&1 | short | cut -d, -f1
> # fatal: 'topic-wt' contains modified or untracked files
> test -d ../topic-wt && echo "still there"
> # still there
> ```
>
> *Shows:* a modified tracked file is enough. An untracked file would refuse the
> same way.
>
> **Task 2 — a clean worktree goes, and its branch stays**
>
> ```bash
> git worktree remove ../scratch-wt
> wl
> # main [main]
> # topic-wt [topic]
> test -d ../scratch-wt || echo "directory gone"
> # directory gone
> git branch --format='%(refname:short)'
> # main
> # scratch
> # topic
> ```
>
> *Shows:* `remove` deletes the directory and the registration, not the branch
> `scratch`, which still holds its commits.
>
> **Task 3 — force it**
>
> ```bash
> git worktree remove --force ../topic-wt
> wl
> # main [main]
> ```
>
> *Shows:* `--force` removes it with the change in it. That change is gone with
> the directory: it was never committed.
>
> **Task 4 — a directory deleted by hand**
>
> ```bash
> git worktree add -q ../tmp-wt scratch
> rm -rf ../tmp-wt
> wl
> # main [main]
> # tmp-wt [scratch] prunable
> git switch scratch 2>&1 | short
> # fatal: 'scratch' is already used by worktree at 'tmp-wt'
> git worktree prune
> wl
> # main [main]
> git switch scratch 2>&1
> # Switched to branch 'scratch'
> ```
>
> *Shows:* Git still counts the vanished directory as holding `scratch`
> ("prunable" in the list) until `prune` forgets it. Next time use `remove`.
>
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

---

## Part 2 — `git sparse-checkout`: A Partial Working Directory

**The problem it solves:** a large repository where you only work in one
directory, and you do not want the rest written to disk.

**Documentation-based.** Sources, all read on 2026-12-25 through search results
(the pages were not all the current release's copy, and the text below says
which copy each quotation is from):

- the `git sparse-checkout` page of a mirror at web.mit.edu
  (https://web.mit.edu/git/www/git-sparse-checkout.html, Git version not
  stated): `init` is "Deprecated command that behaves like set with no specified
  paths. May be removed in the future."; of non-cone mode, "we do not recommend
  using it";
- the git-scm.com copy for Git 2.41 (https://git-scm.com/docs/git-sparse-checkout/2.41.0.html):
  the subset is chosen by "providing a list of directories in cone mode (the
  default), or by providing a list of patterns in non-cone mode";
- the Arch Linux copy of the current manual
  (https://man.archlinux.org/man/extra/git/git-sparse-checkout.1.en): "THIS
  COMMAND IS EXPERIMENTAL. ITS BEHAVIOR, AND THE BEHAVIOR OF OTHER COMMANDS IN
  THE PRESENCE OF SPARSE-CHECKOUTS, WILL LIKELY CHANGE IN THE FUTURE".

This demo therefore uses `set` alone, in cone mode, and not the original's
`init --cone`. That `set` turns cone mode on by itself is replayed (Try it 3,
Task 1), not quoted.

### Command introduction — `git sparse-checkout`

```bash
NAME
  git sparse-checkout -- reduce the working tree to a subset of tracked files

SYNTAX
  git sparse-checkout set <dir>...    use exactly these directories
  git sparse-checkout add <dir>...    add directories to the current set
  git sparse-checkout list            show the current set
  git sparse-checkout disable         write everything back and turn sparse off

OPTIONS
  --cone / --no-cone   Cone mode takes directories; non-cone mode takes
                       gitignore-style patterns. Cone mode is the default
                       and is the only one used in this demo.

WHY
  A working directory with only the directories you need is quicker to scan
  and easier to read, and checking out writes fewer files.

PRECONDITION
  A repository with tracked directories. Nothing is required of the server.

SCENARIOS
  A monorepo of which you only touch one component; a build machine that only
  needs one directory.

WHAT IT DOES
  Marks tracked files outside the set as "skip-worktree" and removes them from
  the working directory. In cone mode the chosen directories (at any depth) and
  the files directly in the top-level directory, and in each parent of a chosen
  directory, are kept. Index and history are untouched.
```

The page's cone-mode rule: "Add all files under SOME/DIR/ECTORY/ (at any depth)
to the sparse checkout, as well as all files immediately under SOME/DIR/ and
immediately under SOME/." and "as well as files that are siblings of either the
given directory or any of its ancestors". That is why `app.js` at the top level
stays in every example below.

> **Try it 3 — a sparse checkout** · about 7 minutes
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
> mkdir -p frontend/src backend/src docs
> echo top > app.js && echo front > frontend/src/app.js
> echo back > backend/src/server.js && echo readme > docs/README.md
> git add -A && git commit -q -m "add frontend, backend and docs"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> ls
> # app.js
> # backend
> # docs
> # frontend
> git ls-files | wc -l | tr -d ' '
> # 4
> ```
>
> **Task 1 — limit the working directory to `frontend`**
>
> ```bash
> git sparse-checkout set frontend
> ls
> # app.js
> # frontend
> git sparse-checkout list
> # frontend
> ```
>
> *Shows:* `backend/` and `docs/` left the disk; the top-level `app.js` stayed,
> as the cone rule says. `set` alone was enough: it also turns cone mode on.
>
> **Task 2 — nothing was untracked**
>
> ```bash
> git ls-files | wc -l | tr -d ' '
> # 4
> git status --short | wc -l | tr -d ' '
> # 0
> git log --format=%s -- backend
> # add frontend, backend and docs
> ```
>
> *Shows:* the index still holds all four files, `git status` sees no deletion,
> and history still answers for the directory that is not on disk.
>
> **Task 3 — `set` replaces, `add` extends**
>
> ```bash
> git sparse-checkout set docs backend
> ls
> # app.js
> # backend
> # docs
> git sparse-checkout add frontend
> git sparse-checkout list
> # backend
> # docs
> # frontend
> ls
> # app.js
> # backend
> # docs
> # frontend
> ```
>
> *Shows:* `set docs backend` threw `frontend` out of the set again; `add`
> kept what was there and put `frontend` back. Here the set is every directory,
> so `ls` equals the full tree. `list` shows what is set.
>
> **Task 4 — a name that matches nothing**
>
> ```bash
> git sparse-checkout set fronted
> ls
> # app.js
> git sparse-checkout list
> # fronted
> git sparse-checkout set frontend
> ls
> # app.js
> # frontend
> ```
>
> *Shows:* Git does not check that the directory exists. The misspelt name
> leaves only the top-level files, and `list` is how you see what was set.
>
> **Task 5 — turn it off**
>
> ```bash
> git sparse-checkout disable
> ls
> # app.js
> # backend
> # docs
> # frontend
> git sparse-checkout list 2>&1
> # fatal: this worktree is not sparse
> ```
>
> *Shows:* `disable` writes every directory back and sparse is off.
>
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: a hotfix, and a monorepo

One continuous run in `src/taskflow/`. Steps 1–6 are worktrees, Steps 7–10 are
sparse-checkout, on the same repository.

> **Note:** As in Demos 07–09 and 26–28, every committing step begins with a
> pinned author and committer date, each with an explicit `+0000` offset, so
> every hash quoted here is identical on your machine. The walkthrough identity
> is `demoit`. The last step unsets the dates again. Commands that print a
> path are piped through `sed`, which cuts the lab folder off the front.

### Step 1 — A repository, a `hotfix` branch, and a worktree for it

```bash
mkdir -p ~/git-mastery-labs/30a-worktree-sparse/src
cd ~/git-mastery-labs/30a-worktree-sparse/src
mkdir taskflow && cd taskflow
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
export GIT_AUTHOR_DATE="2024-08-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-08-01T09:00:00+0000"
echo base > app.js
git add -A
git commit -q -m "base commit"
export GIT_AUTHOR_DATE="2024-08-01T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-08-01T09:05:00+0000"
git switch -q -c hotfix
echo "hotfix work" > hotfix.js
git add -A
git commit -q -m "hotfix work"
git switch -q main
git worktree add ../hotfix-work hotfix
```

Expected: `hotfix.js` is a new file, so `git add -A` comes before the commit
(`commit -am` would skip it). `worktree add` then checks out `hotfix` into a
folder beside the repository.

```bash
# Preparing worktree (checking out 'hotfix')
# HEAD is now at cdde85c hotfix work
```

### Step 2 — Two folders, two branches, at the same time

```bash
cd ..
git -C taskflow branch --show-current
git -C hotfix-work branch --show-current
```

Expected: run from `src/`, the parent of both.

```bash
# main
# hotfix
```

### Step 3 — Not a second copy of the repository

```bash
test -d taskflow/.git && echo "taskflow/.git is a folder"
test -f hotfix-work/.git && echo "hotfix-work/.git is a file"
sed "s|$HOME/git-mastery-labs/30a-worktree-sparse/||" hotfix-work/.git
git -C hotfix-work rev-parse --git-common-dir | sed "s|$HOME/git-mastery-labs/30a-worktree-sparse/||"
```

Expected: the second worktree's `.git` is a one-line file pointing into the
main repository's `.git`, which is also its common directory.

```bash
# taskflow/.git is a folder
# hotfix-work/.git is a file
# gitdir: src/taskflow/.git/worktrees/hotfix-work
# src/taskflow/.git
```

The original compared the sizes of the two `.git` entries with `du`. A size is
not a stable thing to quote (it differs by file system), and the two checks
above say the same thing exactly.

### Step 4 — One branch cannot be checked out twice

```bash
cd taskflow
git switch hotfix 2>&1 | sed "s|$HOME/git-mastery-labs/30a-worktree-sparse/||"
git worktree list | sed "s|$HOME/git-mastery-labs/30a-worktree-sparse/||" | sort
```

Expected: `hotfix` is checked out in `hotfix-work`, so the main folder cannot
take it. The command exits with status 128.

```bash
# fatal: 'hotfix' is already used by worktree at 'src/hotfix-work'
# src/hotfix-work cdde85c [hotfix]
# src/taskflow    7cbd1bb [main]
```

### Step 5 — A new branch and its worktree together

```bash
git worktree add ../new-feature -b feature/new-thing
git worktree list | sed "s|$HOME/git-mastery-labs/30a-worktree-sparse/||" | sort
```

Expected: the branch starts at the current `HEAD`, which is `main`'s commit,
`7cbd1bb`.

```bash
# Preparing worktree (new branch 'feature/new-thing')
# HEAD is now at 7cbd1bb base commit
# src/hotfix-work cdde85c [hotfix]
# src/new-feature 7cbd1bb [feature/new-thing]
# src/taskflow    7cbd1bb [main]
```

### Step 6 — Remove a worktree

```bash
git worktree remove ../new-feature
git worktree list | sed "s|$HOME/git-mastery-labs/30a-worktree-sparse/||" | sort
git branch --list 'feature/*'
test -d ../new-feature || echo "directory gone"
```

Expected: the folder and its registration go. The branch does not.

```bash
# src/hotfix-work cdde85c [hotfix]
# src/taskflow    7cbd1bb [main]
#   feature/new-thing
# directory gone
```

> **Checkpoint:** The worktree steps are done. Steps 7–10 continue in
> `taskflow`, on `main`, and do not use `hotfix-work`.

### Step 7 — A repository with three directories

```bash
export GIT_AUTHOR_DATE="2024-08-01T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-08-01T09:15:00+0000"
mkdir -p frontend/src backend/src docs
echo front > frontend/src/app.js
echo back > backend/src/server.js
echo readme > docs/README.md
git add -A
git commit -q -m "add frontend/backend/docs structure"
ls
```

```bash
# app.js
# backend
# docs
# frontend
```

### Step 8 — Limit the working directory to `frontend`

```bash
git sparse-checkout set frontend
ls
git sparse-checkout list
```

Expected: `backend` and `docs` leave the disk. The original ran
`git sparse-checkout init --cone` first; the page now calls `init` deprecated,
and `set` alone turns cone mode on (Try it 3, Task 1).

```bash
# app.js
# frontend
# frontend
```

### Step 9 — Everything is still tracked

```bash
git ls-files
git status --short | wc -l | tr -d ' '
git log --oneline -1 -- backend
```

```bash
# app.js
# backend/src/server.js
# docs/README.md
# frontend/src/app.js
# 0
# 429b929 add frontend/backend/docs structure
```

The index lists all four files, `git status` reports no deletions, and history
answers for `backend` although it is not on disk. Sparse-checkout decides what is
written to the working directory, not what is tracked.

### Step 10 — Extend, then disable

```bash
git sparse-checkout add backend
ls
git sparse-checkout disable
ls
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
```

Expected: `backend` returns and `docs` does not; `disable` brings everything back.

```bash
# app.js
# backend
# frontend
# app.js
# backend
# docs
# frontend
```

---

## Part 4 — Decision Guide: Which Tool for Which Job?

| Situation | Tool | Why |
|---|---|---|
| A hotfix while a feature is half-done | `git worktree add <path> <branch>` | A second directory; nothing to stash (Try it 1) |
| A branch that does not exist yet, in its own directory | `git worktree add -b <new> <path>` | Branch and worktree in one step (Try it 1, Task 4) |
| Finished with a worktree | `git worktree remove <path>` | Clean removal; refuses uncommitted work (Try it 2) |
| A worktree folder was deleted by hand | `git worktree prune` | Git still reserves its branch until it is pruned (Try it 2, Task 4) |
| Only one directory of a big tree is needed on disk | `git sparse-checkout set <dir>` | Working directory only; history and index are whole (Try it 3) |
| Another directory is needed too | `git sparse-checkout add <dir>` | `set` would replace the list (Try it 3, Task 3) |
| Back to everything | `git sparse-checkout disable` | Writes everything back (Try it 3, Task 5) |
| You would otherwise stash and switch (Demo 09) | `git worktree` | The same need, met with a second directory instead of a stash |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# WORKTREE
# ─────────────────────────────────────────────────────
git worktree add <path> <branch>        # existing branch, not checked out elsewhere
git worktree add -b <new> <path>        # new branch and worktree together
git worktree list                       # path, commit, [branch], "prunable" if gone
git worktree remove <path>              # refuses modified or untracked files
git worktree remove --force <path>      # removes them anyway: the changes are lost
git worktree prune                      # forget worktrees whose folder is gone

# ─────────────────────────────────────────────────────
# SPARSE-CHECKOUT (cone mode is the default)
# ─────────────────────────────────────────────────────
git sparse-checkout set <dir>...        # exactly these directories
git sparse-checkout add <dir>...        # add to the current set
git sparse-checkout list                # what is set
git sparse-checkout disable             # everything back
git status                              # says "You are in a sparse checkout"
```

---

## What You Learned

- ✅ Added a worktree and saw that its `.git` is a file pointing into the
  main repository, and that both folders see one history (Try it 1, Steps 1–3)
- ✅ Met Git's refusal to check a branch out twice, from both `switch` and
  `add` (Try it 1, Task 3, Step 4)
- ✅ Created a branch and worktree together with `-b`, and saw that `remove`
  leaves the branch (Try it 1, Task 4, Steps 5–6)
- ✅ Saw `remove` refuse uncommitted work, and `prune` clear a folder that was
  deleted by hand (Try it 2)
- ✅ Limited a working directory with cone-mode `set`, extended it with `add`,
  and confirmed nothing was untracked (Try it 3, Steps 7–10)

---

## Key Takeaways

1. **A worktree is a second working directory, not a second repository.** Its `.git` is a file; the history is shared (Try it 1, Task 2).
2. **One branch lives in one worktree at a time.** `switch` and `add` both refuse, and name the worktree that holds it (Try it 1, Task 3).
3. **`worktree add -b` makes the branch and the worktree together,** starting at the current `HEAD` (Try it 1, Task 4).
4. **`worktree remove` keeps your work safe and your branch alive.** It refuses a worktree with modified or untracked files unless `--force`, and the branch stays (Try it 2, Tasks 1–3).
5. **Deleting a worktree folder by hand leaves Git holding its branch.** The list shows it as "prunable" until `git worktree prune` (Try it 2, Task 4).
6. **Sparse-checkout is a working-directory setting.** The files left out stay in the index and in history (Try it 3, Task 2).
7. **Cone mode keeps the top-level files too, and `set` replaces while `add` extends.** A name that matches nothing is not an error (Try it 3, Tasks 3–4).
8. **Use `set`, not `init`.** The page calls `init` deprecated, and the command is marked experimental (Part 2).

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git worktree add <path> <branch>` | Worktree on an existing branch |
| `git worktree add -b <new> <path>` | Worktree on a new branch |
| `git worktree list` | Every worktree, its commit and branch |
| `git worktree remove [--force] <path>` | Remove a worktree |
| `git worktree prune` | Forget worktrees whose folder is gone |
| `git sparse-checkout set <dir>...` | Use exactly these directories |
| `git sparse-checkout add <dir>...` | Add directories |
| `git sparse-checkout list` | Show the sparse set |
| `git sparse-checkout disable` | Restore the full working directory |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `'<branch>' is already used by worktree at '<path>'` | That branch is checked out in another worktree | Work there, or use another branch |
| The same message, and the path no longer exists | The worktree folder was deleted by hand | `git worktree prune`, then switch (Try it 2, Task 4) |
| `contains modified or untracked files, use --force to delete it` | Uncommitted work in the worktree | Commit or stash it there, or `--force` to discard it |
| A branch is left over after `worktree remove` | `remove` never deletes a branch | `git branch -d <name>` if it is no longer needed |
| A directory is missing from disk and you are afraid it is lost | Outside the sparse set | `git ls-files` shows it is tracked; `git sparse-checkout add <dir>` or `disable` |
| After `set`, only the top-level files are there | A name that matches no tracked directory | `git sparse-checkout list` shows the typo; `set` again (Try it 3, Task 4) |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/30a-worktree-sparse/src/break-fix
cd ~/git-mastery-labs/30a-worktree-sparse/src/break-fix
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
export GIT_AUTHOR_DATE="2024-09-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-09-01T09:00:00+0000"
echo base > app.js
git add -A
git commit -q -m "base commit"
git switch -q -c feature
echo wip > feature.js
git add -A
git commit -q -m "feature wip"
git switch -q main
mkdir src
echo code > src/main.js
git add -A
git commit -q -m "add src"
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
short() { sed "s|'[^']*/\([^/']*\)'|'\1'|"; }
git worktree add -q ../bf-feature feature
```

Run each scenario in order, diagnose it, and state the fix. No looking anything
up.

```bash
# Scenario 1 — you are done with ../bf-feature and try to remove it,
# after a last edit you forgot about
echo "one more line" >> ../bf-feature/feature.js
git worktree remove ../bf-feature
# What does Git say? Is the edit safe? What are the two ways forward?

# Scenario 2 — you delete a worktree folder with rm instead
git worktree add -q ../bf-tmp -b scratch
rm -rf ../bf-tmp
git worktree add ../bf-again scratch
# Why can't you reuse the branch, and what clears it?

# Scenario 3 — sparse-checkout set with a name that is not a directory
git sparse-checkout set srcs
ls
# Where did src go, and why was there no error?
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Scenario 1 — `remove` refuses an unclean worktree**

```bash
git worktree remove ../bf-feature 2>&1 | short | cut -d, -f1
# fatal: 'bf-feature' contains modified or untracked files
```

The page says only clean worktrees can be removed. The edit is safe because
`remove` refused: nothing was deleted. Two ways forward: commit it in that
worktree (`git -C ../bf-feature commit -am "..."`) and run `remove` again, or
`git worktree remove --force ../bf-feature`, which deletes the change with the
folder.

---

**Scenario 2 — a folder deleted by hand**

```bash
git worktree add ../bf-again scratch 2>&1 | tail -1 | short
# fatal: 'scratch' is already used by worktree at 'bf-tmp'
git worktree list | awk '{n=split($1,a,"/"); print a[n], $3, $4}' | sort
# bf-feature [feature]
# bf-tmp [scratch] prunable
# break-fix [main]
git worktree prune
git worktree add -q ../bf-again scratch
git branch --show-current
# main
```

Git still has `bf-tmp` registered, and `scratch` belongs to it, though its folder
is gone ("prunable" in the list). `git worktree prune` forgets it, and then the
branch can be used. Next time use `git worktree remove`.

(`bf-feature` is still in the list because Scenario 1's `remove` was refused.)

---

**Scenario 3 — a name that is not a directory**

```bash
git sparse-checkout set srcs
ls
# app.js
git sparse-checkout list
# srcs
git sparse-checkout set src
ls
# app.js
# src
```

`srcs` matches no tracked directory, and `set` does not check, so only the
top-level files remain. `git sparse-checkout list` shows what was set. Fix: `set`
the right name.

</details>

---

## Interview Prep

**Q1. A teammate says every worktree doubles the repository on disk. Is that right?**
No. A worktree's `.git` is a file that points into the main repository's `.git`, and the history is shared (Try it 1, Task 2). What is duplicated is the checked-out files of that one branch.

**Q2. Why does Git refuse a second checkout of the same branch?**
Two directories each acting as the live state of one branch would have two index states and two sets of uncommitted changes for it. `switch` and `add` both refuse and name the worktree that holds the branch (Try it 1, Task 3). `add --force` overrides it; the demo does not use that.

**Q3. You deleted a worktree's folder with `rm -rf`, and Git says its branch is in use. What happened?**
The registration is still there; the list shows it as "prunable". `git worktree prune` forgets it (Try it 2, Task 4).

**Q4. Does sparse-checkout remove files from the repository?**
No. It changes what is written to the working directory. The index still holds every file and history is whole (Try it 3, Task 2).

**Q5. Which would you use for a hotfix in the middle of a feature, and which for a very large monorepo?**
`git worktree` for the hotfix: a second directory on another branch. `git sparse-checkout` for the monorepo: fewer directories on disk. They can be combined, and the second one is marked experimental on its page (Part 2).

---

## What's Next

**Next: Demo 30b — Autosquash, `rerere` in a Rebase and Squashing at GitHub.**

It covers `--fixup`, `--squash` and `--autosquash`, `rebase.autosquash`,
`rerere` through a two-conflict rebase, and GitHub's squash merge (the last
part from GitHub's pages, not replayed). Demo 31 follows it; its contents are
unchecked until it is reviewed.

---

## References

| Topic | Resource |
|---|---|
| git-worktree (stored copy retrieved 2026-12-25) | https://git-scm.com/docs/git-worktree |
| git-sparse-checkout (read 2026-12-25 through search results) | https://git-scm.com/docs/git-sparse-checkout |

---

## Appendix — Anki Cards

**30a-worktree-sparse-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::30a-worktree-sparse
#separator:Comma
#columns:Front,Back,Tags
"Does git worktree add copy the repository?","No. The new folder's .git is a file pointing into the main repository's .git; the history is shared. Only the checked-out files and per-worktree state are separate. (Try it 1, Task 2)","demo30a worktree shared-history"
"What happens if you check out a branch that another worktree holds?","switch and add both refuse: fatal: '<branch>' is already used by worktree at '<path>'. (Try it 1, Task 3)","demo30a worktree one-branch-one-worktree"
"How do you create a branch and its worktree in one command?","git worktree add -b <new> <path>. The branch starts at the current HEAD. (Try it 1, Task 4)","demo30a worktree add-b"
"What does git worktree remove refuse, and what does it leave behind?","It refuses a worktree with modified or untracked files unless --force. It never deletes the branch. (Try it 2)","demo30a worktree remove"
"You rm -rf a worktree folder. What does git worktree list show, and what fixes it?","The entry stays, marked prunable, and its branch stays reserved. git worktree prune forgets it. (Try it 2, Task 4)","demo30a worktree prune"
"Does git sparse-checkout stop tracking the files it leaves out?","No. It only changes what is written to the working directory. git ls-files still lists them and history answers for them. (Try it 3, Task 2)","demo30a sparse tracked"
"Difference between sparse-checkout set and add?","set makes the list exactly the directories given; add extends the current list. (Try it 3, Task 3)","demo30a sparse set-vs-add"
"Why use sparse-checkout set rather than init --cone?","The git-sparse-checkout page calls init deprecated, and set alone turns cone mode on (the default). (Part 2, Try it 3)","demo30a sparse init-deprecated"
"After sparse-checkout set with a misspelt name, only top-level files remain. Why no error?","Git does not check that the directory exists. git sparse-checkout list shows the typo. (Try it 3, Task 4)","demo30a sparse typo"
```

---

## Appendix — Quiz

**30a-worktree-sparse-quiz.md:**

````markdown
# Quiz — Demo 30a: Git Worktree & Sparse-Checkout

> One correct answer per question unless stated otherwise.
> Target: 80% or above (8 of 10) before moving to Demo 30b.

---

**Q1.** A second worktree's `.git` is:

- A) A full copy of the repository's `.git` folder
- B) A file that points into the main repository's `.git`
- C) A symbolic link to the working files
- D) Missing

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 2.

</details>

---

**Q2.** `hotfix` is checked out in one worktree. What does `git switch hotfix` do in another?

- A) Takes it over silently
- B) Creates a conflict
- C) Detaches `HEAD`
- D) Refuses and names the worktree that holds it

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 3.

</details>

---

**Q3.** Which command makes a new branch and its worktree together?

- A) `git worktree add -b <new> <path>`
- B) `git worktree add <path> <new>`
- C) `git worktree new <path>`
- D) `git branch <new> --worktree <path>`

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 4.

</details>

---

**Q4.** `git worktree remove` is run on a worktree with a modified tracked file. What happens?

- A) The change is stashed and the worktree removed
- B) The worktree is removed and the change is lost
- C) The branch is deleted too
- D) It refuses unless `--force` is given

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 1.

</details>

---

**Q5.** After a clean `git worktree remove`, what is true of its branch?

- A) It is deleted
- B) It is still there, with its commits
- C) It is renamed
- D) It is merged into `main`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q6.** You `rm -rf` a worktree folder, and `git switch <its-branch>` says the branch is in use. What clears it?

- A) `git worktree prune`
- B) `git gc`
- C) `git reset --hard`
- D) Nothing; the branch is lost

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 4.

</details>

---

**Q7.** After `git sparse-checkout set frontend`, what does `git ls-files` show?

- A) Only the `frontend` files
- B) Nothing
- C) Every tracked file, including those not on disk
- D) The files on disk plus a warning

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 2.

</details>

---

**Q8.** What is the difference between `sparse-checkout set` and `add`?

- A) None
- B) `add` replaces and `set` extends
- C) `set` makes the list exactly what is given; `add` extends the current list
- D) `set` works only once

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 3.

</details>

---

**Q9.** Why does the demo use `set` and not `init --cone`?

- A) `init` does not exist
- B) `set` is faster
- C) `init` removes history
- D) The page calls `init` deprecated, and `set` alone turns cone mode on

<details>
<summary>Answer</summary>

**D** — Part 2 and Try it 3, Task 1.

</details>

---

**Q10.** `git sparse-checkout set fronted` (a typo) leaves only top-level files. What explains the missing error?

- A) Git does not check that the directory exists
- B) The command failed silently and changed nothing
- C) `fronted` is a reserved name
- D) Cone mode only works with two directories

<details>
<summary>Answer</summary>

**A** — Try it 3, Task 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 10/10 | Import the Anki cards and move to Demo 30b |
| 8–9 | Review the wrong answers, then proceed |
| 6–7 | Re-read the relevant sections, retry those questions |
| Below 6 | Re-read this demo and redo the Try it units before proceeding |
````