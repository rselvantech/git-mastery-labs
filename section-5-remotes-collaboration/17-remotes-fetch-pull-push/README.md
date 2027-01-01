# Demo 17 — Remotes, Fetch, Pull & Push

## Overview

Section 4 built everything on a single local repository: every branch,
every merge and every conflict happened in one place. Section 5 starts
here. A **remote** is another repository, usually on a different machine,
that your repository knows how to talk to. Everything you already know
(commits, branches, reachability) applies unchanged. What is new is a
second copy of the same history and a small set of commands for keeping
the two copies in step on purpose.

> **Back to the object model:** a fetch or push sends objects as a pack; when fewer than 100 arrive, Git unpacks them into loose objects (`transfer.unpackLimit`, shown in Demo 03, Part 3).

**What this demo covers:**

- `git clone`: what it sets up (a remote entry, remote-tracking refs and
  a local branch that tracks one)
- `git remote -v` and `git remote show origin`: reading what your
  repository knows about the other copy
- `git branch -vv`, `-r` and `-a`: listing tracking and remote-tracking
  branches
- Remote-tracking branches (`origin/main`): your last-seen record of the
  remote's branch
- `git fetch` and `FETCH_HEAD`: downloading without touching your own
  branches
- `git pull`: fetch, then integrate (a fast-forward, a merge, or a
  refusal to guess)
- `git push` and the two rejection messages, `(fetch first)` and
  `(non-fast-forward)`, and what really separates them
- Why a shared remote is a bare repository

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`. The walkthrough in Part 3 is the
continuous lab.

> **Checkpoint note:** clone, remote-tracking refs, `fetch` and `pull` come
> first; `push` and its two rejections follow. One checkpoint is marked in
> Part 2.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 4 milestone passed | Confirms merge types, conflict resolution, rebase and cherry-pick/bisect are solid before a second copy of the history is added | You passed the Section 4 milestone's Cold Recall and Hands-On Practical |
| Demo 15 complete | The golden rule and the non-fast-forward rejection after a rebase | You can explain why a rebased, already-pushed branch is refused |
| Demo 10 complete | Reachability | You can explain what `git merge-base` computes |
| Demo 08 complete | `git commit --amend` and `git reset --hard` (used in Try it 6) | You can say what `--amend` does to the old commit |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 17 uses local folders as stand-ins for a real server:
> `src/remote-origin.git/` (a bare repository, the shape a real GitHub or
> GitLab remote has) and two working clones, `src/local-clone/` and
> `src/teammate-clone/`. The mechanics are the same as with a hosted
> remote; only the address differs. The Try it units build their own
> throwaway copies in `src/try-it/`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git clone` | Sets up a `remote` entry, remote-tracking refs under `refs/remotes/origin/`, and a local branch configured to track the matching remote one (Try it 1) |
| `git remote -v` / `git remote show origin` | Reads what a repository knows about a remote: URLs, tracked branches, and what a plain `pull` and `push` would do right now (Try it 2) |
| `git branch -vv`, `-r`, `-a` | Lists tracking relationships and the remote-tracking branches (Try it 1 and 2) |
| Remote-tracking branch (`origin/main`) | A local record of where `origin`'s `main` was the last time your repository fetched, pulled or pushed: not live, and a teammate's push does not move it |
| `git fetch` | Downloads new commits and moves remote-tracking refs; a plain `git fetch` does not change your own branches (Try it 3) |
| `FETCH_HEAD` | Where the most recent fetch's result is recorded (Try it 3) |
| `git pull` | Fetch plus integrate: a fast-forward when possible, a refusal to guess when the branches diverged, an abort when your uncommitted edits are in the way (Try it 4) |
| `git push` | Uploads commits and moves the remote's branch, as long as that move is a fast-forward (forcing a push is Demo 18) (Try it 5) |
| `(fetch first)` and `(non-fast-forward)` | Two rejection messages: the first means the remote's tip commit is not in your repository yet, the second means it is there but your branch does not contain it. Divergence causes both; an amend or rebase is only one way to get the second (Try it 5 and 6) |
| Bare and non-bare repositories | A shared remote has no working directory; pushing to the checked-out branch of a non-bare repository is refused (Try it 7) |

---

## Directory Structure

```
17-remotes-fetch-pull-push/
├── README.md                              # this file
├── 17-remotes-fetch-pull-push-anki.csv    # Anki flashcard deck
├── 17-remotes-fetch-pull-push-quiz.md     # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── remote-origin.git/                 # bare repo, stand-in for a server
    ├── local-clone/                       # your working clone
    ├── teammate-clone/                    # a second clone: the teammate
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/remote-origin.git/
src/local-clone/
src/teammate-clone/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 16.*

1. What does `git cherry-pick` reuse from Demo 15's rebase?
2. In `git bisect run <script>`, what does each exit code of the script
   mean?
3. What does `git bisect` assume about the history that Git does not
   check for you?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** The same replay mechanism: take a commit's changes and apply them
as a brand new commit with a new hash. Rebase does it for every commit
unique to a branch; cherry-pick does it for the one commit you name.

**2.** Exit code 0 means "good". Codes 1 to 127 mean "bad", except 125,
which means "cannot test this commit, skip it". A code above 127 aborts
the run.

**3.** That the history has one good region followed by one bad region:
the bug was introduced once and never fixed and reintroduced. Git does not
verify this.

</details>

---

## Part 1 — A Remote Is Just Another Repository

**Real life:** two people each keep their own copy of a shared recipe
binder, and a copy shop holds the master. Your copy never changes by
itself when someone else updates the master. You choose when to look, and
you choose when to bring changes into your own copy. Git works the same
way: Alice and Bob each hold a full copy of the history, and a third copy
sits on a server they both push to and fetch from.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHAT git clone SETS UP                                                  │
│                                                                          │
│  .git/config gains:                                                      │
│    [remote "origin"]                                                     │
│        url = <the remote's location>                                     │
│        fetch = +refs/heads/*:refs/remotes/origin/*                       │
│    [branch "main"]                                                       │
│        remote = origin                                                   │
│        merge = refs/heads/main                                           │
│                                                                          │
│  refs/remotes/origin/main is created: a LOCAL, READ-ONLY record of       │
│    where origin's main was at clone time (stored in packed-refs right    │
│    after a clone, not as a loose file)                                   │
│                                                                          │
│  Your local main branch is set to "track" origin/main. That is what      │
│    lets a plain `git push` or `git pull` know where to go.               │
└──────────────────────────────────────────────────────────────────────────┘
```

Three names refer to "the same branch" and are easy to mix up:

```
┌──────────────────────────────────────────────────────────────────────────┐
│  THREE NAMES FOR ONE BRANCH                                              │
│                                                                          │
│  main on the server      the real branch, owned by the server            │
│  origin/main (yours)     your record of the server's main as of the last │
│                          time you fetched, pulled or pushed; a           │
│                          teammate's push does not move it                │
│  main (yours)            your own branch; only you move it               │
└──────────────────────────────────────────────────────────────────────────┘
```

The rest of the demo follows from this. Every command below either reads
`origin/main`, refreshes it, or reconciles it with your own `main`.

---

## Part 2 — Command Introductions

### Command introduction — `git clone`

```
NAME
  git clone <url> [<directory>] — create a local copy of a repository,
                                   ready to work in

SYNTAX
  git clone <url>                clone into a directory named after the
                                   url's last path segment
  git clone <url> <directory>    clone into a directory you name

OPTIONS
  -q   quiet: hides the progress lines (the Try it units and the
       walkthrough use it where the output is not the point)
  Other flags, such as `--bare` and `--branch`, are in
  `git clone --help`; this demo creates its bare repository with
  `git init --bare` (Demo 02) instead.

WHY
  The starting point for working on an existing repository: one command
  gives a fully wired local copy instead of initializing a repository
  and connecting it by hand.

PRECONDITION
  # Requires: the url to be reachable (instant for a local folder).
  # Fails with "fatal: destination path '<dir>' already exists and is not
  #   an empty directory." if the target folder is in use.
  # Cloning an empty repository works but prints "warning: You appear to
  #   have cloned an empty repository."

SCENARIOS
  Real life: getting your own copy of the team's shared binder on the
  first day of a project.
  Starting work on an existing project for the first time. Making a
  second, independent working copy of a repository you already have.

WHAT IT DOES
  Downloads the full history, creates a working directory, and in one
  operation sets up a `remote "origin"` entry, remote-tracking refs under
  `refs/remotes/origin/`, and a tracking relationship for the checked-out
  branch (Try it 1 reads each one directly).
```

> **Progress lines:** on a terminal, `clone`, `fetch`, `pull` and `push`
> also print progress lines such as `remote: Counting objects` and
> `Unpacking objects`. The output shown in this demo leaves them out (`-q`
> hides them too).

Try it 1 starts from a server that already has one commit and clones it:

> **Try it 1 — what a clone sets up** · about 8 minutes
>
> `server.git` is a bare repository standing in for a server; you clone it
> into `mine`. The `<path>` in the output stands for the folder where your
> `try-it` lives (yours differs), and `<h1>` stands for a hash (yours
> differs): the same label means the same commit. A terminal also prints
> branch and tag names in parentheses after some hashes in `git log` output,
> for example `(HEAD -> main)`; the output here shows them only where the
> command has `--decorate`.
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C server.git log --oneline
> # <h1> Initial project structure
> ls
> # seed
> # server.git
> ```
>
> **Task 1 — clone the server**
>
> ```bash
> git clone server.git mine
> # Cloning into 'mine'...
> # done.
> cd mine && ident
> ```
>
> *Shows:* a new folder `mine` with the full history. A terminal may print
> extra progress lines before `done.`.
>
> **Task 2 — read the three things clone configured**
>
> ```bash
> git config remote.origin.url
> # <path>/server.git
> git config remote.origin.fetch
> # +refs/heads/*:refs/remotes/origin/*
> git config branch.main.remote
> # origin
> git config branch.main.merge
> # refs/heads/main
> ```
>
> *Shows:* the remote entry (where the server is, and which of its branches
> to copy into `refs/remotes/origin/`) and the tracking relationship of
> `main` (which remote, which branch).
>
> **Task 3 — find the remote-tracking ref**
>
> ```bash
> ls .git/refs/remotes/origin
> # HEAD
> cat .git/packed-refs
> # # pack-refs with: peeled fully-peeled sorted
> # <h1> refs/remotes/origin/main
> cat .git/refs/remotes/origin/HEAD
> # ref: refs/remotes/origin/main
> ```
>
> *Shows:* `origin/main` is not a loose file here: right after a clone it
> sits in `.git/packed-refs`. Only `origin/HEAD` (which says which branch is
> the server's default) is a loose file. `git rev-parse origin/main` works
> either way, so use it instead of looking for the file.
>
> **Task 4 — see the tracking relationship**
>
> ```bash
> git branch -vv
> # * main <h1> [origin/main] Initial project structure
> git rev-parse main origin/main
> # <h1>
> # <h1>
> ```
>
> *Shows:* the `[origin/main]` mark is the tracking relationship from Task 2.
> Right after a clone, `main` and `origin/main` are the same commit.
>
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   main → <h1>          (no copy of it on your side) │
│                                                                          │
│  git clone server.git mine                                               │
│                                                                          │
│  AFTER    server.git   main → <h1>                                       │
│           mine         main → <h1>     origin/main → <h1>                │
│                        main tracks origin/main (config: remote, merge)   │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** the clone did three separate things at once, and the
> `mine` folder now holds a full copy of the history. Nothing here moves
> again until a fetch or a push does.

---

### Command introduction — `git remote`

```
NAME
  git remote — list the remotes a repository knows about
  git remote show <name> — full detail on one remote's relationship to
                            the local repository

SYNTAX
  git remote                view remote names only
  git remote -v             view names with their fetch and push URLs
  git remote show origin    full detail: HEAD branch, tracked branches,
                              and what a plain `pull` and `push` would do
                              right now

OPTIONS
  -v            show each remote's fetch and push URLs next to its name
  show <name>   full detail on one remote, not just its name and URL

WHY
  `git branch -vv` (next introduction) gives one line per local branch.
  `git remote show origin` answers a related question: what does the
  repository know about the remote side, in full?

PRECONDITION
  # Read-only: changes nothing locally or on the remote.
  # `git remote show <name>` contacts the remote to read its current
  #   branches (instant for a local folder, a network round trip for a
  #   hosted one).

SCENARIOS
  Real life: looking at the label on a shared binder to confirm which
  office it belongs to before handing pages in.
  Checking whether a push is likely to succeed before attempting it.
  Confirming which remote a freshly cloned repository talks to.

WHAT IT DOES
  Contacts the remote to read its branches, then combines that with the
  local tracking configuration to state plainly what `git pull` and
  `git push` would each do if run now with no arguments. The last line
  reads "(up to date)" when a push would succeed and "(local out of date)"
  when the remote has commits you have not fetched.
```

> **Try it 2 — read what the repository knows about the remote** · about 8 minutes
>
> You work in `mine`, a clone of `server.git`; `teammate` is a second clone
> that plays another person. The `<path>` in the output stands for the folder
> where your `try-it` lives (yours differs), and `<h1>` stands for a hash
> (yours differ): the same label means the same commit. A terminal also
> prints branch and tag names in parentheses after some hashes in `git log`
> output, for example `(HEAD -> main)`; the output here shows them only where
> the command has `--decorate`.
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git mine && git clone -q server.git teammate
> ident mine && ident teammate && cd mine
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git log --oneline --all
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h1> Initial project structure
> ```
>
> **Task 1 — list the remotes**
>
> ```bash
> git remote
> # origin
> git remote -v
> # origin <path>/server.git (fetch)
> # origin <path>/server.git (push)
> ```
>
> *Shows:* one remote named `origin`, with one URL for fetching and one for
> pushing (a tab separates the name from the URL; they are usually the same).
>
> **Task 2 — read the full picture**
>
> ```bash
> git remote show origin
> # * remote origin
> #   Fetch URL: <path>/server.git
> #   Push  URL: <path>/server.git
> #   HEAD branch: main
> #   Remote branch:
> #     main tracked
> #   Local branch configured for 'git pull':
> #     main merges with remote main
> #   Local ref configured for 'git push':
> #     main pushes to main (up to date)
> ```
>
> *Shows:* the last line, "(up to date)": a push would succeed right now.
>
> **Task 3 — list the remote-tracking branches**
>
> ```bash
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/main
> git branch -a
> # * main
> #   remotes/origin/HEAD -> origin/main
> #   remotes/origin/main
> ```
>
> *Shows:* `-r` lists only remote-tracking branches and `-a` lists local and
> remote-tracking branches together. `origin/HEAD -> origin/main` says
> `main` is the server's default branch.
>
> **Task 4 — the teammate pushes; what does your side know?**
>
> ```bash
> echo "teammate work" >> ../teammate/app.js
> git -C ../teammate commit -q -am "Teammate commit"
> git -C ../teammate push -q
> git status -sb
> # ## main...origin/main
> git remote show origin | tail -n 2
> #   Local ref configured for 'git push':
> #     main pushes to main (local out of date)
> ```
>
> *Shows:* `git status` still sees nothing new: it compares your branch with
> your record `origin/main`, which has not been refreshed. `git remote show
> origin` contacts the server, so it already says "(local out of date)".
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

---

### Command introduction — `git branch -vv`, `-r` and `-a`

```
NAME
  git branch -vv — list local branches with their tracking relationship
  git branch -r  — list remote-tracking branches
  git branch -a  — list both

SYNTAX
  git branch -vv    one line per local branch: hash, [tracked branch],
                      subject
  git branch -r     remote-tracking branches only
  git branch -a     local and remote-tracking branches

OPTIONS
  -vv   "very verbose": adds the tracked branch in brackets, and how far
        ahead or behind it you are, for example `[origin/main: behind 1]`
  -r    remote-tracking branches only
  -a    all branches

WHY
  Demo 10 listed local branches. Once a remote exists, you need to see
  which local branch tracks which remote branch, and which remote-tracking
  branches your repository holds.

PRECONDITION
  # Read-only. The ahead and behind counts compare against the last
  #   fetch, not against the live remote.

SCENARIOS
  Real life: checking your notes to see which shared page each of your
  own pages is based on.
  Seeing whether you have unpushed commits, or are behind, before
  starting work.

WHAT IT DOES
  Reads local refs and the tracking settings in `.git/config`. It never
  contacts the remote.
```

Try it 1 and Try it 2 showed `-vv`, `-r` and `-a` in use; Try it 3 shows
the `[origin/main: behind 1]` form after a fetch.

---

### Command introduction — `git fetch`

```
NAME
  git fetch — download new commits and update remote-tracking refs,
              without touching any local branch

SYNTAX
  git fetch                 fetch from the configured remote (origin)
  git fetch origin          same, explicit
  git fetch origin main     fetch just one branch

OPTIONS
  origin <branch>   fetch only one branch instead of every tracked branch

WHY
  Sometimes you want to see what changed on the remote before deciding
  whether, or how, to bring it into your own work. Fetch is the "look,
  don't touch" half of what `pull` does in one step.

PRECONDITION
  # Requires: the remote to be reachable. A plain `git fetch` cannot
  #   conflict and does not change your working files, because it does not
  #   move local branches.

SCENARIOS
  Real life: phoning the office to ask "what's new on the master?" without
  changing anything in your own binder.
  Checking what a teammate pushed before deciding whether to bring it in.
  Reviewing incoming changes (`git log main..origin/main`) ahead of a
  deliberate merge, rather than integrating blind.

WHAT IT DOES
  Downloads the commits the remote has that you do not, moves the matching
  remote-tracking ref (`origin/main`) to the new tip, and records the
  result in `.git/FETCH_HEAD`. A plain `git fetch` leaves your own
  branches where they are.
```

> **Try it 3 — fetch changes the record, never your branch** · about 8 minutes
>
> `mine` is your clone; `teammate` has already pushed one commit to
> `server.git` that you do not have. The `<path>` in the output stands for the
> folder where your `try-it` lives (yours differs), and `<h1>`, `<h2>`, `<h3>`
> stand for hashes (yours differ): the same label means the same commit. A
> terminal also prints branch and tag names in parentheses after some hashes
> in `git log` output, for example `(HEAD -> main)`; the output here shows
> them only where the command has `--decorate`.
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git mine && git clone -q server.git teammate
> ident mine && ident teammate && cd mine
> echo "teammate work" >> ../teammate/app.js
> at 2024-01-10T10:01:00+0000 git -C ../teammate commit -q -am "Teammate commit"
> git -C ../teammate push -q
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git log --oneline --all
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h2> Teammate commit
> # <h1> Initial project structure
> ```
>
> **Task 1 — fetch**
>
> ```bash
> git fetch
> # From <path>/server
> #    <h1>..<h2>  main       -> origin/main
> ```
>
> *Shows:* the server's `main` moved from `<h1>` to `<h2>`, and your
> `origin/main` followed it. The output names the server without the
> `.git` ending.
>
> **Task 2 — compare your branch with your record of the server's**
>
> ```bash
> git log --oneline main
> # <h1> Initial project structure
> git log --oneline origin/main
> # <h2> Teammate commit
> # <h1> Initial project structure
> git branch -vv
> # * main <h1> [origin/main: behind 1] Initial project structure
> ```
>
> *Shows:* `main` did not move; `origin/main` did. `git branch -vv` now says
> you are behind by one commit.
>
> **Task 3 — read what the fetch recorded**
>
> ```bash
> cat .git/FETCH_HEAD
> # <h2> branch 'main' of <path>/server
> git log --oneline main..origin/main
> # <h2> Teammate commit
> ```
>
> *Shows:* `FETCH_HEAD` holds the fetched tip (a tab separates the hash from
> the rest). `main..origin/main` lists what you would receive: the commits
> on `origin/main` that `main` does not contain (the range form is from
> Demo 16).
>
> **Task 4 — fetch one branch by name**
>
> ```bash
> echo "more work" >> ../teammate/app.js
> git -C ../teammate commit -q -am "Second teammate commit"
> git -C ../teammate push -q
> git fetch origin main
> # From <path>/server
> #  * branch            main       -> FETCH_HEAD
> #    <h2>..<h3>  main       -> origin/main
> cat .git/FETCH_HEAD
> # <h3> branch 'main' of <path>/server
> ```
>
> *Shows:* the extra `* branch main -> FETCH_HEAD` line appears when you
> name a branch. Each fetch replaces `FETCH_HEAD`: it holds the latest
> fetch's result, not a history.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   main → <h2>          <h1> ◄── <h2>                │
│           mine         main → <h1>     origin/main → <h1>                │
│                                                                          │
│  git fetch                                                               │
│                                                                          │
│  AFTER    mine         main → <h1>     origin/main → <h2>                │
│                        FETCH_HEAD → <h2>; your own main did not move     │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `main` stayed where it was while `origin/main` moved.
> That split is the whole point of fetch: you can look at what arrived
> before deciding what to do with it.

---

### Command introduction — `git pull`

```
NAME
  git pull — fetch, then integrate

SYNTAX
  git pull                         fetch, then integrate the tracked branch
  git pull --no-rebase --no-edit   fetch, then merge, accepting the default
                                     merge message without opening an editor

OPTIONS
  --no-rebase   integrate by merging (Demo 13)
  --no-edit     keep the default merge message instead of opening your
                editor (the same flag Demo 13 used with `git merge`)
  --rebase      integrate by rebasing instead; covered in Demo 20

WHY
  Most of the time the goal is not just to look at what changed but to
  bring it into your own branch. `pull` does both steps in one command.

PRECONDITION
  # Needs the changes it would bring in not to overlap your uncommitted
  #   edits: fails with "error: Your local changes to the following files
  #   would be overwritten by merge:" and "Aborting" if they do. An
  #   uncommitted edit to a different file does not block a fast-forward.
  # When your branch and the remote's have both moved and you have not
  #   said how to combine them, it stops with "fatal: Need to specify how
  #   to reconcile divergent branches." and changes nothing.

SCENARIOS
  Real life: asking the office for what's new and copying it into your
  own binder in one go.
  Starting the day with `main` caught up to the remote.
  A branch that has not diverged, where a fetch followed by a merge
  would be extra steps.

WHAT IT DOES
  Runs a fetch, then integrates the updated remote-tracking branch into
  the current branch: a fast-forward when your branch has not moved, a
  merge when both have moved and you chose `--no-rebase`, and a refusal
  to guess when both have moved and you chose nothing. Conflicts, if the
  merge hits any, are resolved with Demo 14's mechanics.
```

> **Try it 4 — pull: fast-forward, a blocked pull, and divergence** · about 12 minutes
>
> `mine` is your clone; `teammate` is a second clone that already pushed one
> commit adding `team.js`. The `<path>` in the output stands for the folder
> where your `try-it` lives (yours differs), and `<h1>`, `<h2>` and so on
> stand for hashes (yours differ): the same label means the same commit. A
> terminal also prints branch and tag names in parentheses after some hashes
> in `git log` output, for example `(HEAD -> main)`; the output here shows
> them only where the command has `--decorate`.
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git mine && git clone -q server.git teammate
> ident mine && ident teammate && cd mine
> echo "team" > ../teammate/team.js && git -C ../teammate add team.js
> at 2024-01-10T10:01:00+0000 git -C ../teammate commit -q -m "Teammate commit"
> git -C ../teammate push -q
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git log --oneline --all
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h2> Teammate commit
> # <h1> Initial project structure
> ```
>
> **Task 1 — an unrelated edit does not stop a fast-forward**
>
> ```bash
> echo "my note" >> notes.txt
> git pull
> # From <path>/server
> #    <h1>..<h2>  main       -> origin/main
> # Updating <h1>..<h2>
> # Fast-forward
> #  team.js | 1 +
> #  1 file changed, 1 insertion(+)
> #  create mode 100644 team.js
> git status -s
> #  M notes.txt
> ```
>
> *Shows:* pull fetched and fast-forwarded in one command. Your uncommitted
> edit to `notes.txt` is still there, because the incoming change touches a
> different file.
>
> **Task 2 — an overlapping edit blocks the pull**
>
> ```bash
> echo "teammate note" >> ../teammate/notes.txt
> git -C ../teammate commit -q -am "Teammate edits notes"
> git -C ../teammate push -q
> git pull
> # From <path>/server
> #    <h2>..<h3>  main       -> origin/main
> # Updating <h2>..<h3>
> # error: Your local changes to the following files would be (wrapped)
> # overwritten by merge:
> # 	notes.txt
> # Please commit your changes or stash them before you merge.
> # Aborting
> git restore notes.txt
> git pull
> # Updating <h2>..<h3>
> # Fast-forward
> #  notes.txt | 1 +
> #  1 file changed, 1 insertion(+)
> ```
>
> *Shows:* the incoming commit changes `notes.txt`, which you had edited, so
> Git stops before changing anything. `git restore notes.txt` discards your
> edit (this task is destructive for that edit), and the second pull fast-
> forwards. The fetch had already happened, so the second pull prints no
> `From` lines. In some versions of the output the `Updating` line appears
> after the error.
>
> **Task 3 — both sides moved: pull refuses to guess**
>
> ```bash
> echo mine > mine.js && git add mine.js && git commit -q -m "My commit"
> echo "t3" > ../teammate/t3.js && git -C ../teammate add t3.js
> git -C ../teammate commit -q -m "Teammate t3 commit"
> git -C ../teammate push -q
> git fetch -q
> git status -sb
> # ## main...origin/main [ahead 1, behind 1]
> git pull 2>&1 | tail -n 1
> # fatal: Need to specify how to reconcile divergent branches.
> ```
>
> *Shows:* `ahead 1, behind 1` means the branches diverged. Plain `git pull`
> stops, changes nothing, and prints hints (not shown) that list the choices:
> `pull.rebase false` (merge), `pull.rebase true` (rebase) or `pull.ff only`.
>
> **Task 4 — choose merge**
>
> ```bash
> git pull --no-rebase --no-edit
> # Merge made by the 'ort' strategy.
> #  t3.js | 1 +
> #  1 file changed, 1 insertion(+)
> #  create mode 100644 t3.js
> git log --oneline --graph
> # *   <h7> Merge branch 'main' of <path>/server
> # |\
> # | * <h6> Teammate t3 commit
> # * | <h5> My commit
> # |/
> # * <h4> Teammate edits notes
> # * <h2> Teammate commit
> # * <h1> Initial project structure
> ```
>
> *Shows:* the pull merged `origin/main` into `main` and made a merge commit
> with two parents. The two side commits were made seconds apart, so their
> order in the graph can vary.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   main → <h6>      mine   main → <h5>  (both moved) │
│                                                                          │
│           <h4> ◄── <h5>  My commit      <h4> ◄── <h6>  Teammate t3 commit│
│                                                                          │
│  git pull --no-rebase --no-edit                                          │
│                                                                          │
│  AFTER    <h4> ◄── <h5> ◄── <h7>        main → <h7>   merge of <h5>, <h6>│
│                   └── <h6> ◄──┘         origin/main → <h6>               │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** Git never guesses how to combine two histories that
> both moved. A fast-forward is safe because nothing of yours moved; a
> merge, or a rebase (Demo 20), is your choice.

---

> **Checkpoint:** clone, remote-tracking refs, `fetch` and `pull` are
> covered. `push` and its two rejection messages remain, independent
> enough to stop here and resume without losing anything.

---

### Command introduction — `git push`

```
NAME
  git push — upload local commits to a remote, updating its branch

SYNTAX
  git push                        push the tracked branch to its remote
  git push origin main            same, explicit
  git push -u origin <branch>     push and set up tracking (first push of a
                                    new branch)

OPTIONS
  -u, --set-upstream   set up tracking while pushing, so plain `git push`
                       and `git pull` know where to go afterward
  --force and --force-with-lease are not covered here; they belong to
  Demo 18.

WHY
  The other direction of fetch and pull: your commits become visible to
  anyone else with access to the remote.

PRECONDITION
  # Requires: the remote's branch tip to be an ancestor of what you push
  #   (a fast-forward from the remote's side). Otherwise it is refused
  #   with "! [rejected] ... (fetch first)" or "(non-fast-forward)".
  # Refuses to update the checked-out branch of a non-bare repository
  #   ("remote: error: refusing to update checked out branch"); a shared
  #   remote is bare, which is why this does not arise in practice.

SCENARIOS
  Real life: handing your finished pages to the office so everyone else's
  binders can be updated.
  Sharing a finished piece of work with the team.
  Publishing a brand-new local branch for the first time.

WHAT IT DOES
  Uploads the commits the remote does not have, then moves the remote's
  branch to your tip, as long as that move is a fast-forward from the
  remote's side (a forced push, Demo 18, is the way around that, and it
  can remove a teammate's commit from the branch). If it
  is not, Git refuses rather than overwrite commits someone else pushed;
  which message you get depends on why (below).
```

> **Try it 5 — push, and the "(fetch first)" rejection** · about 10 minutes
>
> `mine` is your clone and `teammate` is a second clone, both up to date
> with `server.git`. The `<path>` in the output stands for the folder where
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git mine && git clone -q server.git teammate
> ident mine && ident teammate && cd mine
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git log --oneline --all
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h1> Initial project structure
> ```
>
> **Task 1 — a clean push**
>
> ```bash
> echo "my work" >> app.js
> git commit -q -am "My commit"
> git push
> # To <path>/server.git
> #    <h1>..<h2>  main -> main
> git status -sb
> # ## main...origin/main
> ```
>
> *Shows:* the server's `main` moved from `<h1>` to `<h2>`; the output names
> the server by the address stored at clone time. Your `origin/main` moved
> too, so `status` shows no ahead or behind.
>
> **Task 2 — the teammate pushes while you are not looking**
>
> ```bash
> git -C ../teammate pull -q
> echo "other" > ../teammate/other.js && git -C ../teammate add other.js
> git -C ../teammate commit -q -m "Teammate commit"
> git -C ../teammate push -q
> echo "more" >> app.js
> git commit -q -am "My second commit"
> git log --oneline --all
> # <h4> My second commit
> # <h2> My commit
> # <h1> Initial project structure
> ```
>
> *Shows:* your repository has no trace of the teammate's commit. The
> server's `main` now ends with it.
>
> **Task 3 — push and get "(fetch first)"**
>
> ```bash
> git push
> # To <path>/server.git
> #  ! [rejected]        main -> main (fetch first)
> # error: failed to push some refs to '<path>/server.git'
> # hint: Updates were rejected because the remote contains work that you do not
> # hint: have locally. This is usually caused by another repository pushing to
> # hint: the same ref. If you want to integrate the remote changes, use
> # hint: 'git pull' before pushing again.
> # hint: See the 'Note about fast-forwards' in 'git push --help' for details.
> ```
>
> *Shows:* the message says why: "the remote contains work that you do not
> have locally". Git checked whether your repository contains the commit the
> server's `main` points at, and it does not. Nothing was uploaded.
>
> **Task 4 — pull, then push**
>
> ```bash
> git pull --no-rebase --no-edit
> # From <path>/server
> #    <h2>..<h3>  main       -> origin/main
> # Merge made by the 'ort' strategy.
> #  other.js | 1 +
> #  1 file changed, 1 insertion(+)
> #  create mode 100644 other.js
> git push
> # To <path>/server.git
> #    <h3>..<h5>  main -> main
> ```
>
> *Shows:* the merge brings in the teammate's commit, so your `main` now
> contains the server's tip, and the push is a fast-forward for the server.
>
> **Task 5 — publish a new branch with `-u`**
>
> ```bash
> git switch -q -c feat
> echo "feat" > feat.js && git add feat.js && git commit -q -m "Add feat"
> git push -u origin feat
> # To <path>/server.git
> #  * [new branch]      feat -> feat
> # branch 'feat' set up to track 'origin/feat'.
> git branch -vv
> # * feat <h6> [origin/feat] Add feat
> #   main <h5> [origin/main] Merge branch 'main' of <path>/server
> ```
>
> *Shows:* the server did not have `feat`, so the push created it, and `-u`
> recorded the tracking relationship that Try it 1 read from `.git/config`.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   main → <h3>      <h1> ◄── <h2> ◄── <h3>           │
│           mine         main → <h4>      <h1> ◄── <h2> ◄── <h4>           │
│                                                                          │
│  git push                                                                │
│                                                                          │
│  AFTER    refused: (fetch first). The server tip <h3> is not in mine.    │
│           Nothing changed on either side.                                │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** the rejection protects the teammate's commit: if Git
> had moved the server's `main` to your tip, their commit would have been
> dropped from the branch. Pulling first makes your tip contain theirs.

---

### `(fetch first)` vs `(non-fast-forward)` — what each means

**Real life:** the office will only accept a new page if it comes with
every page it already has. "Fetch first" is the office saying "you have
not even seen the latest page we have". "Non-fast-forward" is "you have
seen it, but your binder does not include it".

| | `(fetch first)` | `(non-fast-forward)` |
|---|---|---|
| What Git checks | Is the commit the server's branch points at in your repository? | It is: does your branch tip contain it? |
| The answer | No, you have not fetched it | Yes, but your tip does not descend from it |
| Typical cause | A teammate pushed and you have not fetched | You fetched after the teammate pushed and then committed (divergence), or you rewrote a commit that was already pushed (amend, rebase) |
| Hint text | "the remote contains work that you do not have locally" | "the tip of your current branch is behind its remote counterpart" |
| First move | `git pull` (merge) or `git fetch`, then decide | Look at what differs (`git status -sb`, `git log`) before choosing; do not reach for `--force` |

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHICH MESSAGE?                                                          │
│                                                                          │
│  git push                                                                │
│     │                                                                    │
│     ├── server tip is an ancestor of your branch ──► accepted            │
│     │                                                                    │
│     ├── server tip is not in your repository ──────► (fetch first)       │
│     │                                                                    │
│     └── server tip is in your repository, but                            │
│         not an ancestor of your branch ────────────► (non-fast-forward)  │
└──────────────────────────────────────────────────────────────────────────┘
```

The same divergence can give either message. A teammate's push that you
have not fetched gives "(fetch first)"; once you fetch, the same push gives
"(non-fast-forward)", although nobody rewrote anything. Try it 6 shows
both causes of "(non-fast-forward)".

> **Try it 6 — "(non-fast-forward)": an amend, and plain divergence** · about 8 minutes
>
> `mine` has pushed a commit `Add title`; `teammate` is a second clone. The
> `<path>` in the output stands for the folder where your `try-it` lives
> (yours differs), and `<h1>`, `<h2>`, `<h3>` stand for hashes (yours differ):
> the same label means the same commit. A terminal also prints branch and
> tag names in parentheses after some hashes in `git log` output, for example
> `(HEAD -> main)`; the output here shows them only where the command has
> `--decorate`.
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git mine && git clone -q server.git teammate
> ident mine && ident teammate && cd mine
> echo "title" > title.txt && git add title.txt
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add title'
> git push -q
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h2>
> git log --oneline --all
> # <h2> Add title
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h2> Add title
> # <h1> Initial project structure
> ```
>
> **Task 1 — amend a commit that is already pushed, then push**
>
> ```bash
> git commit -q --amend -m "Add title v2"
> git push
> # To <path>/server.git
> #  ! [rejected]        main -> main (non-fast-forward)
> # error: failed to push some refs to '<path>/server.git'
> # hint: Updates were rejected because the tip of your current branch is behind
> # hint: its remote counterpart. If you want to integrate the remote changes,
> # hint: use 'git pull' before pushing again.
> # hint: See the 'Note about fast-forwards' in 'git push --help' for details.
> ```
>
> *Shows:* the server's tip, `Add title`, is a commit you have in your own
> repository, so this is not "(fetch first)". Your amended commit replaced it
> and no longer contains it.
>
> **Task 2 — see the fork**
>
> ```bash
> git log --oneline --all --graph --decorate
> # * <h3> (HEAD -> main) Add title v2
> # | * <h2> (origin/main, origin/HEAD) Add title
> # |/
> # * <h1> Initial project structure
> ```
>
> *Shows:* the amend made a new commit beside the old one. `origin/main`
> (and `origin/HEAD`, which names the server's default branch) still point at
> the old one.
>
> **Task 3 — undo the amend, then diverge without rewriting anything**
>
> ```bash
> git reset -q --hard origin/main
> git -C ../teammate pull -q
> echo "t" > ../teammate/t.js && git -C ../teammate add t.js
> git -C ../teammate commit -q -m "Teammate commit"
> git -C ../teammate push -q
> echo "m" > m.js && git add m.js && git commit -q -m "My commit"
> git fetch -q
> git push
> # To <path>/server.git
> #  ! [rejected]        main -> main (non-fast-forward)
> # error: failed to push some refs to '<path>/server.git'
> # hint: Updates were rejected because the tip of your current branch is behind
> # hint: its remote counterpart. If you want to integrate the remote changes,
> # hint: use 'git pull' before pushing again.
> # hint: See the 'Note about fast-forwards' in 'git push --help' for details.
> git status -sb
> # ## main...origin/main [ahead 1, behind 1]
> ```
>
> *Shows:* the same message, with no rewritten commit anywhere: you fetched
> the teammate's push, then made your own commit, so the branches diverged.
> Had you pushed before the `git fetch -q`, the message would have been
> "(fetch first)".
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   main → <h2>      <h1> ◄── <h2>                    │
│           mine         main → <h3>      <h1> ◄── <h3>  (amended)         │
│                                                                          │
│  git push                                                                │
│                                                                          │
│  AFTER    refused: (non-fast-forward). <h2> is in mine, but <h3> does not│
│           contain it. Nothing changed on either side.                    │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** a rewritten commit is one way to get "(non-fast-forward)",
> and plain divergence is another. Reading the message tells you whether
> your repository has the server's tip; `git log --all --graph` tells you
> what kind of fork you are looking at.

---

### Why a shared remote is a bare repository

A **bare** repository has no working directory: it holds only the contents
of `.git`. A normal (non-bare) repository keeps its working files and index
matched to its checked-out branch. If a push moved that branch's tip, the
files and index would no longer match what the branch says.

> **Try it 7 — push to a non-bare repository and to a bare one** · about 6 minutes
>
> `server.git` is bare; `plain` is a normal clone of it that plays a server
> by mistake; `client` is a clone of `plain`. The `<path>` in the output
> stands for the folder where your `try-it` lives (yours differs), and `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit. A terminal also prints branch and tag names in parentheses after
> some hashes in `git log` output, for example `(HEAD -> main)`; the output
> here shows them only where the command has `--decorate`.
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
> echo base > app.js && echo note > notes.txt && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git plain && git clone -q plain client
> ident plain && ident client && cd client
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git log --oneline --all
> # <h1> Initial project structure
> ```
>
> **Task 1 — push to the checked-out branch of a non-bare repository**
>
> ```bash
> echo "client work" >> app.js
> git commit -q -am "Client commit"
> git push 2>&1 | head -n 1
> # remote: error: refusing to update checked out branch: refs/heads/main
> git push 2>&1 | tail -n 3
> # To <path>/plain
> #  ! [remote rejected] main -> main (branch is currently checked out)
> # error: failed to push some refs to '<path>/plain'
> ```
>
> *Shows:* the other repository refused. The lines in between (not shown)
> explain that the push would leave its index and working files inconsistent
> with the branch.
>
> **Task 2 — push the same commit to a bare repository**
>
> ```bash
> git push ../server.git main
> # To ../server.git
> #    <h1>..<h2>  main -> main
> ```
>
> *Shows:* the same commit is accepted by `server.git`. Here `../server.git`
> is typed as the address instead of the name `origin`, and the output shows
> it as typed.
>
> **Task 3 — ask each repository whether it is bare**
>
> ```bash
> git -C ../server.git rev-parse --is-bare-repository
> # true
> git -C ../plain rev-parse --is-bare-repository
> # false
> ```
>
> *Shows:* the difference between the two. Demo 05 used `git rev-parse`;
> `--is-bare-repository` prints `true` or `false`.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

> **Observation:** this is why GitHub, GitLab and every shared server hold
> bare repositories: there is no checked-out branch to protect.

---

## Part 3 — Walkthrough: Clone, Fetch, Pull and Push with a Teammate

One continuous run in `src/`. A bare repository stands in for the server
and two clones stand in for you and a teammate. Each step's block holds
commands only; the **Expected:** line says what to look for.

### Step 1 — Create the server and two clones

The teammate starts the project: they clone the empty server, commit and
push. Then you clone the server.

```bash
cd ~/git-mastery-labs/17-remotes-fetch-pull-push/src
git init -q --bare -b main remote-origin.git
git clone -q remote-origin.git teammate-clone
cd teammate-clone
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A
git commit -q -m "Initial project structure"
git push -q -u origin main
cd ..
git clone -q remote-origin.git local-clone
cd local-clone
git config user.name "demoit"
git config user.email "demoit@lab.local"
```

**Expected:** the first clone prints `warning: You appear to have cloned an
empty repository.` (the server was empty at that moment); nothing else
prints. The second clone already contains the initial commit.

### Step 2 — Inspect what clone configured

```bash
git remote -v
git remote show origin
git branch -vv
cat .git/config
ls .git/refs/remotes/origin
cat .git/packed-refs
```

**Expected:** `origin` with the server's path for fetch and push; `main
pushes to main (up to date)` at the end of `remote show`; `[origin/main]`
in the `branch -vv` line; `[remote "origin"]` and `[branch "main"]`
sections in `.git/config` (with your name and email below them); only
`HEAD` in the `origin` folder; and `refs/remotes/origin/main` inside
`packed-refs`. (The teammate's clone would show something else: it started
from an empty server, and its `origin/main` was created by the push, so it
is a loose file.)

### Step 3 — The teammate pushes; fetch, do not pull

```bash
cd ../teammate-clone
echo "teammate work" >> app.js
git add -A
git commit -q -m "Teammate's commit"
git push -q
cd ../local-clone
git log --oneline main
git fetch
git log --oneline main
git log --oneline origin/main
cat .git/FETCH_HEAD
```

**Expected:** the first `git log` shows one commit. `git fetch` prints a
`From …/remote-origin` line and a `<h1>..<h2>  main -> origin/main` range.
The second `git log --oneline main` still shows one commit. `origin/main`
shows two, with the teammate's commit on top. `FETCH_HEAD` holds the new
tip.

### Step 4 — Pull to integrate it

```bash
git pull
git log --oneline main
```

**Expected:** `Fast-forward` with `app.js | 1 +` (the fetch was already
done, so there is no `From` line), and `main` now lists the teammate's
commit.

### Step 5 — Push your own work

```bash
echo "my work" >> app.js
git add -A
git commit -q -m "My commit"
git push
```

**Expected:** a range line such as `<h2>..<h3>  main -> main`, and nothing
else.

### Step 6 — Get "(fetch first)", then "(non-fast-forward)"

```bash
cd ../teammate-clone
git pull -q
echo "another change" > other.js
git add -A
git commit -q -m "Another teammate commit"
git push -q
cd ../local-clone
echo "your change" > mine.js
git add -A
git commit -q -m "Your commit, based on stale history"
git push
git fetch
git push
git status -sb
```

**Expected:** the first `git push` prints `! [rejected] main -> main (fetch
first)` and a hint that "the remote contains work that you do not have
locally". After `git fetch`, the second `git push` prints `(non-fast-forward)`
and a hint that "the tip of your current branch is behind its remote
counterpart": same divergence, but now the server's tip is in your
repository. `status -sb` prints `## main...origin/main [ahead 1, behind 1]`.

### Step 7 — Reconcile, then push

```bash
git pull
git pull --no-rebase --no-edit
git push
```

**Expected:** the first `git pull` stops with `fatal: Need to specify how to
reconcile divergent branches.` and changes nothing. The second makes a
merge commit (`Merge made by the 'ort' strategy.`), and the push is
accepted.

### Step 8 — Verify both clones agree

```bash
cd ../teammate-clone
git pull -q
git rev-parse HEAD
cd ../local-clone
git rev-parse HEAD
```

**Expected:** both print the same hash: the merge commit.

### Step 9 — Clean up

```bash
cd ..
rm -rf remote-origin.git local-clone teammate-clone
```

**Expected:** `src/` no longer holds the three folders (the Break-Fix
folder, if you made one, stays until you remove it).

---

## Part 4 — Decision Guide: Which Command Do You Need?

| Symptom or goal | Command | Why this one |
|---|---|---|
| See what is new on the server without changing anything of yours | `git fetch`, then `git log main..origin/main` | Moves only `origin/main` and `FETCH_HEAD` |
| Bring the server's new commits into your branch and nothing of yours moved | `git pull` | A fast-forward; nothing to decide |
| Both you and the server moved, and you want a merge | `git pull --no-rebase --no-edit` | Merges `origin/main` into your branch; Git will not choose for you |
| Check before pushing whether the server moved | `git remote show origin` | Its last line reads "(up to date)" or "(local out of date)" |
| Publish a new local branch | `git push -u origin <branch>` | Creates it on the server and records tracking |
| `(fetch first)` on push | `git pull` (or `git fetch`, then look) | Your repository does not have the server's tip yet |
| `(non-fast-forward)` on push | `git status -sb` and `git log --all --graph --decorate`, then decide | The server's tip is in your repository but your branch does not contain it; find out whether you diverged or rewrote a commit before choosing (force pushing and its risks are Demo 18) |
| `pull` aborts with "local changes would be overwritten" | Commit your edit, or `git restore <file>` | The incoming change touches a file you edited |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# START
# ─────────────────────────────────────────────────────
git clone <url> [<directory>]     # create a configured local copy
git init --bare -b main <name>.git   # create a bare repository (a server)

# ─────────────────────────────────────────────────────
# INSPECT
# ─────────────────────────────────────────────────────
git remote -v                     # list remotes and their URLs
git remote show origin            # tracking; what pull/push would do now
git branch -vv                    # local branches with tracking info
git branch -r                     # remote-tracking branches
git branch -a                     # local and remote-tracking branches
git status -sb                    # branch line with ahead/behind counts
cat .git/FETCH_HEAD               # the most recent fetch's result

# ─────────────────────────────────────────────────────
# SYNC
# ─────────────────────────────────────────────────────
git fetch                         # download; move remote-tracking refs only
git log main..origin/main         # what a pull would bring in
git pull                          # fetch + integrate (fast-forward)
git pull --no-rebase --no-edit    # fetch + merge, default message
git push                          # upload to the tracked remote branch
git push -u origin <branch>       # push and set up tracking
```

---

## What You Learned

- ✅ Read in `.git/config` and `git branch -vv` that `clone` sets up a
  remote entry, remote-tracking refs and a tracking relationship
- ✅ Kept three names apart: the server's `main`, your `origin/main` and
  your own `main`
- ✅ Watched `fetch` move `origin/main` and `FETCH_HEAD` while `main` stayed
  put
- ✅ Saw `pull` fast-forward, abort on an overlapping edit, and refuse to
  guess when both sides moved, then chose a merge
- ✅ Told `(fetch first)` from `(non-fast-forward)` by whether the server's
  tip is in your repository, and saw that both come from divergence
- ✅ Used `git remote show origin` as a check before pushing
- ✅ Saw why a shared remote is bare

---

## Key Takeaways

1. **`git clone` sets up three things at once: a remote entry, remote-tracking refs and a tracking relationship for the local branch.** Try it 1: `.git/config` gains `[remote "origin"]` and `[branch "main"]`, `refs/remotes/origin/main` sits in `packed-refs`, and `git branch -vv` shows `[origin/main]`. This is what lets a plain `git push` or `git pull` know where to go.

2. **A remote-tracking branch (`origin/main`) is a local record of the server's branch as of the last time you fetched, pulled or pushed. It is not live.** Try it 2: after the teammate pushed, `git status -sb` still showed no change on your side; a fetch moved it (Try it 3).

3. **`git remote show origin` tells you in advance whether a push would succeed.** Try it 2: its last line changed from "(up to date)" to "(local out of date)" after the teammate's push, before any fetch.

4. **A plain `git fetch` moves remote-tracking refs and `FETCH_HEAD` and leaves your branches where they are.** Try it 3: `main` stayed on the old commit, `origin/main` moved, and `git branch -vv` showed `[origin/main: behind 1]`.

5. **`git pull` is a fetch plus an integration, and it will not guess.** Try it 4: with nothing of yours moved it fast-forwarded (even with an unrelated uncommitted edit); an overlapping uncommitted edit made it stop with `Aborting`; with both sides moved it stopped with `fatal: Need to specify how to reconcile divergent branches.` until `--no-rebase` chose a merge.

6. **A push is accepted when it is a fast-forward for the server (a forced push is Demo 18). Otherwise Git picks one of two messages by checking whether the server's tip is in your repository.** Try it 5 and 6: `(fetch first)` when the tip is missing from your repository, `(non-fast-forward)` when it is there but your branch does not contain it. This follows Git's own push check.

7. **`(non-fast-forward)` does not mean someone rewrote history.** Try it 6: an amended, already-pushed commit gives it, and so does plain divergence after a fetch, with nothing rewritten. Look at `git status -sb` and `git log --all --graph` before choosing a fix.

8. **A shared remote is bare because a push to a checked-out branch is refused.** Try it 7: a normal repository answered `refusing to update checked out branch`; the bare `server.git` accepted the same commit.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git clone <url> [<directory>]` | Creates a configured local copy of a repository |
| `git init --bare -b main <name>.git` | Creates a bare repository, the shape of a shared remote (Demo 02) |
| `git remote` | Lists remote names |
| `git remote -v` | Lists remotes with their fetch and push URLs |
| `git remote show origin` | Full detail: tracking, and what a `pull` or `push` would do right now |
| `git branch -vv` | Local branches with their tracking branch and ahead/behind counts |
| `git branch -r` | Remote-tracking branches only |
| `git branch -a` | Local and remote-tracking branches |
| `git status -sb` | Short status with the branch line (ahead and behind counts) |
| `cat .git/FETCH_HEAD` | Shows the most recent fetch's result |
| `git fetch` | Downloads and moves remote-tracking refs only |
| `git fetch origin main` | Fetches one branch |
| `git log main..origin/main` | Lists the commits a pull would bring in |
| `git pull` | Fetch plus integration; a fast-forward when possible |
| `git pull --no-rebase --no-edit` | Fetch plus a merge with the default message |
| `git push` | Uploads commits to the tracked remote branch |
| `git push -u origin <branch>` | Pushes and sets up tracking, for a new branch |
| `git push <url> <branch>` | Pushes to an address instead of a remote name |
| `git rev-parse --is-bare-repository` | Prints `true` or `false` |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git push` fails with "refusing to update checked out branch" | The remote is a normal (non-bare) repository and you pushed to its checked-out branch | Use a bare repository for anything acting as a shared remote; hosted remotes already are |
| `git push` rejected with "(fetch first)" | The remote has a commit your repository does not contain yet; usually a teammate pushed | `git pull` (or `git fetch` and look), then push again |
| `git push` rejected with "(non-fast-forward)" | The server's tip is in your repository but your branch does not contain it: you diverged after a fetch, or you rewrote a commit that was already pushed | `git status -sb` and `git log --all --graph --decorate` to see which; integrate with `git pull --no-rebase --no-edit` if you diverged; do not force push without understanding why (Demo 18 shows what a force removes) |
| `git pull` stops with "Need to specify how to reconcile divergent branches" | Your branch and the remote's both have commits the other lacks, and no merge-or-rebase choice is set | `git pull --no-rebase --no-edit` to merge (`--rebase` is Demo 20) |
| `git pull` stops with "Your local changes to the following files would be overwritten by merge" | An uncommitted edit touches a file the incoming commits change | Commit the edit, or discard it with `git restore <file>`, then pull again |
| `origin/main` seems out of date | Remote-tracking branches move when you fetch, pull or push; a teammate's push does not move yours | `git fetch` |
| `refs/remotes/origin/main` is not a file | It is in `.git/packed-refs` after a clone | `git rev-parse origin/main`, or read `packed-refs` |
| Unsure whether a push would be accepted | `git branch -vv` only compares with your last fetch | `git remote show origin`: its last line says "(up to date)" or "(local out of date)" |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/17-remotes-fetch-pull-push/src/break-fix
cd ~/git-mastery-labs/17-remotes-fetch-pull-push/src/break-fix
git init -q --bare -b main remote.git
git clone -q remote.git local-clone
cd local-clone
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A
git commit -q -m "base commit"
git push -q -u origin main
cd ..
git clone -q remote.git teammate-clone
git -C teammate-clone config user.name "demoit"
git -C teammate-clone config user.email "demoit@lab.local"
cd local-clone
```

Cloning the empty `remote.git` prints a warning; that is expected. Now run
each broken command, diagnose the error or unexpected output from the
output alone, and fix it. No looking anything up.

```bash
# Command 1 — push to a normal repository acting as a server
cd ..
git clone -q local-clone plain-remote
git clone -q plain-remote plain-client
cd plain-client
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "change" >> app.js
git add -A
git commit -q -m "change"
git push

# Command 2 — expect git status to show what the teammate pushed
cd ../teammate-clone
echo "teammate work" >> app.js
git add -A
git commit -q -m "teammate work"
git push -q
cd ../local-clone
git status

# Command 3 — trust origin/main as the server's current state
git log --oneline origin/main

# Command 4 — push after the teammate moved, then pull to fix it
echo "my work" > mine.js
git add -A
git commit -q -m "my work"
git push
git pull
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — pushing to a normal repository's checked-out branch**

Git refuses. The first line of the output is:
```
remote: error: refusing to update checked out branch: refs/heads/main
```
and the last three lines are:
```
To <path>/plain-remote
 ! [remote rejected] main -> main (branch is currently checked out)
error: failed to push some refs to '<path>/plain-remote'
```
Not a bug: Git protects a normal repository whose working files and index
match its checked-out branch (Try it 7).

Fix: use a bare repository for anything that acts as a shared remote, as
`remote.git` does. Nothing in `plain-client` needs undoing; its commit is
still local.

---

**Error 2 — assuming `git status` shows the teammate's push**

`git status` prints `Your branch is up to date with 'origin/main'.` It
compares your branch with `origin/main`, your record as of the last
fetch, pull or push. It cannot know about a push you have not fetched.

Fix: `git fetch`, then `git status` again: it now says `Your branch is
behind 'origin/main' by 1 commit, and can be fast-forwarded.` (or run `git
remote show origin`, which contacts the server and says "(local out of
date)").

---

**Error 3 — treating `origin/main` as the server's current state**

`git log --oneline origin/main` prints only `<h1> base commit`, although
the server also has the teammate's commit. The command reads your last
record, not the server.

Fix: `git fetch`, then read `origin/main` again. (If you run it now,
Command 4's push is rejected as `(non-fast-forward)` instead of `(fetch
first)`: the same divergence, but the server's tip is then in your
repository.)

---

**Error 4 — pushing after the teammate moved, then pulling**

The push is rejected with `(fetch first)` if you have not fetched since
the teammate pushed, as in this sequence:
```
 ! [rejected]        main -> main (fetch first)
```
(After a `git fetch` it reads `(non-fast-forward)` instead.) Then `git
pull` stops:
```
fatal: Need to specify how to reconcile divergent branches.
```
Nothing is wrong with your commit. The server has a commit you lack, and
you have one it lacks, so Git will not choose between a merge and a rebase.

Fix: `git pull --no-rebase --no-edit` to merge, then `git push`. Do not
reach for `--force`: it would overwrite the teammate's commit on the
server (Demo 18 replays this, and shows `--force-with-lease`, which is
safer but not safe after a fetch).

</details>

---

## Interview Prep

**Q1. A junior developer asks "what's the difference between `origin/main` and `main`?" How would you explain it precisely?**
`main` is your own branch. It moves when you commit, merge or pull. `origin/main` is a remote-tracking branch: your repository's record of where the server's `main` was the last time you fetched, pulled or pushed. It does not update itself. If a teammate pushes and you have not fetched, `origin/main` on your machine still shows the old state even though the server has moved on (Try it 2). That is why `git fetch` exists as its own step: it refreshes the record without touching your branch.

**Q2. Why does `git push` sometimes fail with "(fetch first)" and sometimes with "(non-fast-forward)"?**
Git checks the commit the server's branch points at. If your repository does not contain that commit, you get "(fetch first)": you have not fetched it yet, and `git pull` is the usual next step. If your repository does contain it but your branch tip does not descend from it, you get "(non-fast-forward)". Divergence produces both: a push you have not fetched gives the first message, and after you fetch, the same push gives the second (Try it 6). A rewritten commit that was already pushed (an amend or a rebase, Demo 08 and Demo 15) also gives the second. So the message tells you what your repository has, not whether anyone rewrote history; `git log --all --graph` tells you that.

**Q3. Why is a real GitHub or GitLab remote a bare repository, and what happens if it is not?**
A bare repository has no working directory, only the contents of `.git`. A normal repository keeps its files and index matched to its checked-out branch. If a push moved that branch's tip, the files and index would no longer match the branch, so Git refuses by default with `refusing to update checked out branch` (Try it 7). A bare repository has no working files to fall out of step, which is why shared servers use them.

**Q4. Someone says "I don't need `git fetch`, I always use `git pull`." What do they give up?**
The chance to look first. `pull` fetches and then integrates at once, so a divergence, an overlapping edit or an unexpected batch of commits stops or changes your branch before you have seen what arrived (Try it 4). a plain `fetch` moves `origin/main` and not your branch, so you can read `git log main..origin/main` and then choose a fast-forward, a merge or a rebase. For routine work where nothing of yours moved, `pull` is fine.

**Q5. A teammate asks whether their push will succeed before they try it. What do you tell them to run?**
`git remote show origin` and read its last line (Try it 2). "(up to date)" means a push would be a fast-forward for the server; "(local out of date)" means the server has commits they have not fetched, so the push would be rejected with "(fetch first)". The command contacts the server, so it is current even when their last fetch is old, and it changes nothing.

---

## What's Next

**Next: Demo 18 — Pushing & Remote Branch Management.**
Demo 18 covers forcing a push: what a plain `--force` removes from the
server, what `--force-with-lease` and `--force-if-includes` refuse, and how
to recover. It also covers asking the server for its branches
(`git ls-remote`), deleting a remote branch, and pruning stale
remote-tracking branches.

---

## References

| Topic | Resource |
|---|---|
| git-clone documentation | https://git-scm.com/docs/git-clone |
| git-fetch documentation | https://git-scm.com/docs/git-fetch |
| git-pull documentation | https://git-scm.com/docs/git-pull |
| git-push documentation | https://git-scm.com/docs/git-push |
| git-remote documentation | https://git-scm.com/docs/git-remote |
| Pro Git — Working with Remotes | https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes |

---

## Appendix — Anki Cards

**17-remotes-fetch-pull-push-anki.csv:**

```
#deck:git-mastery-labs::Section 5 - Remotes & Collaboration::17-remotes-fetch-pull-push
#separator:Comma
#columns:Front,Back,Tags
"What three things does git clone set up?","A remote entry (url and fetch refspec in .git/config), remote-tracking refs under refs/remotes/origin/ (stored in packed-refs right after a clone), and a tracking relationship for the local branch (branch.main.remote and branch.main.merge). This lets a bare git push or git pull know where to go.","demo17 clone config tracking-setup"
"Where does refs/remotes/origin/main live right after a clone?","In .git/packed-refs, not as a loose file; only refs/remotes/origin/HEAD is loose. Use git rev-parse origin/main instead of looking for the file.","demo17 clone packed-refs remote-tracking"
"What does git remote show origin tell you that git branch -vv does not?","It contacts the server and reports its branches and what a pull and a push would each do now. Its last line reads '(up to date)' or '(local out of date)', so it works as a check before pushing. git branch -vv only compares with your last fetch.","demo17 remote-show-origin pre-flight-check"
"Is origin/main kept up to date with the server's main automatically?","No. It is your record as of the last time you fetched, pulled or pushed. After a teammate pushes, git status still shows nothing new until you fetch.","demo17 remote-tracking-branch stale fetch-required"
"Does a plain git fetch change your local branches?","No. It moves remote-tracking refs and writes .git/FETCH_HEAD. Your main stays put and git branch -vv shows [origin/main: behind 1].","demo17 fetch no-local-change fetch-head"
"What does git pull do, and when does it stop?","It fetches, then integrates: a fast-forward if your branch has not moved. It aborts with 'Your local changes ... would be overwritten by merge' when an uncommitted edit overlaps the incoming change, and stops with 'Need to specify how to reconcile divergent branches' when both sides moved and no merge-or-rebase choice is set.","demo17 pull fetch-plus-integrate divergent"
"git pull says 'Need to specify how to reconcile divergent branches'. What now?","Choose how to combine: git pull --no-rebase --no-edit merges (a rebase is Demo 20). Git had fetched but left your branch alone. Do not force push to get around it.","demo17 pull divergent-branches no-rebase break-fix"
"Why is a shared remote a bare repository?","A bare repository has no working directory. Pushing to the checked-out branch of a normal repository is refused ('refusing to update checked out branch') because its files and index would no longer match the branch.","demo17 bare-repository checked-out-branch refusal"
"What decides whether a rejected push says '(fetch first)' or '(non-fast-forward)'?","Whether the server's tip commit is in your repository. If not, '(fetch first)'. If it is, but your branch does not contain it, '(non-fast-forward)'.","demo17 push-rejection fetch-first non-fast-forward difference"
"Does '(non-fast-forward)' mean someone rewrote history?","No. An amended or rebased commit that was already pushed gives it, but so does plain divergence after a fetch. Check git status -sb and git log --all --graph to see which.","demo17 push-rejection non-fast-forward divergence amend"
"Does git status show a commit a teammate just pushed?","No. It compares your branch with origin/main, your last-fetched record, so it says 'up to date' until you fetch. git remote show origin contacts the server and says '(local out of date)'.","demo17 status no-remote-awareness fetch-required break-fix"
"After a rejected push, git pull stops with a fatal message. What is the cause and the fix?","The server has a commit you lack and you have one it lacks, and no merge-or-rebase choice is set. Run git pull --no-rebase --no-edit, then git push. Forcing would overwrite the teammate's commit.","demo17 break-fix fetch-first pull-divergent force-push-caution"
"What does git push -u origin feat do?","It pushes the new branch and records that feat tracks origin/feat, so a plain git push and git pull work afterward. git branch -vv then shows [origin/feat].","demo17 push set-upstream new-branch"
"Break-Fix: git log --oneline origin/main shows fewer commits than the server has. Why?","origin/main is the record as of your last fetch, pull or push, not the server's current state. Fetch first, or run git remote show origin.","demo17 break-fix stale origin-main fetch"
```

---

## Appendix — Quiz

**17-remotes-fetch-pull-push-quiz.md:**

````markdown
# Quiz — Demo 17: Remotes, Fetch, Pull & Push

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 18.

---

**Q1.** What three things does `git clone` set up?

- A) A remote entry, remote-tracking refs, and a tracking relationship for the local branch
- B) A new commit, a new branch, and a new tag
- C) Only a copy of the working files
- D) A `.gitignore` file and nothing else

<details>
<summary>Answer</summary>

**A** — Try it 1 read each one in `.git/config`, `packed-refs` and
`git branch -vv`.

</details>

---

**Q2.** What does the last line of `git remote show origin` tell you that
`git remote -v` does not?

- A) Nothing: they show the same information
- B) The remote's IP address
- C) The total number of commits
- D) Whether a push would be accepted right now: "(up to date)" or "(local out of date)"

<details>
<summary>Answer</summary>

**D** — it contacts the server, so it changed to "(local out of date)"
after the teammate's push, before any fetch (Try it 2).

</details>

---

**Q3.** Is `origin/main` kept up to date with the server automatically?

- A) Yes, in real time
- B) No: it moves when you fetch, pull or push; a teammate's push does not move it
- C) Only once a day
- D) Only if a webhook is configured

<details>
<summary>Answer</summary>

**B** — it is your record as of your last fetch, pull or push; `git status`
showed nothing new after the teammate's push until a fetch ran (Try it 2).

</details>

---

**Q4.** Does a plain `git fetch` change your local branch?

- A) Yes, it fast-forwards automatically
- B) Only if there are no conflicts
- C) No: only remote-tracking refs and `FETCH_HEAD` change
- D) It deletes the local branch

<details>
<summary>Answer</summary>

**C** — `main` stayed on the old commit while `origin/main` moved (Try it 3).

</details>

---

**Q5.** Your branch and `origin/main` have each moved since your last
fetch, and you run a plain `git pull` with no pull settings. What happens?

- A) It stops with "Need to specify how to reconcile divergent branches" and changes nothing
- B) It rebases silently
- C) It merges silently
- D) It force-overwrites your branch

<details>
<summary>Answer</summary>

**A** — Git will not choose between merge and rebase for you; `git pull
--no-rebase --no-edit` chose a merge (Try it 4).

</details>

---

**Q6.** You have an uncommitted edit to `notes.txt`, and the commit you are
pulling also changes `notes.txt`. What does `git pull` do?

- A) Merges the two changes automatically
- B) Aborts with "Your local changes ... would be overwritten by merge" and changes nothing
- C) Deletes your edit
- D) Stashes your edit for you

<details>
<summary>Answer</summary>

**B** — commit the edit or `git restore` it first (Try it 4, Task 2). An
edit to a different file does not block a fast-forward (Task 1).

</details>

---

**Q7.** What decides whether a rejected push says `(fetch first)` or
`(non-fast-forward)`?

- A) Whether the branch is `main`
- B) How many commits you are pushing
- C) Whether the remote is bare
- D) Whether the server's tip commit is in your repository

<details>
<summary>Answer</summary>

**D** — absent gives "(fetch first)"; present but not contained in your
branch gives "(non-fast-forward)" (Try it 5 and 6).

</details>

---

**Q8.** A push is rejected with `(non-fast-forward)`. What can you conclude?

- A) Someone rewrote shared history
- B) The server is down
- C) Your branch does not contain the server's tip, which your repository has: you diverged, or you rewrote a commit that was already pushed
- D) You must force push

<details>
<summary>Answer</summary>

**C** — plain divergence after a fetch gives it too, with nothing rewritten
(Try it 6, Task 3); `git status -sb` and `git log --all --graph` show which.

</details>

---

**Q9.** Why is a shared GitHub or GitLab remote a bare repository?

- A) A bare repository has no working directory, so pushing to a checked-out branch cannot leave files out of step with it
- B) Bare repositories clone faster
- C) Bare repositories do not support branches
- D) It is a convention with no technical reason

<details>
<summary>Answer</summary>

**A** — a normal repository refused the push with `refusing to update
checked out branch`; `server.git` accepted the same commit (Try it 7).

</details>

---

**Q10.** After a teammate pushes, `git status` on your machine says "Your
branch is up to date with 'origin/main'." Why?

- A) The teammate's push failed
- B) You are on the wrong branch
- C) Git status only reads the remote on Mondays
- D) `git status` compares with `origin/main`, your last-fetched record, which has not been refreshed

<details>
<summary>Answer</summary>

**D** — fetch first, then `git status` reports behind 1 (Try it 2, Try it
3, Break-Fix Error 2).

</details>

---

**Q11.** In Break-Fix Command 4 the push was rejected and `git pull` then
stopped with a fatal message. What is the right fix?

- A) `git push --force`
- B) Delete the local branch and clone again
- C) `git pull --no-rebase --no-edit`, then `git push`
- D) Wait and run `git pull` again

<details>
<summary>Answer</summary>

**C** — the branches diverged and Git needs you to choose; forcing would
overwrite the teammate's commit.

</details>

---

**Q12.** What does `git push -u origin feat` do that `git push origin feat`
does not?

- A) It pushes faster
- B) It also records that `feat` tracks `origin/feat`, so plain `git push` and `git pull` work
- C) It force pushes
- D) It deletes `feat` locally

<details>
<summary>Answer</summary>

**B** — `git branch -vv` then shows `[origin/feat]` (Try it 5, Task 5).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 18 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
````