# Demo 19 — Pull Requests: Full Workflow

## Overview

A **pull request** (PR) is a GitHub feature, not a Git one. Git has no
command that opens one, reviews one or merges one. A PR is a record on
GitHub's side that points at a branch you already pushed (Demo 17) and asks
for the branch to be reviewed and merged into another. Everything Git does
underneath is something you already know: branches, pushes, fetches, merges.

This demo has two kinds of material, and each is labelled.

- **Replayed on Git 2.56.1.** Two Try it units reproduce on your own
  machine the parts of a PR workflow that are plain Git: the `refs/pull/`
  namespace, fetching a pull request's branch by number, a server that
  refuses pushes to hidden refs, and a server that refuses force pushes and
  deletions (the Git-level counterpart of Demo 18's dangers).
- **Documentation-based.** The pull request screens, review rules,
  `CODEOWNERS`, branch protection and the `gh` tool run on GitHub, which a
  lab on your own folder cannot reproduce. Those sections are marked
  **Documentation-based** and say what was checked: GitHub's own pages and
  the `--help` text of `gh` 2.89.0. None of them was run against a real
  repository.

**What this demo covers:**

- What a pull request is and is not: a GitHub record, not a Git object
- `refs/pull/<n>/head`: where a PR shows up in Git, and how to fetch it
- A server that hides refs, denies non-fast-forward pushes and denies deletes
- The pull request cycle: branch, push, open, review, merge
- Draft pull requests
- Branch protection rules and rulesets (what GitHub's pages say)
- `CODEOWNERS`: where it lives, which line wins, what it does not do alone
- The `gh pr` commands for the same cycle

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 18 complete | `--force`, `--force-with-lease`, deleting remote branches | You can say what a plain `--force` does to a teammate's commit |
| Demo 17 complete | Clones, remote-tracking branches, `fetch`, `push` | You can say what `git clone` sets up for `origin` |
| Demo 13 complete | The merge types | You can name the merge types from Demo 13 |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| A GitHub account | Only for trying the GitHub screens yourself; the Try it units need none | — |
| `gh` (optional) | The GitHub command-line tool, used in Part 4 | `gh --version` |
| Terminal | macOS/Linux or WSL2 | — |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Pull request | A GitHub record pointing at a branch, plus review state; not a Git object (Part 1) |
| `refs/pull/<n>/head` | A ref in the `refs/pull/` namespace that GitHub keeps for each pull request; a default clone does not fetch it (Try it 1) |
| `git fetch origin pull/<n>/head:<branch>` | Fetches that ref into a local branch (Try it 1) |
| Hidden refs | A server can refuse pushes to a namespace with `receive.hideRefs`; GitHub's `refs/pull/` is read-only for you (Try it 1) |
| Server-side refusals | `receive.denyNonFastForwards` and `receive.denyDeletes` refuse a force push and a branch deletion, whichever force flag you use (Try it 2) |
| Draft pull request | A pull request that cannot be merged and does not request code owners until marked ready (documentation-based) |
| Branch protection and rulesets | GitHub's rules about when a merge is allowed (documentation-based) |
| `CODEOWNERS` | A file that maps paths to owners; location order, last match wins, owners on one line (documentation-based) |
| `gh pr` | The same cycle from a terminal (documentation-based; flags checked against `--help`) |

---

## Directory Structure

```
19-pull-requests/
├── README.md                              # this file
├── 19-pull-requests-anki.csv              # Anki flashcard deck
├── 19-pull-requests-quiz.md               # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── remote.git/                        # bare repo, stand-in for a server
    └── dev/                               # your clone
```

```
# .gitignore entries for this demo
src/try-it/
src/remote.git/
src/dev/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 18.*

1. What does a plain `git push --force` do to a teammate's commit that is
   on the server's branch?
2. What does `--force-with-lease` compare, and how can a fetch defeat it?
3. After another developer deletes a branch on the server, how do you
   remove your own `origin/<branch>` record?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** It moves the server's branch to your tip with no comparison, so the
teammate's commit is no longer reachable from that branch, and nothing
warns you.

**2.** The server's branch against your `origin/<branch>`. A fetch moves
`origin/<branch>` to the server's tip, so a lease push after it matches and
overwrites commits you never read.

**3.** `git fetch --prune` or `git remote prune origin`; a plain `git fetch`
leaves the record.

</details>

---

## Part 1 — A Pull Request Is Not a Git Object

**Real life:** you hand a finished chapter to an editor with a note that
says "please check this, then add it to the book". The chapter existed
before the note, and the note is not part of the book. The editor's
decision to add it is separate from your having written it.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHAT IS GIT, AND WHAT IS GITHUB, IN "OPEN A PULL REQUEST"               │
│                                                                          │
│  git switch -c feature/x          Git   (Demo 10)                        │
│  git commit ...                   Git   (Demo 06)                        │
│  git push -u origin feature/x     Git   (Demo 17)                        │
│                                                                          │
│  "Open a pull request"            GitHub: a record with a title, a       │
│                                   description, a base branch, a head     │
│                                   branch and review state                │
│                                                                          │
│  "Merge the pull request"         GitHub performs a merge of the head    │
│                                   branch into the base branch            │
│                                                                          │
│  Review rules, CODEOWNERS and branch protection decide whether that      │
│  merge is allowed. Git's own commands do not know about any of them.     │
└──────────────────────────────────────────────────────────────────────────┘
```

The one place a pull request shows up inside Git is a ref under
`refs/pull/`. GitHub's documentation describes `refs/pull/` as read-only for
you and gives the command for fetching one:
`git fetch origin pull/ID/head:BRANCH_NAME`. Try it 1 reproduces the Git
side of that on your own machine, with a hand-made ref on a bare repository
standing in for GitHub.

> **What is unchecked:** GitHub's documentation also describes a
> `refs/pull/<n>/merge` ref with a simulated merge result. The pages read
> for this review mention only the head ref, so the merge ref is not
> described further here.

---

## Part 2 — The Git Side of a Pull Request

### Command introduction — `git fetch origin pull/<n>/head:<branch>`

```
NAME
  git fetch <remote> <source>:<destination> — fetch one ref from a remote
                                              into a local branch

SYNTAX
  git fetch origin pull/<n>/head:<branch>
                          fetch refs/pull/<n>/head from origin into the
                          local branch <branch>

OPTIONS
  The part before the colon is the ref on the server (Git expands
  pull/<n>/head to refs/pull/<n>/head); the part after the colon is the
  local branch to create or move.

WHY
  A default clone copies only branches (refs/heads/*). A pull request's
  ref is outside that, so it needs to be named explicitly.

PRECONDITION
  # Requires: a remote that has the ref.
  # Fails with "fatal: couldn't find remote ref pull/<n>/head" if it does not.

SCENARIOS
  Real life: asking the editor for one specific chapter by its number.
  Reviewing someone's pull request on your own machine. Running a pull
  request's code before it is merged.

WHAT IT DOES
  Downloads the commit the ref points at and creates or moves the local
  branch to it. It does not switch to the branch, and it does not touch
  `origin/*`.
```

> **Progress lines:** on a terminal, `clone`, `fetch` and `push` also print
> progress lines such as `remote: Counting objects`. The output shown in
> this demo leaves them out.

### Command introduction — server settings that refuse a push

```
NAME
  receive.hideRefs, receive.denyNonFastForwards, receive.denyDeletes —
  settings in the SERVER's repository that make it refuse some pushes

SYNTAX
  git config receive.hideRefs refs/pull
  git config receive.denyNonFastForwards true
  git config receive.denyDeletes true
                          run inside the server's bare repository

OPTIONS
  hideRefs               pushes to refs under that prefix are refused
  denyNonFastForwards    pushes that are not fast-forwards are refused,
                         with or without --force
  denyDeletes            deleting a ref is refused

WHY
  A shared remote needs rules that the pusher's own flags cannot override.
  These three are the plain-Git versions of rules a hosted service applies
  for you. They are not GitHub's own settings and their messages are not
  GitHub's.

PRECONDITION
  # Requires: access to the server's repository configuration.

SCENARIOS
  Real life: the library keeps the master binder behind the desk, so you
  cannot reorder its pages yourself. Protecting a shared branch from
  force pushes. Keeping a namespace read-only.

WHAT IT DOES
  Each setting changes what the server accepts at push time. The pusher
  sees `! [remote rejected]` with the reason in brackets.
```

Try it 1 starts from a server that has a branch and a hand-made pull
request ref:

> **Try it 1 — fetch a pull request by number, and the read-only namespace** · about 10 minutes
>
> `server.git` is a bare repository standing in for GitHub. It holds `main`,
> a branch `feature/x`, and a ref `refs/pull/1/head` pointing at the same
> commit as `feature/x` (the setup makes it by hand; GitHub makes these for
> you). The `<path>` in the output stands for the folder where your `try-it`
> lives (yours differs), and `<h1>` and `<h2>` stand for hashes (yours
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
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main
> git switch -q -c feature/x
> echo x > x.js && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add feature x'
> git push -q ../server.git feature/x && cd ..
> git -C server.git update-ref refs/pull/1/head feature/x
> git clone -q server.git dev && ident dev && cd dev
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/feature/x
> #   origin/main
> git for-each-ref refs/pull
> ```
>
> *Shows:* the clone knows the branches (the second command prints nothing: no
> `refs/pull/` refs are in your clone).
>
> **Task 1 — see the pull request ref on the server**
>
> ```bash
> git ls-remote origin
> # <h1> HEAD
> # <h2> refs/heads/feature/x
> # <h1> refs/heads/main
> # <h2> refs/pull/1/head
> git config --get-all remote.origin.fetch
> # +refs/heads/*:refs/remotes/origin/*
> ```
>
> *Shows:* the server has the ref, and your clone's fetch rule copies
> `refs/heads/*` only, which is why Baseline lists none of it.
>
> **Task 2 — fetch it into a branch**
>
> ```bash
> git fetch origin pull/1/head:pr-1
> # From <path>/server
> #  * [new ref]         refs/pull/1/head -> pr-1
> git branch -vv
> # * main <h1> [origin/main] Initial project structure
> #   pr-1 <h2> Add feature x
> ```
>
> *Shows:* a new local branch `pr-1` at the commit the ref points at. It has
> no tracking relationship (no `[origin/...]`), and you are still on `main`.
>
> **Task 3 — make the namespace read-only and try to push into it**
>
> ```bash
> git -C ../server.git config receive.hideRefs refs/pull
> git switch -q pr-1
> echo more >> x.js && git commit -q -am 'Extra commit'
> git push origin HEAD:refs/pull/1/head
> # To <path>/server.git
> #  ! [remote rejected] HEAD -> refs/pull/1/head (deny updating a hidden ref)
> # error: failed to push some refs to '<path>/server.git'
> ```
>
> *Shows:* the same wording GitHub's documentation quotes for a push to
> `refs/pull/`. Here it comes from the server setting `receive.hideRefs`.
>
> **Task 4 — an ordinary branch is unaffected**
>
> ```bash
> git push origin HEAD:refs/heads/review-notes
> # To <path>/server.git
> #  * [new branch]      HEAD -> review-notes
> ```
>
> *Shows:* only the hidden prefix is refused.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  server.git   refs/heads/feature/x → <h2>   refs/pull/1/head → <h2>      │
│               refs/heads/main      → <h1>                                │
│                                                                          │
│  git clone                    dev gets branches only                     │
│  git fetch origin pull/1/head:pr-1                                       │
│                               dev gets a branch pr-1 → <h2>              │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** a pull request is reachable from Git only through a ref
> you must ask for by name. Fetching it gives you a branch to inspect; it
> changes nothing on the server.

---

Try it 2 starts from a server with a branch, and makes it refuse the push
Demo 18 taught:

> **Try it 2 — a server that refuses force pushes and deletions** · about 10 minutes
>
> `server.git` is a bare repository with `main` and `feature/x`; `dev` is a
> clone. The `<path>` in the output stands for the folder where your `try-it`
> lives (yours differs), and `<h1>` and `<h2>` stand for hashes (yours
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
> echo base > app.js && git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git push -q ../server.git main
> git switch -q -c feature/x
> echo x > x.js && git add -A
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add feature x'
> git push -q ../server.git feature/x && cd ..
> git clone -q server.git dev && ident dev && cd dev
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch -r
> #   origin/HEAD -> origin/main
> #   origin/feature/x
> #   origin/main
> git -C ../server.git log --oneline main
> # <h1> Initial project structure
> ```
>
> **Task 1 — switch on the two server settings**
>
> ```bash
> git -C ../server.git config receive.denyNonFastForwards true
> git -C ../server.git config receive.denyDeletes true
> git -C ../server.git config --get-all receive.denyNonFastForwards
> # true
> git -C ../server.git config --get-all receive.denyDeletes
> # true
> ```
>
> *Shows:* both settings are on, in the server's own configuration.
>
> **Task 2 — amend a pushed commit and force it**
>
> ```bash
> git commit -q --amend -m 'Initial project (amended)'
> git push --force origin main
> # remote: error: denying non-fast-forward refs/heads/main (you should pull first)
> # To <path>/server.git
> #  ! [remote rejected] main -> main (non-fast-forward)
> # error: failed to push some refs to '<path>/server.git'
> ```
>
> *Shows:* `--force` did not help. The refusal comes from the server, and it
> names the branch and the reason.
>
> **Task 3 — the lease does not help either**
>
> ```bash
> git push --force-with-lease origin main
> # remote: error: denying non-fast-forward refs/heads/main (you should pull first)
> # To <path>/server.git
> #  ! [remote rejected] main -> main (non-fast-forward)
> # error: failed to push some refs to '<path>/server.git'
> ```
>
> *Shows:* the same refusal. Demo 18's lease is a check your own clone makes;
> this is a rule the server applies to every push.
>
> **Task 4 — delete a branch**
>
> ```bash
> git push origin --delete feature/x
> # remote: error: denying ref deletion for refs/heads/feature/x
> # To <path>/server.git
> #  ! [remote rejected] feature/x (deletion prohibited)
> # error: failed to push some refs to '<path>/server.git'
> ```
>
> *Shows:* the branch is still on the server.
>
> **Task 5 — an ordinary push still works**
>
> ```bash
> git reset -q --hard origin/main
> echo more >> app.js && git commit -q -am 'Add more'
> git push origin main
> # To <path>/server.git
> #    <h1>..<h2>  main -> main
> ```
>
> *Shows:* a fast-forward is accepted. The server restricted force pushes and
> deletions, not pushing.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  server.git   denyNonFastForwards true, denyDeletes true                 │
│                                                                          │
│  git push --force                    refused: (non-fast-forward)         │
│  git push --force-with-lease         refused: (non-fast-forward)         │
│  git push origin --delete feature/x  refused: (deletion prohibited)      │
│  git push  (a new commit on top)     accepted                            │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** these two settings are the plain-Git version of "do not
> allow force pushes" and "do not allow deletions" in GitHub's branch
> protection documentation. Which messages GitHub itself prints is
> unchecked here.

---

## Part 3 — On GitHub: The Pull Request Cycle, Protection and CODEOWNERS

> **Documentation-based.** Everything in this Part runs on GitHub and was
> not run for this demo. It follows GitHub's own pages (About code owners,
> About pull requests, Changing the stage of a pull request, Checking out
> pull requests locally). Where a claim could not be found on those pages it
> is marked unchecked.

### The cycle

1. Push a branch (Demo 17).
2. Open a pull request: choose the base branch (what you merge into), the
   head branch (your work), a title and a description. GitHub's pages
   describe a normal pull request and a draft.
3. Reviewers comment, approve or request changes.
4. Someone merges. GitHub's merge box offers a merge commit, a squash, or a
   rebase. Demo 13 and Demo 15 are the local counterparts of those three;
   the exact commits GitHub writes (messages, authors) are unchecked.

### Draft pull requests

GitHub's pages say: "Draft pull requests cannot be merged, and code owners
are not automatically requested to review them." and "Marking a pull
request as ready for review will request reviews from any code owners."
That is the moment code owners are asked, not the moment the draft was
opened. The `gh` tool can mark a draft ready and, with `--undo`, convert a
pull request back to a draft (`gh pr ready --help`). The location of the
"Convert to draft" control in the web page is unchecked.

### Branch protection rules and rulesets

GitHub's pages describe branch protection rules and, as an alternative,
rulesets, with a guide for converting one to the other. This demo does not
say which one to choose: that depends on your repository and GitHub's
current guidance, so read GitHub's rulesets page first. The settings this
series cares about, in the plain-Git versions you replayed:

| GitHub rule (documentation-based) | Plain-Git version replayed here |
|---|---|
| Block force pushes | `receive.denyNonFastForwards` (Try it 2, Tasks 2 and 3) |
| Block deleting the branch | `receive.denyDeletes` (Try it 2, Task 4) |
| Require pull request reviews before merging | None: Git itself does not know about reviews |
| Require approval from code owners | None: see below |

Other settings (required status checks, dismissing stale approvals,
branch-name patterns) are listed on GitHub's pages; their exact wording in
the settings screen was not checked.

### CODEOWNERS

A `CODEOWNERS` file maps paths to owners. What GitHub's page "About code
owners" says:

```
LOCATION
  .github/, the repository root, or docs/. If several exist, GitHub uses
  the first it finds, searching in that order.

MATCHING
  "Order is important; the last matching pattern takes the most
  precedence."

SEVERAL OWNERS
  To match two or more owners with the same pattern, put all of them on
  the same line. If they are split across lines, the pattern matches only
  the last owner mentioned.

SYNTAX
  Most gitignore rules apply. Negation with ! and character ranges with
  [ ] do not work. Escaping a leading # with \ does not work.

REQUESTS
  Owners are automatically requested for review when a pull request
  modifies code they own. They are not requested for a draft; marking it
  ready requests them.

ENFORCEMENT
  After required reviews are enabled, an administrator can optionally
  require approval from a code owner before the author can merge. The
  file alone does not make that a requirement.

PLANS
  Owners can be defined in public repositories on every plan, and in
  private repositories on GitHub Pro, GitHub Team, GitHub Enterprise Cloud
  and GitHub Enterprise Server.
```

A file like this, written general first and specific last, follows the last
matching rule:

```
*                  @acme/platform-team
/src/web/          @acme/web-team
```

A path under `/src/web/` matches both lines; the later one decides, so the
web team is the owner there.

> **Unchecked:** whether one approval from any one of several owners on a
> line satisfies a "code owner approval" requirement. The page read for
> this review does not say, so this demo does not claim it.

---

## Part 4 — The `gh` Tool

> **Documentation-based.** The flags below come from `gh pr <command>
> --help` of `gh` 2.89.0. None of the commands was run against a GitHub
> repository: they need an account and a hosted repository.

```bash
gh auth login                                  # sign in once
gh pr create --title "Add x" --body "Details"  # open a pull request
gh pr create --draft                           # open it as a draft
gh pr create --fill                            # title/body from commits
gh pr create --base main --head feature/x      # explicit base and head
gh pr create -a @me --label needs-review       # assign yourself, label it
gh pr list --state open                        # open|closed|merged|all
gh pr list --author @me
gh pr checkout 123                             # a local branch for PR 123
gh pr diff 123
gh pr review 123 --approve
gh pr review 123 --request-changes --body "Please add a test"
gh pr comment 123 --body "Looks good otherwise"
gh pr ready 123                                # draft -> ready
gh pr ready 123 --undo                         # ready -> draft
gh pr merge 123 --squash --delete-branch       # --merge, --squash or --rebase
gh pr merge 123 --auto --squash                # merge when allowed
```

`gh pr checkout` is the command form of what Try it 1 did by hand. Whether
it fetches `refs/pull/<n>/head` internally was not checked, so this demo
does not claim it.

---

## Part 5 — Decision Guide: Which Tool for Which Job?

| Situation | Use | Why |
|---|---|---|
| Look at a pull request's code on your machine | `git fetch origin pull/<n>/head:<branch>` (Try it 1), or `gh pr checkout <n>` | The ref is outside the default fetch rule |
| Push into `refs/pull/<n>/head` | Do not | The namespace is read-only for you (documentation-based; Try it 1 shows the Git version) |
| Stop force pushes on a branch you host | `receive.denyNonFastForwards` on your own server; a branch protection or ruleset setting on GitHub | The server decides, whichever flag you use (Try it 2) |
| Stop a branch being deleted | `receive.denyDeletes`; the matching GitHub setting | Try it 2 |
| Route reviews to path owners | A `CODEOWNERS` file | Requests only (documentation-based) |
| Make owner approval a requirement | The code-owner approval setting, on top of required reviews | The file alone does not (documentation-based) |
| Share work early without asking owners | Open a draft | Owners are requested when it is marked ready (documentation-based) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# THE GIT SIDE OF A PULL REQUEST  (replayed)
# ─────────────────────────────────────────────────────
git ls-remote origin                       # all refs, including refs/pull/*
git fetch origin pull/<n>/head:<branch>    # a pull request into a branch
git for-each-ref refs/pull                 # which pull refs you hold

# ─────────────────────────────────────────────────────
# SERVER-SIDE REFUSALS  (run in the server's repository)
# ─────────────────────────────────────────────────────
git config receive.hideRefs refs/pull
git config receive.denyNonFastForwards true
git config receive.denyDeletes true

# ─────────────────────────────────────────────────────
# GITHUB  (documentation-based; not run)
# ─────────────────────────────────────────────────────
gh pr create --draft
gh pr ready <n>
gh pr merge <n> --squash
```

---

## What You Learned

- ✅ Said what a pull request is: a GitHub record, not a Git object
- ✅ Fetched a pull request's ref into a branch by number, and saw that a
  default clone does not fetch it
- ✅ Saw a server refuse pushes to a hidden namespace
- ✅ Saw a server refuse `--force`, `--force-with-lease` and a deletion
  while still accepting an ordinary push
- ✅ Read, from GitHub's own pages, which `CODEOWNERS` line wins and where
  the file lives, with the unchecked parts marked

---

## Key Takeaways

1. **A pull request is a record on GitHub, not a Git object.** The branch and its commits exist from the push (Demo 17); the pull request adds a title, a description and review state around them.

2. **A pull request's ref is outside a default clone's fetch rule.** Try it 1: `remote.origin.fetch` copies `refs/heads/*` only, and `git fetch origin pull/1/head:pr-1` brought the ref into a branch.

3. **A server can refuse pushes to a namespace.** Try it 1: `receive.hideRefs` gave `(deny updating a hidden ref)` for `refs/pull/1/head` and left other branches alone.

4. **A server can refuse force pushes, whichever flag you use.** Try it 2: with `receive.denyNonFastForwards`, both `--force` and `--force-with-lease` were refused as `(non-fast-forward)`, and an ordinary push still worked. Demo 18's lease is a check in your clone; this is a rule on the server.

5. **A server can refuse deletions.** Try it 2: `receive.denyDeletes` gave `(deletion prohibited)`.

6. **Pull request review, CODEOWNERS and branch protection live on GitHub, not in Git.** Documentation-based: Git's own commands do not know about reviews.

7. **For CODEOWNERS, the last matching pattern takes the most precedence.** From GitHub's "About code owners"; write general lines first and specific ones last.

8. **Several owners for one pattern go on one line.** From the same page: split across lines, only the last owner is matched.

9. **A `CODEOWNERS` file alone asks for reviews; making them required is a separate setting.** From the same page, after required reviews are enabled.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git ls-remote origin` | Lists every ref on the server, including `refs/pull/*` |
| `git fetch origin pull/<n>/head:<branch>` | Fetches a pull request's ref into a local branch |
| `git for-each-ref refs/pull` | Lists pull refs you hold locally |
| `git config receive.hideRefs <prefix>` | Server: refuses pushes under the prefix |
| `git config receive.denyNonFastForwards true` | Server: refuses non-fast-forward pushes |
| `git config receive.denyDeletes true` | Server: refuses ref deletion |
| `gh pr create --draft` | Opens a draft pull request (documentation-based) |
| `gh pr ready <n>` | Marks a draft ready (`--undo` converts back) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git branch -r` shows no pull request | A default clone fetches `refs/heads/*` only | `git fetch origin pull/<n>/head:<branch>` |
| `fatal: couldn't find remote ref pull/<n>/head` | The server has no such ref (wrong number or remote) | `git ls-remote origin` to see what it has |
| `! [remote rejected] ... (deny updating a hidden ref)` | The server hides that namespace | Push to a branch instead |
| `! [remote rejected] main -> main (non-fast-forward)` with `remote: error: denying non-fast-forward` | The server refuses non-fast-forward pushes, even with a force flag | `git pull --no-rebase --no-edit`, then a plain push |
| `! [remote rejected] ... (deletion prohibited)` | The server refuses deletions | Ask whoever runs the server |
| A `CODEOWNERS` pattern seems ignored | A later matching line wins (documentation-based) | Put general lines first, specific lines last |
| Owners were not asked to review a draft | Drafts do not request owners until marked ready (documentation-based) | Mark it ready |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/19-pull-requests/src/break-fix
cd ~/git-mastery-labs/19-pull-requests/src/break-fix
git init -q --bare -b main remote.git
git init -q -b main seed
git -C seed config user.name "demoit"
git -C seed config user.email "demoit@lab.local"
cd seed
echo "base" > app.js
git add -A
git commit -q -m "Initial project structure"
git push -q ../remote.git main
git switch -q -c feature/x
echo "x" > x.js
git add -A
git commit -q -m "Add feature x"
git push -q ../remote.git feature/x
cd ..
git -C remote.git update-ref refs/pull/1/head feature/x
git clone -q remote.git dev
git -C dev config user.name "demoit"
git -C dev config user.email "demoit@lab.local"
cd dev
```

Now run each broken command, diagnose the error or unexpected output from
the output alone, and fix it. No looking anything up.

```bash
# Command 1 — look for the pull request among the branches
git branch -r
git log --oneline origin/pull/1/head

# Command 2 — fetch it, then push a change back into it
git fetch -q origin pull/1/head:pr-1
git switch -q pr-1
echo "review fix" >> x.js
git commit -q -am "Review fix"
git -C ../remote.git config receive.hideRefs refs/pull
git push origin HEAD:refs/pull/1/head

# Command 3 — force an amended commit past a protected server
git -C ../remote.git config receive.denyNonFastForwards true
git switch -q main
git commit -q --amend -m "Initial project (amended)"
git push --force-with-lease origin main

# Command 4 — fetch a pull request that does not exist
git fetch origin pull/9/head:pr-9
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — looking for the pull request among the branches**

`git branch -r` lists `origin/feature/x` and `origin/main` and no pull
request. The second command stops:
```
fatal: ambiguous argument 'origin/pull/1/head': unknown revision or path not in the working tree.
```
The default fetch rule copies `refs/heads/*` only, so `refs/pull/1/head` is
not in your clone.

Fix: `git fetch origin pull/1/head:pr-1` (Command 2 starts with it).

---

**Error 2 — pushing back into the pull request's ref**

```
 ! [remote rejected] HEAD -> refs/pull/1/head (deny updating a hidden ref)
```
The server hides `refs/pull`. The fetch worked; the push into the
namespace did not.

Fix: push your change to a branch
(`git push origin HEAD:refs/heads/review-fix`). On GitHub, push to the pull
request's own head branch.

---

**Error 3 — a force past a server that refuses it**

```
remote: error: denying non-fast-forward refs/heads/main (you should pull first)
 ! [remote rejected] main -> main (non-fast-forward)
```
The lease is a check your clone makes, and the server's setting applies to
every push.

Fix: undo the amend (`git reset -q --hard origin/main`) and push new commits
on top instead of rewriting a pushed one.

---

**Error 4 — fetching a pull request that is not there**

```
fatal: couldn't find remote ref pull/9/head
```
Not a bug: the server has no such ref.

Fix: `git ls-remote origin` to see which refs exist.

</details>

---

## Interview Prep

**Q1. Is a pull request a Git thing or a GitHub thing?**
GitHub. It is a record pointing at a branch, with review state around it. The one place it appears inside Git is a ref under `refs/pull/` that you fetch by name (Try it 1).

**Q2. How would you look at a colleague's pull request on your own machine?**
`git fetch origin pull/<n>/head:<branch>` (Try it 1) or `gh pr checkout <n>`. A default clone does not hold the ref, which is why the fetch must name it.

**Q3. A team says "we disallow force pushes", yet a developer's `--force-with-lease` is refused. What is enforcing that?**
The server. Try it 2 shows the plain-Git version: with `receive.denyNonFastForwards` the server refuses `--force` and `--force-with-lease` alike. Demo 18's lease protects you from a stale picture; it is not what stops the rewrite. On GitHub the equivalent is a branch protection or ruleset setting (documentation-based).

**Q4. In `CODEOWNERS`, `/src/web/` is listed before `*`. Who owns a file under `/src/web/`?**
The owner on the `*` line, because the last matching pattern takes the most precedence (GitHub's "About code owners"). Put general lines first and specific lines last.

---

## What's Next

**Next: Demo 20 — Resolving Conflicts During Pull.**
Demo 20 is expected to cover a conflict raised by `git pull`, `git pull
--rebase` as the alternative to a merge, and `git rerere`. Demo 20 has not
been reviewed yet, so this description of it is unchecked.

---

## References

| Topic | Resource |
|---|---|
| About code owners | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners |
| About pull requests | https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests |
| Checking out pull requests locally | https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/checking-out-pull-requests-locally |
| About rulesets | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets |
| `git config` (`receive.*`) | https://git-scm.com/docs/git-config |
| `gh pr` manual | https://cli.github.com/manual/gh_pr |

---

## Appendix — Anki Cards

**19-pull-requests-anki.csv:**

```
#deck:git-mastery-labs::Section 5 - Remotes & Collaboration::19-pull-requests
#separator:Comma
#columns:Front,Back,Tags
"Is a pull request a Git object?","No. It is a GitHub record (title, description, base and head branch, review state) that points at a branch. The branch and commits exist from the push.","demo19 pull-request not-a-git-object"
"How do you fetch pull request 7's branch into a local branch pr-7?","git fetch origin pull/7/head:pr-7. A default clone's fetch rule copies refs/heads/* only, so the ref must be named.","demo19 refs-pull fetch"
"What does git ls-remote origin show that git branch -r does not?","Every ref on the server, including refs/pull/<n>/head. git branch -r lists only your remote-tracking branches.","demo19 ls-remote refs-pull"
"What does a server setting receive.hideRefs refs/pull do?","Pushes to refs under that prefix are refused: '! [remote rejected] HEAD -> refs/pull/1/head (deny updating a hidden ref)'. Other branches are unaffected.","demo19 hideRefs read-only"
"What does receive.denyNonFastForwards true do to git push --force and --force-with-lease?","The server refuses both: 'remote: error: denying non-fast-forward refs/heads/main' and '(non-fast-forward)'. An ordinary fast-forward push still works.","demo19 denyNonFastForwards force-push"
"Why does Demo 18's lease not stop a server-enforced force-push block?","The lease is a check your own clone makes against its origin/<branch>. A server setting applies to every push whatever flags it carries.","demo19 lease server-side"
"What does receive.denyDeletes true do?","The server refuses deleting a ref: '! [remote rejected] feature/x (deletion prohibited)'.","demo19 denyDeletes"
"Where does GitHub look for CODEOWNERS, and which file is used if several exist?","In .github/, the repository root or docs/, searched in that order; the first found is used (GitHub's About code owners).","demo19 codeowners location"
"In CODEOWNERS, which matching line applies when several match a path?","The last matching pattern takes the most precedence, so write general lines first and specific lines last.","demo19 codeowners last-match"
"How do you list several owners for one CODEOWNERS pattern?","On the same line. Split across lines, the pattern matches only the last owner mentioned (GitHub's About code owners).","demo19 codeowners owners-same-line"
"Does a CODEOWNERS file alone make owner approval a requirement?","No. It requests reviews. Requiring approval from a code owner is a separate setting an administrator enables on top of required reviews (GitHub's About code owners).","demo19 codeowners enforcement"
"When are code owners requested for a pull request that started as a draft?","Not while it is a draft. Marking it ready for review requests them (GitHub's pages). gh pr ready <n> marks it ready; --undo converts it back to a draft.","demo19 draft ready codeowners"
```

---

## Appendix — Quiz

**19-pull-requests-quiz.md:**

````markdown
# Quiz — Demo 19: Pull Requests: Full Workflow

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 20.

---

**Q1.** Is a pull request a Git object like a commit or a tag?

- A) No: it is a GitHub record that points at a branch
- B) Yes: a special kind of tag
- C) Yes: it is stored in `.git/objects/`
- D) Yes: a special kind of branch

<details>
<summary>Answer</summary>

**A** — Part 1. The branch and commits exist from the push.

</details>

---

**Q2.** Which command fetches pull request 7's branch into a local branch
`pr-7`?

- A) `git clone pull/7`
- B) `git pull origin pr-7`
- C) `git fetch origin pull/7/head:pr-7`
- D) `git checkout pull/7`

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 2.

</details>

---

**Q3.** Does a default clone hold `refs/pull/*` refs?

- A) Yes, every clone fetches them
- B) No: its fetch rule copies `refs/heads/*` only
- C) Only after `git pull`
- D) Only for the checked-out branch

<details>
<summary>Answer</summary>

**B** — Try it 1, Baseline and Task 1.

</details>

---

**Q4.** The server has `receive.hideRefs refs/pull`. What does a push to
`refs/pull/1/head` print?

- A) Nothing: it is accepted
- B) `(fetch first)`
- C) `(stale info)`
- D) `! [remote rejected] ... (deny updating a hidden ref)`

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 3.

</details>

---

**Q5.** With `receive.denyNonFastForwards true` on the server, which push
is refused?

- A) An ordinary push that adds a commit
- B) `git push --force` of an amended, already-pushed commit
- C) A first push of a new branch
- D) `git fetch`

<details>
<summary>Answer</summary>

**B** — Try it 2, Tasks 2 and 5: the force is refused, and the ordinary
push is accepted.

</details>

---

**Q6.** Why is `--force-with-lease` also refused in that situation?

- A) The rule is on the server, so it applies whichever flag the push carries
- B) The lease only works on tags
- C) The lease was stale
- D) Git forbids `--force-with-lease` on `main`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 3. The lease is a check in your clone.

</details>

---

**Q7.** What does `receive.denyDeletes true` do to
`git push origin --delete feature/x`?

- A) It deletes the branch and keeps a backup
- B) It asks for confirmation
- C) It deletes only the local copy
- D) The server refuses: `(deletion prohibited)`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 4.

</details>

---

**Q8.** In a `CODEOWNERS` file, `/src/web/ @web-team` is written first and
`* @platform-team` after it. Who owns a file under `/src/web/`?

- A) `@web-team`
- B) Both teams
- C) `@platform-team`: the last matching pattern takes the most precedence
- D) Neither

<details>
<summary>Answer</summary>

**C** — GitHub's "About code owners" (documentation-based).

</details>

---

**Q9.** `@alice` is on one `CODEOWNERS` line for `*.sql` and `@bob` on the
next line for the same pattern. Who is matched?

- A) Both
- B) Neither
- C) Whoever pushed last
- D) Only `@bob`, the last owner mentioned

<details>
<summary>Answer</summary>

**D** — owners for one pattern belong on the same line (GitHub's "About code
owners", documentation-based).

</details>

---

**Q10.** What does `gh pr ready 123 --undo` do?

- A) Converts pull request 123 back to a draft
- B) Closes pull request 123
- C) Merges pull request 123
- D) Deletes the branch

<details>
<summary>Answer</summary>

**A** — from `gh pr ready --help` (gh 2.89.0); not run against a repository.

</details>

---

**Q11.** Where does GitHub look for a `CODEOWNERS` file?

- A) Only the repository root
- B) Only `.github/`
- C) `.github/`, the root, then `docs/`; the first found is used
- D) Any folder, all files merged

<details>
<summary>Answer</summary>

**C** — GitHub's "About code owners" (documentation-based).

</details>

---

**Q12.** Does a `CODEOWNERS` file alone make owner approval a requirement
for merging?

- A) Yes, once the file exists
- B) No: it requests reviews; requiring owner approval is a separate setting
- C) Only for private repositories
- D) Only for squash merges

<details>
<summary>Answer</summary>

**B** — GitHub's "About code owners" (documentation-based).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 20 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````