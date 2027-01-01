# Demo 05 — Commits & The Three-Area Model

## Overview

In Demo 04 you built tree objects two different ways — with `git mktree`
by hand, and with `git write-tree` from a populated index — and ended with a verified root
tree hash. The tree exists, but nothing in Git points to it yet. A commit is the
object that gives a tree permanence: it records who created it, when, why, and
what came before it.

In this demo you build commit objects manually using plumbing commands, then
switch to `git commit` and observe exactly what it does. By the end you will
understand what HEAD and branch refs are, how parent pointers create the commit
chain, and why author and committer are two different fields.

**How to use the labs.** Every command block assumes your terminal is
open in this demo's folder — the folder that holds this README — and uses
only relative paths. The walkthrough in Part 6 is the continuous lab. The
**Try it** blocks in Parts 2 and 5 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder under `src/`, so you can
do any of them, in any order, before or after the walkthrough. In a Try it,
lines that start with `#` show the output you should see; they are not
commands, so skip them if your shell does not accept them when you paste.

**What this demo covers:**

- What a ref is: a name that maps to a hash, and where Git stores it
- Commit objects — structure, fields, and what each field stores
- `git commit-tree` — creating commit objects from tree hashes
- Root commit — the first commit with no parent pointer
- Parent pointers — how the commit chain is built
- `git cat-file -p` on commit objects — reading every field
- `git commit` (porcelain) — what it does internally, step by step
- HEAD and branch refs — what they are and where they live on disk
- Author vs committer — when they differ and why it matters
- `git log` — surface-level introduction to traverse the commit chain
- The three areas after a commit — HEAD, the index and the working
  directory in agreement

> **Checkpoint note:** This demo has two halves. Parts 1–4 are concepts —
> the commit object, HEAD and branch refs, author vs committer, and what
> happens to existing objects when you commit again. Parts 5–6 are
> hands-on — the commands, then a walkthrough that builds a history by
> hand. A checkpoint after Part 4 marks a natural place to stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 04 complete | Tree objects and staging area understood | `git cat-file -t <any-hash>` works |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 05 uses its own isolated repository — `src/demo-app/`.
> It does not depend on any repo from a previous demo.
> The demo's setup step creates and stages the project files before any
> commit work begins.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Commit object | What a commit stores, what it does NOT store, why it is immutable |
| Root commit | First commit — no parent field; what makes it special |
| Parent pointers | How commits form a chain; why each commit has exactly one parent in a linear history |
| `git commit-tree` | Plumbing command that creates a commit object from a tree hash |
| `git commit` | What the porcelain command does internally in five steps |
| HEAD | What HEAD is, where it lives on disk, what it contains |
| Ref | A name that maps to a hash or to another name, stored as one small file per name under `.git/refs/` (`HEAD` is a symbolic ref); its history is the reflog (Demo 09) |
| Branch ref | What a branch is in Git's model — a file containing a commit hash |
| Detached HEAD | What it means, when it happens, forward pointer to Demo 11 |
| Author vs committer | When they are the same, when they differ, and which commands change each |
| `git log` | Surface-level traversal of the commit chain; depth coverage in Demo 07 |
| Three areas in sync | Why HEAD, the index and the working directory agree right after a commit, and how to check it |

---

## Directory Structure

```
05-commits-three-area-model/
├── README.md                              # this file
├── 05-commits-three-area-model-anki.csv   # Anki flashcard deck
├── 05-commits-three-area-model-quiz.md    # standalone quiz
└── src/
    ├── demo-app/                          # isolated repo for this demo
    ├── break-fix/                         # Break-Fix (created when run)
    └── try-it/                            # Try-it labs (created when run)
```

```
# .gitignore entries for this demo
src/demo-app/
src/break-fix/
src/try-it/
```

> Both `src/demo-app/` and `src/break-fix/` have their own `git init`.
> They are completely independent of each other and of all previous demos.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 04.*

1. You run `git add src/app.js`. Name the two things Git does internally —
   one involving `.git/objects/`, one involving `.git/index`.
2. What is the difference between `git diff` and `git diff --cached`?
   Give one concrete use case for each.
3. You stage `config.txt`, then edit it again without running `git add`.
   `git status` shows `config.txt` in both "Changes to be committed" and
   "Changes not staged for commit". Why does this happen?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `git add` does two things: it computes the SHA-1 hash of the file content (with blob header) and writes a compressed blob object to `.git/objects/` — this is the permanent content storage. It then updates `.git/index` with an entry recording the filename, permissions, blob hash, and file timestamps (mtime, ctime). The blob is created on `git add`, not on `git commit`.

**2.** `git diff` compares the working directory against the index — it shows changes you have made since your last `git add` that are not yet staged. Use it before `git add` to review what you are about to stage. `git diff --cached` compares the index against the last commit — it shows exactly what will go into the next `git commit`. Use it before `git commit` to confirm what you are about to record.

**3.** The index holds the snapshot from the last `git add` — the version of `config.txt` as it was when you staged it. The working directory now has a newer version (the edited one). Git tracks both independently. "Changes to be committed" = what is in the index. "Changes not staged" = what differs between the working directory and the index. Run `git add config.txt` again to update the staged version.

</details>

---

## Part 1 — The Commit Object

### What a commit object stores

A commit object is stored as a compressed object of type `commit` in
`.git/objects/`. Its content is plain text with these fields (signed
commits add an extra signature header, covered later in the series):

**A real-life picture first.** A commit is like a labelled photo of the
whole filing cabinet, with a note saying which photo came just before it.
The box below is the real thing; Demo 02 (Part 3) shows the same format as
a FORMAT and an EXAMPLE side by side.

```
┌──────────────────────────────────────────────────────────────────┐
│  COMMIT OBJECT                                                   │
│                                                                  │
│  tree      <sha1>        hash of the root tree this commit       │
│                          points to                               │
│                                                                  │
│  parent    <sha1>        hash of the parent commit               │
│                          (absent in the root commit only)        │
│                                                                  │
│  author    name email    who wrote the change                    │
│            timestamp     Unix timestamp + timezone offset        │
│                                                                  │
│  committer name email    who created this commit object          │
│            timestamp     (same as author on local commits;       │
│                           differs after rebase/cherry-pick)      │
│                                                                  │
│  <blank line>                                                    │
│                                                                  │
│  commit message          first line = subject                    │
│                          blank line = separator                  │
│                          remaining lines = body (optional)       │
└──────────────────────────────────────────────────────────────────┘
```

**What a commit does NOT store:**

- File contents — those are in blob objects
- Directory structure — that is in tree objects
- A diff or patch — Git computes diffs on demand by comparing trees
- The branch name — branches point to commits, not the other way around
- Anything mutable — once written, a commit object never changes

### Why the commit hash changes if anything changes

The SHA-1 hash of a commit is computed from all of its fields: tree hash,
parent hash, author, committer, timestamp, and message. Change any one
field — even the timestamp by one second — and the commit gets a completely
different hash.

This is why `git rebase` produces new commits even when the file changes
are identical. Rebase is an operation that replays a sequence of commits
onto a different base — it creates brand new commit objects with the same
author and message but a different parent hash and a new committer
timestamp. Because the parent and committer fields change, every rebased
commit gets a new SHA-1 hash, even if the files inside are byte-for-byte
identical to the originals.

**A common misconception worth heading off now:** the *tree* is not
reliably the same after a rebase, even though the file this commit itself
touched didn't change. A commit's tree hash reflects the entire project
state, not just the one file — if the new base has different content
anywhere (even in files this commit never touched), the resulting root
tree differs from the original too. `parent` and `committer` reliably
change on every rebase; `tree` only stays identical in the degenerate case
where the new base is content-identical to the old one everywhere. The
original commits are not modified — they remain in `.git/objects/`, and
the reflog still records them, so `git gc` does not prune them straight
away (Demo 03 and Demo 09 explain the windows). Rebase is covered in full
in Demo 15, and cherry-pick in Demo 16.

### The root commit

The very first commit in a repository has no parent. It is the only commit
where the `parent` line is absent. Every other commit has at least one parent
(merge commits have two or more; Demo 13). The root commit is the anchor of the entire
chain.

---

## Part 2 — HEAD and Branch Refs

### What a ref is

Before HEAD and branches, one word needs a definition. A **ref** is a
name that maps to a hash, or to another name. Nothing more. A branch, a
tag, `HEAD` and the stash (`refs/stash`) are all refs: Git keeps every
name it has in the same way.

**A real-life picture first.** A ref is a contact in a phone book: a name
next to a number. The number (the hash) never changes; the entry is what
you edit when the person moves. The files and commands below are the
real thing.

**Where it is stored.** Each ref is one small file under `.git/refs/`
whose content is 40 hex characters and a newline. `.git/refs/heads/main`
is the branch `main`; a tag `v1.0.0` would be `.git/refs/tags/v1.0.0`.
`HEAD` is a **symbolic ref**: its file, `.git/HEAD`, holds not a hash but
the name of another ref, `ref: refs/heads/main`. In a repository with no
commit yet, `HEAD` names a branch that does not exist, so there is
nothing to resolve.

> **Try it 1 — a repository with no commit has no refs** · about 3 minutes
>
> A new empty repository made with `git init -b main`, and no commit. `git
> rev-parse` is introduced in Part 5. Long output lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> ```
>
> **Task 1 — look for refs**
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git show-ref
> echo $?
> # 1
> find .git/refs -type f
> # (prints nothing: no ref file exists)
> git rev-parse HEAD
> # fatal: ambiguous argument 'HEAD': unknown revision or path not in
> #  the working tree.
> # Use '--' to separate paths from revisions, like this:
> # 'git <command> [<revision>...] -- [<file>...]'
> # HEAD
> git log
> # fatal: your current branch 'main' does not have any commits yet
> ```
>
> *Shows:* `HEAD` already names `refs/heads/main`, but that branch is not
> there yet, so `show-ref` finds nothing (it prints nothing and exits 1), no
> ref file exists, and `rev-parse` and `git log` cannot turn `HEAD` into a
> commit. The first commit creates the branch file. `git show-ref` is taught
> in Demo 11b.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** A repository with no commit has `HEAD` naming a branch that does not exist: there are no ref files, so nothing resolves. The first commit creates the branch file.

**Why plain files.** Names are what people type, and hashes never change,
so something mutable has to map one to the other. One small file per
name makes moving a branch a single small write and lets you inspect any
loose ref with `cat`. It also lets Git guard each update with a lock
file: while `<name>.lock` exists, a second update of that ref is refused
(the lock-file unit below). The price is many tiny files, which is why Git
can pack them into one; Demo 11b shows how.

**How refs are used.** Resolving a name gives its hash
(`git rev-parse main`). Moving a ref writes a new hash into its file:
`git update-ref`, introduced in Part 5, does it directly, and
`git commit` does it for the current branch (see "What a branch is"
below). `git symbolic-ref HEAD` prints the ref that `HEAD` names; Demo 11b
teaches it. A ref holds only its **current** value. Where it pointed
before is its **reflog**, a separate file under `.git/logs/` that
Demo 09 teaches.

> **Try it 2 — a branch is a file; `HEAD` names it** · about 4 minutes
>
> One empty commit on `main`, made with a pinned date so its hash is the same
> on every machine. `git commit` is introduced in Part 5; `git update-ref` and
> `git rev-parse` are introduced later in this Part. Here they only make and
> read a commit and a second ref.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> at 2024-01-01T09:00:00+0000 git commit -q --allow-empty -m first
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> git log --oneline
> # a8a161f first
> ```
>
> **Task 1 — read the refs**
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> cat .git/refs/heads/main
> # a8a161f455a8614503fc551f78cfbf70c8b1d15b
> git rev-parse HEAD
> # a8a161f455a8614503fc551f78cfbf70c8b1d15b
> find .git/refs -type f
> # .git/refs/heads/main
> ```
>
> *Shows:* `HEAD` holds a name; the branch file holds the commit hash. Exactly
> one ref file exists.
>
> **Task 2 — add and delete a second ref**
>
> ```bash
> git update-ref refs/heads/demo HEAD
> cat .git/refs/heads/demo
> # a8a161f455a8614503fc551f78cfbf70c8b1d15b
> find .git/refs -type f | LC_ALL=C sort
> # .git/refs/heads/demo
> # .git/refs/heads/main
> git update-ref -d refs/heads/demo
> ls .git/refs/heads
> # main
> git log --oneline
> # a8a161f first
> ```
>
> *Shows:* two ref files hold the same 40-hex hash: two names for one commit.
> Deleting the second ref removes only its file; the commit and `main` are
> untouched.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** A branch is a file holding one hash, and `HEAD` holds a name. Adding or deleting a ref adds or removes only that ref's file.

> **Try it 3 — a lock file stops a ref update** · about 3 minutes
>
> The same one-commit repository. A leftover lock file stands in for another
> Git process. The real message continues with advice about removing a crashed
> process's file; it is wrapped here. Long output lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> at 2024-01-01T09:00:00+0000 git commit -q --allow-empty -m first
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> git log --oneline
> # a8a161f first
> ```
>
> **Task 1 — make a lock and update the ref**
>
> ```bash
> touch .git/refs/heads/main.lock
> git update-ref refs/heads/main HEAD
> # fatal: update_ref failed for ref 'refs/heads/main': cannot lock
> #  ref 'refs/heads/main': Unable to create
> #  '/home/you/src/try-it/.git/refs/heads/main.lock': File exists.
> #
> # Another git process seems to be running in this repository, or the
> #  lock file may be stale
> ls .git/refs/heads
> # main
> # main.lock
> rm .git/refs/heads/main.lock
> git update-ref refs/heads/main HEAD; echo $?
> # 0
> ```
>
> *Shows:* Git creates `<name>.lock` while it updates a ref, and refuses
> another update while that file exists. Once the leftover file is removed the
> update works (exit status 0). Remove a leftover file only when no Git
> process is running.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** Git writes `<name>.lock` while it updates a ref and refuses a second update while the file exists. A leftover lock is removed by hand, once no Git process is running.

### What HEAD is

HEAD is your current position in the repository. It is a file at
`.git/HEAD` and it tells Git two things at once: which branch you are
on, and therefore which commit is the current one. HEAD always points
to the current branch — not to a commit directly — in normal operation.

**A real-life picture first.** A branch is a bookmark in the book of
history, and HEAD is the sticky note saying which bookmark you are
reading from. The box and paragraphs below show the real files.

```
┌──────────────────────────────────────────────────────────────────┐
│  NORMAL STATE (attached HEAD)                                    │
│                                                                  │
│  .git/HEAD contains:  ref: refs/heads/main                       │
│                                                                  │
│  HEAD → refs/heads/main → <commit hash>                          │
│                                                                  │
│  Reading HEAD = follow the symbolic ref = read the branch ref    │
│               (a file; after gc, a packed-refs line: Demo 11b)   │
│               = get the current commit hash                      │
│                                                                  │
│  HEAD points to the CURRENT BRANCH.                              │
│  The current branch points to the LATEST COMMIT on that branch.  │
├──────────────────────────────────────────────────────────────────┤
│  DETACHED HEAD state                                             │
│                                                                  │
│  .git/HEAD contains:  <commit hash directly>                     │
│                                                                  │
│  This happens when you git checkout <hash> directly.             │
│  HEAD points to a commit, not a branch.                          │
│  New commits are created but no branch moves forward.            │
│  Covered in full in Demo 11 — HEAD & Detached HEAD State.        │
└──────────────────────────────────────────────────────────────────┘
```

### What a branch is

A branch in Git is a single text file in `.git/refs/heads/` containing
one commit hash — the hash of the **latest commit on that branch**.
Nothing more. This file is overwritten automatically every time a new
commit is made on that branch, always pointing to the most recent commit.

(After `git gc` — or `git pack-refs` — Git may move that value into
`.git/packed-refs`, one file that lists many refs. The branch still works
the same: `git rev-parse main` resolves it. This demo uses the plain
one-file-per-branch form throughout.)

When you run `git commit`, Git:

1. Creates the commit object
2. Reads the current branch name from `.git/HEAD`
3. Overwrites `.git/refs/heads/<branchname>` with the new commit hash

The branch "moves forward" by a single file overwrite — not by any
complex operation. This is why branches in Git are cheap to create and
switch between.

### Reading `HEAD`, `HEAD~1` and `HEAD^{tree}`

The Try it units and the walkthrough use a few short names for
commits and trees. Each one resolves to a hash:

| Expression | Means | Where it appears |
|---|---|---|
| `HEAD` | The commit the current branch points to | `git rev-parse HEAD` (Step 10) |
| `HEAD~1` | The first parent of HEAD — one step back along the chain (`HEAD~2` is two steps back) | `git rev-parse HEAD~1` (Part 5) |
| `HEAD^{tree}` | The root tree of HEAD's commit | `git rev-parse HEAD^{tree}` (Step 10) |

---

## Part 3 — Author vs Committer

**A real-life picture first.** The author is who wrote a letter; the
committer is who typed it up and filed it. On your own machine you do
both, so the two names match.

### When they are the same

On a normal `git commit` on your own machine, author and committer are
set from the same config values (`user.name`, `user.email`) and the same
timestamp. The two fields are identical in the commit object.

### When they differ

```
┌──────────────────────────────────────────────────────────────────┐
│  AUTHOR    = who wrote the change                                │
│  COMMITTER = who created this commit object                      │
│                                                                  │
│  They differ after:                                              │
│                                                                  │
│  git rebase    Author stays (original developer).                │
│                Committer = person running the rebase             │
│                Committer timestamp = now (rebase time)           │
│                                                                  │
│  git cherry-pick  Author stays (original developer).             │
│                   Committer = person cherry-picking              │
│                                                                  │
│  git am (apply patch)  Author = patch creator.                   │
│                        Committer = person applying the patch     │
│                                                                  │
│  Amending a commit     Author unchanged.                         │
│                        Committer = person amending + new time    │
└──────────────────────────────────────────────────────────────────┘
```

You will make the two fields differ in Step 11 of the walkthrough.

---

## Part 4 — What Happens to Existing Objects When You Commit Again

Suppose a repository already holds a two-commit chain — you build exactly
this in Part 6. This is the right moment to see what happens to objects
when a new commit is created on top of an existing one, and when files
are staged more than once before committing.

**Scenario 1 — a commit already exists, then `src/app.js` changes.** The
chain is `ROOT_COMMIT` (Commit A, tree `ROOT_TREE` with all the original
files) and `COMMIT_2` (Commit B, tree `TREE_2` with `README.md` changed).
Now you edit `src/app.js`, stage it, and commit:

```
BEFORE    ROOT_COMMIT (A) ◄── COMMIT_2 (B)                main → COMMIT_2
          tree ROOT_TREE      tree TREE_2
          parent (none)       parent ROOT_COMMIT

edit src/app.js, then: git add src/app.js, git commit

AFTER     ROOT_COMMIT (A) ◄── COMMIT_2 (B) ◄── COMMIT_C   main → COMMIT_C
          unchanged           unchanged        tree: root tree v3 (new)
                                               parent: COMMIT_2
          new objects: app.js blob → src/ tree → root tree → COMMIT_C
          reused as they were: .env.example, README.md and helpers.js
          blobs, and the utils/ tree
```

Commits are immutable. Creating Commit C modifies nothing that existed
before: `COMMIT_2` still points to `TREE_2` and `ROOT_COMMIT` still points
to `ROOT_TREE`, forever. New objects are created only on the changed path.

**Scenario 2 — `src/app.js` staged twice before a commit:**

```
BEFORE    index: src/app.js → Blob A (version 1, written by the first add)
          .git/objects/: Blob A

edit src/app.js again, then: git add src/app.js

AFTER     index: src/app.js → Blob B (version 2)
          .git/objects/: Blob A and Blob B
          Blob A is now referenced by nothing: no index entry, no commit
```

Blob A is still in `.git/objects/`: Git does not delete it at that
moment. It became unreachable when the second `git add` ran — not when
you eventually commit. It remains readable (`git cat-file -p
<Blob-A-hash>`) until `git gc` prunes it, which happens only once the
blob is older than `gc.pruneExpire` (default: 2 weeks). Demo 03 shows
this in a test run.

The general rule: an object becomes unreachable the moment nothing in
the index, any ref, or any commit points to it — independent of whether
a commit is involved.

> **Checkpoint:** Parts 1–4 cover the concepts — you can stop here and
> resume at Part 5 without losing anything. Parts 5–6 are hands-on: the
> commands, then the walkthrough.

---

## Part 5 — Command Introductions

Five commands are the subject of this demo. Each block below introduces
one command, and **Try it** units after it let you run it yourself on Git
2.56.1. The units use the identity `tryit` and pinned dates, so the hashes
you see are the hashes you get. The walkthrough in Part 6 uses the identity
`demoit`, so its commit hashes differ from the units'; tree and blob hashes
for the same file contents are the same in both. With another name, e-mail
or clock, commit hashes differ. Part 6 uses the commands in order.

### Command introduction — `git commit-tree`

```
NAME
  git commit-tree — create a commit object from a tree hash

SYNTAX
  git commit-tree <tree-hash> -m "<message>"                    root commit
  git commit-tree <tree-hash> -p <parent-hash> -m "<message>"   child commit

OPTIONS
  -m   commit message (use multiple -m flags for subject + body)
  -p   parent commit hash (omit for a root commit; use once per parent)

WHY
  git commit-tree records a tree as a named point in history — adding
  author, timestamp, message, and a parent chain that git log can
  traverse. You use it directly here to see exactly what git commit
  (porcelain) does internally in its third step, before relying on the
  porcelain to do it invisibly in Step 12.

PRECONDITION
  # Requires: a tree hash from git write-tree or git mktree. Without one
  #   it fails with "fatal: must give exactly one tree".
  # Requires: an author and committer identity, from git config
  #   user.name / user.email or the GIT_AUTHOR_* / GIT_COMMITTER_* env
  #   vars. Without one it fails with "Author identity unknown" (followed
  #   by instructions to run git config).

SCENARIOS
  Real life: stapling a dated cover note to a photo of the cabinet and
  numbering it after the previous photo.
  Root commit (the first commit, no parent): no -p flag; the commit has no
  parent line.
  Child commit (every later commit): -p is required. Omitting -p silently
  creates a second root commit, disconnected from the chain — no error,
  wrong result.
  Every git commit (porcelain) does the same work as its third step,
  after building the trees and reading the current parent from HEAD —
  internally, not by running this command.

WHAT IT DOES
  1. Reads the tree hash provided
  2. Reads the author name, email, and date (from the environment or git
     config) for the author field
  3. Reads the committer name, email, and date the same way
  4. Uses the current time if no date variables are set
  5. Writes a commit object to .git/objects/
  6. Prints the SHA-1 of the new commit object

  It does NOT update HEAD or any branch ref, and does NOT touch the index
  or working directory. The commit exists in .git/objects/ but nothing
  points to it yet.
```

> **Try it 4 — `git commit-tree`: a root commit, a child, a tag** · about 6 minutes
>
> Four demo files are staged and there is no commit. `git write-tree` (Demo
> 04) turns the index into a root tree; each commit is made with a pinned
> date, so the hashes match on every machine. `$RT` is the root tree and
> `$ROOT` the root commit.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir -p src/utils
> printf '%s\n' '# Demo App' \
>   'A sample Node.js application for Git Mastery Labs.' > README.md
> printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' > .env.example
> printf '%s\n' "const express = require('express');" \
>   'const app = express();' \
>   "app.listen(3000, () => console.log('Server started'));" > src/app.js
> printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' > src/utils/helpers.js
> git add -A
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> # A  .env.example
> # A  README.md
> # A  src/app.js
> # A  src/utils/helpers.js
> ```
>
> **Task 1 — make the root commit**
>
> ```bash
> RT=$(git write-tree)
> ROOT=$(at 2024-01-01T10:00:00+0000 \
>   git commit-tree $RT -m "Initial project structure")
> echo $ROOT
> # 7bd518fc382b03ee06a1f48557abebec4da7dd9c
> git cat-file -p $ROOT
> # tree 6dc762fc64c52f28faee1e409fb4f80c35d5ecac
> # author tryit <tryit@lab.local> 1704103200 +0000
> # committer tryit <tryit@lab.local> 1704103200 +0000
> #
> # Initial project structure
> cat .git/refs/heads/main 2>/dev/null || echo "no branch file yet"
> # no branch file yet
> git status -sb
> # ## No commits yet on main
> # A  .env.example
> # A  README.md
> # A  src/app.js
> # A  src/utils/helpers.js
> git cat-file --batch-all-objects --batch-check | wc -l
> # 8
> ```
>
> *Shows:* no `parent` line: that is what makes it the root commit. Author and
> committer are separate lines, each with a Unix timestamp and timezone. The
> commit is one new object, but no branch file exists and `git status` is
> unchanged: nothing points at the commit yet.
>
> **Task 2 — forget the tree**
>
> ```bash
> git commit-tree -m "Initial commit"
> # fatal: must give exactly one tree
> ```
>
> *Shows:* a commit needs exactly one tree.
>
> **Task 3 — make a child commit**
>
> ```bash
> echo "# updated README" > README.md
> git add README.md
> T2=$(git write-tree)
> C2=$(at 2024-01-01T11:00:00+0000 \
>   git commit-tree $T2 -p $ROOT -m "Update README")
> git cat-file -p $C2
> # tree e8588faf563fdc8986d638157a2afac5ec093b7c
> # parent 7bd518fc382b03ee06a1f48557abebec4da7dd9c
> # author tryit <tryit@lab.local> 1704106800 +0000
> # committer tryit <tryit@lab.local> 1704106800 +0000
> #
> # Update README
> git status -sb
> # ## No commits yet on main
> # A  .env.example
> # A  README.md
> # A  src/app.js
> # A  src/utils/helpers.js
> ```
>
> *Shows:* the child has a `parent` line, which is the root commit, and a new
> tree because `README.md` changed. Nothing points at either commit yet.
>
> **Task 4 — a tag object (optional)**
>
> ```bash
> { printf 'object %s\ntype commit\ntag v0.1\n' $ROOT; \
> printf 'tagger tryit <tryit@lab.local> 1704103200 +0000\n\nFirst tag\n'; } \
>   | git mktag
> # 120cff310f3e9daa9f2832bbe3b90ea84b7a3516
> ```
>
> *Shows:* `git mktag` writes the fourth object type, an annotated tag, from a
> tag body on stdin and prints its hash. It adds one object that nothing
> references. Annotated tags are taught in Demo 21a.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git commit-tree` only writes a commit object: no branch file, no index change, no working directory change. The commit stays invisible until a ref points at it.

---

### Command introduction — `git update-ref`

```
NAME
  git update-ref — safely update a ref (branch pointer) to a new commit hash

SYNTAX
  git update-ref <refname> <new-value>                  point a ref at a hash
  git update-ref <refname> <new-value> <old-value>      conditional update
  git update-ref -d <refname>                           delete a ref

OPTIONS
  <old-value>  optional third argument: the update succeeds only if the ref
               currently holds this value, and fails atomically otherwise
  -d           delete the ref instead of updating it

WHY
  After git commit-tree creates a commit object, nothing in Git points to
  it yet — it exists in .git/objects/ but the branch file is unchanged.
  git update-ref is the plumbing command that writes a commit hash into a
  ref file, making the branch point to the new commit. This is the step
  git commit (porcelain) performs automatically as its fourth internal
  step. You run it directly here to see that step explicitly.

PRECONDITION
  # Requires: a valid commit hash and a ref path.
  # Passing a bare name with no refs/ prefix (e.g. "main" instead of
  #   "refs/heads/main") does NOT produce an error —
  #   git update-ref silently accepts it and writes the hash into a file
  #   at that exact literal path (.git/main in this example), completely
  #   outside the refs/heads/ hierarchy git actually reads branches from.
  #   git log, git branch, and every porcelain command will silently
  #   ignore it — there is no warning that anything went wrong. Always
  #   use the full refs/heads/<name> path.
  # The ref file does not need to exist first — git update-ref creates it.

SCENARIOS
  Real life: moving the bookmark to the newest page of the book.
  Make a branch point to a new commit (the common case, after
  commit-tree): git update-ref refs/heads/main <commit-hash>
  Create a new branch at a specific commit:
  git update-ref refs/heads/feature <commit-hash>
  Conditional update in a script, to avoid races:
  git update-ref refs/heads/main <new-hash> <old-hash>
  Every git commit (porcelain) does the same work as its fourth step
  (internally, not by running this command).

WHAT IT DOES
  Writes <new-value> into the file at .git/<refname>, using exactly the
  path you give it — it does not validate or normalize the path against
  the refs/heads/ or refs/tags/ namespace. If the ref is a symbolic ref
  (e.g. HEAD → refs/heads/main), it follows it and writes to the final
  target, not to HEAD itself. It uses a lock file (.git/<refname>.lock) to
  prevent concurrent writes. On success the branch file contains the new
  commit hash. It does NOT change what HEAD points at — HEAD still names
  the same branch; only that branch file's content changes.
```

> **Try it 5 — `git update-ref`: full path and bare name** · about 4 minutes
>
> Four demo files are staged and a root commit exists, held in `$ROOT`.
> `.git/refs/heads/main` does not exist yet, so `git log` would fail.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir -p src/utils
> printf '%s\n' '# Demo App' \
>   'A sample Node.js application for Git Mastery Labs.' > README.md
> printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' > .env.example
> printf '%s\n' "const express = require('express');" \
>   'const app = express();' \
>   "app.listen(3000, () => console.log('Server started'));" > src/app.js
> printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' > src/utils/helpers.js
> git add -A
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> RT=$(git write-tree)
> ROOT=$(at 2024-01-01T10:00:00+0000 \
>   git commit-tree $RT -m "Initial project structure")
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> # A  .env.example
> # A  README.md
> # A  src/app.js
> # A  src/utils/helpers.js
> ```
>
> **Task 1 — make the branch real**
>
> ```bash
> git update-ref refs/heads/main $ROOT
> cat .git/refs/heads/main
> # 7bd518fc382b03ee06a1f48557abebec4da7dd9c
> git log --oneline
> # 7bd518f Initial project structure
> git status -sb
> # ## main
> ```
>
> *Shows:* the branch file now exists and holds the root commit, so `git log`
> works. The staged files are still staged: moving a ref does not touch the
> index or the working directory.
>
> **Task 2 — use a bare name**
>
> ```bash
> git update-ref main $ROOT
> echo $?
> # 0
> ls .git/main
> # .git/main
> git branch
> # * main
> ```
>
> *Shows:* no error and exit status `0`, but the hash landed in `.git/main`, a
> file Git's own commands never read: `git branch` lists only the real branch.
> Break-Fix Error 3 makes the same mistake.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git update-ref` writes a hash into the file you name and nothing else: with the full `refs/heads/` path it makes the branch real, with a bare name it makes a file no Git command reads.

> **Version note:** Git 2.43.0 and 2.56.1 both accept the bare name
> silently, so always pass the full `refs/heads/<name>` path yourself.

---

### Command introduction — `git rev-parse`

```
NAME
  git rev-parse — resolve a ref, symbolic ref, or revision expression to
                  its full SHA-1 hash

SYNTAX
  git rev-parse HEAD              resolve HEAD to its commit hash
  git rev-parse refs/heads/main   resolve a branch ref to its commit hash
  git rev-parse HEAD^{tree}       resolve HEAD's commit to its tree hash
  git rev-parse HEAD~1            resolve the first parent of HEAD
  git rev-parse --short HEAD      the abbreviated (short) hash

OPTIONS
  --short   print an abbreviated hash instead of all 40 characters
  ^{type}   suffix: dereference an object to the given type
            (e.g. ^{tree} takes a commit to its root tree)
  ~N        suffix: walk N steps up the parent chain

WHY
  Commands like git commit-tree require exact SHA-1 hashes. When writing
  scripts or inspecting state, you need to resolve symbolic names (HEAD,
  main, HEAD~1) to their underlying hashes. git rev-parse is the standard
  plumbing tool for this resolution.

PRECONDITION
  # Requires: a resolvable ref or expression (HEAD must point to a commit).
  # Fails with "fatal: ambiguous argument 'HEAD': unknown revision or path
  #   not in the working tree." if HEAD cannot be resolved (e.g. a brand
  #   new repo with no commits yet).

SCENARIOS
  Real life: asking "which page does the bookmark point at?" and getting
  the page number, not the bookmark's name.
  Get the current commit hash: git rev-parse HEAD
  Get the tree hash of the current commit: git rev-parse HEAD^{tree}
  Save state in a script before a potentially destructive operation:
    BEFORE=$(git rev-parse HEAD)
    git rebase main
    # if needed: git reset --hard $BEFORE

WHAT IT DOES
  Parses the given revision expression using Git's revision syntax,
  following symbolic refs (HEAD → refs/heads/main → hash) as needed, and
  prints the resolved SHA-1 on stdout. Read-only.
```

> **Try it 6 — `git rev-parse`: names to hashes** · about 4 minutes
>
> A two-commit history: a root commit and a child, with `main` on the child.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir -p src/utils
> printf '%s\n' '# Demo App' \
>   'A sample Node.js application for Git Mastery Labs.' > README.md
> printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' > .env.example
> printf '%s\n' "const express = require('express');" \
>   'const app = express();' \
>   "app.listen(3000, () => console.log('Server started'));" > src/app.js
> printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' > src/utils/helpers.js
> git add -A
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> RT=$(git write-tree)
> ROOT=$(at 2024-01-01T10:00:00+0000 \
>   git commit-tree $RT -m "Initial project structure")
> echo "# updated README" > README.md
> git add README.md
> T2=$(git write-tree)
> C2=$(at 2024-01-01T11:00:00+0000 \
>   git commit-tree $T2 -p $ROOT -m "Update README")
> git update-ref refs/heads/main $C2
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> git log --oneline
> # 24c6305 Update README
> # 7bd518f Initial project structure
> ```
>
> **Task 1 — resolve names**
>
> ```bash
> git rev-parse HEAD
> # 24c6305f90532b099111b89ebe038ae0786fab03
> git rev-parse HEAD^{tree}
> # e8588faf563fdc8986d638157a2afac5ec093b7c
> git rev-parse --short HEAD
> # 24c6305
> git rev-parse HEAD~1
> # 7bd518fc382b03ee06a1f48557abebec4da7dd9c
> echo $ROOT
> # 7bd518fc382b03ee06a1f48557abebec4da7dd9c
> git log --oneline
> # 24c6305 Update README
> # 7bd518f Initial project structure
> ```
>
> *Shows:* `HEAD^{tree}` is the tree of the commit you already know, and
> `HEAD~1` is its parent: the hash on the `parent` line. Resolving names
> changes nothing.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git rev-parse` only reads: it turns names (`HEAD`, `HEAD~1`, `HEAD^{tree}`) into hashes, and the history did not change.

---

### Command introduction — `git commit`

```
NAME
  git commit — record staged changes as a new commit object

SYNTAX
  git commit -m "<message>"          commit with an inline message
  git commit                         open the editor for the message
  git commit --amend                 replace the last commit (new hash)
  git commit --amend --no-edit       amend without changing the message

OPTIONS
  -m        commit message inline — skips the editor
  -a        stage all already-tracked modified files, then commit — skips
            a separate git add for files Git already knows about, but does
            NOT stage brand-new untracked files
  --amend   rewrite the last commit — its message and/or staged changes
            (the author is kept; Demo 08 covers amend, Demo 23a older history)

WHY
  git commit is the porcelain command that does, in one step, everything
  you did by hand in this demo. Knowing its five internal steps means any
  commit failure — at tree creation, parent lookup, object write, or ref
  update — is diagnosable from the message alone.

PRECONDITION
  # Requires: an author identity (git config user.name / user.email).
  #   Without one it fails with "Author identity unknown".
  # Requires: something staged. With nothing to commit it prints
  #   "nothing to commit, working tree clean" (or lists what is unstaged)
  #   and creates no commit.

SCENARIOS
  Real life: taking the photo of the cabinet and sticking it in the album
  with a note, in one motion.
  Every ordinary commit. git commit -a for quick commits of files Git
  already tracks. git commit --amend to fix the last commit's message or
  contents (a later demo covers when that is safe).

WHAT IT DOES INTERNALLY (five steps)
  1. Builds tree objects from the current index (the same work as
     git write-tree)
  2. Reads .git/HEAD → follows the ref to get the parent commit hash
  3. Creates a commit object (the same work as git commit-tree):
       tree = root tree from step 1
       parent = current HEAD commit (step 2)
       author/committer = git config user.name + user.email + timestamp
       message = from -m or the editor
  4. Writes the new commit hash to .git/refs/heads/<current branch>
     (the branch file is overwritten — this is how the branch "moves")
  5. Prints the short hash and subject line as confirmation

  git commit does this work itself: it does not run git write-tree or
  git commit-tree as separate programs (the GIT_TRACE=1 block below shows
  only git commit and, afterwards, git maintenance run --auto).

  Does NOT:
  - Touch the working directory
  - Change the index (it remains identical to the committed tree)
  - Delete any objects from .git/objects/
```

> **Try it 7 — `git commit`: with something staged, and without** · about 4 minutes
>
> One commit is made for you, then `README.md` gets a new line, which is
> staged. The commit is pinned to a date, so its hash is the same on every
> machine. The second `git commit` is not pinned because it creates nothing.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir -p src/utils
> printf '%s\n' '# Demo App' \
>   'A sample Node.js application for Git Mastery Labs.' > README.md
> printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' > .env.example
> printf '%s\n' "const express = require('express');" \
>   'const app = express();' \
>   "app.listen(3000, () => console.log('Server started'));" > src/app.js
> printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' > src/utils/helpers.js
> git add -A
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> at 2024-01-01T10:00:00+0000 git commit -q -m "Initial project structure"
> echo "Layout: src/ holds the code." >> README.md
> git add README.md
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> # M  README.md
> ```
>
> **Task 1 — commit, then commit again**
>
> ```bash
> at 2024-01-01T11:00:00+0000 git commit -m "Document src layout in README"
> # [main 35f5191] Document src layout in README
> #  1 file changed, 1 insertion(+)
> git commit -m "again"
> # On branch main
> # nothing to commit, working tree clean
> git log --oneline
> # 35f5191 Document src layout in README
> # 7bd518f Initial project structure
> git status -sb
> # ## main
> ```
>
> *Shows:* the first commit recorded the staged line and moved `main`; the
> second commit created nothing: there was nothing staged. The history has two
> commits and the working tree is clean.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** A commit records what is staged and moves the branch; with nothing staged it creates nothing.

> **Try it 8 — `git commit` runs no plumbing commands** · about 4 minutes
>
> A fresh repository with one file. `GIT_TRACE=1` makes Git print every
> command it runs. A small `clean` helper removes the leading timestamps, the
> path-dependent `start_command` line and extra spaces from the trace. The
> commit date is pinned. Long output lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> clean() { sed -E 's/^[0-9:.]+ +//; s/  +/ /g' \
>   | grep -v start_command; }
> echo hello > f
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> # ?? f
> ```
>
> **Task 1 — trace add and commit**
>
> ```bash
> GIT_TRACE=1 git add f 2>&1 | clean
> # git.c:506 trace: built-in: git add f
> GIT_TRACE=1 at 2024-01-01T10:00:00+0000 git commit -m first 2>&1 | clean
> # git.c:506 trace: built-in: git commit -m first
> # run-command.c:673 trace: run_command: git maintenance run --auto
> #  --no-quiet --detach
> # git.c:506 trace: built-in: git maintenance run --auto --no-quiet
> #  --detach
> # [main (root-commit) 24756e8] first
> #  1 file changed, 1 insertion(+)
> #  create mode 100644 f
> ```
>
> *Shows:* `git add` runs only itself, and `git commit` runs only itself, then
> `git maintenance run --auto`. Neither runs `git hash-object`, `git write-
> tree` or `git commit-tree`: both do that work internally.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git commit` and `git add` appear in the trace only as themselves: the plumbing work happens inside them.

> **Version note:** Git 2.43.0 prints the same lines without `--detach` on
> the maintenance command, with `git.c:463` and `run-command.c:659`.

### The three areas after `git commit`

Right after a commit nothing is waiting: the last commit, the index and
the files on disk describe the same project. Before the commit they did
not (Step 12's first `git status` listed `README.md` under `Changes to be
committed`, because the index was ahead of `HEAD`).

```
BEFORE    HEAD                   index                 working directory
          commit 792936b         (.git/index)          (files on disk)
          README.md (old)        README.md (new line)  README.md (new line)
          4 other files          same 4 files          same 4 files
          the index is ahead of HEAD: git status lists README.md
          under "Changes to be committed"

git commit -m "Document src layout in README"

AFTER     HEAD                   index                 working directory
          commit 4471eac         (.git/index)          (files on disk)
          README.md (new line)   README.md (new line)  README.md (new line)
          4 other files          same 4 files          same 4 files
          all three agree: git status prints
          "nothing to commit, working tree clean"
```

The four other files are `.env.example`, `alice-change.txt`,
`src/app.js` and `src/utils/helpers.js`.

| Area | Holds | After the Step 12 commit | How to check |
|---|---|---|---|
| HEAD | the last commit and the tree it points to | commit `4471eac`, tree `372cb0ac…` | `git rev-parse HEAD^{tree}` |
| Index | the next commit's tree, as flat paths | the same five paths and blob hashes | `git write-tree`, `git ls-files -s` |
| Working directory | the files on disk | the same five files | `git status` |

> **Try it 9 — the three areas agree after a commit** · about 4 minutes
>
> Four demo files are committed (pinned date), so `HEAD`, the index and the
> working directory describe one project.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir -p src/utils
> printf '%s\n' '# Demo App' \
>   'A sample Node.js application for Git Mastery Labs.' > README.md
> printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' > .env.example
> printf '%s\n' "const express = require('express');" \
>   'const app = express();' \
>   "app.listen(3000, () => console.log('Server started'));" > src/app.js
> printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' > src/utils/helpers.js
> git add -A
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> at 2024-01-01T10:00:00+0000 git commit -q -m "Initial project structure"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> ```
>
> **Task 1 — compare the areas**
>
> ```bash
> git rev-parse HEAD^{tree}
> # 6dc762fc64c52f28faee1e409fb4f80c35d5ecac
> git write-tree
> # 6dc762fc64c52f28faee1e409fb4f80c35d5ecac
> git ls-files -s
> # 100644 d93c602da85daf4849380c3c88280212fb040989 0
> #  .env.example
> # 100644 f7f3b240e113fd87dd5e7ce903d15f284aa5fde8 0       README.md
> # 100644 801f807cbccde81844ea1342111a1c28ddd06512 0       src/app.js
> # 100644 56bb1d1874e2e5d74f778d73507e1760919e284d 0
> #  src/utils/helpers.js
> git status
> # On branch main
> # nothing to commit, working tree clean
> ```
>
> *Shows:* `HEAD^{tree}` and `git write-tree` print the same hash, so `HEAD`
> and the index describe one tree; `git status` finds no difference between
> the index and the files. The commit moved `HEAD` to match the index and
> changed neither the index nor your files. (Demo 06 draws the transitions
> between these states.)
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** After a commit, `HEAD`, the index and the working directory describe the same tree: the commit moved `HEAD` to match the index.

---

### Command introduction — `git log`

```
NAME
  git log — show the commit history by traversing parent pointers

SYNTAX
  git log                  full log starting from HEAD
  git log --oneline        one line per commit: short hash + subject

OPTIONS
  --oneline   compact view: abbreviated hash and subject only
  (--graph, --all, --stat, --since, --author, --grep, -S, -G and more are
  covered in Demo 07 — Inspecting History: The Full Toolkit.)

WHY
  History in Git is the parent chain embedded in commit objects. git log
  makes that chain human-readable, so you can see what you built in this
  demo.

PRECONDITION
  # Requires: at least one commit on the current branch. With none it
  #   fails with "fatal: your current branch 'main' does not have any
  #   commits yet".

SCENARIOS
  Real life: flipping back through the album, one photo at a time,
  following each "came after" note.
  Check what a series of commits produced. Count commits with
  git log --oneline | wc -l. Confirm a commit made with plumbing is
  reachable from HEAD.

WHAT IT DOES
  Reads HEAD → follows the ref to the latest commit, reads that commit's
  parent field, and follows parent fields backward until the root commit
  (no parent). It prints each commit's hash, author, date, and message.
  git log is a traversal of the parent chain — nothing more. The chain is
  the history.
```

> **Try it 10 — `git log`: a history of four commits** · about 5 minutes
>
> Four commits, each adding one line to `README.md`, with pinned dates so the
> hashes and the date are the ones you get. If your terminal pages the output,
> press `q` to leave it.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there. Pasting it
> again, even from inside `try-it`, starts over. The first line clears any
> date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir -p src/utils
> printf '%s\n' '# Demo App' \
>   'A sample Node.js application for Git Mastery Labs.' > README.md
> printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' > .env.example
> printf '%s\n' "const express = require('express');" \
>   'const app = express();' \
>   "app.listen(3000, () => console.log('Server started'));" > src/app.js
> printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' > src/utils/helpers.js
> git add -A
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> c() { echo "$2" >> README.md && git add -A \
>   && at $1 git commit -q -m "$3"; }
> c 2024-01-01T10:00:00+0000 one "Initial project structure"
> c 2024-01-01T11:00:00+0000 two "Update README"
> c 2024-01-01T12:00:00+0000 three "Add a third line"
> c 2024-01-01T13:00:00+0000 four "Document src layout"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> ```
>
> **Task 1 — read the history**
>
> ```bash
> git log --oneline
> # d08d471 Document src layout
> # f65bcd9 Add a third line
> # 31552f2 Update README
> # 53332bd Initial project structure
> git log
> # commit d08d471b7cb7be3920eff6262202bb94b205c6fb
> # Author: tryit <tryit@lab.local>
> # Date:   Mon Jan 1 13:00:00 2024 +0000
> #
> #     Document src layout
> #
> # commit f65bcd95f37b4a700d0b0c4fbaf3931b90d02e52
> # Author: tryit <tryit@lab.local>
> # Date:   Mon Jan 1 12:00:00 2024 +0000
> #
> #     Add a third line
> #
> # commit 31552f20903306362a1791fd4f9275c925b39f69
> # Author: tryit <tryit@lab.local>
> # Date:   Mon Jan 1 11:00:00 2024 +0000
> #
> #     Update README
> #
> # commit 53332bd7350f7b418d91458b87a14c27868a2114
> # Author: tryit <tryit@lab.local>
> # Date:   Mon Jan 1 10:00:00 2024 +0000
> #
> #     Initial project structure
> git log --oneline | wc -l
> # 4
> ```
>
> *Shows:* newest first, one block per commit. In a terminal, Git also prints
> `(HEAD -> main)` after the top commit's hash. The count is the number of
> commits in the chain.
>
> ---
> *End of Try it 10. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git log` follows the parent chain from `HEAD`; its two formats show the same four commits.

---

## Part 6 — Walkthrough: Build a History by Hand

All steps run inside `src/demo-app/`. Steps 1–11 use plumbing commands;
Steps 12–14 switch to `git commit` and `git log`. After each step, the
**Expected** line says what you should see. Steps 3, 7, 11 and 12 pin the
author and committer identity and the dates, so every hash quoted here,
commits included, is the one you will get.

### Step 1 — Set up the demo repository

Open a terminal in this demo's folder (the one that holds this README).
Every path below is relative to it. First check that you are in the right
place:

```bash
ls README.md
```

**Expected:** `README.md`. If the shell says there is no such file, change
into this demo's folder first.

`git commit-tree` and `git commit` both need `user.name` and `user.email`,
so the second and third lines set them locally; local scope keeps this repo
self-contained. The files are the same `demo-app` project used in Demo 04,
for continuity.

```bash
mkdir -p src/demo-app && cd src/demo-app && git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

mkdir -p src/utils

cat > README.md << 'EOF'
# Demo App
A sample Node.js application for Git Mastery Labs.
EOF

cat > .env.example << 'EOF'
PORT=3000
DB_HOST=localhost
DB_NAME=demoapp
EOF

cat > src/app.js << 'EOF'
const express = require('express');
const app = express();
app.listen(3000, () => console.log('Server started'));
EOF

cat > src/utils/helpers.js << 'EOF'
function formatDate(d) { return d.toISOString(); }
module.exports = { formatDate };
EOF

git add -A
git ls-files -s
git log
```

> **Black-box command:** `git init` creates an empty repository. It is
> used here only to get one; the command is taught in Demo 02. `-b main`
> names the first branch, so this step does not depend on any setting of
> yours, and the `&&` chain stops at the first failure.

**Expected:** `git ls-files -s` lists four staged entries at stage `0` —
`.env.example`, `README.md`, `src/app.js`, `src/utils/helpers.js`. `git log`
fails with `fatal: your current branch 'main' does not have any commits
yet` — there are objects and a populated index, but no commits: this is
the root commit scenario. From here on you are inside `demo-app`.

### Step 2 — Write a tree from the current index

```bash
git cat-file --batch-all-objects --batch-check

ROOT_TREE=$(git write-tree)
echo "Root tree: $ROOT_TREE"

git cat-file --batch-all-objects --batch-check
git cat-file -p $ROOT_TREE
git cat-file -t $ROOT_TREE
```

**Expected:** the first listing shows only four `blob` lines — `git add -A`
wrote the blobs. The root tree hash is
`6dc762fc64c52f28faee1e409fb4f80c35d5ecac`. The second listing adds three
`tree` lines: `git write-tree` created one tree per directory level. `git
cat-file -p` shows `.env.example` and `README.md` as blobs and `src` as a
tree; the type is `tree`.

### Step 3 — Create the root commit (no parent)

Set the author and committer identity and the two dates through
environment variables. They override git config for this shell session
only, and make the identity and the timestamp explicit and visible in
the output. Both dates carry an explicit `+0000` offset, so the commit
hash is the same on every machine. Every committing step below repeats
the two date lines, so a terminal reopened mid-demo still reproduces the
hashes. (The dates are in 2024: do not use pinned dates to test
retention — a reflog entry carries the committer date, so `git gc` would
see it as old; see the clock note in Demo 03.)

There is no `-p` flag on the `git commit-tree` line: the root commit has
no parent.

```bash
export GIT_AUTHOR_NAME="demoit"
export GIT_AUTHOR_EMAIL="demoit@lab.local"
export GIT_COMMITTER_NAME="demoit"
export GIT_COMMITTER_EMAIL="demoit@lab.local"
export GIT_AUTHOR_DATE="2024-01-01T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-01T10:00:00+0000"

ROOT_COMMIT=$(git commit-tree $ROOT_TREE -m "Initial project structure")
echo "Root commit: $ROOT_COMMIT"
```

**Expected:** `a80fb298678e94e7ec510e81721bce5f43a3652d` — the same on every
machine, because the identity and both dates are pinned.

### Step 4 — Inspect the commit object

```bash
git cat-file --batch-all-objects --batch-check
git cat-file -p $ROOT_COMMIT
git cat-file -t $ROOT_COMMIT
git cat-file -s $ROOT_COMMIT
```

**Expected:** the listing now has eight objects: 4 blobs, 3 trees, and 1
`commit`. The commit shows a `tree` line equal to `$ROOT_TREE`, then
`author` and `committer` lines with name, email, a Unix timestamp, and
`+0000`, a blank line, and `Initial project structure`. There is no
`parent` line — that is what makes it the root commit; every commit you
create from here on will have one. The type is `commit`; the size is 176
bytes with the identity used here, and varies with the length of the name
and email.

### Step 5 — Check what points at the commit

```bash
cat .git/HEAD
cat .git/refs/heads/main
git log
```

**Expected:** `.git/HEAD` contains `ref: refs/heads/main`. The `cat` of the
branch file reports `No such file or directory` — the branch file does not
exist until a commit is recorded on the branch. `git log` still fails with
`does not have any commits yet`. The commit object is in `.git/objects/`,
but nothing points to it.

### Step 6 — Make the branch point to the root commit

```bash
git update-ref refs/heads/main $ROOT_COMMIT
cat .git/refs/heads/main
cat .git/HEAD
git log --oneline
```

**Expected:** the branch file now exists and contains the root commit's
hash. HEAD still contains `ref: refs/heads/main` — it names the branch,
not the commit. `git log --oneline` prints one line: the short hash
`a80fb29` and `Initial project structure`. `git log` can now traverse
from HEAD → main → `ROOT_COMMIT`.

### Step 7 — Change a file and create a child commit

```bash
echo "# updated README" > README.md
git add README.md

TREE_2=$(git write-tree)
echo "Root tree:  $ROOT_TREE"
echo "New tree:   $TREE_2"

export GIT_AUTHOR_DATE="2024-01-01T11:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-01T11:00:00+0000"
COMMIT_2=$(git commit-tree $TREE_2 -p $ROOT_COMMIT -m "Update README")
echo "Commit 2: $COMMIT_2"

git cat-file --batch-all-objects --batch-check
git fsck --unreachable
```

**Expected:** the two tree hashes differ, because the `README.md` blob
changed; `TREE_2` is `e8588faf563fdc8986d638157a2afac5ec093b7c`. The
listing has eleven objects: 5 blobs, 4 trees, and 2 commits. The original
`README.md` blob is still there — the root commit still uses it, so it is
not orphaned. Of the four trees, `utils/` and `src/` are reused unchanged;
the difference is the original root tree and the new root tree — only the
root changed, because `README.md` sits in the root. `git fsck
--unreachable` prints one line, `unreachable commit` followed by
`COMMIT_2`'s hash, `894f9095709cafdfeeb5976e6345a4bca7558634`: nothing
points to the new commit yet.

### Step 8 — Read the child commit and follow the chain

```bash
git cat-file -p $COMMIT_2
git cat-file -p <parent-hash>
```

Replace `<parent-hash>` with the hash on the `parent` line of the first
listing.

**Expected:** `COMMIT_2` shows a `tree` line equal to `$TREE_2`, a `parent`
line equal to `$ROOT_COMMIT`, the author and committer lines, and `Update
README`. Following the parent hash prints the root commit — its tree, no
`parent` line, and the first message.

### Step 9 — Move the branch to the new commit

```bash
git update-ref refs/heads/main $COMMIT_2
git log --oneline
cat .git/refs/heads/main
```

**Expected:** `git log --oneline` prints two lines, `Update README` then
`Initial project structure` — `git log` traverses the parent chain from
HEAD backward to the root. The branch file now holds `COMMIT_2`'s hash,
not the root commit's.

### Step 10 — Resolve HEAD to its commit and tree

```bash
cat .git/refs/heads/main
cat .git/HEAD
git rev-parse HEAD
git rev-parse HEAD^{tree}
ls .git/refs/heads/
```

**Expected:** the branch file and `git rev-parse HEAD` print the same
hash — `COMMIT_2`. `.git/HEAD` still contains `ref: refs/heads/main`.
`HEAD^{tree}` prints `$TREE_2`. `ls` lists one branch, `main`.

### Step 11 — Make author and committer differ

```bash
export GIT_AUTHOR_NAME="Alice Developer"
export GIT_AUTHOR_EMAIL="alice@example.com"
export GIT_COMMITTER_NAME="demoit"
export GIT_COMMITTER_EMAIL="demoit@lab.local"
export GIT_AUTHOR_DATE="2024-01-01T12:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-01T12:00:00+0000"

echo "authored by alice" > alice-change.txt
git add alice-change.txt
TREE_3=$(git write-tree)

COMMIT_3=$(git commit-tree $TREE_3 -p $COMMIT_2 \
  -m "Change by alice, committed by demo user")

git cat-file -p $COMMIT_3
cat .git/refs/heads/main

git update-ref refs/heads/main $COMMIT_3
cat .git/refs/heads/main
cat .git/HEAD

unset GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL
unset GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL
```

**Expected:** `git cat-file -p` shows a `parent` line equal to `$COMMIT_2`,
`author Alice Developer <alice@example.com> …` and `committer demoit
<demoit@lab.local> …` — the two fields differ. The first `cat` of the branch
file still shows `COMMIT_2`: the new commit object exists but the ref has
not moved. After `git update-ref` it shows `COMMIT_3`,
`792936b49dc2f3c4f46e2cc9d823612452c35c1f`. HEAD still says `ref:
refs/heads/main`. The last two lines reset the environment variables.

### Step 12 — Commit with the porcelain command

```bash
git config user.name
git config user.email

echo "src layout documented" >> README.md
git add README.md
git status
cat .git/refs/heads/main

export GIT_AUTHOR_DATE="2024-01-01T13:00:00+0000"
export GIT_COMMITTER_DATE="2024-01-01T13:00:00+0000"
git commit -m "Document src layout in README"

git status
git log --oneline
cat .git/refs/heads/main
```

> **Black-box command:** `git status` reports how the working directory,
> the index, and the last commit differ. It is used here only to read
> the state around the commit; the command is taught in Demo 03.

**Expected:** the two `git config` lines print `demoit` and
`demoit@lab.local`; `git commit` reads them for the author and committer
fields. The first `git status` says `On branch main` and lists `modified:
README.md` under `Changes to be committed`; the branch file shows
`COMMIT_3`. `git commit` prints `[main 4471eac] Document src layout
in README` and `1 file changed, 1 insertion(+)`. The second `git status`
says `nothing to commit, working tree clean`. `git log --oneline` lists
four commits, newest first. The branch file now holds the new commit's
hash — `git commit` overwrote it automatically; you did not run
`git update-ref`.

### Step 13 — Read the porcelain commit with plumbing

```bash
LATEST=$(git rev-parse HEAD)
git cat-file -p $LATEST
cat .git/refs/heads/main
```

**Expected:** the commit has a `tree` line, a `parent` line equal to
`$COMMIT_3`, `author` and `committer` lines that are both `demoit`,
and the message `Document src layout in README`. The branch file holds
the same hash as `$LATEST`.

### Step 14 — Traverse the commit chain with git log

```bash
git log
git log --oneline
git log --oneline | wc -l
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
```

**Expected:** the full log prints one block per commit, newest first,
each with `commit <hash>`, `Author:`, `Date:`, and the indented message
(in a terminal, `(HEAD -> main)` follows the top hash). The one-line
view lists the same four commits. The count is `4`. The last line
removes the pinned dates from your shell.

> **git log depth:** this demo covers enough `git log` to read the chain
> you just built. All flags — `--graph`, `--all`, `--stat`, `--since`,
> `--author`, `--grep`, `-S`, `-G` — are covered in full in Demo 07.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# READ COMMIT OBJECTS
# ─────────────────────────────────────────────────────
# print all fields of any object; confirm type = commit; size in bytes
git cat-file -p <hash>
git cat-file -t <hash>
git cat-file -s <hash>

# ─────────────────────────────────────────────────────
# CREATE COMMIT OBJECTS (plumbing)
# ─────────────────────────────────────────────────────
# tree from the index (prints the root hash); root commit (no parent);
#   child commit
git write-tree
git commit-tree <tree> -m "msg"
git commit-tree <tree> -p <hash> -m "msg"

# ─────────────────────────────────────────────────────
# INSPECT HEAD AND REFS
# ─────────────────────────────────────────────────────
# symbolic ref or hash; latest commit on main; resolve HEAD to its commit
#   hash and to its root tree hash; write a commit hash into a branch
cat .git/HEAD
cat .git/refs/heads/main
git rev-parse HEAD
git rev-parse HEAD^{tree}
git update-ref refs/heads/main <hash>

# ─────────────────────────────────────────────────────
# PORCELAIN COMMIT COMMANDS
# ─────────────────────────────────────────────────────
# stage → tree → commit → update branch; also stage already-tracked
#   modified files; replace the last commit; amend without changing the
#   message; list every ref; print the commands a commit runs; compare
#   HEAD, index and working directory
git commit -m "message"
git commit -a -m "message"
git commit --amend
git commit --amend --no-edit
git show-ref
GIT_TRACE=1 git commit -m "msg"
git status

# ─────────────────────────────────────────────────────
# TRAVERSE HISTORY
# ─────────────────────────────────────────────────────
# full history from HEAD; compact; count commits
git log
git log --oneline
git log --oneline | wc -l

# ─────────────────────────────────────────────────────
# ALL OBJECTS IN REPO
# ─────────────────────────────────────────────────────
# all objects: type + size
git cat-file --batch-all-objects --batch-check
```

---

## What You Learned

- ✅ Built a two-commit chain by hand with `git commit-tree` and
  `git update-ref`, and saw that a commit object exists but stays
  invisible to `git log` until a ref points at it
- ✅ Read every field of a commit object and confirmed that the missing
  `parent` line is what marks the root commit
- ✅ Saw that a branch is one file in `.git/refs/heads/` holding a commit
  hash, and that HEAD names the current branch rather than a commit
- ✅ Made author and committer differ in a live commit, the same pattern
  rebase, cherry-pick, and `git am` produce
- ✅ Ran `git commit` and matched its result to the five internal steps —
  it did what `write-tree`, `commit-tree`, and `update-ref` did by hand
- ✅ Defined a ref as a name that maps to a hash or to another name, read
  `.git/HEAD` and a branch file directly, and saw a lock file block a
  second update of the same ref
- ✅ Watched `git commit` under `GIT_TRACE=1` and saw that it runs no
  `git write-tree` and no `git commit-tree`: it does that work itself
- ✅ Checked that right after a commit HEAD, the index and the working
  directory agree, with `git rev-parse`, `git write-tree` and `git status`
- ✅ Walked the parent chain with `git log`, learning that history is
  nothing more than parent pointers embedded in commit objects

---

## Key Takeaways

1. **A commit object is a pointer to a tree, not a snapshot of files.** The commit stores the root tree hash, parent hash, author, committer, and message. File contents live in blob objects; directory structure lives in tree objects. `git cat-file -p <hash>` on a commit never shows file data — only these five fields.

2. **The root commit is the only commit with no parent field — every other commit has exactly one parent in a linear history.** The absence of the parent line is what Git uses to detect the end of the chain when traversing history. Creating a root commit requires `git commit-tree <tree> -m "msg"` with no `-p` flag.

3. **A branch is a file in `.git/refs/heads/` containing one commit hash.** When `git commit` runs, it overwrites that file with the new commit hash. There is no complex branch data structure — the branch "moves forward" by a single file write. (After `git gc`, Git may keep the same value in `.git/packed-refs` instead; `git rev-parse <branch>` works either way.) HEAD is a second file that records which branch you are on. `git update-ref` does not validate that a ref path is inside `refs/heads/` — passing a bare name like `main` silently writes a stray file (`.git/main`) that Git's own porcelain commands never look at (Git 2.56.1 and 2.43.0 accept it without an error).

4. **Author and committer are separate fields and they diverge during rebase, cherry-pick, and patch application.** Author = who wrote the change. Committer = who created the commit object. On a normal local commit they are identical. After rebase, author timestamps preserve the original work history; committer timestamps reflect when the rebase happened.

5. **`git commit` does five things in sequence: write-tree → read parent → commit-tree → update branch ref → print confirmation.** These are the same operations as `git write-tree`, `git commit-tree`, and `git update-ref`; `git commit` performs them itself rather than running those commands (the `GIT_TRACE=1` block in the `git commit` introduction shows only `git commit`). Understanding each step means you can diagnose any commit failure precisely — whether it fails at tree creation (index problem), commit creation (missing author identity), object write (permissions), or ref update (lock file conflict).

6. **`git log` traverses the parent chain backward from HEAD — it does not read a log file.** There is no separate history file in Git. History is the parent chain embedded in commit objects. `git log` follows parent pointers until it reaches a root commit. Full `git log` options are covered in Demo 07.

7. **After a porcelain commit, HEAD, the index and the working directory agree.** `git rev-parse HEAD^{tree}` and `git write-tree` print the same tree hash, and `git status` reports `nothing to commit, working tree clean`. Before the commit the index was ahead of HEAD (`Changes to be committed`); the commit moved HEAD to match the index and changed neither the index nor your files. Shown in Try it 9 (Part 5).

8. **A ref is a name that maps to a hash or to another name, stored as one small file per name.** `.git/refs/heads/main` holds 40 hex characters and a newline; `.git/HEAD` is a symbolic ref holding `ref: refs/heads/main`; `git commit` moves the current branch's ref; a ref holds only its current value, and its history is the reflog (Demo 09). Shown in Try it 1 (Part 2): in an empty repository `git show-ref` prints nothing and exits 1, and `git rev-parse HEAD` fails because `HEAD` names a branch that does not exist yet.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git init` | Initialize a new empty repository (black box here) |
| `git init -b main` | Initialize a repository whose first branch is `main` (Break-Fix setup) |
| `git config user.name` | Print the author name in effect |
| `git config user.email` | Print the author email in effect |
| `git config user.name "Name"` | Set the author name for one repository |
| `git config user.email "email"` | Set the author email for one repository |
| `git add -A` | Stage all changes, repository-wide |
| `git add .` | Stage all changes from the current directory down |
| `git add <file>` | Stage one file |
| `git status` | Show working directory, index, and commit state (black box here) |
| `git write-tree` | Create tree objects from the index; print the root hash |
| `git cat-file -p <hash>` | Print all fields of any object |
| `git cat-file -t <hash>` | Print an object's type |
| `git cat-file -s <hash>` | Print an object's size in bytes |
| `git cat-file --batch-all-objects --batch-check` | List every object with type and size |
| `git fsck --unreachable` | List objects no ref reaches |
| `git commit-tree <tree> -m "msg"` | Create a root commit (no parent) |
| `git commit-tree <tree> -p <hash> -m "msg"` | Create a child commit |
| `git update-ref refs/heads/main <hash>` | Point a branch ref at a commit hash |
| `git update-ref refs/heads/main <new> <old>` | Conditional update — only if the ref still holds `<old>` |
| `git update-ref -d refs/heads/<name>` | Delete a ref |
| `git rev-parse HEAD` | Resolve HEAD to its commit hash |
| `git rev-parse HEAD^{tree}` | Resolve HEAD's commit to its root tree hash |
| `git rev-parse --short HEAD` | Print HEAD's abbreviated hash |
| `git rev-parse HEAD~1` | Resolve HEAD's first parent |
| `git commit -m "message"` | Stage → tree → commit → update branch, in one step |
| `git commit -a -m "message"` | Also stage already-tracked modified files first |
| `git commit --amend` | Replace the last commit with a new one |
| `git commit --amend --no-edit` | Amend without changing the message |
| `git log` | Traverse the commit chain from HEAD |
| `git log --oneline` | One line per commit: short hash and subject |
| `git log --oneline \| wc -l` | Count the commits in history |
| `git status` | Compare HEAD, the index and the working directory (taught in Demo 03) |
| `git ls-files -s` | List index entries with mode, hash and stage (Demo 02) |
| `GIT_TRACE=1 git commit -m "message"` | Print every command a commit runs |
| `git mktag` | Create an annotated tag object from a tag body on stdin (glimpse; Demo 21a) |
| `git show-ref` | List every ref and its hash (black box; taught in Demo 11b) |
| `cat .git/HEAD` | Print what `HEAD` holds: `ref: refs/heads/<branch>`, or a hash when detached |
| `cat .git/refs/heads/<branch>` | Print a loose branch ref: one 40-hex hash |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git rev-parse HEAD` prints `HEAD` and then `fatal: ambiguous argument 'HEAD'` | The repository has no commit yet, so `HEAD` names a branch that does not exist | Make the first commit; until then `git show-ref` prints nothing |
| `git log` shows different commit hashes than this demo | The identity or the dates differ: one of the export lines in Steps 3, 7, 11 or 12 was skipped, or the terminal was reopened without repeating them | Run that step's `export` lines in the same terminal and redo the commit; the dates must read `2024-01-01T…+0000` |
| `git log` returns `fatal: your current branch 'main' does not have any commits yet` | No commits on this branch yet — branch file does not exist | Create the first commit or run `git update-ref refs/heads/main <hash>` |
| `git commit-tree` produces a commit but `git log` shows nothing | Branch ref not updated — commit exists but nothing points to it | Run `git update-ref refs/heads/main <commit-hash>` |
| `git commit` fails with `Author identity unknown` | `user.name` or `user.email` not configured | `git config --global user.name "Name"` and `git config --global user.email "email"` |
| Commit hash changes after `git commit --amend --no-edit` even with `--no-edit` | Committer timestamp updates on every amend | Expected — any field change (including timestamp) produces a new hash |
| `cat .git/refs/heads/main` shows `No such file` | Branch has no commits yet | Make the first commit — git creates the file automatically |
| `cat .git/refs/heads/main` shows `No such file` although the branch has commits (for example after `git gc`) | `git gc` (its `pack-refs` step) moved the ref into `.git/packed-refs` | Not an error — `git rev-parse main` or `cat .git/packed-refs` shows the hash |
| `git update-ref <bare-name> <hash>` runs with no error but `git log`/`git branch` never show the new branch (Git 2.56.1 and 2.43.0 accept it) | Ref path was not the full `refs/heads/<name>` — the hash was written to a stray file outside the refs hierarchy | Always pass the full path: `git update-ref refs/heads/<name> <hash>` |
| Two commits have identical tree hashes | File content was unchanged between commits | Expected and correct — Git reuses objects; the tree hash is content-addressed |
| Step 1 creates `src/demo-app` somewhere unexpected | The terminal was not in this demo's folder | Run `ls README.md` first; `cd` to this demo's folder and remove the stray `src/demo-app` |

---

## Break-Fix Scenario

### Setup

Run this from this demo's folder (the one that holds this README):

```bash
mkdir -p src/break-fix && cd src/break-fix && git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "app entry point" > main.txt
echo "helper functions" > helpers.txt
git add .
```

Now run each command manually, and diagnose what happened from the
output alone before fixing it. Not every command below produces a loud
error — read carefully.

```bash
# Command 1 — create a root commit
TREE=$(git write-tree)
git commit-tree -m "Initial commit"

# Command 2 — view the commit you just created
ROOT=$(git commit-tree $TREE -m "Initial commit")
git cat-file $ROOT

# Command 3 — make the branch point to the root commit
git update-ref main $ROOT

# Command 4 — create a second commit
echo "new feature" > feature.txt
git add feature.txt
TREE2=$(git write-tree)
git commit-tree $TREE2 -m "Add feature"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — `git commit-tree -m "Initial commit"` (missing tree hash)**

Git returns: `fatal: must give exactly one tree`

`git commit-tree` requires the tree hash as the first positional argument. The `-m` flag provides the message but the tree hash is mandatory. The command is missing `$TREE` before `-m`.

Fix: `git commit-tree $TREE -m "Initial commit"`

---

**Error 2 — `git cat-file $ROOT` (missing type/action flag)**

Git returns, followed by the full usage listing (exit status 129):
```
fatal: only two arguments allowed in <type> <object> mode, not 1

usage: git cat-file <type> <object>
   or: git cat-file (-e | -p | -t | -s) <object>
   (… the rest of the usage listing …)
```
(Git 2.43.0 prints `(-e | -p)` on the second line.)
`git cat-file` needs to know what you want done with the object —
pretty-print (`-p`), type (`-t`), size (`-s`), or an existence check
(`-e`) — a bare hash with no flag isn't enough information for it to act
on.

Fix: `git cat-file -p $ROOT` to read all fields of the commit object.

---

**Error 3 — `git update-ref main $ROOT` (missing `refs/heads/` prefix)**

This one is genuinely deceptive: **it produces no error at all on
Git 2.56.1** (Git 2.43.0 behaves the same).
`git update-ref` does not validate that the ref path lives inside
`refs/heads/` — it silently writes the commit hash into a file at the
exact literal path you gave it: `.git/main`, not `.git/refs/heads/main`.
`git log`, `git branch`, and every other porcelain command look only
inside `refs/heads/`, so this stray file is completely invisible to
them — the branch appears not to exist, with no warning that anything
went wrong.

Diagnosis: `cat .git/main` shows the hash is there; `cat
.git/refs/heads/main` shows "No such file or directory" — confirming
the write landed in the wrong place, silently.

Fix: `git update-ref refs/heads/main $ROOT`, then delete the stray file
with `rm .git/main` so the sequence continues from a clean state.

---

**Error 4 — `git commit-tree $TREE2 -m "Add feature"` (missing -p parent flag)**

This command also succeeds without error — but it creates a new root commit, not a child of `$ROOT`. The new commit has no parent line. If you then update the branch to this commit, you lose the connection to the first commit entirely.

Diagnosis: `git cat-file -p <COMMIT_4_HASH>` — no `parent` line present.

Fix: `git commit-tree $TREE2 -p $ROOT -m "Add feature"`

Errors 3 and 4 are both the same category of trap — no error message,
just a silently wrong result — which is arguably more dangerous in
production than a command that fails loudly.

</details>

---

## Interview Prep

**Q1. A colleague says "`git commit` saves your files to Git." What is more precise?**
`git commit` does not save files — the files were saved to Git at `git add` time, when blob objects were written to `.git/objects/`. What `git commit` does is create a commit object that points to the root tree representing the current state of the index, chain it to the previous commit via a parent pointer, and advance the branch ref to the new commit hash. The files already exist as objects; the commit creates the permanent, named reference point in the history chain.

**Q2. You run `git rebase` and a teammate's commit now shows your name as committer but their name as author. Is this a bug?**
No — this is the designed behavior of author vs committer. Author records who wrote the original change and never changes during rebase. Committer records who created this specific commit object — which is you, running the rebase, at the time of the rebase. This distinction is how Git preserves attribution: the original developer's authorship is permanent in the author field; the rebase operation is recorded in the committer field with its own timestamp. `git log --format="%an %cn"` shows both fields per commit.

**Q3. You run `git commit-tree <hash> -m "message"` and then `git log` shows nothing. What happened and how do you fix it?**
`git commit-tree` creates a commit object and writes it to `.git/objects/`, but it does not update any ref. The commit exists but nothing points to it — it is unreachable from HEAD. `git log` traverses from HEAD; if the branch ref has not been updated, the new commit is invisible to `git log`. Fix: `git update-ref refs/heads/main <commit-hash>` to make the branch point to the new commit. Then `git log --oneline` will show it. This is the plumbing equivalent of the work `git commit` (porcelain) does automatically in step 4.

**Q4. What is detached HEAD and when does it occur?**
Detached HEAD means `.git/HEAD` contains a commit hash directly instead of a branch ref like `ref: refs/heads/main`. It occurs when you `git checkout` a specific commit hash, a tag, or a remote branch directly. In this state, new commits are created normally but no branch pointer moves forward — as soon as you checkout another branch, those commits become unreachable and will eventually be garbage collected. The fix is to create a branch at the current position before leaving: `git checkout -b <new-branch>`. Detached HEAD is covered in full in Demo 11.

---

## What's Next

**Next: Demo 06 — File Lifecycle & Basic Workflow.** You have now built
history from the bottom up — blobs, trees, commits, refs — so the
everyday commands are no longer mysterious. Demo 06 turns to how you use
them: the four file lifecycle states (untracked, staged, modified,
unmodified), `git status` in its short and branch forms (`-s`, `-b`),
building on the long format from Demo 03, `git add` patterns for daily
work including `-p` for staging individual hunks, and what makes a
commit message useful. It also covers `git restore --staged` — unstaging
once commits exist; unlike `git rm --cached`, which would stage a
deletion for a tracked file, it puts the index back to HEAD's version —
and ends with a realistic multi-file workflow from the first file to the
third commit.

Following that: **Demo 07 — Inspecting History: The Full Toolkit**, then
the rest of Section 2 (Demos 08 and 09).

---

## References

| Topic | Resource |
|---|---|
| git-commit-tree documentation | https://git-scm.com/docs/git-commit-tree |
| git-commit documentation | https://git-scm.com/docs/git-commit |
| git-update-ref documentation | https://git-scm.com/docs/git-update-ref |
| git-log documentation | https://git-scm.com/docs/git-log |
| git-rev-parse documentation | https://git-scm.com/docs/git-rev-parse |
| Pro Git — Git Objects | https://git-scm.com/book/en/v2/Git-Internals-Git-Objects |
| Pro Git — Git References | https://git-scm.com/book/en/v2/Git-Internals-Git-References |

---

## Appendix — Anki Cards

**05-commits-three-area-model-anki.csv:**

```
#deck:git-mastery-labs::Section 1 - Git Foundations & Internals::05-commits-three-area-model
#separator:Comma
#columns:Front,Back,Tags
"You run git cat-file -p on a commit hash. What fields do you see and what is never present?","Fields present: tree (root tree hash), parent (absent in root commit only), author (name + email + timestamp), committer (name + email + timestamp), blank line, commit message. Never present: file contents (those are in blobs), diffs or patches (computed on demand), branch name (branches point to commits, not vice versa).","demo05 commits objects"
"You run git commit-tree <hash> -m 'message' and git log shows nothing. What happened?","git commit-tree created a commit object in .git/objects/ but did not update any ref. git log traverses from HEAD — if no branch ref points to the new commit, it is unreachable and invisible to git log. Fix: git update-ref refs/heads/main <commit-hash> to make the branch point to the new commit.","demo05 commits plumbing"
"What is the only commit in a repository that has no parent field?","The root commit — the very first commit in the repository. All other commits have at least one parent field (merge commits have two or more). git commit-tree creates a root commit when called without a -p flag.","demo05 commits root-commit"
"After a git rebase, a commit shows author = alice and committer = bob. Is this correct?","Yes — this is the designed behavior. Author records who wrote the original change and is preserved unchanged by rebase. Committer records who created this commit object — the person running the rebase. Committer timestamp reflects when the rebase happened, not when the original change was written.","demo05 commits author-committer"
"What exactly is a Git branch at the filesystem level?","A branch is a single text file in .git/refs/heads/ containing one commit hash and a newline. When git commit runs, it overwrites this file with the new commit hash. There is no complex data structure — the branch 'moves forward' by a single file overwrite. (After git gc the same value may live in .git/packed-refs instead; git rev-parse <branch> works either way.)","demo05 refs branches"
"What does .git/HEAD contain in normal (attached) state versus detached HEAD state?","Normal: .git/HEAD contains 'ref: refs/heads/main' — a symbolic reference to a branch file. Detached: .git/HEAD contains a commit hash directly. Detached HEAD occurs after git checkout <hash>. New commits in detached state are not tracked by any branch and will be garbage collected unless a branch is created. Covered in full in Demo 11.","demo05 refs head detached-head"
"Name the five internal steps git commit performs in order.","1. Build tree objects from the current index (the same work as git write-tree). 2. Read .git/HEAD and follow the ref to get the parent commit hash. 3. Create the commit object (the same work as git commit-tree): tree + parent + author + committer + message. 4. Overwrite .git/refs/heads/<branch> with the new commit hash. 5. Print the short hash and subject line as confirmation. git commit does this work itself; it does not run git write-tree or git commit-tree as separate programs.","demo05 commits internals"
"You change one file, run git add and git commit. How many new objects are created in .git/objects/?","At minimum three: one new blob (changed file content), one new tree for each directory level above the changed file (all the way to root), and one new commit. Unchanged files and directories are not stored again — their existing objects are reused by hash reference.","demo05 commits objects structural-sharing"
"What does git log actually do — what data source does it use?","git log reads HEAD → follows the ref to the latest commit object → reads the parent field → follows that to the previous commit → repeats until it reaches a root commit with no parent. There is no separate history file. History is the parent chain embedded in commit objects. git log makes that chain human-readable.","demo05 log internals"
"You run git commit --amend --no-edit. The commit hash changes even though the message did not. Why?","The committer timestamp updates on every amend — the current time is recorded. Because the SHA-1 hash of a commit is computed from all fields (tree, parent, author, committer, timestamps, message), any change to any field produces a different hash. Amend always rewrites history even when content and message appear unchanged.","demo05 commits amend"
"You run git commit-tree -m 'Initial commit' and forget the tree hash. What does Git print?","fatal: must give exactly one tree. git commit-tree needs the tree hash as its first positional argument; -m only supplies the message. Use git commit-tree <tree-hash> -m 'Initial commit'.","demo05 commands commit-tree break-fix"
"You run git cat-file <commit-hash> with no -p, -t, -s, or -e flag. What happens and what is the fix?","Git fails with 'fatal: only two arguments allowed in <type> <object> mode, not 1' followed by the usage listing (exit status 129). cat-file needs to know what to do with the object. Use git cat-file -p <hash> to pretty-print it.","demo05 commands cat-file break-fix"
"You run git update-ref main <commit-hash> (no refs/heads/ prefix). What does Git print, and why is that dangerous?","Nothing — exit status 0. git update-ref does not validate the path, so it silently writes the hash into .git/main, a stray file outside refs/heads/. git log and git branch never look there, so the branch appears not to exist. Always use the full path: git update-ref refs/heads/main <hash>.","demo05 commands update-ref break-fix"
"You create a second commit with git commit-tree but forget -p <parent>. What is wrong and does Git warn you?","No warning. Omitting -p is exactly how a root commit is made, so Git silently creates a new root commit with no parent line, disconnected from your existing chain. Diagnose with git cat-file -p <commit> — no parent line. Fix: git commit-tree <tree> -p <parent> -m 'msg'.","demo05 commands commit-tree break-fix parent"
"Right after a porcelain git commit, how do HEAD, the index and the working directory compare, and which commands show it?","All three agree. git rev-parse HEAD^{tree} and git write-tree print the same tree hash (HEAD equals the index), and git status prints 'nothing to commit, working tree clean' (the index equals the files). The commit moved HEAD to match the index; it changed neither the index nor your files.","demo05 three-areas commit status"
"How can you see that git commit does not run git write-tree or git commit-tree as separate commands?","Run it with GIT_TRACE=1. Git prints 'built-in: git commit' and afterwards 'git maintenance run --auto', and no write-tree or commit-tree appears. git commit does the same work itself.","demo05 commands commit trace"
"What is a ref, and where does Git store one?","A ref is a name that maps to a hash, or to another name. Branches, tags, HEAD and refs/stash are all refs. A loose ref is one small file under .git/refs/ holding 40 hex characters and a newline, for example .git/refs/heads/main. HEAD is a symbolic ref: .git/HEAD holds 'ref: refs/heads/main'. After git gc many refs can move into .git/packed-refs (Demo 11b). A ref holds only its current value; its history is the reflog (Demo 09).","demo05 refs ref head symbolic"
```

---

## Appendix — Quiz

**05-commits-three-area-model-quiz.md:**

````markdown
# Quiz — Demo 05: Commits & The Three-Area Model

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 06.

---

**Q1.** What does `git update-ref refs/heads/main <new-hash> <old-hash>`
do that `git update-ref refs/heads/main <new-hash>` alone does not?

- A) Nothing — the old-hash argument is silently ignored
- B) It creates a backup of the old commit before updating
- C) It performs a conditional update — the write only succeeds if the branch's current value still matches old-hash, failing atomically otherwise
- D) It requires old-hash to be different from new-hash

<details>
<summary>Answer</summary>

**C** — The third argument makes the update conditional: Git only writes
the new value if the ref's current value matches what you claimed it was.
This prevents races in scripts — if something else moved the branch
between when you read it and when you tried to update it, the update
fails atomically instead of silently overwriting someone else's change.

</details>

---

**Q2.** You run `git commit-tree $TREE2 -m "Add feature"` but forget the
`-p $PARENT` flag. What happens?

- A) It succeeds silently and creates a new root commit, disconnected from your existing chain — no error, just the wrong result
- B) Git refuses with an error — `-p` is mandatory for any commit after the first
- C) Git automatically infers the parent from HEAD
- D) The commit is created but marked "orphaned" in `git log` output

<details>
<summary>Answer</summary>

**A** — `git commit-tree` doesn't require a parent — omitting `-p` is
exactly how you create a *root* commit intentionally. If you meant to
create a child commit and forgot `-p`, Git has no way to know that; it
just creates another valid root commit with no connection to your
existing chain. There's no error and no "orphaned" label — you only find
out by checking `git cat-file -p` for a missing `parent` line.

</details>

---

**Q3.** Besides `git rebase`, name another operation where author and
committer legitimately differ.

- A) `git status` — it always sets committer to the current user
- B) `git log` — it recalculates committer on every view
- C) `git diff` — comparing commits temporarily swaps author and committer
- D) `git cherry-pick` — author stays as the original developer, committer becomes whoever ran the cherry-pick

<details>
<summary>Answer</summary>

**D** — Cherry-pick replays an existing commit onto a new position,
exactly like rebase in this respect: the original author is preserved,
but the person doing the cherry-pick becomes the committer. `git am`
(applying an emailed patch) and amending a commit are two other
operations with the same pattern.

</details>

---

**Q4.** What does `git rev-parse HEAD^{tree}` return?

- A) The commit hash of HEAD's parent
- B) The SHA-1 hash of the root tree that HEAD's commit points to
- C) A list of every tree object in history
- D) An error — `^{tree}` is not valid syntax

<details>
<summary>Answer</summary>

**B** — The `^{type}` suffix dereferences an object to a different type.
`HEAD^{tree}` follows HEAD to its commit, then dereferences that commit
to the tree it points to, returning that tree's hash directly — useful
for scripts that need the tree hash without parsing `cat-file -p` output.

</details>

---

**Q5.** You `git add` a file, then run `git commit -m "message"`.
Which of these does `git commit` NOT do?

- A) Create tree objects from the current index
- B) Write the commit object to `.git/objects/`
- C) Create blob objects for the staged files
- D) Update the branch ref file with the new commit hash

<details>
<summary>Answer</summary>

**C** — Blob objects are created at `git add` time, not at `git commit`
time. By the time `git commit` runs, all blobs already exist in
`.git/objects/`. What `git commit` does: write-tree (trees), commit-tree
(commit object), update branch ref. Blobs are already there. This is the
most common misconception about when Git stores file contents:
`git add` = save content; `git commit` = record the snapshot.

</details>

---

**Q6.** What does `git commit -a` do differently from a plain `git commit`?

- A) It automatically stages all already-tracked modified files before committing, but does NOT stage new untracked files
- B) It commits without requiring a message
- C) It amends the previous commit instead of creating a new one
- D) It commits directly to a remote branch

<details>
<summary>Answer</summary>

**A** — `-a` folds a `git add` step for already-tracked files into the
commit itself — convenient for quick commits of modifications to files
Git already knows about. It specifically does not pick up brand-new
untracked files; those still need an explicit `git add` first.

</details>

---

**Q7.** Mechanically, what actually happens on disk when a branch
"moves forward" to a new commit?

- A) A new branch object is created and the old one is deleted
- B) Git rewrites the entire reflog to reflect the new position
- C) A new directory is created under `.git/refs/heads/<branch>/`
- D) The single file at `.git/refs/heads/<branch>` is overwritten with the new commit hash — nothing more complex than that

<details>
<summary>Answer</summary>

**D** — A branch is just a text file containing one commit hash. "Moving
forward" is a single file overwrite — `git commit`'s fourth internal
step. There's no complex data structure being rebuilt, which is exactly
why branches are cheap to create and switch between in Git.

</details>

---

**Q8.** What does `git cat-file -p` show for a commit object?

- A) The full contents of every file in that snapshot
- B) Only the tree, parent, author, committer, and message — file contents live in blobs and directory structure in trees
- C) A diff of what changed since the parent commit
- D) The name of the branch the commit was made on

<details>
<summary>Answer</summary>

**B** — A commit is a pointer to a tree plus metadata: the `tree` hash,
`parent` hash (absent on the root commit), `author`, `committer`, and the
message. File contents are stored in blob objects and directory structure
in tree objects; diffs are computed on demand; branches point to commits,
never the other way around.

</details>

---

**Q9.** What does `git log` actually read to show the history?

- A) A history file at `.git/log-history`
- B) The reflog, listing every command you have run
- C) HEAD's commit, then each commit's parent pointer, back to the root commit
- D) A list of every branch and the commits stored inside it

<details>
<summary>Answer</summary>

**C** — There is no separate history file. History is the parent chain
embedded in the commit objects themselves. `git log` reads HEAD, follows
the ref to the latest commit, then follows each `parent` field backward
until it reaches the root commit, which has none.

</details>

---

**Q10.** Immediately after a successful porcelain `git commit`, which statement is true?

- A) The index is empty until the next `git add`
- B) `git rev-parse HEAD^{tree}` and `git write-tree` print the same hash, and `git status` reports a clean working tree
- C) The working directory has been reset to the previous commit's files
- D) The index still holds the committed changes under `Changes to be committed`

<details>
<summary>Answer</summary>

**B** — The commit moved `HEAD` to match the index, so both describe the
same tree, and the files on disk already matched the index. Nothing is
left to stage or commit, so `git status` is clean.

</details>

---

**Q11.** Which statement about refs is correct?

- A) A ref is a copy of the commit it names, kept under `.git/refs/`
- B) Only branches are refs; `HEAD` and tags are a different kind of object
- C) A ref is stored inside the commit it names, so moving a branch rewrites that commit
- D) A ref is a name that maps to a hash or to another name, stored as one small file per name (`HEAD` holds `ref: refs/heads/<branch>`)

<details>
<summary>Answer</summary>

**D** — branches, tags, `HEAD` and `refs/stash` are all refs. A loose ref is
a small file under `.git/refs/` holding 40 hex characters; `HEAD` is a
symbolic ref holding the name of a branch. Moving a branch overwrites its
file, and no commit object changes.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (11/11) | Import the Anki cards and move to Demo 06 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````