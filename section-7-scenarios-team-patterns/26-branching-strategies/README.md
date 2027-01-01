# Demo 26 — Branching Strategies

## Overview

Sections 1–6 covered every mechanic a branching strategy is built from:
branches, merging, rebasing, tags, hooks. This demo is the first to step back
and ask how a team should organize its branches day to day. Three well-known
strategies (Git Flow, GitHub Flow and Trunk-Based Development) are built in
three separate repositories with the same handful of commands, and you read the
commit graphs Git prints for each.

Every Git behaviour below was **replayed** on Git 2.56.1 (the `--ff-only` hint
differs on 2.43.0; Step 19 says how). What each strategy's authors say about it
is **documentation-based**: Part 1 names the pages and the date they were read,
and the demo does not claim to have run GitHub, a CI system or a feature-flag
tool.

**What this demo covers:**

- **Git Flow**: `develop`, `feature/*` and `release/*` branches, merged with
  `--no-ff`, the release merged into both `main` and `develop`
- **GitHub Flow**: every change on a short-lived branch merged straight back
  into `main`
- **Trunk-Based Development**: very short-lived branches or direct commits to
  `main`; this demo merges them with `--ff-only` to keep the graph linear
- The three commit graphs side by side, each printed by a real run
- What `--ff-only` prints when a branch has fallen behind, and the
  rebase-then-merge recovery
- Which questions decide between the three, and what this demo did not run

> **Checkpoint note:** The walkthrough (Steps 1–20) builds three independent
> repositories. The natural stopping point is after Step 9, when the Git Flow
> repository is complete and its graph has been read; a matching marker sits
> there. Each later repository starts from an empty directory, so resuming
> there loses nothing.

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 6 milestone passed | This demo opens Section 7 | The milestone's pass criteria were met |
| Demo 02 complete | `git init -b main` | You can say what `-b` sets |
| Demo 07 complete | `git log --oneline --graph --all` and `a..b` ranges | You can read a graph by following each commit's parents |
| Demo 10 complete | `git switch -c <branch> <start-point>` | You can create a branch from a branch other than the current one |
| Demo 13 complete | Fast-forward and `--no-ff` merges | You can say what `--no-ff` forces that a plain merge might not |
| Demo 15 complete | `git rebase <branch>` | You can say what it does to the current branch (used in Step 20) |
| Demo 21a complete | Annotated tags | You can say what an annotated tag records |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 26 uses its own repositories: `src/taskflow/`, `src/github-flow/` and
> `src/trunk-based/`. It does not depend on any repository from an earlier demo.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Git Flow | `develop` as the integration branch, `feature/*` off it, `release/*` merged into `main` (and tagged there) and back into `develop`; the graph has several parallel lines (Steps 1–9) |
| GitHub Flow | One long-lived branch; each change is a short-lived branch merged back; the graph is a series of small diamonds (Steps 10–13) |
| Trunk-Based Development | Very short-lived branches or direct commits to `main`; with `--ff-only` the history has no merge commits (Steps 14–18) |
| Feature flags | Incomplete work merges with its behaviour switched off; the Git side is only a file that lands on `main` (Step 17) |
| Where safety comes from | Each strategy puts its safety net somewhere different (Part 1, documentation-based) |
| `--no-ff` and the deleted branch | `--no-ff` keeps a merge commit whose second parent still reaches a deleted branch's commits (Try it 1) |
| `--ff-only` refusal | What Git prints when the branches have diverged, and the rebase recovery (Try it 3, Steps 19–20) |
| What `-am` skips | `commit -a` stages changes to tracked files only (Try it 4, Step 16) |
| When each fits | The questions that decide it, and what this demo did not verify (Part 4) |

---

## Directory Structure

```
26-branching-strategies/
├── README.md                         # this file
├── 26-branching-strategies-anki.csv  # Anki flashcard deck
├── 26-branching-strategies-quiz.md   # standalone quiz
└── src/
    ├── try-it/                       # created by the Try it units
    ├── taskflow/                     # Git Flow repository
    ├── github-flow/                  # GitHub Flow repository
    ├── trunk-based/                  # Trunk-Based repository
    └── break-fix/                    # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/github-flow/
src/trunk-based/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 25b.*

1. What reactivates Husky's hooks for a new contributor who clones a repository?
2. Does `--no-verify` skip every hook in a Husky-managed repository?
3. Where does `lint-staged` get the list of files it runs a tool on?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** The `prepare` script, run by `npm install`: `clone` copies the tracked
files but not the `core.hooksPath` setting (Demo 25b, Try it 3).

**2.** No. It skips `pre-commit`, `commit-msg` and `pre-merge-commit`, but not
`prepare-commit-msg` (Demo 25b, Try it 4).

**3.** From the staged files. This is from lint-staged's own documentation, not
from a run (Demo 25b, Part 1).

</details>

---

## Part 1 — Where Safety Comes From (Documentation-based)

*Sources, all read 2026-12-21: Vincent Driessen, "A successful Git branching
model" (nvie.com, 2010, with a note of reflection dated 5 March 2020); GitHub
Docs, "GitHub flow" and "Merging a pull request"; trunkbaseddevelopment.com,
"Short-Lived Feature Branches". Nothing in this Part was run: what each page
says is quoted or paraphrased as such, and the walkthrough shows only the Git
side.*

All three strategies use the same commands. What differs is how many
long-lived branches exist, how each change is merged back, and where the team's
safety net lives. They are not three opinions about one workflow; each answers
"what keeps a bad change from reaching production?" differently.

| Strategy | What the sources say | Where the safety net lives (the demo's summary) |
|---|---|---|
| Git Flow | Two main branches with an infinite lifetime, `master` (here `main`) and `develop`; feature, release and hotfix branches; a release branch "may branch off from `develop`" and "must merge back into `develop` and `master`"; merges use `--no-ff`; the release commit on `master` is tagged | Branch isolation, plus a release phase before anything is tagged |
| GitHub Flow | Create a branch, make changes, open a pull request, review, merge, delete the branch; "your changes will not end up on the default branch until you merge your branch" | Small, short-lived changes, usually reviewed in a pull request |
| Trunk-Based Development | Work lands on one trunk; the site's page on short-lived feature branches says time spent waiting for review counts towards the branch's short life, and that the cut-off between committing directly to the trunk and using short-lived branches depends on team size | Continuous integration, checks before a change lands, and feature flags for unfinished work |

Three things the sources say that change how to read the rest of this demo:

1. **Git Flow's own author limits its use.** His 2020 note says that if your
   team is doing continuous delivery of software, he would suggest a much
   simpler workflow (like GitHub flow), and that the model may still fit teams
   that need to support multiple versions of their software. The article has
   no procedure for supporting several released versions, and this demo builds
   none. It also builds no `hotfix/*` branch, which the article describes.
2. **`--ff-only` is this demo's choice, not part of the other two models.**
   GitHub's page on merging pull requests says pull requests use the `--no-ff`
   option, except squashed or rebased pull requests, which use fast-forward
   merging; GitHub's page on merge methods says the default method creates a
   merge commit. The Trunk-Based pages read do not require `--ff-only`. The
   demo uses it in the third repository because it is what keeps the graph
   free of merge commits, and says so each time.
3. **The tag step in GitHub Flow and Trunk-Based Development is the demo's
   convention.** Neither page read says when to tag; Step 12 tags `main` after
   the merge because that is where Git Flow's article tags too.

Every command in the walkthrough was taught earlier, so this demo has no new
Command Introductions. Where a command's behaviour matters to a conclusion, a
Try it or a step shows its real output.

| Command | Taught in |
|---|---|
| `git init -b main`, `git config` | Demos 01, 02 |
| `git add`, `git commit`, `git commit -am` | Demos 04–05 |
| `git log --oneline --graph --all`, ranges such as `a..b` | Demo 07 |
| `git branch -d` | Demo 09 |
| `git switch -c <branch> [<start-point>]` | Demo 10 |
| `git merge --no-ff`, `git merge --ff-only` | Demo 13 |
| `git rebase <branch>` | Demo 15 |
| `git tag -a` | Demo 21a |

---

## Part 2 — Four Behaviours the Strategies Depend On

Each Try it isolates one Git behaviour the walkthrough relies on. They are
independent of each other and of the walkthrough.

### `--no-ff` and a deleted branch

> **Try it 1 — a merge commit remembers a deleted branch** · about 5 minutes
>
> A plain `git merge` fast-forwards when it can, and then nothing in history
> shows the branch. `--no-ff` always makes a merge commit. `<h1>` stands for a
> hash (yours differs): the same label means the same commit. A terminal also
> prints branch and tag names in parentheses after some hashes in `git log`,
> for example `(HEAD -> main)`; the output shown has them only where the
> command has `--decorate`.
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
> git switch -q -c a && git commit -q --allow-empty -m "work a"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s --all | LC_ALL=C sort
> # Initial commit
> # work a
> git rev-list --merges --count --all
> # 0
> ```
>
> **Task 1 — a plain merge leaves no trace**
>
> ```bash
> git merge -q a
> git rev-list --merges --count HEAD
> # 0
> ```
>
> *Shows:* `main` only moved forward to `work a`; there is no merge commit, so
> history alone cannot tell whether `a` was ever a branch.
>
> **Task 2 — `--no-ff` forces one**
>
> ```bash
> git switch -q -c b && git commit -q --allow-empty -m "work b"
> git switch -q main
> git merge -q --no-ff b -m "Merge b"
> git rev-list --merges --count HEAD
> # 1
> [ "$(git rev-parse main^2)" = "$(git rev-parse b)" ] && echo same
> # same
> ```
>
> *Shows:* `main` has one merge commit, and its second parent (`main^2`) is the
> tip of `b`. `main` had not moved since `b` was cut, so without `--no-ff` this
> would have fast-forwarded as in Task 1.
>
> **Task 3 — delete the branch**
>
> ```bash
> git branch -d -q b
> git log --format=%s -1 main^2
> # work b
> ```
>
> *Shows:* `git branch -d` succeeded because `b` was already merged into the
> branch you were on, and the commit is still reachable as the merge commit's
> second parent. A deleted branch name loses nothing once its merge exists.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### A release merged into one branch only

> **Try it 2 — the merge back into `develop` is a separate step** · about 6
> minutes
>
> In Git Flow a release branch is merged into `main` and back into `develop`.
> This unit shows that Git does not notice if the second merge is skipped.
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
> git switch -q -c develop
> git switch -q -c release/1.0 develop
> git commit -q --allow-empty -m "bump version"
> git switch -q main
> git merge -q --no-ff release/1.0 -m "Release 1.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch --format='%(refname:short)' | LC_ALL=C sort
> # develop
> # main
> # release/1.0
> git log --format=%s develop..main
> # Release 1.0
> # bump version
> ```
>
> **Task 1 — `branch -d` does not ask about `develop`**
>
> ```bash
> git branch -d -q release/1.0; echo $?
> # 0
> git log --format=%s develop..main
> # Release 1.0
> # bump version
> ```
>
> *Shows:* the release branch was deleted without complaint, because `git
> branch -d` only checks that it is merged into the branch you are on (no
> upstream is set here). The two commits still exist only on `main`.
>
> **Task 2 — merge back, using the release merge's second parent**
>
> ```bash
> git switch -q develop
> git merge -q --no-ff main^2 -m "Merge release/1.0 back into develop"
> git log --format=%s develop..main
> # Release 1.0
> ```
>
> *Shows:* `develop` now has the version bump. Only the merge commit that
> `main` made is still missing from `develop`, which is the same shape as Step
> 8 of the walkthrough. (Here the release branch had been deleted, so the
> merge used `main^2`; with the branch still there you would name it.)
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### `--ff-only` and a diverged branch

> **Try it 3 — `--ff-only` refuses, then a rebase fixes it** · about 6 minutes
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
> git switch -q -c late-fix && git commit -q --allow-empty -m "late fix"
> git switch -q main && git commit -q --allow-empty -m "main moved on"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s main..late-fix
> # late fix
> git log --format=%s late-fix..main
> # main moved on
> ```
>
> **Task 1 — the refusal**
>
> ```bash
> git merge --ff-only late-fix 2>&1 | grep fatal
> # fatal: Not possible to fast-forward, aborting.
> git merge --ff-only late-fix >/dev/null 2>&1; echo $?
> # 128
> git log --format=%s -1
> # main moved on
> ```
>
> *Shows:* each side has a commit the other lacks, so Git refuses, exits with
> status 128 and changes nothing. (It also prints `hint:` lines naming `git
> merge --no-ff` and `git rebase`; their last line differs between Git
> versions, so it is not shown.)
>
> **Task 2 — rebase, then fast-forward**
>
> ```bash
> git switch -q late-fix && git rebase -q main
> git switch -q main && git merge -q --ff-only late-fix
> git log --format=%s
> # late fix
> # main moved on
> # Initial commit
> git rev-list --merges --count HEAD
> # 0
> ```
>
> *Shows:* after the rebase `late-fix` sits on top of `main`, so the
> fast-forward works and the history is a straight line with no merge commit.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### `commit -am` and a new file

> **Try it 4 — `commit -a` does not pick up a new file** · about 4 minutes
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
> echo '{ "newCheckout": false }' > feature-flags.json
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -s
> # ?? feature-flags.json
> ```
>
> **Task 1 — `-am` skips the new file**
>
> ```bash
> git commit -q -am "add flag file" >/dev/null; echo $?
> # 1
> git log --format=%s
> # Initial commit
> ```
>
> *Shows:* `-a` stages modifications and deletions of files Git already
> tracks. The file was never tracked, so nothing was staged and no commit was
> made (exit status 1).
>
> **Task 2 — stage it first**
>
> ```bash
> git add -A && git commit -q -m "add flag file"
> git log --format=%s
> # add flag file
> # Initial commit
> git status -s
> ```
>
> *Shows:* with the file staged the commit works, and `git status -s` prints
> nothing.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Three Repos, Three Strategies

Run every step in order, in one terminal session, starting from an empty
`src/` directory, as `demoit`. Steps 1–9 build the Git Flow repository, Steps
10–13 the GitHub Flow repository and Steps 14–20 the Trunk-Based repository.

> **Note:** Every step that commits begins with two `export` lines that pin the
> author and committer dates, each with an explicit `+0000` offset. With the
> same names, emails, file contents and messages, every hash quoted in this demo
> is identical on your machine. If you open a new terminal mid-demo, run the two
> `export` lines again before the next commit. When you finish, run `unset
> GIT_AUTHOR_DATE GIT_COMMITTER_DATE` so later demos use the real clock.

### Part 3a — Git Flow

### Step 1 — Create the Git Flow repository

```bash
mkdir -p ~/git-mastery-labs/26-branching-strategies/src
cd ~/git-mastery-labs/26-branching-strategies/src
mkdir taskflow && cd taskflow
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
```

**Expected:** Git prints an `Initialized empty Git repository` line ending in
`taskflow/.git/`. There are no commits yet.

### Step 2 — Make the initial commit on `main`

```bash
export GIT_AUTHOR_DATE="2024-03-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T09:00:00+0000"
printf 'v1\n' > app.js
git add app.js
git commit -m "Initial commit"
```

**Expected:** One root commit on `main`, printed as `[main (root-commit)
98d5b0b] Initial commit`.

### Step 3 — Create `develop` and commit on it

```bash
export GIT_AUTHOR_DATE="2024-03-01T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T10:00:00+0000"
git switch -c develop
printf 'task list\n' > tasks.js
git add tasks.js
git commit -m "feat: add task list on develop"
```

**Expected:** `develop` is one commit ahead of `main`: `[develop 30805e6] feat:
add task list on develop`.

### Step 4 — Branch `feature/login` off `develop` and commit

```bash
export GIT_AUTHOR_DATE="2024-03-01T11:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T11:00:00+0000"
git switch -c feature/login develop
printf 'login\n' > login.js
git add login.js
git commit -m "feat: add login"
```

**Expected:** `[feature/login 79221d3] feat: add login`. `develop` has not moved
since the feature branch was cut.

### Step 5 — Merge the feature into `develop` with `--no-ff`

```bash
export GIT_AUTHOR_DATE="2024-03-01T12:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T12:00:00+0000"
git switch develop
git merge --no-ff feature/login -m "Merge feature/login into develop"
```

**Expected:** `Merge made by the 'ort' strategy.`, then `login.js | 1 +` and
`create mode 100644 login.js`. `develop` had not moved since `feature/login`
was cut, so a plain merge would have fast-forwarded (Try it 1); `--no-ff` made
the merge commit `9972dca`.

### Step 6 — Cut `release/1.1.0` off `develop`

```bash
export GIT_AUTHOR_DATE="2024-03-01T13:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T13:00:00+0000"
git switch -c release/1.1.0 develop
printf '1.1.0\n' > VERSION
git add VERSION
git commit -m "chore: bump version to 1.1.0"
```

**Expected:** `[release/1.1.0 6ed5823] chore: bump version to 1.1.0`. This is
the stabilization commit that must reach both long-lived branches.

### Step 7 — Merge the release into `main` and tag it

```bash
export GIT_AUTHOR_DATE="2024-03-01T14:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T14:00:00+0000"
git switch main
git merge --no-ff release/1.1.0 -m "Release 1.1.0"
git tag -a v1.1.0 -m "Release 1.1.0"
```

**Expected:** A merge commit on `main` (`5d1f7c8` in the graph below), listing
`VERSION`, `login.js` and `tasks.js` as new. `git tag -a` prints nothing on
success.

### Step 8 — Merge the release back into `develop`

```bash
export GIT_AUTHOR_DATE="2024-03-01T15:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-01T15:00:00+0000"
git switch develop
git merge --no-ff release/1.1.0 -m "Merge release/1.1.0 back into develop"
```

**Expected:** A second merge commit, this one on `develop` (`59679df`), listing
`VERSION` as new. Both long-lived branches now contain the release commit.

### Step 9 — Read the graph

```bash
git log --all --oneline --graph
```

**Expected:** A graph with several parallel lines and three merge commits; the
block below is the real output.

**Verified live** — the Git Flow graph (the hashes are the same on your machine
because the clock is pinned):

```bash
git log --all --oneline --graph
# *   59679df Merge release/1.1.0 back into develop
# |\
# | | *   5d1f7c8 Release 1.1.0
# | | |\
# | | |/
# | |/|
# | * | 6ed5823 chore: bump version to 1.1.0
# |/ /
# * |   9972dca Merge feature/login into develop
# |\ \
# | * | 79221d3 feat: add login
# |/ /
# * / 30805e6 feat: add task list on develop
# |/
# * 98d5b0b Initial commit
```

> **Observation:** Git draws parallel lines across several columns, so read
> the graph by following each merge commit's two parents, not the column
> shapes. `59679df` (merge back into `develop`) has parents `9972dca` and
> `6ed5823`; `5d1f7c8` (`Release 1.1.0`, on `main`) has parents `98d5b0b` and
> `6ed5823`. The bump commit `6ed5823` is reachable from both merge commits:
> that is the two-way merge. Two permanent branches (`main`, `develop`) plus
> temporary `feature/*` and `release/*` branches, each merged with `--no-ff`,
> keep every branch's existence visible in history. This demo builds no
> `hotfix/*` branch and no patch to an older release.

> **Checkpoint:** The Git Flow repository is complete. You can stop here and
> resume at Step 10 later; the remaining repositories start from empty
> directories and do not depend on this one.

### Part 3b — GitHub Flow

### Step 10 — Create the GitHub Flow repository with an initial commit

```bash
cd ~/git-mastery-labs/26-branching-strategies/src
mkdir github-flow && cd github-flow
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
export GIT_AUTHOR_DATE="2024-03-04T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-04T09:00:00+0000"
printf 'v1\n' > app.js
git add app.js
git commit -m "Initial commit"
```

**Expected:** `[main (root-commit) e1b2c3a] Initial commit`.

### Step 11 — Branch straight off `main` and commit

```bash
export GIT_AUTHOR_DATE="2024-03-04T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-04T10:00:00+0000"
git switch -c add-search
printf 'search\n' > search.js
git add search.js
git commit -m "feat: add search"
```

**Expected:** `[add-search 001ed54] feat: add search`. There is no `develop` and
no `release/*`: the branch came directly from `main`.

### Step 12 — Merge back into `main`, tag, and delete the branch

```bash
export GIT_AUTHOR_DATE="2024-03-04T11:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-04T11:00:00+0000"
git switch main
git merge --no-ff add-search -m "Merge pull request: add search"
git tag -a v1.0.1 -m "deploy from main"
git branch -d add-search
```

**Expected:** A merge commit on `main`, then `Deleted branch add-search (was
001ed54).` The `--no-ff` merge stands in for the pull request's merge button
(Part 1); on GitHub a squash or rebase merge would give a different graph, and
this demo did not run those.

### Step 13 — Read the graph

```bash
git log --all --oneline --graph
```

**Expected:** A short two-parent diamond; the block below is the real output.

**Verified live** — the GitHub Flow graph:

```bash
git log --all --oneline --graph
# *   9453eac Merge pull request: add search
# |\
# | * 001ed54 feat: add search
# |/
# * e1b2c3a Initial commit
```

> **Observation:** One long-lived branch, total. There is no `develop` and no
> `release/*`: each change is a short-lived branch merged straight back into
> `main`. Deleting `add-search` in Step 12 did not lose `001ed54`: it stays
> reachable as the second parent of the merge commit (Try it 1). Whether `main`
> is deployed on every merge is a team decision this demo cannot show.

### Part 3c — Trunk-Based Development

### Step 14 — Create the Trunk-Based repository with an initial commit

```bash
cd ~/git-mastery-labs/26-branching-strategies/src
mkdir trunk-based && cd trunk-based
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
export GIT_AUTHOR_DATE="2024-03-05T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-05T09:00:00+0000"
printf 'v1\n' > app.js
git add app.js
git commit -m "Initial commit"
```

**Expected:** `[main (root-commit) b25f1b3] Initial commit`.

### Step 15 — A very short-lived branch, merged fast-forward only

```bash
export GIT_AUTHOR_DATE="2024-03-05T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-05T10:00:00+0000"
git switch -c quick-fix
printf 'fix\n' >> app.js
git commit -am "fix: small bug"
git switch main
git merge --ff-only quick-fix
git branch -d quick-fix
```

**Expected:** `[quick-fix 0b8b1ca] fix: small bug`, then `Updating
b25f1b3..0b8b1ca`, `Fast-forward` and `app.js | 1 +`, then `Deleted branch
quick-fix (was 0b8b1ca).` `-am` works here because `app.js` is already tracked.

> **Observation:** No merge commit was created: `main` moved from `b25f1b3` to
> `0b8b1ca`. Once the branch is deleted, nothing in history shows it ever
> existed. Choosing `--ff-only` is this demo's way to get that shape.

### Step 16 — Add a new flag file the wrong way

```bash
export GIT_AUTHOR_DATE="2024-03-05T11:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-05T11:00:00+0000"
printf '{ "newCheckout": false }\n' > feature-flags.json
git commit -am "feat: add newCheckout behind a flag, disabled by default"
```

**Expected:** The commit fails with exit status 1 and no commit is created:
`nothing added to commit but untracked files present (use "git add" to
track)`, with `feature-flags.json` listed as untracked. `-a` stages changes to
files Git already tracks, and this one was never tracked (Try it 4).

### Step 17 — Add the flag file the right way

```bash
export GIT_AUTHOR_DATE="2024-03-05T11:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-05T11:00:00+0000"
git add -A
git commit -m "feat: add newCheckout behind a flag, disabled by default"
```

**Expected:** `[main 9e9ecff] feat: add newCheckout behind a flag, disabled by
default`, with `create mode 100644 feature-flags.json`.

> **Observation:** This is the pattern feature flags make possible: the code
> goes onto `main` in small pieces while a flag that defaults to off keeps it
> from being used. Isolation in a branch is replaced by control in the
> application. This demo shows the Git side only: the file lands on `main`
> immediately, with the flag off. How an application reads such a file is not
> shown.

### Step 18 — Read the graph

```bash
git log --all --oneline --graph
```

**Expected:** A straight line of three commits; the block below is the real
output.

**Verified live** — the Trunk-Based graph:

```bash
git log --all --oneline --graph
# * 9e9ecff feat: add newCheckout behind a flag, disabled by default
# * 0b8b1ca fix: small bug
# * b25f1b3 Initial commit
```

> **Observation:** No merge commits, in contrast to both earlier graphs. The
> branch lived for one step and merged by fast-forward because `main` had not
> moved. Teams that practice this also commit straight to `main` (Part 1).

### Step 19 — See `--ff-only` refuse

```bash
export GIT_AUTHOR_DATE="2024-03-05T12:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-05T12:00:00+0000"
git switch -c late-fix
printf 'late\n' > late.js
git add late.js
git commit -m "fix: late fix"
git switch main
printf 'v2\n' >> app.js
git commit -am "chore: main moved on"
git merge --ff-only late-fix
```

**Expected:** `main` gained `306a46b chore: main moved on` after `late-fix`
was cut, so the branches have diverged. The last command exits with status 128
and prints the lines below to standard error.

**Verified live** — `--ff-only` on diverged branches (Git 2.56.1):

```bash
git merge --ff-only late-fix
# hint: Diverging branches can't be fast-forwarded, you need to either:
# hint:
# hint: 	git merge --no-ff
# hint:
# hint: or:
# hint:
# hint: 	git rebase
# hint:
# hint: Disable this message with "git config set advice.diverging false"
# fatal: Not possible to fast-forward, aborting.
```

> **Observation:** `--ff-only` never falls back to a merge commit. On Git
> 2.43.0 the `Disable this message` hint reads `git config advice.diverging
> false`, and the `fatal:` line is the same on both.

### Step 20 — Recover: rebase, then fast-forward

```bash
export GIT_AUTHOR_DATE="2024-03-05T13:00:00+0000"
export GIT_COMMITTER_DATE="2024-03-05T13:00:00+0000"
git switch late-fix
git rebase main
git switch main
git merge --ff-only late-fix
git branch -d late-fix
git log --oneline --graph
```

**Expected:** The rebase prints `Successfully rebased and updated
refs/heads/late-fix.` (a terminal overwrites its `Rebasing (1/1)` progress line
in place), the fast-forward works, and the graph is a single line of five
commits.

**Verified live** — the history after the fast-forward:

```bash
git log --oneline --graph
# * 0683e87 fix: late fix
# * 306a46b chore: main moved on
# * 9e9ecff feat: add newCheckout behind a flag, disabled by default
# * 0b8b1ca fix: small bug
# * b25f1b3 Initial commit
```

> **Observation:** The rebase recreated `late-fix` on top of `main`, so its
> commit has a new parent and a different hash (`0683e87`) from the one Step 19
> printed (`ff9a24c`). With the branch directly on `main`, the fast-forward
> works and the history stays linear.

---

## Part 4 — Decision Guide: Which Questions Decide?

The table states what each strategy's sources describe and what the walkthrough
built. It is not a ranking, and the demo did not run any team's release process.

| | Git Flow | GitHub Flow | Trunk-Based Development |
|---|---|---|---|
| Long-lived branches | `main` + `develop` | `main` only | `main` only (the trunk) |
| Merge style in this demo | `--no-ff` | `--no-ff` (GitHub's default merge method also makes a merge commit; squash and rebase merges do not) | `--ff-only` (the demo's choice) |
| Release step | A `release/*` branch merged into `main` and `develop`; `main` tagged | None in the page read; the demo tags `main` after the merge | None in the page read; the demo's flag file keeps unfinished work off |
| What the source says about fit | The author's 2020 note: simpler workflows for continuous delivery; may fit teams supporting several versions | A lightweight, branch-based workflow | Short-lived branches or direct commits, depending on team size |

| Symptom or Goal | Strategy | Why this one |
|---|---|---|
| Releases ship on a schedule and need a stabilization phase | Git Flow | `release/*` separates what is stabilizing from ongoing `develop` work (Steps 6–8) |
| Several released versions are supported in parallel | Git Flow, with care | The author's note says it may fit; his article gives no procedure and this demo built none |
| Every merged change can go out | GitHub Flow | No release phase: a merged branch is on `main` |
| Very small changes many times a day, with automated checks | Trunk-Based | Changes land on one branch; with `--ff-only` the history stays linear |
| Unfinished work must merge without being used | Trunk-Based with a flag | The flag file is on `main` with the flag off (Step 17) |
| A branch has stayed open for weeks | Merge it or split it | The longer a branch is open, the more of `main` it must reconcile (Break-Fix 2) |

> **Observation:** The deciding factors are concrete: how often the team
> ships, whether more than one version is supported at once, and how much it
> relies on automated checks (Part 1 says Trunk-Based sources lean on them
> most, because a branch gives the least manual isolation). The demo cannot
> measure any of these.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# GIT FLOW SHAPE
# ─────────────────────────────────────────────────────
git switch -c develop
git switch -c feature/<name> develop
git switch develop && git merge --no-ff feature/<name>
git switch -c release/<version> develop
git switch main && git merge --no-ff release/<version>
git tag -a v<version> -m "Release <version>"
git switch develop && git merge --no-ff release/<version>

# ─────────────────────────────────────────────────────
# GITHUB FLOW SHAPE
# ─────────────────────────────────────────────────────
git switch -c <short-lived-branch>
git switch main && git merge --no-ff <short-lived-branch>
git tag -a v<version> -m "deploy from main"
git branch -d <short-lived-branch>

# ─────────────────────────────────────────────────────
# TRUNK-BASED SHAPE
# ─────────────────────────────────────────────────────
git switch -c <tiny-branch>
git switch main && git merge --ff-only <tiny-branch>
git branch -d <tiny-branch>
# a new file (for example a flag file): stage it first
git add -A && git commit -m "<message>"
# ff-only refused: bring the branch up to date, then retry
git switch <tiny-branch> && git rebase main
git switch main && git merge --ff-only <tiny-branch>

# ─────────────────────────────────────────────────────
# INSPECT
# ─────────────────────────────────────────────────────
git log --all --oneline --graph        # compare the resulting shape
git log --oneline <branch>..main       # commits the branch is missing
git rev-list --merges --count HEAD     # how many merge commits
```

---

## What You Learned

- ✅ Built a Git Flow release cycle (`develop`, a feature branch and a release
  branch merged into both `main` and `develop`) and read its graph (Steps 1–9)
- ✅ Built GitHub Flow's single-long-lived-branch shape and read a graph with
  one diamond per merged branch (Steps 10–13)
- ✅ Built a linear history with `--ff-only` merges and met the `commit -am`
  trap on a new file (Steps 14–18, Try it 4)
- ✅ Saw `--ff-only` refuse on diverged branches and recovered with a rebase
  (Steps 19–20, Try it 3)
- ✅ Saw that a merge commit keeps a deleted branch's commits reachable, and
  that skipping the merge back into `develop` raises no error (Try it 1 and 2)
- ✅ Separated what the sources say from what the demo ran (Part 1, Part 4)

---

## Key Takeaways

1. **Git Flow's graph has several parallel lines by design.** Steps 1–9: `develop`, `feature/*` and `release/*`, with the release merged into both `main` and `develop` so the stabilization commit is on both.

2. **GitHub Flow keeps one long-lived branch.** Steps 10–13: no `develop`, no `release/*`; each branch is merged back and deleted.

3. **`--ff-only` gives a history with no merge commits, and it is this demo's choice for Trunk-Based.** Steps 14–18 and Try it 3. The sources read do not require it, and GitHub's own docs say a squash or rebase merge uses fast-forward merging.

4. **A merge commit keeps a deleted branch reachable.** Try it 1: after `git branch -d`, `main^2` still names the branch's last commit.

5. **Git does not notice a skipped merge back into `develop`.** Try it 2: `git branch -d` succeeded (it checks the branch you are on), and `git log develop..main` listed the commits `develop` lacked.

6. **Unfinished work can merge with its behaviour switched off.** Step 17: the flag file is on `main` immediately. Only the Git side was run.

7. **`git commit -a` never stages a new file.** Try it 4 and Step 16: `nothing added to commit but untracked files present`, exit status 1.

8. **`--ff-only` refuses on diverged branches and changes nothing.** Try it 3 and Step 19: `fatal: Not possible to fast-forward, aborting.`, exit status 128; a rebase onto `main` then lets it succeed (Step 20).

9. **The strategies' own sources limit them.** Git Flow's author suggests a simpler workflow for continuous delivery, and his article has no procedure for several released versions (Part 1, documentation-based).

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git init -b main` | Create an empty repository whose first branch is `main` |
| `git add -A` | Stage every change, including new files |
| `git commit -m "<msg>"` | Commit what is staged |
| `git commit -am "<msg>"` | Stage changes to tracked files, then commit; never picks up new files |
| `git switch -c <branch> [<start-point>]` | Create and switch to a new branch |
| `git switch <branch>` | Switch to an existing branch |
| `git merge --no-ff <branch> -m "<msg>"` | Merge and always make a merge commit |
| `git merge --ff-only <branch>` | Merge only if it can fast-forward; otherwise abort |
| `git merge --abort` | Back out of a merge that stopped on conflicts |
| `git tag -a v<version> -m "<msg>"` | Annotated tag on the current commit |
| `git branch -d <branch>` | Delete a branch merged into the current branch |
| `git rebase <branch>` | Replay the current branch on top of `<branch>` |
| `git log --all --oneline --graph` | Print every branch's shape |
| `git log --oneline <a>..<b>` | Commits reachable from `<b>` but not from `<a>` |
| `git rev-list --merges --count HEAD` | Count the merge commits in the history |
| `export GIT_AUTHOR_DATE="<date>"` | Pin the author date so hashes reproduce (with `GIT_COMMITTER_DATE`) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `develop` and `main` have diverged after a release | The release was merged into `main` but the merge back into `develop` was skipped | Merge the release branch (or `main^2`) into `develop` (Step 8, Try it 2) |
| Branches stay open for weeks and merging `main` into them conflicts | They drifted from `main` | Merge or split them sooner (Break-Fix 2) |
| `git commit -am` prints `nothing added to commit but untracked files present` | `-a` stages tracked files only | `git add <file>` or `git add -A`, then commit (Try it 4) |
| `git merge --ff-only <branch>` prints `fatal: Not possible to fast-forward, aborting.` | `main` has commits the branch lacks | `git switch <branch> && git rebase main`, then `git switch main && git merge --ff-only <branch>` (Step 20) |
| The `hint:` text under that error differs from this README | Git changed the hint's last line between versions | Ignore it; the `fatal:` line and the exit status 128 are the same (Step 19) |
| Later demos show odd commit dates | `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` are still exported from this demo | `unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/26-branching-strategies/src/break-fix
cd ~/git-mastery-labs/26-branching-strategies/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
export GIT_AUTHOR_DATE="2024-01-08T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-08T09:00:00+0000"
printf 'v1\n' > app.js
git add app.js
git commit -m "Initial commit"
git switch -c develop
```

Now run each broken command block in order, diagnose the error or unexpected
output from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — a Git Flow team merges release/2.0.0 into main and tags it,
# but forgets one step
export GIT_AUTHOR_DATE="2024-01-08T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-08T10:00:00+0000"
git switch -c release/2.0.0 develop
printf 'v2 prep\n' >> app.js
git commit -am "chore: bump to 2.0.0"
git switch main
git merge --no-ff release/2.0.0 -m "Release 2.0.0"
git tag -a v2.0.0 -m "Release 2.0.0"
git branch -d release/2.0.0
git log --oneline develop..main

# Command 2 — a GitHub Flow branch stays open for six weeks while main
# keeps moving
export GIT_AUTHOR_DATE="2024-01-15T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-15T09:00:00+0000"
git switch -c stale-search main
printf 'search hook\n' >> app.js
git add app.js
git commit -m "feat: start search"
# ...six weeks pass on main...
export GIT_AUTHOR_DATE="2024-02-26T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-02-26T09:00:00+0000"
git switch main
printf 'checkout v2\n' >> app.js
git commit -am "feat: rework checkout"
export GIT_AUTHOR_DATE="2024-02-27T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-02-27T09:00:00+0000"
printf 'pricing v2\n' >> app.js
git commit -am "feat: new pricing"
# back on the old branch, catch up with main
git switch stale-search
git log --oneline stale-search..main
git merge main
git merge --abort    # leave the stopped merge before Command 3

# Command 3 — a Trunk-Based team merges a half-finished feature directly to
# main with NO feature flag
export GIT_AUTHOR_DATE="2024-02-28T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-02-28T09:00:00+0000"
git switch main
printf 'half-finished checkout flow\n' > checkout.js
git add checkout.js
git commit -m "feat: new checkout (not done, no flag)"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — skipping the merge back into `develop`**

```bash
git branch -d release/2.0.0
# Deleted branch release/2.0.0 (was f7d9142).
git log --oneline develop..main
# 2f0b5d6 Release 2.0.0
# f7d9142 chore: bump to 2.0.0
```

Not a bug: Git accepted every command. Even `git branch -d` succeeded, because
with no upstream set it only checks that the branch is merged into the branch
you are on (`main`); it never asks about `develop`. `git log develop..main`
lists what exists only on `main`: the merge commit and the bump commit. The
next feature branch cut from `develop` will not have the bump. (`app.js` is
already tracked from the setup's first commit, so `commit -am` captured the
change; this is not the new-file trap of Step 16.)

Fix: merge the release branch into `develop` too, before deleting it, as in
Step 8: `git switch develop && git merge --no-ff release/2.0.0 -m "Merge
release/2.0.0 back into develop"`. After the branch is deleted, `main^2` names
the same commit (Try it 2).

---

**Error 2 — a "short-lived" GitHub Flow branch that isn't**

```bash
git log --oneline stale-search..main
# c84d777 feat: new pricing
# f2a709c feat: rework checkout
git merge main
# Auto-merging app.js
# CONFLICT (content): Merge conflict in app.js
# Automatic merge failed; fix conflicts and then commit the result.
# exit status 1
```

Two commits landed on `main` that the six-week-old branch lacks, and both
changed the same end of `app.js` that the branch also changed, so catching up
stops with a conflict. The longer a branch stays open, the more of `main` it
has to reconcile at once.

Fix: `git merge --abort` to back out, then merge `main` into the branch more
often, or split the feature into smaller pieces that can be merged
independently (with a flag, if part of it must stay unused). Resolving a
conflict that has already happened is covered in Demo 14.

---

**Error 3 — merging incomplete work with no flag**

```bash
git commit -m "feat: new checkout (not done, no flag)"
# [main 8a89def] feat: new checkout (not done, no flag)
#  1 file changed, 1 insertion(+)
#  create mode 100644 checkout.js
```

Not a bug: Git has no idea the code is unfinished, so it commits without
complaint. The half-finished file is now on `main`. Nothing in Git marks it as
unused; that is what the flag in Step 17 is for.

Fix: put the unfinished behaviour behind a flag that defaults to off before it
merges, not after.

</details>

---

## Interview Prep

**Q1. A team ships on a fixed two-week schedule and needs a stabilization phase before each release. Which of the three strategies' shapes matches, and what do the sources say about supporting several released versions?**
Git Flow's: a `release/*` branch separates what is stabilizing from ongoing `develop` work (Steps 6–8). On several released versions, say what is documented: the author's 2020 note says the model may fit teams that need to support multiple versions, and his article has no procedure for it. This demo built no hotfix branch and no patch to an older release, so it shows the release phase only.

**Q2. Why does Trunk-Based Development lean on automated checks more than Git Flow does?**
Branch isolation gives Git Flow a manual safety net: unfinished work stays on its branch until someone merges it. Trunk-Based Development lands changes on one branch continuously, so the sources point to checks before a change lands and to feature flags (Part 1, documentation-based). The demo shows the Git side of one such change (Step 17) and ran no CI.

**Q3. What is the graph-level difference between GitHub Flow and Trunk-Based Development as built here?**
The merge style. Step 12 used `--no-ff`, so the Step 13 graph shows a diamond per branch. Step 15 used `--ff-only`, so the Step 18 graph is a straight line. Part 1 adds the caveat: `--ff-only` is the demo's choice for Trunk-Based, and GitHub's squash and rebase merges also fast-forward, so the difference follows the merge method, not the strategy's name.

**Q4. How does a feature flag change when a piece of work counts as finished?**
With a long-lived feature branch, merging and exposing the work happen together. With a flag, the code can merge in small pieces while the flag stays off, and turning the flag on is a later decision (Step 17 shows the Git side; the application's flag logic is not shown).

**Q5. `git merge --ff-only` fails with "Not possible to fast-forward." What do you do, and why not just merge?**
The branches have diverged: `main` gained commits the branch lacks (Step 19, exit status 128). Rebase the branch onto `main` and retry (Step 20). A plain merge would work but make a merge commit, which is the shape the other two repositories have; on a team that wants a linear history, the refusal is the rule working.

---

## What's Next

**Next: Demo 27 — Recovering Lost Work.**

Section 7 continues with recovery: the reflog, `ORIG_HEAD`, recovering a
deleted branch and `git fsck --lost-found`. That is the plan for Demo 27; its
contents are unchecked until it is reviewed. Try it 1 here showed the reason a
deleted branch's commits are usually still reachable.

Following that: **Demo 28 — Debugging with Git**, **Demo 29 — GitHub Actions
CI**, **Demo 30a — Worktrees and Sparse Checkout**, **Demo 30b — Autosquash and
Rerere** and **Demo 31 — GitHub Pages Hosting**.

---

## References

| Topic | Resource |
|---|---|
| git-merge (`--no-ff`, `--ff-only`) | https://git-scm.com/docs/git-merge |
| git-switch | https://git-scm.com/docs/git-switch |
| git-tag | https://git-scm.com/docs/git-tag |
| Git Flow (original article, with the 2020 note) | https://nvie.com/posts/a-successful-git-branching-model/ |
| GitHub flow | https://docs.github.com/en/get-started/using-github/github-flow |
| Merging a pull request (merge methods) | https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request |
| Trunk-Based Development: short-lived feature branches | https://trunkbaseddevelopment.com/short-lived-feature-branches/ |

---

## Appendix — Anki Cards

**26-branching-strategies-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::26-branching-strategies
#separator:Comma
#columns:Front,Back,Tags
"How many long-lived branches does Git Flow use, and what are they?","Two: main and develop (the article calls them master and develop). feature/* branches off develop; release/* branches off develop and merges into both main (tagged there) and develop. The walkthrough's graph had several parallel lines.","demo26 branching git-flow"
"How many long-lived branches does GitHub Flow use?","One: main. Each change is a short-lived branch merged back and deleted. The Step 13 graph was a single diamond.","demo26 branching github-flow"
"Which merge flag gave a history with no merge commits in this demo's Trunk-Based repository, and is it required by Trunk-Based Development?","--ff-only. It is this demo's choice: the sources read do not require it, and GitHub's own squash and rebase merges also fast-forward.","demo26 branching trunk-based ff-only"
"How does Trunk-Based Development keep unfinished work from being used?","A flag that defaults to off: the code merges, and the flag file is on main immediately (Step 17). Only the Git side was run; the application's flag logic was not.","demo26 branching trunk-based feature-flags"
"What does Git Flow's author say in his 2020 note about continuous delivery?","That if your team is doing continuous delivery, a much simpler workflow like GitHub flow is the suggestion, and that git-flow may still fit teams supporting multiple versions. His article has no procedure for several released versions.","demo26 branching git-flow sources"
"What is the graph-level difference between GitHub Flow and Trunk-Based Development as built in this demo?","The merge style: --no-ff gave a diamond per branch, --ff-only gave a straight line. GitHub's squash and rebase merges would also give a straight line.","demo26 branching merge-style"
"Does git commit -am commit a file Git has never tracked?","No. -a stages changes to tracked files only: the commit fails with nothing added to commit but untracked files present, exit status 1. git add -A first.","demo26 commit-am untracked"
"Why is a Git Flow release branch merged into both main and develop?","So the stabilization commit (such as a version bump) is on both. Merging only into main leaves develop without it, and Git raises no error (Try it 2).","demo26 git-flow release-branch"
"What does git merge --ff-only do when main has a commit the branch lacks?","It refuses: fatal: Not possible to fast-forward, aborting., exit status 128, nothing changed. Rebase the branch onto main and retry.","demo26 ff-only refusal rebase"
"After git branch -d on a merged branch, can its commits be reached?","Yes, if it was merged with --no-ff: the merge commit's second parent (main^2) is the branch's last commit (Try it 1).","demo26 no-ff branch-d reachable"
"A branch has been open six weeks while main moved. What happens when you merge main into it?","In the Break-Fix run two commits on main changed the same end of app.js as the branch, so git merge main stopped with CONFLICT (content): Merge conflict in app.js. git merge --abort backs out.","demo26 stale-branch conflict break-fix"
"Why is merging half-finished work to main with no flag a problem?","Git accepts it without complaint (Break-Fix 3). Nothing marks the code as unused; put it behind a flag that defaults to off before it merges.","demo26 trunk-based feature-flags break-fix"
"After git branch -d release/2.0.0 succeeds on main, why can develop still lack the release commits?","With no upstream set, git branch -d only checks the branch is merged into the branch you are on. git log develop..main still listed the merge and bump commits (Break-Fix 1).","demo26 git-flow branch-d break-fix"
"Which pinned-clock variables should you unset when the demo is done?","GIT_AUTHOR_DATE and GIT_COMMITTER_DATE, or later commits keep the demo's dates.","demo26 environment dates"
```

---

## Appendix — Quiz

**26-branching-strategies-quiz.md:**

````markdown
# Quiz — Demo 26: Branching Strategies

> One correct answer per question unless stated otherwise.
> Target: 10 of 12 or better before moving to Demo 27.

---

**Q1.** How many long-lived branches does Git Flow use?

- A) Two — `main` and `develop`
- B) One
- C) Three
- D) It varies per team, no standard

<details>
<summary>Answer</summary>

**A** — Steps 1–9: `feature/*` and `release/*` are temporary, branching off and merging back into `develop`.

</details>

---

**Q2.** Why is a Git Flow release branch merged into both `main` and `develop`?

- A) Only `main` needs the merge
- B) Git requires every branch to merge into `develop`
- C) Otherwise `develop` would lack the release's stabilization commit
- D) To create a conflict on purpose

<details>
<summary>Answer</summary>

**C** — Step 8; skipping it (Break-Fix 1, Try it 2) leaves `develop` without the bump and raises no error.

</details>

---

**Q3.** How many long-lived branches does GitHub Flow use?

- A) Two
- B) One — `main`
- C) Three
- D) It requires `develop` too

<details>
<summary>Answer</summary>

**B** — Steps 10–13: no `develop`, no `release/*`.

</details>

---

**Q4.** Which flag gave this demo's Trunk-Based repository a history with no merge commits?

- A) `--no-ff`
- B) `--squash`
- C) `--abort`
- D) `--ff-only`

<details>
<summary>Answer</summary>

**D** — Steps 14–18. It is the demo's choice: the Trunk-Based sources read do not require it.

</details>

---

**Q5.** You run `git commit -am "add flags"` right after creating a new, never-added file. What happens?

- A) It commits the file
- B) It creates the file if missing
- C) It fails with `nothing added to commit but untracked files present`, exit status 1
- D) It only works with `--force`

<details>
<summary>Answer</summary>

**C** — Try it 4 and Step 16: `-a` stages tracked files only; `git add` first.

</details>

---

**Q6.** How does the demo keep unfinished work from being used in the Trunk-Based repository?

- A) A flag file that defaults to off, merged to `main` right away
- B) A long-lived feature branch
- C) It does not allow unfinished work
- D) A `release/*` branch

<details>
<summary>Answer</summary>

**A** — Step 17 (Git side only; the application's flag logic was not shown).

</details>

---

**Q7.** What does Git Flow's own article say about supporting several released versions in parallel?

- A) It gives a step-by-step procedure
- B) It forbids it
- C) It requires one `main` branch for every released version
- D) It has no procedure for it; the 2020 note says the model may fit such teams

<details>
<summary>Answer</summary>

**D** — Part 1 (documentation-based). This demo builds no patch to an older release.

</details>

---

**Q8.** After `git merge --no-ff b` and `git branch -d b`, how do you still reach `b`'s last commit?

- A) You cannot
- B) `main^2`, the merge commit's second parent
- C) `main~2`
- D) `git switch b`

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 3.

</details>

---

**Q9.** What is the graph-level difference between this demo's GitHub Flow and Trunk-Based repositories?

- A) They are identical
- B) GitHub Flow never uses branches
- C) `--no-ff` gave a diamond per branch; `--ff-only` gave a straight line
- D) Trunk-Based always uses more branches

<details>
<summary>Answer</summary>

**C** — Step 13 against Step 18. GitHub's squash and rebase merges also fast-forward, so the shape follows the merge method.

</details>

---

**Q10.** What does the 2020 note on Git Flow's article suggest for a team doing continuous delivery?

- A) A much simpler workflow, like GitHub flow
- B) More `release/*` branches
- C) A second `develop` branch
- D) Longer-lived feature branches

<details>
<summary>Answer</summary>

**A** — Part 1 (documentation-based).

</details>

---

**Q11.** You run `git merge --ff-only late-fix` after `main` gained a commit `late-fix` lacks. What happens?

- A) A merge commit is made anyway
- B) It prints `fatal: Not possible to fast-forward, aborting.`, exits 128 and changes nothing
- C) It rebases `late-fix` automatically
- D) It discards the new commit on `main`

<details>
<summary>Answer</summary>

**B** — Try it 3 and Step 19; rebase `late-fix` onto `main` and retry (Step 20).

</details>

---

**Q12.** According to GitHub's page on merging pull requests, which pull requests use fast-forward merging instead of `--no-ff`?

- A) All of them
- B) Draft ones
- C) None
- D) Squashed or rebased ones

<details>
<summary>Answer</summary>

**D** — Part 1 (documentation-based; GitHub was not used in this demo).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 12/12 | Import the Anki cards and move to Demo 27 |
| 10–11 | Review the wrong answers, then proceed |
| 8–9 | Re-read the relevant sections, retry those questions |
| Below 8 | Re-read this demo and redo the walkthrough before proceeding |
````