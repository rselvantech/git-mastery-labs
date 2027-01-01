# Demo 11b — Refs: Names, Storage and the Ref Commands

## Overview

Demos 05 to 11 used refs on every page without stopping to look at
them: a branch is a ref, `HEAD` is a ref, the stash is a ref, and
`ORIG_HEAD` is a ref. Demo 10 showed that a branch is one small file
holding a commit hash, and Demo 11 showed what `HEAD` holds in each
state. This demo stops and looks at the whole store those files belong
to, and answers four questions: which kinds of name does Git keep, where
is each one stored, which names are allowed and which collide, and which
commands read or pack refs without opening files.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1 and 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder, so you can do
any of them, in any order, before or after the walkthrough.

**What this demo covers:**

- The ref store: every kind of name Git keeps (branches, tags, the stash,
  `HEAD`, pseudo-refs such as `ORIG_HEAD`), loose versus packed storage,
  and why a ref holds only its current value
- Where each kind of ref is taught in the series
- Ref names: the rules for a valid name, why `feature` and
  `feature/priority` cannot both exist, and what happens when a branch
  and a tag share a name
- Four ref commands: `git show-ref`, `git for-each-ref`, `git
  symbolic-ref` and `git pack-refs`
- A short version note on the *reftable* backend that newer Git versions
  offer

> The reflog, the history of one ref, is Demo 09, and `ORIG_HEAD` is Demo
> 08. This demo only points at them.

> **Related topics, and where they live.** Tags (lightweight and
> annotated) are taught in Demo 21a; here they are another kind of name.
> Remote-tracking refs under `refs/remotes/` are Demos 17–18, and
> garbage collection and packing in depth are Demo 24 (Demo 03 introduces
> `git gc`).

> **Checkpoint note:** Part 1 covers the kinds of ref and the naming
> rules. A checkpoint after Part 1 marks a natural place to stop and
> resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 10 complete | A branch is a small file under `.git/refs/heads/` | `cat .git/refs/heads/main` shows one hash |
| Demo 11 complete | What `.git/HEAD` holds when attached and when detached | You can say what `cat .git/HEAD` prints in each state |
| Demo 09 complete | The reflog and `refs/stash` | You can say where a ref's history is kept |
| Demo 08 complete | `ORIG_HEAD` is written by `reset` | You can name one command that writes it |
| Demo 05 complete | The ref primer: a name that maps to a hash | You can explain `git update-ref` in one sentence |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 11b uses its own isolated repository — `src/taskflow-refs/`. It
> does not depend on any repo from a previous demo, though its project
> files continue the same `taskflow` app for narrative continuity.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Ref store | Every name Git keeps is a ref: loose files under `.git/refs/`, packed into `.git/packed-refs`, `HEAD` as a symbolic ref, pseudo-refs such as `ORIG_HEAD`; a ref holds the current value only, its reflog the history |
| Ref names | A name is a path under `.git/refs/`: a slash makes a folder, so `feature` and `feature/priority` cannot both exist; a few characters are forbidden; a branch and a tag with one name make a bare name ambiguous |
| Ref commands | `git show-ref`, `git for-each-ref` and `git symbolic-ref` read refs without opening files; `git pack-refs` packs loose refs into `.git/packed-refs` |

---

## Directory Structure

```
11b-refs-names-storage/
├── README.md                        # this file
├── 11b-refs-names-storage-anki.csv  # Anki flashcard deck
├── 11b-refs-names-storage-quiz.md   # standalone quiz
└── src/
    ├── try-it/                      # Try-it labs (created when you run one)
    ├── taskflow-refs/               # isolated repo for this demo
    └── break-fix/                   # Break-Fix (created when run)
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-refs/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demos 08 to 11.*

1. You commit on `main`. Which file changes under `.git/`, and what does
   it contain before and after?

2. What does `cat .git/HEAD` print when `HEAD` is attached to `main`, and
   what does it print when `HEAD` is detached?

3. Which command writes `ORIG_HEAD`, and does it have a reflog?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `.git/refs/heads/main`. It held the old commit's hash and now
holds the new commit's hash; a commit rewrites that one file. This demo
looks at what else lives next to it.

**2.** Attached: `ref: refs/heads/main`. Detached: a bare commit hash.
Committing while attached changes the branch's file; committing while
detached changes `.git/HEAD` itself.

**3.** `git reset` writes it (so do `merge`, `rebase`, `pull` and `stash
push`, but not `commit --amend` or `revert`). `ORIG_HEAD` is a pseudo-ref
with no reflog; Demo 08 covers it.

</details>

---

## Part 1 — What a Ref Is and Where Each Kind Lives

Demo 10 showed one kind of ref, the branch, and called it a file holding
a hash. Git keeps every name that way, and the sections below show the
full set, how it is stored, which names are allowed, and how names can
collide.

> **Real life:** a library's card catalogue. Each card holds a short name
> and one location; the books (commits) stay on the shelves while cards
> are added, renamed or removed. A ref is such a card.

### Anatomy of the ref store — every name Git keeps

A **ref** is a name that points to a commit (or, for `HEAD`, to another
ref). A branch is the most familiar kind, but Git keeps every name the
same way, so the rules below apply to all of them. Demo 05 introduced
refs; this section shows where each kind lives and why.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHERE EACH KIND OF NAME LIVES                                           │
│                                                                          │
│  branch          .git/refs/heads/<name>     one hash                     │
│  tag             .git/refs/tags/<name>      one hash (tag object if      │
│                                             annotated)                   │
│  stash           .git/refs/stash            newest stash commit          │
│  any namespace   .git/refs/<anything>/...  git update-ref makes them     │
│  HEAD            .git/HEAD                  "ref: refs/heads/main",      │
│                                              or a bare hash if detached  │
│  ORIG_HEAD ...   .git/ORIG_HEAD             a bare hash, written by      │
│  (pseudo-refs)                              reset, merge, rebase etc.    │
│                                                                          │
│  All of them: current value only. The history of a ref is its reflog,    │
│  under .git/logs/ (Demo 09).                                             │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Picture** — the same names as a folder tree. Refs hold the current
> value; the files under `logs/` hold each ref's history. Branches, `HEAD`
> and the stash have a reflog file; tags and `ORIG_HEAD` have none.

```
  .git/
  ├─ HEAD                 ref: refs/heads/main   (or a bare hash, detached)
  ├─ ORIG_HEAD            a bare hash; no reflog
  ├─ packed-refs          refs moved here by pack-refs or gc
  ├─ refs/                the refs: one current value each
  │   ├─ heads/<branch>
  │   ├─ tags/<tag>
  │   └─ stash
  └─ logs/                the reflogs: one history file per ref
      ├─ HEAD
      └─ refs/
          ├─ heads/<branch>
          └─ stash        (no file for tags; none for ORIG_HEAD)
```

**A ref and its reflog change in different ways.** Updating a ref
overwrites its one value, while its reflog gains a line. `git stash drop`
shows the reverse on the reflog side: it removes that stash's line, and
`.git/refs/stash` then holds the next-older stash. Dropping the last
stash deletes both `.git/refs/stash` and `.git/logs/refs/stash`. Demo 09
covers the reflog side. A pseudo-ref such as `ORIG_HEAD` has no reflog at
all (Demo 08 lists which commands write it).

> **Try it 1 — every kind of name, and which have a reflog** · about 4 minutes
>
> Branches, tags, `HEAD`, `ORIG_HEAD` and the stash, as plain files. `<h1>`,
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
> echo one > a.txt
> git add a.txt
> git commit -q -m "Add a.txt"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline
> # <h1> Add a.txt
> # <h2> Initial commit
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — branches and tags**
>
> ```bash
> git branch feat
> git tag v1
> git tag -a v2 -m "Release 2"
> find .git/refs -type f | sort
> # .git/refs/heads/feat
> # .git/refs/heads/main
> # .git/refs/tags/v1
> # .git/refs/tags/v2
> cat .git/refs/heads/main .git/refs/tags/v1 .git/refs/tags/v2
> # <h1>
> # <h1>
> # <h3>   <- a different hash: the annotated tag is its own object
> git cat-file -t v1
> # commit
> git cat-file -t v2
> # tag
> ```
>
> *Shows:* a lightweight tag is a file holding the commit hash; an annotated
> tag holds the hash of a tag object that points at the commit.
>
> **Task 2 — HEAD and a pseudo-ref**
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> ls .git/ORIG_HEAD
> # ls: cannot access '.git/ORIG_HEAD': No such file or directory
> git reset -q --soft HEAD
> cat .git/ORIG_HEAD
> # <h1>
> ```
>
> *Shows:* `ORIG_HEAD` does not exist until a command such as `reset` writes
> it; it is one bare hash.
>
> **Task 3 — the stash and the reflog files**
>
> ```bash
> echo two >> a.txt
> git stash -q
> cat .git/refs/stash
> # <h4>
> find .git/logs -type f | sort
> # .git/logs/HEAD
> # .git/logs/refs/heads/feat
> # .git/logs/refs/heads/main
> # .git/logs/refs/stash
> ```
>
> *Shows:* branches, `HEAD` and the stash each have a reflog file; tags and
> `ORIG_HEAD` have none.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

**Why plain files.** Names are what people type; hashes never change, so
something mutable has to map one to the other. A file per name makes a
branch cost one small write, makes an update safe (Git first
creates `<name>.lock`; while that file exists, a second update of the
same ref is refused with `Unable to create '….lock': File exists`),
and lets you inspect any ref with `cat`. The price is many tiny files,
which is why packing exists. Demo 05's ref primer shows a `.lock`
file in action.

**Loose and packed.** A loose ref is one file under `.git/refs/`. A
repository with thousands of refs would have thousands of tiny files, so
Git can **pack** them: it copies the refs into one file,
`.git/packed-refs`, and removes the loose files. `git gc` does this as
its `pack-refs` step; `git pack-refs --all` does only that step (Part 2
introduces it). Reading does not change: Git looks for the loose file
first and falls back to `packed-refs`. Updating is where the two differ.
A later update of a packed ref writes a **loose file again** and leaves
the old line in `packed-refs` alone, so the loose file wins; deleting a
ref removes both. After a `git gc`, a branch you have not touched is
therefore packed, and a branch you have just committed on is loose
again. Nothing is wrong; the two places simply answer for different
refs. Packing and `git gc` in depth: Demo 24.

**Reading refs without opening files.** `git show-ref`, `git
for-each-ref` and `git symbolic-ref` print refs, and `git pack-refs`
packs them. Part 2 introduces each, with a lab, so this section only
uses `find` and `cat`.

### Where each kind of ref is taught

This demo is the map; the lessons live elsewhere. Use the table to find
the demo that teaches the kind of ref you are looking at:

| Kind of ref | Lives in | Taught in |
|---|---|---|
| Branch | `.git/refs/heads/` | Demo 05 (primer), Demo 10 |
| `HEAD` | `.git/HEAD` | Demo 05 (primer), Demo 11 |
| `ORIG_HEAD` and other pseudo-refs | `.git/ORIG_HEAD` | Demo 08 |
| Stash and every reflog | `.git/refs/stash`, `.git/logs/` | Demo 09 |
| Remote-tracking ref | `.git/refs/remotes/` | Demos 17–18 |
| Tag, lightweight and annotated | `.git/refs/tags/` | Demo 21a |
| Packed refs | `.git/packed-refs` | This demo; Demo 24 in depth |

### Ref names — rules and conflicts

A ref name is a path under `.git/refs/`, so two kinds of rule apply: the
rules for a valid path, and the rule that one path cannot be both a file
and a folder.

**Rules for a valid name.** Git checks them whenever you create a branch
or a tag (the checker is `git check-ref-format`):

| A name may not … | Example Git refuses |
|---|---|
| contain a space, `~`, `^`, `:`, `?`, `*`, `[`, `\` or a control character | `my feature`, `a~1` |
| contain `..` or `@{` | `a..b` |
| begin with `-` (it would read as an option) | `-x` (after `--`) |
| begin a component with `.`, or end with `.lock` | `.hidden`, `x.lock` |
| begin or end with `/`, or contain `//` | `feature/` |
| end with `.` | `v1.` |

**A name is a path, so a file cannot also be a folder.**
`feature/priority` is the file `priority` inside the folder `feature`. A
branch named `feature` would have to be a *file* at the path of that
folder, so Git refuses it while `feature/priority` exists, and refuses
`feature/priority/urgent` while `feature/priority` is a file. The error
says `cannot lock ref` because creating a ref begins by locking its path,
and the conflicting name stops it there. Deleting the last branch under
`feature/` removes the folder, so `feature` is free again.

**Tags.** A branch name moves forward with every commit; a *tag* is a
name that stays on one commit. A *lightweight* tag is a ref holding the
commit's hash, exactly like a branch file. An *annotated* tag is a ref
holding the hash of a separate *tag object* (its own message, author and
date) that in turn points at the commit. Demo 21a teaches creating,
listing and verifying tags, and Demo 05 shows a tag object built by hand;
this demo only uses tags as another kind of name.

**One name, two kinds of ref.** A branch and a tag may both be called
`same`: they live in different folders (`refs/heads/` and `refs/tags/`),
so nothing blocks it. A bare `same` is then ambiguous and Git warns
`refname 'same' is ambiguous`. Git resolves a bare name by a fixed search
order (`.git/<name>`, `refs/<name>`, `refs/tags/<name>`,
`refs/heads/<name>`, `refs/remotes/<name>`), so `git rev-parse same`
finds the tag first, while `git switch same` looks only at branches.
Avoid the situation. The full name, `refs/heads/same` or `refs/tags/same`,
is never ambiguous.

> **Try it 2 — ref names: rules and conflicts** · about 5 minutes
>
> Which names Git refuses, and why `feature` and `feature/priority` cannot
> both exist. `git switch -c <name>` (Part 2) creates a branch and moves to
> it. `<h1>`, `<h2>` stand for hashes (yours differ): the same label means
> the same commit. Long output lines are wrapped.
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
> **Task 1 — names Git rejects**
>
> ```bash
> git branch 'my feature'
> # fatal: 'my feature' is not a valid branch name
> # hint: See 'git help check-ref-format'
> # hint: Disable this message with "git config set advice.refSyntax false"
> git branch 'a..b'
> # fatal: 'a..b' is not a valid branch name
> # hint: See 'git help check-ref-format'
> # hint: Disable this message with "git config set advice.refSyntax false"
> git branch 'x.lock'
> # fatal: 'x.lock' is not a valid branch name
> # hint: See 'git help check-ref-format'
> # hint: Disable this message with "git config set advice.refSyntax false"
> git branch '.hidden'
> # fatal: '.hidden' is not a valid branch name
> # hint: See 'git help check-ref-format'
> # hint: Disable this message with "git config set advice.refSyntax false"
> git branch 'feature/'
> # fatal: 'feature/' is not a valid branch name
> # hint: See 'git help check-ref-format'
> # hint: Disable this message with "git config set advice.refSyntax false"
> ```
>
> *Shows:* a name may not contain a space or `..`, end in `.lock`, begin a
> component with `.`, or end with `/`. (Git 2.43.0 printed only the
> `fatal:` line, with no `hint:` lines.)
>
> **Task 2 — a slash makes a folder**
>
> ```bash
> git branch feature/priority
> ls .git/refs/heads
> # feature
> # main
> ls .git/refs/heads/feature
> # priority
> ```
>
> *Shows:* `feature/priority` is the file `priority` inside the folder
> `feature`.
>
> **Task 3 — a folder and a file cannot share a name**
>
> ```bash
> git branch feature
> # fatal: cannot lock ref 'refs/heads/feature': 'refs/heads/feature/priority'
> #   exists; cannot create 'refs/heads/feature'
> git branch feature/priority/urgent
> # fatal: cannot lock ref 'refs/heads/feature/priority/urgent':
> #   'refs/heads/feature/priority' exists; cannot create
> #   'refs/heads/feature/priority/urgent'
> git branch -d feature/priority
> # Deleted branch feature/priority (was <h1>).
> git branch feature
> git branch feature/other
> # fatal: cannot lock ref 'refs/heads/feature/other': 'refs/heads/feature'
> #   exists; cannot create 'refs/heads/feature/other'
> ```
>
> *Shows:* `feature` cannot be a file while `feature/priority` needs it to
> be a folder, and the reverse.
>
> **Task 4 — one name, a branch and a tag**
>
> ```bash
> git commit -q --allow-empty -m "Second commit"
> git branch same
> git tag same HEAD~1
> find .git/refs -name same | sort
> # .git/refs/heads/same
> # .git/refs/tags/same
> git rev-parse same
> # warning: refname 'same' is ambiguous.
> # <h1>   <- the tag
> git rev-parse refs/heads/same refs/tags/same
> # <h2>   <- the branch
> # <h1>   <- the tag
> git switch -q same
> # warning: refname 'same' is ambiguous.
> git branch
> #   feature
> #   main
> # * same
> ```
>
> *Shows:* a bare `same` is ambiguous: `rev-parse` picks the tag, `switch`
> picks the branch; a full name is never ambiguous.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

**Version note — a different ref backend.** Everything above is the
*files* backend. Git 2.45 added a second backend, *reftable* (`git init
--ref-format=reftable`): refs and reflogs live together in binary tables
under `.git/reftable/`, an update to several refs is all-or-nothing, and
there is no file per ref (`.git/HEAD` becomes a stub and `.git/refs/heads`
a plain file). The option works on Git 2.56.1, the version of this series. The
commands in this demo behave the same on either backend; only reading
refs with `cat` and `find` is specific to the files backend, which is
still the default.

> **Checkpoint:** Part 1 covers the kinds of ref, where each lives, and
> the naming rules — you can stop here and resume at Part 2 without
> losing anything. Part 2 introduces the four ref commands, Part 3 is the
> walkthrough, Part 4 the decision guide.

---

## Part 2 — Command Introductions

Four commands are the subject of this demo: `git show-ref`, `git
for-each-ref`, `git symbolic-ref` and `git pack-refs`. The first three
read refs and the last one packs them. Two more commands appear only to
set up the examples: `git tag v1` creates a lightweight tag and `git tag
-a v2 -m "…"` an annotated one at the current commit; both are taught in
Demo 21a. Blocks that say *starting state* name the repository they run
in; the walkthrough in Part 3 reproduces its own hashes.

### Command introduction — `git show-ref`

```
NAME
  git show-ref — list refs and the hashes they hold

SYNTAX
  git show-ref                       every ref under refs/ (HEAD excluded)
  git show-ref --heads | --tags      only branches, or only tags
  git show-ref -d                    also the commit an annotated tag
                                     points at (a line ending in ^{})
  git show-ref <pattern>             only refs whose name ends with it
  git show-ref --head                also list HEAD

OPTIONS
  --heads, --tags     limit the list to refs/heads/ or refs/tags/
  -d, --dereference   add one ^{} line per annotated tag
  --head              include HEAD in the list

WHY
  cat and find work only on loose files and miss packed refs. show-ref
  reads loose and packed refs together and prints one line per ref.

PRECONDITION
  # Run inside a repository
  # Exit status is 1 when nothing matches, so a script can test for a ref

SCENARIOS
  Real life: you ask the librarian for a catalogue of every bookmark and
  the page each one marks.
  What does every branch and tag point at?
    git show-ref
  Does a tag called v1 exist?
    git show-ref v1 || echo "no such ref"

WHAT IT DOES
  Read-only. Reads refs/ and packed-refs, prints "<hash> <name>" for each
  ref in name order, and changes nothing.
```

> **Try it 3 — `git show-ref`: list refs and hashes** · about 3 minutes
>
> A branch, a lightweight tag and an annotated tag. `<h1>`, `<h2>` stand for
> hashes (yours differ): the same label means the same commit.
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
> git branch feat
> git tag v1
> git tag -a v2 -m "Release 2"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> #   feat
> # * main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — list everything**
>
> ```bash
> git show-ref
> # <h1> refs/heads/feat
> # <h1> refs/heads/main
> # <h1> refs/tags/v1
> # <h2> refs/tags/v2
> ```
>
> *Shows:* loose and packed refs appear in one list; `HEAD` does not.
>
> **Task 2 — only branches, or tags with their commits**
>
> ```bash
> git show-ref --heads
> # <h1> refs/heads/feat
> # <h1> refs/heads/main
> git show-ref --tags -d
> # <h1> refs/tags/v1
> # <h2> refs/tags/v2
> # <h1> refs/tags/v2^{}
> ```
>
> *Shows:* `-d` adds the commit an annotated tag points at, on a line ending
> in `^{}`.
>
> **Task 3 — filter by name, and the exit code**
>
> ```bash
> git show-ref v1
> # <h1> refs/tags/v1
> git show-ref nothing-here
> echo $?
> # 1
> ```
>
> *Shows:* no match prints nothing and exits with 1.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git for-each-ref`

```
NAME
  git for-each-ref — print refs in a format you choose

SYNTAX
  git for-each-ref [--format=<format>] [--sort=<key>] [--count=<n>]
                   [<pattern>...]

OPTIONS
  --format=<format>   text printed per ref; %(field) is replaced, for
                      example %(refname), %(refname:short), %(objectname),
                      %(objectname:short), %(objecttype), %(subject)
  --sort=<key>        order by a field; a leading - reverses the order
  --count=<n>         stop after n refs
  <pattern>           limit to refs under a prefix, such as refs/heads

WHY
  show-ref prints a fixed layout. for-each-ref prints the columns you ask
  for, including facts about the object a ref points at (its type, the
  commit subject), which is why scripts prefer it.

PRECONDITION
  # Run inside a repository
  # Without a pattern, every ref under refs/ is listed

SCENARIOS
  Real life: the same catalogue, but you choose the columns.
  Short branch names with the subject of their newest commit:
    git for-each-ref --format='%(refname:short) %(subject)' refs/heads
  Which tags are annotated (type tag) and which are not (type commit)?
    git for-each-ref --format='%(refname:short) %(objecttype)' refs/tags

WHAT IT DOES
  Read-only. Walks the refs in name order, fills in the format for each,
  and prints one line.
```

> **Try it 4 — `git for-each-ref`: choose the columns** · about 3 minutes
>
> The same refs as the previous Try it.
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
> git branch feat
> git tag v1
> git tag -a v2 -m "Release 2"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch
> #   feat
> # * main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — names only**
>
> ```bash
> git for-each-ref --format='%(refname)'
> # refs/heads/feat
> # refs/heads/main
> # refs/tags/v1
> # refs/tags/v2
> ```
>
> *Shows:* one ref name per line, in name order.
>
> **Task 2 — names and object types**
>
> ```bash
> git for-each-ref --format='%(refname:short) %(objecttype)' refs/tags
> # v1 commit
> # v2 tag
> ```
>
> *Shows:* `v1` is a `commit`; `v2` is a `tag` object.
>
> **Task 3 — a pattern and more fields**
>
> ```bash
> git for-each-ref --format='%(refname:short) %(subject)' refs/heads
> # feat Add list() method
> # main Add list() method
> ```
>
> *Shows:* the pattern limits the list; `%(...)` fields choose the columns.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git symbolic-ref`

```
NAME
  git symbolic-ref — read (or set) the ref a symbolic ref points at

SYNTAX
  git symbolic-ref HEAD              print the ref HEAD points at
  git symbolic-ref --short HEAD      the same, without the refs/heads/ prefix
  git symbolic-ref -q HEAD           stay quiet when HEAD is detached
  git symbolic-ref HEAD <ref>        set HEAD (this changes the repository)

OPTIONS
  --short   shorten the printed name (refs/heads/main becomes main)
  -q        print no error when the name is not a symbolic ref

WHY
  HEAD normally holds the name of a branch, not a hash. This command asks
  which branch, and its exit status tells a script whether HEAD is
  attached to one.

PRECONDITION
  # With HEAD detached, .git/HEAD holds a bare hash (Demo 11). The command
  #   then stops with "fatal: ref HEAD is not a symbolic ref" and exit
  #   status 128; with -q it prints nothing and exits with 1
  # This demo only reads; the two-argument form rewrites HEAD

SCENARIOS
  Real life: you ask which shelf the "current book" card points at, and
  the answer is a shelf, not a book.
  Which branch am I on, as a script would ask?
    git symbolic-ref --short HEAD
  Am I on a branch at all?
    git symbolic-ref -q HEAD >/dev/null && echo "on a branch"

WHAT IT DOES
  Read-only in the one-argument form. Reads .git/HEAD; when the file
  holds "ref: <name>" it prints the name, and otherwise it fails.
```

> **Try it 5 — `git symbolic-ref`: what HEAD points at** · about 3 minutes
>
> Attached and detached `HEAD`. `git switch --detach` (Demo 11) puts `HEAD`
> on a commit instead of a branch; here it only shows what `symbolic-ref`
> prints then.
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
> **Task 1 — read the branch HEAD names**
>
> ```bash
> git symbolic-ref HEAD
> # refs/heads/main
> git symbolic-ref --short HEAD
> # main
> ```
>
> *Shows:* `HEAD` points at a ref, not at a commit.
>
> **Task 2 — detach HEAD and ask again**
>
> ```bash
> git switch -q --detach
> git symbolic-ref HEAD
> # fatal: ref HEAD is not a symbolic ref
> echo $?
> # 128
> git symbolic-ref -q HEAD
> echo $?
> # 1
> ```
>
> *Shows:* a detached `HEAD` is a bare hash, so the command fails; `-q`
> keeps it quiet.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git pack-refs`

```
NAME
  git pack-refs — move loose refs into .git/packed-refs

SYNTAX
  git pack-refs --all                pack every ref
  git pack-refs                      pack tags only

OPTIONS
  --all        also pack branch tips; without it only tags are packed
  --no-prune   keep the loose files after packing

WHY
  Thousands of refs would mean thousands of tiny files. One packed file is
  cheaper to store and to read. You rarely run this yourself: git gc runs
  it as one of its steps.

PRECONDITION
  # Run inside a repository
  # Safe to repeat: packing a ref that is already packed changes nothing

SCENARIOS
  Real life: you move loose index cards into one binder. A name is looked
  up in the loose cards first, and in the binder if no card exists.
  Pack everything, then look inside:
    git pack-refs --all
    cat .git/packed-refs

WHAT IT DOES
  Writes .git/packed-refs: a header line, then "<hash> <name>" per ref,
  with a "^<hash>" line after each annotated tag for the commit it points
  at. Then removes the loose files. A later update of a ref writes a loose
  file again, and the loose file wins.
```

> **Picture** — `git pack-refs --all` as a picture: where the four refs of the example live before and after (`c1` and `c2` stand for commit hashes).

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE  loose files (one per ref)        .git/packed-refs               │
│          heads/feat   c1               (no such file)                    │
│          heads/main   c1                                                 │
│          tags/v1      c1                                                 │
│          tags/v2      c2                                                 │
│                                                                          │
│  git pack-refs --all                                                     │
│                                                                          │
│  AFTER   loose files: none                  one line per ref:            │
│                                             feat, main, v1, v2           │
│                                             under v2 a "^c1" line        │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Picture** — a packed ref that is updated and then deleted: the loose file wins, and a delete removes both (`c1` is the old commit, `c3` the new one).

```
┌──────────────────────────────────────────────────────────────────────────┐
│  BEFORE  packed-refs: feat c1          loose: none                       │
│                                                                          │
│  git commit -q -m "third" --allow-empty          (on feat)               │
│                                                                          │
│  AFTER   packed-refs: feat c1 (old line)   loose: heads/feat c3          │
│          git show-ref reports c3: the loose file wins                    │
│                                                                          │
│  git branch -D feat                                                      │
│                                                                          │
│  NOW     packed-refs: no feat line              loose: none              │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Try it 6 — `git pack-refs`: loose and packed refs** · about 5 minutes
>
> Packing, reading a packed ref, and what a later update does. `<h1>`,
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
> git commit -q --allow-empty -m "Add list() method"
> git branch feat
> git tag v1
> git tag -a v2 -m "Release 2"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> find .git/refs -type f | sort
> # .git/refs/heads/feat
> # .git/refs/heads/main
> # .git/refs/tags/v1
> # .git/refs/tags/v2
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — pack every ref**
>
> ```bash
> git pack-refs --all
> find .git/refs -type f | sort
> # (prints nothing: no loose files are left)
> cat .git/packed-refs
> # # pack-refs with: peeled fully-peeled sorted
> # <h1> refs/heads/feat
> # <h1> refs/heads/main
> # <h1> refs/tags/v1
> # <h2> refs/tags/v2
> # ^<h1>   <- the commit the annotated tag points at
> git show-ref --heads
> # <h1> refs/heads/feat
> # <h1> refs/heads/main
> ```
>
> *Shows:* the files are gone, the values live in `packed-refs`, and reading
> still works.
>
> **Task 2 — update a packed branch**
>
> ```bash
> git switch -q feat
> git commit -q --allow-empty -m "Work on feat"
> find .git/refs -type f | sort
> # .git/refs/heads/feat
> git show-ref --heads
> # <h3> refs/heads/feat
> # <h1> refs/heads/main
> grep refs/heads/feat .git/packed-refs
> # <h1> refs/heads/feat   <- the old line is still there, but ignored
> ```
>
> *Shows:* the update wrote a new loose file; the loose file wins over the
> old packed line.
>
> **Task 3 — delete a packed branch**
>
> ```bash
> git switch -q main
> git branch -D feat
> # Deleted branch feat (was <h3>).
> grep -c refs/heads/feat .git/packed-refs
> # 0
> ```
>
> *Shows:* deleting removes the name from `packed-refs` too.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

---

## Part 3 — Walkthrough: Refs in `taskflow-refs`

### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/11b-refs-names-storage/src
mkdir taskflow-refs && cd taskflow-refs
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
…/taskflow-refs/.git/`. The commit prints `[main (root-commit) 36c970b]
Initial project structure` (2 files changed, 11 insertions). `git log
--oneline` lists `36c970b Initial project structure`.

> **Black-box command:** `git init -b main` creates an empty repository
> whose first branch is named `main`. It is used here only to get one;
> the command is taught in Demo 02.

### Step 2 — List every ref, and find the files behind them

```bash
git branch feature/priority
git tag v1
git show-ref
find .git/refs -type f
```

**Expected:** `git show-ref` prints three lines, all with the hash
`36c970be3563abe30f9596dd29d6bf96ba20414d`: `refs/heads/feature/priority`,
`refs/heads/main` and `refs/tags/v1`. `find` lists three files:
`.git/refs/heads/feature/priority`, `.git/refs/heads/main` and
`.git/refs/tags/v1`. One name, one file.

> **Black-box command:** `git tag v1` creates a lightweight tag, a name
> for the current commit that never moves. It is taught in Demo 21a.

### Step 3 — Add an annotated tag and see the extra line

```bash
git tag -a v2 -m "Second tag"
git show-ref -d
git for-each-ref --format='%(refname:short) %(objecttype)'
```

**Expected:** `git show-ref -d` prints the four refs and one more line,
`36c970b… refs/tags/v2^{}`, the commit that the annotated tag points at.
`v2` itself holds a different hash (`db25d70…`), the tag object.
`for-each-ref` prints `feature/priority commit`, `main commit`, `v1
commit` and `v2 tag`: the object type shows why `v2` differs.

### Step 4 — Meet the naming rules

```bash
git branch 'my feature'
git branch feature
```

**Expected:** the first command stops with `fatal: 'my feature' is not a
valid branch name`, followed by two `hint:` lines (Git 2.56.1 points to
`git help check-ref-format`; Git 2.43.0 printed none).
The second stops with `fatal: cannot lock ref
'refs/heads/feature': 'refs/heads/feature/priority' exists; cannot create
'refs/heads/feature'`. Both exit with status 128 and change nothing.

### Step 5 — Give a branch and a tag the same name

```bash
git branch v1
git rev-parse v1
git rev-parse refs/heads/v1 refs/tags/v1
git branch -d v1
```

**Expected:** `git rev-parse v1` prints `warning: refname 'v1' is
ambiguous.` and a hash. The full names print two hashes, both
`36c970b…`, because the branch and the tag happen to be on the same
commit here. `git branch -d v1` prints `Deleted branch v1 (was 36c970b).`

### Step 6 — Read what `HEAD` names

```bash
cat .git/HEAD
git symbolic-ref HEAD
git symbolic-ref --short HEAD
```

**Expected:** `ref: refs/heads/main`, then `refs/heads/main`, then
`main`. `HEAD` is the one ref that holds another ref's name.

### Step 7 — Detach `HEAD` and ask again

```bash
git switch --detach
cat .git/HEAD
git symbolic-ref HEAD
echo $?
git symbolic-ref -q HEAD
echo $?
git switch main
```

**Expected:** `cat .git/HEAD` prints the bare hash
`36c970be3563abe30f9596dd29d6bf96ba20414d`. `git symbolic-ref HEAD` fails
with `fatal: ref HEAD is not a symbolic ref` and status 128; with `-q`
it prints nothing and the status is 1. `git switch main` re-attaches
`HEAD`.

### Step 8 — Pack the refs

```bash
git pack-refs --all
find .git/refs -type f
cat .git/packed-refs
git show-ref
```

**Expected:** `find` prints nothing: every loose file is gone.
`.git/packed-refs` starts with the header `# pack-refs with: peeled
fully-peeled sorted` and holds one line per ref, plus a `^36c970b…` line
under `v2` that names the commit the annotated tag points at. `git
show-ref` prints the same four refs as before; reading did not change.

### Step 9 — Update a packed ref

```bash
git switch feature/priority
git commit --allow-empty -m "Work on priority"
find .git/refs -type f
git show-ref
cat .git/packed-refs
```

**Expected:** `find` lists one file, `.git/refs/heads/feature/priority`:
the update wrote a loose file again. `git show-ref` shows
`feature/priority` at the new commit (`d9aee4e…`) and the other refs
unchanged, because the loose file wins. `.git/packed-refs` still holds
the old `feature/priority` line, which is now ignored.

> **Checkpoint:** all nine steps done: the refs were listed, named,
> detached, packed and updated, and `HEAD` is attached again.

---

## Part 4 — Decision Guide: Which Ref Command Do You Need?

| Question | Command | Why this one |
|---|---|---|
| Which refs exist, and what does each point at? | `git show-ref` (fixed layout) or `git for-each-ref --format=…` (your columns) | Reads loose and packed refs together |
| Which commit does an annotated tag point at? | `git show-ref -d` | Adds the `^{}` line with the commit |
| Which kind of object does each ref hold? | `git for-each-ref --format='%(refname:short) %(objecttype)'` | `commit` for a branch or lightweight tag, `tag` for an annotated tag |
| Which branch is `HEAD` on, for a script? | `git symbolic-ref --short HEAD` | Fails with status 128 when `HEAD` is detached |
| Is `HEAD` attached or detached, for a script? | `git symbolic-ref -q HEAD` | Prints nothing and exits 1 when detached, exits 0 when attached |
| Where is a ref's value stored? | `cat .git/refs/heads/<name>`, then `.git/packed-refs` | A packed ref has no loose file; `git rev-parse <name>` works either way |
| Too many loose ref files? | `git pack-refs --all` (or `git gc`) | Moves them into one file; a later update writes a loose file again |
| A new branch or tag name is refused | See "Ref names" in Part 1 | A name is a path: forbidden characters and file-versus-folder conflicts |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# READ AND PACK REFS
# ─────────────────────────────────────────────────────
git show-ref [--heads|--tags] [-d]        # refs and hashes, loose + packed
git for-each-ref --format='%(refname:short) %(objecttype)'   # your columns
git symbolic-ref --short HEAD             # branch HEAD is on (fails if detached)
git symbolic-ref -q HEAD                  # attached: prints it; detached: exit 1
git pack-refs --all                       # loose refs -> .git/packed-refs

# ─────────────────────────────────────────────────────
# LOOK AT THE FILES BEHIND THE NAMES
# ─────────────────────────────────────────────────────
cat .git/HEAD                             # ref: refs/heads/<branch>, or a hash
find .git/refs -type f                    # every loose ref
cat .git/packed-refs                      # every packed ref
```

---

## What You Learned

- ✅ Listed every ref with `git show-ref` and found the file behind each
  one with `find .git/refs -type f`
- ✅ Saw an annotated tag differ from a lightweight one: its own hash, its
  `^{}` line and the object type `tag`
- ✅ Saw which ref names Git refuses, why `feature` and `feature/priority`
  cannot both exist, and how a branch and a tag with one name collide
- ✅ Read refs with `git show-ref`, `git for-each-ref` and `git
  symbolic-ref`, and watched `git pack-refs` move refs into one file and
  a later update write a loose file again
- ✅ Compared an attached and a detached `HEAD` with `cat .git/HEAD` and
  `git symbolic-ref`

---

## Key Takeaways

1. **Every name is a ref, and each kind lives in its own place.** Branches are `.git/refs/heads/<name>`, tags `.git/refs/tags/<name>`, the stash `.git/refs/stash`, `HEAD` is `.git/HEAD`, and pseudo-refs such as `ORIG_HEAD` sit directly in `.git/`. A ref holds its **current** value only; where it pointed before is its reflog under `.git/logs/` (Demo 09). See Part 3, Steps 2 and 3.

2. **Refs are loose files first and packed later.** `git gc` and `git pack-refs --all` move them into `.git/packed-refs`; reading looks at the loose file first and falls back to the packed one; a later update writes a loose file again, and the loose file wins over the old packed line. See Part 3, Steps 8 and 9.

3. **A ref name is a path, so names follow path rules.** `feature/priority` is a file inside the folder `feature`, so `feature` and `feature/priority` cannot both exist (`cannot lock ref`); a space, `..`, `~` or a `.lock` ending is refused; and a branch and a tag with one name make the bare name ambiguous. In Try it 2, `git rev-parse` finds the tag and `git switch` takes the branch.

4. **Four commands read or pack refs without opening files.** `git show-ref` and `git for-each-ref` list refs (the second with columns you choose), `git symbolic-ref HEAD` names the branch `HEAD` is on and fails with status 128 when `HEAD` is detached, and `git pack-refs --all` moves loose refs into `.git/packed-refs`, where a later update writes a loose file that wins over the packed line. See Try it 3 to 6 in Part 2.

5. **`HEAD` is the one ref that names another ref.** Attached, `.git/HEAD` holds `ref: refs/heads/<branch>` and `git symbolic-ref HEAD` prints it; detached, it holds a bare hash and `git symbolic-ref HEAD` fails with status 128 (`-q`: status 1, no output). See Part 3, Steps 6 and 7.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git show-ref [--heads\|--tags] [-d]` | List refs and hashes, loose and packed together |
| `git for-each-ref --format=… [<pattern>]` | List refs with columns you choose |
| `git symbolic-ref [--short] HEAD` | Name the branch `HEAD` is on; fails when detached |
| `git pack-refs --all` | Move loose refs into `.git/packed-refs` |
| `git symbolic-ref -q HEAD` | Print the ref `HEAD` names; prints nothing and exits 1 when detached |
| `cat .git/packed-refs` | Read every packed ref, one line each (annotated tags add a `^` line) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git branch <name>` fails with "is not a valid branch name" | The name breaks a ref-name rule (space, `..`, `~`, `:`, a leading `-` or `.`, a `.lock` ending) | Choose a name without those; see "Ref names" in Part 1 |
| `git branch feature` fails with "cannot lock ref … exists; cannot create" | A branch such as `feature/priority` already uses `feature` as a folder (or the reverse) | Pick a name that is not a prefix of an existing branch, or delete/rename the other branch |
| `cat .git/refs/heads/<branch>` says "No such file" but the branch exists | `git gc` packed the ref: the value now lives in `.git/packed-refs` | `git rev-parse <branch>` still works; read `.git/packed-refs` instead |
| `git symbolic-ref HEAD` fails with "ref HEAD is not a symbolic ref" | `HEAD` is detached: `.git/HEAD` holds a bare hash | `git switch <branch>` to attach it again, or use `git symbolic-ref -q HEAD` in scripts and test the exit status |
| `warning: refname '<name>' is ambiguous` | A branch and a tag share the name | Use the full name (`refs/heads/<name>` or `refs/tags/<name>`), or delete or rename one |
| `git show-ref` prints nothing and exits 1 | The repository has no commits yet, so no ref exists | Make a first commit; `HEAD` already names `refs/heads/main`, but that branch is born with the first commit |
| `cat .git/refs/heads/<branch>` finds no file, and `.git/HEAD` holds only a stub, in a repository made with `git init --ref-format=reftable` | The reftable backend (Git 2.45 and newer) keeps refs in binary tables under `.git/reftable/`, not one file per ref | Nothing to fix: read refs with `git rev-parse`, `git show-ref` or `git for-each-ref`, which work on both backends |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/11b-refs-names-storage/src/break-fix
cd ~/git-mastery-labs/11b-refs-names-storage/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

git commit --allow-empty -m "base commit"
git branch feature/priority
git tag v1
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — create a branch whose name has a space
git branch 'my feature'

# Command 2 — create a branch named like the folder of another branch
git branch feature

# Command 3 — ask which branch HEAD is on, while HEAD is detached
git switch --detach
git symbolic-ref HEAD
git switch main

# Command 4 — read a branch's file after the refs were packed
git pack-refs --all
cat .git/refs/heads/main

# Command 5 — create a branch with the same name as a tag, then switch
git branch v1
git switch v1
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — a space in a branch name**

```
fatal: 'my feature' is not a valid branch name
hint: See 'git help check-ref-format'
hint: Disable this message with "git config set advice.refSyntax false"
```
A name is a path under `.git/refs/`, and a space is one of the characters
Git refuses. Nothing was created. Use `my-feature` or `my_feature`.

**Error 2 — a branch that would have to be a file and a folder**

```
fatal: cannot lock ref 'refs/heads/feature': 'refs/heads/feature/priority' exists; cannot create 'refs/heads/feature'
```
`feature/priority` is the file `priority` inside the folder `feature`, so
`feature` cannot also be a file. Pick a name that is not a prefix of an
existing branch (for example `feature-notes`), or delete `feature/priority`
first.

**Error 3 — `symbolic-ref` on a detached `HEAD`**

```
fatal: ref HEAD is not a symbolic ref
```
Not a bug: a detached `HEAD` holds a bare hash, so there is no ref name
to print. `git switch main` attaches it again. In a script use `git
symbolic-ref -q HEAD` and test the exit status (1 means detached).

**Error 4 — "No such file" after packing**

```
cat: .git/refs/heads/main: No such file or directory
```
`git pack-refs --all` moved every loose ref into `.git/packed-refs` and
removed the files. `main` still exists: `git rev-parse main` and `git
show-ref` read the packed file. Read `.git/packed-refs` with `cat` if you
want the file.

**Error 5 — a branch and a tag with one name**

```
warning: refname 'v1' is ambiguous.
Switched to branch 'v1'
```
Nothing failed, which is the danger. `git switch` looks only at branches,
so it chose the branch, while a bare `v1` in `git rev-parse` or `git log`
finds the tag first. Use `refs/heads/v1` or `refs/tags/v1` when both
exist, or avoid the clash: `git branch -d v1` removes the branch.

</details>

---

## Interview Prep

**Q1. Where does Git store a branch, and what happens to that file after `git gc`?**
A branch is a file under `.git/refs/heads/` holding one commit hash. `git gc` (its `pack-refs` step) copies the refs into `.git/packed-refs` and removes the loose files, so `cat .git/refs/heads/main` can say "No such file" while the branch still works. A later commit writes a loose file again and that file wins over the old packed line. Reading with `git rev-parse` or `git show-ref` works either way.

**Q2. Why can't `feature` and `feature/priority` both exist as branches?**
A ref name is a path under `.git/refs/`. `feature/priority` is the file `priority` inside the folder `feature`, so a branch named `feature` would have to be a file at the path of that folder. Git refuses with `cannot lock ref` because creating a ref begins by locking its path. Once the last branch under `feature/` is deleted the folder disappears and the name is free again.

**Q3. What is the difference between a ref and its reflog?**
A ref holds one value, where the name points now; an update overwrites it. The reflog is a separate file under `.git/logs/` that gains a line for every update, so it holds where the ref pointed before. Tags have no reflog by default, and a pseudo-ref such as `ORIG_HEAD` has none at all. The reflog is local and `gc` expires its entries.

**Q4. A script needs the current branch name. Which command, and what must it handle?**
`git symbolic-ref --short HEAD` prints the branch name. It fails with `fatal: ref HEAD is not a symbolic ref` and status 128 when `HEAD` is detached, so the script must handle that case; `git symbolic-ref -q HEAD` prints nothing and exits 1 instead of writing an error.

**Q5. When would you pick `git for-each-ref` over `git show-ref`?**
`git show-ref` prints a fixed layout, `<hash> <refname>`, and `-d` adds the commit behind each annotated tag. `git for-each-ref --format=…` prints the columns you choose (`%(refname:short)`, `%(objecttype)` and others) and can filter by pattern, which suits scripts. Both read loose and packed refs together, and neither opens files by hand.

---

## What's Next

**Next: Demo 12a — SourceTree: A Professional GUI Layer Over Everything You've Built.**
Demos 10, 11 and 11b gave you the command-line view of branches, `HEAD`
and refs. Demos 12a, 12b and 12c show the same operations in three
graphical tools, and each action there maps back to a command you now
know.

Following that: Section 3 is complete, and Section 4 starts with merging
in Demo 13.

---

## References

| Topic | Resource |
|---|---|
| git-show-ref documentation | https://git-scm.com/docs/git-show-ref |
| git-for-each-ref documentation | https://git-scm.com/docs/git-for-each-ref |
| git-symbolic-ref documentation | https://git-scm.com/docs/git-symbolic-ref |
| git-pack-refs documentation | https://git-scm.com/docs/git-pack-refs |
| git-check-ref-format documentation | https://git-scm.com/docs/git-check-ref-format |
| Pro Git — Git Internals: Git References | https://git-scm.com/book/en/v2/Git-Internals-Git-References |

---

## Appendix — Anki Cards

**11b-refs-names-storage-anki.csv:**

```
#deck:git-mastery-labs::Section 3 - Branching & Navigation::11b-refs-names-storage
#separator:Comma
#columns:Front,Back,Tags
"Where does Git store a branch, a tag, the stash and HEAD?","Branch: .git/refs/heads/<name>. Tag: .git/refs/tags/<name>. Stash: .git/refs/stash. HEAD: .git/HEAD ('ref: refs/heads/<branch>' or a bare hash when detached). Pseudo-refs such as ORIG_HEAD sit directly in .git/. Each holds its current value only; the history of a ref is its reflog under .git/logs/.","demo11b refs kinds"
"After git gc, cat .git/refs/heads/main says No such file, yet main works. Where is it, and what happens when main next moves?","git gc packed the ref into .git/packed-refs (one line per ref; annotated tags add a ^ line). git rev-parse main still reads it. When main next moves, Git writes a loose .git/refs/heads/main again, and the loose file overrides the packed line.","demo11b refs packed-refs"
"What does git show-ref -d add, and why is the annotated tag's own hash different?","-d adds one line ending in ^{} per annotated tag, giving the commit the tag points at. The tag's own line shows the hash of the tag object (its own message, author and date), which is a separate object from the commit; git for-each-ref reports its type as tag, against commit for a branch or lightweight tag.","demo11b show-ref annotated"
"When do you use git for-each-ref instead of git show-ref?","show-ref prints a fixed layout (hash and ref name). for-each-ref --format=... prints the columns you choose, such as %(refname:short) and %(objecttype), and can filter by pattern, which suits scripts. Both read loose and packed refs together.","demo11b for-each-ref"
"A branch and a tag are both called same. What do git rev-parse same and git switch same do?","git rev-parse same warns refname 'same' is ambiguous and resolves the tag first, because a bare name is searched in a fixed order (refs/tags before refs/heads). git switch same looks only at branches, so it switches to the branch. The full names refs/heads/same and refs/tags/same are never ambiguous.","demo11b ambiguous names"
"What does plain git pack-refs pack, compared with git pack-refs --all?","Plain git pack-refs packs tags only, and leaves branch tips as loose files. --all also packs branch tips. After packing, a later update of a packed ref writes a loose file again, and the loose file wins.","demo11b pack-refs"
"How can a script tell whether HEAD is attached, without printing an error?","git symbolic-ref -q HEAD prints the ref name and exits 0 when HEAD is attached, and prints nothing and exits 1 when it is detached. Without -q the detached case prints fatal: ref HEAD is not a symbolic ref and exits 128.","demo11b symbolic-ref -q"
"Where does a repository made with git init --ref-format=reftable keep its refs?","In binary tables under .git/reftable/ instead of one file per ref (the reftable backend, added in Git 2.45). .git/HEAD becomes a stub and the commands in this demo still work; only reading refs with cat and find is specific to the files backend, which is still the default.","demo11b reftable"
"Why can't a branch named feature and a branch named feature/priority exist at the same time?","A ref name is a path under .git/refs/. feature/priority is the file priority inside the folder feature, so a branch named feature would have to be a file at the path of that folder. Git refuses it (cannot lock ref ... exists; cannot create). Once the last branch under feature/ is deleted, the folder disappears and the name is free again.","demo11b refs names"
"HEAD is detached. What does git symbolic-ref HEAD do, and why?","It fails with 'fatal: ref HEAD is not a symbolic ref' and exit status 128, because .git/HEAD then holds a bare hash instead of 'ref: refs/heads/<branch>'. With -q it prints nothing and exits with 1, so a script can test whether HEAD is attached to a branch.","demo11b refs symbolic-ref"
```

---

## Appendix — Quiz

**11b-refs-names-storage-quiz.md:**

````markdown
# Quiz — Demo 11b: Refs — Names, Storage and the Ref Commands

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 12a.

---

**Q1.** Where does Git store a lightweight tag named `v1`?

- A) `.git/tags/v1`, a file holding the tag message
- B) `.git/refs/tags/v1`, a file holding the commit hash
- C) Inside `.git/HEAD`
- D) Only in `.git/packed-refs`, never as a file

<details>
<summary>Answer</summary>

**B** — A tag is a ref under `refs/tags/`, stored like a branch: one file holding a hash. After packing it can live in `.git/packed-refs` instead, but that is a later change, not the only place.

</details>

---

**Q2.** What does `git show-ref -d` print in addition to the plain list?

- A) The reflog of every ref
- B) The files under `.git/refs/` that were packed
- C) One `^{}` line per annotated tag, giving the commit the tag points at
- D) One line per remote

<details>
<summary>Answer</summary>

**C** — An annotated tag's own hash is the hash of a tag object; `-d` adds the commit behind it. Lightweight tags already hold the commit hash, so they get no extra line.

</details>

---

**Q3.** You make two commits on `main`. What happens to `.git/refs/heads/main` and to the reflog of `main`?

- A) The file gains a line each time; the reflog stays the same
- B) Both files gain a line each time
- C) Neither changes until `git gc` runs
- D) The file is overwritten each time and holds one hash; the reflog gains a line each time

<details>
<summary>Answer</summary>

**D** — A ref holds only its current value, so an update overwrites it. The reflog is the separate record of earlier values and gains a line per update.

</details>

---

**Q4.** You want a list showing each ref's short name and the type of object it holds, and nothing else. Which command?

- A) `git for-each-ref --format='%(refname:short) %(objecttype)'`
- B) `git show-ref`
- C) `git symbolic-ref HEAD`
- D) `git pack-refs --all`

<details>
<summary>Answer</summary>

**A** — `for-each-ref` takes a `--format` of your choice; `show-ref` has a fixed layout.

</details>

---

**Q5.** A branch and a tag are both named `same`. Which statement is true?

- A) Git refuses to create the second one
- B) `git switch same` chooses the tag
- C) `git rev-parse same` warns about ambiguity and resolves the tag; `git switch same` chooses the branch
- D) `git rev-parse same` fails with status 128

<details>
<summary>Answer</summary>

**C** — They live in different folders (`refs/heads/` and `refs/tags/`), so nothing blocks the second. A bare name is resolved in a fixed order, tags before branches, while `git switch` looks only at branches. The full names are never ambiguous.

</details>

---

**Q6.** `git gc` ran, and `cat .git/refs/heads/main` now prints "No such
file". You then make a new commit on `main`. What does the repository
look like afterwards?

- A) The branch is lost and must be recreated
- B) `.git/refs/heads/main` exists again and overrides the `main` line in
  `.git/packed-refs`
- C) Git rewrites `.git/packed-refs` immediately on every commit
- D) Commits are refused until `git gc --refs` is run

<details>
<summary>Answer</summary>

**B** — packing moved the value into `.git/packed-refs`, which is why the
branch kept working. A later update writes a loose ref file, and the loose
file takes precedence. `packed-refs` is rewritten only by packing, for
example the next `git gc`.

</details>

---

**Q7.** The branch `feature/priority` exists. What happens when you run
`git branch feature`?

- A) It is created; the two names are unrelated
- B) It is refused: a branch named `feature` would have to be a file at the path of the folder that `feature/priority` already needs
- C) It is created, and `feature/priority` is renamed automatically
- D) Git asks whether to replace `feature/priority`

<details>
<summary>Answer</summary>

**B** — Git stops with `cannot lock ref
'refs/heads/feature': 'refs/heads/feature/priority' exists; cannot
create 'refs/heads/feature'`. A ref name is a path, and a path cannot be
both a file and a folder.

</details>

---

**Q8.** `HEAD` is detached. What does `git symbolic-ref HEAD` do?

- A) Prints the hash `HEAD` holds
- B) Prints the last branch you were on
- C) Fails with `fatal: ref HEAD is not a symbolic ref` and exit status 128
- D) Prints nothing and succeeds

<details>
<summary>Answer</summary>

**C** — a detached `HEAD` holds a bare hash, not
`ref: refs/heads/<branch>`, so there is no ref to print. With `-q` the
command prints nothing and exits with 1.

</details>

---

**Q9.** What does plain `git pack-refs`, with no options, pack?

- A) Every branch tip and every tag
- B) Only `HEAD`
- C) Nothing; it needs `--all`
- D) Tags only; branch tips stay loose until `--all`

<details>
<summary>Answer</summary>

**D** — plain `git pack-refs` packs tags; `--all` adds branch tips. A packed ref that is updated later is written as a loose file again, and the loose file wins.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import the Anki cards and move to Demo 12a |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````