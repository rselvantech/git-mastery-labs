# Demo 03 — SHA-1 & Object Storage Deep Dive

## Overview

In Demo 02 you created blobs and trees using plumbing commands and took
it on faith that Git's SHA-1 hashing works a certain way. In this demo
you verify everything from scratch — no trust required.

You will reproduce SHA-1 hashes manually using only shell utilities,
read raw compressed object files using Python, prove the four-field
object structure by matching hashes, and understand exactly how Git
manages storage at scale through loose objects, pack files, and garbage
collection.

**How to use the labs.** Every command block assumes your terminal is
open in this demo's folder — the folder that holds this README — and uses
only relative paths. The walkthrough in Part 6 is the continuous lab. The
**Try it** blocks in Part 5 are optional, independent practice: each
builds its own throwaway repository in a `try-it` folder under `src/`, so you can do any
of them, in any order, before or after the walkthrough. In a Try it, lines
that start with `#` show the output you should see; they are not commands,
so skip them if your shell does not accept them when you paste.

**What this demo covers:**

- Reproducing SHA-1 hashes from scratch — proving the header is real
- What zlib compression is and where it appears across common tools
- Reading raw zlib-compressed object files using Python
- Collision probability — why SHA-1 is safe for Git's use case
- Loose objects vs pack files — how Git manages storage at scale
- Delta compression — how pack files store file versions efficiently
- `git count-objects` — inspecting repository storage statistics
- `git status` — comparing the working directory, the index and the last
  commit, read at three points in the walkthrough
- `git gc` — what garbage collection does and when it triggers
- `git fsck` — checking object integrity and finding unreachable and
  dangling objects, including a dropped stash
- `git verify-pack` — reading pack file contents
- Spaced recall practice (3 questions from Demo 02 — no peeking)

> **Checkpoint note:** This demo has two halves. Parts 1–4 are concepts —
> zlib, collision probability, loose vs packed storage, and unreachable
> objects. Parts 5–6 are hands-on — the commands, then a walkthrough. A
> checkpoint after Part 4 marks a natural place to stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 02 complete | Builds on Demo 02: `src/first-project/` exists with 2 blobs + 1 tree | Inside Demo 02's `src/first-project/`, `git count-objects` reports `3 objects` |
| Git version | 2.56.1 or newer | `git --version` |
| Python 3 | Any recent version | `python3 --version` |
| Terminal | macOS/Linux or WSL2 | — |

> **Builds on Demo 02.** This demo has no repository of its own:
> `src/first-project/` is a symlink to the repo you built in Demo 02, and
> Steps 9–12 add commits to it. Do not delete either folder.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| SHA-1 reproduction | How to generate the exact same hash Git produces, from scratch |
| zlib compression | What it is, how Git uses it, and where else it appears |
| Hash collision probability | Why SHA-1 collisions are not a practical concern for Git |
| Loose objects | Individual per-object files in `.git/objects/` |
| Pack files | Compressed multi-object files Git creates for efficiency |
| Delta compression | How pack files store similar objects as diffs |
| `git count-objects` | How to measure loose object and pack file storage |
| `git status` | How to read the three comparisons it reports: staged, not staged and untracked |
| `git gc` | What garbage collection does, when it runs, key config values |
| `git fsck` | How to check object integrity, list unreachable and dangling objects, and recover one with `--lost-found` |
| `git verify-pack` | How to inspect pack file contents |

---

## Directory Structure

```
03-sha1-object-storage/
├── README.md                         # this file
├── 03-sha1-object-storage-anki.csv   # Anki flashcard deck
├── 03-sha1-object-storage-quiz.md    # standalone quiz
└── src/
    ├── first-project/                # symlink — Builds on Demo 02
    ├── break-fix/                    # Break-Fix (created when run)
    └── try-it/                       # Try-it labs (created when run)
```

```
# .gitignore entries for this demo
src/first-project
src/break-fix/
src/try-it/
```

Create the symlink before starting the walkthrough. Run this from this
demo's folder (the one that holds this README); it expects Demo 02's folder
to sit beside this one:

```bash
mkdir -p src
ln -s ../../02-git-internals-object-model/src/first-project src/first-project
```

> `first-project` is a symlink to Demo 02's repo. Do not delete it.
> The actual repo lives at `02-git-internals-object-model/src/first-project/`.
> All changes made here are reflected in that repo.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 02.*

1. What is the four-field structure of every Git object?
2. A blob does not store the filename. Where is the filename stored,
   and what is the exact format of that entry?
3. You run `git read-tree <hash>` but no files appear in your working
   directory. What step is missing and what command runs it?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** type + space + length (bytes as decimal ASCII) + null byte `\0` + content.
The SHA-1 is computed over the entire string — not just the content.

**2.** In the tree object that points to the blob. The text format you type
into `git mktree` is: `<mode> SP <type> SP <SHA-1> TAB <name>`. The
separator between the hash and the filename is a TAB character — not a space.

**3.** `git read-tree` loads the tree into the staging area only — it does
not touch the working directory. The missing step is:
`git checkout-index -a`
which writes all staged files from `.git/index` to disk.

</details>

---

## Part 1 — zlib Compression

Before reading raw Git objects, you need to understand how they are stored.

### What is zlib?

**A real-life picture first.** Think of a vacuum-seal bag: the clothes
take up less room, and opening the bag gives back exactly what you put
in. zlib does the same for Git's data; the details follow.

zlib is a lossless data compression library that implements the DEFLATE
algorithm (RFC 1950/1951). "Lossless" means the original data can be
reconstructed exactly — no information is lost during compression or
decompression.

Git uses zlib to compress every object before writing it to `.git/objects/`.
This is why you cannot read object files with `cat` — the bytes on disk are
compressed and only make sense after decompression.

### Where zlib and DEFLATE appear across common tools

```
┌───────────────────────┬──────────────────────────────────────────┐
│  TOOL / FORMAT        │  COMPRESSION USED                        │
├───────────────────────┼──────────────────────────────────────────┤
│  Git objects          │  zlib (DEFLATE) — every blob, tree,      │
│                       │  commit, tag in .git/objects/            │
├───────────────────────┼──────────────────────────────────────────┤
│  .zip files           │  DEFLATE — same algorithm, different     │
│                       │  container format                        │
├───────────────────────┼──────────────────────────────────────────┤
│  .gz / tar.gz         │  gzip — DEFLATE with a different header  │
│                       │  tar adds the archive structure;         │
│                       │  gzip compresses the result              │
├───────────────────────┼──────────────────────────────────────────┤
│  HTTP gzip encoding   │  gzip — web servers compress responses   │
│                       │  Content-Encoding: gzip                  │
├───────────────────────┼──────────────────────────────────────────┤
│  PNG images           │  DEFLATE — pixel data is compressed      │
│                       │  before being stored in the file         │
├───────────────────────┼──────────────────────────────────────────┤
│  PDF streams          │  zlib/DEFLATE — content streams inside   │
│                       │  PDFs are often compressed               │
└───────────────────────┴──────────────────────────────────────────┘
```

### Why Git uses zlib for object storage

```
Text source code compresses extremely well under DEFLATE.
A typical 10,000-byte source file compresses to 3,000–4,000 bytes.
Saving 60–70% per object adds up significantly across a large repo.

Decompression is fast — much faster than the disk read itself.
The CPU cost of decompression is negligible compared to I/O savings.

The SHA-1 is computed on the uncompressed header and content, before
compression. So the compression level never changes an object's ID:
"Hello, git\n" gets hash 22f46444... whether core.compression is 0 or
the default; only the size of the file on disk changes.
```

---

## Part 2 — Collision Probability

SHA-1 produces a 160-bit hash. The total number of possible hashes is:

```
2^160 = 1,461,501,637,330,902,918,203,684,832,716,283,019,655,932,542,976

≈ 1.46 × 10^48
```

### Probability of two different objects producing the same hash

Using the birthday problem approximation for collision probability:

```
Probability of collision ≈ n² / (2 × 2^160)

where n = number of objects in your repository

For a large repo with 1,000,000 objects (1 million):
  n² = 10^12
  2 × 2^160 ≈ 2.92 × 10^48

  P ≈ 10^12 / (2.92 × 10^48)
    ≈ 3.4 × 10^-37

That is: 0.000...00034, with 36 zeros after the decimal point before
         the first non-zero digit.
```

### Practical interpretation

The birthday-approximation formula above is only valid while `n` stays
far below `√(2^160) ≈ 1.2 × 10^24` — well past that point the formula
breaks down and can't be used to compute a real probability. So instead
of pushing the formula past where it's valid, here's a comparison that
stays safely inside it:

```
Real repositories sit far below the 10^24 threshold where the
approximation even starts to strain, so the formula is safe to use here.

Plugging in n = 10^9 (one billion objects — a deliberately absurd
upper bound):
  n² = 10^18
  P ≈ 10^18 / (2.92 × 10^48) ≈ 3.4 × 10^-31

Still a decimal point followed by 30 zeros before any non-zero digit,
even for a repository far larger than any team would build.
```

### The SHAttered attack (2017)

Google demonstrated a crafted SHA-1 collision using two specially constructed
PDF files. Important context:

```
What it required:
  • 9.2 × 10^18 SHA-1 computations
  • Significant computational resources
  • Carefully crafted inputs — not random files

What it means for Git:
  • Random file collisions remain astronomically unlikely
  • Crafted collisions require deliberate effort and resources
  • Git 2.13+ detects the specific SHAttered attack pattern and rejects it
  • git init --object-format=sha256 (available since Git 2.29) is the
    long-term migration path, not an urgent fix — see the SHA-256 note
    in Demo 02, Part 1

Practical conclusion:
  SHA-1 remains safe for source code repositories against the specific,
  demonstrated attack. The SHA-256 transition exists for long-term
  security margin, not because SHAttered-style attacks are an active
  threat to a typical repository today.
```

---

## Part 3 — Loose Objects vs Pack Files

Every object Git creates lands initially in `.git/objects/` as an
individual zlib-compressed file — one file per object.
These are called **loose objects**.

```
Current state of first-project (after Demo 02):

.git/objects/
├── 0c/23c97834...    # loose tree — points to both blobs
├── 22/f46444d2...    # loose blob — "Hello, git\n"   (11 bytes content)
└── 9d/85f911b6...    # loose blob — "Second file in git repository\n" (30)

3 loose objects — each stored as a separate zlib-compressed file
```

### The problem with loose objects at scale

```
Scenario: a repository with 10,000 commits, 500 files each
  → 10,000 × 500 = 5,000,000 potential loose object files
  → Many files change slightly between commits
  → Version 1 of app.js (10,000 bytes) and Version 2 (10,001 bytes)
     stored as two completely separate 10,000-byte compressed files
  → Massive storage waste for small changes across many versions
```

### Pack files — the solution

Git solves this with **pack files**: a single binary file that combines
many objects, using **delta compression** between similar objects.

**A real-life picture first.** Loose objects are single sheets of paper,
one per folder. A pack file is a binder holding many sheets — and for
near-duplicate pages it keeps one full page plus a note of what changed.
The box below shows the real structure.

```
┌─────────────────────────────────────────────────────────────────┐
│  PACK FILE STRUCTURE                                            │
│                                                                 │
│  .git/objects/pack/                                             │
│  ├── pack-abc123.pack   ← all the objects packed together       │
│  └── pack-abc123.idx    ← index for fast object lookup          │
│                                                                 │
│  Git chooses the best "base" object and stores others as deltas │
│  Lookup via .idx file reconstructs any version on demand        │
└─────────────────────────────────────────────────────────────────┘
```

What `git gc` does to two near-identical versions of one file (sizes
are illustrative):

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    two loose objects, two full copies                            │
│            .git/objects/ab/…   blob v1   10,000 bytes                    │
│            .git/objects/cd/…   blob v2   10,001 bytes                    │
│            total                         20,001 bytes                    │
│                                                                          │
│  git gc                                                                  │
│                                                                          │
│  AFTER     one pack: v1 in full, v2 as a delta against it                │
│            pack-abc123.pack    blob v1   10,000 bytes (full)             │
│                                blob v2      ~50 bytes (delta)            │
│            total                        ~10,050 bytes                    │
│            (which version becomes the base is Git's choice)              │
└──────────────────────────────────────────────────────────────────────────┘
```

Recent Git versions also write a `.rev` reverse-index file next to each
pack, and a separate "cruft" pack (with a `.mtimes` file) for unreachable
objects — you will see both in the walkthrough.

> **Common question:** Git stores snapshots, not differences — so why do
> pack files contain deltas?
> They are two different layers. The object model stores snapshots: every
> commit points to a complete tree, and every blob holds a complete file
> (Demos 02 and 05). A delta is only a storage trick that `git gc`
> applies inside a pack: a blob may be kept as a small difference against
> a similar blob. From the outside nothing changes: `git cat-file -p`
> still returns the complete file, and the object ID is computed from the
> content before packing (Part 1). Step 12 shows a real delta.

### When does packing happen?

```
Automatic triggers:
  • git clone               → keeps the pack it downloads
  • git push / git fetch    → objects travel as a pack, but are unpacked
                              into loose files when fewer than 100 arrive
                              (transfer.unpackLimit, default 100)
  • git gc --auto           → runs after some commands (for example commit
                              and fetch, and on the receiving side of a
                              push) when the loose object count exceeds
                              gc.auto (default: 6,700 loose objects)

Manual trigger:
  • git gc                  → pack all loose objects immediately
  • git pack-objects        → low-level packing (rarely used directly)

You never need to trigger packing manually for normal work.
git gc runs automatically in the background.
```

The limit is exact: a push of 99 objects arrived as loose files, while pushes of 100 and 101 objects stayed in a pack. This
demo does not run a push (remotes are Demos 17–18), so there is no block
for it here.

---

## Part 4 — Unreachable Objects

Not all objects in `.git/objects/` are reachable from a branch or tag.
An object is **unreachable** when no ref (branch, tag, HEAD) points to
it directly or through a chain of objects. (`git fsck` also counts the
reflog as a reference by default — see `git fsck` in Part 5.)

**A real-life picture first.** An unreachable object is like a book taken
off the library's catalog: nobody can find it by title any more, but it
sits in the back room until the cleaner comes. `git gc` is the cleaner,
and it only discards what has waited long enough.

```
Objects become unreachable when:
  • git add creates a blob, then the entry is removed from the index or
    replaced (while it stays staged, the index still references the blob)
  • A commit is amended        → old commit object orphaned (informal:
                                 now unreachable)
  • A branch is deleted        → its commits may become unreachable
  • A rebase is performed      → old commits orphaned (new ones created)
  • A stash entry is dropped   → nothing references its commit (Demo 09)

Unreachable ≠ immediately deleted:
  Git keeps unreachable objects to allow recovery. Two separate
  settings decide how long, and they cover different objects:

  gc.pruneExpire               default: 2 weeks
    → minimum age before an object that NOTHING references is pruned

  gc.reflogExpireUnreachable   default: 30 days
    → how long the reflog (Git's log of where HEAD and branches have
      pointed; Demo 09) keeps entries for commits no branch reaches —
      while an entry exists its commit is still referenced, so git gc
      keeps it, even under git gc --prune=now

  gc.reflogExpire              default: 90 days
    → the same, for reflog entries of commits a branch still reaches

Until pruned: any unreachable object is directly readable by hash:
  git cat-file -p <hash>

A commit discarded by git reset --hard survives git gc --prune=now (its
reflog entry still references it), while a blob that nothing references
is deleted by the same command. The retention block in the `git gc`
introduction (Part 5) shows both.

Object persistence (not reflog) is what makes this direct recovery
possible. Reachability is covered in Demo 10, and full recovery workflows
in Demo 27.
```

A reflog belongs to one ref: `HEAD`, each branch and `refs/stash` each
have their own. It is local to this repository, and `git gc` expires old
entries from it. Where the files live is Demo 09's subject.

Three words are used precisely in this demo. **Unreachable:** no ref
reaches the object. **Unreferenced:** nothing at all points to it — no
ref, no index entry, no reflog entry, no stash — and only such an object
is pruned, after `gc.pruneExpire`. **Dangling:** what `git fsck` prints
for an unreachable object that no other object points to.

> **Checkpoint:** Parts 1–4 cover the concepts — you can stop here and
> resume at Part 5 without losing anything. Parts 5–6 are hands-on: the
> commands, then the walkthrough.

---

## Part 5 — Command Introductions

Five commands are the subject of this demo. Each block below introduces
one command, and **Try it** units after it let you run it yourself on Git
2.56.1. Every unit builds its own throwaway repository. Most pin the commit
date, so the hashes and pack names are the ones you will get; the retention
unit uses your real clock on purpose, and its output does not depend on it.
Disk sizes depend on your file system, as each lead says. Part 6 uses the
commands in order and assumes Demo 02 was done less than two weeks ago (see
the Clock note after `git gc`).

### Command introduction — `git count-objects`

```
NAME
  git count-objects — count unpacked objects and their disk usage

SYNTAX
  git count-objects              loose object count and size, one line
  git count-objects -v           verbose — adds pack file statistics
  git count-objects -vH          verbose, with human-readable sizes

OPTIONS
  -v   verbose: count, size, in-pack, packs, size-pack, prune-packable,
       garbage, size-garbage — one per line
  -H   human-readable sizes (KiB, MiB, GiB)
  Note: lowercase -h is Git's reserved help flag, not "human-readable".

WHY
  Loose objects and pack files behave very differently. This is the
  quickest way to see which one a repository is using, and whether
  git gc has done its job.

PRECONDITION
  # Requires: a repository.
  # -h (lowercase) prints the usage text instead of counting anything
  #   (exit 0 on Git 2.56.1, 129 on 2.43.0).

SCENARIOS
  Real life: counting how many loose sheets are scattered on the desk,
  and how many are already filed in binders.
  Check the loose object count against the gc threshold (default 6,700).
  Confirm that git gc moved objects into a pack.

WHAT IT DOES
  Counts loose object files and their disk usage. With -v it also reports
  packed objects, pack count and size, loose objects already present in a
  pack (prune-packable), and stray files that are not valid objects
  (garbage). Sizes are disk usage, so each loose file counts at least one
  filesystem block (typically 4 KiB). Read-only.
```

> **Try it 1 — `git count-objects`: three loose objects** · about 3 minutes
>
> The Demo 02 repository is rebuilt for you: two blobs and a tree, loaded into
> the index and onto disk, with no commit yet. Sizes are disk usage, so on a
> filesystem with another block size yours will differ.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`. Pasting it again, even from inside `try-it`, starts over. The
> first line clears any date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> B1=$(printf 'Hello, git\n' | git hash-object --stdin -w)
> B2=$(printf 'Second file in git repository\n' | git hash-object --stdin -w)
> TREE=$(printf '100644 blob %s\tfile1.txt\n100644 blob %s\tfile2.txt\n' \
>   $B1 $B2 | git mktree)
> git read-tree $TREE && git checkout-index -a
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git cat-file --batch-all-objects --batch-check
> # 0c23c97834dc9c609ba1f4110a598859d517f892 tree 74
> # 22f46444d223ec55b7677c6dd212b155fe2a7661 blob 11
> # 9d85f911b64dff32d66d462086e8b13207efa4c5 blob 30
> git ls-files
> # file1.txt
> # file2.txt
> ls
> # file1.txt
> # file2.txt
> ```
>
> **Task 1 — count them**
>
> ```bash
> git count-objects
> # 3 objects, 12 kilobytes
> git count-objects -vH
> # count: 3
> # size: 12.00 KiB
> # in-pack: 0
> # packs: 0
> # size-pack: 0 bytes
> # prune-packable: 0
> # garbage: 0
> # size-garbage: 0 bytes
> ```
>
> *Shows:* 3 objects show as 12 KiB: one 4 KiB block each, even though the
> objects hold only a few dozen bytes (your filesystem's block size may
> differ). That overhead is one reason packing helps.
>
> **Task 2 — `-h` is help, not human-readable**
>
> ```bash
> git count-objects -vh | head -n 1
> # usage: git count-objects [-v] [-H | --human-readable]
> ```
>
> *Shows:* lowercase `-h` prints the usage text instead of counting; uppercase
> `-H` gives human-readable sizes.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `count-objects` only reads: it reports how many loose files exist and how much disk they use. The repository, the index and the working directory were never touched.

---

### Command introduction — `git status`

```
NAME
  git status — show how the working directory, the index and the last
  commit differ

SYNTAX
  git status        the full report, in the default long format

OPTIONS
  none are needed here. Demo 06 adds -s (the short format), -b (a branch
  line) and --porcelain (a stable format for scripts).

WHY
  Every command so far changed one of three places: the objects in the
  last commit, the index (staging area), or the files in the working
  directory. git status answers one question: where do those three
  disagree? Step 9 reads it three times, so you can watch it change.

PRECONDITION
  # Requires: a Git repository. Outside one it fails with "fatal: not a
  #   git repository (or any of the parent directories): .git" and exit
  #   status 128.

SCENARIOS
  Real life: before leaving the office you check which papers are still
  on your desk, which sit in the outbox tray, and which are already
  filed.
  Before staging: what is new or changed?   After staging: what is
  queued for the next commit?   After a commit: is everything saved?

WHAT IT DOES
  Compares three things and prints one section per comparison:
    Changes to be committed      the index against HEAD (staged)
    Changes not staged for       the working directory against the index
      commit                       (Demo 06 shows this one)
    Untracked files              paths in the working directory that the
                                 index does not know
  With no commit yet it prints "No commits yet", and HEAD counts as
  empty, so every staged file is a "new file". When all three agree it
  prints "nothing to commit, working tree clean". It does not stage,
  unstage or commit anything.
```

> **Try it 2 — `git status`: three states of the same folder** · about 4 minutes
>
> The Demo 02 repository, plus ten new files that are not staged yet. `git
> add` and `git commit` are used only to change what `git status` reports;
> they are taught in Demos 04 and 05. `git status -sb` in the baseline is the
> short form of `git status`; Demo 06 explains its codes. Here `"A "` is a new
> file staged for the next commit, `"??"` an untracked file, and the `##` line
> names the branch. `git log --format=%s` prints each commit's subject; `git
> log` is introduced in Demo 05.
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
> B1=$(printf 'Hello, git\n' | git hash-object --stdin -w)
> B2=$(printf 'Second file in git repository\n' | git hash-object --stdin -w)
> TREE=$(printf '100644 blob %s\tfile1.txt\n100644 blob %s\tfile2.txt\n' \
>   $B1 $B2 | git mktree)
> git read-tree $TREE && git checkout-index -a
> for i in $(seq 1 10); do
>   echo "File number $i — content for demonstration" > file_$i.txt
> done
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> # A  file1.txt
> # A  file2.txt
> # ?? file_1.txt
> # ?? file_10.txt
> # ?? file_2.txt
> # ?? file_3.txt
> # ?? file_4.txt
> # ?? file_5.txt
> # ?? file_6.txt
> # ?? file_7.txt
> # ?? file_8.txt
> # ?? file_9.txt
> ```
>
> **Task 1 — untracked and staged**
>
> ```bash
> git status
> # On branch main
> #
> # No commits yet
> #
> # Changes to be committed:
> #   (use "git rm --cached <file>..." to unstage)
> #         new file:   file1.txt
> #         new file:   file2.txt
> #
> # Untracked files:
> #   (use "git add <file>..." to include in what will be committed)
> #         file_1.txt
> #         file_10.txt
> #         file_2.txt
> #         file_3.txt
> #         file_4.txt
> #         file_5.txt
> #         file_6.txt
> #         file_7.txt
> #         file_8.txt
> #         file_9.txt
> ```
>
> *Shows:* two sections, two different comparisons. `Changes to be committed`
> is the index against `HEAD`; with no commit yet `HEAD` is empty, so both
> staged files count as `new file`. `Untracked files` lists what is on disk
> but unknown to the index, sorted by name, so `file_10.txt` comes before
> `file_2.txt`.
>
> **Task 2 — everything staged**
>
> ```bash
> git add .
> git status
> # On branch main
> #
> # No commits yet
> #
> # Changes to be committed:
> #   (use "git rm --cached <file>..." to unstage)
> #         new file:   file1.txt
> #         new file:   file2.txt
> #         new file:   file_1.txt
> #         new file:   file_10.txt
> #         new file:   file_2.txt
> #         new file:   file_3.txt
> #         new file:   file_4.txt
> #         new file:   file_5.txt
> #         new file:   file_6.txt
> #         new file:   file_7.txt
> #         new file:   file_8.txt
> #         new file:   file_9.txt
> ```
>
> *Shows:* the `Untracked files` section is gone, because the index now knows
> all twelve files. Only the index changed; there is still no commit.
>
> **Task 3 — after the first commit**
>
> ```bash
> git commit -q -m "add ten demo files for pack demonstration"
> git status
> # On branch main
> # nothing to commit, working tree clean
> git log --format=%s
> # add ten demo files for pack demonstration
> ```
>
> *Shows:* `HEAD`, the index and the working directory now agree, so there is
> nothing to list. The `No commits yet` line is gone too, and the log shows
> the one commit.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** Each `git status` compared the same three places. The sections appeared and disappeared as the files moved from untracked to staged to committed.

---

### Command introduction — `git gc`

```
NAME
  git gc — run garbage collection on the repository

SYNTAX
  git gc                  pack loose objects, prune expired unreachables
  git gc --prune=now      also remove all unreachable objects immediately
  git gc --aggressive     slower, more thorough delta compression
  git gc --auto           only run if the repo exceeds the gc.auto threshold

OPTIONS
  --prune=now    remove unreachable objects regardless of age — not
                 recoverable, use with caution
  --aggressive   spend more time searching for good delta bases
  --auto         do nothing unless there are more than gc.auto loose
                 objects (default 6,700)

WHY
  Left alone, loose objects pile up as one file per object. git gc
  consolidates them into pack files with delta compression, so a large
  repository stays small and fast.

PRECONDITION
  # Requires: a repository.
  # --prune=now permanently deletes unreachable objects, so anything you
  #   did not commit or reference is gone for good.

SCENARIOS
  Real life: tidying a desk full of loose sheets into labelled binders,
  and throwing away only the scrap that has sat in the bin for weeks.
  After many commits, to compact storage. To watch loose objects turn
  into a pack (this demo). Automatically, when other commands notice the
  loose count has passed gc.auto.

WHAT IT DOES
  On Git 2.56.1 it runs six commands (seen with GIT_TRACE=1):
    1. pack-refs      — packs the ref files
    2. reflog expire  — drops reflog entries older than their limits
    3. worktree prune — forgets records of deleted linked working trees
                        (not used in this demo)
    4. rerere gc      — expires saved conflict resolutions (not used in
                        this demo)
    5. repack         — packs loose objects with delta compression;
                        reachable objects go into one pack, unreachable
                        ones into a separate "cruft" pack
    6. prune          — deletes unreachable loose objects older than
                        gc.pruneExpire
  It does not run git fsck. (Git 2.43.0 runs the same six commands with
  repack and prune third and fourth.)

  Config: gc.auto (default 6700), gc.pruneExpire (default 2 weeks),
          gc.reflogExpireUnreachable (default 30 days).
```

> **Try it 3 — `git gc`: loose objects into packs** · about 5 minutes
>
> The Demo 02 repository plus a commit with ten files: 15 loose objects and no
> packs. The commit is made with a pinned clock, so the pack names below are
> the same on every machine. The Demo 02 tree is younger than two weeks, so
> `git gc` keeps it in a cruft pack. Sizes are disk usage and can differ on
> another filesystem. Task 2 reads `git status -sb` and `git log --format=%s`
> (the short status and the commit subjects), which Try it 2's lead explains.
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
> B1=$(printf 'Hello, git\n' | git hash-object --stdin -w)
> B2=$(printf 'Second file in git repository\n' | git hash-object --stdin -w)
> TREE=$(printf '100644 blob %s\tfile1.txt\n100644 blob %s\tfile2.txt\n' \
>   $B1 $B2 | git mktree)
> git read-tree $TREE && git checkout-index -a
> for i in $(seq 1 10); do
>   echo "File number $i — content for demonstration" > file_$i.txt
> done
> git add .
> at 2024-02-01T09:00:00+0000 git commit -q -m "add ten demo files"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git count-objects -vH
> # count: 15
> # size: 60.00 KiB
> # in-pack: 0
> # packs: 0
> # size-pack: 0 bytes
> # prune-packable: 0
> # garbage: 0
> # size-garbage: 0 bytes
> ```
>
> **Task 1 — pack them**
>
> ```bash
> git gc
> git count-objects -vH
> # count: 0
> # size: 0 bytes
> # in-pack: 15
> # packs: 2
> # size-pack: 3.67 KiB
> # prune-packable: 0
> # garbage: 0
> # size-garbage: 0 bytes
> ls .git/objects/pack/ | sed 's/pack-[0-9a-f]*/pack-HASH/' | sort
> # pack-HASH.idx
> # pack-HASH.idx
> # pack-HASH.mtimes
> # pack-HASH.pack
> # pack-HASH.pack
> # pack-HASH.rev
> # pack-HASH.rev
> ```
>
> *Shows:* `count: 0` and `in-pack: 15`: nothing was deleted, the objects
> moved. `packs: 2` because one object, the tree Demo 02 built with `git
> mktree`, is referenced by no commit. Git put it in the separate cruft pack
> (the one with the `.mtimes` file). Each pack is named after a hash that
> depends on your machine, so the listing replaces it with `HASH` (the `sed`
> part). In a terminal `git gc` also prints progress lines such as
> `Enumerating objects`.
>
> **Task 2 — nothing else changed**
>
> ```bash
> git log --format=%s
> # add ten demo files
> git status -sb
> # ## main
> ls
> # file1.txt
> # file2.txt
> # file_1.txt
> # file_10.txt
> # file_2.txt
> # file_3.txt
> # file_4.txt
> # file_5.txt
> # file_6.txt
> # file_7.txt
> # file_8.txt
> # file_9.txt
> ```
>
> *Shows:* `git gc` only moved objects between storage forms: the history, the
> staged state and the working files are as before.
>
> **Task 3 — packed objects read the same**
>
> ```bash
> git cat-file -p 22f4
> # Hello, git
> git cat-file -t 0c23
> # tree
> ```
>
> *Shows:* objects are read from the pack exactly like loose ones; the
> commands do not care where an object is stored.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 15 loose objects, no packs                        │
│            history: one commit (add ten demo files)                      │
│                                                                          │
│  git gc                                                                  │
│                                                                          │
│  AFTER     repository: 0 loose objects, 15 objects in 2 packs            │
│              main pack    14 reachable objects (commit, trees, blobs)    │
│              cruft pack    1 object: the leftover Demo 02 tree           │
│            history, index and working directory: unchanged               │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `git gc` moved the 15 objects into packs without losing anything: the history, the staged state, the working files and every object are as before. Only where the objects are stored changed.

> **Try it 4 — `git gc` retention: what survives, what is deleted** · about 6 minutes
>
> This one uses your real clock on purpose, so do not pin `GIT_AUTHOR_DATE` or
> `GIT_COMMITTER_DATE` before it. It makes a commit, stores two blobs that
> nothing references, ages one of them by 21 days, and moves `main` back one
> commit, so the discarded commit is referenced only by the reflog. `HEAD@{1}`
> names that commit. `git commit --allow-empty` records a commit with no file
> changes (Demo 05); `git reset -q --hard HEAD~1` moves `main` back one commit
> (Demo 08); `git log --format=%s` prints commit subjects (introduced in Demo
> 05). `<h1>` stands for a hash (yours differs): the same label means the same
> commit.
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
> git commit -q --allow-empty -m first
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all
> # <h1> first
> cat .git/refs/heads/main
> # <h1> <- the full 40-digit hash
> ```
>
> **Task 1 — set it up**
>
> ```bash
> git commit -q --allow-empty -m second
> printf 'fresh orphan\n' | git hash-object -w --stdin
> # 5f26e2316b01dc2606a921dd008b68c620b9d53f
> printf 'old orphan\n' | git hash-object -w --stdin
> # 0d6410e1cb07e2ab2c870fd2169cea1e8c22ecd6
> P=.git/objects/0d/6410e1cb07e2ab2c870fd2169cea1e8c22ecd6
> python3 -c "import os,time; t=time.time()-21*86400; os.utime('$P',(t,t))"
> git reset -q --hard HEAD~1
> git log --format=%s
> # first
> ```
>
> *Shows:* two orphan blobs exist; one has an old timestamp. The commit
> `second` is no longer on `main`: the log shows only `first`.
>
> **Task 2 — a plain `git gc`**
>
> ```bash
> git gc
> git cat-file -t 5f26e2316b01dc2606a921dd008b68c620b9d53f
> # blob
> git cat-file -t 0d6410e1cb07e2ab2c870fd2169cea1e8c22ecd6
> # fatal: git cat-file: could not get object info
> git cat-file -t HEAD@{1}
> # commit
> ```
>
> *Shows:* the fresh blob survives (younger than `gc.pruneExpire`), the blob
> aged 21 days is deleted (older), and the discarded commit survives because
> the reflog still references it.
>
> **Task 3 — `git gc --prune=now`**
>
> ```bash
> git gc --prune=now
> git cat-file -t 5f26e2316b01dc2606a921dd008b68c620b9d53f
> # fatal: git cat-file: could not get object info
> git cat-file -t HEAD@{1}
> # commit
> git log --format=%s
> # first
> ```
>
> *Shows:* `--prune=now` ignores age, so the fresh blob goes too. The commit
> still survives: HEAD's reflog references it. The branch itself never
> changed.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** Age and references decide what `git gc` prunes: an unreferenced object goes after `gc.pruneExpire` (or at once with `--prune=now`), but a commit that a reflog entry still references stays in both cases.

> **Going further:** Demo 24 (GC & Internals Maintenance) takes `git gc`,
> `git prune`, `git gc --auto` and `git verify-pack` further: what each
> deletes, the documented time limits, and why removing a big file in a later
> commit does not shrink a repository.

> **Clock note (Part 6):** in the walkthrough, the cruft pack keeps the
> Demo 02 tree only while that tree is younger than `gc.pruneExpire`
> (2 weeks). If you finished Demo 02 more than two weeks ago, `git gc`
> drops it: you see one pack and `in-pack: 14`, there is no `.mtimes`
> file, and the tree no longer appears in the `git fsck` output. The Try it
> units are not affected: each builds its own fresh tree.

---

### Command introduction — `git fsck`

```
NAME
  git fsck — verify the integrity of the Git object database

SYNTAX
  git fsck                  check all reachable objects
  git fsck --unreachable    list every object not reachable from any ref
  git fsck --lost-found     also write dangling objects to .git/lost-found/

OPTIONS
  --unreachable   print all objects not reachable from any ref
  --lost-found    write dangling objects to .git/lost-found/ — commits to
                  commit/, everything else (blobs, trees) to other/ — so
                  you can recover them without knowing their hash;
                  implies --no-reflogs
  --no-reflogs    do not treat reflog entries as references. By default a
                  commit that only the reflog still points to is NOT
                  reported

WHY
  It is the health check for the object database, and the tool for
  finding objects that nothing points to — such as a blob you staged but
  never committed.

PRECONDITION
  # Requires: a repository.
  # --lost-found writes files into .git/lost-found/, so it changes the
  #   contents of .git/ (never your objects).

SCENARIOS
  Real life: a stocktake in the back room — checking nothing is damaged,
  and listing the items that no shelf label points to.
  Verify nothing was lost after git gc. Find commits from an accidentally
  deleted branch. Diagnose suspected corruption ("missing" objects).

WHAT IT DOES
  Walks the object database from the refs and the reflog, and checks
  every reachable object. Plain git fsck prints "dangling <type> <hash>"
  for objects nothing else references; with --unreachable it prints
  "unreachable <type> <hash>" for every object no ref reaches. Because
  the reflog counts as a reference, a commit discarded by git reset
  --hard is not listed until you add --no-reflogs (or --lost-found,
  which implies it). "missing <type> <hash>" means an object is
  referenced but absent — a corruption indicator. No output means
  everything reachable is intact.
```

> **Try it 5 — `git fsck`: finding an orphaned blob** · about 4 minutes
>
> The Demo 02 repository plus a commit of ten files. The tree left over from
> Demo 02 is unreferenced, and you add an orphaned blob of your own. `git
> status -sb` in the baseline is the short form of `git status`; Try it 2's
> lead explains its codes.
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
> B1=$(printf 'Hello, git\n' | git hash-object --stdin -w)
> B2=$(printf 'Second file in git repository\n' | git hash-object --stdin -w)
> TREE=$(printf '100644 blob %s\tfile1.txt\n100644 blob %s\tfile2.txt\n' \
>   $B1 $B2 | git mktree)
> git read-tree $TREE && git checkout-index -a
> for i in $(seq 1 10); do
>   echo "File number $i — content for demonstration" > file_$i.txt
> done
> git add .
> at 2024-02-01T09:00:00+0000 git commit -q -m "add ten demo files"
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
> **Task 1 — create an orphan, then look for it**
>
> ```bash
> ORPHAN=$(echo "This blob will be orphaned" | git hash-object --stdin -w)
> echo $ORPHAN
> # c82b0cc429e80168339871596178fc65942a0850
> git fsck --unreachable
> # unreachable blob c82b0cc429e80168339871596178fc65942a0850
> # unreachable tree 0c23c97834dc9c609ba1f4110a598859d517f892
> git fsck
> # dangling blob c82b0cc429e80168339871596178fc65942a0850
> # dangling tree 0c23c97834dc9c609ba1f4110a598859d517f892
> git fsck --lost-found
> # dangling blob c82b0cc429e80168339871596178fc65942a0850
> # dangling tree 0c23c97834dc9c609ba1f4110a598859d517f892
> ls .git/lost-found/other
> # 0c23c97834dc9c609ba1f4110a598859d517f892
> # c82b0cc429e80168339871596178fc65942a0850
> git status -sb
> # ## main
> ```
>
> *Shows:* `--lost-found` reports the same objects and also writes each one to
> a file named by its hash, under `.git/lost-found/`. Blobs and trees land in
> `other/`; a dangling commit would land in `commit/`. Your working files and
> history are untouched.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git fsck` lists what nothing references; `--lost-found` additionally writes those objects under `.git/lost-found/`. Your files and history were never touched.

> **Try it 6 — `git fsck` and the reflog: a discarded commit** · about 5 minutes
>
> Three commits are made with a pinned clock, so every hash below is the same
> on every machine. `git reset -q --hard HEAD~1` moves `main` back one commit,
> so the third commit is referenced only by the reflog. `git add`, `git
> commit` and `git reset` are taught in Demos 04, 05 and 08; `git log
> --format=%s` prints commit subjects (`git log` is introduced in Demo 05),
> and `git status -sb` is the short status that Try it 2's lead explains.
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
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## No commits yet on main
> git log --oneline --all
> # (prints nothing: there is no commit yet)
> ls .git/refs/heads
> # (prints nothing: the branch file appears with the first commit)
> ```
>
> **Task 1 — discard the third commit**
>
> ```bash
> for i in 1 2 3; do
>   echo $i > f; git add f
>   at 2024-01-10T10:00:00+0000 git commit -q -m c$i
> done
> git reset -q --hard HEAD~1
> git log --format=%s
> # c2
> # c1
> ```
>
> *Shows:* `main` now points at `c2`.
>
> **Task 2 — look for it**
>
> ```bash
> git fsck --unreachable
> # (prints nothing: the reflog still references the commit)
> git fsck --unreachable --no-reflogs
> # unreachable blob 00750edc07d6415dcc07ae0351e9397b0222b7ba
> # unreachable commit 362bd589fab175af3660c9be7a43e39d773977c6
> # unreachable tree 5b372f88770ab124f5149bc6eae19714b16ee363
> git fsck --lost-found
> # dangling commit 362bd589fab175af3660c9be7a43e39d773977c6
> ls .git/lost-found/commit
> # 362bd589fab175af3660c9be7a43e39d773977c6
> ```
>
> *Shows:* without `--no-reflogs` nothing is listed, even though no branch
> reaches the third commit. With it the commit and the blob and tree that only
> it used appear. `git fsck --lost-found` implies `--no-reflogs`, so it lists
> that commit as `dangling commit` and writes it to `.git/lost-found/commit/`.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git fsck` counts the reflog as a reference, so a discarded commit shows up only with `--no-reflogs` or `--lost-found`.

> **Try it 7 — `git fsck` and a dropped stash** · about 5 minutes
>
> One commit and one unstaged edit, with a pinned clock so the hashes match on
> every machine. It runs no `git gc`: a retention test belongs on the real
> clock. `git stash` is taught in Demo 09. `git status -sb` in the baseline is
> the short status that Try it 2's lead explains.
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
> **Task 1 — commit, edit, stash, drop**
>
> ```bash
> printf 'one\n' > a.txt
> git add a.txt
> at 2024-03-01T09:00:00+0000 git commit -q -m "Add a.txt"
> echo "two" >> a.txt
> at 2024-03-01T09:00:00+0000 git stash push -m "second line"
> # Saved working directory and index state On main: second line
> git stash drop
> # Dropped refs/stash@{0} (5316f6aa55ecb75ee273ba6823ef1f8d0325f46a)
> git stash list
> # (prints nothing: the stash list is empty)
> git status -sb
> # ## main
> ```
>
> *Shows:* the stash list is empty and the working file is back to the
> committed text: the stash is gone from the list, but its commit object is
> still in the database.
>
> **Task 2 — find it and bring it back**
>
> ```bash
> git fsck --lost-found
> # dangling commit 5316f6aa55ecb75ee273ba6823ef1f8d0325f46a
> git stash apply 5316f6a
> # On branch main
> # Changes not staged for commit:
> #   (use "git add <file>..." to update what will be committed)
> #   (use "git restore <file>..." to discard changes in working
> #  directory)
> #         modified:   a.txt
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> cat a.txt
> # one
> # two
> ```
>
> *Shows:* a stash is an ordinary commit, so `git stash apply` accepts its
> hash, and the edit is back in `a.txt`. Only the stash commit is dangling:
> its index commit, tree and blob hang below it. A dropped stash is not
> protected by any reflog; Demo 09 shows the same recovery.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** A dropped stash is just an unreferenced commit: `git fsck --lost-found` finds it and `git stash apply <hash>` brings it back, until `git gc` prunes it.

---

### Command introduction — `git verify-pack`

```
NAME
  git verify-pack — validate a pack file and list its contents

SYNTAX
  git verify-pack -v <pack-index-file>...   verify and list each pack

OPTIONS
  -v   verbose: list every packed object, then summary lines

ARGUMENT
  The .idx file — NOT the .pack file. Pack names contain a hash, so use
  the glob .git/objects/pack/pack-*.idx or list the folder with
  ls .git/objects/pack/ to see the real names.

WHY
  It is the only direct view into a pack: which objects are inside, how
  big they are, and which ones are stored as deltas.

PRECONDITION
  # Requires: an existing pack index. A wrong name fails with
  #   "fatal: Cannot open existing pack file '<path>'".

SCENARIOS
  Real life: opening a binder to list every sheet inside, and which ones
  are only a note of edits against another sheet.
  After git gc, to see what was packed. On a large repository, to find
  the biggest objects. To see delta compression at work.

WHAT IT DOES
  Checks the pack's integrity and prints one line per object:
    <hash> <type> <size> <size-in-pack> <offset>
  An object stored as a delta has two more columns:
    ... <depth> <base-hash>
  (depth 1 = one delta away from a full base object). Summary lines
  follow: "non delta: N objects", "chain length = D: N objects", and
  "<pack>: ok". Read-only.
```

> **Try it 8 — `git verify-pack`: what is inside a pack** · about 5 minutes
>
> The same fifteen objects as the `git gc` unit, packed. The commit is pinned,
> so every object hash, size and offset below is the same on every machine.
> The two packs are named after hashes that depend on your machine, so the
> names below are written `<h1>` and `<h2>`, and the two blocks may come in the
> other order on yours. One pack holds the 14 reachable objects; the other (the
> cruft pack) holds the leftover Demo 02 tree.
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
> B1=$(printf 'Hello, git\n' | git hash-object --stdin -w)
> B2=$(printf 'Second file in git repository\n' | git hash-object --stdin -w)
> TREE=$(printf '100644 blob %s\tfile1.txt\n100644 blob %s\tfile2.txt\n' \
>   $B1 $B2 | git mktree)
> git read-tree $TREE && git checkout-index -a
> for i in $(seq 1 10); do
>   echo "File number $i — content for demonstration" > file_$i.txt
> done
> git add .
> at 2024-02-01T09:00:00+0000 git commit -q -m "add ten demo files"
> git gc -q
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> ls .git/objects/pack/ | sed 's/pack-[0-9a-f]*/pack-HASH/' | sort
> # pack-HASH.idx
> # pack-HASH.idx
> # pack-HASH.mtimes
> # pack-HASH.pack
> # pack-HASH.pack
> # pack-HASH.rev
> # pack-HASH.rev
> ```
>
> **Task 1 — list both packs**
>
> ```bash
> git verify-pack -v .git/objects/pack/pack-*.idx
> # 0c23c97834dc9c609ba1f4110a598859d517f892 tree   74 75 12
> # non delta: 1 object
> # .git/objects/pack/pack-<h1>.pack: ok
> # df392a7beb28378dca04d77829221919dda92975 commit 165 118 12
> # 22f46444d223ec55b7677c6dd212b155fe2a7661 blob   11 20 130
> # 9d85f911b64dff32d66d462086e8b13207efa4c5 blob   30 40 150
> # 9e92b35f29a247b0cfd6041ff3d4a8a79cd1c105 blob   44 54 190
> # fae04774c89355c732ac419de411fd909a01cd2e blob   45 55 244
> # 49eee6a38b5af911d2f3b5d10665425be13c272a blob   44 54 299
> # caac1ea8abe60a778b6e16c8a07b425cde0d9967 blob   44 54 353
> # 3077d8d45b469607c928ecd6177e238c86c49f33 blob   44 54 407
> # c2444b519d6a4dc850384a452826c38d101a18f4 blob   44 54 461
> # dcb05513adff2c7bbb0201f09dbecd4f271f1397 blob   44 54 515
> # 7ef1866ef8b5d24db66b341642f61251defa3b75 blob   44 54 569
> # ce309f12d7894f4a04192e4cb7d6888b78977b6d blob   44 54 623
> # ca24b9a6edb08706a8d2215a7d1883007ace469b blob   44 54 677
> # e4210197ce84c5073f4419bf957dbaf11a4a3590 tree   455 336 731
> # non delta: 14 objects
> # .git/objects/pack/pack-<h2>.pack: ok
> ```
>
> *Shows:* each line is hash, type, size, size-in-pack and offset. Every
> object is stored in full, so no line has a delta depth yet, and each pack
> ends with `<pack>: ok`.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git verify-pack` shows what is inside each pack: five columns per object, no deltas yet, and `ok` for each pack.

> **Try it 9 — a delta: two versions of one file** · about 5 minutes
>
> A 300-line file is committed, one line is edited, and the edit is committed
> too, all with a pinned clock so every hash and offset is the same on every
> machine. `git gc` then packs them. The pack's name is a hash that depends on
> your machine, so it is written `<h1>` below. Long output lines are wrapped.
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
> seq 1 300 | sed 's/^/line /' > big.txt
> git add big.txt
> at 2024-02-02T09:00:00+0000 git commit -q -m "add big file"
> seq 1 300 | sed 's/^/line /' | sed '150s/.*/line 150 changed/' > big.txt
> git add big.txt
> at 2024-02-02T10:00:00+0000 git commit -q -m "edit one line"
> git gc -q
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline
> # 84e0762 edit one line
> # 978e747 add big file
> ```
>
> **Task 1 — look for the delta**
>
> ```bash
> git verify-pack -v .git/objects/pack/pack-*.idx
> # 84e0762d267b759cac720639cf2d6dff32390eb6 commit 208 145 12
> # 978e7472a996b02bc596b3ef312b85429b9df566 commit 159 116 157
> # 5664f73251344ccdf271480f9406c2916a95ddce blob   2600 616 273
> # 443c34646ac279c8ff368d1534fb642a7fc286b2 tree   35 46 889
> # 3daceb8b3b6d6c8a927f178415b93c98254bd277 tree   35 46 935
> # 30a8d2c2a21f0654d4a91f98a91989426b4f3343 blob   12 23 981 1
> #  5664f73251344ccdf271480f9406c2916a95ddce
> # non delta: 5 objects
> # chain length = 1: 1 object
> # .git/objects/pack/pack-<h1>.pack: ok
> git cat-file -s HEAD~1:big.txt
> # 2592
> git cat-file -s HEAD:big.txt
> # 2600
> ```
>
> *Shows:* each delta line has seven columns, and the size column of a delta
> is the size of the delta itself, not of the object it rebuilds. Git kept the
> newer 2,600-byte version in full and stored the older one as a delta against
> it, one step deep (depth 1). Which version becomes the base is Git's choice.
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** The two extra columns (depth and base hash) appear only on the object stored as a diff. The object IDs, and the complete files that `git cat-file` returns, are unchanged.

---

## Part 6 — Walkthrough: Verify Everything by Hand

All steps run inside `src/first-project/`, the repository you built in
Demo 02. After each step, the **Expected** line says what you should see.

### Step 1 — Confirm the objects from Demo 02

Open a terminal in this demo's folder (the one that holds this README).
Every path below is relative to it. First check that you are in the right
place and that the symlink from the Directory Structure section exists:

```bash
ls README.md
ls src/first-project
```

**Expected:** `README.md`, then `file1.txt` and `file2.txt` (the files Demo
02's walkthrough wrote into its working directory). If the second command
says "No such file or directory", create the symlink from the Directory
Structure section first.

```bash
cd src/first-project && git count-objects
git cat-file --batch-all-objects --batch-check
```

**Expected:** `3 objects, 12 kilobytes` (each loose file takes at least
one filesystem block, typically 4 KiB), then three lines: a tree of `74`
bytes (`0c23c97…`), the blob `22f46444…` of `11` bytes (`Hello, git\n`), and
the blob `9d85f911…` of `30` bytes (`Second file in git repository\n`). From
here on you are inside `first-project`.

### Step 2 — Reproduce the first blob hash

```bash
printf "Hello, git\n" | wc -c
printf "blob 11\0Hello, git\n" | shasum
```

**Expected:** `11` (10 characters plus the newline), then
`22f46444d223ec55b7677c6dd212b155fe2a7661  -` — the hash Git stored,
rebuilt from scratch.

```
shasum sees:  b l o b   1 1 \0 H e l l o ,   g i t \n
git sees:     b l o b   1 1 \0 H e l l o ,   g i t \n
Identical input → identical SHA-1 output
```

### Step 3 — Reproduce the second blob hash

```bash
printf "Second file in git repository\n" | wc -c
printf "blob 30\0Second file in git repository\n" | shasum
```

**Expected:** `30`, then `9d85f911b64dff32d66d462086e8b13207efa4c5  -`.
Both blob hashes match Step 1.

### Step 4 — Look at the tree

```bash
git cat-file --batch-all-objects --batch-check
git cat-file -p <tree-hash>
```

Replace `<tree-hash>` with the hash on the line that says `tree`.

**Expected:** two entries, `file1.txt` and `file2.txt`, each with mode
`100644`, type `blob`, and the blob hash from Step 1.

> **Why tree hashes cannot be reproduced as easily:** inside a tree
> object, each SHA-1 hash is stored as 20 raw binary bytes — not as the
> 40-character hex string you see in `git cat-file -p` output (Demo 02,
> Part 3 shows both formats). To reproduce a tree hash you would need to
> pack each hex hash back to binary. This is a good illustration of why Git
> uses binary storage internally even though it displays hex to humans.

### Step 5 — Try to read a raw object with cat

```bash
cat .git/objects/22/f46444d223ec55b7677c6dd212b155fe2a7661
```

**Expected:** unreadable binary output. The file is zlib-compressed; its
first two bytes are `78 01`, the zlib header.

### Step 6 — Decompress it with Python

```bash
python3 -c "
import zlib
path = '.git/objects/22/f46444d223ec55b7677c6dd212b155fe2a7661'
with open(path, 'rb') as f:
    print(repr(zlib.decompress(f.read())))
"
```

**Expected:** `b'blob 11\x00Hello, git\n'`. `\x00` is the null byte `\0`
between the header and the content — the four-field structure from Demo 02,
now visible byte for byte. The `'rb'` (read binary) flag is required.

### Step 7 — Parse the structure with a script

This step passes a small Python script to `python3` on standard input, so
no file is saved anywhere. Paste the whole block:

```bash
python3 - .git/objects/22/f46444d223ec55b7677c6dd212b155fe2a7661 <<'EOF'
import sys
import zlib

path = sys.argv[1]

with open(path, 'rb') as f:           # 'rb' = read binary — required
    raw = zlib.decompress(f.read())

null_pos = raw.index(b'\x00')          # header ends at the first null byte
header = raw[:null_pos].decode('ascii')
content = raw[null_pos + 1:]
obj_type, length = header.split(' ')

print('Type:    ', obj_type)
print('Length:  ', length, 'bytes')
print('Header:  ', repr(raw[:null_pos + 1]))
print('Content: ', repr(content))
EOF
```

**Expected:** four lines — `Type: blob`, `Length: 11 bytes`,
`Header: b'blob 11\x00'`, and `Content: b'Hello, git\n'`. To read another
object, change the path on the first line.

### Step 8 — Check the storage statistics

```bash
git count-objects -vH
```

**Expected:** `count: 3`, `size: 12.00 KiB`, `in-pack: 0`, `packs: 0`.

### Step 9 — Add files and commit

```bash
for i in $(seq 1 10); do
  echo "File number $i — content for demonstration" > file_$i.txt
done
git status
git add .
git status
git config user.name "demoit"
git config user.email "demoit@lab.local"
git commit -m "add ten demo files for pack demonstration"
git status
git count-objects -vH
```

> **Black-box commands:** `git add` stages files and `git commit` records
> them as a commit. They are used here only to create more objects, all
> reachable from a commit; both are taught in Demos 04 and 05. The two
> `git config` lines (Demo 01) set the lab identity for this repository, so
> the commit's size, and the pack offsets after it, match the listings.

**Expected:** the first `git status` shows `new file:   file1.txt` and
`new file:   file2.txt` under `Changes to be committed` and the ten
`file_N.txt` files under `Untracked files`. The second shows all twelve
files under `Changes to be committed` and no `Untracked files` section.
The third prints `nothing to commit, working tree clean`. Then
`count: 15` and `size: 60.00 KiB` — the 3 old objects plus 12 new ones
(10 blobs, a new tree, and the commit), all loose.

### Step 10 — Run garbage collection

```bash
git gc
git count-objects -vH
ls .git/objects/pack/
```

**Expected:** `count: 0`, `in-pack: 15`, and `packs: 2`. The folder holds
two `.idx`/`.pack` pairs, a `.rev` file for each, and one `.mtimes` file.
The second pack is the "cruft" pack: it holds the tree from Demo 02's
`git mktree`, which no commit references. (This assumes Demo 02 is less
than two weeks old; see the Clock note in Part 5.)

### Step 11 — Inspect the packs

```bash
git verify-pack -v .git/objects/pack/pack-*.idx
```

**Expected:** one block of lines per pack. The main pack lists 14 objects
(`non delta: 14 objects`); the cruft pack lists the one leftover tree. Each
block ends with `<pack>: ok`. Every line has five columns: hash, type,
size, size-in-pack, offset — no object is a delta yet.

### Step 12 — See a delta

```bash
seq 1 300 | sed 's/^/line /' > big.txt
git add big.txt
git commit -m "add big file"

seq 1 300 | sed 's/^/line /' | sed '150s/.*/line 150 changed/' > big.txt
git add big.txt
git commit -m "edit one line"

git gc
git verify-pack -v .git/objects/pack/pack-*.idx
```

**Expected:** at least one line now has seven columns — the last two are
the delta depth (`1`) and the hash of the base object — and a summary
line reads `chain length = 1: N objects`. The changed 300-line file is
stored as a full object plus a tiny delta instead of two full copies.

### Step 13 — Create an orphaned object and find it

```bash
ORPHAN=$(echo "This blob will be orphaned" | git hash-object --stdin -w)
echo "Orphaned blob hash: $ORPHAN"
git cat-file -t $ORPHAN
git fsck --unreachable
git cat-file -p $ORPHAN
git fsck --lost-found
ls .git/lost-found/other
```

**Expected:** the hash `c82b0cc429e80168339871596178fc65942a0850`, then
`blob`. `git fsck --unreachable` lists the orphaned blob — and also the
leftover Demo 02 tree, if it has not been pruned. `cat-file -p` prints
`This blob will be orphaned`. After `--lost-found`, the folder
`.git/lost-found/other` holds one file per dangling object, named by hash.

The orphan stays readable by hash until `git gc` prunes it, which happens
only after `gc.pruneExpire` (default 2 weeks). `git gc --prune=now` would
remove it immediately.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# WORKING DIRECTORY, INDEX AND LAST COMMIT
# ─────────────────────────────────────────────────────
# staged, not staged, untracked
git status

# ─────────────────────────────────────────────────────
# STORAGE INSPECTION
# ─────────────────────────────────────────────────────
# loose + pack statistics; all loose object files; pack files
git count-objects -vH
find .git/objects -type f
ls -lh .git/objects/pack/

# ─────────────────────────────────────────────────────
# PACK FILE INSPECTION
# ─────────────────────────────────────────────────────
# packed objects, deltas
git verify-pack -v .git/objects/pack/pack-*.idx

# ─────────────────────────────────────────────────────
# OBJECT INTEGRITY AND REACHABILITY
# ─────────────────────────────────────────────────────
# check reachable objects; list unreachable ones; also list commits only
#   the reflog keeps; write dangling objects to lost-found/
git fsck
git fsck --unreachable
git fsck --unreachable --no-reflogs
git fsck --lost-found

# ─────────────────────────────────────────────────────
# GARBAGE COLLECTION
# ─────────────────────────────────────────────────────
# pack loose objects and prune expired unreachables; then also remove
#   unreachables immediately (CAUTION: not recoverable)
git gc
git gc --prune=now
```

---

## What You Learned

- ✅ Reproduced the exact SHA-1 hash of two real blobs from scratch with
  only `printf` and `shasum` — proving the `type SP length NUL` header is
  part of what Git hashes
- ✅ Decompressed a raw object file with Python's `zlib` and read the
  four-field structure byte for byte, learning why binary mode is mandatory
- ✅ Worked through SHA-1 collision probability and the SHAttered attack,
  and saw why random collisions are not a practical concern for Git
- ✅ Read `git status` three times in a row, and saw each section appear
  and disappear as files went from untracked to staged to committed
- ✅ Watched 15 loose objects become a pack with `git gc`, read the result
  with `git count-objects` and `git verify-pack`, and saw a real delta
- ✅ Created an orphaned object, found it with `git fsck`, recovered it by
  hash, and learned when `git gc` will finally prune it
- ✅ Ran the retention test: a fresh unreferenced blob survives a plain
  `git gc` and not `--prune=now`, a 21-day-old one does not survive either,
  and a commit that the reflog references survives both
- ✅ Listed a dropped stash as a dangling commit with
  `git fsck --lost-found` and restored it with `git stash apply <hash>`,
  and saw that `--lost-found` (which implies `--no-reflogs`) also lists a
  commit that only the reflog references

---

## Key Takeaways

1. **SHA-1 hash reproduction is independently verifiable — no trust required.** `printf "blob N\0content\n" | shasum` produces the identical hash Git produces. The four-field header is not implementation detail — it is the specification, and you can prove it from scratch with only shell utilities.

2. **Git objects are zlib-compressed binary on disk — `cat` produces garbage.** Use `git cat-file -p <hash>` to read any object, or Python's `zlib.decompress()` with `open(path, 'rb')` — binary mode is mandatory; text mode fails before zlib is even involved, at the file-decoding step. Decompressed content is always: type SP length NUL content, confirming the structure from Demo 02.

3. **SHA-1 collisions are not a practical concern for Git, but "theoretical" overstates it.** 2^160 possible values means random collisions are astronomically unlikely at any real repository scale. The 2017 SHAttered attack was a real, demonstrated *crafted* collision requiring ~9.2×10^18 computations — Git 2.13+ detects that specific attack pattern. `git init --object-format=sha256` (available since Git 2.29) is the long-term migration path, not an emergency fix.

4. **New objects start loose; `git gc` packs them with delta compression.** Loose objects are one file per object. `git verify-pack -v <idx-file>` lists every packed object — hash, type, size, size in pack, offset — and objects stored as deltas show two extra columns: the chain depth and the base object's hash. Git also writes a separate "cruft" pack for unreachable objects, so `git count-objects -vH` can report `packs: 2` after a gc.

5. **Unreachable objects are kept until nothing references them and they are old enough.** `gc.pruneExpire` (default: 2 weeks) is the minimum age before an object that *nothing* references is pruned. `gc.reflogExpireUnreachable` (default: 30 days) and `gc.reflogExpire` (default: 90 days) are separate settings for reflog entries: while a reflog entry still points at a commit, that commit is referenced and `git gc` keeps it — even with `--prune=now` (shown in the retention test in the `git gc` introduction). A dropped stash is the opposite case: its reflog entry goes with it, so nothing references it, and a plain `git gc` keeps it for two weeks while `--prune=now` deletes it (Demo 09). Try it 7 in the `git fsck` introduction shows a dropped stash listed as `dangling commit` and restored with `git stash apply <hash>`. Until pruned, an orphaned object is recoverable with `git cat-file -p <hash>` or found via `git fsck --unreachable`; commits that only the reflog keeps need `--no-reflogs` (or `--lost-found`, which implies it). Reachability is covered in depth in Demo 10. Full recovery workflows are covered in Demo 27.

6. **`git status` is a three-way comparison, and each section is one comparison.** `Changes to be committed` is the index against `HEAD`; `Changes not staged for commit` is the working directory against the index; `Untracked files` are paths in the working directory that the index does not know. With no commit yet `HEAD` is empty, so every staged file shows as `new file`; when all three agree Git prints `nothing to commit, working tree clean`. Shown in Try it 2 (Part 5): untracked and staged, then staged only, then clean. Demo 06 adds the middle section.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `printf "blob N\0content\n" \| shasum` | Reproduce a Git blob hash manually |
| `python3 -c "import zlib..."` | Decompress a raw Git object file |
| `python3 - <path> <<'EOF' … EOF` | Parse a raw object's header and content with a script passed on standard input (Step 7) |
| `git cat-file --batch-all-objects --batch-check` | List every object with type and size |
| `git cat-file -p <hash>` | Print an object's contents |
| `git cat-file -t <hash>` | Print an object's type |
| `git cat-file -s <hash>` | Print an object's size in bytes |
| `echo "text" \| git hash-object --stdin -w` | Write a blob from stdin (Demo 02) |
| `git mktree` | Build a tree object from entries on stdin (Demo 02; used in the Setup blocks) |
| `git read-tree <hash>` | Load a tree into the index (Demo 02; used in the Setup blocks) |
| `git checkout-index -a` | Write every staged file to disk (Demo 02; used in the Setup blocks) |
| `git count-objects` | Count loose objects and their size |
| `git count-objects -v` | Show loose object and pack file statistics |
| `git count-objects -vH` | Same, with human-readable sizes |
| `git status` | Show what is staged, not staged and untracked (taught here; Demo 06 adds `-s`) |
| `git status -sb` | Short form with a branch line (black box here; Demo 06) |
| `git init -b main` | Initialize a repository whose first branch is `main` (Break-Fix setup; taught in Demo 02) |
| `git init -q <directory>` | Initialize a repository quietly (taught in Demo 02) |
| `git config user.name "Name"` | Set the author name for one repository (Demo 01) |
| `git add .` | Stage all changes (black box — Demo 04) |
| `git add <file>` | Stage one file (black box — Demo 04) |
| `git commit -m "message"` | Record staged changes (black box — Demo 05) |
| `git commit --allow-empty -m "message"` | Record a commit with no file changes (black box — Demo 05) |
| `git log --format=%s` | Print each commit's subject (black box here; introduced in Demo 05) |
| `git log --oneline --all` | One line per commit on every branch (black box here; Demo 05, Demo 07) |
| `git reset -q --hard HEAD~1` | Move the branch back one commit, quietly (black box — Demo 08) |
| `git stash push -m "message"` | Shelve uncommitted edits as a commit (black box — Demo 09) |
| `git stash drop` | Remove the newest stash and print its hash (black box — Demo 09) |
| `git stash list` | List the stashes (black box — Demo 09) |
| `git stash apply <hash>` | Put a stash back by commit hash, even after a drop (black box — Demo 09) |
| `git gc` | Pack loose objects and prune expired unreachable objects |
| `git gc --prune=now` | Also remove unreachable objects immediately |
| `git gc --aggressive` | Slower, more thorough delta compression |
| `git gc --auto` | Run only if loose objects exceed `gc.auto` |
| `ls .git/objects/pack/` | List pack files |
| `git verify-pack -v .git/objects/pack/pack-*.idx` | List every packed object; deltas show depth and base |
| `git fsck` | Check all reachable objects; list dangling ones |
| `git fsck --unreachable` | List objects not reachable from any ref or reflog entry |
| `git fsck --unreachable --no-reflogs` | Also list commits that only the reflog keeps |
| `git fsck --lost-found` | Write dangling objects to .git/lost-found/ (implies `--no-reflogs`) |
| `ls .git/lost-found/commit` | List the dangling commits that `--lost-found` wrote out |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `printf "blob N\0..."` hash does not match | Wrong byte count N | Verify: `printf "content\n" \| wc -c` — count includes the newline |
| `python3` zlib error, or a `UnicodeDecodeError` before zlib runs at all | File opened in text mode | Open with `'rb'` (read binary) — required for compressed data; text mode fails at the read/decode step, before `zlib.decompress()` is even called |
| `python3` zlib error: `invalid header` (with `'rb'` already set) | The path is not a loose object file | Check the path with `ls .git/objects/<first 2 hash characters>/` |
| `git count-objects -h` or `-vh` prints usage text instead of running | `-h` is reserved for help across Git — it is not the human-readable flag | Use uppercase `-H` for human-readable sizes: `git count-objects -vH` |
| `git gc` shows nothing to pack | No loose objects to pack | Nothing to fix; `git gc` always runs when called explicitly, regardless of the `gc.auto` threshold |
| `git verify-pack` — `fatal: Cannot open existing pack file` | The argument is a guessed filename, not a real `.idx` | Pack names contain a hash: use `.git/objects/pack/pack-*.idx` or list them with `ls .git/objects/pack/` |
| `git fsck --unreachable` shows nothing | All objects reachable or gc already pruned | Expected in a clean committed repo |
| `git fsck --unreachable` shows nothing although you just discarded a commit | The reflog still references the commit, and `git fsck` counts reflog entries as references by default | Add `--no-reflogs` (or use `--lost-found`, which implies it) |
| `git fsck` prints `dangling commit <hash>` | A commit that nothing references: a dropped stash, or a discarded commit that no reflog entry protects any more | Look at it with `git cat-file -p <hash>`. A dropped stash comes back with `git stash apply <hash>` (Demo 09); act before `git gc` prunes it. Recovery in general is Demo 27 |
| `git status` prints `fatal: not a git repository (or any of the parent directories): .git` | You are not inside a repository (exit status 128) | `cd` into the repository, for example `src/first-project/` |
| The retention test's last `git cat-file -t HEAD@{1}` prints `fatal:` instead of `commit` | `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` are still pinned to a past date from another demo, so the reflog entries look old and `git gc` expired them | `unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE`, then rerun the block |
| `git count-objects -vH` shows `packs: 2` after `git gc` | Git wrote a separate cruft pack for unreachable objects | Not an error — run `git verify-pack -v` on each pack to see what it holds |
| `git count-objects -vH` shows `packs: 1` and `in-pack: 14` after Step 10 | Demo 02 is more than two weeks old, so `git gc` pruned its unreferenced tree instead of keeping it in a cruft pack | Not an error — the Demo 02 tree is also missing from the `git fsck` output in Step 13 |
| `cd src/first-project` fails with "No such file or directory" | The symlink was not created, or you are not in this demo's folder | Run `ls README.md`; if it prints nothing `cd` to this demo's folder, then create the symlink from the Directory Structure section |

---

## Break-Fix Scenario

### Setup

Run this from this demo's folder (the one that holds this README):

```bash
mkdir -p src/break-fix && cd src/break-fix && git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "alpha content" > alpha.txt
echo "beta content"  > beta.txt
git add .
git commit -m "initial commit"
echo "updated alpha" > alpha.txt
git add alpha.txt
git commit -m "update alpha"
```

Run each command manually, in order, and fix each one before moving on:
Command 3 runs `git gc`, which packs the loose object that Command 1
reads. Diagnose from the actual output alone — one of the three below
doesn't fail the way you might expect.

```bash
# Command 1 — decompress a git object using Python
# (95a1fe8… is the loose blob for "alpha content", created by the setup)
python3 -c "
import zlib
with open('.git/objects/95/a1fe834d4523c228c9deefcb9cf7f6395216aa', 'r') as f:
    print(zlib.decompress(f.read()))
"

# Command 2 — inspect storage verbosely with human-readable sizes
git count-objects -vh

# Command 3 — inspect the pack index after running gc
git gc
git verify-pack -v .git/objects/pack/pack.idx
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — file opened in text mode `'r'` instead of binary `'rb'`**

The failure happens *before* zlib is even involved: `open(path, 'r')`
tries to decode the raw compressed bytes as UTF-8 text while reading the
file, and compressed binary data is not valid UTF-8. The actual error is:
```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xca in position 3:
  invalid continuation byte   (wrapped)
```
(The byte value and position can differ if your zlib build compresses
slightly differently.) `zlib.decompress()` never gets called — the file
read itself fails first.

Fix: `open('.git/objects/95/a1fe834d4523c228c9deefcb9cf7f6395216aa', 'rb')`
— the `b` flag is mandatory for binary files.

---

**Error 2 — `-h` is not a broken flag, it's the reserved help flag**

`git count-objects -vh` does **not** report a bad option. `-h` is
reserved for help across virtually every Git subcommand, regardless of
what other flags mean in that command. It prints the usage text
without counting anything (exit status 0 on Git 2.56.1, 129 on 2.43.0):
```
usage: git count-objects [-v] [-H | --human-readable]

    -v, --[no-]verbose    be verbose
    -H, --[no-]human-readable
                          print sizes in human readable format
```
The real lesson here isn't an error message to read — it's that the
command did *not* do what you meant (show verbose human-readable
stats) and printed unrelated help text instead. That's arguably a
sharper trap than an outright error would be.

Fix: `git count-objects -vH` (uppercase H).

---

**Error 3 — wrong pack index filename**

After `git gc` the pack index file has a content-derived hash name like
`pack-<40-char-hash>.idx` — not `pack.idx`. There is no file named
`pack.idx`. The actual error:
```
fatal: Cannot open existing pack file '.git/objects/pack/pack.idx'
.git/objects/pack/pack.pack: bad
```

Fix: use the glob, or list the folder first to see the real name:
```bash
ls .git/objects/pack/
git verify-pack -v .git/objects/pack/pack-*.idx
```

</details>

### Clean up

When you have finished, remove the folder. It holds only the throwaway
repository:

```bash
cd ../.. && rm -rf src/break-fix
```

---

## Interview Prep

**Q1. A junior engineer asks why `cat .git/objects/22/f464...` shows garbage. How do you explain it and what is the right way to read it?**
Git compresses every object with zlib (DEFLATE) before writing it to `.git/objects/`. `cat` reads the raw compressed bytes, which are binary and not human-readable. The right way to read any object is `git cat-file -p <hash>` — this decompresses and pretty-prints the content. For low-level investigation, `python3 -c "import zlib; print(zlib.decompress(open(path,'rb').read()))"` shows the raw decompressed bytes including the header. The `'rb'` (read binary) flag is mandatory — opening in text mode fails immediately on the read/decode step, before zlib is ever reached.

**Q2. After a `git rebase`, a colleague panics because the original commits "disappeared." What actually happened, and how long do you have to recover them?**
Rebase creates new commit objects with new hashes and moves the branch pointer to them. The original commits are no longer reachable from any branch or tag, but they remain in `.git/objects/`, and the reflog still records the pre-rebase HEAD position — so they stay referenced, and `git gc` keeps them, until those reflog entries expire (`gc.reflogExpireUnreachable`, default 30 days). The retention test in this demo shows the same effect: a commit discarded by `git reset --hard` survived `git gc --prune=now`. `gc.pruneExpire` (default: 2 weeks) governs objects that nothing references. Recover by hash with `git cat-file -p <hash>`, finding the hash with `git reflog` (taught in Demo 09). Plain `git fsck --unreachable` will not list such commits, because it counts reflog entries as references; add `--no-reflogs` to see them. Full recovery workflows are covered in Demo 27.

**Q3. You run `git gc` on a repo and `git count-objects -vH` shows `count: 0, in-pack: 312`. A colleague says this means 312 objects were deleted. What is the correct interpretation?**
No objects were deleted. `count: 0` means there are no loose object files remaining. `in-pack: 312` means all 312 objects were moved into pack files with delta compression applied. The objects are still fully present and intact — `git cat-file -p <any-hash>` still works. `git gc` only removes loose objects that are already represented in pack files, and unreachable loose objects that have exceeded the `gc.pruneExpire` window. Everything reachable from a branch or tag is preserved.

**Q4. What is delta compression in a Git pack file, and how do you see it?**
Delta compression stores one full "base" object and represents similar objects as diffs (deltas) against it instead of full copies. A source file that changes by one line across 100 commits stores one full copy and 99 small diffs rather than 100 full copies. `git verify-pack -v <path-to-.idx>` lists each packed object; objects stored as deltas show two extra columns — the delta depth (a chain of N deltas to apply to reconstruct the content) and the hash of the base object — and the summary lines report `non delta` and `chain length` counts. Git chooses base objects automatically during packing — you never configure this manually.

---

## What's Next

**Next: Demo 04 — Trees, Staging Area & Working Directory.**
Demo 02 built a flat tree by hand; real projects have nested directories.
Demo 04 builds nested trees — trees pointing to trees — and shows
structural sharing: only changed objects get new hashes. You then use
`git read-tree` and `git write-tree` to move content between the index
and tree objects, and switch to the staging area as you will use it every
day, with `git add`, `git diff`, and `git rm --cached`.

Following that: **Demo 05 — Commits & The Three-Area Model**, which
wraps a tree in a real commit and completes the object model before the
daily workflow begins in Demo 06.

---

## References

| Topic | Resource |
|---|---|
| Git pack format | https://git-scm.com/docs/pack-format |
| git-gc documentation | https://git-scm.com/docs/git-gc |
| git-count-objects | https://git-scm.com/docs/git-count-objects |
| git-verify-pack | https://git-scm.com/docs/git-verify-pack |
| git-fsck | https://git-scm.com/docs/git-fsck |
| SHAttered attack | https://shattered.io |
| SHA-256 transition | https://git-scm.com/docs/hash-function-transition |
| Pro Git — packfiles | https://git-scm.com/book/en/v2/Git-Internals-Packfiles |
| zlib / RFC 1950 | https://datatracker.ietf.org/doc/html/rfc1950 |

---

## Appendix — Anki Cards

**03-sha1-object-storage-anki.csv:**

```
#deck:git-mastery-labs::Section 1 - Git Foundations & Internals::03-sha1-object-storage
#separator:Comma
#columns:Front,Back,Tags
"You want to reproduce the SHA-1 hash Git produces for a file containing 'Hello, git\n' (11 bytes). What exact command?","printf 'blob 11\0Hello, git\n' | shasum — Git prepends the header (type SP length NUL) before hashing. shasum on raw content alone gives a different result.","demo03 sha1 internals"
"You run cat on a file in .git/objects/ and get binary garbage. Why, and how do you read it correctly?","Git stores all objects as zlib-compressed binary (DEFLATE algorithm). cat cannot decompress it. Use git cat-file -p <hash> to read any object, or Python's zlib.decompress() to see raw bytes. Always open the file in binary mode ('rb') — text mode fails at the read/decode step before zlib is even reached.","demo03 storage compression zlib"
"What is a loose object in Git?","An individual zlib-compressed object file stored at .git/objects/<first2>/<remaining38>. Every new object starts as a loose file. Packed into pack files by git gc, and when git clone downloads a repository (a push or fetch that brings fewer than 100 objects stays loose by default).","demo03 storage loose-objects"
"What is a pack file and what two files make up a pack?","A pack file combines many objects into one using delta compression — solving the storage problem of thousands of loose files. Two files: pack-<hash>.pack (the objects) and pack-<hash>.idx (the index for fast lookup).","demo03 storage pack-files"
"What is delta compression in a Git pack file?","One full 'base' object is stored. Similar objects are stored as deltas (diffs against the base). git verify-pack -v shows a deltified object with two extra columns — chain depth and base object hash; a line without them is stored in full. Significantly reduces storage for incremental file changes.","demo03 storage delta compression"
"What does git count-objects -vH show?","Verbose human-readable storage statistics: count (loose objects), size (loose size), in-pack (objects in pack files), packs (pack file count), size-pack (total pack size), prune-packable (loose objects already packed).","demo03 commands count-objects"
"What triggers automatic garbage collection in Git?","git gc --auto runs after some commands (for example git commit and git fetch, and on the receiving side of a git push) when the loose object count exceeds gc.auto (default: ~6,700). Run it manually with git gc. git clone does not trigger it.","demo03 gc storage"
"An unreachable object exists in .git/objects/. What determines when git gc removes it?","Two separate settings. gc.pruneExpire (default: 2 weeks) — minimum age before an object that nothing references is pruned. gc.reflogExpireUnreachable (default: 30 days) — how long reflog entries for unreachable commits are kept; while a reflog entry points at a commit, that commit is still referenced and gc keeps it, even with --prune=now. An object nothing references is recoverable via git cat-file -p <hash> until it is pruned.","demo03 gc unreachable config"
"What command lists all objects in a pack file with their type, size, and offset?","git verify-pack -v <path-to-.idx-file> — the argument is the .idx file, NOT the .pack file (use .git/objects/pack/pack-*.idx). Each line shows hash, type, size, size-in-pack, and offset; a deltified object adds depth and base hash. A non delta / chain length summary and '<pack>: ok' follow.","demo03 commands verify-pack"
"What does git fsck --unreachable do?","Lists all objects in the database not reachable from any branch, tag, or ref — printed as 'unreachable blob/commit/tree <hash>' (plain git fsck prints 'dangling <type> <hash>' for the ones nothing else references). These are candidates for eventual removal by git gc. Can also be used to find orphaned blobs from git hash-object -w that were never committed.","demo03 commands fsck"
"You open a Git object file with Python but get an error before zlib ever runs. What is the most likely cause?","The file was opened in text mode ('r') instead of binary mode ('rb'). Python tries to decode the raw compressed bytes as UTF-8 while reading the file and fails with a UnicodeDecodeError — zlib.decompress() is never even reached. Always use open(path, 'rb') for Git object files.","demo03 storage zlib python"
"Why does zlib compression work particularly well for Git's use case?","Source code is text — highly repetitive, so it compresses roughly 60-70% under DEFLATE (about 3,000-4,000 bytes for a 10,000-byte source file). Decompression is fast (CPU cost negligible vs I/O). The compression level never changes an object's ID: the SHA-1 is computed on the uncompressed header and content, before compression (the same hash with core.compression 0 and the default; only the size on disk changes).","demo03 storage compression rationale"
"SHAttered (2017) produced a real SHA-1 collision. Does that make random hash collisions a practical risk for a Git repository?","No. SHAttered was a crafted attack needing about 9.2 x 10^18 SHA-1 computations, and Git 2.13+ detects that specific pattern. Random collisions are astronomically unlikely — about 3.4 x 10^-37 even for a repository with a million objects. SHA-256 (git init --object-format=sha256) is the long-term migration path.","demo03 sha1 collision shattered"
"You run git count-objects -vh (lowercase h) and get usage text instead of statistics. Why, and what is the fix?","-h is the reserved help flag across Git, so the command prints its usage without counting anything. Use uppercase -H for human-readable sizes: git count-objects -vH.","demo03 commands count-objects break-fix"
"git verify-pack -v .git/objects/pack/pack.idx fails with 'Cannot open existing pack file'. What is wrong?","There is no file named pack.idx — pack files are named pack-<hash>.idx after their contents. Use the glob .git/objects/pack/pack-*.idx, or list the folder with ls .git/objects/pack/ to see the real names.","demo03 commands verify-pack break-fix"
"After git gc, git count-objects -vH shows packs: 2. Is something wrong?","No. Git writes reachable objects to one pack and unreachable objects to a separate 'cruft' pack (its .mtimes file records object ages) so they can be pruned later. In this demo the cruft pack holds the tree left over from Demo 02 that no commit references.","demo03 gc storage cruft-pack"
"You discarded a commit with git reset --hard and run git fsck --unreachable, but it lists nothing. Why, and what shows the commit?","git fsck treats reflog entries as references by default, so a commit that only the reflog still points to is not reported. Add --no-reflogs (git fsck --unreachable --no-reflogs) to list it. git fsck --lost-found implies --no-reflogs and also writes the commit under .git/lost-found/commit/.","demo03 commands fsck reflog"
"In a repository with no commits yet you ran git add . and then git status. Where do the files appear and what label do they carry?","Under 'Changes to be committed', labeled 'new file:'. That section compares the index with HEAD, and with no commits HEAD is empty, so every staged file counts as new. 'Untracked files' lists paths the index does not know, and when HEAD, index and working directory agree Git prints 'nothing to commit, working tree clean'.","demo03 commands status"
"You store a blob with git hash-object -w that nothing references. What do a plain git gc and git gc --prune=now do to it right away, and what changes if its file is 21 days old?","A plain git gc keeps it (younger than gc.pruneExpire, 2 weeks); --prune=now deletes it whatever its age. If the file is 21 days old even a plain git gc deletes it. A commit that HEAD's reflog still lists survives both.","demo03 gc retention"
"git stash drop printed a hash you did not save. What does git fsck --lost-found show, and why is the dropped stash 'dangling' while its blob and tree are not?","It prints 'dangling commit <hash>' for the stash commit: unreachable, and no other object points to it. Its index commit, tree and blob are unreachable too (git fsck --unreachable lists all four), but the stash commit points to them, so they are not dangling. git stash apply <hash> restores it, until git gc prunes it (two weeks by default, at once with --prune=now). Demo 09 teaches stash.","demo03 fsck dangling lost-found stash"
```

---

## Appendix — Quiz

**03-sha1-object-storage-quiz.md:**

````markdown
# Quiz — Demo 03: SHA-1 & Object Storage Deep Dive

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 04.

---

**Q1.** What did the 2017 SHAttered attack actually demonstrate about SHA-1,
and what did Git do in response?

- A) It proved SHA-1 is completely broken and unsafe for any use
- B) It only affected PDF files, not any other file type Git could store
- C) It demonstrated a real, crafted collision using ~9.2×10^18 computations; Git 2.13+ added detection for that specific attack pattern
- D) It had no practical impact and Git made no changes as a result

<details>
<summary>Answer</summary>

**C** — SHAttered was a real, demonstrated collision (two different PDFs
producing the same SHA-1 hash), requiring massive but bounded computation
(~9.2×10^18 SHA-1 computations) and deliberately crafted inputs — not a
random collision. In direct response, Git 2.13+ shipped hardened SHA-1
collision detection that recognizes the specific construction used by
that attack and rejects it.

</details>

---

**Q2.** Why are tree object hashes harder to reproduce manually than blob
hashes, even though both use the same four-field structure?

- A) Tree hashes use SHA-256, not SHA-1, unlike blobs
- B) Inside a tree object, each entry's SHA-1 is stored as 20 raw binary bytes, not the 40-character hex string you see in `cat-file -p` output
- C) Tree objects are not actually hashed — they are looked up by filename
- D) Tree hashes include a random salt value that changes on every read

<details>
<summary>Answer</summary>

**B** — A tree object's on-disk format stores each child's hash as 20 raw
binary bytes, not as the 40-char hex string `git cat-file -p` displays for
readability. To manually reproduce a tree hash from scratch you'd need to
pack each hex hash back into its 20-byte binary form first — unlike a
blob, where you can build the exact input with `printf` and pipe straight
to `shasum`.

</details>

---

**Q3.** After running `git gc`, `git count-objects -vH` shows
`count: 0` and `in-pack: 47`. What is the correct interpretation?

- A) All 47 objects moved from loose files into a pack file — repo is healthy
- B) All 47 objects were deleted — the repo is empty
- C) 47 objects are corrupted — run git fsck to repair
- D) git gc failed — objects should still be in loose form

<details>
<summary>Answer</summary>

**A** — `count: 0` means no loose objects remain.
`in-pack: 47` means all 47 objects are in pack files.
This is the expected healthy outcome of a successful `git gc`.

</details>

---

**Q4.** What does `git fsck --lost-found` do that plain `git fsck
--unreachable` does not?

- A) It deletes all unreachable objects immediately
- B) It repairs corrupted objects automatically
- C) It runs `git gc` as a side effect
- D) It writes dangling objects (commits, blobs, trees) out to files under `.git/lost-found/`, so you can recover content without already knowing its hash

<details>
<summary>Answer</summary>

**D** — `--unreachable` only lists dangling objects by hash in its output.
`--lost-found` goes further and writes the actual dangling objects to
`.git/lost-found/`: commits to `commit/`, other objects such as blobs and
trees to `other/`, named by hash — useful when you need to recover content
but don't already have the hash to pass to `git cat-file -p`.

</details>

---

**Q5.** You run `git add secret.txt` then immediately `git rm --cached secret.txt`
without committing. You then run `git gc --prune=now`.
Is the blob for secret.txt recoverable after gc?

- A) Yes — git rm --cached keeps the blob in .git/objects/ indefinitely
- B) No — git gc --prune=now removes all unreachable objects immediately
- C) Yes — the blob is still referenced by the staging area
- D) No — git rm --cached deletes the blob from .git/objects/

<details>
<summary>Answer</summary>

**B** — `git add` creates the blob and stages it. `git rm --cached` removes
the staging area entry but leaves the blob in .git/objects/ as an unreachable
object. `git gc --prune=now` removes ALL unreachable objects immediately,
regardless of age. The blob is gone after this command.

</details>

---

**Q6.** You want to reproduce the hash of a blob containing `Hello, git\n`
using only `printf` and `shasum`. What must you hash?

- A) The string `blob 11\0Hello, git\n` — the header (type, space, size, null byte) followed by the content
- B) Only `Hello, git\n` — the content is all Git hashes
- C) The filename followed by the content
- D) `Hello, git` without the newline, with a size of 10

<details>
<summary>Answer</summary>

**A** — Git hashes `type SP length NUL content`. For this blob that is
`printf "blob 11\0Hello, git\n" | shasum`, which prints exactly the hash
Git stored. The size must match the content's exact byte count,
including the trailing newline.

</details>

---

**Q7.** Opening a Git object file in Python with `open(path, 'r')` and
passing it to `zlib.decompress()` fails. Why?

- A) Git object files are encrypted
- B) `zlib.decompress()` cannot read data from files
- C) Text mode tries to decode the compressed bytes as UTF-8 and fails before zlib ever runs — the file must be opened with `'rb'`
- D) The object has not been garbage collected yet

<details>
<summary>Answer</summary>

**C** — Object files are zlib-compressed binary, which is not valid
UTF-8 text. Opening in text mode fails with a `UnicodeDecodeError` at the
read step, so `zlib.decompress()` is never called. Binary mode (`'rb'`) is
required.

</details>

---

**Q8.** You run `git reset --hard HEAD~1` and then `git gc --prune=now`.
Is the commit you discarded gone?

- A) Yes — `--prune=now` deletes every object no branch reaches
- B) Yes, but only after `gc.pruneExpire` has passed
- C) No — `git reset --hard` moves it into `.git/lost-found/`
- D) No — the reflog entry still references it, so `git gc` keeps it

<details>
<summary>Answer</summary>

**D** — A commit that a reflog entry still points to is referenced, so
`git gc` does not prune it, even with `--prune=now`. The two settings are
separate: `gc.pruneExpire` covers objects that nothing references, and
`gc.reflogExpireUnreachable` (30 days) controls how long reflog entries
keep such commits. A blob that nothing references is deleted by the same
command.

</details>

---

**Q9.** In `git verify-pack -v` output, one object's line has seven
columns instead of five. What does that tell you?

- A) The object is corrupted
- B) The object is an annotated tag
- C) The object is unreachable and lives in the cruft pack
- D) The object is stored as a delta — the extra columns are its chain depth and its base object's hash

<details>
<summary>Answer</summary>

**D** — A full object has five columns: hash, type, size, size in pack,
offset. A deltified object adds the delta depth and the base object's
hash. Its size column is the size of the delta itself, not of the object
it rebuilds: in this demo a 12-byte delta rebuilt a 2,592-byte blob.

</details>

---

**Q10.** In a repository with no commits yet, you run `git add .` and then `git status`. Where do the new files appear, and with what label?

- A) Under `Untracked files`, with no label
- B) Under `Changes to be committed`, labeled `new file:`
- C) Under `Changes not staged for commit`, labeled `modified:`
- D) Under `Changes to be committed`, labeled `modified:`

<details>
<summary>Answer</summary>

**B** — `Changes to be committed` compares the index with `HEAD`. With no
commit yet `HEAD` is empty, so every staged file counts as a `new file`.
`Untracked files` would list them only before `git add .`.

</details>

---

**Q11.** You store two blobs with `git hash-object -w` that nothing references: one just now, one whose object file is 21 days old. You run a plain `git gc`. What happens?

- A) Both are kept, because a plain `git gc` never deletes anything
- B) Both are deleted, because nothing references them
- C) The fresh blob is kept and the 21-day-old blob is deleted, because `gc.pruneExpire` defaults to 2 weeks
- D) The fresh blob is deleted and the 21-day-old blob is kept

<details>
<summary>Answer</summary>

**C** — `gc.pruneExpire` (default 2 weeks) is the minimum age before an
unreferenced object is pruned. The fresh blob is younger and stays; the
21-day-old blob is older and goes. `git gc --prune=now` would delete both.

</details>

---

**Q12.** You run `git stash drop` and it prints a hash you did not save. No `git gc` has run since. Which statement is correct?

- A) `git fsck --lost-found` lists the stash commit as `dangling commit <hash>`, and `git stash apply <hash>` restores it until `gc` prunes it
- B) `git reflog` still lists it, exactly as for a commit discarded by `git reset --hard`
- C) `git stash list` keeps showing it until the next `git gc`
- D) Dropping deletes the commit object at once, so nothing can bring it back

<details>
<summary>Answer</summary>

**A** — A stash is an ordinary commit. Dropping it removes the stash
list entry and its reflog entry, but not the object, so it is unreferenced
and `git fsck` prints it as `dangling commit`. `git stash apply <hash>`
accepts that hash until `gc` prunes the object (two weeks by default, at
once with `--prune=now`).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 04 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````