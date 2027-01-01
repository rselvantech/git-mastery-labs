# Demo 02 — Git Internals: The Object Model

## Overview

Most Git courses start with `git add` and `git commit`. This series
does not — and that decision is deliberate.

**Understanding Git internals is the single highest-leverage thing you can
learn about Git.** Once you see how objects are stored, hashed, and linked,
every high-level command becomes predictable. You will stop dreading error
messages because you will understand exactly what they are telling you.

In this demo we use **plumbing commands** — the low-level commands that most
developers never touch. We use them to X-ray Git and observe exactly what
happens under the hood. Many of the local commands you use in Demos 06–31
do in one step the work that you build here by hand.

Demo 01 gave you the vocabulary (repository, working directory, remote)
and one first repository (Part 7). This demo opens that repository up:
what is inside `.git/`, what an object is, and how a file travels between
the three areas Git works with.

**How to use the labs.** Every command block assumes your terminal is
open in this demo's folder — the folder that holds this README — and uses
only relative paths, so the labs work wherever you keep the course. The
walkthrough in Part 6 is the continuous lab; it builds the repository that
Demo 03 continues with. The **Try it** blocks in Parts 1, 2 and 5 are
optional, independent practice: each builds its own throwaway folder inside
a `try-it` folder under `src/`, so you can do any of them, in any order, before or
after the walkthrough. In a Try it, lines that start with `#` show the
output you should see; they are not commands, so skip them if your shell
does not accept them when you paste.

**What this demo covers:**

- Why hashing matters and how it works — the foundation of Git's storage
- The `.git` folder — what `git init` creates, what appears later, and
  what a beginner must know about it
- Why Git stores objects instead of files, and how your files and
  directories map onto them
- The four-field structure every Git object shares, and the content
  format of each of the four types: blob, tree, commit, annotated tag
- Where an object lives on disk
- The three areas — working directory, index (staging area), repository —
  and which areas each command in this demo reads and changes
- Creating a repository with `git init`: the empty skeleton it makes,
  naming the first branch, and why running it twice is safe
- Creating and reading blob objects with `git hash-object` and `git cat-file`
- Why `git hash-object` and `shasum` produce different results on identical input
- Creating tree objects with `git mktree`
- Moving files across all three areas using only plumbing commands
- Spaced recall practice (3 questions from Demo 01 — no peeking)

> **Checkpoint note:** This demo has two halves. Parts 1–4 are concepts —
> hashing, the `.git` folder, objects, plumbing vs porcelain and the three
> areas. Parts 5–6 are hands-on — the commands, then a walkthrough that
> builds a repository by hand. A checkpoint after Part 4 marks a natural
> place to stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 01 complete | Git installed (Part 6), identity set (Part 8), `init.defaultBranch` set to `main` (Part 9), first repository made (Part 7) | `git config --global init.defaultBranch` prints `main` |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux terminal or WSL2 on Windows | — |
| Shell basics | `cd`, `ls`, `cat`, `echo`, `mkdir`, `find`, `printf`, `head`, `sort` | — |

> Demo 02 uses its own isolated repository — `src/first-project/`. Demo 03
> builds on it through a symlink, so keep it after you finish this demo.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Hash functions | What they are, why they matter, which algorithms exist |
| SHA-1 | How Git uses SHA-1 and why it includes a header before hashing |
| `.git` folder | What `git init` creates, what appears later, what is safe to touch |
| Why objects | Git stores a database of objects, not your files; how files and directories map to objects |
| Git object database | How Git stores every object as a compressed file |
| Blob | The object type Git uses to store file contents |
| Tree | The object type Git uses to store directory listings, and how it is stored on disk |
| Commit | The object type Git uses to store snapshots |
| Annotated tag | The object type Git uses for named release pointers |
| Object structure | type + length + null + content — the universal format |
| Plumbing vs porcelain | Low-level vs high-level Git commands |
| Three areas | Working directory, index and repository; which areas each command touches |
| `git init` | How to create a repository, name its first branch, and re-initialize safely |
| Bare repository | A repository with no working directory, side by side with a normal one |
| `git hash-object` | How to create a blob from any input |
| `git cat-file` | How to read any object from the database |
| `git mktree` | How to create a tree object manually |
| `git read-tree` | How to load a tree into the staging area |
| `git ls-files` | How to inspect the staging area |
| `git checkout-index` | How to write staged files to disk |

---

## Directory Structure

```
02-git-internals-object-model/
├── README.md                                # this file
├── 02-git-internals-object-model-anki.csv   # Anki flashcard deck
├── 02-git-internals-object-model-quiz.md    # standalone quiz
└── src/
    ├── first-project/                       # Demo 03 builds on this repo
    ├── new-file.txt                         # scratch file, Part 6 Step 5
    ├── break-fix/                           # Break-Fix (created when run)
    └── try-it/                              # Try-it labs (created when run)
```

```
# .gitignore entries for this demo
src/first-project/
src/new-file.txt
src/break-fix/
src/try-it/
```

> `src/first-project/` is created during the walkthrough (Part 6) and is
> reused by Demo 03 through a symlink. Complete the walkthrough here before
> starting Demo 03.

---

## Spaced Recall

*Answer these from memory before reading anything below.
No peeking at Demo 01.*

1. What is the difference between Git and GitHub — one sentence each.
2. Name the four object types Git stores internally.
3. You run `git commit` and get an error about missing identity.
   What two config values must you set and what is the exact command for each?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Git is a distributed version control system that runs locally and needs no internet to commit or read history. GitHub is a cloud hosting service for Git repositories that adds pull requests, branch protection, and CI/CD pipelines on top.

**2.** blob (file contents), tree (directory listing), commit (project snapshot), annotated tag (named release pointer).

**3.** `user.name` and `user.email`. Commands:
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

</details>

---

## Part 1 — Why Hashing Matters

Before diving into Git objects, you need a clear mental model of what
a hash function is — because Git is built entirely on top of one.

### What is a hash function?

A hash function takes any input — a word, a file, an entire codebase —
and produces a fixed-length output called a **hash** or **digest**.

**A real-life picture first.** Think of the tamper-evident seal on a jar:
its number is worked out from exactly what is inside, so identical
contents always get the same number and any change gives a different one.
The box below shows the same idea with real SHA-1 values.

```
┌─────────────────────────────────────────────────────────────────┐
│  HASH FUNCTION PROPERTIES                                       │
│                                                                 │
│  Fixed length output                                            │
│    Any input size → always the same output length               │
│    "Hi"       → 40 characters                                   │
│    10 GB file → 40 characters  (same length)                    │
│                                                                 │
│  Deterministic                                                  │
│    Same input → always same output                              │
│    "Hello, git\n" → bbc81b42d84f528d1446544c8c15238e95b28309    │
│    (today, tomorrow, always)                                    │
│                                                                 │
│  One-way (irreversible)                                         │
│    Given the hash, you cannot reconstruct the input             │
│    Safe to use as a content fingerprint                         │
│                                                                 │
│  Avalanche effect                                               │
│    One character change → completely different hash             │
│    "Hello, git\n" → bbc81b42d84f528d1446544c8c15238e95b28309    │
│    "hello, git\n" → 60ed7768baa28c657c581a2be1b5f582328eee9b    │
└─────────────────────────────────────────────────────────────────┘
```

The values above are plain SHA-1 values, exactly as `shasum` prints them
(Try it 1). Git does not hash the content alone: it hashes a small header
together with the content, so the ID Git gives the same text is different.
Part 3 explains why, and Try it 4 shows it.

> **Try it 1 — plain SHA-1 by hand: same input, same hash** · about 3 minutes
>
> No Git is used here, only `shasum` (the SHA-1 tool that comes with macOS,
> Linux and WSL2). There is no repository and no baseline check.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It makes an empty `try-it` folder. Pasting it again,
> even from inside `try-it`, starts over. The first line clears any date
> override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> ```
>
> **Task 1 — same input, same result; any size, same length**
>
> ```bash
> printf 'Hello, git\n' | shasum
> # bbc81b42d84f528d1446544c8c15238e95b28309  -
> printf 'Hello, git\n' | shasum
> # bbc81b42d84f528d1446544c8c15238e95b28309  -
> printf 'Hi' | shasum
> # 94dd9e08c129c785f7f256e82fbe0a30e6d1ae40  -
> head -c 1000000 /dev/zero | shasum
> # bef3595266a65a2ff36b700a75e8ed95c68210b6  -
> ```
>
> *Shows:* the same text twice gives the same 40 hex digits. A 2-byte input and a 1,000,000-byte input (`head -c` makes a million zero bytes) both give 40 digits. The trailing `-` only means "read from stdin".
>
> **Task 2 — change one character**
>
> ```bash
> printf 'hello, git\n' | shasum
> # 60ed7768baa28c657c581a2be1b5f582328eee9b  -
> ```
>
> *Shows:* turning the capital `H` into a lowercase `h` changes the whole hash, not just one digit. That is the avalanche effect.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** these are the hashes of the text alone. Try it 4 shows that Git's ID for the same kind of text is different, because Git hashes a header in front of the content.

### Common hash algorithms and where they are used

| Algorithm | Output length | Used in |
|---|---|---|
| MD5 | 128-bit / 32 hex chars | File checksums, legacy systems — NOT secure |
| SHA-1 | 160-bit / 40 hex chars | **Git** (object IDs), TLS certificates (deprecated) |
| SHA-256 | 256-bit / 64 hex chars | TLS certificate signatures, Bitcoin, Git (optional now; planned as the default in Git 3.0 — see below) |
| SHA-512 | 512-bit / 128 hex chars | High-security cryptographic applications |

### Why Git uses SHA-1

Git uses SHA-1 to generate a unique identifier for every object it stores.

```
Any file contents
       │
       ▼
  SHA-1 hash
       │
       ▼
  40-character hex string  →  used as both the object's NAME and LOCATION
                               .git/objects/<first-2>/<remaining-38>
```

The same content always produces the same hash. This gives Git three
things for free:

```
1. DEDUPLICATION  — two files with identical contents → one hash → one
                    stored object. Git never stores the same content twice.

2. INTEGRITY      — if any byte in a stored object changes, its hash
                    changes. Git detects corruption automatically.

3. FAST LOOKUP    — finding a loose object by hash is a direct file lookup.
                    No index, no database query needed. (Packed objects
                    use the pack's .idx file — Demo 03.)
```

> **SHA-256 transition:** Git has supported SHA-256 repositories
> (`git init --object-format=sha256`) since Git 2.29 (2020), at first as an
> experiment. The Git project plans to make SHA-256 the default for new
> repositories in Git 3.0, for which no release date is set (Git's
> "Breaking Changes" document, read 2026-12-30). Hosting is catching up:
> on 2026-12-30 GitHub's documentation described SHA-256 repositories as a
> public preview, with SHA-1 still the default for repositories created
> there (GitHub Docs, "About repositories"). Check your host's current
> support before relying on SHA-256; the hash-function transition document
> in References has the technical plan.
> SHA-1 collisions are not just theoretical: a real,
> practical collision (the "SHAttered" attack) was demonstrated in 2017.
> In direct response, Git shipped hardened SHA-1 collision detection
> that same year, which detects the specific construction used by known
> collision attacks. This makes exploiting Git repositories with a
> crafted collision impractical today, but it is a mitigation on top of
> SHA-1, not proof that SHA-1 itself is safe — which is why the
> ecosystem is moving to SHA-256 rather than treating the issue as closed.

---

## Part 2 — The .git Folder

When you run `git init` (introduced in Part 5; you already ran it once in
Demo 01, Part 7), Git creates one hidden folder: `.git`.
This folder **is** the repository. Your source files are just a working
copy. Delete `.git` and the history in this folder is gone (a remote or a
backup may still hold a copy).

Demo 01 (Part 7) showed how Git finds this folder: it looks in the
current folder, then in each parent. This part shows what is inside.

```
first-project/
│
├── file1.txt                # working files — outside .git/
├── file2.txt                # edited, deleted, created freely here
│
└── .git/                    # THE REPOSITORY — never edit manually
    │
    ├── HEAD                 # which branch or commit you are currently on
    │                        # content: "ref: refs/heads/main"
    │                        # in detached HEAD state: the full SHA-1 hash
    │
    ├── branches/            # legacy directory — Git 2.56.1 no longer
    │                        # creates it; old repositories may have it
    │
    ├── config               # repository-level config
    │                        # overrides ~/.gitconfig for this repo only
    │
    ├── description          # human-readable repo name
    │                        # used by GitWeb only — rarely touched
    │
    ├── info/                # repository-wide extras that are not shared
    │   └── exclude          # per-repo ignore patterns — like .gitignore,
    │                        # but never committed
    │
    ├── objects/             # THE OBJECT DATABASE
    │   ├── info/            # metadata about object packs (starts empty)
    │   └── pack/            # packed objects (Git compresses loose objects
    │                        # here over time — git gc triggers this)
    │
    ├── refs/                # references — named pointers to commit hashes
    │   ├── heads/           # local branches: refs/heads/main
    │   └── tags/            # tags: refs/tags/v1.0.0
    │
    └── hooks/               # scripts triggered by Git events
                             # *.sample files are switched off (see below)
                             # covered in Demo 25a
```

This is what `git init` creates and nothing more. Two things are not in
the picture on purpose: the `index` file (the staging area) and the
folders Git adds later.

> **Ref:** a ref is a name that points to a commit: `refs/heads/main` is
> one, and `HEAD` points at a ref. Demo 05 explains refs; Demo 11b shows
> how Git stores them.

### The picture is not complete — more appears as you work

A fresh repository holds only the entries above. Git adds files and
folders when you start using it, so a repository you have worked in
shows more:

| Entry | Appears when | Where it is taught |
|---|---|---|
| `index` | the first time something is staged (Try it 7 does it with `git read-tree`; later `git add`) | Part 4; Demo 04 |
| `COMMIT_EDITMSG` | after the first `git commit`: the last commit message | Demo 05 makes the first commit; commit hooks read this file (Demo 25a) |
| `logs/` | after the first commit: the reflog files | Demo 09 |
| `ORIG_HEAD` | after a command such as `git reset` or `git merge` moves `HEAD` by a jump | Demo 08 |
| `packed-refs` | after `git gc` (or `git pack-refs`) packs the branch files | Demos 05 and 11b |
| `refs/stash` | after the first `git stash` | Demo 09 |
| `MERGE_HEAD`, `MERGE_MODE`, `MERGE_MSG`, `AUTO_MERGE` | while a merge that stopped on a conflict is in progress | Demo 14 |
| `FETCH_HEAD`, `refs/remotes/` | after `git fetch`, and after a clone | later in the series (remotes) |

So if your `.git/` has entries this demo does not list, nothing is wrong:
you have done more with the repository than the demo has so far.

### What every beginner must know about .git

1. **`.git` is hidden.** Its name starts with a dot, so `ls` does not show
   it. Use `ls -A` (all entries except `.` and `..`).
2. **Deleting `.git` deletes the history, and only the history.** Your
   working files stay on disk, but they are no longer tracked. Try it 2
   shows it in a throwaway folder.
3. **Do not edit `objects/`, `refs/` or `index` by hand.** Git commands
   keep these consistent. A hand edit can corrupt the repository.
4. **Three entries are safe to look at and sometimes to edit.** `config`
   holds the repository's own settings (`git config --local` writes there,
   Demo 01 Part 8); `info/exclude` is a private ignore list (Demo 22a); `hooks/`
   holds scripts.
5. **Hooks are off until you enable them.** The files in `hooks/` end in
   `.sample`; Git runs a hook only when its file has no `.sample` ending
   (Demo 25a).
6. **`description` is only used by GitWeb**, a web viewer you will probably
   never meet. Ignore it.
7. **A bare repository is the same folder without the working files.** Its
   seven entries sit directly in the folder, with no `.git/` inside
   (Try it 3 shows both side by side).
8. **Everything about the repository is local.** Nothing in `.git/` is
   sent anywhere until you push (later in the series).

> **Try it 2 — a tour of `.git/`** · about 5 minutes
>
> A new, empty folder with one repository and one working file in it. `git
> init -q -b main` (introduced in Part 5) only gives you a `.git/` to look at;
> `-q` keeps it quiet. `ls` prints one name per line here because its output
> goes to this page; in your terminal it may print columns.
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
> echo "Weekend trip" > trip.txt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> ls
> # trip.txt
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> find .git/objects -type f
> # (prints nothing: no object files yet)
> ```
>
> **Task 1 — what `git init` created**
>
> ```bash
> ls -A
> # .git
> # trip.txt
> ls -A .git
> # HEAD
> # config
> # description
> # hooks
> # info
> # objects
> # refs
> ```
>
> *Shows:* the working directory holds `trip.txt` and `.git`, and `.git` holds the seven entries from the picture. There is no `index` and no `branches`.
>
> **Task 2 — the repository's own settings**
>
> ```bash
> cat .git/config
> # [core]
> #         repositoryformatversion = 0
> #         filemode = true
> #         bare = false
> #         logallrefupdates = true
> ```
>
> *Shows:* `git init` wrote a small `config` file (each setting is indented with a tab). `bare = false` says this repository has a working directory.
>
> **Task 3 — hooks that are switched off**
>
> ```bash
> ls .git/hooks | head -n 3
> # applypatch-msg.sample
> # commit-msg.sample
> # fsmonitor-watchman.sample
> ```
>
> *Shows:* the hooks are examples; the `.sample` ending keeps them from running.
>
> **Task 4 — what is still empty**
>
> ```bash
> ls .git/objects
> # info
> # pack
> find .git/refs | LC_ALL=C sort
> # .git/refs
> # .git/refs/heads
> # .git/refs/tags
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ```
>
> *Shows:* no object, no branch and no tag exist yet (the folders are empty), and the index file does not exist until something is staged.
>
> **Task 5 — destructive: delete the repository**
>
> ```bash
> rm -rf .git
> ls -A
> # trip.txt
> env GIT_CEILING_DIRECTORIES="$PWD/.." git status
> # fatal: not a git repository (or any of the parent directories):
> #  .git
> ```
>
> *Shows:* the working file is still there, but `.git` is gone, so Git no longer finds a repository. (`GIT_CEILING_DIRECTORIES` tells Git not to look in the folders above `try-it`; without it, a repository around your labs folder would be found and reported instead of an error. `git status` is taught in Demo 03; here it only asks "is this a repository?".)
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Black-box command:** `git status` reports whether the folder is a
> repository and how the working directory, index and last commit differ.
> It is used here only to show that Task 5 removed the repository; the
> command is taught in Demo 03.

> **Observation:** the repository and your files are separate things. Deleting `.git` removed the history and nothing else: `trip.txt` stayed on disk. The seven entries are all `git init` makes; everything else in the table above appears only after you use the repository.

---

## Part 3 — Git Objects: What Git Stores and How

### Why objects?

When you save a project in Git, Git does not copy your folder. It keeps a
**database of small objects**, and every file version, every directory
listing and every snapshot is one object in that database. Three ideas
explain almost everything else in this series:

```
1. AN OBJECT IS NAMED BY ITS CONTENT
     The name is the SHA-1 hash of the object's bytes (Part 1). Same
     content → same name. Change one byte → a different object.

2. OBJECTS ARE NOT MODIFIED IN PLACE
     Edit a file and Git writes a NEW object for the new content. The old
     object stays where it is, so every earlier state can be rebuilt.

3. OBJECTS POINT AT EACH OTHER BY NAME
     A directory object lists the names (hashes) of its files; a snapshot
     object lists the name of its top directory. Following these hashes
     rebuilds a whole project at one moment.
```

**How your files and directories map to objects.** Git stores one kind of
object for each thing you already know from your project:

| In your project | Git stores it as | What the object holds |
|---|---|---|
| The contents of a file | **blob** | the file's bytes, nothing else |
| A directory (including the project root) | **tree** | a list: name, permission mode and object hash for each entry |
| The whole project at one moment | **commit** | the name of the root tree, plus who, when and why |
| A named release such as `v1.0.0` (annotated tags only) | **annotated tag** | the name of the object tagged, plus tagger, date and message |

The Try it units in Part 5 use a small project called `trip`. Here it is,
and the objects Git builds for it:

```
 YOUR PROJECT                  GIT STORES
 trip/                         commit
 ├── trip.txt                    └─ tree (the root directory)
 └── list/                          ├─ trip.txt ───► blob
     ├── clothes.txt                └─ list ───────► tree
     └── gear.txt                                      ├─ clothes.txt ─► blob
                                                       └─ gear.txt ────► blob
```

One commit points to the root tree. Each tree points to its blobs and to
the trees of its subdirectories. Blobs point at nothing: they are the ends
of the chain.

**Where the information about a file actually lives.** A beginner expects
the file name to be part of the file. In Git it is not:

| Information | Stored in | Not stored in |
|---|---|---|
| The file's contents | the **blob** | — |
| The file's name and its permission mode | the **tree** that holds the file | the blob |
| The file's path (`list/gear.txt`) | the chain of trees from the root | the blob |
| Who saved it, when and why | the **commit** | the blob and the tree |
| Last-modified time and owner of the file | nowhere | — |

A consequence you will test in Try it 6: two files with the same contents
and different names are two entries in a tree that point to one blob.

### The universal object structure

Git stores four types of objects, and every object — whatever its type —
has the same layout: a short **header**, then the **content**.

```
 HOW TO READ THE FORMAT PICTURES IN THIS PART
   plain words    fixed keywords and separators. Git writes them exactly
                  like this, so they are part of the format
                  (blob, tree, parent, author, SP, TAB, \0 ...)
   <in brackets>  data. It changes from one object to the next
   SP, TAB, \0    one space, one TAB character, one null byte
```

```
 FORMAT    <type>  SP  <size>  \0  <content>
 EXAMPLE   blob    SP  13      \0  Weekend trip\n
           │           │       │   └─ the data itself (13 bytes)
           │           │       └───── one null byte: ends the header
           │           └───────────── the content's length in bytes
           └───────────────────────── the object's type
```

The example is the file `trip.txt`, which holds `Weekend trip` and a
newline (13 bytes). What each part is for:

| Part | Written as | Why it is there |
|---|---|---|
| Type | the word `blob`, `tree`, `commit` or `tag` | so Git knows how to read the content, and so a blob can never be mistaken for a tree that happens to have the same bytes |
| Space | one space | separates the type from the length |
| Size | the content's length in bytes, as digits (`13`) | lets Git check that the object is complete |
| Null byte | one byte with value 0, written `\0` | ends the header; everything after it is content |
| Content | file bytes, tree entries, commit fields or tag fields | the data itself; its layout depends on the type (below) |

Two different things are made from this string, and they are easy to mix up:

```
  header + content  ──► SHA-1 ──► the object's NAME (40 hex digits)

  header + content  ──► zlib compression ──► the FILE on disk
                                             .git/objects/<2>/<38>
```

`git cat-file` reverses the second step for you: it finds the file,
decompresses it and prints the content part (Try it 5).

### Where an object lives on disk

Every object file is named by its SHA-1 hash, split 2+38:

```
SHA-1 hash:  0c090612eaa189ef8df3a5e6b0201672bb5b5a0d

Split:       0c  /  090612eaa189ef8df3a5e6b0201672bb5b5a0d
             ──     ──────────────────────────────────────
             folder  filename (38 chars)

Stored at:  .git/objects/0c/090612eaa189ef8df3a5e6b0201672bb5b5a0d
```

The 2+38 split limits each git repo's objects folder to a maximum of
256 subdirectories (`00` through `ff`).
Maximum folders = 16 × 16 = **256** (one per two-character hex prefix).
Try it 4 shows an object file appear under its two-character folder.

### The four object types

```
 HOW TO READ THE FORMAT PICTURES (same as above)
   plain words    fixed keywords and separators: part of the format
   <in brackets>  data that changes
```

#### BLOB — file contents

A blob stores the raw contents of a file. (Git's own glossary defines it
as an "untyped object, e.g. the contents of a file".)

```
 FORMAT    blob SP <size> \0 <content>
 EXAMPLE   blob SP 13 \0 Weekend trip\n

 <content> has no format of its own: it is the file's bytes, unchanged.
 It can be text, an image, a program, anything.
```

| Part | Meaning |
|---|---|
| `blob` | fixed keyword: the type |
| `<size>` | number of bytes in the file |
| `<content>` | the bytes of the file, nothing else |

A blob does **not** store the file's name, path, permissions or
timestamps. Those live in the tree that points to the blob. Blobs are
zlib-compressed on disk, so you cannot read them with `cat`; use
`git cat-file -p <hash>`.

**Deduplication in action:**

```
Scenario: trip.txt and copy.txt have identical contents: "Weekend trip\n"

  git add trip.txt
    → SHA-1("blob 13\0Weekend trip\n") = 0c0906...
    → stores .git/objects/0c/0906...

  git add copy.txt
    → SHA-1("blob 13\0Weekend trip\n") = 0c0906...  (same hash!)
    → object already exists — nothing written

  Result: 1 blob object shared by both files.
          The tree stores two entries pointing to the same blob hash.
          Storage cost for the second file = 0 bytes.
```

---

#### TREE — directory listing

A tree object represents a directory. It stores a list of entries — one
per file or subdirectory — each pointing to a blob or another tree.

**A real-life picture first.** A blob is a book's text with no title on
its cover; a tree is the shelf label that says which title goes with
which book.

A tree has **two formats**. You will use the first in every Try it and in
the walkthrough: it is what you type into `git mktree` and what
`git cat-file -p` prints. The second is how Git stores the same tree on
disk; it is here for reference.

**Format 1 — the text format (you create trees with this)**

```
 FORMAT    <mode> SP <type> SP <hash> TAB <name>     one line per entry

 EXAMPLE   100644 blob 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d  trip.txt
           040000 tree bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20  list
           (a TAB sits between the hash and the name)
```

| Part | Meaning | Example |
|---|---|---|
| `<mode>` | permission and kind of entry (table below) | `100644` |
| `<type>` | `blob` for a file, `tree` for a subdirectory | `blob` |
| `<hash>` | the 40-digit name of the blob or tree the entry points to | `0c090612…` |
| TAB | exactly one TAB character before the name, not spaces | |
| `<name>` | the name this entry has inside this directory | `trip.txt` |

Git sorts the entries by name when it stores the tree, so the order you
type them in does not matter.

**Permission modes:**

```
100644  regular non-executable file     ← most common for source files
100755  executable file                 (shell scripts, binaries)
120000  symbolic link
040000  directory (another tree object)
160000  git submodule (gitlink)
```

**Format 2 — as stored on disk (for reference)**

```
 FORMAT    tree SP <size> \0     then, for each entry:
           <mode> SP <name> \0 <hash as 20 raw bytes>

 EXAMPLE   tree 67\0                          header: 67 bytes of content
 (root     40000 list\0 <20 bytes>            entry 1: 11 + 20 = 31 bytes
 of trip)  100644 trip.txt\0 <20 bytes>       entry 2: 16 + 20 = 36 bytes
```

The sizes add up: 31 + 36 = 67 bytes of content, and the whole object is
8 bytes of header plus 67 = 75 bytes before compression.

The stored form is shorter and not meant for people:

| | Text format (create and read) | Stored format (on disk) |
|---|---|---|
| Type word (`blob` / `tree`) | written in each line | not written: the mode tells them apart |
| Hash | 40 hex digits | 20 raw bytes |
| Separator before the name | a TAB | a space before the name, a null byte after it |
| Directory mode | `040000` | `40000` (no leading zero) |

That is why a space instead of the TAB breaks `git mktree` (Try it 6): the
text format needs it.

---

#### COMMIT — project snapshot

A commit is a wrapper around a tree object. It records who made a
snapshot, when, and what the full state of the project was.

```
 FORMAT    commit SP <size> \0
           tree <root-tree-hash>
           parent <parent-hash>           one line per parent: none on the
                                          first commit, two on a merge
           author <name> <<email>> <seconds> <zone>
           committer <name> <<email>> <seconds> <zone>
           (one blank line)
           <message>
```

`tree`, `parent`, `author` and `committer` are fixed keywords: Git writes
them literally at the start of each line, so they are part of the format.
Everything in angle brackets is data.

| Line | Data | Meaning |
|---|---|---|
| `tree` | `<root-tree-hash>` | the root tree: the full project state of this snapshot |
| `parent` | `<parent-hash>` | the previous commit; none on the first commit, two on a merge |
| `author` | `<name> <<email>> <seconds> <zone>` | who wrote the change; the time is seconds since 1970-01-01 UTC, then the time-zone offset |
| `committer` | the same four items | who created this commit object |
| blank line | | ends the header lines |
| message | free text | why the change was made |

**Author vs committer.** The author is the person who originally wrote
the change; the committer is the person who applied it to this
repository. They differ when a patch is emailed and applied by a
maintainer, when `git rebase` (Demo 15) or `git cherry-pick` (Demo 16) replays commits (author
= original writer, committer = the person rebasing), and when `git am`
applies a patch. For your own commits on your own machine they are
identical; Demo 05 shows it hands-on.

**A real example** — a commit with no parent, over the root tree of the
`trip` project. The identity is `demoit` and the clock is pinned, so the
same input gives the same hash. You build commits yourself in Demo 05;
here it is only a specimen to read:

```
 EXAMPLE   commit 164\0
           tree db482f8b710c5a7c968ba1a3242238d1f5fdf258
           author demoit <demoit@lab.local> 1704099600 +0000
           committer demoit <demoit@lab.local> 1704099600 +0000
                                                   (blank line)
           Add trip list

 SHA-1 of this object: bd6c89236198b0e7ba6e6d88c3f61d4d63602a31
 No parent line: this is the first commit.
 1704099600 = 2024-01-01 09:00:00 UTC, and +0000 is the time zone.
```

The hash depends on the tree, the names, the time and the message: change
any one and you get a different commit. Your own commits will have
different hashes.

---

#### ANNOTATED TAG — named release pointer

```
 FORMAT    tag SP <size> \0
           object <object-hash>           the thing being tagged
           type <object-type>             usually commit
           tag <tag-name>
           tagger <name> <<email>> <seconds> <zone>
           (one blank line)
           <message>
```

`object`, `type`, `tag` and `tagger` are fixed keywords; the values in
angle brackets are data. A lightweight tag is different: it is just a file
in `refs/tags/` that holds a commit hash and has no object of its own.

| Line | Data | Meaning |
|---|---|---|
| `object` | `<object-hash>` | the thing being tagged (usually a commit) |
| `type` | `<object-type>` | the kind of object it points to |
| `tag` | `<tag-name>` | the tag's name |
| `tagger` | `<name> <<email>> <seconds> <zone>` | who made the tag, and when |
| message | free text after a blank line | the release note |

**A real example** — it tags the commit above. Read it as a specimen;
Demo 21a shows how to create one:

```
 EXAMPLE   tag 138\0
           object bd6c89236198b0e7ba6e6d88c3f61d4d63602a31
           type commit
           tag v1.0.0
           tagger demoit <demoit@lab.local> 1704099600 +0000
                                                   (blank line)
           First trip list

 SHA-1 of this object: d27f9490d6baadf2866c660b716c17c507fcf1b7
```

Annotated tags are covered in depth in Demo 21a (Git Tags & Semantic
Versioning).

---

### Loose objects vs pack files

Every object Git creates lands initially in `.git/objects/` as an
individual compressed file — one file per object. These are called
**loose objects**.

```
.git/objects/
├── 0c/0906...    ← one loose object file (a blob)
├── bb/2ff4...    ← one loose object file (a tree)
└── bd/6c89...    ← one loose object file (a commit)
```

As a repository grows — thousands of commits, large files, long history —
storing every version of every file as a separate loose object becomes
inefficient. Git solves this with **pack files**: a single binary file
that combines many objects together, with delta compression applied
between similar objects (e.g. two versions of the same file store only
the diff, not the full content twice).

```
.git/objects/pack/
├── pack-abc123.pack    ← many objects packed into one file
└── pack-abc123.idx     ← index for fast lookup
```

Pack files are created by `git gc` (garbage collection) and when
`git clone` downloads a repository. Smaller transfers — a push or fetch
of fewer than 100 objects, by default — leave their objects loose. You
never create pack files manually.

> Loose objects, pack files, delta compression, and `git gc` are covered
> in depth in Demo 03.

> **Hands-on for this Part:** Try it 4 stores a blob and shows its file
> under `.git/objects/`; Try it 6 builds a tree, including a tree inside a
> tree, and prints it. Part 5 comes after the concepts so each command
> arrives with its own lab.

---

## Part 4 — Plumbing vs Porcelain, and the Three Areas

### Plumbing and porcelain

Git has two layers of commands:

```
PORCELAIN (high-level — what you use daily)
  git add, git commit, git push, git pull, git merge ...
  Designed for humans. Polished output. Convenience wrappers.

PLUMBING (low-level — the operations behind the porcelain)
  git hash-object, git cat-file, git mktree, git read-tree,
  git commit-tree, git checkout-index ...
  Designed for scripts. Raw output. Direct database access.
```

In this demo we use plumbing commands almost exclusively; the exceptions
are `git init` and `git status`, which are porcelain. This is not how you
work day-to-day — but doing it once manually makes every porcelain
command obvious and predictable forever after.

### The three areas Git works with

Every Git command works with some of three areas. Demo 01 (Part 3)
introduced the three terms — the working directory, the repository and
the **index** (also called the **staging area**), which sits between the
other two. This part shows how they work together.

**A real-life picture first.** Think of preparing a document to send to a
client. The **desk** holds the draft you are typing right now. The **outbox
tray** holds the pages you have chosen to send next. The **filing cabinet**
holds the pages already filed. The real names are below.

```
┌───────────────────────┐ ┌───────────────────────┐ ┌───────────────────────┐
│ WORKING DIRECTORY     │ │ INDEX                 │ │ REPOSITORY            │
│ the desk              │ │ (staging area)        │ │ the filing cabinet    │
│                       │ │ the outbox tray       │ │                       │
│ the files you see     │ │                       │ │ all the objects:      │
│ and edit on disk      │ │ a list of what goes   │ │ blobs, trees,         │
│                       │ │ into the next snapshot│ │ commits, tags         │
│ outside .git/         │ │ file: .git/index      │ │ in .git/objects/      │
└───────────────────────┘ └───────────────────────┘ └───────────────────────┘

      ── git add ──►           ── git commit ──►
   (desk → tray)              (tray → cabinet)
      ◄── git restore ──       ◄── git restore --staged ──
```

(`git add`, `git commit` and `git restore` are the everyday commands for these
moves; Demos 04–06 teach them.)

| Area | The picture | What it holds | Where it is | Look at it with |
|---|---|---|---|---|
| **Working directory** | the desk | the files you see and edit | your project folder, outside `.git/` | `ls`, an editor |
| **Index** (staging area) | the outbox tray | the list of what goes into the next snapshot | one binary file, `.git/index` | `git ls-files -s` (Part 5) |
| **Repository** | the filing cabinet | every object: blobs, trees, commits, tags | `.git/objects/` | `git cat-file` (Part 5) |

Two facts to keep in mind for the rest of this demo:

1. **Nothing moves between the areas by itself.** Every transfer is a
   command. The commands in Part 5 are the individual steps, one at a time.
2. **The index is not a copy of your files.** It is a list that pairs each
   file name with the blob that holds its content. Part 5 shows it (Try it 8).

The everyday commands do several of these steps at once. The table shows
which plumbing steps they correspond to; you meet the porcelain commands
properly in Demos 04–06:

| Move | Everyday (porcelain) command | Plumbing building block |
|---|---|---|
| Working directory → repository (blob) | `git add` | `git hash-object -w` |
| Working directory → index | `git add` | `git update-index` (named in Demo 04, not taught) |
| Index → repository (trees, commit) | `git commit` | `git write-tree`, `git commit-tree` (Demos 4 and 5) |
| Repository → index | part of `git checkout` | `git read-tree` (Part 5) |
| Index → working directory | part of `git checkout`, `git restore` | `git checkout-index` (Part 5) |

Demo 04 teaches the index in depth, Demo 05 puts the three areas together
after your first real commit, and Demo 06 gives each file a lifecycle state
across them.

> **Checkpoint:** Parts 1–4 cover the concepts — you can stop here and
> resume at Part 5 without losing anything. Parts 5–6 are hands-on: the
> commands, then the walkthrough.

---

## Part 5 — Command Introductions

`git init` and six plumbing commands are the subject of this demo. Together
they cover the whole path from a piece of content to a file on disk and
back: they create a repository, turn content into objects, build a
directory object, move it into the index, and write the files out again.
Each block below introduces one command, and a **Try it** unit after it
lets you run it yourself. Every unit builds its own throwaway folder, and
the inputs are fixed, so the hashes you see are the hashes you will get.
Part 6 uses the commands in order, starting with `git init`.

**How to read a Try it.** Each task does something and then runs the three
checks that can show what changed — and, just as important, what did not:

```
 THE THREE CHECKS USED THROUGHOUT THIS PART
   repository     find .git/objects -type f          the object files on disk
                  git cat-file --batch-all-objects --batch-check
                                                     every object: type, size
   index          ls .git/index                      is there an index file?
                  git ls-files -s                    what the index lists
   working dir    ls                                 the files on disk
```

The Try it units (except the walkthrough in Part 6) use a small project
called `trip`, shown in Part 3: a file `trip.txt` and a directory `list`
with `clothes.txt` and `gear.txt`.

How the commands connect, and which area each one reads or changes:

```
                    REPOSITORY (.git/objects)      INDEX       WORKING DIR
 ──────────────────────────────────────────────────────────────────────────
 git init           creates .git/ (empty)
 hash-object -w     content ───────► blob
 mktree             blobs ─────────► tree
 cat-file           reads any object (changes nothing)
 read-tree          tree ─────────────────────────► index
 ls-files                                           reads index
 checkout-index                                     index ───────► files
```

| Command | Reads | Changes the repository | Changes the index | Changes the working directory |
|---|---|---|---|---|
| `git init` | nothing | creates an empty `.git/` | no (no index file yet) | no |
| `git hash-object` (no `-w`) | a file or stdin | no | no | no |
| `git hash-object -w` | a file or stdin | adds a blob | no | no |
| `git cat-file` | the repository | no | no | no |
| `git mktree` | blobs in the repository | adds a tree | no | no |
| `git read-tree` | a tree in the repository | no | **replaces the index** | no |
| `git ls-files` | the index | no | no | no |
| `git checkout-index -a` | the index | no | no | **writes files** (`-f` overwrites) |

### Command introduction — `git init`

> Demo 01 (Part 7) used `git init` once to make a first repository. This
> block explains the command itself.

```
NAME
  git init — create an empty Git repository, or re-initialize an
  existing one

SYNTAX
  git init                          create .git/ in the current directory
  git init <directory>              create <directory> if needed, then
                                    create .git/ inside it
  git init -b <name>                name the first branch <name>
  git init --bare <directory>       create a repository with no working
                                    directory: the files that normally sit
                                    in .git/ sit directly in <directory>
  git init --object-format=sha256   name objects with SHA-256 instead of
                                    SHA-1
  git init -q                       same as git init, printing nothing

OPTIONS
  -b, --initial-branch=<name>
                  the branch HEAD points to. Without it Git uses the
                  init.defaultBranch setting (Demo 01, Part 9), and falls
                  back to master (with a long hint) when that setting is
                  not set. On an existing repository the option is
                  ignored, with a warning.
  --bare          no working directory and no .git/ folder; used for
                  repositories that only receive pushes
  --object-format=<format>
                  sha1 (the default and what this series uses) or sha256
  -q, --quiet     print nothing on success

WHY
  Every command in this series needs a repository: a .git/ folder that
  holds the object database, the refs and the configuration. Demo 01 set
  init.defaultBranch; this command is where that setting takes effect.
  The walkthrough in Part 6 starts with it.

PRECONDITION
  # Requires: nothing. It works in an empty or a non-empty folder. It
  # does not fail on an existing repository: it prints "Reinitialized
  # existing Git repository in <path>/.git/" and changes nothing that
  # is already there.

SCENARIOS
  Real life: setting up a new, empty filing cabinet before any paper
  goes into it.
  Start a project:                    git init -b main
  A stand-in remote for practice:     git init --bare remote.git
                                      (later demos use this)
  Silence it inside a script:         git init -q

WHAT IT DOES
  Creates .git/ with HEAD, config, description, hooks, info, objects
  and refs. HEAD holds "ref: refs/heads/<name>", a branch that
  does not exist yet. It creates no object, no index file and no branch
  file; the branch appears with the first commit (Demo 05). It never
  touches the files outside .git/. Run again on an existing repository,
  it keeps the objects, the config and HEAD.
```

> **Try it 3 — `git init`: what it creates, running it twice, a bare repository** · about 5 minutes
>
> `try-it` is only a plain folder here, not a repository: the unit makes two
> repositories inside it, `demo-repo` and `bare-repo.git`, and each task says
> which one it uses. The path in the output is yours. The default-branch hint
> is explained in Demo 01 (Parts 7 and 9), so it is not repeated here.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It makes an empty `try-it` folder, with no
> repository in it, so there is no baseline check. Pasting it again, even from
> inside `try-it`, starts over. The first line clears any date override left
> by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> ```
>
> **Task 1 — create `demo-repo` and check what exists**
>
> ```bash
> git init -b main demo-repo
> # Initialized empty Git repository in
> #  /home/you/src/try-it/demo-repo/.git/
> ls -A demo-repo
> # .git
> ls -A demo-repo/.git
> # HEAD
> # config
> # description
> # hooks
> # info
> # objects
> # refs
> cat demo-repo/.git/HEAD
> # ref: refs/heads/main
> find demo-repo/.git/objects demo-repo/.git/refs -type f
> # (prints nothing: no branch file and no object exist yet)
> ls demo-repo/.git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ```
>
> *Shows:* `demo-repo` is the working directory and holds only `.git`, the repository. `HEAD` names the first branch, `main`, because of `-b main`, but `find` prints nothing: no branch file and no object were created, and there is no index file. `git init` makes an empty skeleton, nothing more.
>
> **Task 2 — run it again on `demo-repo`, with a file in the working directory**
>
> ```bash
> echo "Weekend trip" > demo-repo/trip.txt
> git init demo-repo
> # Reinitialized existing Git repository in
> #  /home/you/src/try-it/demo-repo/.git/
> git init -b other demo-repo
> # warning: re-init: ignored --initial-branch=other
> # Reinitialized existing Git repository in
> #  /home/you/src/try-it/demo-repo/.git/
> cat demo-repo/.git/HEAD
> # ref: refs/heads/main
> ls demo-repo
> # trip.txt
> ```
>
> *Shows:* running `git init` again is safe: it says it reinitialized. The `-b other` request was ignored with a warning, `HEAD` still says `main`, and `trip.txt` is untouched.
>
> **Task 3 — create `bare-repo.git` and compare it with `demo-repo`**
>
> ```bash
> git init --bare -b main bare-repo.git
> # Initialized empty Git repository in
> #  /home/you/src/try-it/bare-repo.git/
> ls -A bare-repo.git
> # HEAD
> # config
> # description
> # hooks
> # info
> # objects
> # refs
> cat bare-repo.git/HEAD
> # ref: refs/heads/main
> ls -A bare-repo.git/.git 2>/dev/null || echo "no .git folder inside"
> # no .git folder inside
> ```
>
> *Shows:* the bare repository has the same seven entries as `demo-repo/.git`, but directly in its own folder: there is no `.git/` inside it and no working directory.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `git init` creates structure and chooses the first branch name; it never writes an object and never touches files outside `.git/`. Without `-b main` and without the `init.defaultBranch` setting from Demo 01, Git would have named the first branch `master` and printed a hint (explained in Demo 01, Part 7).

### Command introduction — `git hash-object`

```
NAME
  git hash-object — compute the object ID (SHA-1) of some content and
                    optionally store it in the object database

SYNTAX
  git hash-object --stdin           print the hash of stdin — store nothing
  git hash-object --stdin -w        hash stdin and write the blob
  git hash-object <file> [-w]       hash (and optionally store) a file

OPTIONS
  --stdin     read content from standard input instead of a file
  -w          write the object to .git/objects/ — without it nothing is
              stored
  -t <type>   object type to create (default: blob)

WHY
  Every Git object is identified by its hash. This command lets you compute
  that ID — and create the object — by hand, so Git's hashing stops being a
  black box. It also explains why shasum gives a different answer: Git
  hashes a header (such as "blob 13\0") plus the content, not
  the content alone.

PRECONDITION
  # Requires: a repository, but only when you use -w.
  # Outside one, -w fails with "fatal: not a git repository (or any of the
  #   parent directories): .git". Without -w it works anywhere.

SCENARIOS
  Real life: stamping a sealed jar with a number worked out from exactly
  what is inside it.
  Learning: reproduce the hash Git would assign to a file. Scripting:
  hash or store content directly, without staging anything.

WHAT IT DOES
  Builds the string <type> SP <size> NUL <content>, computes its SHA-1, and
  prints the 40-character hash. With -w it also compresses that string
  with zlib and writes it to .git/objects/<first 2>/<remaining 38>. It
  never touches the index, the working directory, or any ref.
```

> **Try it 4 — `git hash-object`: hashing with and without `-w`** · about 6 minutes
>
> An empty repository. `git hash-object -w` is the only command here that
> writes anything, so each task checks the three areas (repository, index,
> working directory) to show what changed and what did not. `git init -q -b
> main` (introduced above) only makes the repository.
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
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> find .git/objects -type f
> # (prints nothing: no object files yet)
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — compute a hash and store nothing**
>
> ```bash
> printf 'Weekend trip\n' | git hash-object --stdin
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d
> find .git/objects -type f
> # (prints nothing: without -w nothing was stored)
> ```
>
> *Shows:* `git hash-object` printed the ID Git would give this content. Without `-w` no object file exists.
>
> **Task 2 — store it with `-w`, then check all three areas**
>
> ```bash
> printf 'Weekend trip\n' | git hash-object --stdin -w
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d
> find .git/objects -type f
> # .git/objects/0c/090612eaa189ef8df3a5e6b0201672bb5b5a0d
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> git ls-files -s
> # (prints nothing: the index is empty)
> ls
> # (prints nothing: no file appeared in the working directory)
> ```
>
> *Shows:* the hash is the same with and without `-w`: the flag only decides whether the object is written. The first two hex characters became the folder name and the other 38 the filename. The index and the working directory did not change.
>
> **Task 3 — the header is part of the hash**
>
> ```bash
> printf 'blob 13\0Weekend trip\n' | shasum
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d  -
> printf 'Weekend trip\n' | shasum
> # 39277536b3ef66ef7929bbe1855046f272c21ee9  -
> ```
>
> *Shows:* hashing the header `blob 13\0` plus the content by hand reproduces Git's hash exactly. Hashing the content alone gives a different value: the header is what differs.
>
> **Task 4 — the same content twice, different content, empty content**
>
> ```bash
> printf 'Weekend trip\n' | git hash-object --stdin -w
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d
> printf 'Weekend trip!\n' | git hash-object --stdin -w
> # f6ab148ea25f67fab2a5b5f2adb6d4239f6a64dd
> printf '' | git hash-object --stdin -w
> # e69de29bb2d1d6434b8b29ae775ad8c2e48c5391
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 blob 0
> # f6ab148ea25f67fab2a5b5f2adb6d4239f6a64dd blob 14
> ```
>
> *Shows:* writing identical content again created no second object. One extra character made a different object, and even an empty file has an object (the listing is sorted by hash).
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: no objects                                        │
│            index: none        working directory: not involved            │
│                                                                          │
│  printf 'Weekend trip\n' | git hash-object --stdin -w                    │
│                                                                          │
│  AFTER     repository: 1 blob  0c090612…                                 │
│            index: none        working directory: unchanged               │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `-w` changes the repository only: one new object for each different content, and none for repeated content. The index and the working directory did not change in any task.

---

### Command introduction — `git cat-file`

```
NAME
  git cat-file — read the content, type, or size of any Git object

SYNTAX
  git cat-file -p <hash>                          pretty-print an object
  git cat-file -t <hash>                          print its type
  git cat-file -s <hash>                          print its size in bytes
  git cat-file -e <hash>                          exit 0 if it exists
  git cat-file --batch-all-objects --batch-check  list every object

OPTIONS
  -p   pretty-print the object contents (human-readable)
  -t   print the object type: blob / tree / commit / tag
  -s   print the object size in bytes
  -e   exit code 0 if the object exists, non-zero if not (for scripts)
  --batch-all-objects --batch-check
       one line per object in the database: <hash> <type> <size>
  <hash> may be the full 40 characters or a unique prefix (4+ characters);
  Git rejects ambiguous prefixes.

WHY
  Objects are zlib-compressed, so cat shows garbage. git cat-file is how
  you read them — and how you prove what Git actually stored.

PRECONDITION
  # Requires: an object that exists in the database.
  # A name that is not an object fails with "fatal: Not a valid object
  #   name <name>".

SCENARIOS
  Real life: opening a sealed jar to read what is inside — or just reading
  its label to see what kind of jar it is and how big.
  Inspect what a blob, tree, or commit contains. Audit the whole database
  with --batch-all-objects. Check existence in a script with -e.

WHAT IT DOES
  Finds the object, decompresses it, and prints the requested view. It
  only reads — it never changes the database, the index, or any ref.
```

> **Try it 5 — `git cat-file`: reading blobs and trees** · about 6 minutes
>
> A small project is stored for you: three blobs (`trip.txt`, `clothes.txt`,
> `gear.txt`) and two trees (`list` and the root). `$TRIP`, `$CLOTHES`,
> `$GEAR`, `$LIST` and `$ROOT` are shell variables that hold their hashes.
> Nothing is staged and no file is on disk. Long output lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there and stores
> those objects. Pasting it again, even from inside `try-it`, starts over. The
> first line clears any date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> TRIP=$(printf 'Weekend trip\n' | git hash-object --stdin -w)
> CLOTHES=$(printf 'jacket\nboots\n' | git hash-object --stdin -w)
> GEAR=$(printf 'tent\nstove\n' | git hash-object --stdin -w)
> LIST=$(printf '100644 blob %s\tclothes.txt\n100644 blob %s\tgear.txt\n' \
>   $CLOTHES $GEAR | git mktree)
> ROOT=$(printf '100644 blob %s\ttrip.txt\n040000 tree %s\tlist\n' \
>   $TRIP $LIST | git mktree)
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — read a blob four ways**
>
> ```bash
> git cat-file -p 0c09
> # Weekend trip
> git cat-file -t 0c09
> # blob
> git cat-file -s 0c09
> # 13
> git cat-file -e 0c09; echo $?
> # 0
> ```
>
> *Shows:* the blob is the 13 bytes `Weekend trip` plus a newline. `-e` prints nothing; its result is the exit code, shown by `echo $?`. Four characters of the hash are enough.
>
> **Task 2 — read the trees and follow the chain**
>
> ```bash
> git cat-file -t $ROOT
> # tree
> git cat-file -s $ROOT
> # 67
> git cat-file -p $ROOT
> # 040000 tree bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20    list
> # 100644 blob 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d    trip.txt
> git cat-file -p $LIST
> # 100644 blob abbd9108edd1ae2abc32801662f40276cf099c7d
> #  clothes.txt
> # 100644 blob d88523f8b557b29082ffda2d194c7221a795af7d    gear.txt
> ```
>
> *Shows:* the root tree lists one blob (`trip.txt`) and one tree (`list`, mode `040000`). `-p` on that tree shows the two blobs inside it: this is how a tree inside a tree is read.
>
> **Task 3 — names that are not objects, and the three areas**
>
> ```bash
> git cat-file -p 1234
> # fatal: Not a valid object name 1234
> git cat-file -e 0000000000000000000000000000000000000001; echo $?
> # 1
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> git ls-files -s
> # (prints nothing: nothing is staged)
> ls
> # (prints nothing: nothing is on disk)
> ```
>
> *Shows:* a name that matches no object is refused (and `-e` reports it with exit code 1). After all this reading the repository holds the same five objects, and the index and the working directory are still empty: `cat-file` changes nothing.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `cat-file` is read-only. Every view it prints (`-p`, `-t`, `-s`, `-e`) describes an object that was already there, and the repository, the index and the working directory were the same before and after.

---

### Command introduction — `git mktree`

```
NAME
  git mktree — build a tree object from a list of entries on stdin

SYNTAX
  printf "<entries>" | git mktree     print the hash of the new tree

INPUT FORMAT — one entry per line:

  <mode> SP <type> SP <hash> TAB <name>\n
   ┬────    ┬────    ┬──────     ┬─────
   │        │        │           └── filename or directory name
   │        │        └───────────── 40-char SHA-1 hash of the object
   │        └────────────────────── "blob" or "tree"
   └─────────────────────────────── permission mode (e.g. 100644)

OPTIONS
  -z          input entries are NUL-terminated instead of newline-terminated
  --missing   allow entries whose objects are not in the database (by
              default every listed object must exist)
  --batch     allow building more than one tree in a single run

WHY
  Blobs hold file contents but not filenames. A tree is what attaches
  names and permissions to blobs, so building one by hand shows exactly
  how a directory is represented. The input is the text form of a tree
  (Part 3); Git stores it in its own binary form.

PRECONDITION
  # Requires: a TAB (not a space) between <hash> and <name>. A space fails
  #   with "fatal: input format error: <the line>".
  # Every hash listed must already exist in the database, or Git fails with
  #   "fatal: entry '<name>' object <hash> is unavailable".

SCENARIOS
  Real life: writing the shelf label that says which title goes with
  which book.
  Learning how directories are stored. Scripts that assemble trees without
  a working directory.

WHAT IT DOES
  Reads the entries, writes a tree object straight into .git/objects/ (no
  -w flag needed), and prints its hash. It does not touch the index or the
  working directory.
```

> **Try it 6 — `git mktree`: from blobs to a tree, and a tree inside a tree** · about 8 minutes
>
> Three blobs are stored for you and no tree exists yet. `$TRIP`, `$CLOTHES`
> and `$GEAR` hold the blobs' hashes. Each task checks the repository to see
> what was added; the index and working directory should never change. Long
> output lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there and stores
> the three blobs. Pasting it again, even from inside `try-it`, starts over.
> The first line clears any date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> TRIP=$(printf 'Weekend trip\n' | git hash-object --stdin -w)
> CLOTHES=$(printf 'jacket\nboots\n' | git hash-object --stdin -w)
> GEAR=$(printf 'tent\nstove\n' | git hash-object --stdin -w)
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — build the `list` tree from two blobs**
>
> ```bash
> LIST=$(printf '100644 blob %s\tclothes.txt\n100644 blob %s\tgear.txt\n' \
>   $CLOTHES $GEAR | git mktree)
> echo $LIST
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20
> git cat-file -p $LIST
> # 100644 blob abbd9108edd1ae2abc32801662f40276cf099c7d
> #  clothes.txt
> # 100644 blob d88523f8b557b29082ffda2d194c7221a795af7d    gear.txt
> git cat-file -s $LIST
> # 75
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> git ls-files -s
> # (prints nothing: the index is untouched)
> ls
> # (prints nothing: the working directory is untouched)
> ```
>
> *Shows:* `git mktree` wrote the tree straight into `.git/objects/` without `-w`, and the tree is 75 bytes. The two blobs were already there; only the tree is new.
>
> **Task 2 — build the root tree: a tree that contains a tree**
>
> ```bash
> ROOT=$(printf '100644 blob %s\ttrip.txt\n040000 tree %s\tlist\n' \
>   $TRIP $LIST | git mktree)
> git cat-file -p $ROOT
> # 040000 tree bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20    list
> # 100644 blob 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d    trip.txt
> git cat-file -s $ROOT
> # 67
> ```
>
> *Shows:* the root tree has one `blob` entry and one `tree` entry (mode `040000`). You typed `trip.txt` first, but Git lists `list` first: it sorts the entries by name.
>
> **Task 3 — an executable file has a different mode**
>
> ```bash
> RUN=$(printf 'echo packing\n' | git hash-object --stdin -w)
> MODES=$(printf '100755 blob %s\tpack.sh\n100644 blob %s\ttrip.txt\n' \
>   $RUN $TRIP | git mktree)
> git cat-file -p $MODES
> # 100755 blob b3b85dac7922399546998b915498cb5961aed673    pack.sh
> # 100644 blob 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d    trip.txt
> ```
>
> *Shows:* the mode is part of the tree entry, not of the blob: `pack.sh` is `100755` (executable) and `trip.txt` is `100644`.
>
> **Task 4 — two names, one blob**
>
> ```bash
> SAME=$(printf '100644 blob %s\ttrip.txt\n100644 blob %s\tcopy.txt\n' \
>   $TRIP $TRIP | git mktree)
> git cat-file -p $SAME
> # 100644 blob 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d    copy.txt
> # 100644 blob 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d    trip.txt
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # 94bf664e5b59cd68cb99b0e5a17f47f449fc3c7d tree 72
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # b3b85dac7922399546998b915498cb5961aed673 blob 13
> # b8f8f9ab68afd921a0b5b3bb048227082c8d6ca0 tree 71
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> ```
>
> *Shows:* a tree can name the same blob twice: two entries, one stored blob. The database now holds four blobs and four trees (the listing is sorted by hash).
>
> **Task 5 — a space instead of a TAB**
>
> ```bash
> printf '100644 blob %s trip.txt\n' $TRIP | git mktree
> # fatal: input format error: 100644 blob
> #  0c090612eaa189ef8df3a5e6b0201672bb5b5a0d trip.txt
> ```
>
> *Shows:* the entry format needs a TAB between the hash and the name; a space is refused and nothing is written.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 3 blobs (trip.txt, clothes.txt, gear.txt)         │
│            index: none        working directory: not involved            │
│                                                                          │
│  printf '100644 blob <h>\tclothes.txt\n…' | git mktree                   │
│                                                                          │
│  AFTER     repository: 3 blobs + tree bb2ff40b… (list)                   │
│            index: none        working directory: unchanged               │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `mktree` adds tree objects to the repository only. Names and modes live in the tree, so the same blob can appear under several names without being stored again, and a tree can contain another tree. The index and the working directory never changed.

---

### Command introduction — `git read-tree`

```
NAME
  git read-tree — load a tree object into the staging area (index)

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
  The index sits between the repository and the working directory. This
  command is the repository-to-index step, on its own: it fills the index
  from a tree object without touching any files on disk.

PRECONDITION
  # Requires: a tree object that exists. A well-formed hash with no such
  #   object fails with "fatal: failed to unpack tree object <hash>"; a
  #   name that is not an object at all fails with "fatal: Not a valid
  #   object name <name>".

SCENARIOS
  Real life: copying one shelf of the filing cabinet into your outbox
  tray, without touching your desk.
  Internal machinery behind git checkout and git merge, which load a
  tree from history into the index. You run it directly here to see that
  half of the operation by itself.

WHAT IT DOES
  Reads the tree object, writes its entries into .git/index (creating the
  file if needed), and stops. Without -u it does NOT touch the working
  directory — no files appear on disk.
```

> **Try it 7 — `git read-tree`: fill the index, not the disk** · about 6 minutes
>
> The same small project as Try it 5 is stored for you (three blobs, the
> `list` tree and the root tree). `$ROOT` and `$LIST` hold the trees' hashes.
> There is no `.git/index` file yet and no file on disk.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there and stores
> the project. Pasting it again, even from inside `try-it`, starts over. The
> first line clears any date override left by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> TRIP=$(printf 'Weekend trip\n' | git hash-object --stdin -w)
> CLOTHES=$(printf 'jacket\nboots\n' | git hash-object --stdin -w)
> GEAR=$(printf 'tent\nstove\n' | git hash-object --stdin -w)
> LIST=$(printf '100644 blob %s\tclothes.txt\n100644 blob %s\tgear.txt\n' \
>   $CLOTHES $GEAR | git mktree)
> ROOT=$(printf '100644 blob %s\ttrip.txt\n040000 tree %s\tlist\n' \
>   $TRIP $LIST | git mktree)
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> ls .git/index 2>/dev/null || echo "no index file yet"
> # no index file yet
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — load the root tree into the index, then check all three areas**
>
> ```bash
> git read-tree $ROOT
> ls .git/index
> # .git/index
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> ls
> # (prints nothing: no file appeared on disk)
> ```
>
> *Shows:* the index file now exists and lists all three files by their full paths (`list/clothes.txt`), each with its blob hash. The repository still holds the same five objects and the working directory is still empty.
>
> **Task 2 — loading another tree replaces the index**
>
> ```bash
> git read-tree $LIST
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0       gear.txt
> git read-tree $ROOT
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> ```
>
> *Shows:* `git read-tree $LIST` replaced the whole index with the `list` tree, so the paths lost their `list/` prefix; loading `$ROOT` again restored them. It does not add to the index, it replaces it.
>
> **Task 3 — things that are not trees**
>
> ```bash
> git read-tree $TRIP
> # fatal: failed to unpack tree object
> #  0c090612eaa189ef8df3a5e6b0201672bb5b5a0d
> git read-tree 0000000000000000000000000000000000000001
> # fatal: failed to unpack tree object
> #  0000000000000000000000000000000000000001
> git read-tree nothere
> # fatal: Not a valid object name nothere
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> ```
>
> *Shows:* a blob, a well-formed hash with no object, and a name that is not a hash all fail, with different messages. The index stays as Task 2 left it.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 3 blobs + trees bb2ff40b… (list), db482f8b… (root)│
│            index: no file yet     working directory: empty               │
│                                                                          │
│  git read-tree $ROOT                                                     │
│                                                                          │
│  AFTER     repository: unchanged                                         │
│            index: list/clothes.txt, list/gear.txt, trip.txt              │
│            working directory: still empty                                │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `read-tree` changes one area only: the index goes from missing to a list of full paths, and each `read-tree` replaces that list as a whole. The repository is unchanged and no file appeared on disk.

---

### Command introduction — `git ls-files`

```
NAME
  git ls-files — list the files in the staging area (index)

SYNTAX
  git ls-files        filenames only
  git ls-files -s     permissions | hash | stage number | filename

OPTIONS
  -s   detailed output. The stage number is 0 for a normal file; 1, 2, and
       3 (base, ours, theirs) appear only during a merge conflict.

WHY
  The index is a binary file you cannot read directly. This command shows
  exactly what is staged, and which blob each staged path points to.

PRECONDITION
  # Requires: a repository. Outside one it fails with "fatal: not a git
  #   repository (or any of the parent directories): .git".

SCENARIOS
  Real life: reading the list on your outbox tray before you send
  anything.
  Check what is staged before committing. Verify that plumbing commands
  such as git read-tree updated the index as expected.

WHAT IT DOES
  Reads .git/index and prints its entries. Read-only.
```

> **Try it 8 — `git ls-files -s`: what the index points at** · about 5 minutes
>
> The same small project, with the root tree already loaded into the index by
> `git read-tree`. The working directory is still empty, which is what makes
> the point of this unit: `git ls-files` reads the index, not the disk.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there, stores the
> project and loads the root tree into the index. Pasting it again, even from
> inside `try-it`, starts over. The first line clears any date override left
> by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> TRIP=$(printf 'Weekend trip\n' | git hash-object --stdin -w)
> CLOTHES=$(printf 'jacket\nboots\n' | git hash-object --stdin -w)
> GEAR=$(printf 'tent\nstove\n' | git hash-object --stdin -w)
> LIST=$(printf '100644 blob %s\tclothes.txt\n100644 blob %s\tgear.txt\n' \
>   $CLOTHES $GEAR | git mktree)
> ROOT=$(printf '100644 blob %s\ttrip.txt\n040000 tree %s\tlist\n' \
>   $TRIP $LIST | git mktree)
> git read-tree $ROOT
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> ls .git/index
> # .git/index
> git ls-files
> # list/clothes.txt
> # list/gear.txt
> # trip.txt
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — names only, then the detail**
>
> ```bash
> git ls-files
> # list/clothes.txt
> # list/gear.txt
> # trip.txt
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> ls
> # (prints nothing: the working directory is still empty)
> ```
>
> *Shows:* `ls-files` lists three paths although there is no file on disk: it reads the index. The detailed view shows mode, blob hash, stage number (`0` for a normal file) and path.
>
> **Task 2 — the index points at the same objects as the trees**
>
> ```bash
> git cat-file -p $LIST
> # 100644 blob abbd9108edd1ae2abc32801662f40276cf099c7d
> #  clothes.txt
> # 100644 blob d88523f8b557b29082ffda2d194c7221a795af7d    gear.txt
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> ```
>
> *Shows:* the blob hashes in the `list` tree are the same ones the index holds for `list/clothes.txt` and `list/gear.txt`: the index is a list of (mode, blob, stage, path), not a copy of the files.
>
> **Task 3 — reading changes nothing**
>
> ```bash
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> ls
> ```
>
> *Shows:* after all the reading the repository still holds five objects, the index is as it was and the working directory is empty.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** the index is a list of (mode, blob, stage, path) entries, not a copy of the files: it lists three paths while the working directory is empty. `ls-files` only reads it.

---

### Command introduction — `git checkout-index`

```
NAME
  git checkout-index — copy files from the staging area to the working
                       directory

SYNTAX
  git checkout-index -a        write every staged file to disk
  git checkout-index -a -f     same, overwriting files that already exist

OPTIONS
  -a   all files — write every file in the staging area to disk
  -f   force: overwrite files that already exist on disk

WHY
  This is the index-to-disk step, on its own. Together with git read-tree
  it shows that every trip between repository and working directory
  passes through the index.

PRECONDITION
  # Requires: a populated index (git ls-files shows entries).
  # Without -f, an existing file is left alone: Git prints
  #   "<file> already exists, no checkout" and exits with status 1.

SCENARIOS
  Real life: laying out the pages from your outbox tray on your desk.
  Internal machinery behind git checkout. Direct use is rare — mainly
  scripts that export a snapshot of the index to disk.

WHAT IT DOES
  Reads entries from .git/index and creates the matching files in the
  working directory. It does NOT change the staging area or the
  repository.
```

> **Try it 9 — `git checkout-index`: index to disk** · about 7 minutes
>
> The same small project, with the root tree loaded into the index and an
> empty working directory. Each task checks the index and the repository too,
> to show that only the working directory changes.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository there, stores the
> project and loads the root tree into the index. Pasting it again, even from
> inside `try-it`, starts over. The first line clears any date override left
> by an earlier lab.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> TRIP=$(printf 'Weekend trip\n' | git hash-object --stdin -w)
> CLOTHES=$(printf 'jacket\nboots\n' | git hash-object --stdin -w)
> GEAR=$(printf 'tent\nstove\n' | git hash-object --stdin -w)
> LIST=$(printf '100644 blob %s\tclothes.txt\n100644 blob %s\tgear.txt\n' \
>   $CLOTHES $GEAR | git mktree)
> ROOT=$(printf '100644 blob %s\ttrip.txt\n040000 tree %s\tlist\n' \
>   $TRIP $LIST | git mktree)
> git read-tree $ROOT
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git ls-files
> # list/clothes.txt
> # list/gear.txt
> # trip.txt
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> ls
> # (prints nothing: the working directory is empty)
> ```
>
> **Task 1 — write the files, then check all three areas**
>
> ```bash
> git checkout-index -a
> ls -R
> # .:
> # list
> # trip.txt
> #
> # ./list:
> # clothes.txt
> # gear.txt
> git ls-files -s
> # 100644 abbd9108edd1ae2abc32801662f40276cf099c7d 0
> #  list/clothes.txt
> # 100644 d88523f8b557b29082ffda2d194c7221a795af7d 0
> #  list/gear.txt
> # 100644 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d 0       trip.txt
> git cat-file --batch-all-objects --batch-check
> # 0c090612eaa189ef8df3a5e6b0201672bb5b5a0d blob 13
> # abbd9108edd1ae2abc32801662f40276cf099c7d blob 13
> # bb2ff40b8c642d3c5baa813758b4f8fa2fb2fc20 tree 75
> # d88523f8b557b29082ffda2d194c7221a795af7d blob 11
> # db482f8b710c5a7c968ba1a3242238d1f5fdf258 tree 67
> ```
>
> *Shows:* the files appeared, and `list/` was created for the files inside it. The index and the repository are exactly as before: only the working directory changed.
>
> **Task 2 — read the files that appeared**
>
> ```bash
> cat trip.txt
> # Weekend trip
> cat list/clothes.txt
> # jacket
> # boots
> cat list/gear.txt
> # tent
> # stove
> ```
>
> *Shows:* the files hold the bytes of the blobs the index pointed at.
>
> **Task 3 — run it again over an edited file, then force**
>
> ```bash
> echo "edited" > list/gear.txt
> git checkout-index -a; echo "exit status: $?"
> # list/clothes.txt already exists, no checkout
> # list/gear.txt already exists, no checkout
> # trip.txt already exists, no checkout
> # exit status: 1
> cat list/gear.txt
> # edited
> git checkout-index -a -f
> cat list/gear.txt
> # tent
> # stove
> ```
>
> *Shows:* without `-f` an existing file is left alone, Git says so and the exit status is 1; `-f` overwrites it with the version from the index.
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 3 blobs + 2 trees                                 │
│            index: list/clothes.txt, list/gear.txt, trip.txt              │
│            working directory: empty                                      │
│                                                                          │
│  git checkout-index -a                                                   │
│                                                                          │
│  AFTER     repository: unchanged     index: unchanged                    │
│            working directory: list/clothes.txt, list/gear.txt, trip.txt  │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Observation:** `checkout-index` changes the working directory only: the index and the repository are as they were. After Try it 7 and Try it 9 the same blobs exist in all three areas.


---

## Part 6 — Walkthrough: Build a Repository by Hand

All steps run inside `src/first-project/`. Nothing here uses `git add`
or `git commit`. After each step, the **Expected** line says what you
should see. The Try it units in Part 5 each showed one command; here the
commands run in order, in one repository.

### Step 1 — Create the project folder

Open a terminal in this demo's folder (the one that holds this README).
Every path below is relative to it. First check that you are in the right
place:

```bash
ls README.md
```

**Expected:** `README.md`. If Git or the shell says there is no such file,
change into this demo's folder first.

```bash
mkdir -p src/first-project && cd src/first-project && git init -b main
```

`git init` was introduced in Part 5. `-b main` names the first branch, so
this step does not depend on any setting of yours. The `&&` chain stops at
the first failure, so a wrong folder cannot leave a stray repository
behind.

**Expected:** Git prints `Initialized empty Git repository in
…/src/first-project/.git/`. From here on you are inside `first-project`.

### Step 2 — Explore the .git folder

```bash
ls -A .git
cat .git/HEAD
find .git/objects -type f
ls .git/index 2>/dev/null || echo "index does not exist yet"
```

**Expected:** the listing shows `HEAD config description hooks info
objects refs` (Git 2.43.0 also listed an empty `branches`). HEAD contains `ref: refs/heads/main`. The `find`
prints nothing — `objects/` holds no objects yet. The last line prints
`index does not exist yet`: the index is created only after the first
staging operation.

### Step 3 — Hash without writing (dry run)

```bash
echo "Hello, git" | git hash-object --stdin
find .git/objects -type f
```

**Expected:** the hash `22f46444d223ec55b7677c6dd212b155fe2a7661`, and
nothing from `find` — no `-w` flag, so nothing was stored.

### Step 4 — Create the first blob object

```bash
echo "Hello, git" | git hash-object --stdin -w
find .git/objects -type f
git cat-file --batch-all-objects --batch-check
```

**Expected:** the same hash as Step 3. `find` now shows one file,
`.git/objects/22/f46444d223ec55b7677c6dd212b155fe2a7661` — the first two
hex characters are the folder, the other 38 the filename. The listing
shows one object: that hash, type `blob`, size `11`.

What just happened inside Git:

```
INPUT:   "Hello, git\n"  (from echo — includes a trailing newline)
          │
          ▼  Git prepends the object header (see Part 3)
FULL:    "blob 11\0Hello, git\n"
          │
          ▼  SHA-1 computed over the full string
HASH:    22f46444d223ec55b7677c6dd212b155fe2a7661
          │
          ▼  compressed with zlib and stored
FILE:    .git/objects/22/f46444d223ec55b7677c6dd212b155fe2a7661
```

### Step 5 — Create a second blob from a file

The file is written one folder up (`src/new-file.txt`), outside the
repository, so the working directory of `first-project` stays empty.

```bash
echo "Second file in git repository" > ../new-file.txt
git hash-object ../new-file.txt -w
git cat-file --batch-all-objects --batch-check
ls -A
```

**Expected:** a new hash, `9d85f911b64dff32d66d462086e8b13207efa4c5`
(different content, different hash). The listing shows two blobs, of
size `11` and `30`. `ls -A` shows only `.git`.

> **Key observation:** the blobs live in `.git/objects/` but the working
> directory is empty. Git's object database and your working directory
> are completely independent — objects can exist in the database without
> appearing on disk.

### Step 6 — Read contents, type, and size

```bash
git cat-file -p 22f4
git cat-file -t 22f4
git cat-file -s 22f4
```

**Expected:** `Hello, git`, then `blob`, then `11` (10 characters plus
the newline). Four or more characters of the hash are enough.

### Step 7 — Verify the object structure

```bash
printf "blob 11\0Hello, git\n" | shasum
```

**Expected:** `22f46444d223ec55b7677c6dd212b155fe2a7661  -` — identical to what
`git hash-object` produced. The header really is part of the hash.

### Step 8 — Build the tree object

Before running `git mktree`, see what it expects. For our two blobs the
input is:

```
┌─────────────────────────────────────────────────────────────────┐
│  TREE INPUT WE ARE BUILDING                                     │
│                                                                 │
│  Line 1:  100644 blob 22f464... [TAB] file1.txt                 │
│  Line 2:  100644 blob 9d85f9... [TAB] file2.txt                 │
│                                                                 │
│  Each line:                                                     │
│    100644       = regular file permission                       │
│    blob         = object type                                   │
│    22f464...    = SHA-1 of the blob (the file's contents)       │
│    [TAB]        = mandatory tab separator                       │
│    file1.txt    = name this blob will have in the directory     │
└─────────────────────────────────────────────────────────────────┘
```

```bash
BLOB1=$(echo "Hello, git" | git hash-object --stdin)
BLOB2=$(git hash-object ../new-file.txt)
echo "Blob 1: $BLOB1"
echo "Blob 2: $BLOB2"

TREE_HASH=$(printf \
  "100644 blob $BLOB1\tfile1.txt\n100644 blob $BLOB2\tfile2.txt\n" \
  | git mktree)
echo "Tree hash: $TREE_HASH"

git cat-file --batch-all-objects --batch-check
```

**Expected:** the two blob hashes from Steps 4 and 5, then the tree hash
`0c23c97834dc9c609ba1f4110a598859d517f892`. The listing shows three
objects: two blobs (`11` and `30` bytes) and one tree. The `\t` in the
`printf` format is the mandatory TAB.

### Step 9 — Inspect the tree

```bash
git cat-file -p $TREE_HASH
git cat-file -t $TREE_HASH
git cat-file -s $TREE_HASH
ls -A
```

**Expected:** two entries, `file1.txt` and `file2.txt`, each with mode
`100644`, type `blob`, and its blob hash. The type is `tree`, the size
`74`. `ls -A` still shows only `.git`.

The object graph after these steps:

```
  Objects in .git/objects/:        What each represents:
  ─────────────────────────────    ─────────────────────────────────────

  [TREE]  $TREE_HASH               root directory of first-project/
    │
    ├── 100644 blob $BLOB1 ──────► [BLOB] "Hello, git\n"
    │          (file1.txt)         raw contents, zlib-compressed
    │
    └── 100644 blob $BLOB2 ──────► [BLOB] "Second file in git repository\n"
               (file2.txt)         raw contents, zlib-compressed

  Working directory (first-project/):  STILL EMPTY
  Staging area (.git/index):           STILL EMPTY (index does not exist yet)
  Repository (.git/objects/):          3 objects — 2 blobs + 1 tree
```

### Step 10 — Load the tree into the staging area

The three areas were introduced in Part 4. Every transition between them is
explicit — nothing moves automatically. `git read-tree` is the
repository-to-index step.

```bash
git read-tree $TREE_HASH
git ls-files
git ls-files -s
ls -A
```

**Expected:** `git ls-files` lists `file1.txt` and `file2.txt`. The
`-s` view shows mode `100644`, each blob hash, stage number `0`, and
the name. `ls -A` still shows only `.git` — `read-tree` updated the
index, not the working directory.

```
┌────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 2 blobs + tree 0c23c97                          │
│            index: does not exist     working directory: empty          │
│                                                                        │
│  git read-tree $TREE_HASH                                              │
│                                                                        │
│  AFTER     repository: unchanged                                       │
│            index: file1.txt, file2.txt   working directory: still empty│
└────────────────────────────────────────────────────────────────────────┘
```

### Step 11 — Write staged files to the working directory

```bash
git checkout-index -a
ls
cat file1.txt
cat file2.txt
git ls-files -s
```

**Expected:** `ls` shows `file1.txt` and `file2.txt`. `cat` prints `Hello,
git` and `Second file in git repository`. The staging area is unchanged.
The files now exist in all three places: working directory, staging
area, and repository.

```
┌────────────────────────────────────────────────────────────────────────┐
│  BEFORE    repository: 2 blobs + tree 0c23c97                          │
│            index: file1.txt, file2.txt   working directory: empty      │
│                                                                        │
│  git checkout-index -a                                                 │
│                                                                        │
│  AFTER     repository: unchanged       index: unchanged                │
│            working directory: file1.txt, file2.txt                     │
└────────────────────────────────────────────────────────────────────────┘
```

### Step 12 — Check git status

```bash
git status
```

> **Black-box command:** `git status` reports how the working directory,
> the index, and the last commit differ. It is used here only to read
> the state you just built; the command is taught in Demo 03.

**Expected:** `On branch main`, `No commits yet`, and under `Changes to be
committed` the two lines `new file:   file1.txt` and `new file:   file2.txt`.

Reading this output:

```
"On branch main"
  HEAD points to refs/heads/main, which does not yet exist
  (no commits have been made — the branch has no history yet)

"No commits yet"
  The staging area has content but no commit object exists in the repo

"Changes to be committed: new file: file1.txt & file2.txt"
  Git sees these files in the staging area (.git/index)
  They are not yet committed — git commit would make them permanent
  Note: git commit has NOT been run yet in this demo
        That is the subject of Demo 05
```

### What we just did manually vs what git add + git commit do

```
Plumbing building blocks:       Porcelain equivalent:
────────────────────────────    ──────────────────────────────────────────
git hash-object file -w    →    } git add file
update .git/index entry    →    }

git write-tree             →    }
git commit-tree            →    } git commit -m "message"
update HEAD / branch       →    }

git read-tree              →    } the same two halves as
git checkout-index -a      →    } git checkout <branch>, done in one command
```

> `git write-tree` and `git commit-tree` are the plumbing commands that
> turn the index into a tree and a commit. They are covered in Demo 04
> and Demo 05. For now: know they exist and that `git commit` does the
> same work internally.

---

## CLI Verification Toolkit

Run these whenever something unexpected happens in a repository. Each check
gives the command, the result you must see, and where to look if it fails
(**Troubleshooting** is the table later in this demo).

```bash
# ─────────────────────────────────────────────────────
# CHECK 1: Is this folder a repository?
# ─────────────────────────────────────────────────────
ls -A .git
# Expected: HEAD config description hooks info objects refs (and more
#   once you have worked in it). "No such file" means no .git/ here.
# If this fails: Troubleshooting row "fatal: not a git repository"

# ─────────────────────────────────────────────────────
# CHECK 2: Which objects exist?
# ─────────────────────────────────────────────────────
git cat-file --batch-all-objects --batch-check
# Expected: one line per object: <hash> <type> <size>
find .git/objects -type f
# Expected: one file per loose object, named .git/objects/<2>/<38>
# If this fails: Troubleshooting rows on "Not a valid object name"

# ─────────────────────────────────────────────────────
# CHECK 3: What is this object?
# ─────────────────────────────────────────────────────
# Expected for -t: blob, tree, commit or tag; for -s: the size in bytes
#   (content only); for -p: the content, readable; for -e: exit code 0
#   if the object exists
git cat-file -t <hash>
git cat-file -s <hash>
git cat-file -p <hash>
git cat-file -e <hash>; echo $?
# If this fails: use at least 4 characters of the hash

# ─────────────────────────────────────────────────────
# CHECK 4: Does Git's hash match the header + content?
# ─────────────────────────────────────────────────────
echo "content" | git hash-object --stdin
printf "blob 8\0content\n" | shasum
# Expected: the same 40 digits twice (8 = length of "content" + newline)
# If this fails: Troubleshooting row "shasum hash differs"

# ─────────────────────────────────────────────────────
# CHECK 5: What is in the index?
# ─────────────────────────────────────────────────────
git ls-files -s
# Expected: mode | blob hash | stage 0 | name for every staged file
# Empty output with no error: nothing is staged (or no index yet)

# ─────────────────────────────────────────────────────
# CHECK 6: Which area holds my files?
# ─────────────────────────────────────────────────────
# working directory: the files on disk; index: the names staged;
#   repository: the objects
ls -A
git ls-files
git cat-file --batch-all-objects --batch-check
# Expected: after Part 6 Step 11 the same two names in the first two
#   lists and two blobs plus one tree in the third
# If this fails: Troubleshooting row "checkout-index writes no files"
```

---

## What You Learned

- ✅ Reproduced the exact hash a real file produces from scratch, by
  hand-assembling the header + content string and piping it through
  `shasum` — proving Git's hashing isn't a black box
- ✅ Read every file and folder inside a real `.git` directory, matched each
  one to what it does, and learned which entries appear only after you use
  the repository
- ✅ Explained why Git stores objects rather than files, and mapped a
  project's files and directories onto blobs and trees, with commits and
  tags on top
- ✅ Read the field-by-field structure of all four object types, including
  how a tree is really stored (a mode, a name and 20 raw hash bytes per
  entry) compared with what `git cat-file -p` prints
- ✅ Created repositories with `git init` and read what it does and does
  not make: an unborn branch named by `-b` or `init.defaultBranch`, no
  object and no index, a safe re-initialization that ignores `-b`, and a
  bare repository next to a normal one
- ✅ Created real blob and tree objects using only plumbing commands
  (`git hash-object`, `git mktree`), with no `git add` or `git commit`
  involved anywhere
- ✅ Checked content-addressed deduplication directly — confirmed that
  identical content produces exactly one stored blob, and that one tree can
  name the same blob twice
- ✅ Named the three areas and, for each command in this demo, which areas
  it reads and which it changes
- ✅ Moved a tree's contents from the repository into the staging area
  and then into the working directory using only `git read-tree` and
  `git checkout-index`, confirming each area is genuinely independent
  and nothing moves between them implicitly

---

## Key Takeaways

1. **`.git/` is the repository — your source files are just a working copy.** Deleting `.git/` destroys all history in that folder, and nothing in the working files can rebuild it (a remote or a backup may still hold a copy). Every other area (working directory, staging area) can be rebuilt from objects in `.git/objects/`; the reverse is not true.

2. **Every Git object is SHA-1 of (type + space + length + null byte + content) — not SHA-1 of the content alone.** The header is mandatory and part of what makes `git hash-object` produce a different result than `shasum` on identical input. Reproduce any hash independently with `printf "blob N\0content\n" | shasum`.

3. **Blobs do not store filenames — trees do.** This separation enables deduplication: two files with identical content share one blob object. The tree stores two entries pointing to the same hash. Storage cost for the duplicate is zero bytes.

4. **Normally, every file transition passes through the staging area.** `git add` does the same work as `git hash-object -w` plus an index update, and `git commit` does the same work as `git write-tree`, `git commit-tree` and a branch-ref update. A few commands can write a working file straight from a commit without touching the index (for example `git restore --source=<commit> --worktree <file>`, taught later in the series), but the everyday path always goes through `.git/index`. Understanding this makes every staging-related error message self-explanatory.

5. **Author and committer are different fields in a commit object.** They are identical for commits made on your own machine, but diverge during rebase (committer = person rebasing), cherry-pick, and patch application via `git am`. Both fields are permanent parts of the commit object and cannot be changed without rewriting history.

6. **`git init` creates an empty skeleton and nothing more, and running it again is safe.** It creates `.git/` with `HEAD`, `config`, `objects/` and `refs/` and points `HEAD` at a branch that does not exist yet (`-b` names it; without it Git uses `init.defaultBranch`, or `master` with a hint). It creates no object, no index and no branch file. On an existing repository it prints `Reinitialized existing Git repository in …`, keeps the objects and ignores `-b`. Shown in Try it 3 (Part 5).

7. **Git stores a database of objects, not your files: a file's contents become a blob, a directory a tree, a snapshot a commit.** An object is named by the hash of its content and is not modified in place; objects point at each other by hash. A directory inside a directory is a tree entry (mode `040000`, type `tree`) that points at another tree, which is why `git ls-files` shows full paths such as `list/gear.txt`. The file's name and mode live in the tree, its path in the chain of trees, and who and when in the commit.

8. **A tree has two formats, and you create it with the text one.** The text format is what `git mktree` takes and `git cat-file -p` prints. Stored on disk, each entry is a mode, a space, the name, a null byte and the blob or tree hash as 20 raw bytes (a directory's mode is written `40000`); the printed and typed text form adds the word `blob` or `tree`, the 40 hex digits and a TAB. The text form is why a space instead of a TAB breaks `mktree`.

9. **Each command touches particular areas: `hash-object -w` and `mktree` change only the repository, `read-tree` changes only the index, `checkout-index` changes only the working directory, and `cat-file` and `ls-files` change nothing.** Nothing moves between the three areas unless a command moves it (Part 5 table).

10. **A fresh `.git/` holds seven entries; more appear as you work.** The `index` appears at the first staging, `COMMIT_EDITMSG` and `logs/` at the first commit, and `ORIG_HEAD`, `packed-refs`, `refs/stash`, the merge files and `FETCH_HEAD` when the matching command runs. Entries this demo does not list are normal.

---

## Quick Commands Reference

Git commands only — syntax lookup. For checking what a repository holds, use
the CLI Verification Toolkit above.

| Part | Command | Description |
|---|---|---|
| 5 | `git init` | Initialize a new empty repository |
| 5 | `git init -b main` | Initialize a repository whose first branch is `main` |
| 5 | `git init <directory>` | Create the directory if needed and initialize a repository inside it |
| 5 | `git init -q` | Initialize without printing anything |
| 5 | `git init --bare <directory>` | Initialize a repository with no working directory |
| 5 | `git init --object-format=sha256 <directory>` | Initialize a repository that names objects with SHA-256 |
| 5 | `git hash-object --stdin` | Hash stdin — no write |
| 5 | `git hash-object --stdin -w` | Hash stdin and write to object db |
| 5 | `git hash-object <file>` | Hash a file — no write |
| 5 | `git hash-object <file> -w` | Hash a file and write to object db |
| 5 | `git cat-file -p <hash>` | Print object contents |
| 5 | `git cat-file -t <hash>` | Print object type |
| 5 | `git cat-file -s <hash>` | Print object size in bytes |
| 5 | `git cat-file -e <hash>` | Check object exists (exit code) |
| 5 | `git cat-file --batch-all-objects --batch-check` | List all objects with type and size |
| 5 | `git mktree` | Create a tree object from stdin |
| 5 | `git read-tree <hash>` | Load a tree into the staging area |
| 5 | `git ls-files` | List files in staging area |
| 5 | `git ls-files -s` | Detailed staging area listing |
| 5 | `git checkout-index -a` | Write all staged files to working directory |
| 5 | `git checkout-index -a -f` | Same, overwriting files that already exist |
| 2, 6 | `git status` | Show working directory, index, and commit state |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `fatal: Not a valid object name` | Hash prefix not long enough or typo | Use at least 4 chars; verify with `git cat-file --batch-all-objects --batch-check` |
| `git mktree` fails with `fatal: input format error: …` | TAB missing before filename | Use `printf` with `\t` — not spaces |
| `git mktree` fails with `fatal: entry '<name>' object <hash> is unavailable` | A hash in the input is not in the object database (a typo, or the blob was never written with `-w`) | Check each hash with `git cat-file -e <hash>`; write a missing blob with `git hash-object <file> -w` |
| `git read-tree <hash>` fails with `fatal: failed to unpack tree object <hash>` | The hash is well-formed but no such tree exists in the database | List the database with `git cat-file --batch-all-objects --batch-check` and use a hash whose type is `tree` |
| `git read-tree <name>` fails with `fatal: Not a valid object name <name>` | The argument is not a hash or a known name | Use a tree hash from `git mktree` or the listing above |
| `checkout-index` writes no files | Staging area empty, or the files already exist | Run `git read-tree <hash>` first; add `-f` to overwrite existing files |
| `checkout-index -a` prints `<file> already exists, no checkout` and exits 1 | The file is on disk already, and `-f` was not given | Add `-f` to overwrite it (this discards the edits on disk) |
| `fatal: not a git repository` | `git init` not run, or you are in the wrong folder | Run `git init` from the project root, or `cd` into the repository (Demo 01, Part 7) |
| `git init` prints `hint: Using 'master' as the name for the initial branch…` | `init.defaultBranch` is not set and no `-b` was given | Run `git init -b main`, or set it once: `git config --global init.defaultBranch main` (Demo 01, Part 9) |
| `warning: re-init: ignored --initial-branch=other` | `git init -b` was run in a folder that already has a repository | Harmless: nothing was renamed. Renaming a branch comes later in the series |
| `ls` does not show `.git` | The name starts with a dot, so it is hidden | Use `ls -A` |
| My `.git/` has entries this demo does not list | Git adds files such as `index` and `logs/` as you work (Part 2 table) | Nothing to fix |
| Second blob has same hash as first | Contents are identical | Git deduplication working — not an error |
| `shasum` hash differs from `git hash-object` | Expected — Git hashes header + content | Use `printf "blob N\0content\n"` piped to shasum to reproduce |

---

## Break-Fix Scenario

The break-fix environment is isolated in `src/break-fix/` with its own
Git repository — separate from the `first-project/` you built during
the walkthrough. This keeps the break-fix from affecting your demo work.

All commands are run manually — this is intentional. The goal is to read
error messages cold and diagnose from them, which is exactly the skill
needed in production.

### Setup

Run this from this demo's folder (the one that holds this README):

```bash
mkdir -p src/break-fix && cd src/break-fix && git init -b main
```

### The broken commands — run each one manually

```bash
# Command 1 — create and store a blob
echo "production config" | git hash-object --stdin -W

# Command 2 — read the type of that blob
HASH=$(echo "production config" | git hash-object --stdin)
git cat-file -T $HASH

# Command 3 — list all objects in the database
git cat-file --all-objects --batch-check
```

For each command:
1. Run it and read the error output carefully
2. Identify what is wrong from the error message alone
3. Fix the command
4. Re-run until it succeeds
5. Only then reveal the answers below

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — `-W` (uppercase W)**

The write flag is lowercase `-w`. Uppercase `-W` is not a valid option.
Git returns ``error: unknown switch `W'`` followed by a usage line. The
object is NOT written to the database.

Fix: `git hash-object --stdin -w`

---

**Error 2 — `git cat-file -T` (uppercase T)**

The type flag is lowercase `-t`. Uppercase `-T` is not a valid option.
Git returns ``error: unknown switch `T'`` followed by a usage line.
Note: because Error 1 means the object was never written, you must fix
Error 1 first — then Error 2 can succeed. Fix both in order.

Fix: `git cat-file -t $HASH`

---

**Error 3 — `--all-objects`**

The correct flag is `--batch-all-objects`. There is no `--all-objects`.
Git returns ``error: unknown option `all-objects'`` followed by a usage
line.

Fix: `git cat-file --batch-all-objects --batch-check`

</details>

### Clean up

When you have finished, remove the folder. It holds only the throwaway
repository:

```bash
cd ../.. && rm -rf src/break-fix
```

---

## Interview Prep

**Q1. You run `git hash-object --stdin` and `shasum` on the same input. They produce different hashes. A colleague says this means Git's hashing is broken. What is actually happening?**
Git prepends an object header before hashing: `type SP length NUL content`. For a blob containing "Hello\n" (6 bytes), Git hashes `blob 6\0Hello\n` — not `Hello\n` alone. `shasum` hashes only the raw content. The inputs differ, so the outputs differ. This is by design: the header encodes the object type and size, making it impossible to confuse a blob, tree, or commit that happen to have identical raw bytes. Verify it yourself: `printf "blob 6\0Hello\n" | shasum` produces the same hash as `git hash-object --stdin`.

**Q2. You `git add` two files with identical contents. A colleague says this wastes double the storage. Are they right?**
No. Git is content-addressed. Both `git add` calls compute the same SHA-1 hash — same content, same header, same hash — and the second call finds the object already in `.git/objects/` and writes nothing. The tree stores two entries with two different filenames both pointing to the same blob hash. Storage cost for the second file is zero bytes. This deduplication is automatic and applies to any number of identical files (Try it 6, Task 4 builds such a tree).

**Q3. A developer says `git add` just "copies files to a staging area." What is more precise?**
`git add` does two things: it does the same work as `git hash-object -w` and creates a blob object in `.git/objects/` (the actual content storage), and it updates `.git/index` (the staging area) with an entry mapping the filename and permissions to that blob's hash. The file is compressed with zlib and stored by hash at this point — not at commit time. `git commit` then does the same work as `git write-tree` (building tree objects from the index; Demo 04) and as `git commit-tree` (wrapping the root tree in a commit object; Demo 05).

**Q4. You run `git read-tree <hash>` but the files do not appear in your working directory. What is happening and what is the next step?**
`git read-tree` loads the tree into the staging area (`.git/index`) only — it does not touch the working directory. This is by design: the staging area and working directory are separate areas. To write the staged files to disk, run `git checkout-index -a`. The `-a` flag writes all staged entries. This two-step sequence mirrors the two halves of what the porcelain `git checkout <branch>` does in one command.

**Q5. A teammate asks where Git keeps a file's name and permissions, since the blob has neither. What do you answer?**
In the tree object that contains the file. A tree entry holds the mode (such as `100644`), the name and the hash of the blob (or of a subtree for a directory). The blob holds only the bytes of the content, which is why two files with the same content and different names share one blob, and why renaming a file creates no new blob. The path `src/app.js` is not stored anywhere as a string: it is the chain root tree → `src` tree → `app.js` entry.

---

## What's Next

**Next: Demo 03 — SHA-1 & Object Storage Deep Dive.**
You took Git's hashing on faith in this demo; Demo 03 verifies all of it.
You reproduce SHA-1 hashes from scratch with only shell tools, decompress
and read raw objects with Python's `zlib`, work through the real
collision probabilities, and then see how Git manages storage at scale —
loose objects, pack files, delta compression, `git gc`, `git fsck`, and
`git verify-pack`. Demo 03 works inside the repository you built here.

Following that: **Demo 04 — Trees, Staging Area & Working Directory**,
then **Demo 05 — Commits & The Three-Area Model**, which complete the
object model before the daily workflow begins in Demo 06.

---

## References

| Topic | Resource |
|---|---|
| Git internals — official book | https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain |
| Git objects — official book | https://git-scm.com/book/en/v2/Git-Internals-Git-Objects |
| Repository layout (`.git/`) | https://git-scm.com/docs/gitrepository-layout |
| git-init | https://git-scm.com/docs/git-init |
| git-hash-object | https://git-scm.com/docs/git-hash-object |
| git-cat-file | https://git-scm.com/docs/git-cat-file |
| git-mktree | https://git-scm.com/docs/git-mktree |
| git-read-tree | https://git-scm.com/docs/git-read-tree |
| git-ls-files | https://git-scm.com/docs/git-ls-files |
| git-checkout-index | https://git-scm.com/docs/git-checkout-index |
| SHA-256 transition plan | https://git-scm.com/docs/hash-function-transition |
| Planned default hash change in Git 3.0 (read 2026-12-30) | https://git-scm.com/docs/BreakingChanges |
| SHA-256 repositories on GitHub, public preview (read 2026-12-30) | https://docs.github.com/en/enterprise-cloud@latest/repositories/creating-and-managing-repositories/about-repositories |

---

## Appendix — Anki Cards

**02-git-internals-object-model-anki.csv:**

```
#deck:git-mastery-labs::Section 1 - Git Foundations & Internals::02-git-internals-object-model
#separator:Comma
#columns:Front,Back,Tags
"You use git hash-object -w to store two different pieces of content, then check the working directory with ls -la. No files appear — only .git/. Yet git cat-file --batch-all-objects --batch-check shows two blobs. How is this possible?","Git's object database (.git/objects/) is completely independent from the working directory. git hash-object -w writes directly to the object database — it does not create any file on disk. Objects can exist in the database without any corresponding file in the working directory.","demo02 internals independence working-dir"
"You run git hash-object --stdin twice on identical input. Same or different hash?","Always the same. SHA-1 is deterministic — same content always produces the same hash. This is the foundation of Git's content-addressed storage.","demo02 internals sha1"
"You pipe identical content into git hash-object --stdin -w three times. How many blob objects are stored in .git/objects/?","One. Same content → same SHA-1 hash → same storage key. git hash-object -w writes the object only if it does not already exist. Git never stores the same content twice.","demo02 internals deduplication"
"What is the four-field structure of every Git object?","type + space + length (bytes as decimal ASCII) + null byte (\0) + content. SHA-1 is computed over the entire string including the header — not just the content.","demo02 internals object-structure"
"Why does 'echo hello | git hash-object --stdin' produce a different hash than 'echo hello | shasum'?","Git prepends the object header ('blob 6\0') before hashing. shasum hashes raw content only. The inputs differ so the outputs differ. Proof: printf 'blob 6\0hello\n' | shasum produces the same hash as git hash-object.","demo02 internals sha1 commands"
"A blob stores file contents. Where is the filename stored?","In the tree object that points to the blob. Each tree entry holds a mode, a name and the blob's hash (the text form printed by git cat-file -p adds the type and a TAB before the name; stored on disk the entry is mode, space, name, null byte, 20 raw hash bytes). Blobs have no name of their own.","demo02 internals blob tree"
"git cat-file has four single-character options. Name them and what each does.","-p: pretty-print contents. -t: print type (blob/tree/commit/tag). -s: print size in bytes. -e: exit 0 if object exists (for scripts).","demo02 commands cat-file"
"Why is .git/objects/ split into 256 subdirectories named 00 through ff?","To prevent filesystem performance problems from too many files in one directory. Git uses first 2 hex chars of SHA-1 as folder name (16×16=256 combinations) and remaining 38 chars as filename.","demo02 internals storage"
"What command lists all objects in the Git database with their hash, type, and size?","git cat-file --batch-all-objects --batch-check — prints one line per object in format: <hash> <type> <size-in-bytes>. No hash argument needed — operates on the entire database.","demo02 commands cat-file batch"
"What is the mandatory separator between the hash and filename in git mktree input?","A TAB character (\t). Format: <mode> SP <type> SP <hash> TAB <name>. Using a space instead of TAB makes mktree fail with 'fatal: input format error'.","demo02 commands mktree format"
"What command loads a tree from the repository into the staging area?","git read-tree <tree-SHA-1> — writes entries into .git/index. Does NOT touch the working directory. Files do not appear on disk until git checkout-index -a is run.","demo02 commands plumbing staging"
"What command writes all files from the staging area into the working directory?","git checkout-index -a — reads .git/index entries and creates the corresponding files on disk. The -a flag means all staged files. Does not change the staging area or repository.","demo02 commands plumbing staging"
"What is the difference between author and committer in a Git commit object?","Author = person who originally wrote the change. Committer = person who applied it to the repository. For your own commits on your own machine they are always identical. They differ in team workflows — covered in detail in Demo 05.","demo02 internals commit author-committer"
"Blobs store file contents as what format on disk?","Compressed binary — Git uses zlib (DEFLATE algorithm) to compress all objects before storing them in .git/objects/. You cannot read them with cat. Use git cat-file -p <hash> to read the decompressed contents.","demo02 internals blob compression"
"You run git add file.txt (creating a blob) but never commit. You then delete file.txt from the working directory. What is the state of the blob in .git/objects/?","The blob stays in .git/objects/ — deleting a file from the working directory never affects the object database — and it is still referenced by the index, because the file is still staged, and git gc prunes only objects that nothing references. Only once the entry leaves the index (for example git rm --cached file.txt) is the blob unreferenced; git gc then prunes it once it is older than gc.pruneExpire (default 2 weeks), and until then it is recoverable if you know the hash: git cat-file -p <hash>. If the file had been committed, the blob would stay reachable through the commit chain. gc and its settings are taught in Demo 03 (which includes a test run) and reachability in Demo 10.","demo02 internals objects gc reachability"
"You delete the .git/ folder from a project. What is lost and what remains?","Everything Git knew in this folder is lost — every commit, every stored object, the staging area, and the branches (a remote or a backup may still hold a copy). Your working files remain on disk but are no longer tracked. .git/ IS the repository; the working directory and staging area can be rebuilt from its objects, but the reverse is not possible.","demo02 internals git-folder repository"
"You run git hash-object --stdin -W (capital W) and Git prints an error. What is wrong and was anything written?","Git flags are case-sensitive, so -W is not a valid option: Git prints error: unknown switch `W' and stops. Nothing was written to the object database. Use lowercase -w to write the object.","demo02 commands hash-object break-fix case-sensitivity"
"git cat-file -T <hash> fails with an unknown switch error. What is the correct flag and what does it print?","-t (lowercase) prints the object type — blob, tree, commit, or tag. Uppercase -T is not a valid option, so Git prints error: unknown switch `T'. The object must also exist in the database, which means the earlier hash-object command needed -w.","demo02 commands cat-file break-fix case-sensitivity"
"git cat-file --all-objects --batch-check fails with an unknown option error. What is the correct command?","git cat-file --batch-all-objects --batch-check — the flag is --batch-all-objects. There is no --all-objects option, so Git prints error: unknown option `all-objects' and stops.","demo02 commands cat-file break-fix batch"
"You run 'git init -b main project' and then look inside. Which of these exist: a branch file, any object, .git/index? What does HEAD say?","None of the three. HEAD says 'ref: refs/heads/main', but main does not exist yet: .git/refs/heads is empty, .git/objects holds no objects, and .git/index does not exist until the first staging operation. The first commit (Demo 05) creates the branch.","demo02 commands init"
"You run 'git init' in a repository that already holds objects, then 'git init -b other'. What do you see and what is lost?","Nothing is lost. Git prints 'Reinitialized existing Git repository in <path>/.git/'. Objects, config and HEAD stay as they were. The -b other option is ignored with 'warning: re-init: ignored --initial-branch=other'.","demo02 commands init"
"'git init' prints a long hint about 'master' and the initial branch name. Why, and how do you avoid it?","init.defaultBranch is not set and no -b was given, so Git falls back to master and says so. Pass -b main, or set it once with git config --global init.defaultBranch main (Demo 01).","demo02 commands init config"
"Three areas: which of hash-object -w, mktree, read-tree, ls-files and checkout-index -a change the repository, the index, or the working directory?","hash-object -w (a blob) and mktree (a tree) change only the repository. read-tree changes only the index. checkout-index -a changes only the working directory. ls-files (and cat-file) only read. Nothing moves between the areas unless a command moves it.","demo02 internals three-areas commands"
"A tree object looks different in 'git cat-file -p' and on disk. What is stored on disk for one entry?","Mode, a space, the name, a null byte and the object hash as 20 raw bytes (a directory's mode is written 40000). cat-file -p and git mktree use a text form instead: mode, the word blob or tree, 40 hex digits, a TAB and the name. The text form is why a space instead of a TAB breaks mktree.","demo02 internals tree format"
"You run 'git init' and list .git/. Which entries are missing that you will see later, and when does each appear?","index appears at the first staging; COMMIT_EDITMSG and logs/ at the first commit; ORIG_HEAD after a command such as reset or merge; packed-refs after git gc; refs/stash after the first stash; MERGE_HEAD and related files during a conflicted merge; FETCH_HEAD and refs/remotes after fetch or clone. A fresh repository has only HEAD, config, description, hooks, info, objects and refs.","demo02 internals git-folder"
"checkout-index -a prints 'file1.txt already exists, no checkout'. What happened, what is the exit status, and how do you overwrite?","The file is already on disk and -f was not given, so Git left it alone and exits with status 1. Add -f (checkout-index -a -f) to overwrite it with the version from the index; that discards the edits on disk.","demo02 commands checkout-index break-fix"
"What is the difference between a bare repository and a normal one created with git init?","A normal repository has a working directory and keeps its seven entries (HEAD, config, description, hooks, info, objects, refs) inside .git/. A bare repository (git init --bare) has no working directory and no .git/ folder: the same seven entries sit directly in the repository folder. It is used for repositories that only receive pushes.","demo02 commands init bare"
"You change the H of 'Hello, git' to h and run shasum. What changes in the hash?","The whole hash changes, not just a digit (avalanche effect): bbc81b42… becomes 60ed7768…. Same input always gives the same 40 digits, whatever the input size. Git's own ID for the text differs again because it hashes a header too.","demo02 internals sha1 avalanche"
"A project has README.md and src/app.js. Which Git objects represent it, and what does each hold?","Two blobs (the bytes of README.md and of app.js), two trees (the root tree lists README.md and src; the src tree lists app.js, with names and modes) and, once committed, one commit pointing at the root tree. File names and modes live in the trees, not in the blobs.","demo02 internals objects blob tree"
"A project has a subdirectory list/ with two files. How does the root tree refer to it, and what does the list tree contain?","The root tree has an entry with mode 040000, type tree, the hash of the list tree and the name list. The list tree holds one blob entry (mode 100644) for each file. A tree inside a tree is how Git stores nested directories, and git ls-files shows full paths such as list/gear.txt.","demo02 internals tree nested"
```

---

## Appendix — Quiz

**02-git-internals-object-model-quiz.md:**

````markdown
# Quiz — Demo 02: Git Internals: The Object Model

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 03.

---

**Q1.** What does an annotated tag object store that a lightweight tag
does not?

- A) The commit hash — only annotated tags reference a commit at all
- B) A tagger, a message, and its own object identity — a lightweight tag is just a ref file pointing directly to the commit
- C) The tree hash of the tagged commit
- D) A list of every file changed since the previous tag

<details>
<summary>Answer</summary>

**B** — An annotated tag is a full Git object: it has a `tagger`, a
message, and its own SHA-1 identity, and it points at the commit via an
`object` field. A lightweight tag has none of that — it's just a file in
`refs/tags/` containing the commit's hash directly.

</details>

---

**Q2.** Immediately after `git init`, what does `.git/HEAD` contain?

- A) The SHA-1 hash of the initial commit
- B) An empty file — HEAD is populated only after the first commit
- C) `ref: refs/heads/main` — a pointer to a branch that does not exist yet
- D) The repository's UUID

<details>
<summary>Answer</summary>

**C** — `.git/HEAD` contains a symbolic reference to a branch
(`ref: refs/heads/main`) from the moment `git init` runs, even though
that branch has no commits yet and `refs/heads/main` doesn't exist as a
file until the first commit is made. HEAD only holds a literal SHA-1
hash directly in detached HEAD state — not in the normal case.

</details>

---

**Q3.** What triggers Git to combine loose objects into a pack file?

- A) `git gc`, and when `git clone` downloads a repository — never as a side effect of creating a loose object itself
- B) Every `git add` automatically packs new objects
- C) Loose objects are packed immediately when created via `git hash-object -w`
- D) Pack files are created only once a repository exceeds 1GB

<details>
<summary>Answer</summary>

**A** — Objects always start as loose objects. Packing happens via
`git gc` (manual or automatic) and when `git clone` downloads a
repository — never as an immediate side effect of `git hash-object -w`
or `git add`, and never gated on a fixed size threshold like 1GB. Small
pushes and fetches leave their objects loose.

</details>

---

**Q4.** What is the practical difference between a "plumbing" and a
"porcelain" Git command?

- A) Plumbing commands are deprecated; porcelain commands replace them
- B) Porcelain commands only work on Linux; plumbing commands are cross-platform
- C) There is no real difference — the terms are interchangeable
- D) Plumbing commands are low-level, script-oriented, raw-output building blocks; porcelain commands are the polished, human-facing commands that do the same work in fewer steps

<details>
<summary>Answer</summary>

**D** — `git hash-object`, `git cat-file`, `git mktree`, and similar are
plumbing: low-level, designed for scripts, raw output. `git add`,
`git commit`, `git push` are porcelain: designed for humans, and doing
internally the same kind of work as the plumbing commands you used
throughout this demo's walkthrough.

</details>

---

**Q5.** When does `.git/index` first get created in a fresh repository?

- A) Immediately when `git init` runs
- B) After the first staging operation — `git add`, or a plumbing equivalent like `git read-tree` — not at `git init`
- C) Only after the first `git commit`
- D) It exists before `git init`, as part of the global Git installation

<details>
<summary>Answer</summary>

**B** — Right after `git init`, `.git/index` does not exist yet — this
was confirmed directly in Step 2 of this demo's walkthrough
(`ls .git/index` reports that it does not exist). It's created the
first time something is staged, whether via `git add` or a plumbing
command like `git read-tree`.

</details>

---

**Q6.** What happens if you delete the `.git/` folder of a project?

- A) All history and stored objects in that folder are lost (a remote or a backup may still hold a copy); the working files remain but are no longer tracked
- B) Nothing — Git rebuilds `.git/` from the working files on the next command
- C) Only the staging area is lost; the commits are kept elsewhere
- D) Git restores `.git/` from a backup in your home directory

<details>
<summary>Answer</summary>

**A** — `.git/` is the repository: every object, every ref, and the
index live inside it. The working directory and staging area can be
rebuilt from the objects in `.git/objects/`, but the objects cannot be
rebuilt from the working files — so deleting `.git/` destroys the
history in that folder; only a copy elsewhere (a remote or a backup) can
bring it back.

</details>

---

**Q7.** `echo "Hello, git" | git hash-object --stdin` and
`echo "Hello, git" | shasum` print different hashes. Why?

- A) `shasum` uses SHA-256 by default
- B) Git adds a random salt to every hash
- C) Git hashes an object header (`blob 11\0`) followed by the content, while `shasum` hashes only the content
- D) Git hashes the filename as well as the content

<details>
<summary>Answer</summary>

**C** — Git computes SHA-1 over `type SP length NUL content`. Reproduce
it by hand with `printf "blob 11\0Hello, git\n" | shasum`, which matches
`git hash-object` exactly. The header is the only difference between the
two inputs.

</details>

---

**Q8.** You add two files with different names but byte-identical
contents. How many blob objects does Git store for them?

- A) Two — one per filename
- B) Two — one per file plus one shared index blob
- C) Zero — blobs are only created when you commit
- D) One — both tree entries point to the same blob hash

<details>
<summary>Answer</summary>

**D** — Blobs are named by their content hash and hold no filename, so
identical content produces one blob. The tree holds two entries — two
filenames — that point to the same blob hash. The second file costs zero
extra storage.

</details>

---

**Q9.** You run `git read-tree <tree-hash>` but no files appear in your
working directory. What is happening?

- A) The command failed silently — check the hash
- B) `git read-tree` only loads the tree into the staging area; `git checkout-index -a` writes the files to disk
- C) The files are hidden inside `.git/objects/` until you commit
- D) `git read-tree` needs the `-w` flag to write files

<details>
<summary>Answer</summary>

**B** — `git read-tree` updates `.git/index` and stops. Writing the
staged files to the working directory is a separate step, done by
`git checkout-index -a`. This two-step sequence mirrors the two halves
of what `git checkout <branch>` does in one command.

</details>

---

**Q10.** On a normal `git commit` on your own machine, how do the author
and committer fields compare — and when do they differ?

- A) They are identical; they differ after operations such as rebase, cherry-pick, or applying a patch with `git am`, where the committer is whoever ran the operation
- B) The author is always the repository owner and the committer is always the person who pushed
- C) They are always different — the author is set at `git add` time and the committer at `git commit` time
- D) They are identical forever — Git has no way for them to differ

<details>
<summary>Answer</summary>

**A** — Author is who wrote the change; committer is who created this
commit object. On your own machine they are the same person. Rebase,
cherry-pick, and `git am` create new commit objects that keep the
original author but record whoever ran the operation as committer.

</details>

---

**Q11.** You run `git init -b main` in a new, empty folder. Which statement describes the repository right after the command?

- A) `.git/refs/heads/main` exists and holds the hash of an empty first commit
- B) `.git/index` exists but is empty
- C) `.git/objects/` already contains the empty tree object
- D) `.git/HEAD` contains `ref: refs/heads/main`, but the branch does not exist yet and there are no objects and no index

<details>
<summary>Answer</summary>

**D** — `git init` creates an empty skeleton. `HEAD` names the branch,
but `.git/refs/heads` is empty, `find .git/objects -type f` prints
nothing, and the index does not exist until the first staging operation.

</details>

---

**Q12.** You run `git init -b other` inside a folder that already holds a repository whose `HEAD` points to `main` and which contains objects. What happens?

- A) Git deletes the repository and creates a new one whose first branch is `other`
- B) Git changes `HEAD` to `ref: refs/heads/other` and keeps the objects
- C) Git prints `Reinitialized existing Git repository in …`, ignores the branch name with a warning, and leaves the objects and `HEAD` alone
- D) Git refuses with a fatal error because a repository already exists

<details>
<summary>Answer</summary>

**C** — Re-running `git init` is safe. It reports that it reinitialized
the repository, warns `re-init: ignored --initial-branch=other`, and
keeps everything that is already there.

</details>

---

**Q13.** Which description matches how one entry of a tree object is **stored** (not how `git cat-file -p` prints it)?

- A) The word `blob`, 40 hex digits, a TAB and the name, as text
- B) A name, a TAB and the file's contents
- C) The mode, a space, the name, a null byte and the object's hash as 20 raw bytes
- D) The file's path from the repository root followed by its permissions

<details>
<summary>Answer</summary>

**C** — A stored entry has no type word and no hex text: it is the mode, a
space, the name, a null byte and 20 raw hash bytes. `cat-file -p` and
`git mktree` use the text form (type word, 40 hex digits, TAB, name),
which is why a space instead of a TAB breaks `mktree`.

</details>

---

**Q14.** After `git read-tree <tree>` and then `git checkout-index -a` in an empty repository, which statement is true?

- A) `read-tree` wrote the files to disk and `checkout-index` filled the index
- B) Both commands changed only the repository
- C) `read-tree` changed the working directory and `checkout-index` changed the index
- D) `read-tree` changed only the index, and `checkout-index` then changed only the working directory

<details>
<summary>Answer</summary>

**D** — `read-tree` copies the tree's entries into the index and leaves the
working directory empty; `checkout-index -a` then writes the staged files
to disk and leaves the index and the repository as they were.

</details>

---

**Q15.** You run `git init` and list `.git/`. You later find `COMMIT_EDITMSG` and a `logs/` folder there. What explains them?

- A) `git init` creates them, but `ls` hides them until the first commit
- B) Git adds them after the first commit: they are not part of a fresh repository's seven entries
- C) They are copied from the global Git configuration
- D) They mean the repository is corrupt

<details>
<summary>Answer</summary>

**B** — A fresh `.git/` holds only `HEAD`, `config`, `description`, `hooks`,
`info`, `objects` and `refs`. `COMMIT_EDITMSG` and `logs/` appear after the
first commit; other entries (`index`, `ORIG_HEAD`, `packed-refs` and more)
appear when the matching command runs.

</details>

---

**Q16.** A project has one `README.md` and one directory `src` containing `app.js`. After it is committed, which objects represent it?

- A) Three blobs: one each for `README.md`, `src` and `app.js`
- B) Two blobs (`README.md`, `app.js`), two trees (root and `src`) and one commit
- C) One commit holding both files and the directory
- D) Two trees and no blobs, because file contents are stored in the trees

<details>
<summary>Answer</summary>

**B** — File contents are blobs (two). Each directory is a tree: the root tree
lists `README.md` and `src`, the `src` tree lists `app.js`. The commit
points at the root tree. Names and modes live in the trees.

</details>

---

**Q17.** In `git mktree` input, which entry describes a subdirectory named `list`?

- A) `040000 tree <hash>`, then a TAB, then `list`
- B) `100644 blob <hash>`, then a TAB, then `list/`
- C) `100755 tree <hash>`, then a space, then `list`
- D) `160000 blob <hash>`, then a TAB, then `list`

<details>
<summary>Answer</summary>

**A** — A directory is a tree entry: mode `040000`, type `tree`, the hash of
the subdirectory's tree, a TAB and the name. The files inside belong to that
subdirectory's own tree, not to the root tree.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (17/17) | Import the Anki cards and move to Demo 03 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````