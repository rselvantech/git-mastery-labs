# Demo 18 — Pushing & Remote Branch Management

## Overview

Demo 17 covered the everyday push rejections and how to resolve them by
pulling. This demo covers the harder case: overwriting a remote branch's
history on purpose, and the flags that make that survivable. Its
centerpiece is a reproduced two-developer accident. Developer A amends a
commit they already pushed, while Developer B has pushed a new commit on
top of it. Plain `git push --force` then removes Developer B's commit from
the server's branch, with no error and no warning. `--force-with-lease`
refuses the same push, until a fetch quietly changes what it compares
against; `--force-if-includes` closes that gap.

The second half is remote branch housekeeping: asking the server what it
has, deleting a branch there, and cleaning up the remote-tracking branches
that other clones keep after the branch is gone.

**What this demo covers:**

- `git push --force`: what it overwrites, and what that does to a
  teammate's commit
- `git push --force-with-lease`: the `(stale info)` refusal, and the case
  where a fetch makes it succeed anyway
- `git push --force-with-lease --force-if-includes`: refusing a push over
  commits you fetched but never integrated
- `git ls-remote --heads origin`: asking the server directly
- `git push origin --delete <branch>`: deleting a remote branch
- `git fetch --prune` and `git remote prune origin`: removing stale
  remote-tracking branches

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`. The walkthrough in Part 3 is the
continuous lab.

> **Checkpoint:** not needed this demo. The scope is narrower than Demo
> 17, with one throughline: forcing safely.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 17 complete | Remote-tracking branches, fetch versus pull, the two push rejections, bare repositories | You can explain why `origin/main` can be out of date, and what "(fetch first)" means |
| Demo 15 complete | The golden rule: why rewriting shared history is dangerous | You can explain why a rebased, already-pushed branch is refused |
| Demo 08 complete | `git commit --amend` (used in every Try it here) | You can say what `--amend` does to the old commit |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 18 uses local folders as stand-ins for a real server:
> `src/remote.git/` (a bare repository) and two working clones, `src/dev-a/`
> and `src/dev-b/`, for two developers. A hosted server can also reject
> force pushes with its own settings (branch protection, Demo 19's
> territory, unchecked); the local bare repository used here has no such
> rule.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git push --force` | Overwrites the remote branch with no comparison at all: a teammate's commit on that branch stops being reachable from it, and the push prints no warning (Try it 1) |
| `git push --force-with-lease` | The same overwrite, refused with `(stale info)` when the remote branch is not where your `origin/<branch>` says it is; but a fetch updates `origin/<branch>`, and then the lease passes (Try it 2) |
| `--force-if-includes` | Used with `--force-with-lease`: also refuses when the remote-tracking branch has commits you have not integrated, with `(remote ref updated since checkout)` (Try it 2) |
| `git ls-remote --heads origin` | Asks the server for its branches directly, instead of reading your last-fetched record (Try it 3) |
| `git push origin --delete <branch>` | Deletes a branch on the server; an absent branch and the server's current branch are refused with clear errors (Try it 3) |
| Stale remote-tracking branches | Another clone's `origin/<branch>` stays after the branch is deleted on the server, and a plain `git fetch` leaves it (Try it 4) |
| `git fetch --prune`, `git remote prune origin` | Remove remote-tracking branches whose branch is gone from the server (Try it 4) |

---

## Directory Structure

```
18-pushing-remote-branch-mgmt/
├── README.md                              # this file
├── 18-pushing-remote-branch-mgmt-anki.csv # Anki flashcard deck
├── 18-pushing-remote-branch-mgmt-quiz.md  # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── remote.git/                        # bare repo, stand-in for a server
    ├── dev-a/                             # the first developer's clone
    ├── dev-b/                             # the second developer's clone
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/remote.git/
src/dev-a/
src/dev-b/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 17.*

1. What three things does `git clone` set up?
2. Does a plain `git fetch` change your local branch?
3. What decides whether a rejected push says "(fetch first)" or
   "(non-fast-forward)"?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** A remote entry (URL and fetch refspec), remote-tracking refs under
`refs/remotes/origin/`, and a tracking relationship for the local branch
(`branch.main.remote` and `branch.main.merge`).

**2.** No. A plain `git fetch` moves the remote-tracking refs and writes
`FETCH_HEAD`, and leaves your branches where they are.

**3.** Whether the server's tip commit is in your repository. If it is
not, "(fetch first)". If it is, but your branch does not contain it,
"(non-fast-forward)". Divergence gives both; an amend or rebase of a
pushed commit gives the second.

</details>

---

## Part 1 — What a Force Push Risks

**Real life:** two people edit a shared recipe binder through a copy shop.
The shop accepts a new page only when it comes with every page it already
holds. A forced push is telling the shop "throw away what you have and use
mine". If your colleague handed in a page an hour ago, the shop throws it
away without asking.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  THE ACCIDENT THIS DEMO REPRODUCES                                       │
│                                                                          │
│  1. Developer A pushed a commit with a typo in its message.              │
│  2. Developer B pulled it and pushed a new commit on top of it.          │
│  3. Developer A, not knowing, amends the typo and pushes.                │
│  4. Normal push: refused, "(fetch first)" (Demo 17).                     │
│  5. --force-with-lease: refused, "(stale info)".                         │
│  6. Plain --force: accepted. B's commit is no longer reachable from      │
│     the server's main. No error, no warning.                             │
└──────────────────────────────────────────────────────────────────────────┘
```

The amend is why the force is needed at all: the amended commit is a new
commit beside the old one (Demo 08), so the server's branch cannot
fast-forward to it (Demo 17, Try it 6).

---

## Part 2 — Command Introductions

### Command introduction — `git push --force`

```
NAME
  git push --force — overwrite the remote branch without comparing it to
                     anything

SYNTAX
  git push --force
  git push -f              short form, same behavior

OPTIONS
  -f   short form of --force

WHY
  A remote branch sometimes has to be replaced: after a deliberate
  rewrite (an amend or a rebase) of a branch nobody else has built on.
  `--force` does that and asks no questions.

PRECONDITION
  # No safety check of any kind. That is the whole risk.

SCENARIOS
  Real life: telling the copy shop to throw away its binder and use yours.
  A solo, deliberate rewrite of a branch you have confirmed nobody else
  has fetched or pushed to.

WHAT IT DOES
  Moves the remote branch to your branch's tip whatever the remote branch
  currently points at. Commits on the remote branch that your branch does
  not contain stop being reachable from that branch the moment the push
  is accepted.
```

> **Try it 1 — a plain force removes a teammate's commit** · about 10 minutes
>
> `dev-a` and `dev-b` are two developers' clones of `server.git`. `dev-b` has
> pushed a commit that `dev-a` does not have. The `<path>` in the output
> stands for the folder where your `try-it` lives (yours differs), and `<h1>`,
> `<h2>` and so on stand for hashes (yours differ): the same label means the
> same commit. A terminal also prints branch and tag names in parentheses
> after some hashes in `git log` output, for example `(HEAD -> main)`; the
> output here shows them only where the command has `--decorate`.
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
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> echo title > title.txt && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add titel'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b && cd dev-b
> echo team > team.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Teammate commit'
> git push -q && cd ../dev-a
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
> # <h2> Add titel
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h3> Teammate commit
> # <h2> Add titel
> # <h1> Initial project structure
> ```
>
> **Task 1 — amend the typo and push normally**
>
> ```bash
> git commit -q --amend -m "Add title"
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
> *Shows:* the everyday rejection from Demo 17. This is where the push
> should stop: the server has a commit you do not have.
>
> **Task 2 — force it**
>
> ```bash
> git push --force
> # To <path>/server.git
> #  + <h3>...<h4> main -> main (forced update)
> ```
>
> *Shows:* accepted. The `+` and `(forced update)` mark a forced move of
> `main` from `<h3>`, the teammate's commit, to `<h4>`, your amended commit
> (three dots, not two, because `<h3>` is not an ancestor of `<h4>`). Nothing
> warns you about what `<h3>` held.
>
> **Task 3 — look at the server**
>
> ```bash
> git -C ../server.git log --oneline --all
> # <h4> Add title
> # <h1> Initial project structure
> lost=$(git -C ../dev-b rev-parse HEAD)
> git -C ../server.git branch --contains $lost | wc -l
> # 0
> git -C ../server.git cat-file -t $lost
> # commit
> ```
>
> *Shows:* no branch on the server reaches the teammate's commit, so it is
> missing from every listing. The commit object itself is still in the
> server's object store (`cat-file -t` prints `commit`) until the server
> removes unreachable objects, which depends on its garbage-collection
> settings and is not covered here. A bare repository keeps no reflog, so
> the server has no list of branch positions to go back to.
>
> **Task 4 — see it from the teammate's side**
>
> ```bash
> cd ../dev-b
> git fetch
> # From <path>/server
> #  + <h3>...<h4> main       -> origin/main  (forced update)
> git status | head -n 3
> # On branch main
> # Your branch and 'origin/main' have diverged,
> # and have 2 and 1 different commits each, respectively.
> ```
>
> *Shows:* `dev-b` still has its own commit locally. The fetch prints
> `(forced update)` for `origin/main`, and `git status` reports a divergence
> (two commits here, one there): the only signs that the server's history was
> rewritten.
>
> **Task 5 — recover the lost commit by merging**
>
> ```bash
> git pull --no-rebase --no-edit > /dev/null
> git push
> # To <path>/server.git
> #    <h4>..<h5>  main -> main
> git log --oneline --graph
> # *   <h5> Merge branch 'main' of <path>/server
> # |\
> # | * <h4> Add title
> # * | <h3> Teammate commit
> # * | <h2> Add titel
> # |/
> # * <h1> Initial project structure
> ```
>
> *Shows:* because `dev-b` still had the commit, the work is back on the
> server. The cost is both versions of the amended commit (`Add titel` and
> `Add title`) in the history. Without a clone that still has the commit
> there is nothing to recover it from.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   main → <h3>      <h1> ◄── <h2> ◄── <h3>           │
│           dev-a        main → <h4>      <h1> ◄── <h4>  (amended)         │
│                                                                          │
│  git push --force                                                        │
│                                                                          │
│  AFTER    server.git   main → <h4>      <h1> ◄── <h4>                    │
│           <h3> is no longer reachable from any branch on the server      │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** the force did exactly what it was told: make the
> server's `main` match `dev-a`'s `main`. The server could not tell that
> `<h3>` was someone else's finished work.

---

### Command introduction — `git push --force-with-lease` (and `--force-if-includes`)

```
NAME
  git push --force-with-lease — force-push, but refuse if the remote
                                 branch is not where you last saw it

SYNTAX
  git push --force-with-lease
  git push --force-with-lease --force-if-includes

OPTIONS
  --force-with-lease      refuse unless the remote branch is still at the
                          commit your `origin/<branch>` records
  --force-if-includes     used with the lease: also refuse unless the
                          commit `origin/<branch>` points at is one your
                          own branch has had in its history (reflog); a
                          fetched commit you never integrated fails this
  --force-with-lease=<branch>:<hash>
                          pin the expected remote commit to a hash you
                          name; see `git push --help` (not run here)

WHY
  The same end as `--force` (replace the remote branch) with a check
  against the accident in Part 1.

PRECONDITION
  # The lease compares the remote branch with YOUR `origin/<branch>`, so
  #   it is only as good as your last fetch. A fetch (including one your
  #   editor runs in the background) moves `origin/<branch>` and so moves
  #   the lease with it: after one, a plain lease push can overwrite
  #   commits you never looked at (Try it 2).
  # `--force-if-includes` needs the branch's reflog, which a normal clone
  #   keeps.

SCENARIOS
  Real life: the copy shop checks that its binder is still the one you
  last saw before throwing it away.
  Replacing a branch after an amend or a rebase, when someone else might
  have pushed to it.

WHAT IT DOES
  At push time, asks the server where its branch is and compares that with
  your `origin/<branch>`. If they differ, the push is refused with
  "(stale info)" and nothing changes on the server. If they match, the
  push is forced. With `--force-if-includes` it also checks that your
  branch has integrated that commit, and refuses with "(remote ref
  updated since checkout)" if not.
```

> **Try it 2 — the lease refuses, a fetch moves it, `--force-if-includes` holds** · about 10 minutes
>
> `dev-a` and `dev-b` are two developers' clones of `server.git`. `dev-b` has
> pushed a commit that `dev-a` does not have, and `dev-a` is about to amend
> and force. The `<path>` in the output stands for the folder where your
> `try-it` lives (yours differs), and `<h1>`, `<h2>` and so on stand for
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
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> echo title > title.txt && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add titel'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b && cd dev-b
> echo team > team.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Teammate commit'
> git push -q && cd ../dev-a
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
> # <h2> Add titel
> # <h1> Initial project structure
> git -C ../server.git log --oneline
> # <h3> Teammate commit
> # <h2> Add titel
> # <h1> Initial project structure
> ```
>
> **Task 1 — amend, then push with the lease**
>
> ```bash
> git commit -q --amend -m "Add title"
> git push --force-with-lease
> # To <path>/server.git
> #  ! [rejected]        main -> main (stale info)
> # error: failed to push some refs to '<path>/server.git'
> ```
>
> *Shows:* a third message besides the two from Demo 17. Your `origin/main`
> says `<h2>`; the server's `main` is at `<h3>`. They differ, so the push is
> refused and nothing changed.
>
> **Task 2 — fetch, then add `--force-if-includes`**
>
> ```bash
> git fetch -q
> git status -sb | head -n 1
> # ## main...origin/main [ahead 1, behind 2]
> git push --force-with-lease --force-if-includes
> # To <path>/server.git
> #  ! [rejected]        main -> main (remote ref updated since checkout)
> # error: failed to push some refs to '<path>/server.git'
> # hint: Updates were rejected because the tip of the remote-tracking branch has
> # hint: been updated since the last checkout. If you want to integrate the
> # hint: remote changes, use 'git pull' before pushing again.
> # hint: See the 'Note about fast-forwards' in 'git push --help' for details.
> ```
>
> *Shows:* the fetch moved `origin/main` to `<h3>`, so the lease would now
> match the server. `--force-if-includes` refuses anyway, because your branch
> has never contained `<h3>`.
>
> **Task 3 — the lease alone, after the fetch**
>
> ```bash
> git push --force-with-lease
> # To <path>/server.git
> #  + <h3>...<h4> main -> main (forced update)
> git -C ../server.git log --oneline --all
> # <h4> Add title
> # <h1> Initial project structure
> ```
>
> *Shows:* accepted. The fetch made your record of the server current, so the
> lease saw nothing wrong, and the teammate's commit `<h3>` is gone from the
> server's `main`, as in Try it 1. A fetch you did not read is not the same as
> knowing what is there.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  server.git main → <h3>      dev-a origin/main → <h2>   (stale)          │
│                                                                          │
│  git push --force-with-lease        refused: (stale info)                │
│                                                                          │
│  git fetch                          dev-a origin/main → <h3>             │
│                                                                          │
│  git push --force-with-lease        accepted: the lease now matches      │
│  git push --force-with-lease --force-if-includes                         │
│                                     refused: <h3> is not in your branch  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** the lease protects you from acting on an old picture of
> the server. It cannot tell whether you have looked at what a later fetch
> brought in. `--force-if-includes` adds that check, and fetching and
> reading `git log main..origin/main` before any force remains the habit.

---

### Command introduction — `git ls-remote --heads` and `git push origin --delete`

```
NAME
  git ls-remote --heads origin — list the branches on the server, asked
                                 live
  git push origin --delete <branch> — delete a branch on the server

SYNTAX
  git ls-remote --heads origin       one line per branch: hash, then ref
  git push origin --delete <branch>  delete the branch on the server
  git push origin :<branch>          older spelling of the same delete

OPTIONS
  --heads   list branches only, not tags or other refs

WHY
  `git branch -r` (Demo 17) shows your last-fetched record, which can be
  out of date. `git ls-remote` asks the server now. Deleting a branch on
  the server is routine cleanup after a merge.

PRECONDITION
  # `ls-remote` is read-only. `push --delete` fails with "remote ref does
  #   not exist" if the branch is already gone, and the server refuses to
  #   delete its current branch.

SCENARIOS
  Real life: phoning the copy shop to ask which binders it holds, instead
  of trusting your own list.
  Confirming a branch really was deleted after a merge.

WHAT IT DOES
  `ls-remote` contacts the server and prints each branch's hash and full
  ref name without changing anything locally. `push --delete` removes the
  branch from the server, and your own `origin/<branch>` record of it is
  removed too.
```

> **Try it 3 — ask the server, delete a branch, hit the two refusals** · about 8 minutes
>
> `dev-a` has pushed a branch `feature/y` to `server.git`. The `<path>` in the
> output stands for the folder where your `try-it` lives (yours differs), and
> `<h1>` and `<h2>` stand for hashes (yours differ): the same label means the
> same commit. A terminal also prints branch and tag names in parentheses
> after some hashes in `git log` output, for example `(HEAD -> main)`; the
> output here shows them only where the command has `--decorate`.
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
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b && cd dev-a
> git switch -q -c feature/y
> echo y > y.js && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add feature y'
> git push -q -u origin feature/y
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/feature/y
> cat .git/refs/heads/feature/y
> # <h2>
> git log --oneline --all
> # <h2> Add feature y
> # <h1> Initial project structure
> git -C ../server.git branch
> #   feature/y
> # * main
> ```
>
> **Task 1 — ask the server for its branches**
>
> ```bash
> git ls-remote --heads origin
> # <h2> refs/heads/feature/y
> # <h1> refs/heads/main
> ```
>
> *Shows:* the server's own answer, one line per branch (a tab separates the
> hash from the ref name). It does not read `.git/refs/remotes`.
>
> **Task 2 — delete the branch**
>
> ```bash
> git push origin --delete feature/y
> # To <path>/server.git
> #  - [deleted]         feature/y
> git ls-remote --heads origin
> # <h1> refs/heads/main
> ```
>
> *Shows:* the `-` line is the deletion. Your local branch `feature/y` is not
> touched; only the server's copy is gone.
>
> **Task 3 — delete it again**
>
> ```bash
> git push origin --delete feature/y
> # error: unable to delete 'feature/y': remote ref does not exist
> # error: failed to push some refs to '<path>/server.git'
> git branch -vv
> # * feature/y <h2> [origin/feature/y: gone] Add feature y
> #   main <h1> [origin/main] Initial project structure
> ```
>
> *Shows:* an honest error rather than a silent success. `git branch -vv`
> now marks the tracking branch `gone`, because the delete removed your
> `origin/feature/y` record.
>
> **Task 4 — the server's current branch cannot be deleted**
>
> ```bash
> git push origin --delete main
> # remote: error: By default, deleting the current branch is denied, because the next
> # remote: 'git clone' won't result in any file checked out, causing confusion.
> # remote:
> # remote: You can set 'receive.denyDeleteCurrent' configuration variable to
> # remote: 'warn' or 'ignore' in the remote repository to allow deleting the
> # remote: current branch, with or without a warning message.
> # remote:
> # remote: To squelch this message, you can set it to 'refuse'.
> # remote: error: refusing to delete the current branch: refs/heads/main
> # To <path>/server.git
> #  ! [remote rejected] main (deletion of the current branch prohibited)
> # error: failed to push some refs to '<path>/server.git'
> ```
>
> *Shows:* the server refused. `main` is what its `HEAD` points at (the `HEAD
> branch` line of `git remote show origin` in Demo 17).
>
> **Task 5 — the older spelling**
>
> ```bash
> git push -q -u origin feature/y
> git push origin :feature/y
> # To <path>/server.git
> #  - [deleted]         feature/y
> ```
>
> *Shows:* `git push origin :<branch>` is the same delete: it pushes "nothing"
> to the branch, which removes it.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

---

### Command introduction — `git fetch --prune` and `git remote prune origin`

```
NAME
  git fetch --prune — fetch, and also remove remote-tracking branches
                      whose branch is gone from the server
  git remote prune origin — remove them without fetching

SYNTAX
  git fetch --prune
  git remote prune origin

OPTIONS
  --prune   remove remote-tracking branches that no longer exist on the
            remote

WHY
  When someone deletes a branch on the server, every other clone keeps
  its own `origin/<branch>` record. A plain `git fetch` does not remove
  it, so `git branch -r` fills up with branches that no longer exist.

PRECONDITION
  # Contacts the server to see which branches exist, then removes only
  #   the local `origin/*` records for branches it no longer has. Your own
  #   local branches are never removed.

SCENARIOS
  Real life: crossing out entries in your own list of binders after the
  copy shop says it discarded them.
  Tidying `git branch -r` after a team merged and deleted several
  feature branches.

WHAT IT DOES
  Compares your `origin/*` remote-tracking branches with the branches the
  server reports and deletes the records for the missing ones. `git fetch
  --prune` does this as part of a fetch; `git remote prune origin` does it
  alone and prints each pruned name.
```

> **Try it 4 — stale remote-tracking branches, and pruning them** · about 8 minutes
>
> `dev-a` and `dev-b` are two developers' clones of `server.git`; both know a
> branch `feature/y`. The `<path>` in the output stands for the folder where
> your `try-it` lives (yours differs), and `<h1>` stands for a hash (yours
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
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main && cd ..
> git clone -q server.git dev-a && git clone -q server.git dev-b
> ident dev-a && ident dev-b && cd dev-a
> git switch -q -c feature/y
> echo y > y.js && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add feature y'
> git push -q -u origin feature/y
> git -C ../dev-b fetch -q
> cd ../dev-b
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # <h1>
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/feature/y
> #   origin/main
> git ls-remote --heads origin
> # <h2> refs/heads/feature/y
> # <h1> refs/heads/main
> ```
>
> **Task 1 — a different developer deletes the branch**
>
> ```bash
> git -C ../dev-a push -q origin --delete feature/y
> git ls-remote --heads origin
> # <h1> refs/heads/main
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/feature/y
> #   origin/main
> ```
>
> *Shows:* the server no longer has `feature/y`, but `dev-b`'s record still
> lists `origin/feature/y`.
>
> **Task 2 — a plain fetch does not remove it**
>
> ```bash
> git fetch
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/feature/y
> #   origin/main
> ```
>
> *Shows:* the fetch printed nothing and the stale record stays.
>
> **Task 3 — prune**
>
> ```bash
> git fetch --prune
> # From <path>/server
> #  - [deleted]         (none)     -> origin/feature/y
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/main
> ```
>
> *Shows:* `[deleted] (none) -> origin/feature/y` is the pruned record.
>
> **Task 4 — prune without fetching**
>
> ```bash
> git -C ../dev-a push -q -u origin feature/y
> git fetch -q
> git -C ../dev-a push -q origin --delete feature/y
> git remote prune origin
> # Pruning origin
> # URL: <path>/server.git
> #  * [pruned] origin/feature/y
> ```
>
> *Shows:* the same cleanup through `git remote prune`, which names each
> record it removes.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE   server.git   feature/y deleted by dev-a                        │
│           dev-b         origin/feature/y still listed                    │
│                                                                          │
│  git fetch                 origin/feature/y still listed                 │
│  git fetch --prune         origin/feature/y removed                      │
│                                                                          │
│  git remote prune origin   removes it without fetching                   │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** deleting a branch on the server changes the server and
> your own record only. Every other clone needs its own prune.

---

## Part 3 — Walkthrough: A Force-Push Accident and Branch Cleanup

One continuous run in `src/`. A bare repository stands in for the server
and two clones stand in for developers A and B. Each step's block holds
commands only; the **Expected:** line says what to look for. On a terminal,
fetch and push also print progress lines that are not listed here.

### Step 1 — Create the server and the two clones

Developer A starts the project: they clone the empty server, commit and
push. Then developer B clones it.

```bash
cd ~/git-mastery-labs/18-pushing-remote-branch-mgmt/src
git init -q --bare -b main remote.git
git clone -q remote.git dev-a
cd dev-a
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A
git commit -q -m "Initial project structure"
echo "title" > title.txt
git add -A
git commit -q -m "Add titel"
git push -q -u origin main
cd ..
git clone -q remote.git dev-b
cd dev-b
git config user.name "demoit"
git config user.email "demoit@lab.local"
```

**Expected:** the first clone prints `warning: You appear to have cloned an
empty repository.`; nothing else prints. The commit message "Add titel" has
a typo on purpose.

### Step 2 — Developer B pushes a commit on top

```bash
echo "teammate work" > team.js
git add -A
git commit -q -m "Teammate commit"
git push -q
cd ../dev-a
git log --oneline
```

**Expected:** `dev-a`'s log shows two commits, `Add titel` and `Initial
project structure`. It does not know about `Teammate commit`.

### Step 3 — Developer A amends the typo and pushes

```bash
git commit -q --amend -m "Add title"
git push
git push --force-with-lease
```

**Expected:** the first push prints `! [rejected] main -> main (fetch
first)` with the hint that "the remote contains work that you do not have
locally". The second prints `! [rejected] main -> main (stale info)` and
`error: failed to push some refs`.

### Step 4 — Fetch, and let `--force-if-includes` refuse

```bash
git fetch -q
git status -sb | head -n 1
git push --force-with-lease --force-if-includes
```

**Expected:** `## main...origin/main [ahead 1, behind 2]`, then
`! [rejected] main -> main (remote ref updated since checkout)`. The fetch
made the lease match the server; the extra flag still refuses, because your
branch has never contained the teammate's commit.

### Step 5 — Force it, and look at the server

```bash
git push --force
git -C ../remote.git log --oneline --all
```

**Expected:** a line `+ <h3>...<h4> main -> main (forced update)`, then
the server's log shows only `Add title` and `Initial project structure`:
the teammate's commit is not reachable from the server's `main`.

### Step 6 — The aftermath from developer B's side, and recovery

```bash
cd ../dev-b
git fetch
git status | head -n 3
git pull --no-rebase --no-edit > /dev/null
git push
git log --oneline --graph
```

**Expected:** `fetch` prints `(forced update)` for `origin/main`; `status`
says the branches have diverged and have 2 and 1 different commits each;
the pull merges, the push is a plain fast-forward for the server, and the
graph shows a merge commit with both `Add title` and `Teammate commit`
(and `Add titel`) in it.

### Step 7 — Remote branch management

```bash
git switch -q -c feature/y
echo "y" > y.js
git add -A
git commit -q -m "Add feature y"
git push -q -u origin feature/y
cd ../dev-a
git fetch -q
git branch -r
git ls-remote --heads origin
git push origin --delete feature/y
git branch -r
cd ../dev-b
git branch -r
git fetch
git branch -r
git fetch --prune
git branch -r
```

**Expected:** `dev-a`'s first `git branch -r` lists `origin/feature/y`;
`ls-remote` lists both branches; after the delete, `dev-a`'s `git branch -r`
no longer lists it (the delete removed `dev-a`'s own record). In `dev-b`
the record is still listed before the fetch and after the plain fetch, and
gone after `git fetch --prune`, which prints `- [deleted] (none) ->
origin/feature/y`.

### Step 8 — Clean up

```bash
cd ..
rm -rf remote.git dev-a dev-b
```

**Expected:** `src/` no longer holds the three folders (the Break-Fix
folder, if you made one, stays until you remove it).

---

## Part 4 — Decision Guide: Which Push, and Which Cleanup?

| Situation | Command | Why this one |
|---|---|---|
| Push is rejected with "(fetch first)" | `git pull` (Demo 17), not a force | Your repository lacks the server's tip; forcing would drop it |
| You amended or rebased a commit you already pushed, and need to replace it on the server | Fetch, read `git log main..origin/main`, then `git push --force-with-lease --force-if-includes` | Refuses if the server moved, or if you fetched commits you never integrated |
| You want a plain lease | `git push --force-with-lease` | Refuses on a stale `origin/<branch>`; passes after any fetch, even one you did not read |
| Nobody else can have pushed (a private branch) | `git push --force` | No check, no protection |
| Which branches does the server really have? | `git ls-remote --heads origin` | Asks the server now; `git branch -r` is your last-fetched record |
| Remove a branch from the server | `git push origin --delete <branch>` | Also removes your own `origin/<branch>` |
| `git branch -r` lists a branch that no longer exists | `git fetch --prune` (or `git remote prune origin`) | A plain `git fetch` leaves the record |
| Someone's commit vanished after a force push | From a clone that still has it: `git fetch`, `git pull --no-rebase --no-edit`, `git push` | The server keeps no list of earlier branch positions |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# FORCING
# ─────────────────────────────────────────────────────
git push --force                  # overwrite, no check at all
git push -f                       # short form of --force
git push --force-with-lease       # refuse if origin/<branch> is stale
git push --force-with-lease --force-if-includes
                                  # also refuse if you never integrated
                                  #   what origin/<branch> points at

# ─────────────────────────────────────────────────────
# REMOTE BRANCHES
# ─────────────────────────────────────────────────────
git ls-remote --heads origin      # ask the server for its branches
git push origin --delete <branch> # delete a branch on the server
git push origin :<branch>         # older spelling of the same delete
git branch -r                     # your last-fetched record (Demo 17)

# ─────────────────────────────────────────────────────
# CLEANUP
# ─────────────────────────────────────────────────────
git fetch --prune                 # fetch, and remove stale origin/*
git remote prune origin           # remove stale origin/* without fetching
```

---

## What You Learned

- ✅ Reproduced a two-developer accident in which a plain `--force` made a
  teammate's commit unreachable from the server's branch, with no error
- ✅ Saw `--force-with-lease` refuse with `(stale info)`, and saw a fetch
  make the same push succeed
- ✅ Used `--force-if-includes` to refuse over commits you fetched but never
  integrated
- ✅ Recovered the lost commit from the teammate's clone
- ✅ Asked the server for its branches with `ls-remote`, and deleted a branch
- ✅ Saw that other clones keep a stale `origin/<branch>` until pruned

---

## Key Takeaways

1. **A plain `--force` makes a teammate's commit unreachable from the server's branch, and prints no warning.** Try it 1: `git push --force` printed only `+ <h3>...<h4> main -> main (forced update)`. No branch on the server contained the teammate's commit afterward, though the commit object was still in the server's object store.

2. **`--force-with-lease` refuses when the server's branch is not where your `origin/<branch>` says it is.** Try it 2: `! [rejected] main -> main (stale info)`, a third message besides Demo 17's two, with nothing changed on the server.

3. **The lease is only as good as your last fetch, and a fetch moves it.** Try it 2: after `git fetch`, the same `--force-with-lease` push was accepted and removed the teammate's commit. A fetch an editor runs in the background has the same effect.

4. **`--force-with-lease --force-if-includes` also refuses when you never integrated the commit `origin/<branch>` points at.** Try it 2: it answered `(remote ref updated since checkout)` in the state where the plain lease passed.

5. **The server keeps no record of where a branch used to point.** Try it 1: the teammate's commit could be recovered only because their clone still had it (a fetch, a merge and a push).

6. **`git ls-remote --heads origin` asks the server now; `git branch -r` shows your last-fetched record.** Try it 3 and 4.

7. **`git push origin --delete` is honest about what it cannot do.** Try it 3: an absent branch gave `remote ref does not exist`, and the server's current branch gave `deletion of the current branch prohibited`.

8. **Other clones keep `origin/<branch>` after the branch is deleted; a plain fetch leaves it, and `git fetch --prune` or `git remote prune origin` removes it.** Try it 4.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git push --force` | Overwrites the remote branch with no check |
| `git push -f` | Short form of `--force` |
| `git push --force-with-lease` | Refuses when `origin/<branch>` is not where the server's branch is |
| `git push --force-with-lease --force-if-includes` | Also refuses when you never integrated what `origin/<branch>` points at |
| `git ls-remote --heads origin` | Lists the server's branches, asked live |
| `git push origin --delete <branch>` | Deletes a branch on the server |
| `git push origin :<branch>` | Older spelling of the same delete |
| `git fetch --prune` | Fetches and removes stale remote-tracking branches |
| `git remote prune origin` | Removes stale remote-tracking branches without fetching |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git push --force-with-lease` refuses with "(stale info)" | The server's branch is not where your `origin/<branch>` says | `git fetch`, read `git log main..origin/main`, then decide; do not switch to plain `--force` |
| `--force-with-lease` succeeded and a teammate's commit is gone | A fetch had moved `origin/<branch>` before the push, so the lease matched | Recover from a clone that still has the commit (`git fetch`, `git pull --no-rebase --no-edit`, `git push`); use `--force-if-includes` next time |
| `git push --force-with-lease --force-if-includes` refuses with "(remote ref updated since checkout)" | `origin/<branch>` points at a commit your branch never contained | Integrate it (`git pull`, Demo 17), then push again |
| `git push origin --delete <branch>` fails with "remote ref does not exist" | The branch is already gone | `git ls-remote --heads origin` to see what the server has |
| `git push origin --delete <branch>` fails with "deletion of the current branch prohibited" | The branch is the one the server's `HEAD` points at | Change the server's default branch first (hosted servers have a setting for it); the local bare repository used here keeps `main` |
| `git branch -r` lists a branch the server no longer has | Your record is stale | `git fetch --prune` |
| `git fetch` ran but the deleted branch is still listed | A plain fetch does not remove records | `git fetch --prune` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/18-pushing-remote-branch-mgmt/src/break-fix
cd ~/git-mastery-labs/18-pushing-remote-branch-mgmt/src/break-fix
git init -q --bare -b main remote.git
git clone -q remote.git dev-a
cd dev-a
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "base" > app.js
git add -A
git commit -q -m "Initial project structure"
echo "title" > title.txt
git add -A
git commit -q -m "Add titel"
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
# Command 1 — force after a rejection, without asking why
cd ../dev-b
echo "teammate work" > team.js
git add -A
git commit -q -m "Teammate commit"
git push -q
cd ../dev-a
git commit -q --amend -m "Add title"
git push
git push --force

# Command 2 — recover, then trust the lease after a fetch
cd ../dev-b
git pull --no-rebase --no-edit > /dev/null
git push -q
echo "second teammate work" >> team.js
git add -A
git commit -q -m "Second teammate commit"
git push -q
cd ../dev-a
git fetch -q
git commit -q --amend -m "Add title v3"
git push --force-with-lease

# Command 3 — delete a remote branch that is not there
git push origin --delete feature/nonexistent

# Command 4 — expect a plain fetch to remove a deleted branch
git switch -q -c feature/temp
echo "temp" > temp.js
git add -A
git commit -q -m "temp work"
git push -q -u origin feature/temp
cd ../dev-b
git fetch -q
git branch -r
cd ../dev-a
git push -q origin --delete feature/temp
cd ../dev-b
git fetch
git branch -r
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — forcing past a "(fetch first)" rejection**

The first push is refused:
```
 ! [rejected]        main -> main (fetch first)
```
and `git push --force` then succeeds:
```
 + <h3>...<h4> main -> main (forced update)
```
The "(fetch first)" message was the answer: the server had a commit this
clone lacked, and the force deleted it from the server's `main`.

Fix: nothing on the server undoes it. Recover from the clone that still has
the commit, `dev-b`: `git fetch`, `git pull --no-rebase --no-edit`, `git
push` (Command 2 starts with exactly that). Next time, `git fetch` and read
what arrived before choosing how to proceed.

---

**Error 2 — trusting the lease after a fetch**

`git push --force-with-lease` succeeds:
```
 + <h5>...<h6> main -> main (forced update)
```
and the second teammate commit is gone from the server's `main`. The
`git fetch -q` before it had moved `origin/main` to the teammate's newest
commit, so the lease compared the server with a record that was current,
and saw nothing wrong. The lease only guards against an old picture of the
server; it does not know you never integrated what the fetch brought in.

Fix: from `dev-b`, which still has the commit, `git pull --no-rebase
--no-edit` and `git push` again. To prevent it, add `--force-if-includes`
(`git push --force-with-lease --force-if-includes`), which refuses here with
`(remote ref updated since checkout)`, or fetch and integrate first.

---

**Error 3 — deleting a remote branch that is not there**

Git prints:
```
error: unable to delete 'feature/nonexistent': remote ref does not exist
error: failed to push some refs to '<path>/remote.git'
```
Not a bug: the branch genuinely is not on the server.

Fix: `git ls-remote --heads origin` to see what the server has before
deleting.

---

**Error 4 — expecting a plain fetch to remove a deleted branch**

After the delete, the plain `git fetch` in `dev-b` prints nothing, and `git
branch -r` still lists `origin/feature/temp`. Fetch adds and moves records
but does not remove them.

Fix: `git fetch --prune`, or `git remote prune origin`.

</details>

---

## Interview Prep

**Q1. A teammate says "I always use `--force` because it's shorter than `--force-with-lease`." What would you tell them, concretely?**
Plain `--force` moves the server's branch to your tip with no comparison, so a commit a teammate pushed after your last look disappears from that branch with no error (Try it 1). `--force-with-lease` refuses in that case (Try it 2, Task 1). It is not complete protection, though: a fetch moves your `origin/<branch>`, and then the lease passes and overwrites commits you never read (Try it 2, Task 3). So I would suggest `--force-with-lease --force-if-includes`, and fetching and reading `git log main..origin/main` before forcing at all.

**Q2. What does `--force-with-lease` compare, mechanically?**
At push time it asks the server where its branch is and compares that with your `origin/<branch>`, your record from the last fetch, pull or push. If they match, the push is forced. If they differ, it is refused with "(stale info)". It never looks at whether you read or integrated what your last fetch brought in, which is why `--force-if-includes` exists.

**Q3. Why does a force push show up as "(forced update)" in a teammate's next fetch, and why is that easy to miss?**
A forced push moves the server's branch to a commit that does not contain the old tip, so the teammate's remote-tracking branch is replaced rather than extended, and fetch marks it with `+` and `(forced update)` (Try it 1, Task 4). It is easy to miss because fetches often run in the background or as part of a pull, and the real consequence, a divergence, appears only on the next `git status`.

**Q4. When is plain `--force` the right choice?**
When you are certain nobody else can have pushed to the branch: a private feature branch only you use. Even then the lease costs nothing. A scripted or CI force push to a branch with a known-stale remote-tracking ref is the case where the lease would refuse for a technical reason; `--force-with-lease=<branch>:<hash>` (see `git push --help`, not run in this demo) names the expected commit explicitly.

**Q5. What happens if you delete a remote branch that is already gone, and why does it matter?**
Git refuses with "remote ref does not exist" (Try it 3, Task 3) and changes nothing, so a successful delete means the branch really was there. The server also refuses to delete its current branch (Task 4). Contrast the force push: it succeeds silently when it should not, while deletion reports what it cannot do.

---

## What's Next

**Next: Demo 19 — Pull Requests: Full Workflow.**
Demo 19 covers pull requests: a GitHub record, not a Git object, and the
`refs/pull/` refs you can fetch; servers that refuse force pushes and
deletions; draft pull requests, branch protection and `CODEOWNERS` (from
GitHub's documentation); and the `gh pr` commands.

---

## References

| Topic | Resource |
|---|---|
| git-push documentation (`--force-with-lease`, `--force-if-includes`) | https://git-scm.com/docs/git-push |
| git-fetch documentation (`--prune`) | https://git-scm.com/docs/git-fetch |
| git-ls-remote documentation | https://git-scm.com/docs/git-ls-remote |
| git-remote documentation (`prune`) | https://git-scm.com/docs/git-remote |
| Pro Git — Contributing to a Project | https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project |

---

## Appendix — Anki Cards

**18-pushing-remote-branch-mgmt-anki.csv:**

```
#deck:git-mastery-labs::Section 5 - Remotes & Collaboration::18-pushing-remote-branch-mgmt
#separator:Comma
#columns:Front,Back,Tags
"What does a plain git push --force do to a teammate's commit that is on the server's branch?","It moves the server's branch to your tip with no comparison, so the teammate's commit is no longer reachable from that branch, and the push prints no warning. The commit object may still sit in the server's object store for a while, but no branch contains it.","demo18 force-push unreachable no-warning"
"What does git push --force-with-lease compare?","The server's branch (asked at push time) against your origin/<branch>, your record from the last fetch, pull or push. If they differ it refuses with '(stale info)' and changes nothing.","demo18 force-with-lease stale-info comparison"
"Can git push --force-with-lease overwrite a teammate's commit?","Yes, after a fetch: the fetch moves origin/<branch> to the server's tip, so the lease matches, and a push then removes commits you fetched but never read. A background fetch from an editor does the same.","demo18 force-with-lease fetch-moves-lease"
"What does --force-if-includes add to --force-with-lease?","It also refuses unless your branch has had the commit origin/<branch> points at in its history, so commits you fetched but never integrated block the push: '(remote ref updated since checkout)'.","demo18 force-if-includes safety"
"How does a force push show up in someone else's next git fetch?","As '+ <old>...<new> main -> origin/main (forced update)', and git status then reports the branches have diverged. Easy to miss in a background fetch.","demo18 forced-update fetch-signal"
"Can the server undo a force push?","Not by itself: a bare repository keeps no reflog, so there is no list of where the branch used to point. Recover from a clone that still has the commit: git fetch, git pull --no-rebase --no-edit, git push.","demo18 force-push recovery reflog"
"What command asks the server for its branches, and how does it differ from git branch -r?","git ls-remote --heads origin contacts the server and lists its branches now. git branch -r shows your own last-fetched remote-tracking records, which can be stale.","demo18 ls-remote live-query branch-r-staleness"
"What does git push origin --delete <branch> do, and what refusals does it show?","It deletes the branch on the server and removes your own origin/<branch> record. A branch that is already gone gives 'remote ref does not exist'; the server's current branch gives 'deletion of the current branch prohibited'.","demo18 push-delete remote-branch errors"
"What is the older spelling of git push origin --delete feature/y?","git push origin :feature/y: pushing nothing to the branch removes it.","demo18 push-delete colon-syntax"
"Does deleting a remote branch remove other clones' origin/<branch> records?","No. Each other clone keeps its record, and a plain git fetch leaves it. git fetch --prune or git remote prune origin removes it.","demo18 stale-tracking prune"
"What is the difference between git fetch --prune and git remote prune origin?","fetch --prune fetches and prunes; remote prune origin prunes only and prints each removed record (Pruning origin / [pruned] origin/<branch>).","demo18 fetch-prune remote-prune"
"Break-Fix: a force push after '(fetch first)' succeeded. What went wrong and what is the fix?","The rejection said the server had a commit this clone lacked, and the force deleted it from the server's branch. Recover from the clone that still has the commit (fetch, merge with --no-rebase, push); next time fetch and read what arrived first.","demo18 break-fix force-after-rejection"
"Break-Fix: git push --force-with-lease succeeded and removed a teammate's commit. Why?","A fetch before the push moved origin/main to the teammate's newest commit, so the lease matched. The lease guards against an old picture of the server, not against commits you never read. Add --force-if-includes.","demo18 break-fix lease-after-fetch"
```

---

## Appendix — Quiz

**18-pushing-remote-branch-mgmt-quiz.md:**

````markdown
# Quiz — Demo 18: Pushing & Remote Branch Management

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 19.

---

**Q1.** A plain `git push --force` overwrites a teammate's already-pushed
commit on the server's branch. What does the output say?

- A) Only the forced-update line: no error and no warning
- B) A warning that a commit was lost
- C) A request to confirm
- D) A backup is made automatically

<details>
<summary>Answer</summary>

**A** — Try it 1: `+ <h3>...<h4> main -> main (forced update)` and nothing
else.

</details>

---

**Q2.** What does `--force-with-lease` compare?

- A) The number of commits being pushed
- B) The size of the diff
- C) The server's branch against your `origin/<branch>`, asked at push time
- D) The commit messages

<details>
<summary>Answer</summary>

**C** — if they differ, "(stale info)" and nothing changes (Try it 2).

</details>

---

**Q3.** You run `git fetch`, then `git push --force-with-lease` without
reading what the fetch brought in. The server has a commit your branch does
not contain. What happens?

- A) It is accepted and the commit is removed from the server's branch
- B) It is refused with "(stale info)"
- C) It merges the commit for you
- D) It asks for confirmation

<details>
<summary>Answer</summary>

**A** — the fetch moved `origin/<branch>`, so the lease matched (Try it 2,
Task 3).

</details>

---

**Q4.** Which push refuses in the situation of Q3?

- A) `git push -f`
- B) `git push --force`
- C) `git push --force-with-lease` alone
- D) `git push --force-with-lease --force-if-includes`

<details>
<summary>Answer</summary>

**D** — "(remote ref updated since checkout)": your branch never contained
the fetched commit (Try it 2, Task 2).

</details>

---

**Q5.** After a force push removed a teammate's commit from the server,
how can it be recovered?

- A) The server restores it with `git reflog`
- B) It cannot be recovered by anyone
- C) From a clone that still has it: fetch, merge, push
- D) By running `git fetch --prune`

<details>
<summary>Answer</summary>

**C** — a bare server keeps no reflog; the teammate's clone still had the
commit (Try it 1, Task 5).

</details>

---

**Q6.** What does `git ls-remote --heads origin` do that `git branch -r`
does not?

- A) It asks the server for its branches now, instead of reading your last-fetched record
- B) It lists tags too
- C) It deletes stale branches
- D) It fetches new commits

<details>
<summary>Answer</summary>

**A** — Try it 3 and 4.

</details>

---

**Q7.** What happens if you run `git push origin --delete feature/y` when
the branch is already gone from the server?

- A) Silent success
- B) A crash
- C) It creates the branch
- D) `error: unable to delete 'feature/y': remote ref does not exist`

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 3.

</details>

---

**Q8.** Why is `git push origin --delete main` refused by the server in
this demo?

- A) Branches called `main` cannot be deleted by anyone
- B) The branch is the server's current branch (the one its `HEAD` points at)
- C) You are not logged in
- D) It needs `--force`

<details>
<summary>Answer</summary>

**B** — "deletion of the current branch prohibited" (Try it 3, Task 4).

</details>

---

**Q9.** A teammate deleted `feature/y` on the server. Your
`git branch -r` still lists `origin/feature/y` even after a plain
`git fetch`. Why?

- A) The deletion failed
- B) A plain fetch does not remove remote-tracking records; prune does
- C) You are on the wrong branch
- D) The server has not finished

<details>
<summary>Answer</summary>

**B** — Try it 4, Tasks 2 and 3.

</details>

---

**Q10.** What removes `origin/feature/y` without fetching?

- A) `git fetch`
- B) `git branch -d feature/y`
- C) `git remote prune origin`
- D) `git push origin feature/y`

<details>
<summary>Answer</summary>

**C** — it prints `Pruning origin` and `* [pruned] origin/feature/y` (Try it
4, Task 4).

</details>

---

**Q11.** In Break-Fix Command 1, a push was rejected with "(fetch first)"
and `git push --force` was run next. What was the mistake?

- A) None: force is the standard fix
- B) The force deleted the commit the server had and `dev-a` lacked
- C) `--force` is spelled `-f`
- D) `dev-a` should have deleted its branch

<details>
<summary>Answer</summary>

**B** — fetch and read what arrived first; recovery needs a clone that
still has the commit.

</details>

---

**Q12.** `git push origin :feature/y` does what?

- A) Pushes `feature/y` twice
- B) Fetches `feature/y`
- C) Renames `feature/y`
- D) The same as `git push origin --delete feature/y`

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 5.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 19 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
````