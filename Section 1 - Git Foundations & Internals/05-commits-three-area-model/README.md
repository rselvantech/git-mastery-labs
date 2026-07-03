# Demo 05 — Commits & The Three-Area Model

## Overview

In Demo 04 you built tree objects two different ways — with `git mktree` by hand,
and with `git write-tree` from a populated index — and ended with a verified root
tree hash. The tree exists, but nothing in Git points to it yet. A commit is the
object that gives a tree permanence: it records who created it, when, why, and
what came before it.

In this demo you build commit objects manually using plumbing commands, then
switch to `git commit` and observe exactly what it does. By the end you will
understand what HEAD and branch refs are, how parent pointers create the commit
chain, and why author and committer are two different fields.

**What this demo covers:**

- Commit objects — structure, fields, and what each field stores
- `git commit-tree` — creating commit objects from tree hashes
- Root commit — the first commit with no parent pointer
- Parent pointers — how the commit chain is built
- `git cat-file -p` on commit objects — reading every field
- `git commit` (porcelain) — what it does internally, step by step
- HEAD and branch refs — what they are and where they live on disk
- Author vs committer — when they differ and why it matters
- `git log` — surface-level introduction to traverse the commit chain

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 04 complete | Tree objects and staging area understood | `git cat-file -t <any-hash>` works |
| Git version | 2.28.0 or newer | `git --version` |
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
| Branch ref | What a branch is in Git's model — a file containing a commit hash |
| Detached HEAD | What it means, when it happens, forward pointer to Demo 08 |
| Author vs committer | When they are the same, when they differ, and which commands change each |
| `git log` | Surface-level traversal of the commit chain; depth coverage in Demo 07 |

---

## Directory Structure

```
05-commits-three-area-model/
├── README.md                                    # this file
├── 05-commits-three-area-model-anki.csv         # Anki flashcard deck
├── 05-commits-three-area-model-quiz.md          # standalone quiz
└── src/
    ├── demo-app/                                # isolated repo for this demo
    └── break-fix/                               # isolated break-fix environment
```

```
# .gitignore entries for this demo
src/demo-app/
src/break-fix/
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

A commit object is a text file stored as a compressed blob in `.git/objects/`.
It contains exactly these fields — no more, no less:

```
┌──────────────────────────────────────────────────────────────────┐
│  COMMIT OBJECT                                                   │
│                                                                  │
│  tree     <sha1>        hash of the root tree this commit       │
│                         points to                               │
│                                                                  │
│  parent   <sha1>        hash of the parent commit               │
│                         (absent in the root commit only)        │
│                                                                  │
│  author   name email    who wrote the change                    │
│           timestamp     Unix timestamp + timezone offset        │
│                                                                  │
│  committer name email   who created this commit object          │
│            timestamp    (same as author on local commits;       │
│                          differs after rebase/cherry-pick)      │
│                                                                  │
│  <blank line>                                                    │
│                                                                  │
│  commit message         first line = subject                    │
│                         blank line = separator                  │
│                         remaining lines = body (optional)       │
│                                                                  │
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
tree and message but a different parent hash and a new committer timestamp.
Because the parent and timestamp fields change, every rebased commit gets a
new SHA-1 hash, even if the files inside are byte-for-byte identical to the
originals. The original commits are not modified — they remain in
`.git/objects/` as orphans until `git gc` removes them. Rebase is covered
in full in Demo 15.

### The root commit

The very first commit in a repository has no parent. It is the only commit
where the `parent` line is absent. Every other commit has at least one parent
(merge commits have two). The root commit is the anchor of the entire chain.


---

## Part 2 — Walkthrough: Building Commits with Plumbing Commands

### Command introduction — git commit-tree

```
NAME
  git commit-tree — create a commit object from a tree hash

SYNTAX
  git commit-tree <tree-hash> -m "<message>"
  git commit-tree <tree-hash> -p <parent-hash> -m "<message>"

OPTIONS
  -m   commit message (use multiple -m flags for subject + body)
  -p   parent commit hash (omit for root commit; use once per parent)

WHY
  git commit lets you record a tree as a named point in history — adding
  author, timestamp, message, and parent chain that git log can traverse.
  You use it directly here to see exactly what git commit (porcelain) does
  internally in its third step, before relying on the porcelain to do it
  invisibly in Part 5.

PRECONDITION
  A tree object must already exist (produced by git write-tree or git mktree).
  # Requires: a tree hash from git write-tree or git mktree
  # Fails with: "error: must give exactly one sha1" if tree hash is missing
  Author and committer identity must be set via git config user.name/email
  or GIT_AUTHOR_NAME/GIT_COMMITTER_NAME env vars.
  # Fails with: "Author identity unknown" if neither config nor env vars are set

SCENARIOS
  Root commit (first commit, no parent):
    git commit-tree <tree> -m "message"
    No -p flag. Produces a commit with no parent line.
  Child commit (all subsequent commits):
    git commit-tree <tree> -p <parent-hash> -m "message"
    -p flag required. Omitting -p silently creates a second root commit,
    disconnected from the chain — no error, wrong result.
  Every git commit call (porcelain):
    git commit calls git commit-tree internally as its third step, after
    git write-tree and reading the current parent from HEAD.

WHAT IT DOES
  1. Reads the tree hash provided
  2. Reads GIT_AUTHOR_NAME, GIT_AUTHOR_EMAIL, GIT_AUTHOR_DATE (from env
     or git config) for the author field
  3. Reads GIT_COMMITTER_NAME, GIT_COMMITTER_EMAIL, GIT_COMMITTER_DATE
     (from env or git config) for the committer field
  4. Records the current Unix timestamp if no date env vars are set
  5. Writes a commit object to .git/objects/
  6. Returns the SHA-1 of the new commit object

  Does NOT update HEAD or any branch ref.
  Does NOT touch the index or working directory.
  The commit exists in .git/objects/ but nothing points to it yet.
```

### Step 1 — Set up the demo repository

```bash
cd ~/git-mastery-labs/05-commits-three-area-model/src
mkdir demo-app
cd demo-app
git init

# Set identity locally — git commit-tree and git commit both require
# user.name and user.email to populate the author and committer fields.
# Setting local scope keeps this repo self-contained per the Demo 05
# isolation guarantee, even though global config from Demo 01 would apply.
git config user.name "Demo User"
git config user.email "demo@lab.local"

# Create the same demo-app project used in Demo 04 for continuity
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

# Stage everything — this is the starting point for all commit work
git add -A

# Verify the index has all four files staged
git ls-files -s
# 100644 <hash>  0    .env.example
# 100644 <hash>  0    README.md
# 100644 <hash>  0    src/app.js
# 100644 <hash>  0    src/utils/helpers.js

# Confirm no commits exist yet — this is the root commit scenario
git log
# fatal: your current branch 'main' does not have any commits
# This is expected — we have objects and a populated index but no commits yet
```

### Step 2 — Write a tree from the current index

```bash
# Check the current object database — only blobs exist at this point
# (4 blobs created by git add -A in Step 1, no trees yet)
git cat-file --batch-all-objects --batch-check
# <hash> blob <size>    ← .env.example blob
# <hash> blob <size>    ← README.md blob
# <hash> blob <size>    ← src/app.js blob
# <hash> blob <size>    ← src/utils/helpers.js blob

# Create tree objects from the staged files
ROOT_TREE=$(git write-tree)
echo "Root tree: $ROOT_TREE"

# Check the object database again — 3 new tree objects created
git cat-file --batch-all-objects --batch-check
# <hash> blob <size>    ← .env.example blob (unchanged)
# <hash> blob <size>    ← README.md blob (unchanged)
# <hash> blob <size>    ← src/app.js blob (unchanged)
# <hash> blob <size>    ← src/utils/helpers.js blob (unchanged)
# <hash> tree <size>    ← utils/ tree (NEW)
# <hash> tree <size>    ← src/ tree (NEW)
# <hash> tree <size>    ← root tree (NEW)
# git write-tree created 3 new tree objects — one per directory level

# Verify the root tree structure
git cat-file -p $ROOT_TREE
# 100644 blob xxxx    .env.example
# 100644 blob xxxx    README.md
# 040000 tree xxxx    src

git cat-file -t $ROOT_TREE
# tree
```

### Step 3 — Create the root commit (no parent)

```bash
# Set author and committer identity via environment variables.
# These override git config for this shell session only.
# GIT_AUTHOR_NAME/EMAIL and GIT_COMMITTER_NAME/EMAIL are used here
# to make the identity explicit and visible in the demo output.
# GIT_AUTHOR_DATE and GIT_COMMITTER_DATE are NOT set here — the
# timestamp in the commit object will be the live system clock at the
# moment git commit-tree runs. This means the commit hash will differ
# on every run (timestamp is part of the hash). If you need a fully
# reproducible hash, you can also export:
#   export GIT_AUTHOR_DATE="2024-01-01T00:00:00+0000"
#   export GIT_COMMITTER_DATE="2024-01-01T00:00:00+0000"
# but this is not required for the demo — a unique hash each run is fine.
export GIT_AUTHOR_NAME="Demo User"
export GIT_AUTHOR_EMAIL="demo@lab.local"
export GIT_COMMITTER_NAME="Demo User"
export GIT_COMMITTER_EMAIL="demo@lab.local"

# Create root commit — no -p flag because there is no parent
ROOT_COMMIT=$(git commit-tree $ROOT_TREE -m "Initial project structure")
echo "Root commit: $ROOT_COMMIT"
```

### Step 4 — Inspect the commit object

```bash
# Check the object database — a new commit object now exists
git cat-file --batch-all-objects --batch-check
# <hash> blob <size>    ← blobs (unchanged)
# <hash> tree <size>    ← trees (unchanged)
# <hash> commit <size>  ← ROOT_COMMIT (NEW — just created by commit-tree)
# Total: 4 blobs + 3 trees + 1 commit = 8 objects

# Read every field of the commit object
git cat-file -p $ROOT_COMMIT
# tree     <ROOT_TREE hash>
# author   Demo User <demo@lab.local> 1234567890 +0000
# committer Demo User <demo@lab.local> 1234567890 +0000
#
# Initial project structure

# Confirm the type
git cat-file -t $ROOT_COMMIT
# commit

# Confirm the size in bytes
git cat-file -s $ROOT_COMMIT
# ~170 (varies with timestamp)
```

> **Note:** No `parent` line — this is what makes it the root commit.
> Every other commit you create from here will have a `parent` line.

### Step 5 — Check the object database

```bash
# The commit object is in .git/objects/ but nothing points to it yet
git cat-file --batch-all-objects --batch-check
# You will see blob objects, tree objects, and now the commit object

# HEAD still does not point to anything meaningful
cat .git/HEAD
# ref: refs/heads/main

cat .git/refs/heads/main
# cat: .git/refs/heads/main: No such file or directory
# The branch file does not exist until a commit is recorded on the branch
```

### Command introduction — git update-ref

```
NAME
  git update-ref — safely update a ref (branch pointer) to a new commit hash

SYNTAX
  git update-ref <refname> <new-value>
  git update-ref <refname> <new-value> <old-value>   # conditional update

WHY
  After git commit-tree creates a commit object, nothing in Git points to
  it yet — it exists in .git/objects/ but the branch file is unchanged.
  git update-ref is the plumbing command that writes a commit hash into a
  ref file, making the branch point to the new commit. This is the step
  git commit (porcelain) performs automatically as its fourth internal step.
  You run it directly here to see that step explicitly.

PRECONDITION
  # Requires: a valid commit hash and a ref path (refs/heads/<name>)
  # Fails with: "error: refusing to update ref with bad name" if the
  #   refname does not follow the refs/heads/ namespace convention
  The ref file does not need to exist first — git update-ref creates it.

SCENARIOS
  Make a branch point to a new commit (common — used after commit-tree):
    git update-ref refs/heads/main <commit-hash>
  Create a new branch at a specific commit:
    git update-ref refs/heads/feature <commit-hash>
  Conditional update (only succeeds if current value matches old-value):
    git update-ref refs/heads/main <new-hash> <old-hash>
    Fails atomically if the branch has moved since you last read it —
    useful in scripts to prevent races.
  Every git commit call (porcelain):
    git commit calls git update-ref internally as its fourth step,
    after creating the commit object via git commit-tree.

WHAT IT DOES
  Writes <new-value> into the file at .git/<refname>.
  If the ref is a symbolic ref (e.g. HEAD → refs/heads/main), it follows
  the symbolic ref and writes to the final target, not to HEAD itself.
  Uses a lock file (.git/<refname>.lock) to prevent concurrent writes.
  On success: the branch file contains the new commit hash.
  Does NOT update HEAD's target — HEAD continues pointing to the same
  branch name; only the branch file's content changes.
```

### Step 6 — Make HEAD point to the root commit

```bash
# Update the branch ref to point to the root commit
git update-ref refs/heads/main $ROOT_COMMIT

# Now the branch file exists and contains the root commit hash
cat .git/refs/heads/main
# <ROOT_COMMIT hash>

# HEAD still points to the branch name (not the commit directly)
cat .git/HEAD
# ref: refs/heads/main

# git log can now traverse from HEAD → main → ROOT_COMMIT
git log --oneline
# <ROOT_COMMIT hash>  Initial project structure
```

### Step 7 — Create a second file change and a child commit

```bash
# Modify a file to create a new blob
echo "# updated README" > README.md
git add README.md

# Write a new tree (README.md blob has changed — new tree required)
TREE_2=$(git write-tree)
echo "Tree 2: $TREE_2"

# Verify the tree is different from ROOT_TREE
echo "Root tree:  $ROOT_TREE"
echo "New tree:   $TREE_2"
# Hashes differ because README.md blob changed

# Create child commit — note the -p flag pointing to ROOT_COMMIT
COMMIT_2=$(git commit-tree $TREE_2 -p $ROOT_COMMIT -m "Update README")
echo "Commit 2: $COMMIT_2"

# Check the object database — second commit + new tree + new README blob
git cat-file --batch-all-objects --batch-check
# <hash> blob <size>    ← original .env.example blob (reused, no new object)
# <hash> blob <size>    ← original README.md blob (now orphaned — not in TREE_2)
# <hash> blob <size>    ← NEW README.md blob (updated content)
# <hash> blob <size>    ← src/app.js blob (reused)
# <hash> blob <size>    ← helpers.js blob (reused)
# <hash> tree <size>    ← utils/ tree (reused — utils/ didn't change)
# <hash> tree <size>    ← original src/ tree (reused)
# <hash> tree <size>    ← NEW src/ tree or root tree (changed path)
# <hash> tree <size>    ← NEW root tree (TREE_2 — root changed)
# <hash> commit <size>  ← ROOT_COMMIT (unchanged)
# <hash> commit <size>  ← COMMIT_2 (NEW — just created)
```

### Step 8 — Read the child commit and verify the chain

```bash
# Read the child commit — it has a parent line
git cat-file -p $COMMIT_2
# tree     <TREE_2 hash>
# parent   <ROOT_COMMIT hash>       # ← parent pointer
# author   Demo User <demo@lab.local> ...
# committer Demo User <demo@lab.local> ...
#
# Update README

# Follow the parent pointer manually
PARENT=$(git cat-file -p $COMMIT_2 | grep "^parent" | awk '{print $2}')
git cat-file -p $PARENT
# This shows the root commit — tree, no parent, first message
```

### Step 9 — Update the branch to the new commit

```bash
git update-ref refs/heads/main $COMMIT_2

# Verify the chain with git log
git log --oneline
# <COMMIT_2 hash>  Update README
# <ROOT_COMMIT hash>  Initial project structure
# git log traverses the parent chain from HEAD backward to the root

# Verify the branch file now points to the most recent commit
cat .git/refs/heads/main
# <COMMIT_2 hash>   ← now points to the 2nd commit, not the root commit
```

### What happens to existing objects when you commit again

You now have a real two-commit chain. This is the right moment to see
exactly what happens to objects when a new commit is created on top of
an existing one, and when files are staged more than once before committing.

**Scenario 1 — a commit already exists, then `src/app.js` changes:**

```
You have this chain right now:
  ROOT_COMMIT (Commit A)
    tree:    ROOT_TREE (v1 — all original files)
    parent:  (none — root commit)
  ↑
  COMMIT_2 (Commit B)
    tree:    TREE_2 (v2 — README.md changed)
    parent:  ROOT_COMMIT hash

If you now edited src/app.js, staged it, and committed:

  A NEW commit object would be created (Commit C):
    tree:    Root Tree v3   ← new root tree (src/app.js path changed)
    parent:  COMMIT_2 hash  ← points back to COMMIT_2

  COMMIT_2 is COMPLETELY UNCHANGED:
    tree:    TREE_2         ← still points to TREE_2 forever
    parent:  ROOT_COMMIT    ← still points to ROOT_COMMIT forever

  ROOT_COMMIT is COMPLETELY UNCHANGED:
    tree:    ROOT_TREE      ← still points to ROOT_TREE forever
    parent:  (none)

Commits are immutable. Creating Commit C modifies nothing that existed before.
Objects reused without new copies: .env.example blob, src/utils/helpers.js blob,
utils/ tree, src/utils/ tree. New objects created only on the changed path:
new src/app.js blob → new src/ tree → new root tree → new commit.
```

**Scenario 2 — `src/app.js` staged twice before a commit:**

```
If you edited src/app.js and ran git add (version 1):
  → Blob A written to .git/objects/
  → Index entry for src/app.js points to Blob A

Then edited src/app.js again and ran git add again (version 2):
  → Blob B written to .git/objects/
  → Index entry for src/app.js now points to Blob B

What happened to Blob A?
  Still in .git/objects/ — Git never deletes objects automatically.
  Nothing references it: the index points to Blob B, and no commit
  points to Blob A. It became unreachable at the moment the second
  git add ran — NOT when you eventually commit.
  It remains readable (git cat-file -p <Blob-A-hash>) until
  git gc removes it after gc.pruneExpire (default: 2 weeks) passes.

The general rule: an object becomes unreachable the moment nothing in
the index, any ref, or any commit points to it — independent of whether
a commit is involved.
```

---

---

## Part 3 — HEAD and Branch Refs

### What HEAD is

HEAD is your current position in the repository. It is a file at
`.git/HEAD` and it tells Git two things at once: which branch you are
on, and therefore which commit is the current one. HEAD always points
to the current branch — not to a commit directly — in normal operation.

```
┌──────────────────────────────────────────────────────────────────┐
│  NORMAL STATE (attached HEAD)                                    │
│                                                                  │
│  .git/HEAD contains:  ref: refs/heads/main                      │
│                                                                  │
│  HEAD → refs/heads/main → <commit hash>                         │
│                                                                  │
│  Reading HEAD = follow the symbolic ref = read the branch file   │
│               = get the current commit hash                      │
│                                                                  │
│  HEAD points to the CURRENT BRANCH.                             │
│  The current branch points to the LATEST COMMIT on that branch. │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│  DETACHED HEAD state                                             │
│                                                                  │
│  .git/HEAD contains:  <commit hash directly>                    │
│                                                                  │
│  This happens when you git checkout <hash> directly.             │
│  HEAD points to a commit, not a branch.                          │
│  New commits are created but no branch moves forward.            │
│  Covered in full in Demo 08 — Detaching and Reattaching HEAD.    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### What a branch is

A branch in Git is a single text file in `.git/refs/heads/` containing
one commit hash — the hash of the **latest commit on that branch**.
Nothing more. This file is overwritten automatically every time a new
commit is made on that branch, always pointing to the most recent commit.

When you run `git commit`, Git:

1. Creates the commit object
2. Reads the current branch name from `.git/HEAD`
3. Overwrites `.git/refs/heads/<branchname>` with the new commit hash

The branch "moves forward" by a single file overwrite — not by any
complex operation. This is why branches in Git are cheap to create and
switch between.

### Command introduction — git rev-parse

```
NAME
  git rev-parse — resolve a ref, symbolic ref, or revision expression
                  to its full SHA-1 hash

SYNTAX
  git rev-parse HEAD              resolve HEAD to its commit hash
  git rev-parse refs/heads/main   resolve a branch ref to its commit hash
  git rev-parse HEAD^{tree}       resolve HEAD's commit to its tree hash
  git rev-parse HEAD~1            resolve the first parent of HEAD

WHY
  Commands like git commit-tree require exact SHA-1 hashes. When writing
  scripts or inspecting state, you need to resolve symbolic names (HEAD,
  main, HEAD~1) to their underlying hashes. git rev-parse is the standard
  plumbing tool for this resolution.

PRECONDITION
  # Requires: a resolvable ref or expression (HEAD must point to a commit)
  # Fails with: "fatal: ambiguous argument 'HEAD'" if HEAD cannot be
  #   resolved (e.g. a brand new repo with no commits yet)

SCENARIOS
  Get the current commit hash:
    git rev-parse HEAD
    → returns the commit hash HEAD currently resolves to
  Get the tree hash of the current commit:
    git rev-parse HEAD^{tree}
    → returns the root tree hash for the current commit
  Use in a script to save state before a potentially destructive operation:
    BEFORE=$(git rev-parse HEAD)
    git rebase main
    # if needed: git reset --hard $BEFORE

WHAT IT DOES
  Parses the given revision expression using Git's revision syntax.
  Follows symbolic refs (HEAD → refs/heads/main → hash) as needed.
  Returns the resolved SHA-1 hash on stdout.
  The ^{type} suffix dereferences an object to the given type
    (e.g. ^{tree} dereferences a commit to its root tree).
  The ~N suffix walks N steps up the parent chain.
```

```bash
# Verify what main contains right now
cat .git/refs/heads/main
# <COMMIT_2 hash>   ← latest commit on main

# HEAD points to the branch name (symbolic ref)
cat .git/HEAD
# ref: refs/heads/main

# Resolve HEAD to its final commit hash
git rev-parse HEAD
# <COMMIT_2 hash>   ← same as .git/refs/heads/main

# List all branch ref files
ls .git/refs/heads/
# main
```

---

## Part 4 — Author vs Committer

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
│  git am (apply patch)  Author = patch creator.                  │
│                        Committer = person applying the patch     │
│                                                                  │
│  Amending a commit     Author unchanged.                         │
│                        Committer = person amending + new time    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Demonstrating the difference live

```bash
# Set author to a different identity than committer
export GIT_AUTHOR_NAME="Alice Developer"
export GIT_AUTHOR_EMAIL="alice@example.com"
export GIT_COMMITTER_NAME="Demo User"
export GIT_COMMITTER_EMAIL="demo@lab.local"

# Create a change
echo "authored by alice" > alice-change.txt
git add alice-change.txt
TREE_3=$(git write-tree)

# Create commit — author and committer will differ
COMMIT_3=$(git commit-tree $TREE_3 -p $COMMIT_2 -m "Change by alice, committed by demo user")

# Inspect both fields
git cat-file -p $COMMIT_3
# tree     <TREE_3 hash>
# parent   <COMMIT_2 hash>
# author   Alice Developer <alice@example.com> ...
# committer Demo User <demo@lab.local> ...       # ← different
#
# Change by alice, committed by demo user

# Now the branch points still points 2n commit
# New Commit object created but ref not updated yet
cat .git/refs/heads/main
# <COMMIT_2 hash>

#Update the branch to the new commit
git update-ref refs/heads/main $COMMIT_3

# Now the branch points to latest 3rd commit
cat .git/refs/heads/main
# <COMMIT_3 hash>

# HEAD still points to the branch name (main)
cat .git/HEAD
# ref: refs/heads/main

# Reset env vars after this demonstration
unset GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL
unset GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL
```

---

## Part 5 — git commit (Porcelain)

### Command introduction — git commit

```
NAME
  git commit — record staged changes as a new commit object

SYNTAX
  git commit -m "<message>"          commit with inline message
  git commit                         open editor for message
  git commit --amend                 replace the last commit (new hash)
  git commit --amend --no-edit       amend without changing the message

OPTIONS
  -m    commit message inline — skips editor
  -a    stage all tracked modified files then commit (skips git add)
  --amend   rewrite the last commit — author, message, or staged changes

WHAT IT DOES INTERNALLY (five steps)
  1. Calls git write-tree — creates tree objects from the current index
  2. Reads .git/HEAD → follows the ref to get the parent commit hash
  3. Creates a commit object via git commit-tree:
       tree = root tree from step 1
       parent = current HEAD commit (step 2)
       author/committer = git config user.name + user.email + timestamp
       message = from -m flag or editor
  4. Writes the new commit hash to .git/refs/heads/<current branch>
     (the branch file is overwritten — this is how the branch "moves")
  5. Returns the short hash and subject line as confirmation

  Does NOT:
  - Touch the working directory
  - Change the index (it remains identical to the committed tree)
  - Delete any objects from .git/objects/
```

### Step 10 — Make commits with the porcelain command

```bash
# Unset the env vars from Part 4 if still set
unset GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL

# Confirm config identity — git commit reads user.name and user.email
# to populate the author and committer fields. If these are unset, git
# commit fails with "Author identity unknown." Local config set in Step 1.
git config user.name
git config user.email

# Make a real change
echo "src layout documented" >> README.md
git add README.md

# Check what is staged before committing
git status
# On branch main
# Changes to be committed:
#   modified:   README.md

# See what the branch currently points to before the commit
cat .git/refs/heads/main
# <COMMIT_2 hash>   ← pointing to the last plumbing commit

# Commit using porcelain
git commit -m "Document src layout in README"
# [main <hash>] Document src layout in README
#  1 file changed, 1 insertion(+)

# Confirm clean state after commit
git status
# On branch main
# nothing to commit, working tree clean

# See the full chain
git log --oneline
# <new hash>  Document src layout in README
# <COMMIT_2 hash>  Update README
# <ROOT_COMMIT hash>  Initial project structure

# Verify the branch file was updated automatically by git commit
cat .git/refs/heads/main
# <new hash>   ← now points to the latest porcelain commit, not COMMIT_2
# git commit overwrote this file automatically — you did not run git update-ref
```

### Step 11 — Read the porcelain commit with plumbing

```bash
# Get the hash of the latest commit
LATEST=$(git rev-parse HEAD)

# Read every field
git cat-file -p $LATEST
# tree     <hash>
# parent   <hash>
# author   Demo User <demo@lab.local> <timestamp>
# committer Demo User <demo@lab.local> <timestamp>
#
# Document src layout in README

# Verify the branch file was updated
cat .git/refs/heads/main
# Same hash as $LATEST — git commit updated it automatically
```

---

## Part 6 — git log: Surface Introduction

### Command introduction — git log

```
NAME
  git log — show the commit history by traversing parent pointers

SYNTAX
  git log                  full log starting from HEAD
  git log --oneline        one line per commit: hash + subject

WHAT IT DOES
  Reads HEAD → follows the ref to the latest commit.
  Reads that commit's parent field.
  Follows parent fields backward until the root commit (no parent).
  Prints each commit's hash, author, date, and message.

  git log is a traversal of the parent chain — nothing more.
  The chain is the history. git log makes it human-readable.

  Full coverage of all git log options (--graph, --all, --stat,
  --since, --author, --grep, -S, -G, and more) is in Demo 07 —
  Inspecting History: The Full Toolkit.
```

### Step 12 — Traverse the commit chain with git log

```bash
# Full log — most recent first
git log
# commit <hash>  (HEAD -> main)
# Author: Demo User <demo@lab.local>
# Date:   ...
#
#     Document src layout in README
#
# commit <hash>
# ...

# Compact one-line view
git log --oneline
# <hash>  Document src layout in README
# <hash>  Update README
# <hash>  Initial project structure

# Count commits in history
git log --oneline | wc -l
# 3 (or however many you have made)
```

> **git log depth:** This demo covers enough `git log` to read the chain
> you just built. All flags — `--graph`, `--all`, `--stat`, `--since`,
> `--author`, `--grep`, `-S`, `-G` — are covered in full in Demo 07.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# READ COMMIT OBJECTS
# ─────────────────────────────────────────────────────
git cat-file -p <hash>          # print all fields of any object
git cat-file -t <hash>          # confirm type = commit
git cat-file -s <hash>          # size in bytes

# ─────────────────────────────────────────────────────
# CREATE COMMIT OBJECTS (plumbing)
# ─────────────────────────────────────────────────────
git write-tree                  # create tree from index, return root hash
git commit-tree <tree> -m "msg"           # root commit (no parent)
git commit-tree <tree> -p <hash> -m "msg" # child commit

# ─────────────────────────────────────────────────────
# INSPECT HEAD AND REFS
# ─────────────────────────────────────────────────────
cat .git/HEAD                          # see what HEAD contains (symbolic ref or hash)
cat .git/refs/heads/main               # see what main branch points to (latest commit hash)
git rev-parse HEAD                     # resolve HEAD → branch → commit hash
git rev-parse HEAD^{tree}              # resolve HEAD's commit to its root tree hash
git update-ref refs/heads/main <hash>  # write a commit hash into a branch file (plumbing)

# ─────────────────────────────────────────────────────
# PORCELAIN COMMIT COMMANDS
# ─────────────────────────────────────────────────────
git commit -m "message"         # stage → tree → commit → update branch
git commit --amend              # replace last commit (new hash)
git commit --amend --no-edit    # amend without changing message

# ─────────────────────────────────────────────────────
# TRAVERSE HISTORY
# ─────────────────────────────────────────────────────
git log                         # full history from HEAD
git log --oneline               # compact: hash + subject per line
git log --oneline | wc -l       # count commits

# ─────────────────────────────────────────────────────
# ALL OBJECTS IN REPO
# ─────────────────────────────────────────────────────
git cat-file --batch-all-objects --batch-check  # all objects: type + size
```

---

## Key Takeaways

1. **A commit object is a pointer to a tree, not a snapshot of files.** The commit stores the root tree hash, parent hash, author, committer, and message. File contents live in blob objects; directory structure lives in tree objects. `git cat-file -p <hash>` on a commit never shows file data — only these five fields.

2. **The root commit is the only commit with no parent field — every other commit has exactly one parent in a linear history.** The absence of the parent line is what Git uses to detect the end of the chain when traversing history. Creating a root commit requires `git commit-tree <tree> -m "msg"` with no `-p` flag.

3. **A branch is a file in `.git/refs/heads/` containing one commit hash.** When `git commit` runs, it overwrites that file with the new commit hash. There is no complex branch data structure — the branch "moves forward" by a single file write. HEAD is a second file that records which branch you are on.

4. **Author and committer are separate fields and they diverge during rebase, cherry-pick, and patch application.** Author = who wrote the change. Committer = who created the commit object. On a normal local commit they are identical. After rebase, author timestamps preserve the original work history; committer timestamps reflect when the rebase happened.

5. **`git commit` does five things in sequence: write-tree → read parent → commit-tree → update branch ref → print confirmation.** Understanding each step means you can diagnose any commit failure precisely — whether it fails at tree creation (index problem), parent resolution (detached HEAD), object write (permissions), or ref update (lock file conflict).

6. **`git log` traverses the parent chain backward from HEAD — it does not read a log file.** There is no separate history file in Git. History is the parent chain embedded in commit objects. `git log` follows parent pointers until it reaches a root commit. Full `git log` options are covered in Demo 07.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git log` returns `fatal: your current branch does not have any commits` | No commits on this branch yet — branch file does not exist | Create the first commit or run `git update-ref refs/heads/main <hash>` |
| `git commit-tree` produces a commit but `git log` shows nothing | Branch ref not updated — commit exists but nothing points to it | Run `git update-ref refs/heads/main <commit-hash>` |
| `git commit` fails with `Author identity unknown` | `user.name` or `user.email` not configured | `git config --global user.name "Name"` and `git config --global user.email "email"` |
| Commit hash changes after `git commit --amend` even with `--no-edit` | Committer timestamp updates on every amend | Expected — any field change (including timestamp) produces a new hash |
| `cat .git/refs/heads/main` shows `No such file` | Branch has no commits yet | Make the first commit — git creates the file automatically |
| Two commits have identical tree hashes | File content was unchanged between commits | Expected and correct — Git reuses objects; the tree hash is content-addressed |

---

## Break-Fix Scenario

```bash
cd ~/git-mastery-labs/05-commits-three-area-model/src/break-fix
git init
git config user.name "Demo User"
git config user.email "demo@lab.local"

# Create and stage some files
echo "app entry point" > main.txt
echo "helper functions" > helpers.txt
git add .
```

Now run each broken command, diagnose the error from the output alone, and fix it:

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

Git returns: `error: must give exactly one sha1`

`git commit-tree` requires the tree hash as the first positional argument. The `-m` flag provides the message but the tree hash is mandatory. The command is missing `$TREE` before `-m`.

Fix: `git commit-tree $TREE -m "Initial commit"`

---

**Error 2 — `git cat-file $ROOT` (missing type flag or `-p`)**

Git returns: `error: switch 't', 'T', 's', 'e', 'p', or '--batch(-check)' is required`

`git cat-file` requires a flag specifying what to show: `-t` (type), `-s` (size), `-p` (pretty-print contents), or `-e` (existence check). Without a flag, Git does not know what output is wanted.

Fix: `git cat-file -p $ROOT` to read all fields of the commit object.

---

**Error 3 — `git update-ref main $ROOT` (missing refs/heads/ prefix)**

Git returns: `error: refusing to update ref with bad name 'main'`

`git update-ref` requires the full ref path, not just the branch name. Git enforces the `refs/heads/` namespace to prevent accidental writes outside the refs hierarchy.

Fix: `git update-ref refs/heads/main $ROOT`

---

**Error 4 — `git commit-tree $TREE2 -m "Add feature"` (missing -p parent flag)**

This command succeeds without error — but it creates a new root commit, not a child of `$ROOT`. The new commit has no parent line. If you then update the branch to this commit, you lose the connection to the first commit entirely.

Diagnosis: `git cat-file -p <COMMIT_4_HASH>` — no `parent` line present.

Fix: `git commit-tree $TREE2 -p $ROOT -m "Add feature"`

This is the silent-failure error type — no error message, wrong result.

</details>

---

## Interview Prep

**Q1. A colleague says "`git commit` saves your files to Git." What is more precise?**
`git commit` does not save files — the files were saved to Git at `git add` time, when blob objects were written to `.git/objects/`. What `git commit` does is create a commit object that points to the root tree representing the current state of the index, chain it to the previous commit via a parent pointer, and advance the branch ref to the new commit hash. The files already exist as objects; the commit creates the permanent, named reference point in the history chain.

**Q2. You run `git rebase` and a teammate's commit now shows your name as committer but their name as author. Is this a bug?**
No — this is the designed behaviour of author vs committer. Author records who wrote the original change and never changes during rebase. Committer records who created this specific commit object — which is you, running the rebase, at the time of the rebase. This distinction is how Git preserves attribution: the original developer's authorship is permanent in the author field; the rebase operation is recorded in the committer field with its own timestamp. `git log --format="%an %cn"` shows both fields per commit.

**Q3. You run `git commit-tree <hash> -m "message"` and then `git log` shows nothing. What happened and how do you fix it?**
`git commit-tree` creates a commit object and writes it to `.git/objects/`, but it does not update any ref. The commit exists but nothing points to it — it is unreachable from HEAD. `git log` traverses from HEAD; if the branch ref has not been updated, the new commit is invisible to `git log`. Fix: `git update-ref refs/heads/main <commit-hash>` to make the branch point to the new commit. Then `git log --oneline` will show it. This is the plumbing equivalent of what `git commit` (porcelain) does automatically in step 4.

**Q4. What is detached HEAD and when does it occur?**
Detached HEAD means `.git/HEAD` contains a commit hash directly instead of a branch ref like `ref: refs/heads/main`. It occurs when you `git checkout` a specific commit hash, a tag, or a remote branch directly. In this state, new commits are created normally but no branch pointer moves forward — as soon as you checkout another branch, those commits become unreachable and will eventually be garbage collected. The fix is to create a branch at the current position before leaving: `git checkout -b <new-branch>`. Detached HEAD is covered in full in Demo 08.

---

## What's Next

**Demo 06 — Staging in Depth: Hunks, Patches & Interactive Add**

```
✓ Use git add -p to stage individual hunks within a file
✓ Understand what a hunk is and how Git splits changes
✓ Stage, skip, split, and edit hunks interactively
✓ Use git diff --word-diff for fine-grained change inspection
✓ Build a clean commit history from messy working directory changes
```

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
"You run git cat-file -p on a commit hash. What fields do you see and what is never present?","Fields present: tree (root tree hash), parent (absent in root commit only), author (name + email + timestamp), committer (name + email + timestamp), blank line, commit message. Never present: file contents (those are in blobs), diffs or patches (computed on demand), branch name (branches point to commits, not vice versa).","demo05,commits,objects"
"You run git commit-tree <hash> -m 'message' and git log shows nothing. What happened?","git commit-tree created a commit object in .git/objects/ but did not update any ref. git log traverses from HEAD — if no branch ref points to the new commit, it is unreachable and invisible to git log. Fix: git update-ref refs/heads/main <commit-hash> to make the branch point to the new commit.","demo05,commits,plumbing"
"What is the only commit in a repository that has no parent field?","The root commit — the very first commit in the repository. All other commits have at least one parent field (merge commits have two). git commit-tree creates a root commit when called without a -p flag.","demo05,commits,root-commit"
"After a git rebase, a commit shows author = alice and committer = bob. Is this correct?","Yes — this is the designed behaviour. Author records who wrote the original change and is preserved unchanged by rebase. Committer records who created this commit object — the person running the rebase. Committer timestamp reflects when the rebase happened, not when the original change was written.","demo05,commits,author-committer"
"What exactly is a Git branch at the filesystem level?","A branch is a single text file in .git/refs/heads/ containing one commit hash and a newline. When git commit runs, it overwrites this file with the new commit hash. There is no complex data structure — the branch 'moves forward' by a single file overwrite.","demo05,refs,branches"
"What does .git/HEAD contain in normal (attached) state versus detached HEAD state?","Normal: .git/HEAD contains 'ref: refs/heads/main' — a symbolic reference to a branch file. Detached: .git/HEAD contains a commit hash directly. Detached HEAD occurs after git checkout <hash>. New commits in detached state are not tracked by any branch and will be garbage collected unless a branch is created. Covered in full in Demo 08.","demo05,refs,head,detached-head"
"Name the five internal steps git commit performs in order.","1. git write-tree — creates tree objects from the current index. 2. Read .git/HEAD and follow the ref to get the parent commit hash. 3. git commit-tree — creates commit object (tree + parent + author + committer + message). 4. Overwrites .git/refs/heads/<branch> with new commit hash. 5. Prints short hash and subject line as confirmation.","demo05,commits,internals"
"You change one file, run git add and git commit. How many new objects are created in .git/objects/?","At minimum three: one new blob (changed file content), one new tree for each directory level above the changed file (all the way to root), and one new commit. Unchanged files and directories are not stored again — their existing objects are reused by hash reference.","demo05,commits,objects,structural-sharing"
"What does git log actually do — what data source does it use?","git log reads HEAD → follows the ref to the latest commit object → reads the parent field → follows that to the previous commit → repeats until it reaches a root commit with no parent. There is no separate history file. History is the parent chain embedded in commit objects. git log makes that chain human-readable.","demo05,log,internals"
"You run git commit --amend --no-edit. The commit hash changes even though the message did not. Why?","The committer timestamp updates on every amend — the current time is recorded. Because the SHA-1 hash of a commit is computed from all fields (tree, parent, author, committer, timestamps, message), any change to any field produces a different hash. Amend always rewrites history even when content and message appear unchanged.","demo05,commits,amend"
```

---

## Appendix — Quiz

**05-commits-three-area-model-quiz.md:**

````markdown
# Quiz — Demo 05: Commits & The Three-Area Model

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 06.

---

**Q1.** You run `git cat-file -p` on a commit hash and look for the file
contents of `README.md`. Where are they?

- A) In the commit object, under the `blob` field
- B) In the tree object the commit points to, then the blob that tree points to
- C) In `.git/COMMIT_EDITMSG`
- D) In the commit object, after the message body

<details>
<summary>Answer</summary>

**B** — A commit points to a root tree. The root tree has entries for each
file and subdirectory. Each file entry points to a blob. The blob contains
the file contents. The commit itself stores none of this — only the root
tree hash.

Trap: A is wrong — commits have no blob field.
D is wrong — the commit body is the message text only.

</details>

---

**Q2.** You run `git commit-tree $TREE -m "first"` and then immediately
run `git log`. Git returns `fatal: your current branch 'main' does not
have any commits`. What is the correct explanation?

- A) The tree hash was wrong and the commit was not created
- B) The commit was created but no branch ref points to it — git log has nothing to traverse from HEAD
- C) git commit-tree requires a -p flag even for the first commit
- D) git log only works after at least two commits exist

<details>
<summary>Answer</summary>

**B** — `git commit-tree` creates a commit object in `.git/objects/` and
returns its hash, but it never updates any ref. `git log` starts from HEAD,
follows the ref in `.git/HEAD` to the branch file, and reads the commit hash
there. If the branch file does not exist, there is nothing to traverse.

Fix: `git update-ref refs/heads/main <commit-hash>` then `git log` works.

Trap: C is wrong — the root commit is created without `-p` intentionally.
D is wrong — `git log` works from the very first commit once the ref is set.

</details>

---

**Q3.** After a `git rebase`, a commit shows:
`author Alice Developer` and `committer Demo User`.
A colleague says this is data corruption. What is the accurate explanation?

- A) The rebase failed partway through and should be aborted
- B) Author records who wrote the change; committer records who created this commit object — they legitimately differ after rebase
- C) The author field was manually edited after the original commit
- D) This only happens when rebasing across different Git versions

<details>
<summary>Answer</summary>

**B** — Author and committer are distinct fields. Author is preserved
unchanged through rebase — it records who wrote the original change.
Committer is set to the person running the rebase with the current timestamp.
This is intentional: rebase rewrites commits (new hashes) while preserving
original authorship attribution.

Trap: A is wrong — this is expected post-rebase output, not an error state.

</details>

---

**Q4.** What does `.git/HEAD` contain when you are on the `main` branch
with no detached HEAD?

- A) The hash of the latest commit on main
- B) The string `ref: refs/heads/main`
- C) The name of the current branch only: `main`
- D) The hash of the root commit

<details>
<summary>Answer</summary>

**B** — In normal (attached) state, `.git/HEAD` contains a symbolic ref:
`ref: refs/heads/main`. This is a pointer to the branch file, not the commit
hash directly. Git resolves it by reading `.git/refs/heads/main` to get the
actual commit hash. The indirection is what makes "switching branches" work
by changing one line in `.git/HEAD`.

Trap: A describes what the branch file contains, not HEAD itself.
C is close but incomplete — the full `ref: refs/heads/` prefix is required.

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
(commit object), update branch ref. Blobs are already there.

Trap: This is the most common misconception about when Git stores file
contents — many engineers believe commit = save to Git. In fact,
`git add` = save content; `git commit` = record the snapshot.

</details>

---

**Q6.** You run `git commit --amend --no-edit` to fix a typo in a staged
file. Your colleague checks the commit log and says the hash changed.
You did not change the message — why did the hash change?

- A) `--no-edit` does not work and always creates a new message
- B) The committer timestamp updated — any field change produces a new hash
- C) The parent pointer changed because amend creates a new branch
- D) Amend only works without `--no-edit` if the tree is unchanged

<details>
<summary>Answer</summary>

**B** — A commit's SHA-1 hash is computed from all fields: tree hash,
parent hash, author, committer, timestamps, and message. `--amend` always
sets the committer timestamp to the current time. Even with `--no-edit`,
the new timestamp produces a different hash. This is why amend rewrites
history — the commit is a genuinely new object.

Trap: A is wrong — `--no-edit` works correctly; it just cannot prevent the
timestamp update.

</details>

---

**Q7.** What does `git log` use as its data source to display history?

- A) A hidden `.git/history` file updated on every commit
- B) The parent pointers embedded in commit objects, traversed from HEAD
- C) The `.git/index` file which records all past states
- D) The reflog at `.git/logs/HEAD`

<details>
<summary>Answer</summary>

**B** — There is no history file. `git log` reads the commit object at HEAD,
finds the `parent` field, reads that commit, finds its `parent` field, and
continues until it reaches the root commit with no parent. History in Git is
the parent chain — `git log` is a traversal tool, not a log reader.

Trap: D describes the reflog, which records ref movements — not the same
as commit history. The reflog is covered in Demo 10.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 7/7 | Import Anki CSV and move to Demo 06 |
| 6/7 | Review the wrong answer, then proceed |
| 5/7 | Re-read the relevant README section, retry quiz |
| Below 5/7 | Re-read Demo 05 and redo the walkthrough before proceeding |
````