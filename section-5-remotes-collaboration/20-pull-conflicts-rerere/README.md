# Demo 20 — Resolving Conflicts During Pull

## Overview

Every piece of this demo is a recombination of things you already know.
`git pull` (Demo 17) is a fetch followed by an integration. The
integration is a merge (Demo 14's conflict mechanics) or a rebase (Demo
15's), depending on what you tell Git. This demo puts them together where
they collide in daily work: pulling into a branch you have also committed
to locally. It adds one new tool, `git rerere`, which remembers how you
resolved a conflict so you do not resolve the identical one twice.

Section 5 ends here. After this demo, Sections 1 to 5 compose: the object
model, staging, commits, undo, stash, branches, reachability, merging,
rebasing, conflicts, and now all of it across a remote.

**What this demo covers:**

- Why a plain `git pull` on diverged branches stops, and the three ways to
  tell it what to do (`--no-rebase`, `--rebase`, `--ff-only`, or the
  `pull.rebase` setting)
- A pull conflict with the merge strategy: Demo 14's markers, and why the
  bottom marker shows a hash
- The same conflict with `git pull --rebase`, where `HEAD` and the bottom
  marker swap roles
- `git rerere`: recording a resolution, reusing it in a merge and in a
  rebase, and what it still leaves for you to do
- `git rerere status` and `git rerere diff`

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`. The walkthrough in Part 3 is the
continuous lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 17 complete | `fetch`, `pull`, remote-tracking branches, bare repositories | You can say why `origin/main` can be out of date |
| Demo 14 complete | Conflict markers and the three index stages | You can read `<<<<<<< HEAD` markers without looking anything up |
| Demo 15 complete | Rebase conflicts and `git rebase --continue` | You can say what `--continue` does after a conflict |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 20 uses local folders as stand-ins for a real server, as in Demos
> 17 to 19: `src/remote.git/` (a bare repository) and two clones,
> `src/dev-a/` and `src/dev-b/`. The Try it units build their own
> throwaway copies in `src/try-it/`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Reconciliation on `pull` | On diverged branches a plain `git pull` fetches, then stops with `fatal: Need to specify how to reconcile divergent branches.` Pass a strategy, or set `pull.rebase` (Try it 1) |
| Pull conflict, merge strategy | Demo 14's markers; the bottom marker is the fetched commit's hash, because `pull` merges it by id (Try it 2) |
| Pull conflict, rebase strategy | `HEAD` is the work you pulled in, and the bottom marker is your own commit being replayed, the reverse of a merge conflict (Try it 3) |
| `git rerere` | Records a conflict's resolution and reapplies the content when the identical conflict recurs; you still `add` and finish (Try it 4 and 5) |
| `git rerere status` and `diff` | Show what rerere is tracking in the conflict in front of you (Try it 4) |

---

## Directory Structure

```
20-pull-conflicts-rerere/
├── README.md                              # this file
├── 20-pull-conflicts-rerere-anki.csv      # Anki flashcard deck
├── 20-pull-conflicts-rerere-quiz.md       # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── remote.git/                        # bare repo, stand-in for a server
    ├── dev-a/                             # your clone
    ├── dev-b/                             # a second clone: the teammate
    ├── rerere-lab/                        # a repository for the rerere step
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/remote.git/
src/dev-a/
src/dev-b/
src/rerere-lab/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 19.*

1. Is a pull request a Git object like a commit or a tag?
2. How do you fetch pull request 7's branch into a local branch `pr-7`?
3. With `receive.denyNonFastForwards true` on a server, why is
   `--force-with-lease` refused as well as `--force`?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** No. It is a GitHub record that points at a branch; the branch and
commits exist from the push.

**2.** `git fetch origin pull/7/head:pr-7`. A default clone's fetch rule
copies `refs/heads/*` only, so the ref must be named.

**3.** The rule is on the server and applies to every push whatever flag it
carries. The lease is a check your own clone makes against `origin/<branch>`.

</details>

---

## Part 1 — Why a Plain `git pull` Stops

When your branch and the server's both have commits the other lacks, a
plain `git pull` has two reasonable things to do, a merge or a rebase, and
Git will not pick one for you. It fetches, then stops without touching your
branch.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  git pull  =  git fetch   +   an integration you choose                  │
│                                                                          │
│  git pull --no-rebase   merge origin/main into your branch (Demo 14)     │
│  git pull --rebase      replay your commits on top of origin/main (15)   │
│  git pull --ff-only     only if your branch can simply move forward      │
│                                                                          │
│  git config pull.rebase false | true | ff-only   remember the choice     │
│                                                                          │
│  Nothing chosen and the branches diverged: fetch, then stop.             │
└──────────────────────────────────────────────────────────────────────────┘
```

Try it 1 shows the stop and each way out. Everything after it assumes the
choice has been made.

---

## Part 2 — Command Introductions

### Command introduction — `git pull --no-rebase`, `--rebase`, `--ff-only`

```
NAME
  git pull <strategy> — fetch, then integrate with the strategy you name

SYNTAX
  git pull --no-rebase [--no-edit]   merge the fetched commits
  git pull --rebase                  replay your commits on the fetched ones
  git pull --ff-only                 move forward only; refuse otherwise
  git config pull.rebase false|true  make the choice persistent
                                     (add --global for every repository)

OPTIONS
  --no-edit   keep the generated merge message instead of opening an editor

WHY
  Naming the strategy turns "Git refuses to guess" into a decision you made
  on purpose, once per pull or once per repository.

PRECONDITION
  # Requires: a remote with new commits.
  # Without a strategy on diverged branches it fetches, prints hints, and
  #   stops with "fatal: Need to specify how to reconcile divergent
  #   branches."

SCENARIOS
  Real life: your copy of the binder and the master both gained pages;
  you decide whether to staple yours in with a cover note (merge) or
  re-copy yours after the master's (rebase).
  Updating a branch you have also committed to. A team that wants one
  shared habit.

WHAT IT DOES
  Fetches into origin/main, then runs the strategy. A merge adds a merge
  commit; a rebase rewrites your local commits on top of origin/main (so
  they get new hashes, Demo 15); --ff-only does nothing unless your branch
  has no commits of its own.
```

> **Progress lines:** on a terminal, `fetch` and `pull` also print progress
> lines such as `remote: Counting objects`. The output shown in this demo
> leaves them out.

Try it 1 starts from diverged branches with no conflict, to show the choice
on its own:

> **Try it 1 — the stop, and three ways out** · about 10 minutes
>
> `dev-a` and `dev-b` are two clones of `server.git`. `dev-b` has pushed a
> commit and `dev-a` has made a different one, in different files, so there
> is no conflict yet. The `<path>` in the output stands for the folder where
> your `try-it` lives (yours differs), and `<h1>`, `<h2>` and so on stand for
> hashes (yours differ): the same label means the same commit. A terminal
> also prints branch and tag names in parentheses after some hashes in
> `git log` output, for example `(HEAD -> main)`; the output here shows them
> only where the command has `--decorate`.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway area in a `try-it` folder
> there; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> ident() {
>   git -C "${1:-.}" config user.name tryit
>   git -C "${1:-.}" config user.email tryit@lab.local
> }
> git init -q --bare -b main server.git
> git init -q -b main seed && ident seed && cd seed
> echo line1 > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b
> cd dev-b && echo team > team.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Teammate commit'
> git push -q && cd ../dev-a
> echo mine > mine.js && git add -A
> at 2024-01-10T10:03:00+0000 git commit -q -m 'My commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline
> # <h2> My commit
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h3> Teammate commit
> # <h1> Initial project structure
> ```
>
> **Task 1 — a plain pull**
>
> ```bash
> git pull
> # From <path>/server
> #    <h1>..<h3>  main       -> origin/main
> # hint: You have divergent branches and need to specify how to reconcile them.
> # hint: You can do so by running one of the following commands sometime before
> # hint: your next pull:
> # hint:
> # hint:   git config pull.rebase false  # merge
> # hint:   git config pull.rebase true   # rebase
> # hint:   git config pull.ff only       # fast-forward only
> # hint:
> # hint: You can replace "git config" with "git config --global" to set a default
> # hint: preference for all repositories. You can also pass --rebase, --no-rebase,
> # hint: or --ff-only on the command line to override the configured default per
> # hint: invocation.
> # fatal: Need to specify how to reconcile divergent branches.
> git status -sb | head -n 1
> # ## main...origin/main [ahead 1, behind 1]
> ```
>
> *Shows:* the fetch happened (`origin/main` moved) and your branch did not.
> This is a refusal to choose, not a failed conflict. On a terminal the
> `hint:` and `fatal:` lines come after the `From` lines, as here.
>
> **Task 2 — fast-forward only**
>
> ```bash
> git pull --ff-only
> # hint: Diverging branches can't be fast-forwarded, you need to either:
> # hint:
> # hint: git merge --no-ff
> # hint:
> # hint: or:
> # hint:
> # hint: git rebase
> # hint:
> # hint: Disable this message with "git config set advice.diverging false"
> # fatal: Not possible to fast-forward, aborting.
> ```
>
> *Shows:* `--ff-only` is the cautious choice: it integrates nothing unless
> your branch can simply move forward, and its hint names the two real
> options.
>
> **Task 3 — rebase**
>
> ```bash
> git branch mine
> git pull --rebase > /dev/null 2>&1
> git log --oneline --graph
> # * <h4> My commit
> # * <h3> Teammate commit
> # * <h1> Initial project structure
> ```
>
> *Shows:* one straight line. `My commit` is on top of the teammate's, and it
> has a new hash (`<h4>`, where it was `<h2>`): a rebase rewrote it. The
> branch `mine` is a bookmark on the original.
>
> **Task 4 — merge, made persistent**
>
> ```bash
> git reset -q --hard mine
> git config pull.rebase false
> git pull --no-edit > /dev/null
> git log --oneline --graph
> # *   <h5> Merge branch 'main' of <path>/server
> # |\
> # | * <h3> Teammate commit
> # * | <h2> My commit
> # |/
> # * <h1> Initial project structure
> ```
>
> *Shows:* with `pull.rebase false` set in this repository, a plain `git pull`
> needs no flag. The merge keeps `My commit` as it was (`<h2>`) and adds a
> merge commit.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git  main → <h3>      <h1> ◄── <h3>   Teammate commit   │
│           dev-a       main → <h2>      <h1> ◄── <h2>   My commit         │
│                                                                          │
│  --rebase    <h1> ◄── <h3> ◄── <h4>   one line, <h2> rewritten           │
│  --no-rebase <h1> ◄── <h2> ◄── <h5>   a diamond                          │
│                   └── <h3> ◄──┘          (<h2> kept)                     │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** the same two sets of commits became either a straight
> line (rebase) or a diamond (merge). Git left the choice to you.

---

### A pull conflict, merge strategy

A pull conflict is a merge conflict whose "theirs" side was just fetched.
Everything from Demo 14 applies: markers, the three index stages,
`git add`, then `git commit`. Try it 2 shows one, and the one thing that
looks new, the label on the bottom marker.

> **Try it 2 — a merge-strategy pull conflict** · about 10 minutes
>
> `dev-b` has pushed a change to the first line of `app.js`; `dev-a` has
> changed the same line locally. The `<path>` in the output stands for the
> folder where your `try-it` lives (yours differs), and `<h1>`, `<h2>` and
> so on stand for hashes (yours differ): the same label means the same
> commit, or the same file version.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway area in a `try-it` folder
> there; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> ident() {
>   git -C "${1:-.}" config user.name tryit
>   git -C "${1:-.}" config user.email tryit@lab.local
> }
> git init -q --bare -b main server.git
> git init -q -b main seed && ident seed && cd seed
> echo line1 > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b
> cd dev-b && echo 'line1 changed by B' > app.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Teammate commit'
> git push -q && cd ../dev-a
> echo 'line1 changed by A' > app.js && git add -A
> at 2024-01-10T10:03:00+0000 git commit -q -m 'My commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat app.js
> # line1 changed by A
> git -C ../server.git show main:app.js
> # line1 changed by B
> ```
>
> **Task 1 — pull with the merge strategy**
>
> ```bash
> git pull --no-rebase
> # From <path>/server
> #    <h1>..<h2>  main       -> origin/main
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # Automatic merge failed; fix conflicts and then commit the result.
> ```
>
> *Shows:* the fetch, then the same conflict Demo 14 produced.
>
> **Task 2 — read the markers and the stages**
>
> ```bash
> cat app.js
> # <<<<<<< HEAD
> # line1 changed by A
> # =======
> # line1 changed by B
> # >>>>>>> <h2>
> git ls-files -u
> # 100644 <h3> 1	app.js
> # 100644 <h4> 2	app.js
> # 100644 <h5> 3	app.js
> ```
>
> *Shows:* `HEAD` is your own work. The bottom marker is a hash, the commit
> `pull` fetched (`<h2>`, the same commit as `origin/main` in Task 1), not a
> name.
>
> **Task 3 — compare with a merge by name**
>
> ```bash
> git merge --abort
> git merge origin/main
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # Automatic merge failed; fix conflicts and then commit the result.
> cat app.js
> # <<<<<<< HEAD
> # line1 changed by A
> # =======
> # line1 changed by B
> # >>>>>>> origin/main
> git merge --abort
> ```
>
> *Shows:* the same merge started by hand labels the bottom marker
> `origin/main`. `git pull` merges the fetched commit by its id, which is why
> Task 2 showed a hash. The label is cosmetic; the content is the same.
>
> **Task 4 — resolve and push**
>
> ```bash
> git pull --no-rebase > /dev/null
> echo "line1 changed by A and B" > app.js
> git add app.js
> git commit -q --no-edit
> git push
> # To <path>/server.git
> #    <h2>..<h6>  main -> main
> ```
>
> *Shows:* resolve, `git add`, `git commit` (Demo 14), then an ordinary push,
> which is a fast-forward for the server because the merge contains
> `origin/main`.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  git pull --no-rebase    >>>>>>> <hash>      fetched commit, by id       │
│  git merge origin/main   >>>>>>> origin/main  the same commit, by name   │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** nothing about the conflict is specific to `pull`. Only
> the label on the incoming side differs, because of how `pull` names what
> it merges.

---

### A pull conflict, rebase strategy

With `--rebase` the same disagreement appears during a replay of your
commit, and the two sides change places.

> **Try it 3 — a rebase-strategy pull conflict, and the swap** · about 10 minutes
>
> The same situation as Try it 2: `dev-b` has pushed a change to the first
> line of `app.js` and `dev-a` has changed the same line locally. The
> `<path>` in the output stands for the folder where your `try-it` lives
> (yours differs), and `<h1>`, `<h2>` and so on stand for hashes (yours
> differ): the same label means the same commit.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway area in a `try-it` folder
> there; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> ident() {
>   git -C "${1:-.}" config user.name tryit
>   git -C "${1:-.}" config user.email tryit@lab.local
> }
> git init -q --bare -b main server.git
> git init -q -b main seed && ident seed && cd seed
> echo line1 > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b
> cd dev-b && echo 'line1 changed by B' > app.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Teammate commit'
> git push -q && cd ../dev-a
> echo 'line1 changed by A' > app.js && git add -A
> at 2024-01-10T10:03:00+0000 git commit -q -m 'My commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline
> # <h2> My commit
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h3> Teammate commit
> # <h1> Initial project structure
> ```
>
> **Task 1 — pull with the rebase strategy**
>
> ```bash
> git pull --rebase 2>&1 | grep -E 'CONFLICT|ould not apply'
> # CONFLICT (content): Merge conflict in app.js
> # error: could not apply <h2>... My commit
> # Could not apply <h2>... # My commit
> git status -sb
> # ## HEAD (no branch)
> # UU app.js
> ```
>
> *Shows:* Git stopped in the middle of the replay (`HEAD (no branch)`): it
> was applying `My commit` on top of the teammate's commit and could not.
>
> **Task 2 — read the markers**
>
> ```bash
> cat app.js
> # <<<<<<< HEAD
> # line1 changed by B
> # =======
> # line1 changed by A
> # >>>>>>> <h2> (My commit)
> ```
>
> *Shows:* the swap. `HEAD` is the teammate's work, the new base the replay
> stands on. The bottom marker, with a hash and a subject, is your own
> commit being replayed. In Try it 2 the same two edits sat on the opposite
> sides.
>
> **Task 3 — resolve and continue**
>
> ```bash
> echo "line1 changed by A and B" > app.js
> git add app.js
> GIT_EDITOR=true git rebase --continue
> # [detached HEAD <h4>] My commit
> #  1 file changed, 1 insertion(+), 1 deletion(-)
> # Successfully rebased and updated refs/heads/main.
> git push
> # To <path>/server.git
> #    <h3>..<h4>  main -> main
> ```
>
> *Shows:* the finish for a rebase is `git rebase --continue`, not
> `git commit` (Demo 15). `GIT_EDITOR=true` accepts the commit message that a
> real `--continue` would show you in your editor. Your commit has a new hash,
> `<h4>`, and the push is a fast-forward.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  git pull --no-rebase   HEAD = your work     bottom = fetched            │
│  git pull --rebase      HEAD = pulled work   bottom = YOUR commit        │
│                                              (hash and subject)          │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** read a rebase conflict by the label, not the position: the
> side with a hash and a subject is your own commit, whichever strategy
> raised the conflict.

---

### Command introduction — `git rerere`

```
NAME
  git rerere — "reuse recorded resolution": remember how a conflict was
               resolved and reapply the content if the identical conflict
               happens again

SYNTAX
  git config rerere.enabled true   turn it on for this repository
  git rerere status                list files rerere is tracking in the
                                   current conflict
  git rerere diff                  show the current state against the
                                   recorded conflict

OPTIONS
  rerere.enabled is off by default and is a per-repository setting
  (add --global for every repository).

WHY
  The same conflict can recur: re-attempting a merge after aborting it, or
  rebasing a long-lived branch again and again. Resolving it by hand twice
  is wasted work.

PRECONDITION
  # Requires: rerere.enabled true BEFORE the first conflict. It cannot
  #   record a resolution that was made while it was off.

SCENARIOS
  Real life: the editor writes down how a clash between two chapters was
  fixed, and fixes the next identical clash the same way.
  Rebasing a branch repeatedly. Merging, aborting and merging again.

WHAT IT DOES
  When a conflict appears, rerere stores its "preimage" under
  .git/rr-cache/. When you commit the resolution it stores the
  "postimage". The next time the identical conflict appears it writes the
  recorded resolution into the file. The file still counts as unmerged:
  you run `git add` and finish the merge or rebase yourself.
```

> **Try it 4 — record a resolution, then reuse it in a merge** · about 10 minutes
>
> A single repository `rr` with two branches that change the same line. The
> `<h1>` and `<h2>` in the output stand for hashes (yours differ): the same
> label means the same commit.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway area in a `try-it` folder
> there; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> ident() {
>   git -C "${1:-.}" config user.name tryit
>   git -C "${1:-.}" config user.email tryit@lab.local
> }
> git init -q -b main rr && ident rr && cd rr
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature && echo 'feature version' > app.js && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'feature change'
> git switch -q main && echo 'main version' > app.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'main change'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git config rerere.enabled
> git log --oneline --all
> # <h3> main change
> # <h2> feature change
> # <h1> Initial project structure
> ```
>
> *Shows:* the first command prints nothing: rerere is off.
>
> **Task 1 — turn it on and cause the conflict**
>
> ```bash
> git config rerere.enabled true
> git merge feature
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # Recorded preimage for 'app.js'
> # Automatic merge failed; fix conflicts and then commit the result.
> git rerere status
> # app.js
> ```
>
> *Shows:* rerere recorded the conflicted state and now tracks `app.js`.
>
> **Task 2 — resolve, and see what it records**
>
> ```bash
> echo "resolved: main version wins" > app.js
> git rerere diff
> # --- a/app.js
> # +++ b/app.js
> # @@ -1,5 +1 @@
> # -<<<<<<<
> # -feature version
> # -=======
> # -main version
> # ->>>>>>>
> # +resolved: main version wins
> git add app.js
> git commit -q --no-edit
> # Recorded resolution for 'app.js'.
> ls .git/rr-cache/*/
> # postimage
> # preimage
> ```
>
> *Shows:* `git rerere diff` compares the recorded conflict with your edit
> (rerere stores the two sides in a fixed order, so `feature version` comes
> first here although it was the incoming side).
> Committing printed `Recorded resolution`, and the cache holds the two
> files.
>
> **Task 3 — undo the merge and repeat it**
>
> ```bash
> git reset -q --hard HEAD~1
> git merge feature
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # Resolved 'app.js' using previous resolution.
> # Automatic merge failed; fix conflicts and then commit the result.
> cat app.js
> # resolved: main version wins
> git status | head -n 8
> # On branch main
> # You have unmerged paths.
> #   (fix conflicts and run "git commit")
> #   (use "git merge --abort" to abort the merge)
> # 
> # Unmerged paths:
> #   (use "git add <file>..." to mark resolution)
> # 	both modified:   app.js
> ```
>
> *Shows:* the identical conflict came back, and the file already holds the
> recorded resolution. Git still calls it a conflict and says so.
>
> **Task 4 — finish it yourself**
>
> ```bash
> git rerere status
> git add app.js
> git commit -q --no-edit
> git log --oneline
> # <h4> Merge branch 'feature'
> # <h3> main change
> # <h2> feature change
> # <h1> Initial project structure
> ```
>
> *Shows:* `git rerere status` prints nothing once the file is resolved. The
> steps rerere saves you are the editing ones; `git add` and the commit
> remain.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  conflict #1   preimage recorded      you resolve      postimage recorded│
│  conflict #2   (identical)            content reapplied automatically    │
│                                                                          │
│  still yours: git add, then git commit (or git rebase --continue)        │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** rerere is a memory for resolutions, not a decision-maker:
> it needs you to resolve a conflict once, and it never settles a conflict
> it has not seen.

---

> **Try it 5 — reuse a resolution in a rebase** · about 8 minutes
>
> A repository `rb` with a branch `feature-branch` and two branches
> `attempt1` and `attempt2` that change the same line the same way. The
> `<h1>` and `<h2>` in the output stand for hashes (yours differ): the same
> label means the same commit.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway area in a `try-it` folder
> there; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> ident() {
>   git -C "${1:-.}" config user.name tryit
>   git -C "${1:-.}" config user.email tryit@lab.local
> }
> git init -q -b main rb && ident rb && cd rb
> git config rerere.enabled true
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature-branch && echo 'feature content' > app.js && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'feature change'
> for n in 1 2; do git switch -q -c attempt$n main && echo 'main content' > app.js && git add -A
> at 2024-01-10T10:0$n:00+0000 git commit -q -m "attempt$n change"; done
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> #   attempt1
> #   attempt2
> #   feature-branch
> # * main
> git config rerere.enabled
> # true
> ```
>
> **Task 1 — rebase the first branch and resolve**
>
> ```bash
> git switch -q attempt1
> git rebase feature-branch 2>&1 | grep -E 'CONFLICT|Recorded'
> # CONFLICT (content): Merge conflict in app.js
> # Recorded preimage for 'app.js'
> echo "resolved content" > app.js
> git add app.js
> GIT_EDITOR=true git rebase --continue 2>&1 | tail -n 1
> # Successfully rebased and updated refs/heads/attempt1.
> ```
>
> *Shows:* rerere recorded the conflict, then the resolution you made.
>
> **Task 2 — rebase the second branch**
>
> ```bash
> git switch -q attempt2
> git rebase feature-branch 2>&1 | grep -E 'CONFLICT|Resolved'
> # CONFLICT (content): Merge conflict in app.js
> # Resolved 'app.js' using previous resolution.
> cat app.js
> # resolved content
> git status -sb | head -n 2
> # ## HEAD (no branch)
> # UU app.js
> ```
>
> *Shows:* the content is already resolved, and the rebase is still stopped
> with the file unmerged.
>
> **Task 3 — finish it**
>
> ```bash
> git add app.js
> GIT_EDITOR=true git rebase --continue 2>&1 | tail -n 1
> # Successfully rebased and updated refs/heads/attempt2.
> ```
>
> *Shows:* the same ending as any rebase conflict: `git add`, then
> `git rebase --continue`.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  attempt1 rebased   conflict   you resolve     resolution recorded       │
│  attempt2 rebased   identical conflict   content reapplied               │
│                                                                          │
│  still yours: git add, then git rebase --continue                        │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** rerere works for rebases the same way it did for the
> merge, and the finishing command is again the one the operation needs.

---

## Part 3 — Walkthrough: Pull Conflicts and `rerere`

One continuous run in `src/`. A bare repository stands in for the server
and two clones stand in for developers A and B. Each step's block holds
commands only; the **Expected:** line says what to look for. On a terminal,
fetch, pull and push also print progress lines that are not listed here.

### Step 1 — Create the server and the two clones

```bash
cd ~/git-mastery-labs/20-pull-conflicts-rerere/src
git init -q --bare -b main remote.git
git clone -q remote.git dev-a
cd dev-a
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "line1" > app.js
git add -A
git commit -q -m "Initial project structure"
git push -q -u origin main
cd ..
git clone -q remote.git dev-b
git -C dev-b config user.name "demoit"
git -C dev-b config user.email "demoit@lab.local"
```

**Expected:** the first clone prints `warning: You appear to have cloned an
empty repository.`; nothing else prints.

### Step 2 — Both developers change the same line

```bash
cd dev-b
echo "line1 changed by B" > app.js
git commit -q -am "Dev B changes line1"
git push -q
cd ../dev-a
echo "line1 changed by A" > app.js
git commit -q -am "Dev A changes line1"
```

**Expected:** no output. `dev-b` is on the server; `dev-a` has not seen it.

### Step 3 — Pull: the stop, then a merge with a conflict

```bash
git pull
git pull --no-rebase
cat app.js
```

**Expected:** the first pull fetches and stops with `fatal: Need to specify
how to reconcile divergent branches.`; the second prints `CONFLICT
(content): Merge conflict in app.js`; `cat` shows `HEAD` (`line1 changed by
A`) above `=======` and `line1 changed by B` below, with the fetched
commit's hash after the closing `>>>>>>>`.

```bash
echo "line1 changed by A and B" > app.js
git add app.js
git commit -q --no-edit
git push -q
git log --oneline --graph
```

**Expected:** a merge commit on top, with both developers' commits under it
and the initial commit at the bottom.

### Step 4 — The same shape with `--rebase`

```bash
cd ../dev-b
git pull -q
echo "line1 changed by A and B and C" > app.js
git commit -q -am "Dev B: third change"
git push -q
cd ../dev-a
echo "line1 modified locally by A again" > app.js
git commit -q -am "Dev A: fourth change"
git pull --rebase 2>&1 | grep -E 'CONFLICT|ould not apply'
cat app.js
```

**Expected:** `dev-b`'s plain `git pull` works, because its branch only
needed to move forward. In `dev-a` the rebase stops: `CONFLICT (content):
Merge conflict in app.js`. The markers show `HEAD` holding `line1 changed by
A and B and C` (the pulled work) and the bottom marker holding `line1
modified locally by A again`, labelled with a hash and `(Dev A: fourth
change)`.

```bash
echo "line1 changed by A and B and C, plus A's edit" > app.js
git add app.js
GIT_EDITOR=true git rebase --continue
git push -q
git status -sb
```

**Expected:** `Successfully rebased and updated refs/heads/main.`, then
`## main...origin/main`.

### Step 5 — `git rerere`, recorded and reused

```bash
cd ..
git init -q -b main rerere-lab
cd rerere-lab
git config user.name "demoit"
git config user.email "demoit@lab.local"
git config rerere.enabled true
echo "base" > app.js
git add -A
git commit -q -m "Initial project structure"
git switch -q -c feature
echo "feature version" > app.js
git commit -q -am "feature change"
git switch -q main
echo "main version" > app.js
git commit -q -am "main change"
git merge feature
echo "resolved: main version wins" > app.js
git add app.js
git commit -q --no-edit
git reset -q --hard HEAD~1
git merge feature
cat app.js
```

**Expected:** the first merge prints `Recorded preimage for 'app.js'`; the
commit prints `Recorded resolution for 'app.js'.`. After the reset, the
second merge prints `Resolved 'app.js' using previous resolution.` and `cat`
shows `resolved: main version wins`.

```bash
git add app.js
git commit -q --no-edit
git log --oneline
```

**Expected:** the merge commit on top of `main change` and `feature change`.

### Step 6 — Verify and clean up

```bash
cd ../dev-a
git status -sb
cd ..
rm -rf remote.git dev-a dev-b rerere-lab
```

**Expected:** `## main...origin/main`, then the four folders are gone (the
Break-Fix folder, if you made one, stays until you remove it).

---

## Part 4 — Decision Guide: Which Way to Pull?

| Situation | Command | Why this one |
|---|---|---|
| Plain `git pull` stops with "Need to specify how to reconcile divergent branches" | Choose one: `--no-rebase`, `--rebase` or `--ff-only` | Git will not pick for you |
| You want to keep your commits exactly as they are | `git pull --no-rebase` | A merge commit joins the two lines (Try it 1) |
| You want one straight line, and your commits are not shared yet | `git pull --rebase` | Your commits are rewritten (Demo 15's golden rule applies) |
| You want to integrate nothing unless it is a plain move forward | `git pull --ff-only` | Refuses on diverged branches |
| You want the choice made once per repository | `git config pull.rebase false` or `true` | A plain `git pull` then needs no flag |
| A rebase conflict: which side is mine? | The marker with a hash and a subject | `HEAD` is the pulled work (Try it 3) |
| The same conflict keeps coming back | `git config rerere.enabled true` before it happens | Reapplies the recorded content; you still `add` and finish |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# CHOOSING A STRATEGY
# ─────────────────────────────────────────────────────
git pull --no-rebase --no-edit    # merge the fetched commits
git pull --rebase                 # replay your commits on top
git pull --ff-only                # move forward or refuse
git config pull.rebase false      # persistent: merge (this repository)
git config pull.rebase true       # persistent: rebase (this repository)

# ─────────────────────────────────────────────────────
# READING A PULL CONFLICT
# ─────────────────────────────────────────────────────
git status -sb                    # UU = unmerged; HEAD (no branch) = in a rebase
git ls-files -u                   # the three stages (Demo 14)
git merge --abort                 # leave a merge conflict
git rebase --abort                # leave a rebase conflict

# ─────────────────────────────────────────────────────
# RERERE
# ─────────────────────────────────────────────────────
git config rerere.enabled true    # this repository only (--global for all)
git rerere status                 # files rerere is tracking right now
git rerere diff                   # the recorded conflict against the file
ls .git/rr-cache/*/               # preimage and postimage
```

---

## What You Learned

- ✅ Saw why a plain `git pull` on diverged branches stops, and chose a
  strategy three ways (a flag, `--ff-only`, a persistent setting)
- ✅ Resolved a pull conflict with a merge and read why the bottom marker is
  a hash
- ✅ Resolved the same conflict with `--rebase` and read the swapped sides
- ✅ Recorded a resolution with `git rerere`, reused it in a merge and in a
  rebase, and finished each by hand
- ✅ Read `git rerere status` and `git rerere diff` during a conflict

---

## Key Takeaways

1. **A plain `git pull` on diverged branches fetches, then stops.** Try it 1: `origin/main` moved, your branch did not, and the last line was `fatal: Need to specify how to reconcile divergent branches.`

2. **Three flags and one setting name the strategy.** Try it 1: `--ff-only` refused with `Not possible to fast-forward`; `--rebase` made one line and rewrote your commit; `pull.rebase false` made a plain pull merge.

3. **A merge-strategy pull conflict is a Demo 14 conflict.** Try it 2: same markers, same index stages, resolved with `git add` and `git commit`.

4. **The bottom marker of a pull's merge conflict is a hash because `pull` merges the fetched commit by id.** Try it 2: `git merge origin/main` on the same state labelled it `origin/main`.

5. **In a rebase conflict, `HEAD` is the pulled work and the marker with a hash and subject is your own commit.** Try it 3: the same two edits that sat on the opposite sides in Try it 2.

6. **A rebase conflict ends with `git add` and `git rebase --continue`.** Try it 3: `git commit` is for merges.

7. **`git rerere` reapplies the content of a recorded resolution and leaves the finish to you.** Try it 4 and 5: `Resolved 'app.js' using previous resolution.`, and the file was still unmerged.

8. **`rerere.enabled` must be on before the conflict, in the repository where it happens.** Try it 4 started with it off, and the Break-Fix shows a resolution made while it was off teaching nothing.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git pull --no-rebase --no-edit` | Fetches and merges, keeping the generated message |
| `git pull --rebase` | Fetches and replays your commits on top |
| `git pull --ff-only` | Fetches; integrates only a plain move forward |
| `git config pull.rebase false` / `true` | Makes merge or rebase the default in this repository |
| `git rebase --continue` | Resumes after you resolved and staged |
| `git rebase --abort` | Cancels a rebase and restores the earlier state |
| `git config rerere.enabled true` | Turns on resolution recording in this repository |
| `git rerere status` | Lists files rerere is tracking in the current conflict |
| `git rerere diff` | Shows the recorded conflict against the current file |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git pull` ends with "Need to specify how to reconcile divergent branches" | Diverged branches and no strategy chosen | `git pull --no-rebase --no-edit`, `--rebase`, or `git config pull.rebase <false/true>` |
| `git pull --ff-only` ends with "Not possible to fast-forward, aborting" | Your branch has commits the server lacks | Choose merge or rebase instead |
| The bottom marker of a conflict is a long hash | `pull` merged the fetched commit by id | Expected; it names the commit `pull` fetched |
| `git status` says `HEAD (no branch)` after a pull | A `pull --rebase` stopped on a conflict | Resolve, `git add`, `git rebase --continue` (or `git rebase --abort`) |
| Resolved a rebase conflict but `git commit` did nothing useful | A rebase is finished with `--continue`, not `commit` | `git rebase --continue` |
| rerere did not reuse a resolution | It was off, or off in this repository, when the conflict was first resolved | `git config rerere.enabled true` before the next conflict |
| rerere filled the file but Git still says unmerged | Reusing a resolution does not stage it | `git add <file>`, then `git commit` or `git rebase --continue` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/20-pull-conflicts-rerere/src/break-fix
cd ~/git-mastery-labs/20-pull-conflicts-rerere/src/break-fix
git init -q --bare -b main remote.git
git clone -q remote.git dev-a
cd dev-a
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A
git commit -q -m "base commit"
git push -q -u origin main
cd ..
git clone -q remote.git dev-b
git -C dev-b config user.name "demoit"
git -C dev-b config user.email "demoit@lab.local"
cd dev-a
```

Cloning the empty `remote.git` prints a warning; that is expected. Now run
each broken command, diagnose the error or unexpected output from the
output alone, and fix it. No looking anything up.

```bash
# Command 1 — expect a plain pull to just work on diverged branches
cd ../dev-b
echo "b change" >> app.js
git commit -q -am "Dev B change"
git push -q
cd ../dev-a
echo "a change" >> app.js
git commit -q -am "Dev A change"
git pull

# Command 2 — read a rebase conflict as if HEAD were your own work
git pull --rebase 2>&1 | grep -E 'CONFLICT'
cat app.js
git rebase --abort

# Command 3 — turn rerere on after a conflict was already resolved
cd ..
git init -q -b main late
cd late
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A
git commit -q -m "base"
git switch -q -c f
echo "f version" > app.js
git commit -q -am "f change"
git switch -q main
echo "main version" > app.js
git commit -q -am "main change"
git merge f 2>&1 | tail -n 1
echo "resolved" > app.js
git add app.js
git commit -q --no-edit
git config rerere.enabled true
git reset -q --hard HEAD~1
git merge f

# Command 4 — expect rerere to finish a rebase on its own
cd ..
git init -q -b main rb
cd rb
git config user.name "demoit"
git config user.email "demoit@lab.local"
git config rerere.enabled true
echo "base" > app.js
git add -A
git commit -q -m "base"
git switch -q -c feature-branch
echo "feature content" > app.js
git commit -q -am "feature change"
for n in 1 2; do
  git switch -q -c attempt$n main
  echo "main content" > app.js
  git commit -q -am "attempt$n change"
done
git switch -q attempt1
git rebase feature-branch > /dev/null 2>&1
echo "resolved content" > app.js
git add app.js
GIT_EDITOR=true git rebase --continue > /dev/null 2>&1
git switch -q attempt2
git rebase feature-branch > /dev/null 2>&1
git status -sb
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — expecting a plain pull to work on diverged branches**

The fetch happens and then Git stops:
```
fatal: Need to specify how to reconcile divergent branches.
```
Not a bug: your branch and the server's each have a commit the other lacks,
and Git will not choose between merge and rebase.

Fix: `git pull --no-rebase --no-edit` (or `--rebase`), or set `pull.rebase`
once for the repository.

---

**Error 2 — reading `HEAD` as your own work in a rebase conflict**

The markers read:
```
base
<<<<<<< HEAD
b change
=======
a change
>>>>>>> <h> (Dev A change)
```
`HEAD` holds `b change`, the work you just pulled; your own commit is the
bottom marker, the one with a hash and a subject. Keeping the top half as
"mine" would discard your edit.

Fix: read the label. `git rebase --abort` (the last line of Command 2)
restores the state from before the pull, which is why Command 2 ends with
it.

---

**Error 3 — turning rerere on after the resolution**

The second merge prints `Recorded preimage for 'app.js'`, not `Resolved
'app.js' using previous resolution.` rerere was off when the first conflict
was resolved, so there was nothing stored to reuse. It only starts
recording at the second conflict, with the setting now on.

Fix: set `rerere.enabled true` before the conflict you want it to learn
from, in that repository.

---

**Error 4 — expecting rerere to finish a rebase**

`git status -sb` prints:
```
## HEAD (no branch)
UU app.js
```
rerere wrote the resolved content into `app.js`, but the rebase is stopped
and the file is unmerged.

Fix: `git add app.js`, then `GIT_EDITOR=true git rebase --continue`.

</details>

---

## Interview Prep

**Q1. A developer says "`git pull` just merges". Is that what happens on diverged branches in this series' Git?**
No. On 2.56.1, with no strategy chosen, `git pull` fetches and stops with `fatal: Need to specify how to reconcile divergent branches.` (Try it 1, Task 1). You choose per pull (`--no-rebase`, `--rebase`, `--ff-only`) or per repository (`pull.rebase`).

**Q2. During a conflict from `git pull --rebase`, how do you tell which side is yours?**
By the label. The bottom marker, with a hash and a subject, is your own commit being replayed; `HEAD` is the work you pulled (Try it 3, Task 2). In a conflict from `git pull --no-rebase`, `HEAD` is your own work and the bottom marker is the fetched commit's hash (Try it 2, Task 2).

**Q3. Why is the bottom marker in a pull's merge conflict a hash and not `origin/main`?**
`git pull` merges the commit it fetched by its id. A merge started by hand with `git merge origin/main` labels the same commit `origin/main` (Try it 2, Task 3).

**Q4. What does `git rerere` save you, and what does it leave to you?**
It saves re-editing a conflict it has seen before: the recorded content is written into the file (Try it 4, Task 3). It leaves you the decision on a new conflict and the finishing steps: `git add` and `git commit`, or `git rebase --continue` (Try it 4, Task 4; Try it 5, Task 3). It must be enabled before the first conflict, in the same repository.

---

## What's Next

**Section 5 is complete.** A Section 5 milestone (Cold Recall, Hands-On
Practical, Command and Parameter Quiz and Pass Criteria across Demos 17 to
20) comes before Section 6.

**Next: Section 6.** Section 6 begins with Demo 21a (tags and Semantic
Versioning), which takes the push commands of Demos 17 and 18 and applies
them to tags. The other Section 6 demos have not all been reviewed yet, so
any description of them here is unchecked.

---

## References

| Topic | Resource |
|---|---|
| git-pull documentation (`--rebase`, `--no-rebase`, `--ff-only`, `pull.rebase`) | https://git-scm.com/docs/git-pull |
| git-rerere documentation | https://git-scm.com/docs/git-rerere |
| Pro Git — Rerere | https://git-scm.com/book/en/v2/Git-Tools-Rerere |

---

## Appendix — Anki Cards

**20-pull-conflicts-rerere-anki.csv:**

```
#deck:git-mastery-labs::Section 5 - Remotes & Collaboration::20-pull-conflicts-rerere
#separator:Comma
#columns:Front,Back,Tags
"What does a plain git pull do on diverged branches with no strategy chosen?","It fetches (origin/main moves), prints hints, and stops with 'fatal: Need to specify how to reconcile divergent branches.' Your branch is not touched.","demo20 pull divergent stop"
"Name three ways to tell git pull what to do on diverged branches.","A flag for this pull (--no-rebase, --rebase or --ff-only), or git config pull.rebase false|true (or pull.ff only) to make the choice for the repository.","demo20 pull strategy config"
"What does git pull --ff-only do on diverged branches?","It refuses: 'fatal: Not possible to fast-forward, aborting.' with a hint naming git merge --no-ff and git rebase.","demo20 pull ff-only"
"What happens to your local commit after git pull --rebase?","It is replayed on top of origin/main and gets a new hash; the history is one straight line (Demo 15's rewrite rule).","demo20 pull rebase rewrite"
"In a conflict from git pull --no-rebase, why is the bottom marker a hash?","git pull merges the commit it fetched by its id. git merge origin/main on the same state labels the marker origin/main.","demo20 pull-conflict marker hash"
"In a conflict from git pull --rebase, which marker is your own commit?","The bottom one, labelled with a hash and a subject. HEAD is the work you pulled in. In a git pull --no-rebase conflict it is the other way round.","demo20 rebase-conflict head swapped"
"How do you finish after resolving a pull --rebase conflict?","git add the file, then git rebase --continue (not git commit). git rebase --abort restores the state from before the pull.","demo20 rebase continue"
"What does git rerere do the first time a conflict appears and is resolved, with rerere.enabled true?","It prints 'Recorded preimage' at the conflict and 'Recorded resolution' at your commit, and stores preimage and postimage under .git/rr-cache/.","demo20 rerere record"
"An identical conflict recurs after rerere recorded a resolution. What happens, and what is left for you?","'Resolved ... using previous resolution.': the content is written into the file. The file is still unmerged, so you git add it and git commit (or git rebase --continue).","demo20 rerere reuse still-manual"
"Does turning rerere on after a conflict was resolved let it reuse that resolution?","No. It was not recorded. The next conflict prints 'Recorded preimage' instead of 'Resolved ...'; set rerere.enabled before the conflict.","demo20 rerere late-enable"
"Is rerere.enabled global or per repository?","Per repository unless you use git config --global rerere.enabled true.","demo20 rerere scope"
"What do git rerere status and git rerere diff show?","During a conflict: status lists the files rerere is tracking, and diff shows the recorded conflict against the file's current content. After the file is resolved and staged, status prints nothing.","demo20 rerere status diff"
```

---

## Appendix — Quiz

**20-pull-conflicts-rerere-quiz.md:**

````markdown
# Quiz — Demo 20: Resolving Conflicts During Pull

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 5 milestone.

---

**Q1.** `git pull` is run on diverged branches with no strategy chosen.
What happens?

- A) It merges automatically
- B) It fetches, then stops with "Need to specify how to reconcile divergent branches"
- C) It rebases automatically
- D) It fast-forwards

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 1.

</details>

---

**Q2.** Which command integrates nothing unless your branch can simply move
forward?

- A) `git pull --no-rebase`
- B) `git pull --rebase`
- C) `git pull --no-edit`
- D) `git pull --ff-only`

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2.

</details>

---

**Q3.** After `git pull --rebase` of one local commit onto a teammate's
commit, what is true of your commit?

- A) It has a new hash: the rebase rewrote it
- B) It keeps its hash and gains a merge commit
- C) It is deleted
- D) It moves to the server's `origin/main` unchanged

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 3 (`<h2>` became `<h4>`).

</details>

---

**Q4.** In a conflict from `git pull --no-rebase`, what does the bottom
marker show?

- A) `origin/main`
- B) `FETCH_HEAD`
- C) The hash of the fetched commit, because `pull` merges it by id
- D) The name of your own branch

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 2.

</details>

---

**Q5.** The same conflict started with `git merge origin/main` after a
fetch. What does the bottom marker show?

- A) The hash of the fetched commit
- B) `HEAD`
- C) `FETCH_HEAD`
- D) `origin/main`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 3.

</details>

---

**Q6.** In a conflict from `git pull --rebase`, which marker is your own
commit?

- A) The one labelled `HEAD`
- B) The bottom one, with a hash and a subject
- C) Neither: both are the teammate's
- D) Whichever is listed first in the file

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 2.

</details>

---

**Q7.** How do you finish after resolving a `git pull --rebase` conflict?

- A) `git add` the file, then `git rebase --continue`
- B) `git commit`
- C) `git merge --continue`
- D) `git pull` again

<details>
<summary>Answer</summary>

**A** — Try it 3, Task 3.

</details>

---

**Q8.** An identical conflict recurs after `rerere` recorded a resolution.
What happens?

- A) The merge finishes by itself
- B) Nothing; `rerere` works once
- C) The recorded content is written into the file, and you still `git add` and finish
- D) Git deletes the file

<details>
<summary>Answer</summary>

**C** — Try it 4, Tasks 3 and 4.

</details>

---

**Q9.** You turn on `rerere.enabled` after resolving a conflict, then
repeat the identical conflict. What does Git print?

- A) `Resolved 'app.js' using previous resolution.`
- B) `Recorded preimage for 'app.js'`: nothing was recorded earlier
- C) An error about `rerere`
- D) Nothing

<details>
<summary>Answer</summary>

**B** — Break-Fix, Command 3.

</details>

---

**Q10.** During an unresolved conflict, what does `git rerere diff` show?

- A) The list of all recorded resolutions
- B) The difference between two branches
- C) The staged changes
- D) The recorded conflict against the file's current content

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 2.

</details>

---

**Q11.** What is the scope of `git config rerere.enabled true`?

- A) This repository only, unless `--global` is added
- B) Every repository on the machine
- C) Only the current branch
- D) Only the current conflict

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 1 and the command introduction.

</details>

---

**Q12.** What does `git config pull.rebase false` change in a repository?

- A) A plain `git pull` is refused
- B) A plain `git pull` rebases
- C) A plain `git pull` merges, with no flag needed
- D) `git pull` only fetches

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to the Section 5 milestone |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````