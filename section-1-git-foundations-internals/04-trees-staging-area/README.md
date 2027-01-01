# Demo 04 — Trees, Staging Area & Working Directory

## Overview

In Demo 02 you built a flat tree with two blobs using plumbing commands.
Real projects are not flat — they have nested directories at multiple levels.
A Git tree object can point to other tree objects, creating a hierarchy that
mirrors your entire project structure.

This demo has two independent halves. The first builds that nested structure
manually with plumbing commands so you see exactly how Git represents
directories internally, then uses the two commands that move content
between the index and tree objects. The second switches to the staging area
as a developer actually uses it day to day — `git add`, `git diff`, and
unstaging — so you understand the commands you will type in every real Git
session with complete confidence.

**How to use the labs.** Every command block assumes your terminal is
open in this demo's folder — the folder that holds this README — and uses
only relative paths. The walkthrough in Part 4 is the continuous lab. The
**Try it** blocks in Part 3 are optional, independent practice: each
builds its own throwaway repository in a `try-it` folder under `src/`, so you can do any
of them, in any order, before or after the walkthrough. In a Try it, lines
that start with `#` show the output you should see; they are not commands,
so skip them if your shell does not accept them when you paste.

**What this demo covers:**

- Nested tree objects — trees pointing to trees
- How Git represents a full directory hierarchy as linked objects
- Why each directory is its own object — structural sharing in practice
- `git read-tree` — loading a tree object into the index (the staging area — Part 2)
- `git write-tree` — turning a populated index into tree objects
- `git commit-tree` — pointed to by name only; full walkthrough in Demo 05
- The staging area — what it is, and the commands that move content through it
- `git ls-files` — inspecting what is currently staged
- `git add` — what it does to `.git/index` step by step
- `git diff` — all three comparison modes, with hands-on practice
- `git rm --cached` — removing a file from the index, when it fails, and why

> **Checkpoint note:** This demo has two halves. Parts 1–2 are concepts —
> nested trees and the staging area. Parts 3–4 are hands-on — the commands,
> then a walkthrough in two isolated repositories. A checkpoint after
> Part 2 marks a natural place to stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 03 complete | Git object model and SHA-1 understood | `git cat-file -t <any-hash>` works |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 04 uses its own isolated repositories — `src/tree-demo/` for
> Steps 1–8 and `src/demo-app/` for Steps 9–16. Neither depends on any
> repo from a previous demo.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Nested trees | How Git represents subdirectories as tree objects pointing to trees |
| Root tree | The top-level tree that a commit will eventually point to |
| Structural sharing | Why only changed directories get new tree objects |
| `git read-tree` | How a tree object's contents get loaded into the index |
| `git write-tree` | How a populated index becomes tree objects |
| `git commit-tree` (mention) | What it is for — the full demonstration is in Demo 05 |
| The staging area | What it is, and the full set of commands that move content through it |
| `git ls-files` | Inspecting exactly what is currently staged, and how |
| `git add` internals | Exactly what happens in `.git/index` on every add, including `-A` behavior |
| `git diff` | Three modes — working dir vs index, index vs last commit, all changes |
| `git rm --cached` | Removing a file from the index — the one case it refuses and why |

---

## Directory Structure

```
04-trees-staging-area/
├── README.md                        # this file
├── 04-trees-staging-area-anki.csv   # Anki flashcard deck
├── 04-trees-staging-area-quiz.md    # standalone quiz
└── src/
    ├── tree-demo/                   # Steps 1–8 — isolated repo
    ├── demo-app/                    # Steps 9–16 — isolated repo
    ├── break-fix/                   # Break-Fix (created when run)
    └── try-it/                      # Try-it labs (created when run)
```

```
# .gitignore entries for this demo
src/tree-demo/
src/demo-app/
src/break-fix/
src/try-it/
```

> All three directories under `src/` have their own `git init`. None depend
> on each other or on any prior demo's repository.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 03.*

1. What is the difference between a loose object and a pack file?
2. You run `git gc`. Are unreachable objects deleted immediately? Why?
3. You want to reproduce the SHA-1 hash Git produces for a file
   containing "hello\n". What exact command do you run?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** A loose object is an individual zlib-compressed file stored at `.git/objects/<first2>/<remaining38>` — one file per object, created immediately on `git hash-object -w` or `git add`. A pack file combines many objects into a single binary file using delta compression. Pack files are created by `git gc` and when `git clone` downloads a repository (a push or fetch that brings fewer than 100 objects stays loose by default), and they are significantly more storage-efficient for repos with many similar object versions.

**2.** No — not immediately by default. Two separate settings apply: `gc.pruneExpire` (default: 2 weeks) is the minimum age before an object that nothing references is pruned, and `gc.reflogExpireUnreachable` (default: 30 days) is how long reflog entries keep unreachable commits — while a reflog entry points at a commit, `git gc` keeps it. Use `git gc --prune=now` to remove unreferenced objects immediately.

**3.**
```bash
printf "blob 6\0hello\n" | shasum
```
Git hashes the full object string — type SP length NUL content. "hello\n" is 6 bytes. The length must match the exact byte count of the content.

</details>

---

## Part 1 — Nested Trees & Structural Sharing

### How Git represents nested directories

In Demo 02 the tree had two blobs — a flat structure with no subdirectories.
Real projects look like this:

```
demo-app/
├── README.md
├── .env.example
└── src/
    ├── app.js
    └── utils/
        └── helpers.js
```

**A real-life picture first.** Think of a filing cabinet whose drawers
hold folders, and whose folders hold other folders: each drawer or folder
is one tree, and the loose sheets inside are blobs. The box below shows
the real Git objects.

Git represents this as a hierarchy of tree objects:

```
┌──────────────────────────────────────────────────────────────────┐
│  ROOT TREE (represents demo-app/ root)                           │
│                                                                  │
│  100644 blob <hash>    .env.example                              │
│  100644 blob <hash>    README.md                                 │
│  040000 tree <hash>    src         ← points to another TREE      │
│                                                                  │
│      ┌────────────────────────────────────────────┐              │
│      │  TREE (represents src/)                    │              │
│      │                                            │              │
│      │  100644 blob <hash>    app.js              │              │
│      │  040000 tree <hash>    utils               │              │
│      │                                            │              │
│      │  ┌────────────────────────────────┐        │              │
│      │  │  TREE (represents utils/)      │        │              │
│      │  │                                │        │              │
│      │  │  100644 blob <hash>  helpers.js│        │              │
│      │  └────────────────────────────────┘        │              │
│      └────────────────────────────────────────────┘              │
└──────────────────────────────────────────────────────────────────┘

Key rules:
  # mode 100644 → regular file, points to a blob object
  # mode 040000 → directory, points to another tree object
  # Each tree stores only the names of its direct children
  # Git never stores full paths in tree objects — only leaf names
  # The root tree is what a commit object will eventually point to (Demo 05)
```

The lines inside the boxes use the text format of a tree — the one
`git mktree` takes and `git cat-file -p` prints. Demo 02 (Part 3) shows
that format next to the way Git stores a tree on disk.

### Why each directory is a separate object

This structure is what enables Git's structural sharing — only changed
objects get new hashes; everything else is reused.

> **Structural sharing in practice:** if `src/app.js` changes, Git creates
> a new blob for `app.js`, a new tree for `src/` (because its contents
> changed), and a new root tree (because `src/`'s hash changed) — but
> `README.md`, `.env.example`, and the entire `src/utils/` subtree are
> reused without creating a single new object, because nothing about them
> changed. What happens to existing commits and objects when this kind of
> change occurs — what stays, what becomes unreachable, and when — is
> covered with concrete scenarios in Demo 05, once commits and parent
> pointers are part of the picture.

---

## Part 2 — The Staging Area

### What the staging area is

The staging area — `.git/index` — is the area between your working
directory and the repository. It holds a snapshot of exactly what your
next commit will contain, independent of whatever else is happening in
your working directory at the same moment. Every ordinary commit is built
from it. (Plumbing can wrap any tree in a commit without it:
`git commit-tree`, which Demo 05 teaches, accepts the tree you built by
hand in Steps 1–8.)

**A real-life picture first.** Your **desk** is the working directory,
the **outbox tray** holds the pages you have chosen to send next (the
staging area), and the **filing cabinet** is the repository. Pages reach
the cabinet only by going through the tray. The table and diagrams below
use the real Git names. Demo 02 (Part 4) introduced the three areas; this
part goes into the middle one.

There are both plumbing and porcelain commands for working with the
staging area. The table below is a map of all of them — what each does,
at a glance — with most explained in depth in Part 3, and the remainder
cross-referenced to where they are or will be covered.

| Action | Plumbing command | Porcelain command | Covered |
|---|---|---|---|
| Add/update content in the index | `git update-index` | `git add` | `git add` — Part 3. `git update-index` is the plumbing equivalent; not demonstrated directly in this series. |
| Remove content from the index | — | `git rm --cached` | Part 3 |
| Restore index to HEAD version | — | `git restore --staged` | Not covered in this demo — this repo has no commits when this command would be used. Covered in Demo 06. |
| List index contents | — | `git ls-files` | Part 3 |
| Build tree objects from the index | `git write-tree` | (internal to `git commit`) | Part 3 |
| Load a tree's contents into the index | `git read-tree` | (internal to `git checkout`, `git merge`) | Part 3 |
| Compare index against working dir or commit | `git diff-index`, `git diff-files` | `git diff`, `git diff --cached` | `git diff` — Part 3. The plumbing forms are not demonstrated in this series. |

Part 3 introduces `git read-tree`, `git write-tree`, `git ls-files`,
`git add`, `git diff`, and `git rm --cached`. The plumbing-only commands
in the table (`update-index`, `diff-index`, `diff-files`) are included for
completeness but are not walked through — the porcelain commands that wrap
them are what you will use in practice. `git restore --staged` is listed
for completeness but is not demonstrated here because it requires a
resolvable HEAD, which this demo's repo does not have — it is covered in
Demo 06.

### The index stores flat file paths, not directories

One fact has to be stated plainly before going further: **the index
stores a flat list of file paths — it has no entries for directories at
all.** A path like `src/utils/helpers.js` is one single index entry.
There is no separate entry for `src/` or `src/utils/`. Directories are
implied by path separators in the filename, nothing more. Tree objects —
the things that actually represent directories — are built from these
flat paths only when `git write-tree` runs.

### What the index stores per file, and how it makes status fast

```
┌──────────────────────────────────────────────────────────────────┐
│  INDEX ENTRY — one entry per tracked file                        │
│                                                                  │
│  ctime    last status-change time of the file on disk            │
│  mtime    last modification time of the file on disk             │
│  dev      device number (filesystem identifier)                  │
│  ino      inode number                                           │
│  mode     file permission mode (e.g. 100644)                     │
│  uid      user ID of file owner                                  │
│  gid      group ID of file owner                                 │
│  size     file size in bytes                                     │
│  sha1     hash of the blob object for this file version          │
│  flags    stage number + name length                             │
│  name     file path relative to repo root (e.g. src/app.js)      │
│                                                                  │
│  WHAT git status COMPARES, AND WHEN                              │
│                                                                  │
│  Step 1 — stat check (cheap, no file content read):              │
│  Git compares the working directory file's CURRENT stat data     │
│  (ctime, mtime, size, inode …) against the values stored in this │
│  index entry.                                                    │
│    → If they all match: the file is assumed unchanged. Git trusts│
│      the sha1 already stored in the index. STOP HERE — no        │
│      file content is read, no hash is computed.                  │
│    → If any differs: proceed to step 2.                          │
│                                                                  │
│  Step 2 — content check (expensive, only runs when step 1        │
│  finds a stat mismatch):                                         │
│  Git reads the file content, computes its SHA-1, and compares    │
│  that hash against the sha1 already stored in this index entry.  │
│    → If the hash matches: content is genuinely unchanged —       │
│      only the timestamp changed (e.g. file was touched but       │
│      not edited). Git updates the stored timestamp so the next   │
│      status call can skip straight to step 1 again.              │
│    → If the hash differs: content really did change — reported   │
│      as modified.                                                │
│                                                                  │
│  On a repo with 50,000 tracked files where only 3 changed,       │
│  step 1 runs 50,000 times (cheap) but step 2 — the expensive     │
│  read-and-hash — runs only for the handful of files whose        │
│  stat data actually moved. That is the main performance          │
│  mechanism behind a fast git status.                             │
└──────────────────────────────────────────────────────────────────┘
```

> **Checkpoint:** Parts 1–2 cover the concepts — you can stop here and
> resume at Part 3 without losing anything. Parts 3–4 are hands-on: the
> commands, then the walkthrough.

---

## Part 3 — Command Introductions

Six commands are the subject of this demo. `git read-tree` and
`git ls-files` were introduced in Demo 02; here they go further. Each
block below introduces one command, and a **Try it** unit after it lets you
run it yourself on Git 2.56.1. Every unit builds its own throwaway
repository, and the file contents are fixed, so the hashes you see are the
hashes you will get. Part 4 uses the commands in order. In the units that
need files on disk, the same small `demo-app` project is used on purpose:
it is the project the walkthrough builds, so the hashes match.

### Command introduction — `git read-tree`

```
NAME
  git read-tree — load a tree object's contents into the index

SYNTAX
  git read-tree <tree-hash>     replace the index with this tree's contents

OPTIONS
  -m                perform a merge in addition to a read
  --reset           like -m, but discard unmerged entries
  --prefix=<dir>/   read the tree into the index under <dir>/
  -u                also update the working directory with the result;
                    valid only together with -m, --reset or --prefix
  --empty           only empty the index

WHY
  Everything you build by hand with git mktree never touches the index.
  git read-tree goes the other way: given a tree that already exists, it
  fills the index with that tree's contents. Demo 02 used it on a flat
  tree; here the tree is nested, and you see the index receive flat paths.

PRECONDITION
  # Requires: a tree object that exists. A bad hash fails with
  #   "fatal: failed to unpack tree object <hash>".
  # It needs no prior index state — it can fill an empty index or replace
  #   one that is already populated.

SCENARIOS
  Real life: copying one shelf of the filing cabinet into your outbox
  tray, without touching your desk.
  It is mostly internal machinery, not something a developer runs daily.
  It underlies git checkout and git merge, where Git loads a tree from
  history into the index. You run it directly here to see, explicitly,
  how a tree's contents get into the index.

WHAT IT DOES
  Reads the given tree object and all trees it points to, recursively.
  Replaces the current contents of .git/index with flat file-path entries
  for every blob in that hierarchy. Without -u it does NOT touch the
  working directory — no files are written to disk.
```

> **Try it 1 — `git read-tree`: a nested tree becomes flat index entries** · about 4 minutes
>
> Four blobs and three trees are built for you with `git hash-object` and `git
> mktree`: a root tree that holds `.env.example`, `README.md` and a `src/`
> tree, which in turn holds `app.js` and a `utils/` tree. The index is empty
> and no file is on disk. `$RT` holds the root tree hash.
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
> README=$(printf '# Demo App\nA sample Node.js application.\n' \
>   | git hash-object --stdin -w)
> ENVB=$(printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' \
>   | git hash-object --stdin -w)
> APP=$(printf '%s\n' "const express = require('express');" \
>   'const app = express();' 'app.listen(3000);' \
>   | git hash-object --stdin -w)
> HELP=$(printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' | git hash-object --stdin -w)
> UT=$(printf '%s %s %s\t%s\n' \
>   100644 blob $HELP helpers.js | git mktree)
> ST=$(printf '%s %s %s\t%s\n' \
>   100644 blob $APP app.js 040000 tree $UT utils | git mktree)
> RT=$(printf '%s %s %s\t%s\n' \
>   100644 blob $ENVB .env.example 100644 blob $README README.md \
>   040000 tree $ST src | git mktree)
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git cat-file --batch-all-objects --batch-check | wc -l
> # 7
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — load the root tree, then check all three areas**
>
> ```bash
> echo $RT
> # 6f4693b6e2b45bff3c5231e4eb9ea657efe7745e
> git read-tree $RT
> git ls-files -s
> # 100644 d93c602da85daf4849380c3c88280212fb040989 0
> #  .env.example
> # 100644 dd6e976b66f59f5bc91737892f7bc7e4add80da2 0       README.md
> # 100644 fd5f8f46bccc58b969d32b7175bb40b19820785f 0       src/app.js
> # 100644 56bb1d1874e2e5d74f778d73507e1760919e284d 0
> #  src/utils/helpers.js
> ls .git/index
> # .git/index
> git cat-file --batch-all-objects --batch-check | wc -l
> # 7
> ls
> # (prints nothing: no file appeared on disk)
> ```
>
> *Shows:* the `src/` and `src/utils/` trees are gone: the index holds only
> four flat file paths. Directories exist only as prefixes. The repository
> still holds the same seven objects, and nothing was written to the working
> directory.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 4 blobs + 3 trees (root tree 6f4693b6…)           │
│            index: no file yet     working directory: empty               │
│                                                                          │
│  git read-tree $RT                                                       │
│                                                                          │
│  AFTER     repository: unchanged (7 objects)                             │
│            index: .env.example, README.md, src/app.js,                   │
│                   src/utils/helpers.js                                   │
│            working directory: still empty                                │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `read-tree` changes one area only: the index goes from missing to a flat list of paths. The repository (seven objects) and the working directory (empty) did not change.

---

### Command introduction — `git write-tree`

```
NAME
  git write-tree — create tree objects from the current index

SYNTAX
  git write-tree     write the index as tree objects; print the root hash

OPTIONS
  --missing-ok     do not fail if the index names an object that is
                   missing from the database
  --prefix=<dir>/  write the tree for the subdirectory <dir>/ only

WHY
  This is the direction you will actually rely on. Every real commit does
  the same work: git commit turns whatever is staged into tree objects
  before wrapping the result in a commit. Using it directly means that
  when git commit does this invisibly in Demo 05, you already know what
  is happening underneath.

PRECONDITION
  # Requires: an index with no unresolved merge-conflict entries (stage
  #   numbers 1–3 in git ls-files -s; Demo 14 shows them).
  # Nothing else is enforced: an empty index yields the well-known empty
  #   tree, 4b825dc642cb6eb9a060e54bf8d69288fbee4904. To build a useful
  #   tree, populate the index first.

SCENARIOS
  Real life: sorting the pages in your outbox tray into labelled folders,
  ready to be filed.
  Every git commit, every time. It is also used by tools that want to
  inspect or compare a staged tree without creating a real commit — for
  example, scripts that diff "what is staged" against a historical tree.

WHAT IT DOES
  Reads .git/index, rebuilds the directory hierarchy from the flat file
  paths, creates one tree object per directory level, and prints the hash
  of the root tree. It does NOT modify the index and does NOT update HEAD
  or any branch — attaching a tree to history is what a commit object and
  a branch update do (Demo 05). The same index content always produces
  the same tree hash.
```

> **Try it 2 — `git write-tree`: the index becomes trees again** · about 4 minutes
>
> The same nested tree as the `git read-tree` unit, already loaded into the
> index. The root tree object exists in the database; `$RT` holds its hash.
> `git status -sb` in the baseline is the short form of `git status`; Demo 06
> explains its codes. Here the first two letters describe the index and then
> the working directory: `"A "` is a new file staged for the next commit,
> `"AD"` is staged but missing on disk, `"AM"` is staged and then edited, and
> `"??"` is untracked. The `##` line names the branch.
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
> README=$(printf '# Demo App\nA sample Node.js application.\n' \
>   | git hash-object --stdin -w)
> ENVB=$(printf 'PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n' \
>   | git hash-object --stdin -w)
> APP=$(printf '%s\n' "const express = require('express');" \
>   'const app = express();' 'app.listen(3000);' \
>   | git hash-object --stdin -w)
> HELP=$(printf '%s\n' \
>   'function formatDate(d) { return d.toISOString(); }' \
>   'module.exports = { formatDate };' | git hash-object --stdin -w)
> UT=$(printf '%s %s %s\t%s\n' \
>   100644 blob $HELP helpers.js | git mktree)
> ST=$(printf '%s %s %s\t%s\n' \
>   100644 blob $APP app.js 040000 tree $UT utils | git mktree)
> RT=$(printf '%s %s %s\t%s\n' \
>   100644 blob $ENVB .env.example 100644 blob $README README.md \
>   040000 tree $ST src | git mktree)
> git read-tree $RT
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> # AD .env.example
> # AD README.md
> # AD src/app.js
> # AD src/utils/helpers.js
> git ls-files
> # .env.example
> # README.md
> # src/app.js
> # src/utils/helpers.js
> git cat-file --batch-all-objects --batch-check | wc -l
> # 7
> ```
>
> **Task 1 — write the index as trees**
>
> ```bash
> echo $RT
> # 6f4693b6e2b45bff3c5231e4eb9ea657efe7745e
> git write-tree
> # 6f4693b6e2b45bff3c5231e4eb9ea657efe7745e
> git write-tree
> # 6f4693b6e2b45bff3c5231e4eb9ea657efe7745e
> git cat-file --batch-all-objects --batch-check | wc -l
> # 7
> ls
> # (prints nothing: write-tree wrote no file)
> ```
>
> *Shows:* the hash equals the root tree built by hand with `git mktree`: same
> content, same tree, same SHA-1, reached two ways. A second call with no
> changes returns the identical hash, and no new object appeared: the trees
> already existed.
>
> **Task 2 — an empty index**
>
> ```bash
> git read-tree --empty
> git ls-files -s
> # (prints nothing: the index is empty)
> git write-tree
> # 4b825dc642cb6eb9a060e54bf8d69288fbee4904
> git cat-file --batch-all-objects --batch-check | wc -l
> # 7
> ```
>
> *Shows:* with nothing in the index `git write-tree` still succeeds, and
> returns the well-known empty tree (`4b825dc6…`). The object count stays at
> 7: Git knows the empty tree without storing it.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `write-tree` only reads the index and writes the tree objects that do not exist yet: the same index always gives the same tree, and an empty index gives the empty tree.

---

### Command introduction — `git ls-files`

```
NAME
  git ls-files — show information about files in the index and working tree

SYNTAX
  git ls-files                              tracked file names only
  git ls-files -s                           mode, hash, stage number, path
  git ls-files -v                           tracked files with status flags
  git ls-files --others                     untracked files
  git ls-files --others --exclude-standard  untracked files, minus .gitignore

OPTIONS
  -s          full detail per entry: mode, blob SHA-1, stage number (0 =
              normal; 1/2/3 appear only in a merge conflict), and path
  -v          adds a one-letter status per file — H (cached, normal), S
              (skip-worktree), among others
  --others    files in the working directory that are NOT in the index
  --exclude-standard
              with --others, hide files matched by .gitignore

WHY
  The index is a binary file you cannot read directly. This command shows
  what is staged, which blob each path points to, and what is not staged
  at all. Demo 02 introduced it for a flat tree; here it also separates
  staged files from untracked ones.

PRECONDITION
  # Requires: a repository. Outside one it fails with "fatal: not a git
  #   repository (or any of the parent directories): .git".

SCENARIOS
  Real life: reading the list taped to your outbox tray — what is queued
  to be sent, and what is still only on your desk.
  A quick "what is staged" check. -s to see exactly which blob a path
  points to. --others to find files Git does not track yet.

WHAT IT DOES
  Reads .git/index and prints its entries; with --others it also compares
  the working directory against the index. Read-only.
```

> **Try it 3 — `git ls-files`: staged and untracked** · about 4 minutes
>
> Four files are written to the working directory and nothing is staged:
> `README.md` (two lines), `.env.example`, `src/app.js` and
> `src/utils/helpers.js`. `git status -sb` is the short status that Try it 2's
> lead explains.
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
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> # ?? .env.example
> # ?? README.md
> # ?? src/
> ```
>
> **Task 1 — nothing staged yet**
>
> ```bash
> git ls-files
> # (prints nothing: the index is empty)
> git ls-files --others
> # .env.example
> # README.md
> # src/app.js
> # src/utils/helpers.js
> ```
>
> *Shows:* the index is empty, so the first command prints nothing, and
> `--others` lists the four untracked files one by one.
>
> **Task 2 — stage one file**
>
> ```bash
> git add README.md
> git ls-files -s README.md
> # 100644 f7f3b240e113fd87dd5e7ce903d15f284aa5fde8 0       README.md
> git ls-files -v
> # H README.md
> git ls-files --others
> # .env.example
> # src/app.js
> # src/utils/helpers.js
> git status -sb
> # ## No commits yet on main
> # A  README.md
> # ?? .env.example
> # ?? src/
> ```
>
> *Shows:* `-s` shows mode, blob hash, stage number and path; `-v` adds the
> status flag `H` (cached, normal). `--others` now lists three files, and `git
> status` groups a whole untracked directory as `src/`.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git ls-files` reads the index (and, with `--others`, compares the disk against it). Staging one file moved it from the untracked list to the index; nothing else changed.

---

### Command introduction — `git add`

```
NAME
  git add — add file contents to the staging area (index)

SYNTAX
  git add <file>       stage a specific file
  git add <directory>  stage all files in a directory, recursively
  git add .            stage all changes in the current directory and
                       everything below it — new, modified, and deleted
                       files, but only within that subtree
  git add -A           stage all changes across the entire repository,
                       regardless of the current directory

OPTIONS
  -A   all changes repository-wide, including deletions — the same as
       running git add . from the repository root

  git add . vs git add -A
  Both stage new and modified files recursively. The difference is scope:
    git add .   — from the current directory downward only. Deletions in
                  that subtree are staged; files elsewhere are untouched.
    git add -A  — everything in the repository, from anywhere. All
                  deletions everywhere are staged. A renamed file is
                  staged as the old path deleted and the new path added,
                  regardless of which directory you are in when you run
                  it; git status and git diff then recognize the pair as
                  a rename (shown as R100).

WHY
  This is how content gets into the index — every commit starts with a
  git add. Seeing exactly what it writes, and what it does not, explains
  most staging surprises.

PRECONDITION
  # Requires: a repository, and paths that match something. A path that
  #   matches no file fails with "fatal: pathspec '<path>' did not match
  #   any files".

SCENARIOS
  Real life: placing a finished page in your outbox tray. If you rewrite
  the page and place it again, the tray holds the newer copy.
  Stage one file before a focused commit; stage everything with -A when
  every change belongs in the next commit; re-stage a file after editing
  it again.

WHAT IT DOES
  For each file:

  CASE 1 — first time staging this file (no existing index entry):
  1. Reads the file content from the working directory
  2. Computes SHA-1 of (blob header + file content)
  3. Writes a new compressed blob to .git/objects/
  4. Creates a new index entry: hash + mtime + ctime + size + path

  CASE 2 — re-staging a previously staged file:
  1. Compares the file's stat data (size, timestamps, inode) with the
     existing index entry. If they all match, Git assumes the file is
     unchanged and reads nothing (the same shortcut git status uses,
     Part 2)
  2. Otherwise it reads the file and computes its SHA-1, then compares it
     to the hash in the existing index entry
     → same hash: nothing written; the entry's timestamps are refreshed
     → different hash: a new blob is written and the entry now points to
       it
  3. The previous blob stays in .git/objects/ until git gc prunes it:
     nothing references it any more, so it goes after gc.pruneExpire
     (2 weeks by default; Demo 03 teaches gc). This is the orphaned-blob
     mechanism (an orphaned blob is one nothing references) you will see
     live in Step 11.

  It does NOT create tree objects — those come later, from the work that
  git write-tree does and that git commit does itself.
```

> **Try it 4 — `git add`: re-staging leaves the old blob behind** · about 5 minutes
>
> The four files from the `git ls-files` unit are in the working directory;
> `README.md` has two lines and nothing is staged. `git status -sb` in the
> baseline is the short status that Try it 2's lead explains.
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
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git cat-file --batch-all-objects --batch-check | wc -l
> # 0
> git status -sb
> # ## No commits yet on main
> # ?? .env.example
> # ?? README.md
> # ?? src/
> ```
>
> **Task 1 — stage, edit, stage again**
>
> ```bash
> git add README.md
> git ls-files -s README.md
> # 100644 f7f3b240e113fd87dd5e7ce903d15f284aa5fde8 0       README.md
> git cat-file --batch-all-objects --batch-check | wc -l
> # 1
> echo "## Getting Started" >> README.md
> git add README.md
> git ls-files -s README.md
> # 100644 b1643a9e435940b4947245ccd31c95957a33822c 0       README.md
> git cat-file --batch-all-objects --batch-check | wc -l
> # 2
> git status -sb
> # ## No commits yet on main
> # A  README.md
> # ?? .env.example
> # ?? src/
> ```
>
> *Shows:* the index entry for `README.md` now points at a different blob, and
> the repository holds two blobs: one per version that was staged. The working
> directory only gained the edit.
>
> **Task 2 — read the first blob**
>
> ```bash
> git cat-file -p f7f3b240e113fd87dd5e7ce903d15f284aa5fde8
> # # Demo App
> # A sample Node.js application for Git Mastery Labs.
> ```
>
> *Shows:* the first blob is still stored and readable, although nothing
> references it any more. This is an orphaned blob; `git gc` removes it after
> `gc.pruneExpire` (Demo 03).
>
> **Task 3 — staging an unchanged file**
>
> ```bash
> git add README.md
> git cat-file --batch-all-objects --batch-check | wc -l
> # 2
> ```
>
> *Shows:* staging the same content again writes nothing new: the object count
> did not change.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    index: README.md → f7f3b240…       repository: 1 blob         │
│            working directory: README.md with "## Getting Started" added  │
│                                                                          │
│  git add README.md                                                       │
│                                                                          │
│  AFTER     index: README.md → b1643a9e…       repository: 2 blobs        │
│            f7f3b240… is still stored, but nothing references it now      │
│            working directory: unchanged                                  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** Each `git add` of new content writes a blob and points the index entry at it. The earlier blob stays in the repository until `git gc` prunes it; unchanged content writes nothing.

---

### Command introduction — `git diff`

```
NAME
  git diff — show changes between two areas, or between the working tree
             or index and any commit or ref

SYNTAX
  git diff              working directory vs index — what is NOT staged
  git diff --cached     index vs last commit — what the next commit will
                        contain (identical: git diff --staged)
  git diff HEAD         working directory vs last commit — everything
                        changed since the last commit, staged or not
  git diff <commit>     working directory vs any named commit or ref

OPTIONS
  --cached, --staged   compare the index against HEAD instead of the
                       working directory against the index
  HEAD, <commit>       compare against that commit; HEAD is just one
                       example of any commit or ref you can name

WHY
  Before every real commit you want to answer three questions: what have
  I changed that is not staged, what will this commit contain, and what
  changed in total. Each is a different comparison, and git diff has a
  mode for each.

PRECONDITION
  # Requires: for git diff HEAD (and other commit-relative forms), at
  #   least one commit. With none, it fails with "fatal: ambiguous argument
  #   'HEAD': unknown revision or path not in the working tree."
  # git diff and git diff --cached work with no commits: --cached compares
  #   the index against an empty tree, so every staged file is an addition.

SCENARIOS
  Real life: comparing the page on your desk with the copy in your outbox
  tray, or the tray with what is already filed.
  Review your edits before staging (git diff). Confirm what a commit will
  record (git diff --cached). Summarize everything since the last commit
  (git diff HEAD).

WHAT IT DOES
  Compares the two chosen areas and prints the difference as a unified
  diff: "--- a/file" is the before version, "+++ b/file" the after,
  "-line" a removed line, "+line" an added one. Read-only.
```

> **Try it 5 — `git diff`: three comparisons** · about 5 minutes
>
> All four files are staged, and `README.md` was staged with `## Getting
> Started` and then edited again on disk with `## Installation`. There are no
> commits. `git status -sb` in the baseline is the short status that Try it
> 2's lead explains (`"AM"` is staged and then edited). Long output lines are
> wrapped.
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
> git add README.md
> echo "## Getting Started" >> README.md
> git add .
> echo "## Installation" >> README.md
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
> # AM README.md
> # A  src/app.js
> # A  src/utils/helpers.js
> ```
>
> **Task 1 — unstaged, staged, and against HEAD**
>
> ```bash
> git diff
> # diff --git a/README.md b/README.md
> # index b1643a9..bff4f90 100644
> # --- a/README.md
> # +++ b/README.md
> # @@ -1,3 +1,4 @@
> #  # Demo App
> #  A sample Node.js application for Git Mastery Labs.
> #  ## Getting Started
> # +## Installation
> git diff --cached | head -9
> # diff --git a/.env.example b/.env.example
> # new file mode 100644
> # index 0000000..d93c602
> # --- /dev/null
> # +++ b/.env.example
> # @@ -0,0 +1,3 @@
> # +PORT=3000
> # +DB_HOST=localhost
> # +DB_NAME=demoapp
> git diff HEAD
> # fatal: ambiguous argument 'HEAD': unknown revision or path not in
> #  the working tree.
> # Use '--' to separate paths from revisions, like this:
> # 'git <command> [<revision>...] -- [<file>...]'
> ```
>
> *Shows:* `git diff` shows only the unstaged `## Installation` line; the
> staged `## Getting Started` line is context, not a change. `git diff
> --cached` shows every staged file as a brand-new file (cut here to its first
> file). `git diff HEAD` fails because there is no commit yet.
>
> **Task 2 — shorter views of the same comparisons**
>
> ```bash
> git diff --stat
> #  README.md | 1 +
> #  1 file changed, 1 insertion(+)
> git diff --cached --name-only
> # .env.example
> # README.md
> # src/app.js
> # src/utils/helpers.js
> ```
>
> *Shows:* `--stat` summarizes the unstaged change, and `--name-only` lists
> just the staged paths.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** Each `git diff` form compares a different pair of areas, so the same edit appears in one, in another, or in none. Only the forms that need a commit fail when there is none.

---

### Command introduction — `git rm --cached`

```
NAME
  git rm --cached — remove a file's entry from the staging area (index)
                    without deleting the file from the working directory

SYNTAX
  git rm --cached <file>       remove the index entry; keep the file on disk
  git rm -f --cached <file>    force — bypasses the one refusal case below

OPTIONS
  --cached   act on the index only; leave the working directory alone
  -f         force removal even when the staged version exists nowhere else

WHY
  Every file you stage has an entry in .git/index. git rm --cached removes
  that entry — the file stops being tracked from that point on — while the
  file itself stays on disk. It differs from git restore --staged (which
  puts HEAD's version back) in that it does not need HEAD at all: it
  removes, it does not restore.

PRECONDITION
  # Requires: a file that is currently in the index (git ls-files shows it).
  # Refuses, with "error: the following file has staged content different
  #   from both the file and the HEAD", when all three areas disagree: the
  #   index version differs from both the working directory and HEAD (or
  #   HEAD does not exist and the working directory has since diverged).
  #   The staged version then exists nowhere else, so Git will not discard
  #   it without -f.
  # No HEAD is required — it works in a repository with zero commits.

SCENARIOS
  Real life: taking a page out of your outbox tray without throwing the
  page away — it stays on your desk, it just will not be sent.
  Untrack a file you staged by mistake:
    git rm --cached secrets.env
  Untrack a file and keep it out for good:
    git rm --cached node_modules/some-file.js
    echo "node_modules/" >> .gitignore
    git add .gitignore
  (`.gitignore` is taught in Demo 22a.)
  Discard a staged version on purpose:
    git rm -f --cached config.txt

WHAT IT DOES
  Removes the file's entry from .git/index. It does NOT delete the file
  from the working directory and does NOT remove the blob from
  .git/objects/ — a blob that nothing references is pruned later by
  git gc, after gc.pruneExpire. It does NOT update HEAD
  or any branch — a deletion only enters history when the next commit is
  made.
```

> **Try it 6 — `git rm --cached`: the refusal and `-f`** · about 4 minutes
>
> The same state as the `git diff` unit: all four files staged, and
> `README.md` edited again on disk after it was staged. There are no commits.
> `git status -sb` is the short status that Try it 2's lead explains.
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
> git add README.md
> echo "## Getting Started" >> README.md
> git add .
> echo "## Installation" >> README.md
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
> # AM README.md
> # A  src/app.js
> # A  src/utils/helpers.js
> ```
>
> **Task 1 — try to unstage README.md, then force it**
>
> ```bash
> git rm --cached README.md
> # error: the following file has staged content different from both
> #  the
> # file and the HEAD:
> #     README.md
> # (use -f to force removal)
> git rm -f --cached README.md
> # rm 'README.md'
> git status -sb
> # ## No commits yet on main
> # A  .env.example
> # A  src/app.js
> # A  src/utils/helpers.js
> # ?? README.md
> git ls-files
> # .env.example
> # src/app.js
> # src/utils/helpers.js
> tail -n 1 README.md
> # ## Installation
> ```
>
> *Shows:* the refusal protects the staged version, which exists only in the
> index. After `-f`, `README.md` is untracked but still on disk with the edit;
> the staged blob is left behind, orphaned.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    index: .env.example, README.md (b1643a9e…), src/app.js,       │
│                   src/utils/helpers.js                                   │
│            working directory: README.md has one more line than staged    │
│                                                                          │
│  git rm -f --cached README.md                                            │
│                                                                          │
│  AFTER     index: .env.example, src/app.js, src/utils/helpers.js         │
│            README.md: untracked, still on disk with both added lines     │
│            blob b1643a9e…: still stored, referenced by nothing           │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `git rm --cached` touches the index only: the file stays on disk, and the refusal is Git protecting a staged version that exists nowhere else.

---

## Part 4 — Walkthrough: Two Repositories, Sixteen Steps

Steps 1–8 use `src/tree-demo/` and work at the object level — no
`git add`, no working files. Steps 9–16 use `src/demo-app/` and follow the
staging area the way you will use it every day. After each step, the
**Expected** line says what you should see.

### Step 1 — Initialize the tree-demo repository

Open a terminal in this demo's folder (the one that holds this README).
Every path below is relative to it. First check that you are in the right
place:

```bash
ls README.md
```

**Expected:** `README.md`. If the shell says there is no such file, change
into this demo's folder first.

```bash
mkdir -p src/tree-demo && cd src/tree-demo && git init -b main
find .git/objects -type f
```

> **Black-box command:** `git init` creates an empty repository. It is
> used here only to get one; the command is taught in Demo 02. `-b main`
> names the first branch, so this step does not depend on any setting of
> yours, and the `&&` chain stops at the first failure.

**Expected:** Git prints `Initialized empty Git repository in …/tree-demo/.git/`.
`find` prints nothing — no objects yet. From here on you are inside
`tree-demo`.

### Step 2 — Create blob objects for every file

```bash
README_BLOB=$(printf "# Demo App\nA sample Node.js application.\n" \
  | git hash-object --stdin -w)
echo "README.md blob:      $README_BLOB"

ENV_BLOB=$(printf "PORT=3000\nDB_HOST=localhost\nDB_NAME=demoapp\n" \
  | git hash-object --stdin -w)
echo ".env.example blob:   $ENV_BLOB"

APP_BLOB=$( {
  printf "const express = require('express');\n"
  printf "const app = express();\n"
  printf "app.listen(3000);\n"
} | git hash-object --stdin -w )
echo "src/app.js blob:     $APP_BLOB"

HELPER_BLOB=$( {
  printf "function formatDate(d) { return d.toISOString(); }\n"
  printf "module.exports = { formatDate };\n"
} | git hash-object --stdin -w )
echo "src/utils/helpers.js blob: $HELPER_BLOB"

git cat-file --batch-all-objects --batch-check
```

**Expected:** four hashes — `dd6e976b…` (README.md), `d93c602d…`
(.env.example), `fd5f8f46…` (src/app.js), `56bb1d18…` (src/utils/helpers.js).
The listing shows four `blob` lines, of size 41, 44, 77, and 84 bytes.

> **Note:** these blobs exist only as objects in `.git/objects/` right now.
> No real files have been written to disk, and `.git/index` is still
> empty — Steps 1–6 work entirely at the object level.

### Step 3 — Create the utils/ tree

Each `git mktree` line has the format `mode SP type SP hash TAB name` (the
text format from Demo 02, Part 3). The TAB before the filename is
mandatory, which is why these commands use `printf` with `\t`.

```bash
UTILS_TREE=$(printf "100644 blob $HELPER_BLOB\thelpers.js\n" | git mktree)
echo "utils/ tree: $UTILS_TREE"

git cat-file -p $UTILS_TREE
git cat-file -t $UTILS_TREE
```

**Expected:** the tree hash `fa8b95b1305bd38a3b87cde9d6f88aba60121869`;
one entry, `100644 blob 56bb1d18… helpers.js`; then the type `tree`.

### Step 4 — Create the src/ tree

Subdirectory entries use mode `040000` and type `tree`.

```bash
SRC_TREE=$( {
  printf "100644 blob $APP_BLOB\tapp.js\n"
  printf "040000 tree $UTILS_TREE\tutils\n"
} | git mktree )
echo "src/ tree: $SRC_TREE"

git cat-file -p $SRC_TREE
```

**Expected:** the tree hash `f3dd986d24b57e08916fc15321ca51c49d94ca63`; two
entries — `100644 blob fd5f8f46… app.js` and `040000 tree fa8b95b1… utils`.

### Step 5 — Create the root tree

```bash
ROOT_TREE=$( {
  printf "100644 blob $ENV_BLOB\t.env.example\n"
  printf "100644 blob $README_BLOB\tREADME.md\n"
  printf "040000 tree $SRC_TREE\tsrc\n"
} | git mktree )
echo "Root tree: $ROOT_TREE"

git cat-file -p $ROOT_TREE
```

**Expected:** the root tree hash `6f4693b6e2b45bff3c5231e4eb9ea657efe7745e`;
three entries — `.env.example` and `README.md` as blobs, `src` as a tree.

### Step 6 — Walk the complete tree hierarchy

```bash
git cat-file -p $ROOT_TREE
git cat-file -p <hash-next-to-src>
git cat-file -p <hash-next-to-utils>

git cat-file --batch-all-objects --batch-check | wc -l
git ls-files
ls -l
```

Replace `<hash-next-to-src>` with the hash on the `src` line of the first
listing, and `<hash-next-to-utils>` with the hash on the `utils` line of
the second.

**Expected:** you descend root tree → `src/` tree → `utils/` tree. The
count is `7` — 4 blobs plus 3 trees. `git ls-files` prints nothing and
`ls -l` shows `total 0`: the index is empty and no real files exist.

### Step 7 — Load the tree into the index

```bash
git ls-files
git read-tree $ROOT_TREE
git ls-files -s
```

**Expected:** the first `git ls-files` prints nothing. After `read-tree`,
`git ls-files -s` lists four entries with stage number `0` — `.env.example`,
`README.md`, `src/app.js`, `src/utils/helpers.js` — each with its blob
hash from Step 2.

> **Why this step has no real purpose in this exact sequence:** the tree
> you just loaded with `read-tree` is the same tree you already built by
> hand with `mktree` — `read-tree` here is not creating anything new. It
> exists purely to demonstrate the mechanism. In real use you would never
> `mktree` a tree and then immediately `read-tree` it back — you would
> populate the index some other way (`git add`, or Git checking out a
> branch). The path you will use every day is `git add`, in Steps 9–16.

### Step 8 — Derive the same tree from the index

```bash
WRITE_TREE_RESULT=$(git write-tree)
echo "write-tree result: $WRITE_TREE_RESULT"
echo "original root tree: $ROOT_TREE"
```

**Expected:** both lines show the identical hash,
`6f4693b6e2b45bff3c5231e4eb9ea657efe7745e` — the same tree reached two
ways: built by hand with `mktree`, and derived by `write-tree` from a
populated index.

> **Next demo:** you now have a complete, nested root tree, confirmed two
> ways. The command that turns a tree into a real point in history is
> `git commit-tree`. It creates a commit object but does not, by itself,
> make it part of any branch — a separate ref update does that. Both
> ideas are Demo 05's whole subject; nothing here is repeated there.

### Step 9 — Initialize the demo-app repository and set identity

Return to this demo's folder first: if you are still inside
`src/tree-demo` from Step 8, run `cd ../..`. Then:

```bash
ls README.md
mkdir -p src/demo-app && cd src/demo-app && git init -b main

git config user.name "demoit"
git config user.email "demoit@lab.local"
```

Identity is set locally (no `--global`) so this repo stays fully
self-contained, matching this demo's isolation guarantee, even though
your global identity from Demo 01 would otherwise apply.

**Expected:** `README.md`, then `Initialized empty Git repository in
…/demo-app/.git/`. From here on you are inside `demo-app`.

### Step 10 — Create the working directory files

```bash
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

git status
git ls-files
git ls-files --others
```

> **Black-box command:** `git status` reports how the working directory,
> the index, and the last commit differ. It is used here only to read the
> state you build; the command is taught in Demo 03.

**Expected:** `git status` says `On branch main`, `No commits yet`, and
lists `.env.example`, `README.md`, and `src/` under `Untracked files`.
`git ls-files` prints nothing (empty index). `git ls-files --others`
lists the four files individually: `.env.example`, `README.md`,
`src/app.js`, `src/utils/helpers.js`.

### Step 11 — Stage a file, then watch the orphan happen live

```bash
git add README.md
git ls-files -s README.md
git cat-file -p f7f3b240e113fd87dd5e7ce903d15f284aa5fde8

echo "## Getting Started" >> README.md
git add README.md
git ls-files -s README.md
git cat-file -p b1643a9e435940b4947245ccd31c95957a33822c
```

**Expected:** the first `ls-files -s` shows blob `f7f3b240…`; after the
edit and second `git add` it shows a different blob, `b1643a9e…`. Both
`cat-file -p` calls work: the first prints the original two lines, the
second prints them plus `## Getting Started`.

The index now points to the second blob only. The first blob is still
physically stored and readable — before any commit exists. Nothing in the
index, a ref, or a commit points to it any more: it became unreachable
the moment the second `git add` ran, not at some future commit. It stays
readable until `git gc` removes it after `gc.pruneExpire` passes.

### Step 12 — Stage the remaining files

```bash
git add .env.example src/
git ls-files -s
git cat-file --batch-all-objects --batch-check
```

**Expected:** four index entries — `.env.example`, `README.md`,
`src/app.js`, `src/utils/helpers.js`. The listing shows five `blob` lines
and no `tree` lines: still no tree objects, only blobs. (One of the five
is the orphaned first README blob; the index-tracks-flat-paths fact from
Part 2 is why no trees exist yet.)

### Step 13 — Modify a staged file and see both states at once

```bash
echo "## Installation" >> README.md
git status
```

**Expected:** `README.md` appears twice. Under `Changes to be committed`
it is `new file: README.md` — the staged version with `## Getting
Started`. Under `Changes not staged for commit` it is `modified:
README.md` — the disk version with `## Installation` as well. The index
holds the staged snapshot; the working directory has gone further since.
Git tracks both independently — neither is wrong.

### Step 14 — Run all three diff modes

```bash
git diff
git diff --cached
git diff HEAD
```

**Expected:** `git diff` shows one added line, `+## Installation`, under
the hunk header `@@ -1,3 +1,4 @@` — an edit not yet staged, so a commit
right now would not include it. `git diff --cached` shows all four files
as new files (`new file mode 100644`, `--- /dev/null`), with README.md
including `## Getting Started` but not `## Installation` — exactly what
the next commit would record. `git diff HEAD` fails with `fatal: ambiguous
argument 'HEAD': unknown revision or path not in the working tree.` —
there is no commit yet, so HEAD cannot resolve. It becomes usable after
the first commit, in Demo 05.

> **The three questions to ask before every real commit:**
> 1. "What have I changed that isn't staged?" → `git diff`
> 2. "What will this commit contain?" → `git diff --cached`
> 3. "What changed in total since my last commit?" → `git diff HEAD` (needs a prior commit)

### Step 15 — Use git rm --cached and hit its one refusal case

```bash
cat README.md
git ls-files README.md
git status

git rm --cached README.md
git rm -f --cached README.md

git status
ls README.md
cat README.md
```

Current state going in: the index holds `README.md` with `## Getting
Started`; the working directory has `## Getting Started` plus `##
Installation`; there are no commits. All three areas disagree.

**Expected:** `cat` shows the file with both appended lines. `git ls-files
README.md` still lists it. `git status` shows the two versions of
`README.md` (staged and modified). The first `git rm --cached` refuses:
`error: the following file has staged content different from both the
file and the HEAD:` followed by `README.md` and `(use -f to force
removal)`. The staged version of `README.md` exists only in the index — it
is not in HEAD (no commits) and not in the working directory (the disk has
a further-edited version) — so removing the entry without `-f` would
discard that snapshot for good. After `-f`, Git prints `rm 'README.md'`;
`git status` shows README.md under `Untracked files`; `ls` and `cat` show
the file is still on disk with both lines. The staged version is gone
from the index, and its blob remains in `.git/objects/` as an orphan.

> **`git restore --staged` is not demonstrated here.** It restores the
> index entry to HEAD's version of the file. This repo has no commits yet
> — there is no HEAD. `git restore --staged` fails unconditionally in this
> environment with `fatal: could not resolve 'HEAD'`. It is covered in
> Demo 06, where commits exist and HEAD can be resolved.

### Step 16 — Re-stage cleanly, build the tree, and verify

```bash
git add -A
git ls-files -s
git status
git cat-file --batch-all-objects --batch-check

FINAL_TREE=$(git write-tree)
echo "Final tree: $FINAL_TREE"
git cat-file --batch-all-objects --batch-check
git cat-file -p $FINAL_TREE
```

Follow the src/ entry down the tree the same way as in Step 6:

```bash
git cat-file -p <hash-next-to-src>
git cat-file -p <hash-next-to-utils>
```

**Expected:** `git ls-files -s` shows four entries, README.md at its
current working-directory version. `git status` says `No commits yet` and
lists the staged files — nothing has been committed. The first listing
shows six `blob` lines and no `tree` lines: `.env.example`, `src/app.js`
and `src/utils/helpers.js` once each, and three README.md versions —
`f7f3b240…` (Step 11, orphaned), `b1643a9e…` (the staged version removed
in Step 15, orphaned) and the current one. After `git write-tree` the
second listing shows the same six blobs plus three new `tree` lines: one
each for the root, `src/`, and `utils/`. `write-tree` created exactly
those three objects — one tree per directory level — and never creates
blobs. The tree walk shows `.env.example`, `README.md`, and `src` at the
root, then `app.js` and `utils` in `src/`, then `helpers.js`.

> **Reachability:** every object in the listing is present and readable,
> but the listing does not distinguish orphaned objects from reachable
> ones — it shows all loose objects until `git gc` removes the
> unreachable ones. The two orphaned README blobs (Steps 11 and 15) were
> orphaned the moment they were superseded, well before this step.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# BUILD AND INSPECT TREES (Steps 1–8)
# ─────────────────────────────────────────────────────
# create a blob from stdin; one tree from stdin entries; load a tree into
#   the index; create trees from the index; print contents, type, and all
#   objects with type and size
git hash-object --stdin -w
git mktree
git read-tree <tree-hash>
git write-tree
git cat-file -p <hash>
git cat-file -t <hash>
git cat-file --batch-all-objects --batch-check

# ─────────────────────────────────────────────────────
# INSPECT THE INDEX (Steps 7–16)
# ─────────────────────────────────────────────────────
# tracked names; mode | hash | stage | path; with status flags; untracked;
#   untracked respecting .gitignore
git ls-files
git ls-files -s
git ls-files -v
git ls-files --others
git ls-files --others --exclude-standard

# ─────────────────────────────────────────────────────
# COMPARE AREAS
# ─────────────────────────────────────────────────────
# working dir vs index; index vs last commit; working dir vs last commit
#   (needs a commit); vs any commit or ref; summary; filenames only
git diff
git diff --cached
git diff HEAD
git diff <commit-or-ref>
git diff --stat
git diff --name-only

# ─────────────────────────────────────────────────────
# STAGE AND UNSTAGE
# ─────────────────────────────────────────────────────
# stage a file; stage from here down; stage everything; index only (needs
#   no HEAD); force past the refusal case
git add <file>
git add .
git add -A
git rm --cached <file>
git rm -f --cached <file>
```

---

## What You Learned

- ✅ Built a three-level nested tree by hand — blobs, a `utils/` tree, a
  `src/` tree, and a root tree — and walked it from the root down
- ✅ Saw structural sharing: only the objects on a changed path get new
  hashes, and everything else is reused by hash
- ✅ Moved content both ways between the index and tree objects with
  `git read-tree` and `git write-tree`, and reached the identical root
  tree hash two different ways
- ✅ Confirmed that the index stores flat file paths — never directories —
  and saw `git ls-files` show staged files, untracked files, and status
  flags
- ✅ Watched `git add` write a blob on every new version, saw the old blob
  become unreachable at the second `git add`, and compared the three
  areas with `git diff`, `git diff --cached`, and `git diff HEAD`
- ✅ Removed a file from the index with `git rm --cached` and hit its one
  refusal case, then forced past it knowingly

---

## Key Takeaways

1. **Nested directories in Git are trees pointing to trees — each directory level is a separate tree object.** If `src/app.js` changes, Git creates a new blob for `app.js`, a new tree for `src/`, and a new root tree. Everything else is reused by hash. This structural sharing keeps repositories compact even with long histories.

2. **`git read-tree` and `git write-tree` move content between the index and tree objects in opposite directions.** `read-tree` loads an existing tree's contents into the index. `write-tree` derives tree objects from whatever the index currently holds. Every real `git commit` does the same work as `write-tree` — `read-tree` underlies operations like `git checkout` and `git merge` rather than being something you typically run directly.

3. **`git write-tree` needs a populated index to produce a useful tree.** With an empty index it still succeeds, but it only returns the empty tree (`4b825dc6…`). In day-to-day use, the index gets populated by `git add`. The result is identical regardless of how the index got populated: same index content always produces the same tree hash.

4. **The index stores flat file paths, not directories.** `.git/index` has an entry for `src/utils/helpers.js` — no separate entries for `src/` or `src/utils/`. Directory tree objects are reconstructed from these flat paths only when `git write-tree` runs.

5. **`git status` is fast because of a two-step check, not a single shortcut.** Git first compares the file's current stat data (timestamps, size and similar fields) against the index — if they match, it trusts the stored hash with no file read at all. Only on a mismatch does Git read the file and compute a real hash to confirm whether content actually changed. `git add` takes the same shortcut for a file whose stat data still matches its index entry.

6. **`git rm --cached` removes a file from the index without touching the working directory — it does not need HEAD to exist.** The one case where it refuses is when the index version differs from both the working directory and HEAD simultaneously: that staged version exists nowhere else, so Git requires `-f` to confirm you understand you are discarding it.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git init` | Initialize a new empty repository (black box here) |
| `git init -b main` | Initialize a repository whose first branch is `main` (Break-Fix setup) |
| `git config user.name "Name"` | Set the author name for this repository only |
| `git config user.email "email"` | Set the author email for this repository only |
| `git hash-object --stdin -w` | Create a blob from stdin |
| `git hash-object -w <file>` | Create a blob from a file |
| `git mktree` | Create one tree object from entries on stdin |
| `git cat-file -p <hash>` | Print an object's contents |
| `git cat-file -t <hash>` | Print an object's type |
| `git cat-file --batch-all-objects --batch-check` | List every object with type and size |
| `git read-tree <tree-hash>` | Load a tree into the index |
| `git read-tree --empty` | Empty the index |
| `git write-tree` | Create tree objects from the index; print the root hash |
| `git ls-files` | List tracked file names |
| `git ls-files -s` | Mode, hash, stage number, and path per entry |
| `git ls-files -v` | Tracked files with status flags |
| `git ls-files --others` | List untracked files |
| `git ls-files --others --exclude-standard` | Untracked files, minus `.gitignore` matches |
| `git status` | Show working directory, index, and commit state (black box here) |
| `git status -sb` | Short form with a branch line (black box here; codes explained in Demo 06) |
| `git add <file>` | Stage a file (recursive for a directory) |
| `git add .` | Stage all changes from the current directory down |
| `git add -A` | Stage all changes, including deletions, repository-wide |
| `git diff` | Working directory vs index — what is not staged |
| `git diff --cached` | Index vs last commit — what the next commit will contain |
| `git diff HEAD` | Working directory vs last commit (needs a commit) |
| `git diff <commit-or-ref>` | Working directory vs any named commit or ref |
| `git diff --stat` | Summary of files and lines changed |
| `git diff --name-only` | Changed filenames only |
| `git rm --cached <file>` | Remove a file from the index; keep it on disk |
| `git rm -f --cached <file>` | Force it, past the one refusal case |
| `git rm <file>` | Remove from the index AND delete from disk |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git mktree` fails with `fatal: input format error: …` | A space instead of a TAB between the hash and the filename | Use `printf` with `\t` — not `echo` and spaces |
| File shows in both staged and unstaged | File modified after `git add` | `git add <file>` again to update the staged version |
| `git diff --cached` shows nothing | Nothing staged | Run `git add` first |
| `git diff HEAD` errors: "ambiguous argument HEAD" | No commits exist yet | Expected pre-Demo-05 — use `git diff` and `git diff --cached` instead |
| `git add <path>` fails with `fatal: pathspec '<path>' did not match any files` | The path matches nothing — a typo, or the wrong directory | Check the spelling with `ls`; run `git status` to see what Git can see |
| `git restore --staged <file>` fails with `fatal: could not resolve 'HEAD'` | The repository has no commits yet, so there is no HEAD to restore from | Use `git rm --cached <file>` (it needs no HEAD) until the first commit; `git restore --staged` is covered in Demo 06 |
| `git rm --cached` errors: "staged content different" | Index version differs from both working directory and HEAD (or no HEAD and working dir has diverged) — staged version exists nowhere else | Use `git rm -f --cached <file>` to force removal, confirming you accept that staged version will be discarded |
| `git write-tree` fails | Merge conflict entries in index (stage number > 0) | Resolve conflicts — `git ls-files -s` shows entries with stage 1/2/3 |
| Object still readable after re-staging over it | Expected — an unreferenced blob stays until `git gc` prunes it, after `gc.pruneExpire` (2 weeks by default) | Not an error — confirms the orphan mechanism shown in Step 11 |
| Step 9 `mkdir -p src/demo-app` creates the folder inside `tree-demo` | You were still in `src/tree-demo` from Step 8 | `cd ../..` back to this demo's folder, remove the stray `src/` inside `tree-demo`, and redo Step 9 |

---

## Break-Fix Scenario

### Setup

Run this from this demo's folder (the one that holds this README):

```bash
mkdir -p src/break-fix && cd src/break-fix && git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

cat > server.js << 'EOF'
const http = require('http');
http.createServer((req, res) => res.end('ok')).listen(8080);
EOF

cat > config.json << 'EOF'
{ "port": 8080, "debug": false }
EOF
```

Now run each broken command, diagnose the error from the output alone, and fix it:

```bash
# Command 1 — build a tree entry for server.js
echo "100644 blob $(git hash-object -w server.js) server.js" | git mktree

# Command 2 — stage everything
git ADD -A

# Command 3 — see what will be in the next commit
git diff

# Command 4 — remove config.json from staging without deleting from disk
git rm config.json
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — missing tab separator in the `mktree` entry**

Git returns: `fatal: input format error: 100644 blob 5f3c28211356d1dc564cb0e791da18721f68da33 server.js`
(the hash is the blob of `server.js`, which is the same on every machine).

`git mktree` requires a tab character between the hash and the filename — not a space. The `echo` here produced `"...blob <hash> server.js"` with a space, which `mktree` cannot parse as a valid entry.

Fix: use `printf` with an explicit `\t`:
```bash
printf "100644 blob $(git hash-object -w server.js)\tserver.js\n" | git mktree
```

---

**Error 2 — `git ADD -A` (uppercase ADD)**

Git returns: `git: 'ADD' is not a git command. See 'git --help'.`

Git commands are case-sensitive and always lowercase. Nothing was staged.

Fix: `git add -A`

---

**Error 3 — `git diff` shows nothing when the question asked about the next commit**

Once Command 2 is fixed and has staged everything, `git diff` prints nothing: with no flags it compares the working directory against the index, and they are identical — there are no unstaged changes. The question asked what the next commit will contain, which requires:

Fix: `git diff --cached`

---

**Error 4 — `git rm config.json` (missing `--cached` flag)**

With `config.json` staged (and no commits yet), Git returns:
```
error: the following file has changes staged in the index:
    config.json
(use --cached to keep the file, or -f to force removal)
```

`git rm` without `--cached` would delete the file from both the index AND the working directory. Git refuses because the staged content would be lost.

The goal was to remove it from the index while keeping it on disk.

Fix: `git rm --cached config.json`

Verify the file is still on disk afterward: `ls config.json`

</details>

### Clean up

When you have finished, remove the folder. It holds only the throwaway
repository:

```bash
cd ../.. && rm -rf src/break-fix
```

---

## Interview Prep

**Q1. A colleague says two commits with the same file content but different commit messages must have different tree hashes too. Are they right?**
No. A tree object's hash depends only on its entries — file names, modes, and blob/tree hashes of its children. The commit message lives in the commit object, not the tree. Two commits can point to the identical tree hash if nothing about the file content or structure changed between them — only the commit objects themselves differ, because they carry different messages, timestamps, or parent pointers. This is exactly what Steps 7 and 8 demonstrated: the same root tree reached via `mktree`+`read-tree` and via `write-tree` produced the identical hash both times, because tree identity is purely about content, never about how it was built or what gets said about it later.

**Q2. You run `git rm --cached config.json` and it fails with "staged content different from both the file and the HEAD." What is happening, and what are your options?**
The error fires when three conditions are simultaneously true: the index holds a version of `config.json`, the working directory has a different version (edited since the last `git add`), and HEAD either doesn't exist or has yet another different version. In that state, the staged snapshot exists nowhere else — removing the index entry without warning would permanently discard it. Two options: `git rm -f --cached config.json` to force the removal and accept that the staged version is gone (use this when you've confirmed the staged version is not needed), or `git add config.json` first to bring the index version in sync with the working directory, then `git rm --cached config.json` will succeed without force.

**Q3. You want to stop tracking a file that already exists in the repository without deleting it from disk. What is the exact sequence of commands?**
First, remove it from the index: `git rm --cached <filename>`. This removes the index entry immediately and keeps the file on disk. Second, add the filename to `.gitignore` to prevent it from being re-staged accidentally: `echo "<filename>" >> .gitignore`. Third, stage the `.gitignore` update and commit: `git add .gitignore && git commit -m "Stop tracking <filename>"`. At this point, the file is on disk, no longer tracked by Git, and protected from being re-added by `.gitignore`. The distinction from `git rm <filename>` (no `--cached`) is critical — without `--cached`, `git rm` deletes the file from disk.

**Q4. Why does `git status` stay fast on a repository with tens of thousands of tracked files, even though it appears to check every single one?**
Because the expensive part — reading file content and computing a SHA-1 — only happens for files whose stat data changed. Git's first pass compares each file's current stat data (`ctime`, `mtime`, size and similar fields) against the values already stored in the index entry; if they match, Git trusts the stored hash without touching the file's content at all. Only on a mismatch does Git fall through to actually reading the file and rehashing it, to confirm whether the content genuinely changed or just got touched. On a repo where 3 files out of 50,000 actually changed, the cheap stat comparison runs 50,000 times but the expensive read-and-hash runs only 3 times.

---

## What's Next

**Next: Demo 05 — Commits & The Three-Area Model.**
You now have a verified, nested root tree — but nothing in Git points to it
yet. A commit is the object that gives a tree permanence: it records who
created it, when, why, and what came before it. Demo 05 takes the tree
idea from this demo and wraps it in real commits, first by hand with
`git commit-tree` and `git update-ref`, then with `git commit`. You see
what HEAD and a branch actually are on disk, how parent pointers build the
commit chain, why author and committer are two separate fields, and how
`git log` walks the chain.

Following that: **Demo 06 — File Lifecycle & Basic Workflow**, where the
daily workflow begins.

---

## References

| Topic | Resource |
|---|---|
| git-add documentation | https://git-scm.com/docs/git-add |
| git-ls-files documentation | https://git-scm.com/docs/git-ls-files |
| git-diff documentation | https://git-scm.com/docs/git-diff |
| git-rm documentation | https://git-scm.com/docs/git-rm |
| git-write-tree documentation | https://git-scm.com/docs/git-write-tree |
| git-read-tree documentation | https://git-scm.com/docs/git-read-tree |
| git-mktree documentation | https://git-scm.com/docs/git-mktree |
| Git index format specification | https://git-scm.com/docs/index-format |
| Pro Git — Reset Demystified (the index in depth) | https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified |

---

## Appendix — Anki Cards

**04-trees-staging-area-anki.csv:**

```
#deck:git-mastery-labs::Section 1 - Git Foundations & Internals::04-trees-staging-area
#separator:Comma
#columns:Front,Back,Tags
"A project has src/utils/helpers.js. How many tree objects does Git need to represent this path?","Three: one for the root directory, one for src/, and one for src/utils/. Each directory level is a separate tree object. The helpers.js file itself is a blob pointed to by the utils/ tree.","demo04 internals trees nested"
"What is the difference between git read-tree and git write-tree?","They move content in opposite directions. git read-tree loads an existing tree object's contents into the index. git write-tree derives tree objects from whatever is currently in the index. git commit does the same work as write-tree; read-tree underlies operations like git checkout and git merge rather than being run directly day to day.","demo04 commands read-tree write-tree"
"What must be true of the index before calling git write-tree?","The index must be populated to get a useful tree — an empty index still succeeds, but it only yields the empty tree (4b825dc6...). In real use, the index is populated by git add. Same index content always produces the same tree hash, regardless of how that index was populated.","demo04 commands write-tree precondition"
"Does git commit-tree update HEAD or any branch ref when it creates a commit object?","No. git commit-tree only creates the commit object itself in .git/objects/. Making that commit reachable as 'the current state of a branch' requires a separate step — updating a branch ref (e.g. refs/heads/main) to point at the new commit hash. Without that step, the commit object exists but nothing points to it. Covered in full in Demo 05.","demo04 commands commit-tree head forward-reference"
"What is the difference between git diff and git diff --cached?","git diff compares the working directory against the index — shows changes not yet staged (will NOT be in the next commit unless added). git diff --cached compares the index against the last commit — shows exactly what the next commit will contain. git diff HEAD combines both and requires at least one commit to exist. HEAD is just one example of a more general git diff <commit-or-ref> capability.","demo04 commands diff staged"
"You run git add . on a directory containing src/utils/helpers.js. How many tree objects does git add create?","None. git add creates blob objects for file contents and updates .git/index entries with flat file paths. Tree objects (src/ tree, utils/ tree, root tree) are created later by the work that git write-tree does and that git commit does itself.","demo04 internals add trees index"
"What is the difference between git add . and git add -A?","Both stage new and modified files recursively. The differences: git add . stages only from the current directory downward — files outside the current directory subtree are untouched. git add -A stages all changes across the entire repository regardless of which directory you are in, including all deletions everywhere; a rename is staged as the old path deleted and the new path added, and git status and git diff then show the pair as a rename. Use git add -A from the repo root when you want to capture every change in one command.","demo04 commands add add-A"
"In a repository with no commits yet, you run git rm --cached config.json. It succeeds. Why does it not need HEAD?","git rm --cached removes the index entry for a file directly — it does not need HEAD to exist because it is not restoring anything. It simply removes the entry from .git/index. It only refuses (with an error) when all three areas disagree simultaneously: index, working directory, and HEAD (or the absence of HEAD when the working directory has diverged). When the working directory still matches what is staged, git rm --cached succeeds with zero commits in the repo.","demo04 commands rm-cached head no-commits"
"git rm --cached config.json fails with 'staged content different from both the file and the HEAD'. What exactly is happening and what are the two options?","The index holds a version of config.json, the working directory has a different (more edited) version, and HEAD either doesn't exist or has yet another version. The staged snapshot exists nowhere else — removing it would permanently discard it. Option 1: git rm -f --cached config.json to force removal (use when you confirm the staged version is not needed). Option 2: git add config.json first to sync the index with the working directory, then git rm --cached config.json succeeds without force.","demo04 commands rm-cached error force"
"What is the difference between git rm config.json and git rm --cached config.json?","git rm config.json deletes the file from both the index AND the working directory — the file is removed from disk. git rm --cached config.json removes the file's entry from the index only — the file stays on disk unchanged. Without --cached, Git also requires -f if the file has local modifications. Use --cached when you want to stop tracking a file without deleting it.","demo04 commands rm rm-cached difference"
"Why does git status run fast on large repositories with tens of thousands of files?","git status first compares each file's current stat data (timestamps, size and similar fields) against the values stored in the index. If they match, the file is assumed unchanged and Git trusts the stored hash with no file read at all. Only on a mismatch does Git read the file and compute a real hash to confirm whether content changed. The expensive read-and-hash step runs only for files whose stat data moved, not for every tracked file.","demo04 internals index performance mtime"
"The index stores flat file paths. What does this mean for src/utils/helpers.js?","The index has one entry with path src/utils/helpers.js — not separate entries for the directories src/ and src/utils/. Directory names appear only as prefixes of file paths. The tree objects that represent src/ and src/utils/ as directories are created from these path prefixes only when git write-tree runs.","demo04 internals index paths"
"What does git ls-files -s show, compared to plain git ls-files?","Plain git ls-files shows only tracked file paths. git ls-files -s adds, per file: the file mode, the blob SHA-1 hash, and the stage number (0 for a normal tracked file; 1/2/3 only appear during an unresolved merge conflict). -s is the option used to verify exactly what the index currently points to for each file.","demo04 commands ls-files"
"git diff HEAD fails with 'fatal: ambiguous argument HEAD' — what is the cause?","The repository has no commits yet. git diff HEAD tries to resolve HEAD to a commit hash, but HEAD cannot resolve until the first commit exists. git diff and git diff --cached both work without any commits — git diff --cached compares the index against an implied empty tree. git diff HEAD becomes usable after the first commit, in Demo 05.","demo04 commands diff head no-commits"
"What does git commit-tree create, and is it demonstrated fully in this demo?","git commit-tree wraps a tree object in a commit object — adding author, committer, an optional parent pointer, and a message. It is only named in this demo. The full demonstration — root commits, parent pointers, and the commit chain — is covered in detail in Demo 05.","demo04 commands commit-tree forward-reference"
"You build a tree entry with echo and spaces between the hash and the filename, then pipe it to git mktree. What happens?","Git fails with 'fatal: input format error: 100644 blob <hash> server.js'. git mktree requires a TAB between the hash and the filename, so the entry cannot be parsed. Use printf with an explicit \t instead of echo with spaces.","demo04 commands mktree break-fix format"
"You type git ADD -A (uppercase) and Git errors. What is the message and did anything get staged?","git: 'ADD' is not a git command. See 'git --help'. Git command names are case-sensitive and always lowercase, and nothing was staged. Use git add -A.","demo04 commands add break-fix case-sensitivity"
```

---

## Appendix — Quiz

**04-trees-staging-area-quiz.md:**

````markdown
# Quiz — Demo 04: Trees, Staging Area & Working Directory

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 05.

---

**Q1.** You have a committed tree with `README.md`, `.env.example`, and
`src/app.js` + `src/utils/helpers.js`. You edit only `src/app.js` and
build a new tree. Which objects get a brand-new hash?

- A) Every object in the tree — changing any file rebuilds everything
- B) Only the blob for app.js — every tree object is reused as-is
- C) Only a new blob for app.js, a new src/ tree, and a new root tree — README.md, .env.example, and the entire utils/ subtree are reused unchanged
- D) Only the root tree — Git always creates exactly one new object per commit

<details>
<summary>Answer</summary>

**C** — Structural sharing means only the objects on the changed path get
new hashes: a new `app.js` blob, a new `src/` tree (because one of its
entries changed), and a new root tree (because `src/`'s hash changed).
`README.md`, `.env.example`, and the entire `utils/` subtree are
byte-for-byte identical to before, so Git reuses those existing objects
by hash rather than recreating them. A tree's own hash depends on its
children's hashes, so a changed blob forces every tree above it to change.

</details>

---

**Q2.** On a repo with 50,000 tracked files where only 3 changed, why
does `git status` stay fast?

- A) Git only checks files modified in the last 24 hours
- B) Git compares each file's current stat data (timestamps, size and similar fields) against the index first — the expensive read-and-hash only runs on the handful of files whose stat data actually changed
- C) Git status only checks files in the current directory, not the whole repo
- D) Git maintains a separate cache file listing exactly which files changed

<details>
<summary>Answer</summary>

**B** — The cheap stat comparison runs for every tracked file, but it's
just comparing values already stored in the index — no file is opened.
Only when something doesn't match does Git fall through to actually
reading the file and computing a real SHA-1 to confirm whether content
genuinely changed.

</details>

---

**Q3.** In `git ls-files -s` output, what does the stage number column
normally show for an ordinary tracked file with no merge conflict?

- A) 0
- B) 1
- C) A random number assigned at staging time
- D) The file's permission mode

<details>
<summary>Answer</summary>

**A** — Stage 0 means "normal, no conflict." Stage numbers 1 (base), 2
(ours), and 3 (theirs) only appear in the index during an unresolved
merge conflict, when Git needs to track three competing versions of the
same path simultaneously.

</details>

---

**Q4.** In a repo with staged files but zero commits, what happens when
you run `git diff HEAD`?

- A) It shows the same output as `git diff --cached`
- B) It shows an empty diff, since there's nothing to compare against
- C) It automatically falls back to comparing against an empty tree
- D) It fails: `fatal: ambiguous argument 'HEAD': unknown revision...` — HEAD cannot resolve to anything yet

<details>
<summary>Answer</summary>

**D** — `git diff HEAD` needs to resolve HEAD to a commit before it can
compare anything against it. With zero commits, there is no commit for
HEAD to point to, so Git fails outright rather than falling back to any
default. `git diff` and `git diff --cached` both work fine with no
commits — only `git diff HEAD` (and other commit-relative forms) require
one to exist.

</details>

---

**Q5.** Why can `git rm --cached <file>` succeed in a brand new
repository that has zero commits?

- A) It only removes the file's entry from the index directly; it isn't restoring anything from HEAD, so HEAD doesn't need to exist
- B) It can't — it always requires at least one commit to exist
- C) Git silently creates an empty initial commit first
- D) `--cached` implies `--allow-empty`

<details>
<summary>Answer</summary>

**A** — `git rm --cached` removes an index entry — a pure subtraction
from `.git/index`. It refuses only when the index, working directory,
and HEAD all disagree simultaneously (or HEAD is absent and the working
directory has diverged) — which requires comparing against HEAD only in
that specific conflict case, not as a general precondition. In the
common case where the working directory still matches what's staged, no
HEAD comparison is needed at all.

</details>

---

**Q6.** What is the key difference between `git rm <file>` and `git rm
--cached <file>`?

- A) They are identical — `--cached` is a no-op flag
- B) `git rm --cached` deletes the file from disk but keeps it staged
- C) `git rm` only works after a commit exists; `git rm --cached` does not
- D) `git rm` deletes the file from both the index and the working directory; `git rm --cached` removes only the index entry, leaving the file on disk

<details>
<summary>Answer</summary>

**D** — Plain `git rm` is a full removal: index entry gone, file deleted
from disk. `--cached` scopes the removal to the index only — the file
remains exactly where it was on disk, just untracked going forward.

</details>

---

**Q7.** Does `.git/index` contain a separate entry for the `src/`
directory itself, alongside `src/app.js`?

- A) Yes — one entry per directory plus one per file
- B) No — the index stores only flat file paths; directories are implied by path separators, not stored as their own entries
- C) Yes, but only for directories containing more than one file
- D) No — directories are stored in `.git/refs/` instead

<details>
<summary>Answer</summary>

**B** — The index is a flat list of file paths. `src/utils/helpers.js` is
one entry; there is no separate `src/` or `src/utils/` entry anywhere in
the index. Directory tree objects only get built — from these flat path
prefixes — when `git write-tree` runs.

</details>

---

**Q8.** `git write-tree` is called twice on the same repo with no index
changes between calls. What does the second call return?

- A) An error — tree objects cannot be created twice
- B) A different hash — Git appends a version counter to avoid duplicates
- C) The same hash as the first call — same content always produces the same SHA-1
- D) An empty hash — the objects already exist and are not rewritten

<details>
<summary>Answer</summary>

**C** — Git is content-addressed. Same index content produces the same
tree content produces the same SHA-1 hash. `git write-tree` is idempotent.
The second call finds all the needed tree objects already in
`.git/objects/` and returns the identical root hash. This is the same
principle that let Steps 7 and 8 reach the identical tree hash two
different ways — via `mktree`+`read-tree` by hand, and via `write-tree`
from a populated index.

</details>

---

**Q9.** Which statement about `git read-tree` and `git write-tree` is
correct?

- A) `git read-tree` creates tree objects from the index; `git write-tree` loads a tree into the index
- B) `git read-tree` loads an existing tree's contents into the index; `git write-tree` creates tree objects from the index
- C) Both load trees into the index — `write-tree` also updates HEAD
- D) Both create tree objects from the working directory without touching the index

<details>
<summary>Answer</summary>

**B** — The two commands move content in opposite directions.
`git read-tree <tree>` fills the index from a tree that already exists and,
without `-u`, leaves the working directory alone. `git write-tree` builds
tree objects from whatever the index holds and prints the root hash; it
changes neither the index nor HEAD. Every `git commit` does the same work
as `write-tree`.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import the Anki cards and move to Demo 05 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````