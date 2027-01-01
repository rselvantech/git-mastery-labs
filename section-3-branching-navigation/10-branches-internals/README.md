# Demo 10 — Branches: How They Work Internally

## Overview

Section 2 gave you the complete daily-workflow toolkit on a single
branch. Section 3 starts here, with the feature that makes Git
collaborative rather than just a better save button: branches.

The core mechanism is smaller than it sounds — you already built it in
Demo 05. A branch is nothing but a file in `.git/refs/heads/` containing
a commit hash, and `git update-ref` is what moves it. This demo builds
the porcelain layer on top of that mechanism (`git branch`, `git switch
-c`), and then goes one level deeper into something Demos 03, 04, and 05
all deliberately deferred: **reachability** — what it actually means for
a commit to "belong" to a branch, and why deleting a branch in Demo 09
made one commit vanish from `--all` while its object quietly survived.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1 and 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder, so you can do
any of them, in any order, before or after the walkthrough.

**What this demo covers:**

- What a branch actually is — a movable pointer to a commit, nothing more
- `git branch` — creating, renaming (`-m`), deleting (`-d`/`-D` recap from Demo 09)
- `git switch` — move to a branch; its option `-c` creates the branch and
  moves to it in one step, replacing the OLD `git checkout -b`
- **Reachability in depth** — `git merge-base`, `git merge-base
  --is-ancestor`, `git branch --contains`, `git branch --merged` /
  `--no-merged`, and `git log <ref>` vs. `git log --all`
- Reconnecting reachability to Demo 09: a worked example of exactly
  why a deleted branch's unique commit disappeared from `--all` but
  survived as an object
- What happens when you `git switch` with uncommitted changes: why the
  edits can travel (staged or not), when they do, when Git refuses, and
  what happens to untracked files

> Detached HEAD is a related but separate topic — full coverage,
> including the OLD `git checkout <hash>` → NEW `git switch --detach`
> split, is Demo 11.

> **Related topics, and where they live.** Merging is Demo 13; in this
> demo "merged" only means "reachable from `HEAD`". Tags (lightweight and
> annotated) are Demo 21a. The ref store (every kind of name, loose and
> packed refs, ref names and the four ref commands `show-ref`,
> `for-each-ref`, `symbolic-ref` and `pack-refs`) is Demo 11b. The reflog is
> Demo 09, `ORIG_HEAD` is Demo 08, remote-tracking branches and `git
> branch -vv` are Demos 17–18, and garbage collection and packing in depth
> are Demo 24 (Demo 03 introduces `git gc`).

> **Checkpoint note:** Part 1 covers what a branch is and what
> reachability means. A checkpoint after Part 1 marks a natural place to
> stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 2 milestone | `section-2-milestone.md` Pass Criteria met (Demos 06–09) | You passed the milestone's Command Quiz |
| Demo 09 complete | Deleted-branch recovery via reflog | You can explain why `git log --all` didn't show the deleted branch's commit |
| Demo 05 complete | `.git/refs/heads/`, `HEAD`, `git update-ref` | `cat .git/refs/heads/main` shows a hash |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 10 uses its own isolated repository — `src/taskflow-reach/`. It
> does not depend on any repo from a previous demo, though its project
> files continue the same `taskflow` app for narrative continuity.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| A branch is a movable pointer | Literally a 41-byte file under `.git/refs/heads/` containing a commit hash — nothing is copied or duplicated when you create one |
| `git branch <name>` | Creates a new branch pointer at the current commit — does NOT switch to it |
| `git branch -m` | `-m` = `--move` — rename a branch (renaming is implemented as moving the ref file, and its associated reflog moves with it) |
| `git branch -d` / `-D` | Delete a branch, safe vs. forced (recap from Demo 09) |
| `git switch -c <branch>` | Create AND switch to a new branch in one step — the modern replacement for `git checkout -b` |
| `git switch --orphan <name>` | Creates a branch with zero parent history — no shared ancestor with any existing branch |
| Reachability | A commit is "reachable" from a ref if you can walk from that ref through parent pointers and arrive at it — this is what `--all`, `--merged`, and branch deletion all actually operate on, independent of when the commit was made |
| `git merge-base` | Finds the most recent commit reachable from both of two refs — their common ancestor |
| `git merge-base --is-ancestor` | A silent, script-friendly yes/no ancestry test — exit 0 = true, exit 1 = false |
| `git branch --contains <commit>` | Which branches can reach a given commit — empty output means it's currently unreachable from all of them |
| `git branch --merged` / `--no-merged` | Which branches are (or aren't) fully reachable from the current branch |
| Switching with uncommitted changes | Edits (staged or not) travel with you when the target branch has the same content for those files; Git refuses (and loses nothing) when it would have to overwrite them — commit or stash first. Untracked files stay put unless the target branch tracks a file at that path |
| `git log <ref>` vs `git log --all` | The reachable set from one ref vs. the union of everything reachable from any ref |

---

## Directory Structure

```
10-branches-internals/
├── README.md                        # this file
├── 10-branches-internals-anki.csv   # Anki flashcard deck
├── 10-branches-internals-quiz.md    # standalone quiz
└── src/
    ├── try-it/                      # Try-it labs (created when you run one)
    ├── taskflow-reach/              # isolated repo for this demo
    └── break-fix/                   # Break-Fix (created when run)
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-reach/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 09.*

1. A branch was force-deleted with `git branch -D` before being merged
   anywhere. Is its work permanently lost? What's still true, and how
   would you find it?

2. `git clean -n` lists one untracked file but not an untracked
   directory that's also present. Why?

3. `git stash pop` results in a conflict. Is the stash entry removed
   from the list afterward?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Not immediately. `-D` only removes the branch ref — the commit
objects it pointed to still exist in `.git/objects/`. `git log --oneline
--all` won't show them (no ref currently references them), but `git
reflog` still lists them, since it records every commit `HEAD` has
pointed to regardless of current refs. `git branch <name> <hash>`
recreates the branch at the recovered commit — this demo explains
exactly *why* this works, in terms of reachability.

**2.** Without `-d`, `git clean` skips untracked directories entirely —
not just their contents, the whole directory is ignored. `-d` includes
untracked directories (and everything inside them) in both the preview
and the actual removal.

**3.** No — Git only drops a stash entry on a clean, conflict-free pop.
A conflicted pop prints "The stash entry is kept in case you need it
again" and leaves it in `git stash list`.

</details>

---

## Part 1 — What a Branch Actually Is

You already built this mechanism from scratch in Demo 05. This is just
the porcelain command layer on top of it.

A branch is a name for a commit. Each time you commit, Git moves the name
of the branch you are on to the new commit, so the name always marks the
latest commit of that line of work. Git normally stores a branch in the
smallest way possible: one small file whose only content is a commit
hash. The box below shows the real thing.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  A BRANCH IS A FILE CONTAINING A HASH — NOTHING ELSE                     │
│                                                                          │
│  .git/refs/heads/main             ->  36c970b...  (one commit hash)      │
│                                                                          │
│  Make a commit and Git rewrites this one file with the new commit's      │
│  hash: that is all "the branch moves forward" means.                     │
│                                                                          │
│  A SECOND BRANCH IS A SECOND FILE                                        │
│                                                                          │
│  .git/refs/heads/feature/priority ->  36c970b...  (same hash, at first)  │
│                                                                          │
│  Creating a branch: git branch feature/priority                          │
│    -> writes a NEW FILE containing the CURRENT HEAD's hash               │
│    -> nothing is copied — no files, commits, or history duplicated       │
│    -> the two branches point at the SAME commit until one of them        │
│       gets a new commit that only it advances to                         │
│    -> creating a branch this way (no -c, no switch) never changes        │
│       your current position — you stay on whatever branch you were on    │
└──────────────────────────────────────────────────────────────────────────┘
```

A bookmark in a book works the same way: it marks a place without being
part of the book. A second bookmark on the same page does not copy the
book; it only gives that page another name. Creating a second branch is
that second bookmark: one more small file, holding the same hash.

> **Notation** — the notation the pictures in this demo use.

```
  36c970b ◄──┬─ abc1234   arrows point back to the parent; two commits here
             └─ def5678
  main ──▶ abc1234      the file .git/refs/heads/main holds that hash
  HEAD ══▶ main         .git/HEAD holds the name of a branch

  (abc1234, def5678: examples. The boxes in the text draw arrows as -> and v.)
```

> **Picture** — the same command as a picture: before, command, after.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE  36c970b                main ──▶ 36c970b   HEAD ══▶ main         │
│                                                                          │
│  git branch feature/priority                                             │
│                                                                          │
│  AFTER   36c970b                main ──▶ 36c970b   HEAD ══▶ main         │
│                                 feature/priority ──▶ 36c970b             │
│          nothing copied: one new file, .git/refs/heads/feature/priority  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Try it 1 — a branch is a file** · about 3 minutes
>
> Nothing from the walkthrough is needed. `git switch` (Part 2) moves `HEAD`
> to a branch; here it only changes where you stand. `<h1>`, `<h2>` stand
> for hashes (yours differ): the same label means the same commit.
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
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> # * main
> ls .git/refs/heads
> # main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — create a branch and read its file**
>
> ```bash
> git branch feature/priority
> git branch
> #   feature/priority
> # * main
> find .git/refs/heads -type f | sort
> # .git/refs/heads/feature/priority
> # .git/refs/heads/main
> cat .git/refs/heads/main .git/refs/heads/feature/priority
> # <h1>
> # <h1>   <- the same hash: two names, one commit
> ```
>
> *Shows:* creating a branch writes one small file and does not switch you
> to it.
>
> **Task 2 — commit on main and compare the files**
>
> ```bash
> git commit -q --allow-empty -m "Add list() method"
> cat .git/refs/heads/main .git/refs/heads/feature/priority
> # <h2>   <- main moved to the new commit
> # <h1>   <- feature/priority did not move
> ```
>
> *Shows:* a commit rewrites only the file of the branch you are on.
>
> **Task 3 — see which branch HEAD names**
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git switch -q feature/priority
> cat .git/HEAD
> # ref: refs/heads/feature/priority
> ```
>
> *Shows:* `HEAD` holds a branch name, and switching rewrites that one line.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Version and `git gc` note:** after `git gc` (its `pack-refs` step),
> `.git/refs/heads/<branch>` can disappear and the hash moves into
> `.git/packed-refs`; `git rev-parse <branch>` still works. Every `cat
> .git/refs/heads/…` in this demo assumes no `git gc` has run in that
> repository.

### Branch names — what you need for this demo

A branch name is a path under `.git/refs/heads/`, so a slash makes a
folder: `feature/priority` is the file `priority` inside the folder
`feature`. Two consequences matter in this demo's walkthrough: a branch
named `feature` cannot exist while `feature/priority` does (Git refuses
with `cannot lock ref`), and a name with a space, `..`, `~` or a `.lock`
ending is refused. The full rules, the conflicts, and the other kinds of
ref (tags, the stash, `HEAD`, packed refs) are Demo 11b.

### Reachability — what actually makes a commit "on" a branch

Everything in Demo 09's deleted-branch recovery, and everything `--all`
does, rests on one idea: a commit is **reachable** from a ref if you can
walk backward from that ref through parent pointers and arrive at it.
`HEAD`, every branch, and every tag are each the start of one such walk.
This is purely a property of the parent-pointer graph — it has nothing
to do with when a commit was made. A year-old commit and a commit made
five minutes ago are both simply "reachable, or not" from a given tip;
age plays no role.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  REACHABILITY, AFTER TWO COMMITS DIVERGE                                 │
│                                                                          │
│      d4af7a4 (feature/priority)   6ff05dc (main)                         │
│           |                            |                                 │
│           +--------------+-------------+                                 │
│                          v                                               │
│                     36c970b (shared ancestor)                            │
│                                                                          │
│  Reachable from main:             36c970b, 6ff05dc                       │
│  Reachable from feature/priority: 36c970b, d4af7a4                       │
│  Reachable from --all (union):    36c970b, 6ff05dc, d4af7a4              │
│                                                                          │
│  git log main --oneline shows only main's reachable set.                 │
│  git log feature/priority --oneline shows only that branch's set.        │
│  git log --all --oneline shows the union across every existing ref.      │
│                                                                          │
│  Delete feature/priority (-D, forced): d4af7a4 is now reachable from     │
│  NO ref. It is not "in" main or any other branch. --all stops            │
│  showing it. The object is untouched in .git/objects/ — reachability     │
│  is a property of the REF GRAPH, not of the object itself.               │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Checkpoint:** Part 1 covers what a branch literally is and what
> reachability means — you can stop here and resume at Part 2 without
> losing anything. Part 2 introduces the commands, Part 3 is the
> walkthrough, Part 4 the decision guide.

---

## Part 2 — Command Introductions

Five commands are the subject of this demo: `git branch`, `git switch`
(with `-c` and `--orphan`), `git merge-base`, `git branch --contains` and
`git branch --merged` / `--no-merged`. Blocks that say *starting state*
name the repository they run in; the ones taken from the walkthrough
reproduce Part 3's hashes.

### Command introduction — `git branch`

```
NAME
  git branch — list, create, rename and delete branches

SYNTAX
  git branch                         list branches; * marks the current one
  git branch <name>                  create a branch here; does not switch
  git branch <name> <commit>         create a branch at a given commit
  git branch -m <old> <new>          rename a branch
  git branch -d <name>               delete; refuses if not merged into HEAD
  git branch -D <name>               delete even if not merged
  git branch --show-current          print only the current branch's name

OPTIONS
  -m, --move          rename (moves the ref file and its reflog)
  -d, --delete        delete, but only if merged into the current branch
  -D                  force the delete (same as --delete --force)
  --show-current      print the current branch name

WHY
  A branch is just a name for a commit, so the everyday jobs are cheap:
  give a commit a name, change the name, or remove the name.

PRECONDITION
  # Creating: <name> must not already exist ("fatal: a branch named
  #   '<name>' already exists")
  # Renaming: <old> must exist ("fatal: no branch named '<old>'")
  # -d is checked against HEAD (or the upstream, if one is set), not
  #   against every other branch — see the Common question below

SCENARIOS
  Real life: you tuck a bookmark into a book to mark your place. You can
  add another bookmark on the same page, rename it, or pull it out; the
  pages themselves never change.
  Mark the current commit with a name, without moving to it:
    git branch feature/priority
  Mark an older commit that you found in the reflog (Demo 09):
    git branch feature/priority-recovered d4af7a4
  Rename a branch:
    git branch -m feature/priority-recovered feature/priority

WHAT IT DOES
  Writes, moves or removes one file under .git/refs/heads/. Creating a
  branch writes the current HEAD's hash into a new file; nothing else is
  copied. Renaming moves that file and its reflog. Deleting removes the
  file only — the commit objects stay in .git/objects/.
```

> **Try it 2 — `git branch`: create, list, rename** · about 4 minutes
>
> The everyday jobs, with the reflog following a rename. `<h1>`, `<h2>`
> stand for hashes (yours differ): the same label means the same commit.
> Long output lines are wrapped.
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
> git commit -q --allow-empty -m "Add list() method"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline
> # <h1> Add list() method
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — create and list**
>
> ```bash
> git branch feature/priority
> git branch
> #   feature/priority
> # * main
> git branch --show-current
> # main
> ```
>
> *Shows:* a new branch does not move you; `*` and `--show-current` name the
> branch you are on.
>
> **Task 2 — create a branch at an older commit**
>
> ```bash
> git branch old-one HEAD~1
> git log --oneline --decorate
> # <h1> (HEAD -> main, feature/priority) Add list() method
> # <h2> (old-one) Initial commit
> ```
>
> *Shows:* the second argument chooses the commit; here it is the first one.
>
> **Task 3 — rename, and read the reflog**
>
> ```bash
> git branch -m old-one older
> git reflog show older
> # <h2> older@{0}: Branch: renamed refs/heads/old-one to refs/heads/older
> # <h2> older@{1}: branch: Created from HEAD~1
> git reflog show old-one
> # fatal: ambiguous argument 'old-one': unknown revision or path not in the
> #   working tree.
> # Use '--' to separate paths from revisions, like this:
> # 'git <command> [<revision>...] -- [<file>...]'
> ```
>
> *Shows:* the reflog moved with the branch, and the old name no longer
> resolves.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Common question:** Does creating a branch copy my files? No. It
> writes one small file holding a commit hash (Part 1 shows two ref files
> with identical content). The files in your project are not duplicated.

### Why `git branch -d` can refuse a branch whose commits are on another branch

`git branch -d` is a safety net: it refuses to delete a branch when that
could leave commits nothing else can reach. To decide, it needs one
reference point to compare against. It uses the **branch's upstream** if
it has one (Demo 18) and **`HEAD`** otherwise. The question is: *is this
branch's tip reachable from the reference point?* If yes, every commit on
the branch is still reachable after the name is gone, so the delete is
safe. If no, Git prints `error: the branch '<name>' is not fully merged` (followed by a
`hint:` line; Git 2.43.0 printed the advice without the prefix).

Why one reference point and not "any other branch"? Git cannot know which
branch you regard as the keeper. The only position it knows is yours,
which is `HEAD`, so the answer depends on where you stand. Take two
branches, `A` and `B`, at the same commit, a commit `main` does not have:

- From `main`, `HEAD` cannot reach that commit, so `git branch -d B` is
  refused, even though `A` holds the same commit.
- From `A`, `HEAD` reaches it, so the same command deletes `B`.

This is not a bug; it is the reachability test of this demo, applied from
one starting point. The fix is to switch to the branch you are comparing
against first, or to use `-D` when you are sure.

> **Picture** — the same `git branch -d B` from two places.

```
  * c2  (A, B)   Work on A
  * c1  (main)   first

  HEAD on main:  can main reach c2?  no   ->  -d B refused
  HEAD on A:     can A reach c2?     yes  ->  -d B deletes B

  Only HEAD moved. B and its commit are the same in both cases.
```

> **Try it 3 — why `git branch -d` refuses here but not there** · about 4 minutes
>
> Two branches at the same commit; the answer depends on where you stand.
> Part 2 introduces `git switch` (moves to a branch) and `--merged` /
> `--no-merged` (list branches `HEAD` can or cannot reach); here they only
> show where you stand. `<h1>`, `<h2>` stand for hashes (yours differ): the
> same label means the same commit. Long output lines are wrapped.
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
> git switch -q -c A
> git commit -q --allow-empty -m "Work on A"
> git branch B
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --graph --all --decorate
> # * <h1> (B, A) Work on A
> # * <h2> (HEAD -> main) Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — from main: both have work main lacks**
>
> ```bash
> git branch --no-merged
> #   A
> #   B
> git branch -d B
> # error: the branch 'B' is not fully merged
> # hint: If you are sure you want to delete it, run 'git branch -D B'
> # hint: Disable this message with "git config set advice.forceDeleteBranch
> #   false"
> ```
>
> *Shows:* `B`'s tip is not reachable from `HEAD` (`main`), so plain `-d`
> refuses. (Git 2.43.0 printed the advice without the `hint:` prefix and
> had no `advice.forceDeleteBranch` line.)
>
> **Task 2 — from A: the same command works**
>
> ```bash
> git switch -q A
> git branch --merged
> # * A
> #   B
> #   main
> git branch -d B
> # Deleted branch B (was <h1>).
> ```
>
> *Shows:* `B`'s tip is reachable from `HEAD` (`A`), so `-d` deletes it.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git switch`

```
NAME
  git switch — move HEAD to another branch; with -c, create it first

SYNTAX
  git switch <branch>                     move to an existing branch
  git switch -c <new-branch>              create at the current HEAD, then
                                          move to it
  git checkout -b <new-branch>            OLD equivalent of -c — still works
  git switch --orphan <new-branch>        start a branch with no parent
                                          history

OPTIONS
  -c, --create   create the branch before switching to it
  --orphan       start a branch with no commits and no shared history
  (--detach and "-" belong to Demo 11)

WHY
  Moving between branches is the everyday branch command; it replaces
  the branch-switching half of the OLD git checkout (Demo 08 explains the
  split). Starting new work is the common case, and it needs two steps:
  git branch <name>, then git switch <name>. The -c option (OLD: -b) does
  both in one.

PRECONDITION
  # <branch> must exist, except with -c or --orphan
  # Requires: <new-branch> must not already exist
  # Fails with "a branch named '<name>' already exists" otherwise
  # Uncommitted edits can block a plain switch (see the Common question
  #   below)

SCENARIOS
  Real life: you pick up a fresh notebook and write your name on the
  cover in one motion, instead of buying the notebook and opening it as
  two separate steps.
  Go back to an existing branch:
    git switch main
  Start new feature work immediately:
    git switch -c feature/reporting
  Start an unrelated history in the same repository (rare):
    git switch --orphan docs-site

WHAT IT DOES
  Rewrites .git/HEAD to name the target branch, then makes the index and
  the working directory match that branch's commit, for the files that
  differ between the two commits only. Edits to other files (staged or
  not) and untracked files stay as they are; if a file would have to be
  overwritten, the switch stops and changes nothing (see "Common
  question" below). With -c it first creates the ref at the current
  HEAD, exactly as git branch <name> would. The OLD git checkout -b does
  the identical thing; -c is scoped the same unambiguous way switch itself
  is (Demo 08), never confusable with a file path.
```

> **Try it 4 — `git switch`: -c, checkout -b and --orphan** · about 4 minutes
>
> Create-and-switch in one step, the OLD form, and a branch with no history.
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
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> # * main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — create and switch in one step**
>
> ```bash
> git switch -c feature/reporting
> # Switched to a new branch 'feature/reporting'
> git branch --show-current
> # feature/reporting
> ```
>
> *Shows:* `-c` creates the branch and moves `HEAD` to it.
>
> **Task 2 — the OLD form gives the same result**
>
> ```bash
> git switch -q main
> git checkout -b feature/old-way
> # Switched to a new branch 'feature/old-way'
> cat .git/refs/heads/feature/reporting .git/refs/heads/feature/old-way
> # <h1>
> # <h1>   <- same commit as feature/reporting
> ```
>
> *Shows:* `git checkout -b` and `git switch -c` do the same job.
>
> **Task 3 — an existing name is refused**
>
> ```bash
> git switch -c feature/reporting
> # fatal: a branch named 'feature/reporting' already exists
> ```
>
> *Shows:* `-c` never overwrites a branch.
>
> **Task 4 — a branch with no parent history**
>
> ```bash
> git switch --orphan docs-site
> # Switched to a new branch 'docs-site'
> git status
> # On branch docs-site
> #
> # No commits yet
> #
> # nothing to commit (create/copy files and use "git add" to track)
> git commit -q --allow-empty -m "Docs root"
> git log --oneline
> # <h2> Docs root
> ```
>
> *Shows:* `--orphan` starts a branch with no shared history; it appears
> once it has a commit.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git merge-base`

```
NAME
  git merge-base — find the best common ancestor of two commits/branches

SYNTAX
  git merge-base <ref1> <ref2>              print the common ancestor's hash
  git merge-base --is-ancestor <A> <B>      silent yes/no ancestry test

OPTIONS
  --is-ancestor   report via exit code only (0 = yes, 1 = no)

WHY
  Two branches that diverged from the same point share history up to
  that point. merge-base finds exactly where they split — the last
  commit both can reach. This is the same computation Git performs
  internally before any merge, and it's the direct, queryable answer to
  "how far back do these two branches actually share work?"

PRECONDITION
  # Requires: both refs to exist
  # If the two refs share NO history at all (e.g. two independent
  #   root commits), merge-base prints nothing and exits with status 1:
  #   there is no common ancestor to find

SCENARIOS
  Real life: two people photocopy the same page and each edit their own
  copy. The original page they both started from is the merge-base.
  Find where two branches diverged:
    git merge-base main feature/priority
  Script-friendly ancestry check (no printed output, only exit code):
    git merge-base --is-ancestor 36c970b main && echo "yes, ancestor"
  Find out whether two histories have anything in common (no common
  ancestor: nothing is printed and the exit status is 1):
    git merge-base main orphanb; echo $?

WHAT IT DOES
  Walks the commit graph backward from both refs and prints the most
  recent commit reachable from each. Read-only; changes nothing. If the
  two refs share no history, it prints nothing and exits with status 1:
  that silence is the answer ("no common ancestor"), not a failure.
```

> **Picture** — `git merge-base` and `--is-ancestor` on a graph where `main` and `feature/priority` each have one commit beyond `36c970b`.

```
  * d4af7a4  feature/priority
  | * 6ff05dc  main
  |/
  * 36c970b   <- merge-base prints this: the newest commit both reach

  walk back from main:              6ff05dc -> 36c970b
  walk back from feature/priority:  d4af7a4 -> 36c970b

  --is-ancestor 36c970b main   -> exit 0 (yes)
  --is-ancestor main 36c970b   -> exit 1 (no: wrong direction)
```

> **Try it 5 — `git merge-base`: where two branches split** · about 4 minutes
>
> The practice graph: `main` and `feature/priority` each have one commit of
> their own. `<h1>`, `<h2>` stand for hashes (yours differ): the same label
> means the same commit.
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
> git branch feature/priority
> git branch feature/priority-old-way
> git branch feature/reporting
> git commit -q --allow-empty -m "Add list() method"
> git switch -q feature/priority
> git commit -q --allow-empty -m "Add setPriority() method"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --graph --all --decorate
> # * <h1> (feature/priority) Add setPriority() method
> # | * <h2> (HEAD -> main) Add list() method
> # |/
> # * <h3> (feature/reporting, feature/priority-old-way) Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — find the split point**
>
> ```bash
> git merge-base main feature/priority
> # <h3>
> git rev-parse main~1
> # <h3>   <- the same commit
> ```
>
> *Shows:* `merge-base` prints the newest commit both branches reach.
>
> **Task 2 — ask a yes/no question with --is-ancestor**
>
> ```bash
> git merge-base --is-ancestor main~1 main
> echo $?
> # 0
> git merge-base --is-ancestor main main~1
> echo $?
> # 1
> ```
>
> *Shows:* exit code 0 means yes, 1 means no; the direction matters.
>
> **Task 3 — two histories with nothing in common**
>
> ```bash
> git switch -q --orphan orphanb
> git commit -q --allow-empty -m "Orphan root"
> git merge-base main orphanb
> echo $?
> # 1
> ```
>
> *Shows:* no common ancestor means no output and exit code 1.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git branch --contains`

```
NAME
  git branch --contains <commit> — which branches can reach this commit

SYNTAX
  git branch --contains <commit>

OPTIONS
  <commit>   the commit to test; usually a hash from git log or merge-base

WHY
  Answers "which branches have this commit?" directly, instead of
  manually walking git log on each branch.

PRECONDITION
  # Requires: <commit> to exist as an object (it does not need to be
  #   reachable from anywhere for the object itself to exist)

SCENARIOS
  Real life: you ask which binders in the office hold a copy of one
  particular page.
  Confirm a commit is shared history, not unique to one branch:
    git branch --contains 36c970b

WHAT IT DOES
  Walks the commit graph from each existing branch ref and checks
  whether the target commit appears in that walk. An empty result means
  the commit is currently unreachable from every existing branch — not
  that the commit doesn't exist.
```

**Reading the output.** Each line is one branch name, and `*` marks the
branch you are on. A branch is listed when the commit is reachable from
its tip. A commit that existed before the branches split is listed under
every branch; a commit made after the split is listed under one. An empty
list means no branch reaches the commit.

> **Picture** — which branches `--contains` lists, on the same graph with two more branches at `36c970b`.

```
  * d4af7a4  feature/priority
  | * 6ff05dc  main
  |/
  * 36c970b  feature/priority-old-way, feature/reporting

  git branch --contains 36c970b  -> all four branches
  git branch --contains 6ff05dc  -> main
  git branch --contains d4af7a4  -> feature/priority
```

> **Try it 6 — `git branch --contains`: which branches reach a commit** · about 3 minutes
>
> The practice graph again. `<h1>`, `<h2>` stand for hashes (yours differ):
> the same label means the same commit.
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
> git branch feature/priority
> git branch feature/priority-old-way
> git branch feature/reporting
> git commit -q --allow-empty -m "Add list() method"
> git switch -q feature/priority
> git commit -q --allow-empty -m "Add setPriority() method"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --graph --all --decorate
> # * <h1> (feature/priority) Add setPriority() method
> # | * <h2> (HEAD -> main) Add list() method
> # |/
> # * <h3> (feature/reporting, feature/priority-old-way) Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — a commit all branches share**
>
> ```bash
> git branch --contains main~1
> #   feature/priority
> #   feature/priority-old-way
> #   feature/reporting
> # * main
> ```
>
> *Shows:* the shared commit is reachable from every branch.
>
> **Task 2 — a commit only main has**
>
> ```bash
> git branch --contains main
> # * main
> ```
>
> *Shows:* `main`'s own newest commit is on `main` only.
>
> **Task 3 — a commit only one branch has**
>
> ```bash
> git branch --contains feature/priority
> #   feature/priority
> ```
>
> *Shows:* the `setPriority()` commit is on `feature/priority` only.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `git branch --merged` / `--no-merged`

```
NAME
  git branch --merged      branches fully reachable from current HEAD
  git branch --no-merged   branches with commits NOT reachable from HEAD

SYNTAX
  git branch --merged
  git branch --no-merged

OPTIONS
  (none — both are relative to the CURRENT branch, i.e. HEAD)

WHY
  Answers a very common real question before cleanup: "which of these
  branches are safe to delete because everything in them is already
  elsewhere?" This is precisely what git branch -d's refusal (Demo 09)
  checks internally before allowing a delete.

PRECONDITION
  # Both are relative to HEAD, not to any fixed branch like main — the
  #   same command run from a different branch can give a different
  #   answer
  # HEAD here simply means "the branch you are on"; Demo 11 explains
  #   HEAD itself
  # No merge has happened yet in this series (merging is Demo 13), so
  #   "merged" here means "reachable from HEAD" — the same test Demo 13
  #   will later apply to real merges

SCENARIOS
  Real life: before tidying a shelf you check which notebooks are
  already fully copied into the master binder, so you can bin them.
  Before cleanup, from main:
    git switch main && git branch --merged
    git switch main && git branch --no-merged

WHAT IT DOES
  Walks the commit graph from each existing branch ref and checks
  whether the current HEAD's walk also reaches that branch's tip
  (--merged) or does not (--no-merged).
```

**Reading the output.** Both commands print one branch name per line
(`*` marks the current branch), and every branch appears in exactly one
of the two lists. `--merged` lists each branch whose tip `HEAD` can
reach, including the current branch itself, because a tip reaches
itself. `--no-merged` lists each branch with at least one commit `HEAD`
cannot reach. In the example below `HEAD` is `main`: three branches sit
at commits `main` already has, so they are merged; `feature/priority` has
a commit `main` lacks, so it is not.

> **Picture** — what `--merged` and `--no-merged` list, from two starting points.

```
  * d4af7a4  feature/priority
  | * 6ff05dc  main
  |/
  * 36c970b  feature/priority-old-way, feature/reporting

  HEAD on main:
    --merged     main, feature/priority-old-way, feature/reporting
    --no-merged  feature/priority          (d4af7a4: main cannot reach it)

  HEAD on feature/priority:
    --merged     feature/priority, feature/priority-old-way,
                 feature/reporting
    --no-merged  main                      (6ff05dc: not reachable)
```

> **Try it 7 — `git branch --merged` and `--no-merged`** · about 4 minutes
>
> The answers depend on the branch you are standing on. `<h1>`, `<h2>` stand
> for hashes (yours differ): the same label means the same commit.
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
> git branch feature/priority
> git branch feature/priority-old-way
> git branch feature/reporting
> git commit -q --allow-empty -m "Add list() method"
> git switch -q feature/priority
> git commit -q --allow-empty -m "Add setPriority() method"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --graph --all --decorate
> # * <h1> (feature/priority) Add setPriority() method
> # | * <h2> (HEAD -> main) Add list() method
> # |/
> # * <h3> (feature/reporting, feature/priority-old-way) Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — from main**
>
> ```bash
> git branch --merged
> #   feature/priority-old-way
> #   feature/reporting
> # * main
> git branch --no-merged
> #   feature/priority
> ```
>
> *Shows:* branches whose tip `main` reaches are merged; `feature/priority`
> has a commit `main` cannot reach.
>
> **Task 2 — from feature/priority**
>
> ```bash
> git switch -q feature/priority
> git branch --merged
> # * feature/priority
> #   feature/priority-old-way
> #   feature/reporting
> git branch --no-merged
> #   main
> ```
>
> *Shows:* the same commands give different lists, because both are relative
> to `HEAD`.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Common question — can I switch branches with uncommitted changes?

**Where an uncommitted edit lives.** A branch is a name for a commit. An
uncommitted edit is in no commit, so it is on no branch: it lives in the
working directory (and, once staged, in the index), and there is one of
each per repository. That is why a switch can bring an edit along: there
is nothing on the old branch for it to stay behind on.

**Untracked files.** A file Git has never been told about (`git status`
shows it as `"??"`) is in no commit and not in the index either, so it
belongs to no branch. A switch leaves it alone. There is one exception:
if the target commit has a tracked file at the same path, writing that
file would destroy your untracked one, so Git refuses with `The following
untracked working tree files would be overwritten by checkout` and
changes nothing; move or remove your file first.

**What a switch does to your files.** `git switch` moves `HEAD`, then
makes the index and the working directory match the target commit, but
only for files whose content differs between the current commit and the
target commit. A file that is the same in both commits is left alone,
edits included, and an edit you already staged stays staged. A file that
differs is rewritten to the target's version, in the index and in the
working directory.

**The rule that follows,** file by file:

- same in both commits: left alone, so your edit stays (staged or not)
  and the switch succeeds;
- different in the two commits, and you have no edit: rewritten, and the
  switch succeeds;
- different in the two commits, and you have an uncommitted edit (staged
  or not): rewriting would destroy the edit, so Git refuses, prints
  `Aborting` and changes nothing;
- untracked, and the target commit has no file at that path: left alone;
- untracked, and the target commit tracks a file at that path: Git
  refuses and changes nothing.

Two options override the refusal on purpose: `--merge` (`-m`) carries the
edit into a three-way merge with the target's version, and
`--discard-changes` (`-f`) throws the edit away. This demo uses neither.
Git never discards an edit silently. The example below runs these cases.

> **Version note:** with `--merge`, a conflict on Git 2.56.1 also
> saves your edit as a stash entry (`stash@{0}: autostash while switching
> to '<branch>'`) and prints "Your local changes are stashed, however
> applying them resulted in conflicts", so check `git stash list`. Git
> 2.43.0 only left conflict markers in the file and created no stash.

> **Picture** — the three places a file can live, before and after `git switch feature`: the commit, the index and the working directory. Only files that differ between the two commits are rewritten.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE  on main     HEAD commit  index    working directory             │
│          a.txt       a            a        a                             │
│          b.txt       b            b        b + your edit                 │
│          notes.txt   (none)       (none)   notes   (untracked)           │
│                                                                          │
│  git switch feature                                                      │
│                                                                          │
│  AFTER   on feature  HEAD commit  index    working directory             │
│          a.txt       a2           a2       a2              rewritten     │
│          b.txt       b            b        b + your edit   kept          │
│          new.txt     n            n        n               added         │
│          notes.txt   (none)       (none)   notes           kept          │
│          feature changed a.txt to a2 and added new.txt                   │
│          a staged edit to b.txt would travel the same way, still staged  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Try it 8 — switching branches with uncommitted edits** · about 7 minutes
>
> Files `a.txt` and `b.txt` on both branches; `feature` changes `a.txt` and
> adds `new.txt`. Edits, staged edits and untracked files each behave
> differently. Long output lines are wrapped.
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
> printf "a\n" > a.txt
> printf "b\n" > b.txt
> git add a.txt b.txt
> git commit -q -m "Add a and b"
> git switch -q -c feature
> echo a2 >> a.txt
> echo n > new.txt
> git add a.txt new.txt
> git commit -q -m "Change a, add new.txt"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> #   feature
> # * main
> git diff --name-only main feature
> # a.txt
> # new.txt
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — a file the branches differ on, with no edit**
>
> ```bash
> git switch -q feature
> cat a.txt
> # a
> # a2
> git switch -q main
> cat a.txt
> # a
> ```
>
> *Shows:* `a.txt` is rewritten to each branch's version and both switches
> succeed: there is no edit to lose.
>
> **Task 2 — edit a file the branches agree on**
>
> ```bash
> echo y >> b.txt
> git switch feature
> # Switched to branch 'feature'
> # M    b.txt
> git status -s
> #  M b.txt   <- the edit came along
> ```
>
> *Shows:* `b.txt` is the same on both branches, so the edit comes along;
> Git lists the file it carried over.
>
> **Task 3 — edit a file the branches differ on**
>
> ```bash
> git switch -q main
> git restore b.txt
> echo local >> a.txt
> git switch feature
> # error: Your local changes to the following files would be overwritten by
> #   checkout:
> #     a.txt
> # Please commit your changes or stash them before you switch branches.
> # Aborting
> git status -s
> #  M a.txt
> ```
>
> *Shows:* `a.txt` differs, so Git refuses and your edit stays where it is.
>
> **Task 4 — the way out: stash, switch, come back**
>
> ```bash
> git stash -q
> git switch -q feature
> git switch -q main
> git stash pop -q
> git status -s
> #  M a.txt
> ```
>
> *Shows:* a stash lets the switch happen; `stash pop` brings the edit back.
>
> **Task 5 — an untracked file that neither branch has**
>
> ```bash
> git restore a.txt
> echo notes > notes.txt
> git switch feature
> # Switched to branch 'feature'
> git status -s
> # ?? notes.txt
> git switch -q main
> ```
>
> *Shows:* an untracked file belongs to no branch, so it stays through the
> switch.
>
> **Task 6 — an untracked file at a path the other branch tracks**
>
> ```bash
> echo mine > new.txt
> git switch feature
> # error: The following untracked working tree files would be overwritten by
> #   checkout:
> #     new.txt
> # Please move or remove them before you switch branches.
> # Aborting
> git status -s
> # ?? new.txt
> # ?? notes.txt
> cat new.txt
> # mine
> rm new.txt
> git switch feature
> # Switched to branch 'feature'
> ```
>
> *Shows:* `feature` tracks `new.txt`, so writing it would destroy your
> file: Git refuses and changes nothing. After you remove it, the switch
> works.
>
> **Task 7 — a staged edit**
>
> ```bash
> git switch -q main
> echo b2 >> b.txt
> git add b.txt
> git switch feature
> # Switched to branch 'feature'
> # M    b.txt
> git status -s
> # M  b.txt
> # ?? notes.txt
> ```
>
> *Shows:* `b.txt` is the same on both branches, so the staged edit travels
> and stays staged (`"M "`); the untracked `notes.txt` is still there.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Table** — the rule above as a table.

| The file you edited … | `git switch` to the other branch | Then |
|---|---|---|
| holds the **same** content on both branches (`b.txt`) | succeeds; the edit comes along (`" M"`) | nothing to do |
| holds **different** content, and you have **no** edit in it | succeeds; the file is rewritten to the other branch's version | nothing to do |
| holds **different** content on the two branches (`a.txt`) | refused: "Your local changes … would be overwritten" | commit; or stash, switch, then `git stash pop` |
| holds the **same** content on both branches, and the edit is **staged** | succeeds; the edit stays staged (`"M "`) | nothing to do |
| is **untracked**, and the other branch has no file at that path | succeeds; the file stays (`"??"`) | nothing to do |
| is **untracked**, and the other branch tracks a file at that path | refused: "The following untracked working tree files would be overwritten" | move or remove your file, then switch |

> **Forward reference:** this demo lists only local branches. `git
> branch -vv`, `-a` and `-r` — which add upstream tracking and
> remote-tracking branches — arrive with remotes (Demos 17–18), where
> there is something to track.

---

### Reconnecting to Demo 09 — reachability is *why* the recovery worked

A commit is not "in" a branch. A branch is a name that starts a walk back
through parent pointers (Part 1), and `git log --all` starts one walk
from every ref. Deleting a branch removes one name, so one starting point
disappears; nothing else changes. What follows depends on whether
another walk still passes through the branch's commits:

- If the commits are also reachable from another ref, `--all` shows
  exactly what it showed before.
- If a commit was reachable only from the deleted branch, no walk reaches
  it any more, so `--all` stops listing it. The commit object is still in
  `.git/objects/`; only the way to *find* it has gone.

That is why Demo 09's recovery worked: the reflog still remembered the
hash, and `git branch <name> <hash>` gave the commit a name again, which
makes it reachable. The example below deletes three branches in turn: two
whose commits are shared, then one whose last commit is unique.

> **Try it 9 — deleting a branch and getting the commit back** · about 5 minutes
>
> Reachability decides what `--all` shows; the object survives. `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit.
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
> git branch feature/priority
> git branch feature/priority-old-way
> git branch feature/reporting
> git commit -q --allow-empty -m "Add list() method"
> git switch -q feature/priority
> git commit -q --allow-empty -m "Add setPriority() method"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline --graph --all --decorate
> # * <h1> (feature/priority) Add setPriority() method
> # | * <h2> (HEAD -> main) Add list() method
> # |/
> # * <h3> (feature/reporting, feature/priority-old-way) Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — before deleting anything**
>
> ```bash
> git log --all --oneline | sort -k2
> # <h2> Add list() method
> # <h1> Add setPriority() method
> # <h3> Initial commit
> lost=$(git rev-parse feature/priority)
> ```
>
> *Shows:* three commits (`sort` only keeps the order stable); the variable
> keeps the hash of the `setPriority()` commit.
>
> **Task 2 — delete the two branches with no unique work**
>
> ```bash
> git branch -d feature/reporting
> # Deleted branch feature/reporting (was <h3>).
> git branch -D feature/priority-old-way
> # Deleted branch feature/priority-old-way (was <h3>).
> git log --all --oneline | sort -k2
> # <h2> Add list() method
> # <h1> Add setPriority() method
> # <h3> Initial commit
> ```
>
> *Shows:* `--all` is unchanged: `main` and `feature/priority` still reach
> everything.
>
> **Task 3 — delete the branch with unique work**
>
> ```bash
> git branch -D feature/priority
> # Deleted branch feature/priority (was <h1>).
> git log --all --oneline | sort -k2
> # <h2> Add list() method
> # <h3> Initial commit
> git cat-file -t $lost
> # commit
> ```
>
> *Shows:* the commit leaves `--all`, but the object is untouched.
>
> **Task 4 — bring it back**
>
> ```bash
> git reflog | head -2
> # <h2> HEAD@{0}: checkout: moving from feature/priority to main
> # <h1> HEAD@{1}: commit: Add setPriority() method
> git branch feature/priority-recovered 'HEAD@{1}'
> git log --oneline -1 feature/priority-recovered
> # <h1> Add setPriority() method
> ```
>
> *Shows:* the reflog still knew the hash; a new branch makes the commit
> reachable again.
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Picture** — deleting a branch that holds the only copy of a commit, then giving the commit a name again.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE  36c970b ◄──┬─ 6ff05dc   main ──▶ 6ff05dc                        │
│                     └─ d4af7a4   feature/priority ──▶ d4af7a4            │
│          (two more branches at 36c970b are left out)                     │
│                                                                          │
│  git branch -D feature/priority                                          │
│                                                                          │
│  AFTER   36c970b ◄──┬─ 6ff05dc   main ──▶ 6ff05dc                        │
│                     └─ d4af7a4   no name points here                     │
│          git log --all no longer shows d4af7a4; the object still exists  │
│                                                                          │
│  git branch feature/priority-recovered d4af7a4                           │
│                                                                          │
│  NOW     36c970b ◄──┬─ 6ff05dc   main ──▶ 6ff05dc                        │
│                     └─ d4af7a4   feature/priority-recovered ──▶ d4af7a4  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Table** — when plain `-d` deletes a branch and when it refuses, for three branches: two whose commits `main` already reaches, and one with a commit of its own.

| Branch | Tip reachable from `main`? | `git branch -d` from `main` |
|---|---|---|
| `feature/reporting` | yes | deletes it |
| `feature/priority-old-way` | yes | same state as `feature/reporting`, so `-d` deletes it too |
| `feature/priority` | no | refused: `error: the branch 'feature/priority' is not fully merged` |

Plain `-d` deletes a branch only when its tip is reachable from `HEAD`; `-D` skips that check.

---

## Part 3 — Walkthrough: Branches and Reachability in `taskflow-reach`

> **Map** — which picture or section belongs to which step.

| Step | What happens | Where it is shown |
|---|---|---|
| 2 | create a branch, read its file | the branch-is-a-file picture in Part 1 |
| 3 | `checkout -b` against `switch -c` | the `git switch -c` introduction |
| 4 | two branches diverge | the reachability box in Part 1 |
| 5 | `merge-base` | the `git merge-base` introduction |
| 6 | `--contains`, `--merged`, `--no-merged` | the `--merged` introduction in Part 2 |
| 7 | delete branches with no unique work | the `-d` table in Part 2 |
| 8-9 | delete the branch with unique work, recover it | the deletion picture in Part 2 |
| 10 | rename, final state | the running-state table at the end of this Part |

### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/10-branches-internals/src
mkdir taskflow-reach && cd taskflow-reach
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

export GIT_AUTHOR_DATE="2024-04-01T09:00:00+0000" \
       GIT_COMMITTER_DATE="2024-04-01T09:00:00+0000"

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
}
module.exports = TaskManager;
EOF
git add -A
git commit -m "Initial project structure"

git log --oneline
```

**Expected:** `git init` prints `Initialized empty Git repository in
…/taskflow-reach/.git/`. The commit prints `[main (root-commit) 36c970b]
Initial project structure` (2 files changed, 11 insertions). `git log
--oneline` lists `36c970b Initial project structure`.

> **Black-box command:** `git init -b main` creates an empty repository
> whose first branch is named `main`. It is used here only to get one;
> the command is taught in Demo 02.

### Step 2 — Create a branch, inspect it directly as a plain file

```bash
git branch feature/priority
git branch

cat .git/refs/heads/feature/priority
cat .git/refs/heads/main
```

**Expected:** `git branch` lists `feature/priority` and `* main`. Both
`cat` commands print the identical hash
`36c970be3563abe30f9596dd29d6bf96ba20414d`.

### Step 3 — Compare OLD `checkout -b` and NEW `switch -c`

```bash
git switch main
git checkout -b feature/priority-old-way
git branch --show-current

git switch main
git switch -c feature/reporting
git branch --show-current
```

**Expected:** `git checkout -b feature/priority-old-way` prints
`Switched to a new branch 'feature/priority-old-way'`; `git branch
--show-current` prints the same name. After returning to `main`, `git
switch -c feature/reporting` prints `Switched to a new branch
'feature/reporting'`, and `--show-current` prints `feature/reporting`.

### Step 4 — Create divergent history on two branches

```bash
git switch main
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.list = function() {
  return this.tasks;
};
EOF
git add -A
export GIT_AUTHOR_DATE="2024-04-01T09:30:00+0000" \
       GIT_COMMITTER_DATE="2024-04-01T09:30:00+0000"
git commit -m "Add list() method"

git switch feature/priority
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.setPriority = function(id, level) {
  const task = this.tasks.find(t => t.id === id);
  if (task) task.priority = level;
};
EOF
git add -A
export GIT_AUTHOR_DATE="2024-04-01T10:00:00+0000" \
       GIT_COMMITTER_DATE="2024-04-01T10:00:00+0000"
git commit -m "Add setPriority() method"

git log --oneline --all --graph
```

**Expected:** the `main` commit prints `[main 6ff05dc] Add list()
method` (1 file, 4 insertions). The `feature/priority` commit prints
`[feature/priority d4af7a4] Add setPriority() method` (1 file, 5
insertions). `git log --oneline --all --graph` shows `d4af7a4` and
`6ff05dc` on separate lines converging into `36c970b`.

### Step 5 — Find the divergence point with `git merge-base`

```bash
BASE=$(git merge-base main feature/priority)
echo "shared ancestor: $BASE"

git merge-base --is-ancestor $BASE main
echo "exit=$?"
```

**Expected:** `git merge-base main feature/priority` prints
`36c970be3563abe30f9596dd29d6bf96ba20414d`. `git merge-base
--is-ancestor` on that hash against `main` exits 0.

### Step 6 — Query reachability directly

```bash
BASE=$(git merge-base main feature/priority)
git branch --contains $BASE

git branch --contains 6ff05dc

git switch main
git branch --merged
git branch --no-merged
```

**Expected:** `git branch --contains` on the shared ancestor lists all
four branches, with `feature/priority` marked current. On the `list()`
commit it lists only `main`. After switching to `main`, `git branch
--merged` lists `feature/priority-old-way`, `feature/reporting`, and
`* main`; `git branch --no-merged` lists only `feature/priority`.

### Step 7 — Delete the two branches with no unique work

```bash
git log --all --oneline

git branch -d feature/reporting
git log --all --oneline

git branch -D feature/priority-old-way
git log --all --oneline
```

**Expected:** each `git log --all --oneline` before and after a delete
shows the same three commits — deleting `feature/reporting` and
`feature/priority-old-way` changes nothing, because the commit they
pointed at is still reachable from elsewhere.

### Step 8 — Delete the branch with unique work and watch it vanish

The clock is pinned, so the hashes below match yours.

```bash
git branch -D feature/priority
git log --all --oneline

git cat-file -t d4af7a4
```

**Expected:** `git branch -D feature/priority` prints `Deleted branch
feature/priority (was d4af7a4).` The following `git log --all --oneline`
lists only `6ff05dc` and `36c970b` — `d4af7a4` is gone. `git cat-file -t
d4af7a4` still prints `commit`.

### Step 9 — Recover it, explicitly through the reachability lens

```bash
git reflog -4

git branch feature/priority-recovered d4af7a4
git log --all --oneline
git branch --contains d4af7a4
```

**Expected:** `git reflog -4` lists, among its entries, `d4af7a4
HEAD@{1}: commit: Add setPriority() method`. `git branch
feature/priority-recovered d4af7a4` prints nothing. `git log --all
--oneline` now lists `d4af7a4` again, and `git branch --contains
d4af7a4` prints `feature/priority-recovered`.

### Step 10 — Rename, and verify final state

```bash
git branch -m feature/priority-recovered feature/priority
git branch -v
git status
```

**Expected:** `git branch -v` lists `feature/priority d4af7a4 Add
setPriority() method` and `* main 6ff05dc Add list() method`. `git
status` prints `nothing to commit, working tree clean`.

> **Running state** — what the branch files hold after each walkthrough
> step; "—" means not created yet. The steps do not print every value
> in this table.

| Step | `HEAD` on | `main` | `feature/priority` | `…-old-way` | `…reporting` |
|---|---|---|---|---|---|
| 1 | `main` | `36c970b` | — | — | — |
| 2 | `main` | `36c970b` | `36c970b` | — | — |
| 3 | `feature/reporting` | `36c970b` | `36c970b` | `36c970b` | `36c970b` |
| 4 | `feature/priority` | `6ff05dc` | `d4af7a4` | `36c970b` | `36c970b` |
| 5, 6 | `feature/priority`, then `main` | `6ff05dc` | `d4af7a4` | `36c970b` | `36c970b` |
| 7 | `main` | `6ff05dc` | `d4af7a4` | deleted | deleted |
| 8 | `main` | `6ff05dc` | deleted | deleted | deleted |
| 9 | `main` | `6ff05dc` | `d4af7a4`, as `feature/priority-recovered` | deleted | deleted |
| 10 | `main` | `6ff05dc` | `d4af7a4` (renamed back) | deleted | deleted |

---

## Part 4 — Decision Guide: Which Reachability Question Are You Asking?

| Question | Command | Why this one |
|---|---|---|
| Where did these two branches split? | `git merge-base <ref1> <ref2>` | Prints the exact shared commit |
| Is commit A an ancestor of commit/branch B? (for a script) | `git merge-base --is-ancestor A B` | Silent exit code, no parsing needed |
| Which branches have this commit? | `git branch --contains <commit>` | Lists every branch whose walk reaches it |
| Is this branch safe to delete without losing anything? | `git branch --merged` (from the branch you're comparing against) | Lists branches fully reachable from where you are |
| Which branches have work that would become unreachable if deleted? | `git branch --no-merged` | Flags exactly what `git branch -d` would refuse |
| What does one branch's history look like? | `git log <ref> --oneline` | Scoped to that ref's reachable set |
| What does the whole repository's history look like, across every branch? | `git log --all --oneline` | Union of every existing ref's reachable set |
| A commit seems to have disappeared after a branch delete | `git reflog`, then `git branch <name> <hash>` | Makes the commit reachable again; the object was never touched |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# CREATE / RENAME
# ─────────────────────────────────────────────────────
git branch <name>                 # create without switching
git switch -c <name>              # create AND switch in one step
git switch --orphan <name>        # create a branch with zero parent history
git branch -m <old> <new>         # rename a branch — its reflog moves too

# ─────────────────────────────────────────────────────
# DELETE (recap, Demo 09)
# ─────────────────────────────────────────────────────
git branch -d <name>              # delete — refuses if unmerged
git branch -D <name>              # force-delete, even if unmerged

# ─────────────────────────────────────────────────────
# REACHABILITY
# ─────────────────────────────────────────────────────
git merge-base <ref1> <ref2>              # common ancestor
git merge-base --is-ancestor <A> <B>      # silent yes/no (0=true, 1=false)
git branch --contains <commit>            # which branches reach it
git branch --merged                       # branches fully reachable from HEAD
git branch --no-merged                    # branches with unique work
git log <ref> --oneline                   # commits reachable from one ref
git log --all --oneline                   # union reachable from every ref

# ─────────────────────────────────────────────────────
# RECOVERY (ties directly to reachability)
# ─────────────────────────────────────────────────────
git reflog                        # commits HEAD pointed to, any ref
git branch <name> <hash>          # make a commit reachable again
```

---

## What You Learned

- ✅ Confirmed a branch is literally a small file containing a hash, by
  reading two branches' ref files directly and finding them byte-identical
- ✅ Compared OLD `git checkout -b` and NEW `git switch -c` — same
  result — and saw the "already exists" error from `switch -c`
- ✅ Found exactly where two branches diverged with `git merge-base`, and
  used `--is-ancestor` as a silent, script-friendly yes/no test
- ✅ Used `git branch --contains`, `--merged`, and `--no-merged` to
  answer three different reachability questions about the same commits
- ✅ Re-ran Demo 09's deleted-branch scenario and saw why
  deleting one branch changed nothing in `--all` while deleting another
  made a commit disappear entirely
- ✅ Recovered a deleted branch's commit and confirmed with `git branch
  --contains` that it was reachable again

---

## Key Takeaways

1. **A branch is a 41-byte file containing a commit hash — creating one copies nothing.** Two branches pointing at the same commit have byte-identical ref file contents, and a bare `git branch <name>` never switches you to it (Try it 1).

2. **`git switch -c` and the OLD `git checkout -b` are mechanically identical** — both create the ref at current HEAD and switch to it in one step. Either form gives the same result (Try it 4); `-c` is preferred going forward for the same unambiguous-argument reason `switch` itself was introduced in Demo 08.

3. **Reachability is the single concept underneath `--all`, `--merged`, and branch deletion — and it has nothing to do with when a commit was made.** A commit is reachable from a ref if you can walk backward through parent pointers from that ref and arrive at it; a year-old commit and a five-minute-old commit are equally "reachable or not," purely based on the parent-pointer graph. `git branch --no-merged` flags exactly the branch with a commit not reachable from `main`'s history — the same check `git branch -d` performs before refusing to delete.

4. **`git merge-base` finds exactly where two branches diverged — shown on a real two-branch split (Try it 5).** `git merge-base --is-ancestor` gives the same answer as a silent, script-friendly exit code (0 = true, 1 = false) rather than printed output, and correctly returns false when checked in the wrong direction.

5. **Deleting a branch doesn't touch any commit object — it only removes one path to reach it.** Re-running Demo 09's scenario (Try it 9): deleting a branch whose only commit was shared with other branches changed nothing in `--all`; deleting the branch with a unique commit removed that commit from `--all` entirely — while `git cat-file -t` on that same hash confirmed the object was completely untouched.

6. **This is exactly why Demo 09's recovery worked.** Reachability is a property of the ref graph, not of the object. The reflog remembers `HEAD` having pointed at a commit even after no branch does — giving you back the hash so a plain `git branch <name> <hash>` makes it reachable again, with nothing about the commit itself ever having changed.

7. **`git merge-base` returns nothing — not an error, just silence and a non-zero exit — when two histories share no common ancestor.** With an orphan branch (`git switch --orphan`; Try it 5): this is a real, valid outcome (e.g. two genuinely independent projects), not a malfunction.

8. **`--merged` and `--no-merged` are always relative to the current branch (HEAD), not to some fixed idea of "main."** The same command run from two different branches can give different answers — this is a scripting trap the Interview Prep and Break-Fix sections both cover in more depth.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git branch` | List branches; `*` marks the current one |
| `git branch <name>` | Create a branch pointer at current HEAD — does not switch |
| `git branch --show-current` | Print just the current branch's name |
| `git switch -c <name>` | Create and switch in one step (replaces OLD `checkout -b`) |
| `git switch --orphan <name>` | Create a branch with zero shared history |
| `git branch <name> <hash>` | Create a branch at a given commit, e.g. one found in the reflog |
| `git branch -m <old> <new>` | Rename a branch — moves its reflog too |
| `git checkout -b <name>` | OLD form of `git switch -c <name>` — still works |
| `git branch -d <name>` | Delete — refuses if unmerged |
| `git branch -D <name>` | Force-delete, even if unmerged |
| `git merge-base <ref1> <ref2>` | Find the common ancestor of two refs |
| `git merge-base --is-ancestor <A> <B>` | Silent ancestry test — exit 0/1 |
| `git branch --contains <commit>` | Which branches can reach this commit |
| `git branch --merged` | Branches fully reachable from HEAD |
| `git branch --no-merged` | Branches with work not reachable from HEAD |
| `git switch <name>` | Move to an existing branch |
| `git log <ref> --oneline` | One ref's reachable set |
| `git log --all --oneline` | Union of every existing ref's reachable set |
| `git cat-file -t <hash>` | Confirm an object still exists, independent of reachability |
| `git reflog` | Commits HEAD has pointed to, independent of current refs |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git switch -c <name>` fails with "a branch named '...' already exists" | The branch name is already taken | Choose a different name, or `git switch <name>` if you meant to switch to the existing one |
| `git branch -d <name>` refuses even though you're confident | The branch has commits `git branch --no-merged` would flag — not reachable from your current branch | Confirm with `git branch --no-merged`; use `-D` only if you're certain that work isn't needed |
| `git branch <name>` fails with "is not a valid branch name" | The name breaks a ref-name rule (space, `..`, `~`, `:`, a leading `-` or `.`, a `.lock` ending) | Choose a name without those; the full rules are in Demo 11b |
| `git branch feature` fails with "cannot lock ref … exists; cannot create" | A branch such as `feature/priority` already uses `feature` as a folder (or the reverse) | Pick a name that is not a prefix of an existing branch, or delete/rename the other branch |
| `git merge-base` prints nothing | The two refs share no common ancestor (e.g. orphan branches) — not an error | Confirm with `echo $?` — exit 1 with no output is the expected result here |
| A commit "disappeared" after deleting a branch | It was only reachable from that branch — `--all` no longer includes it | `git reflog` to find the hash, then `git branch <name> <hash>` to make it reachable again |
| `git branch --contains <commit>` shows no branches at all | The commit is currently unreachable from every existing branch | Same recovery as above — find it in `git reflog` first |
| `git switch` refuses with "Your local changes to the following files would be overwritten by checkout" | An uncommitted edit touches a file that differs between the two branches | Commit it, or `git stash` (Demo 09), switch, then `git stash pop`; see "Common question" in Part 2 |
| `git switch` refuses with "The following untracked working tree files would be overwritten by checkout" | The target branch tracks a file at the path of an untracked file of yours | Move or remove your file (or commit it on the branch you are leaving), then switch |
| `cat .git/refs/heads/<branch>` says "No such file" but the branch exists | `git gc` packed the ref: the value now lives in `.git/packed-refs` | `git rev-parse <branch>` still works; read `.git/packed-refs` instead (packed refs: Demo 11b) |
| `git branch --merged` gives a different answer depending which branch you're on | `--merged`/`--no-merged` are always relative to HEAD, not to a fixed branch | Explicitly `git switch` to the branch you actually mean before checking (usually `main`) |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/10-branches-internals/src/break-fix
cd ~/git-mastery-labs/10-branches-internals/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "base" > app.js
git add -A
git commit -m "base commit"
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — try to create a branch that already exists
git branch feature/reporting
git switch -c feature/reporting

# Command 2 — check merge-base between two branches that never diverged
git switch feature/reporting
git merge-base main feature/reporting
echo $?

# Command 3 — assume --merged shows what's SAFE, without checking direction
git switch main
echo "unique work" >> app.js
git add -A
git commit -m "Unique work on main"
git switch feature/reporting
git branch --merged

# Command 4 — force-delete a branch, then look for its commit with --all
echo "important" >> app.js
git add -A
git commit -m "Important unique commit"
git switch main
git branch -D feature/reporting
git log --all --oneline | grep "Important unique commit"
echo "found: $?"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — creating a branch that already exists (from `git branch`,
then `git switch -c`)**

`git branch feature/reporting` succeeds silently the first time. The
second attempt via `git switch -c feature/reporting` fails:
```
fatal: a branch named 'feature/reporting' already exists
```
Not a bug — `-c` refuses to overwrite an existing branch. If the intent
was to switch to it, use `git switch feature/reporting` (no `-c`).

---

**Error 2 — `git merge-base` on branches that never diverged (not
actually an error, but easy to misread)**

This succeeds and prints a hash — the tip of whichever branch is
"behind." Since `feature/reporting` never diverged from `main`, their
merge-base IS `feature/reporting`'s own tip. `echo $?` shows `0`. This
isn't broken — it's the correct answer for two branches with no unique
history on either side yet; it's just easy to expect a "no relationship"
result when actually there's a very close one.

---

**Error 3 — misreading what `--merged` shows (direction matters)**

`git branch --merged` run from `feature/reporting` shows branches
**fully reachable from `feature/reporting`'s current position** — not
"branches safe to delete" in some absolute sense, and not relative to
`main`. Since `main` now has a unique commit `feature/reporting` doesn't
have, `main` itself will NOT appear in `feature/reporting`'s `--merged`
list (only branches reachable from where you currently are qualify).
The fix isn't a broken command — it's checking `--merged`/`--no-merged`
from the branch you're actually asking the question relative to
(usually `main`, when deciding what to clean up).

---

**Error 4 — force-deleting a branch, then searching for its commit in
`--all`**

The `grep` finds nothing (`found: 1`, meaning `grep` had no match) — the
commit is genuinely absent from `--all`'s output, exactly as this demo
predicts: it was only reachable from the now-deleted branch.

This is not data loss. Fix: `git reflog` to find the commit hash (look
for the `commit:` entry matching the message), then
`git branch <name> <hash>` to make it reachable again — confirmed by
re-running `git log --all --oneline` afterward.

</details>

---

## Interview Prep

**Q1. What does it mean, precisely, for a commit to be "on" a branch?**
It means the commit is reachable from that branch's tip — you can start at the branch's ref and walk backward through parent pointers and arrive at that commit. This is not a label stored on the commit itself; commits don't know which branches they're "on." A single commit can be reachable from many branches simultaneously (anything before a divergence point is reachable from every branch that diverged from it), or from none at all, if every branch that once reached it has been deleted or moved. "On a branch" is really shorthand for "reachable from that branch's current tip," and that reachability can change the moment any branch is created, deleted, or moved.

**Q2. How is `git merge-base` actually useful day-to-day, beyond being an internal detail of merging?**
It answers "how far back do these two branches actually share work?" directly and precisely, without manually reading through `git log` on both sides. `git merge-base main feature-x` gives the exact commit both branches can trace back to — useful for understanding how stale a feature branch is relative to `main`, or for scripting (`git diff $(git merge-base main feature-x) feature-x` shows exactly what a branch has added since it diverged, not since some arbitrary earlier point). `git merge-base --is-ancestor` is the scriptable yes/no version — useful in CI or hooks that need to check "has this branch already incorporated commit X?" without parsing text output.

**Q3. A teammate says `git branch --merged` should be safe to auto-delete in a script. What's the danger in that assumption?**
`--merged` is relative to whatever branch you're currently on, not to some canonical "main" — the same command run from two different branches can return completely different answers. A branch fully merged into a stale local `main` that hasn't fetched recent changes might still show as `--merged` even if it's actually missing work relative to the real, current `main`. The safer pattern is to explicitly check out or reference the branch you actually mean ("is this merged **into origin/main**?") rather than trusting whatever the current branch happens to be, and to treat `--merged`/`--no-merged` as a starting filter for review, not an unconditional auto-delete signal.

**Q4. Someone force-deleted a branch with `git branch -D` and is worried the work is permanently gone. Explain what actually happened using reachability, not just "check the reflog."**
Deleting a branch removes exactly one thing: the ref file that let you reach those commits by walking from it. It does not touch the commit objects, trees, or blobs in `.git/objects/` — `git cat-file -t` on a commit from a just-deleted branch still returns `commit` (Try it 9), so the object is intact. What changed is the ref graph: before deletion, at least one path existed from some ref to that commit; after, none do, so `git log --all` (which unions every reachable-from-any-ref commit) stops showing it. The reflog isn't a separate backup mechanism so much as a chronological record of ref movements — it remembers that `HEAD` pointed at that commit at some point, which is enough to recover the hash and create a new ref (`git branch <name> <hash>`) that makes the commit reachable again. Nothing about the object itself was ever at risk; only its reachability changed.

**Q5. Why does `git branch -d` (lowercase) refuse to delete a branch with unique commits, and what is it actually checking?**
It's performing the same computation `git branch --no-merged` exposes directly: is every commit reachable from this branch also reachable from `HEAD` (or from the branch's upstream, if one is set)? If yes, deleting the ref loses nothing the current branch does not already have. If the branch has at least one commit not reachable from `HEAD`, `-d` refuses and asks for an explicit override (`-D`). For example, a branch whose commits were also on another branch is refused from `main` and deleted from that other branch, so the check is against `HEAD`, not against every other ref. It is a reachability check, not a "has this been pushed" or "is this important" check.

---

## What's Next

**Next: Demo 11 — HEAD & Detached HEAD State.**
This demo treated `.git/HEAD` as a simple pointer alongside branch refs;
Demo 11 makes that mechanic fully explicit — exactly which file changes,
in which state, on every commit and every switch. It covers detached HEAD
in depth: entering it deliberately with `git switch --detach`, making
experimental commits safely, the safer pattern of branching *before*
switching away rather than recovering after, `git switch -` as a "go
back" shortcut, and the closing half of the OLD/NEW split this series has
been tracking since Demo 08 — `git checkout <hash>` versus `git switch
--detach`.

Following that: Demo 11b, which looks at the whole ref store and its commands, then Demo 12a/12b/12c, GUI tooling, and Section 3 is complete.

---

## References

| Topic | Resource |
|---|---|
| git-branch documentation | https://git-scm.com/docs/git-branch |
| git-merge-base documentation | https://git-scm.com/docs/git-merge-base |
| git-switch documentation | https://git-scm.com/docs/git-switch |
| Pro Git — Git Branching Basics | https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell |
| Pro Git — Git Internals: Maintenance and Data Recovery | https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery |

---

## Appendix — Anki Cards

**10-branches-internals-anki.csv:**

```
#deck:git-mastery-labs::Section 3 - Branching & Navigation::10-branches-internals
#separator:Comma
#columns:Front,Back,Tags
"What is a Git branch, mechanically? What happens when you create one?","A branch is a small file under .git/refs/heads/ containing a single commit hash — nothing more. Creating a branch (git branch <name>) writes one new file containing the current HEAD's hash. No files, commits, or history are copied or duplicated. Two branches pointing at the same commit have byte-identical ref file contents until one of them advances with a new commit. Creating a branch this way never switches you to it.","demo10 branch internals pointer"
"What is the difference between git checkout -b <name> and git switch -c <name>?","Mechanically identical — both create a new branch ref at the current HEAD and switch to it in one step. git switch -c is preferred going forward for the same reason git switch itself was introduced: its argument can only ever mean a branch, never ambiguous with a file path the way checkout can be.","demo10 switch-c checkout-b old-new-split"
"What does it mean for a commit to be 'reachable' from a ref?","You can start at that ref and walk backward through parent pointers, arriving at the commit. This is not a label stored on the commit — a single commit can be reachable from many refs simultaneously (anything before a divergence point), or from none, if every ref that once reached it is gone. 'On a branch' really means 'reachable from that branch's current tip.' Reachability depends only on the parent-pointer graph, not on when a commit was made.","demo10 reachability definition"
"What does git merge-base <ref1> <ref2> return, and what happens if the two refs share no history?","It returns the most recent commit reachable from BOTH refs — their common ancestor, i.e. where they diverged. If the two histories share no common ancestor at all (e.g. two independent orphan branches), it prints nothing and exits 1 — a valid outcome, not an error.","demo10 merge-base common-ancestor"
"What is git merge-base --is-ancestor for, and how does it differ from plain git merge-base?","It's a silent, script-friendly yes/no ancestry test: git merge-base --is-ancestor A B checks whether A is reachable from B, returning only an exit code (0 = yes, 1 = no) with no printed output — useful in scripts and hooks, unlike plain merge-base which prints the common-ancestor hash.","demo10 merge-base is-ancestor scripting"
"What does git branch --contains <commit> show, and what does it actually check?","It lists every branch from which the given commit is reachable — i.e. every branch whose walk-back-through-parents eventually arrives at that commit. A commit before any divergence point typically shows up under every branch; a commit unique to one line of work shows up only there. An empty result means the commit is currently unreachable from every existing branch.","demo10 branch-contains reachability"
"What is the difference between git branch --merged and git branch --no-merged, and what are they relative to?","Both are relative to the CURRENT branch (HEAD), not some absolute 'main'. --merged lists branches fully reachable from HEAD's current position — safe to delete without losing reachability anywhere. --no-merged lists branches with at least one commit NOT reachable from HEAD — deleting these with -d would be refused, because -d checks the branch against HEAD.","demo10 branch-merged branch-no-merged relative-to-head"
"A branch was force-deleted with git branch -D. Does this delete any commit objects?","No. Deleting a branch removes only the ref file — the path used to reach those commits by walking parent pointers. The commit, tree, and blob objects in .git/objects/ are completely untouched: git cat-file -t still returns 'commit' for a hash from the deleted branch. What changed is the ref graph: no remaining ref's walk arrives at that commit anymore, so it disappears from git log --all.","demo10 branch-delete objects reachability"
"Why did Demo 09's git reflog + git branch <name> <hash> recovery work, explained through reachability?","Reachability is a property of the ref graph, not of the object itself — the object was never at risk. The reflog is a chronological record of where HEAD has pointed, independent of current refs, so it still remembered the commit even after no branch pointed to it. Finding the hash there and running git branch <name> <hash> creates a new path to reach the commit — nothing about the commit changes; only its reachability is restored.","demo10 reachability reflog recovery demo09-connection"
"Why does git branch -d refuse to delete a branch with unmerged commits, described in terms of reachability rather than just 'it checks for unmerged work'?","-d checks whether every commit reachable from the branch being deleted is also reachable from HEAD (or from the branch's upstream, if one is set). If yes, the delete loses nothing the current branch lacks. If not, -d refuses and asks for the explicit -D override. Example: a branch whose commit was also on another branch was refused from main, and deleted from that other branch — so the check is against HEAD, not against every other ref.","demo10 branch-delete unmerged safety-check reachability"
"A branch was renamed with git branch -m. What happens to its reflog?","The reflog moves with it — git reflog show <new-name> lists both the original creation entry and a new 'Branch: renamed ...' entry, and the old name is no longer resolvable at all afterward. Renaming is implemented as moving the ref file, and the reflog file that tracks that ref's history moves along with it.","demo10 branch-rename reflog"
"git branch --merged is run from feature-x and does not list main, even though main has no unique work missing from feature-x. What is the likely explanation?","--merged is relative to the CURRENT branch (HEAD), not to main specifically. If main has ANY commit not reachable from feature-x's current tip — even one made after feature-x branched off — main will not appear in feature-x's --merged list. Check --merged/--no-merged from the branch you actually mean to compare against, usually main, rather than trusting whichever branch happens to be checked out.","demo10 branch-merged direction scripting-trap"
"You have an uncommitted edit and run git switch to another branch. When does the edit come along, and when is the switch refused?","The edit comes along when the target branch has the same content for that file, because nothing needs overwriting. The switch is refused ('Your local changes ... would be overwritten by checkout') when the target branch has different content for a file you edited. Nothing is lost either way; commit or stash first, then switch.","demo10 switch uncommitted refused stash"
"You have an untracked file notes.txt and run git switch to another branch. When does Git refuse?","Only when the target branch tracks a file at the same path: writing it would destroy your untracked file, so Git prints 'The following untracked working tree files would be overwritten by checkout' and changes nothing. Otherwise the untracked file stays where it is, because it belongs to no commit and so to no branch.","demo10 switch untracked refused"
```

---

## Appendix — Quiz

**10-branches-internals-quiz.md:**

````markdown
# Quiz — Demo 10: Branches — How They Work Internally

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 11.

---

**Q1.** What does `git branch -m <old> <new>` actually do, mechanically?

- A) Creates a new branch and deletes the old one, losing the reflog
- B) Only updates the display name; the underlying file keeps the old name
- C) Renames the ref file itself, including moving its associated reflog to the new name
- D) Requires the branch to be checked out first

<details>
<summary>Answer</summary>

**C** — `git reflog show <new-name>` after a rename shows
both the original "Created from ..." entry and a new "Branch: renamed
..." entry — the reflog moved along with the ref file. The old name is
no longer resolvable at all afterward.

</details>

---

**Q2.** You run `git branch feature-x` (no `-c`, no `switch`). What
happens to your current position?

- A) You're switched to `feature-x` automatically
- B) You enter detached HEAD
- C) Git asks you to confirm before switching
- D) Nothing — you remain on whatever branch you were on; the new branch is created but not checked out

<details>
<summary>Answer</summary>

**D** — after `git branch feature/priority`,
`git branch` still showed `*` next to `main`. Creating a branch this way
only writes the ref file — it never touches `HEAD`.

</details>

---

**Q3.** What does `git log feature-x --oneline` show, compared to
`git log --all --oneline`?

- A) Identical output always
- B) `git log <ref>` requires `--oneline`; `--all` does not
- C) `git log <ref>` only works on the current branch, never another one
- D) Only commits reachable from `feature-x`'s tip, vs. the union of everything reachable from every existing ref

<details>
<summary>Answer</summary>

**D** — `git log <ref>` scopes the traversal to that one ref's reachable
set. `--all` unions the reachable sets of every existing branch and tag.
The two only look identical when there's no divergence anywhere in the
repo yet.

</details>

---

**Q4.** What does `git switch --orphan <name>` create?

- A) A detached HEAD with no branch name at all
- B) A branch that starts with zero parent history — no shared ancestor with any existing branch
- C) A branch that automatically merges with main
- D) A temporary branch deleted after the next commit

<details>
<summary>Answer</summary>

**B** — `merge-base` between an orphan branch and `main`
returned no common ancestor (exit 1, no output) — confirming the orphan
branch's first commit shares no history with anything else in the repo.

</details>

---

**Q5.** `git merge-base --is-ancestor A B` — what do exit codes 0 and 1
specifically mean?

- A) 0 = error occurred; 1 = success
- B) 0 = branches are identical; 1 = branches have diverged
- C) 0 = A is reachable from B (true); 1 = A is not reachable from B (false)
- D) Exit codes are irrelevant — only the printed hash matters

<details>
<summary>Answer</summary>

**C** — in both directions: checking the shared ancestor as
an ancestor of `main` returned exit 0 (true); checking `main`'s tip as
an ancestor of the shared ancestor (the wrong direction) returned exit 1
(false). No output is printed either way — only the exit code carries
the answer.

</details>

---

**Q6.** Two branches both point at the same commit. What is true of
their ref files under `.git/refs/heads/`?

- A) They are two separate files with byte-identical content — the same hash, duplicated
- B) Only one actually stores the hash; the other references it indirectly
- C) Git merges them into a single file automatically
- D) They share one physical file via a symlink

<details>
<summary>Answer</summary>

**A** — `cat`-ing both branches' ref files shows the
exact same 40-character hash in each. They're independent files that
happen to contain identical content, not a shared reference.

</details>

---

**Q7.** `git branch --contains <commit>` returns an empty list. What
does this tell you?

- A) The commit is currently unreachable from every existing branch
- B) The command only works on the current branch
- C) The commit was never actually committed
- D) The commit doesn't exist

<details>
<summary>Answer</summary>

**A** — an empty `--contains` result means no existing branch's
walk-back-through-parents arrives at that commit — it's unreachable from
all of them right now, though the object itself may still exist
perfectly intact in `.git/objects/` (e.g. after the branch that reached
it was deleted).

</details>

---

**Q8.** Commit X was made a year ago; commit Y was made yesterday, as a
child of X. Both are on the same branch. Is X's reachability from that
branch's tip dependent on when it was made?

- A) Yes — older commits become unreachable after some time automatically
- B) No — reachability depends only on whether a path of parent pointers exists from the tip to that commit, regardless of dates
- C) No — but only if `git gc` has never run
- D) Yes — commits older than 30 days require the reflog to reach

<details>
<summary>Answer</summary>

**B** — reachability is purely a graph-walk question: can you get from
the tip to X by following parent pointers? Timestamps play no role at
all. A commit from years ago is exactly as "reachable" as one from five
minutes ago, provided the parent chain connects them.

</details>

---

**Q9.** You're on `feature-x`, and `git branch --merged` doesn't list
`main`, even though you believe `main` has no unique work. What is the
most likely explanation?

- A) `--merged` is broken and needs `git gc` to refresh
- B) `--merged` is relative to the CURRENT branch (HEAD); if `main` has even one commit not reachable from `feature-x`'s tip, it won't be listed
- C) `main` can never appear in another branch's `--merged` list
- D) `--merged` only works when run from `main` itself

<details>
<summary>Answer</summary>

**B** — `--merged`/`--no-merged` are always relative to HEAD, not to a
fixed idea of "main." A script or habit that trusts `--merged` from
whatever branch happens to be checked out can give a misleading answer
if `main` has moved since the comparison branch diverged.

</details>

---

**Q10.** Deleting a branch with `git branch -D` changes which of the
following?

- A) The ref graph only — which refs exist, and therefore what is reachable; the objects themselves are untouched
- B) The commit objects the branch pointed to, which are deleted from `.git/objects/`
- C) The reflog entries for every other branch in the repository
- D) Nothing changes until the next `git gc` run

<details>
<summary>Answer</summary>

**A** — `git cat-file -t` on a commit from a just-deleted
branch still returns `commit`. Deleting a branch removes exactly one
ref file — one path to reach those commits — and nothing else.

</details>

---

**Q11.** `main` and `feature` hold identical content for `config.txt`
but different content for `app.js`. You are on `main` with an uncommitted
edit. Which statement is correct?

- A) `git switch feature` always refuses while any uncommitted edit exists
- B) An uncommitted edit to `config.txt` comes along to `feature`; an uncommitted edit to `app.js` makes the switch refuse
- C) Git silently discards uncommitted edits to files that differ between the branches
- D) Both edits come along, and Git merges them into `feature`'s `app.js`

<details>
<summary>Answer</summary>

**B** — Git only refuses when carrying the
edit would overwrite different content on the target branch. Nothing is
ever discarded silently; the repair is a commit or a stash.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (11/11) | Import the Anki cards and move to Demo 11 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````