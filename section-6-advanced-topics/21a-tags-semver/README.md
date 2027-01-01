# Demo 21a — Git Tags & Semantic Versioning

## Overview

Every commit you have made in this series is identified by its hash:
accurate, but meaningless to a person looking for "the release we shipped
last Tuesday." A tag solves that problem: a permanent, human-readable name
for one specific commit. Git has two kinds, lightweight and annotated, and
they are not two flavours of one thing: they are structurally different, and
this demo shows the difference with `git cat-file`. It also covers Semantic
Versioning (SemVer), the naming convention nearly every project layers on
top of tags, how tags reach (and do not reach) a remote, how `git describe`
turns a tag into a version string for an untagged commit, and how to sign a
tag with GPG so a release can be traced to a key.

This opens Section 6. Nothing here needs more than Sections 1 to 5 taught:
tags are a naming layer on top of commits you already understand, and they
travel to a remote with the push commands of Demos 17 and 18.

> **Back to the object model:** an annotated tag is an object of its own with a hash, and it points at a commit; a lightweight tag is only a ref. Objects and their types are in Demo 02 (Part 3); refs are in Demo 05 (Part 2).

**What this demo covers:**

- Lightweight and annotated tags, and why `git cat-file -t` reports a
  different object type for each
- Semantic Versioning (`MAJOR.MINOR.PATCH`) as the naming pattern for tags,
  and why listing tags alphabetically puts `v1.10.0` before `v1.2.0`
- Creating, listing, filtering, deleting and retroactively adding tags
- `git describe`: a version string for a commit that is not itself tagged,
  and the one kind of tag it ignores by default
- Tags and a remote: an ordinary `git push` sends none, `git push origin
  <tag>` sends one, `--tags` sends all, and `git push origin --delete`
  removes one
- Creating a throwaway GPG key, signing a tag, verifying it, and seeing
  what a verification of an unsigned or altered tag says

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`. The walkthrough in Part 3 is the
continuous lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 5 milestone passed | This demo opens Section 6 | Confirm the Section 5 milestone's pass criteria were met before starting |
| Demo 02 complete | The object model: commits, trees, blobs | You can say what a commit object points to |
| Demo 17 and Demo 18 complete | `push`, remote-tracking branches, `git push origin --delete <branch>` | You can say what a push sends and what it leaves behind |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| GnuPG 2.x (Try it 6 and Part 3, Steps 11 to 13 only) | Signs and verifies tags | `gpg --version` |
| Terminal | macOS/Linux or WSL2 | — |

> The walkthrough uses a bare repository as a stand-in for a server, as in
> Demos 17 to 20: `src/remote.git/` and one working repository,
> `src/taskflow/`. The Try it units build their own throwaway copies in
> `src/try-it/`. Every GPG step uses a throwaway keyring in a temporary folder,
> so your own keys are never touched.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Lightweight tag | A plain ref pointing directly at a commit. `git cat-file -t` reports `commit`: no separate object exists (Try it 1) |
| Annotated tag | A separate object with its own hash, tagger, date and message, which points at the commit. `git cat-file -t` reports `tag` (Try it 1) |
| A message is required | `git tag -a` without `-m` or `-F` opens your editor, and an empty message aborts (Try it 1) |
| Semantic Versioning | `MAJOR.MINOR.PATCH`: MAJOR for breaking changes, MINOR for compatible features, PATCH for compatible fixes. A naming convention, not a Git feature (Try it 2) |
| Listing and sorting | `-l "<pattern>"` filters; `-n` shows messages; the default order is alphabetical, so `--sort=version:refname` is how to list versions in order (Try it 2) |
| Tagging the past | Any commit reference works as the last argument; `git tag -d` removes only the local tag (Try it 3) |
| `git describe` | Names a commit by its nearest tag, as `<tag>-<count>-g<hash>`; ignores lightweight tags unless you add `--tags` (Try it 4) |
| Tags and remotes | A normal push sends no tags; `git push origin <tag>`, `--tags` and `--delete` do (Try it 5) |
| Signed tags | An annotated tag with a GPG signature inside the object; `git tag -v` verifies it, and fails differently for an unsigned tag, a lightweight tag and an altered tag (Try it 6) |

---

## Directory Structure

```
21a-tags-semver/
├── README.md                    # this file
├── 21a-tags-semver-anki.csv     # Anki flashcard deck
├── 21a-tags-semver-quiz.md      # standalone quiz
└── src/
    ├── try-it/                  # created by the Try it units
    ├── remote.git/              # bare repo, stand-in for a real remote
    ├── taskflow/                # working repo where tags are created
    └── break-fix/               # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/remote.git/
src/taskflow/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 20.*

1. Modern Git refuses to guess a strategy on a divergent `pull`. What is the
   exact error, and what are the ways to answer it?
2. During a `pull --rebase` conflict, which side does `HEAD` represent, and
   how is that different from a merge conflict?
3. Does `git rerere` finish a conflict resolution on its own?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `fatal: Need to specify how to reconcile divergent branches.` Name the
strategy for one pull with `--no-rebase`, `--rebase` or `--ff-only`, or set
`pull.rebase` once for the repository.

**2.** `HEAD` is the work you pulled in. In a merge conflict `HEAD` is your own
branch's tip, and the bottom marker is the other side.

**3.** No. It writes the recorded content into the file, but the file is
still unmerged: you `git add` it and `git commit` (or `git rebase
--continue`).

</details>

---

## Part 1 — What a Tag Is, and What to Call It

### The two kinds

```
LIGHTWEIGHT TAG                         ANNOTATED TAG

refs/tags/v0.1.0-lw                     refs/tags/v1.0.0
        │                                       │
        │  (direct pointer)                     │  (points at the TAG OBJECT,
        ▼                                       ▼   not the commit)
  ┌───────────┐                          ┌──────────────────┐
  │  COMMIT   │                          │   TAG OBJECT     │
  │  object   │                          │  tagger, date,   │
  └───────────┘                          │  message, (sig)  │
                                         └────────┬─────────┘
                                                  │  object: <hash>
                                                  ▼
                                           ┌───────────┐
                                           │  COMMIT   │
                                           │  object   │
                                           └───────────┘

  git cat-file -t → commit               git cat-file -t → tag
  (no separate object exists)            (a separate, independently
                                          hashed object)
```

> **Observation:** a lightweight tag is only a name for a commit, so asking
> Git for its object type gives `commit`. An annotated tag is its own
> object, with a tagger, a date and a message, so it gives `tag`. That is why
> annotated tags are the usual choice for anything you publish: they carry
> information a lightweight tag has nowhere to keep. Try it 1 shows both.

### Naming tags: Semantic Versioning

SemVer is not a Git feature. It is a convention for what to write in the
tag name, and nearly every published project follows it:

```
MAJOR.MINOR.PATCH   e.g. v1.4.2

MAJOR  — incremented on a breaking change (code that uses this software
         may have to change to keep working)
MINOR  — incremented on a new feature that breaks nothing
PATCH  — incremented on a bug fix that adds nothing new
```

The `v` in front is a habit, not part of the SemVer specification, and Git
does not care about it.

> **Why it matters beyond taste:** tools that read versions, such as package
> managers and dependency resolvers, use this convention to decide what is
> safe to upgrade to automatically. In npm's notation, a dependency written
> `^1.4.2` accepts `1.5.0` and refuses `2.0.0`. That boundary only works if
> MAJOR changes only when something breaks. Which of the three a change
> deserves is still your judgment: Git does not decide it.

Some teams make the judgment mechanical with Conventional Commits, a
commit-message style (`fix:`, `feat:`, and `feat!:` for a breaking change)
that Demo 30 covers; that pointer is unchecked until Demo 30 is reviewed.
Try it 2 builds a short history in this style and tags each tier.

---

## Part 2 — Command Introductions

### Command introduction — `git tag`

```
NAME
  git tag — create, list, delete, or verify a tag: a named pointer at a
            specific commit

SYNTAX
  git tag <tagname> [<commit>]                  lightweight tag
  git tag -a <tagname> -m "<msg>" [<commit>]    annotated tag
  git tag -s <tagname> -m "<msg>" [<commit>]    annotated and signed tag
  git tag -d <tagname>                          delete a local tag
  git tag -v <tagname>                          verify a signed tag
  git tag [-l "<pattern>"] [-n[<N>]] [--sort=<key>]   list tags

OPTIONS
  -a, --annotate    creates an annotated tag (a separate object: tagger,
                    date, message) instead of a lightweight one; needs a
                    message from -m or -F, or from your editor
  -m, --message     the message for an annotated or signed tag
  -s, --sign        creates an annotated tag and signs it with your GPG key
  -d, --delete      deletes a tag locally; a copy already pushed to a
                    remote is not affected
  -f, --force       replaces an existing tag of the same name; without it
                    Git refuses
  -v, --verify      checks a tag's GPG signature
  -l, --list        lists tags, optionally only those matching a pattern
  -n[<N>]           with a listing, shows the first N lines of each tag's
                    message (default 1); it has no long form
  --sort=<key>      orders a listing; `version:refname` reads each name as
                    a version, and a leading `-` reverses the order

WHY
  A commit gives every point in history a hash; a tag gives the points that
  matter (releases, milestones) a name a person remembers.

PRECONDITION
  # Without -m or -F, -a and -s open your editor for the message, and an
  #   empty message aborts with "fatal: no tag message?" (Try it 1).
  # A name that already exists is refused without -f (Break-Fix, Command 2).

SCENARIOS
  Marking the exact commit shipped as a release so it can be found by
  name months later. Tagging a past commit once you realise it was the
  version that went out. Signing a tag so people who download a release
  can check who made it.

WHAT IT DOES
  A lightweight tag is a file under .git/refs/tags/<name> that holds a
  commit's hash and nothing else. An annotated tag creates a separate tag
  object (its own hash, its own type) that points at the commit, and the
  ref then holds the tag object's hash.
```

Try it 1 creates both kinds and looks inside them:

> **Try it 1 — a lightweight tag and an annotated tag** · about 6 minutes
>
> One repository with one commit. The `<h1>` and `<h2>` in the output stand
> for hashes (yours differ): the same label means the same object. The
> `<time>` stands for a time and zone that your own run puts there.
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
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline
> # <h1> Initial commit
> git tag | wc -l
> # 0
> ```
>
> **Task 1 — create both kinds and ask for their types**
>
> ```bash
> git tag v0.1.0-lw
> git tag -a v1.0.0 -m "First stable release"
> git cat-file -t v0.1.0-lw
> # commit
> git cat-file -t v1.0.0
> # tag
> ```
>
> *Shows:* the lightweight tag resolves straight to a commit; the annotated
> tag is an object of its own type.
>
> **Task 2 — what each name points at**
>
> ```bash
> git rev-parse v0.1.0-lw HEAD
> # <h1>
> # <h1>
> git rev-parse v1.0.0
> # <h2>
> git rev-parse 'v1.0.0^{commit}'
> # <h1>
> ```
>
> *Shows:* the lightweight tag holds the commit's own hash. The annotated tag
> holds a different hash, the tag object's, and `^{commit}` follows it down
> to the commit.
>
> **Task 3 — read the tag object**
>
> ```bash
> git cat-file -p v1.0.0 | sed 's/ [0-9]* [-+][0-9]*$/ <time>/'
> # object <h1>
> # type commit
> # tag v1.0.0
> # tagger tryit <tryit@lab.local> <time>
> #
> # First stable release
> git cat-file -p HEAD | head -n 3 | cut -d' ' -f1
> # tree
> # author
> # committer
> ```
>
> *Shows:* a tag object has `object`, `type`, `tag` and `tagger` lines, then
> a blank line and the message. A commit has `tree`, `author` and
> `committer`. The tag wraps a reference to the commit and does not copy the
> commit's fields. (The `sed` only replaces the time and zone, which differ
> on every run, with `<time>`.)
>
> **Task 4 — an annotated tag needs a message**
>
> ```bash
> GIT_EDITOR=true git tag -a v1.0.1
> # fatal: no tag message?
> git tag | wc -l
> # 2
> ```
>
> *Shows:* with no `-m`, Git opened an editor for the message. Here
> `GIT_EDITOR=true` stands in for an editor that saves nothing, which is the
> same as closing your own editor on an empty message: the tag was not
> created. (Git keeps the aborted text in `.git/TAG_EDITMSG`.)
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

Part 1's SemVer sequence in a real repository, and the way tag lists are
ordered, are what Try it 2 is for:

> **Try it 2 — SemVer tags, listing and version order** · about 6 minutes
>
> A repository with one commit per SemVer tier, each tagged. Names such as
> `<h1>` stand for hashes (yours differ).
>
> **Setup** — open a terminal in this demo's folder and paste once. Paste it
> again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> git tag -a v1.0.0 -m "First stable release"
> echo fix > app.js && git commit -q -am 'fix: patch bug'
> git tag -a v1.0.1 -m "Patch release: fixed bug"
> echo feat >> app.js && git commit -q -am 'feat: add export function'
> git tag -a v1.1.0 -m "Minor release: added export()"
> echo brk >> app.js && git commit -q -am 'feat!: export requires a format argument'
> git tag -a v2.0.0 -m "Major release: export() signature changed"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git tag
> # v1.0.0
> # v1.0.1
> # v1.1.0
> # v2.0.0
> ```
>
> **Task 1 — filter with a pattern**
>
> ```bash
> git tag -l "v1.*"
> # v1.0.0
> # v1.0.1
> # v1.1.0
> ```
>
> *Shows:* `-l` takes a glob pattern; `v2.0.0` is left out. The quotes keep
> your shell from expanding the `*` itself.
>
> **Task 2 — show messages, for both kinds of tag**
>
> ```bash
> git tag build-7
> git tag -n
> # build-7         feat!: export requires a format argument
> # v1.0.0          First stable release
> # v1.0.1          Patch release: fixed bug
> # v1.1.0          Minor release: added export()
> # v2.0.0          Major release: export() signature changed
> ```
>
> *Shows:* `-n` prints a message for every tag, but from a different place
> for each kind. `build-7` is lightweight and has no message, so `-n` shows
> the commit's own message. The annotated tags show their own `-m` text. Two
> tags on one commit can print identical text and still be different
> objects underneath (Try it 1).
>
> **Task 3 — the default order is alphabetical**
>
> ```bash
> git tag v1.2.0
> git tag v1.10.0
> git tag -l "v1.*"
> # v1.0.0
> # v1.0.1
> # v1.1.0
> # v1.10.0
> # v1.2.0
> git tag --sort=version:refname -l "v1.*"
> # v1.0.0
> # v1.0.1
> # v1.1.0
> # v1.2.0
> # v1.10.0
> git tag --sort=-version:refname -l "v*" | head -n 1
> # v2.0.0
> ```
>
> *Shows:* alphabetically, `v1.10.0` sorts before `v1.2.0`, because the
> comparison is character by character. `--sort=version:refname` reads the
> numbers as numbers, and a leading `-` reverses the order, so its first
> line is the newest version.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

Tagging a past commit, and deleting a tag, are the last two tag-only moves:

> **Try it 3 — tag a past commit, then delete tags** · about 4 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> echo fix > app.js && git commit -q -am 'fix: patch bug'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline
> # <h2> fix: patch bug
> # <h1> Initial commit
> ```
>
> **Task 1 — tag the commit before HEAD**
>
> ```bash
> git tag -a v0.9.0 -m "retroactive tag" HEAD~1
> git log --oneline --decorate
> # <h2> (HEAD -> main) fix: patch bug
> # <h1> (tag: v0.9.0) Initial commit
> ```
>
> *Shows:* the commit argument can be any reference (a hash, `HEAD~1`, a
> branch name). The tag went on the older commit, and nothing was checked
> out.
>
> **Task 2 — delete tags, and read what `was` means**
>
> ```bash
> git tag v0.9.1 HEAD~1
> git tag -d v0.9.1
> # Deleted tag 'v0.9.1' (was <h1>)
> git tag -d v0.9.0
> # Deleted tag 'v0.9.0' (was <h3>)
> git tag | wc -l
> # 0
> ```
>
> *Shows:* `-d` reports what the ref held. For the lightweight `v0.9.1` that
> was the commit's hash (`<h1>`, the first commit). For the annotated
> `v0.9.0` it was the tag object's hash (`<h3>`, a different one), which is
> Try it 1's difference again. Deleting a tag removes only a name; the
> commit stays.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git describe`

```
NAME
  git describe — name a commit by the nearest tag behind it

SYNTAX
  git describe [--tags] [<commit>]

OPTIONS
  --tags   also consider lightweight tags (by default only annotated tags
           are used)

WHY
  A hash says nothing about how far a build is from the last release.
  `git describe` answers "roughly what version is this" without tagging
  every commit.

PRECONDITION
  # Requires a tag reachable from the commit. With no tags at all it stops
  #   with "fatal: No names found, cannot describe anything."
  # With only lightweight tags it also stops, and names the fix: --tags.

SCENARIOS
  Stamping a build with a version string such as v1.0.0-1-g<hash>, for a
  commit that was never tagged itself.

WHAT IT DOES
  Walks back from the commit (HEAD if omitted) to the nearest tag, then
  prints the tag alone if the commit is the tagged one, or
  <tag>-<commits since>-g<abbreviated hash> if it is further on. The `g`
  stands for "git" and is part of the format, not of the hash.
```

> **Try it 4 — describe, and the lightweight-tag gap** · about 5 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git tag | wc -l
> # 0
> ```
>
> **Task 1 — no tag at all**
>
> ```bash
> git describe
> # fatal: No names found, cannot describe anything.
> ```
>
> *Shows:* there is nothing to name the commit by.
>
> **Task 2 — a lightweight tag is not enough**
>
> ```bash
> git tag v1.0.0
> git describe
> # fatal: No annotated tags can describe '<h1>'.
> # However, there were unannotated tags: try --tags.
> git describe --tags
> # v1.0.0
> ```
>
> *Shows:* by default `git describe` uses annotated tags only. The error
> names `--tags` as the way to include lightweight ones. For version
> strings, make the release tag annotated instead (Task 3) and the default
> works.
>
> **Task 3 — an annotated tag, then one commit later**
>
> ```bash
> git tag -d v1.0.0
> # Deleted tag 'v1.0.0' (was <h1>)
> git tag -a v1.0.0 -m "First release"
> git describe
> # v1.0.0
> echo more > app.js && git commit -q -am 'third commit, no tag yet'
> git describe
> # v1.0.0-1-g<h2>
> git describe HEAD~1
> # v1.0.0
> ```
>
> *Shows:* on the tagged commit the answer is the tag alone. One commit
> later it is `<tag>-1-g<short hash>`: one commit past `v1.0.0`, at the
> commit whose abbreviated hash follows the `g`. Any commit can be asked
> about, not only `HEAD`.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git push` with tags

```
NAME
  git push <tag> — send tags to a remote, or remove one from it

SYNTAX
  git push origin <tagname>            send one tag
  git push origin --tags               send every local tag
  git push origin --delete <tagname>   remove a tag from the remote

OPTIONS
  --tags     pushes every tag in your repository, whether or not you meant
             to publish it
  --delete   removes the named ref from the remote (a branch in Demo 18,
             here a tag)

WHY
  A tag exists in your repository only until you push it. Pushing a branch
  does not send tags, so a release tag is a separate step.

PRECONDITION
  # Requires: a remote, as in Demos 17 and 18.
  # A normal `git push` sends branches only; the remote's tag list does not
  #   change (Try it 5).

SCENARIOS
  Publishing a release tag after the release commit is on the server.
  Removing a tag that was pushed by mistake.

WHAT IT DOES
  Tags are refs under refs/tags/, and a push sends only the refs you name
  or that your push rules select. `git tag -d` and `git push origin
  --delete` are two separate deletions, one for each repository.
```

> **Try it 5 — tags and a server** · about 8 minutes
>
> A bare repository, `server.git`, stands in for a server, and `work` is a
> clone-like working repository with three tags: one lightweight, two
> annotated. The paths in the output are relative, as here. `<h1>`, `<h2>`
> and so on stand for hashes (yours differ). On a terminal a push also
> prints progress lines (`Enumerating objects`, `Counting objects` and so
> on) that the output shown here leaves out.
>
> **Setup** — open a terminal in this demo's folder and paste once. Paste it
> again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q --bare -b main server.git
> git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> git remote add origin ../server.git && git push -q -u origin main
> git tag v0.1.0-lw
> git tag -a v1.0.0 -m "First stable release"
> git tag -a v1.0.1 -m "Patch release"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git tag | wc -l
> # 3
> git -C ../server.git tag | wc -l
> # 0
> ```
>
> **Task 1 — a normal push**
>
> ```bash
> echo more > app.js && git commit -q -am 'More work'
> git push
> # To ../server.git
> #    <h1>..<h2>  main -> main
> git -C ../server.git tag | wc -l
> # 0
> ```
>
> *Shows:* the branch went and the three tags stayed. This is Git's
> deliberate default: if every push sent every local tag, personal and
> work-in-progress tags would leak on the next unrelated push.
>
> **Task 2 — push one tag**
>
> ```bash
> git push origin v1.0.0
> # To ../server.git
> #  * [new tag]         v1.0.0 -> v1.0.0
> git -C ../server.git tag
> # v1.0.0
> ```
>
> *Shows:* `[new tag]` for exactly the tag you named.
>
> **Task 3 — push all tags**
>
> ```bash
> git push origin --tags
> # To ../server.git
> #  * [new tag]         v0.1.0-lw -> v0.1.0-lw
> #  * [new tag]         v1.0.1 -> v1.0.1
> git -C ../server.git tag
> # v0.1.0-lw
> # v1.0.0
> # v1.0.1
> ```
>
> *Shows:* `--tags` sent every tag the server lacked, including the
> lightweight one. It sends everything, so with private tags in the
> repository push tag names one at a time instead.
>
> **Task 4 — two separate deletions**
>
> ```bash
> git tag -d v1.0.0
> # Deleted tag 'v1.0.0' (was <h3>)
> git -C ../server.git tag
> # v0.1.0-lw
> # v1.0.0
> # v1.0.1
> git push origin --delete v1.0.0
> # To ../server.git
> #  - [deleted]         v1.0.0
> git -C ../server.git tag
> # v0.1.0-lw
> # v1.0.1
> ```
>
> *Shows:* the local deletion left the server's copy alone. Removing it
> from the server was its own command. A teammate who had already fetched
> the tag would still have it in their own repository.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

---

### Command introduction — `gpg --quick-generate-key`, `git tag -s` and `git tag -v`

```
NAME
  signing a tag — attach a GPG signature to an annotated tag, and check it

SYNTAX
  gpg --batch --passphrase '' --quick-generate-key "<name> <<email>>" ed25519 sign never
  git config user.signingkey <key-id>        (optional; see below)
  git tag -s <tagname> -m "<msg>"
  git tag -v <tagname>

OPTIONS
  --batch --passphrase ''   creates the key without any prompt and without a
                            passphrase: right for a throwaway key, wrong for
                            a key you will rely on
  ed25519 sign never        the algorithm, the usage (signing only), and no
                            expiry date
  user.signingkey           which key signs. When it is not set, Git uses the
                            key whose user id matches your `user.name` and
                            `user.email`

WHY
  The `tagger` name and email in a tag come from `git config`, which anyone
  can set to anything. A signature ties the tag to a private key instead.

PRECONDITION
  # Requires GnuPG, and a secret key. With no matching secret key,
  #   `git tag -s` prints "error: gpg failed to sign the data" and
  #   "error: unable to sign the tag", and creates nothing.

SCENARIOS
  A release of software other people download, where they need to know who
  made it. Key management for real use (a passphrase, expiry, revocation,
  subkeys) and signing commits are the subject of Demo 21b; that pointer is
  unchecked until Demo 21b is reviewed.

WHAT IT DOES
  `-s` builds the annotated tag object and appends a PGP signature of its
  content to the end of it. `-v` hands that content and signature to gpg and
  prints what gpg says.
```

> **Your key's id and fingerprint will differ from any shown in this demo.**
> GPG generates a fresh key every time. What stays the same is the shape of
> the output: a `sec` line with a key id, a fingerprint, and a `uid` line.
> A predictable key would defeat the purpose of a signature.

> **Try it 6 — sign a tag, verify it, and break the verification** · about 10
> minutes
>
> The setup makes a throwaway keyring in a temporary folder and points
> `GNUPGHOME` at it, so your own keys are not used or changed. The cleanup
> line at the end removes it. GnuPG's exact wording of some lines can differ
> between its versions, so the tasks pick out one line each. Tested here with
> GnuPG 2.4.4 on Linux; the same commands on macOS and WSL2 are unchecked.
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)   # a throwaway keyring
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> gpg --list-secret-keys 2>/dev/null | wc -l
> # 0
> git tag | wc -l
> # 0
> ```
>
> **Task 1 — make a key**
>
> ```bash
> gpg --batch --passphrase '' --quick-generate-key 'tryit <tryit@lab.local>' ed25519 sign never > /dev/null 2>&1
> gpg --list-secret-keys --keyid-format=long 2>/dev/null | grep -c '^sec'
> # 1
> gpg --list-secret-keys --keyid-format=long 2>/dev/null | grep '^uid'
> # uid                 [ultimate] tryit <tryit@lab.local>
> ```
>
> *Shows:* one secret key, with the user id you gave it. (`2>/dev/null` hides
> gpg's own status lines, such as `gpg: checking the trustdb`, which go to
> the error stream.) (The `sec` line
> itself, `sec   ed25519/<key id> <date> [SC]`, holds a key id that is
> different on every run, so the task counts it instead of quoting it.)
>
> **Task 2 — sign a tag and verify it**
>
> ```bash
> git tag -s v2.0.0 -m "Signed release" && echo signed
> # signed
> git tag -v v2.0.0 2>&1 | grep 'Good signature'
> # gpg: Good signature from "tryit <tryit@lab.local>" [ultimate]
> git cat-file -t v2.0.0
> # tag
> ```
>
> *Shows:* a signed tag is an annotated tag (type `tag`). No `user.signingkey`
> was set, and it worked, because Git picked the key whose user id matches
> `tryit <tryit@lab.local>`. `git tag -v` prints three `gpg:` lines (when the
> signature was made, which key, and the verdict); the task shows the
> verdict.
>
> **Task 3 — the signature is inside the tag object**
>
> ```bash
> git cat-file -p v2.0.0 | grep -c 'BEGIN PGP SIGNATURE'
> # 1
> git cat-file -p v2.0.0 | tail -n 1
> # -----END PGP SIGNATURE-----
> ```
>
> *Shows:* the signature block is the end of the tag object's own content,
> after the message. It is not a separate file.
>
> **Task 4 — name the key explicitly**
>
> ```bash
> git config user.signingkey "$(gpg --list-secret-keys --with-colons | awk -F: '/^sec/{print $5}')"
> git tag -s v2.0.1 -m "Signed again" && git tag -v v2.0.1 2>&1 | grep -c 'Good signature'
> # 1
> ```
>
> *Shows:* `user.signingkey` pins the key, which matters once you have more
> than one. (The `awk` reads the key id from gpg's colon-separated listing.)
>
> **Task 5 — verify tags that are not signed**
>
> ```bash
> git tag -a v1.0.0 -m "Plain annotated"
> git tag -v v1.0.0 2>&1 | tail -n 1
> # error: no signature found
> git tag lw
> git tag -v lw
> # error: lw: cannot verify a non-tag object of type commit.
> ```
>
> *Shows:* two different failures. An annotated tag without a signature is a
> valid tag with nothing to check: `-v` prints its contents and ends with `no
> signature found`. A lightweight tag is not a tag object at all, so there is
> nothing to verify.
>
> **Task 6 — alter a signed tag**
>
> ```bash
> h=$(git cat-file tag v2.0.0 | sed 's/Signed release/Edited release/' | git hash-object -t tag -w --stdin)
> git verify-tag "$h" 2>&1 | grep 'BAD signature'
> # gpg: BAD signature from "tryit <tryit@lab.local>" [ultimate]
> ```
>
> *Shows:* the message was changed in a copy of the tag object. The signature
> was made over the original text, so gpg reports `BAD signature`: the
> signature belongs to the content it was made over. (A tag object cannot be
> edited in place: its name is a hash of its content, so a changed object
> is a different object, and `git tag -f` would replace the tag with a new
> one. `git verify-tag` takes the new object's hash directly.)
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME"; unset GNUPGHOME; cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Tagging `taskflow` End to End

One continuous run in `src/`. A bare repository stands in for the remote and
`taskflow` is the working repository. Each step's block holds commands only;
the **Expected:** line says what to look for. Your hashes and times will
differ, so none are quoted. On a terminal, `push` also prints progress lines
that are not listed here.

### Step 1 — Create the remote and the project

```bash
cd ~/git-mastery-labs/21a-tags-semver/src
git init -q --bare -b main remote.git
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "v1" > app.js
git add -A
git commit -q -m "Initial commit"
git remote add origin ../remote.git
git push -q -u origin main
```

**Expected:** no output.

### Step 2 — Create a lightweight and an annotated tag

```bash
git tag v0.1.0-lw
git tag -a v1.0.0 -m "First stable release"
git cat-file -t v0.1.0-lw
git cat-file -t v1.0.0
```

**Expected:** `commit`, then `tag`.

### Step 3 — A PATCH-tier release

```bash
echo "fix" > app.js
git commit -q -am "fix: patch bug"
git tag -a v1.0.1 -m "Patch release: fixed bug"
```

**Expected:** no output. A fix that adds nothing new is a PATCH bump
(`v1.0.0` to `v1.0.1`).

### Step 4 — List and filter

```bash
git tag
git tag -n
git tag -l "v1.*"
```

**Expected:** three lines (`v0.1.0-lw`, `v1.0.0`, `v1.0.1`); the same three
with messages (`Initial commit` for the lightweight one, which has none of
its own, and the `-m` text for the other two); then `v1.0.0` and `v1.0.1`.

### Step 5 — Tag a past commit

```bash
git tag -a v0.9.0 -m "retroactive tag" HEAD~1
git log --oneline --decorate
```

**Expected:** two commits; `(HEAD -> main, tag: v1.0.1)` on `fix: patch bug`;
and `tag: v0.9.0`, `tag: v0.1.0-lw` and `tag: v1.0.0` on `Initial commit`,
which is where all three point.

### Step 6 — Delete a local tag

```bash
git tag -d v0.1.0-lw
```

**Expected:** `Deleted tag 'v0.1.0-lw' (was <hash>)`. `git tag -d` removes
only the local name; if the tag had been pushed, the remote's copy would be
untouched (Step 10).

### Step 7 — Name a commit with `git describe`

```bash
git describe
echo "third" > app.js
git commit -q -am "third commit, no tag yet"
git describe
```

**Expected:** `v1.0.1`, then `v1.0.1-1-g` followed by the new commit's
abbreviated hash.

### Step 8 — A normal push sends no tags

```bash
git push origin main
git -C ../remote.git tag | wc -l
```

**Expected:** a `main -> main` line, then `0`: the remote has no tags.

### Step 9 — Push one tag, then all of them

```bash
git push origin v1.0.0
git -C ../remote.git tag
git push origin --tags
git -C ../remote.git tag
```

**Expected:** `[new tag] v1.0.0 -> v1.0.0`, then `v1.0.0`; then `[new tag]` for
`v0.9.0` and `v1.0.1`, then all three names.

### Step 10 — Delete a tag on the remote

```bash
git push origin --delete v1.0.0
git -C ../remote.git tag
git tag
```

**Expected:** `- [deleted] v1.0.0`; the remote lists `v0.9.0` and `v1.0.1`;
your own repository still lists `v0.9.0`, `v1.0.0` and `v1.0.1`.

### Step 11 — Make a signing key (throwaway keyring)

`git tag -s` does not make a key for you; one has to exist. This uses a
throwaway keyring, so your own is untouched. Real key management
(a passphrase, expiry, revocation) is Demo 21b's subject, which is
unchecked until it is reviewed.

```bash
export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)
gpg --batch --passphrase '' --quick-generate-key "demoit <demoit@lab.local>" ed25519 sign never > /dev/null 2>&1
gpg --list-secret-keys --keyid-format=long
```

**Expected:** a path line and a rule, then a `sec   ed25519/<key id> <date>
[SC]` line, a 40-character fingerprint on the next line, and `uid
[ultimate] demoit <demoit@lab.local>`. The key id and fingerprint are
different every time; only the shape is reproducible. The first gpg command
may also print `gpg: checking the trustdb` lines; they are status messages.

### Step 12 — Sign and verify a tag

```bash
git config user.signingkey "$(gpg --list-secret-keys --with-colons | awk -F: '/^sec/{print $5}')"
git tag -s v2.0.0 -m "Signed release"
git tag -v v2.0.0
git cat-file -p v2.0.0
```

**Expected:** `git tag -v` prints `gpg: Signature made <date>`, `gpg:
using EDDSA key <fingerprint>` and `gpg: Good signature from "demoit
<demoit@lab.local>" [ultimate]`. `git cat-file -p` then shows `object`,
`type commit`, `tag v2.0.0`, a `tagger` line, a blank line, `Signed
release`, and a `-----BEGIN PGP SIGNATURE-----` block ending
`-----END PGP SIGNATURE-----`. A signed tag is an annotated tag with the
signature appended to its own content, so changing the text afterwards
(Try it 6, Task 6) breaks it.

### Step 13 — Verify an unsigned tag

```bash
git tag -v v0.9.0
```

**Expected:** the tag's contents (`object`, `type commit`, `tag v0.9.0`, the
`tagger` line, `retroactive tag`), then `error: no signature found`. The tag
is valid; there is nothing to check.

### Step 14 — Clean up the keyring

```bash
gpgconf --kill gpg-agent
rm -rf "$GNUPGHOME"
unset GNUPGHOME
```

**Expected:** no output. The signed tag stays in the repository; the key is
gone, so the tag can no longer be verified here.

---

## Part 4 — Decision Guide: Which Tag, and How Far Does It Travel?

| Situation | Command | Why this one |
|---|---|---|
| A checkpoint of your own that you will not publish | `git tag <name>` | A name and nothing else (Try it 1) |
| A release other people will see | `git tag -a <name> -m "<msg>"` | Tagger, date and message are kept in a real object; `git describe` also needs it (Try it 4) |
| A release where authorship must be provable | `git tag -s <name> -m "<msg>"` | Ties the release to a key; `git tag -v` checks it (Try it 6) |
| Realising a past commit was the shipped one | `git tag -a <name> -m "<msg>" <commit>` | Any commit reference works; no checkout (Try it 3) |
| Share one tag | `git push origin <tag>` | Sends exactly that tag (Try it 5) |
| Share every tag | `git push origin --tags` | Sends all, unconditionally: only when all are meant to be public (Try it 5) |
| Remove a tag everywhere | `git tag -d <tag>`, then `git push origin --delete <tag>` | Two repositories, two deletions (Try it 5) |
| List versions in order | `git tag --sort=version:refname` | The default order is alphabetical (Try it 2) |
| A version string for an untagged commit | `git describe` | Needs an annotated tag behind the commit; `--tags` admits lightweight ones (Try it 4) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# CREATE
# ─────────────────────────────────────────────────────
git tag <name>                         # lightweight tag on HEAD
git tag <name> <commit>                # lightweight tag on another commit
git tag -a <name> -m "<msg>"           # annotated tag on HEAD
git tag -a <name> -m "<msg>" <commit>  # annotated tag on another commit
git tag -s <name> -m "<msg>"           # annotated and GPG-signed tag

# ─────────────────────────────────────────────────────
# LIST / INSPECT
# ─────────────────────────────────────────────────────
git tag                                # all tags, alphabetically
git tag -n                             # with the first line of each message
git tag -l "v1.*"                      # matching a glob pattern
git tag --sort=version:refname         # in version order
git describe                           # nearest annotated tag + commits since
git describe --tags                    # also counts lightweight tags
git cat-file -t <tag>                  # commit (lightweight) or tag (annotated)
git cat-file -p <tag>                  # the tag object's fields (and signature)

# ─────────────────────────────────────────────────────
# DELETE
# ─────────────────────────────────────────────────────
git tag -d <name>                      # local only
git push origin --delete <name>        # on the remote

# ─────────────────────────────────────────────────────
# PUSH
# ─────────────────────────────────────────────────────
git push origin <name>                 # one tag
git push origin --tags                 # every local tag

# ─────────────────────────────────────────────────────
# SIGN / VERIFY
# ─────────────────────────────────────────────────────
gpg --batch --passphrase '' --quick-generate-key "Name <email>" ed25519 sign never   # throwaway key
git config user.signingkey <key-id>    # which key signs (optional)
git tag -v <name>                      # verify a signed tag
git verify-tag <name-or-hash>          # the same check, for a tag object by hash
```

---

## What You Learned

- ✅ Saw that a lightweight and an annotated tag are different objects, with
  `git cat-file -t` and `-p` (Try it 1)
- ✅ Named releases with `MAJOR.MINOR.PATCH`, listed them in version order
  and saw why alphabetical order gets it wrong (Try it 2)
- ✅ Tagged a past commit and deleted tags, and read what `was` reports
  (Try it 3)
- ✅ Used `git describe` for an untagged commit and met its lightweight-tag
  gap (Try it 4)
- ✅ Pushed one tag, all tags, and deleted a tag in both places (Try it 5)
- ✅ Made a throwaway GPG key, signed a tag, and verified a good, an
  unsigned, a lightweight and an altered tag (Try it 6)

---

## Key Takeaways

1. **A lightweight tag is a name; an annotated tag is an object.** Try it 1: `git cat-file -t` said `commit` for one and `tag` for the other, and `git rev-parse` showed the annotated tag holding its own hash. Annotated is the usual choice for anything published.

2. **An annotated tag needs a message, and an empty one aborts.** Try it 1, Task 4: `git tag -a` with no `-m` opened the editor, and closing it empty gave `fatal: no tag message?`.

3. **SemVer is a naming convention, not a Git mechanism.** Try it 2: Git accepted all four tier names the same way. Package managers parse the numbers to decide what is safe to upgrade, which only works if MAJOR is kept for breaking changes.

4. **Tag lists are alphabetical by default.** Try it 2, Task 3: `v1.10.0` printed before `v1.2.0`; `--sort=version:refname` fixed it.

5. **`git describe` ignores lightweight tags unless you add `--tags`.** Try it 4: with only a lightweight tag it stopped with `No annotated tags can describe`; with an annotated one it printed `v1.0.0`, then `v1.0.0-1-g<hash>` a commit later.

6. **A normal `git push` sends no tags.** Try it 5, Task 1: the branch moved and the server still had zero tags. `git push origin <tag>` sends one and `--tags` sends all of them.

7. **`git tag -d` removes only the local tag.** Try it 5, Task 4: the server still listed it until `git push origin --delete <tag>` removed it there.

8. **A signature is part of the tag object, and it goes with the content.** Try it 6: the PGP block ended the object, `git tag -v` reported `Good signature`, and an edited copy of the same object reported `BAD signature`.

9. **Verification fails in different ways for different tags.** Try it 6, Task 5: `no signature found` for an unsigned annotated tag, and `cannot verify a non-tag object` for a lightweight one.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git tag <name>` | Create a lightweight tag on HEAD |
| `git tag -a <name> -m "<msg>"` | Create an annotated tag |
| `git tag -a <name> -m "<msg>" <commit>` | Create an annotated tag on another commit |
| `git tag -s <name> -m "<msg>"` | Create an annotated and signed tag |
| `git tag -d <name>` | Delete a tag locally only |
| `git tag -l "<pattern>"` | List tags matching a glob pattern |
| `git tag -n` | List tags with the first line of their messages |
| `git tag --sort=version:refname` | List tags in version order |
| `git tag -v <name>` | Verify a signed tag |
| `git describe` / `git describe --tags` | Nearest annotated (or any) tag and commits since |
| `git cat-file -t <tag>` / `-p <tag>` | A tag's object type / its contents |
| `git push origin <tag>` | Push one tag |
| `git push origin --tags` | Push every local tag |
| `git push origin --delete <tag>` | Delete a tag on the remote |
| `gpg --batch --passphrase '' --quick-generate-key "Name <email>" ed25519 sign never` | Make a throwaway signing key |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Tags do not appear on the remote after `git push` | An ordinary push never sends tags | `git push origin <tag>`, or `git push origin --tags` for all |
| `fatal: tag 'X' already exists` | The name is taken and you did not pass `-f` | `git tag -f <name> -m "<msg>"` replaces it locally; a pushed copy needs its own re-push |
| `fatal: no tag message?` | `-a` or `-s` without `-m`, and the editor closed with no text | Pass `-m "<msg>"` |
| `fatal: No names found, cannot describe anything.` | No tag is reachable from the commit | Tag a release first |
| `fatal: No annotated tags can describe '<hash>'.` | Only lightweight tags are reachable | `git describe --tags`, or make release tags annotated |
| `error: no signature found` from `git tag -v` | A valid annotated tag that was never signed | Create a new tag with `-s` if you need one that verifies |
| `error: <name>: cannot verify a non-tag object of type commit.` | A lightweight tag: there is no tag object | Create an annotated or signed tag |
| `error: gpg failed to sign the data` ... `No secret key`, then `error: unable to sign the tag` | No secret key matches `user.signingkey`, or your `user.name` and `user.email` when it is unset | Create or import a key, or set `user.signingkey`; the message is kept in `.git/TAG_EDITMSG` |
| `warning: refname 'X' is ambiguous.` | A branch and a tag share the name | Delete or rename one of them (Break-Fix, Command 4) |
| `git tag -d` worked but the tag still shows for others | `-d` removes only the local name | `git push origin --delete <name>` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/21a-tags-semver/src/break-fix
cd ~/git-mastery-labs/21a-tags-semver/src/break-fix
git init -q --bare -b main remote.git
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "v1" > app.js
git add -A
git commit -q -m "Initial commit"
git remote add origin ../remote.git
git push -q -u origin main
```

Now run each broken command, diagnose the error or unexpected output from the
output alone, and fix it. No looking anything up.

```bash
# Command 1 — tag a release, push normally, expect the remote to have it
git tag -a v1.0.0 -m "First release"
git push origin main
git -C ../remote.git tag | wc -l

# Command 2 — re-tag the same name after a typo in the message
git tag -a v1.0.0 -m "First relase"

# Command 3 — stamp a build with a version, using a lightweight tag
cd ..
git init -q -b main stamp
cd stamp
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "a" > a.txt
git add -A
git commit -q -m "one"
git tag v1.0.0
git describe

# Command 4 — a branch and a tag with the same name, then some work on the branch
cd ../taskflow
git branch release-candidate
git tag release-candidate
git switch release-candidate
echo "rc" > rc.txt
git add -A
git commit -q -m "rc work"
git log --oneline -1 release-candidate
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — expecting a normal push to send the tag**

The last command prints `0`: the remote has no tags. The push itself said
`Everything up-to-date`: `main` had nothing new, and the tag is not a branch.
Not a bug: a normal `git push` never sends tags (Try it 5, Task 1).

Fix: `git push origin v1.0.0`, or `git push origin --tags` for all of them.

---

**Error 2 — re-tagging without `-f`**

```
fatal: tag 'v1.0.0' already exists
```

Git will not overwrite an existing tag silently.

Fix: `git tag -f v1.0.0 -m "First release"` replaces it locally (it prints
`Updated tag 'v1.0.0' (was <hash>)`). If the wrong one was already pushed,
the remote copy needs its own, deliberate re-push.

---

**Error 3 — `git describe` with only a lightweight tag**

```
fatal: No annotated tags can describe '<hash>'.
However, there were unannotated tags: try --tags.
```

`git describe` ignores lightweight tags by default (Try it 4, Task 2).

Fix: `git describe --tags`, or replace the release tag with an annotated one
(`git tag -d v1.0.0`, then `git tag -a v1.0.0 -m "First release"`).

---

**Error 4 — a branch and a tag sharing one name**

```
warning: refname 'release-candidate' is ambiguous.
Switched to branch 'release-candidate'
warning: refname 'release-candidate' is ambiguous.
<hash> Initial commit
```

`git switch` accepts only branches, so it chose the branch. `git log` accepts
any revision and chose the tag, which is the older commit: the output shows
`Initial commit`, not `rc work`. The same name meant two different commits
inside one session, which is the real danger.

Fix: remove the collision. `git tag -d release-candidate` leaves the branch,
and `git log --oneline -1 release-candidate` then shows `rc work`. To reach
a tag that shares a name with a branch, spell it out: `git switch --detach
refs/tags/release-candidate`. (`git switch refs/heads/release-candidate` and
`git switch refs/tags/release-candidate` are both refused with `a branch is
expected`, because `switch` wants a short branch name.)

</details>

---

## Interview Prep

**Q1. What is the structural difference between a lightweight and an annotated tag, beyond "one has a message"?**
A lightweight tag is a ref that holds a commit's hash; no separate object exists. An annotated tag is its own object (its own hash, a tagger, a date, a message, optionally a signature) that points at the commit, and the ref holds the tag object's hash. `git cat-file -t` reports `commit` for one and `tag` for the other (Try it 1). Annotated tags are the usual choice for releases because the information is not just missing from a lightweight tag: it has nowhere to be kept.

**Q2. A teammate pushed a release tag and says it is "not showing up for anyone else." What is the likely cause?**
A normal `git push` was used and nothing else. A push sends branches, not tags (Try it 5, Task 1). `git push origin <tag>` sends that tag, and `--tags` sends every local tag. Check this before suspecting permissions or the remote.

**Q3. Why does SemVer matter beyond being a naming habit?**
Tools read it. In npm's notation a range such as `^1.4.2` may move to `1.5.0` automatically but not to `2.0.0`, and that only works if MAJOR changes mean something broke. A team that raises MINOR for a breaking change to avoid a big number breaks every consumer who trusted the convention.

**Q4. What does a signed tag prove that an annotated tag does not?**
Which key made it. The `tagger` line comes from `git config`, which anyone can set to anything. A signature ties the tag to a private key: `git tag -v` reports `Good signature` for the intact tag and `BAD signature` for an altered copy (Try it 6, Tasks 2 and 6). It does not by itself tell you the key belongs to who you think; deciding which keys to trust is what Demo 21b covers (unchecked until reviewed).

**Q5. A build prints `v1.4.0-12-g3fa2c1e`. What does it say?**
This is `git describe`'s format: the nearest annotated tag is `v1.4.0`, the build is 12 commits past it, and it is at the commit whose abbreviated hash is `3fa2c1e` (the `g` is part of the format, not of the hash). It needed an annotated tag; lightweight ones are ignored without `--tags` (Try it 4).

---

## What's Next

**Next: Demo 21b — GPG Signing for Tags & Commits.** This demo made a minimal
throwaway key to sign a tag. Demo 21b is expected to cover key management,
signing commits and the trust model behind verification. Demo 21b has not
been reviewed yet, so this description is unchecked.

After it, Section 6 is expected to continue with Demo 21c (GitHub
Releases), Demo 22a (`.gitignore`), Demo 22b (`.gitattributes`), Demo 23a
(rewriting history), Demo 23b (BFG Repo Cleaner), Demo 24 (garbage
collection and internals maintenance), Demo 25a (Git hooks) and Demo 25b
(Husky, lint-staged and commitlint). None of these has been reviewed, so
this list is unchecked.

---

## References

| Topic | Resource |
|---|---|
| git-tag documentation | https://git-scm.com/docs/git-tag |
| git-describe documentation | https://git-scm.com/docs/git-describe |
| git-verify-tag documentation | https://git-scm.com/docs/git-verify-tag |
| Semantic Versioning specification | https://semver.org |
| Signing Your Work (Pro Git) | https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work |

---

## Appendix — Anki Cards

**21a-tags-semver-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::21a-tags-semver
#separator:Comma
#columns:Front,Back,Tags
"What is the structural difference between a lightweight and an annotated tag?","A lightweight tag is a ref that holds a commit's hash; no separate object exists. An annotated tag is its own object (hash, tagger, date, message) that points at the commit. git cat-file -t reports 'commit' for the first and 'tag' for the second.","demo21a tags lightweight-vs-annotated object-type"
"What does git tag -a do when you give no -m and close the editor with no text?","It aborts with 'fatal: no tag message?' and creates no tag. Without -m or -F, -a and -s open your editor for the message.","demo21a tags message editor"
"What fields does git cat-file -p show for an annotated tag, and how do they differ from a commit's?","object (the commit's hash), type, tag (the name), tagger (name, email, time), a blank line and the message. A commit shows tree, parent, author and committer. The tag wraps a reference to the commit and does not copy its fields.","demo21a tags cat-file object-structure"
"What do MAJOR, MINOR and PATCH signal in a SemVer version?","MAJOR: a breaking change. MINOR: a new feature that breaks nothing. PATCH: a fix that adds nothing new. It is a naming convention, not a Git feature; tools use it to decide what is safe to upgrade to.","demo21a semver convention"
"git tag lists v1.10.0 before v1.2.0. Why, and what fixes it?","The default order is alphabetical, comparing character by character. git tag --sort=version:refname reads the numbers as numbers; a leading - reverses the order.","demo21a tags listing sort version"
"git tag -n shows a message for a lightweight tag. Where does it come from?","From the commit's own message, because a lightweight tag has none. An annotated tag shows its own -m message.","demo21a tags listing message-source"
"Can you tag a commit that is not HEAD? How?","Yes: git tag -a <name> -m '<msg>' <commit>, where <commit> is a hash, HEAD~N or a branch name. No checkout is needed.","demo21a tags retroactive"
"What does the 'was' in 'Deleted tag X (was abc1234)' report?","What the tag ref held: the commit's hash for a lightweight tag, the tag object's hash for an annotated one.","demo21a tags delete was"
"What does git describe print on a tagged commit, and one commit later?","The tag name alone on the tagged commit. One commit later <tag>-1-g<abbreviated hash>, for example v1.0.0-1-g3fa2c1e. The g is part of the format.","demo21a tags git-describe version-string"
"git describe fails with 'No annotated tags can describe'. What is going on?","Only lightweight tags are reachable, and git describe ignores them by default. Use git describe --tags, or make the release tag annotated.","demo21a tags git-describe lightweight"
"You run a normal git push after tagging a release. Does the tag reach the remote?","No. A normal push sends branches, not tags. Use git push origin <tag> for one tag or git push origin --tags for all of them.","demo21a tags push-behavior"
"Does git tag -d remove a tag that is already on the remote? What does?","No: it removes only the local tag. git push origin --delete <tag> removes it on the remote.","demo21a tags delete local-only"
"Where does the GPG signature live in a signed tag?","Inside the tag object, appended after the message. git cat-file -p shows the PGP block. Changing the content breaks the signature (gpg reports BAD signature).","demo21a tags gpg signature-location"
"What does git tag -v say for an unsigned annotated tag, and for a lightweight tag?","Unsigned annotated: the tag's contents, then 'error: no signature found'. Lightweight: 'error: <name>: cannot verify a non-tag object of type commit.'","demo21a tags gpg verify-failures"
"git switch and git log are given a name that is both a branch and a tag. What does each do?","git switch takes the branch (it accepts only branches); git log takes the tag. Both print 'warning: refname is ambiguous.' Remove the collision, or write refs/tags/<name> in full.","demo21a tags ambiguous-refname"
```

---

## Appendix — Quiz

**21a-tags-semver-quiz.md:**

````markdown
# Quiz — Demo 21a: Git Tags & Semantic Versioning

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 21b.

---

**Q1.** What does `git cat-file -t` report for a lightweight tag and for an
annotated tag?

- A) Lightweight: `commit`. Annotated: `tag`
- B) Both report `tag`
- C) Both report `commit`
- D) Lightweight: `tag`. Annotated: `commit`

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 1.

</details>

---

**Q2.** After tagging a release and running a normal `git push`, does the tag
reach the remote?

- A) Yes, always
- B) Only annotated tags are sent
- C) No: tags need an explicit push
- D) Only if the tag is on `HEAD`

<details>
<summary>Answer</summary>

**C** — Try it 5, Task 1.

</details>

---

**Q3.** `git tag -n` is run on a repository with one lightweight tag and one
annotated tag. Where does each tag's message come from?

- A) Both come from the tag's own message field
- B) Lightweight: the commit's message. Annotated: its own message
- C) Both come from the commit's message
- D) Lightweight tags cannot be listed with `-n`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q4.** Tags `v1.0.0`, `v1.0.1` and `v2.0.0` exist. What does
`git tag -l "v1.*"` print?

- A) All three
- B) Only `v1.0.0`
- C) `v1.0.0` and `v1.0.1`
- D) Nothing: `-l` needs an exact name

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 1: the pattern is a glob.

</details>

---

**Q5.** Tags `v1.2.0` and `v1.10.0` exist. How does `git tag` order them, and
what lists them as versions?

- A) `v1.2.0` first; no option is needed
- B) `v1.10.0` first; `--sort=version:refname` puts `v1.2.0` first
- C) `v1.10.0` first; `-n` puts `v1.2.0` first
- D) Git refuses to list them together

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 3.

</details>

---

**Q6.** In SemVer, what justifies a **MAJOR** bump?

- A) A change that breaks existing use of the software
- B) A backward-compatible bug fix
- C) A backward-compatible new feature
- D) Any commit, as long as it is tagged

<details>
<summary>Answer</summary>

**A** — Part 1. This is the boundary that package managers rely on.

</details>

---

**Q7.** Can you create an annotated tag on a commit that is not `HEAD`?

- A) No: tags can only be made on `HEAD`
- B) Only lightweight tags can
- C) Only after checking that commit out
- D) Yes: pass a commit reference after the message

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 1: `git tag -a v0.9.0 -m "retroactive tag" HEAD~1`.

</details>

---

**Q8.** Only a lightweight tag `v1.0.0` exists. What does a plain
`git describe` do?

- A) Prints `v1.0.0`
- B) Prints `v1.0.0-0-g` and a hash
- C) Stops with "No annotated tags can describe" and suggests `--tags`
- D) Stops with "No names found"

<details>
<summary>Answer</summary>

**C** — Try it 4, Task 2. "No names found" is what it says when there are no
tags at all (Task 1).

</details>

---

**Q9.** `git tag -d v1.0.0` succeeds in your repository. The same tag was
already pushed. What is true?

- A) It is deleted on the remote as well
- B) It stays on the remote until `git push origin --delete v1.0.0`
- C) It is deleted on the remote at your next `git push`
- D) The deletion is refused

<details>
<summary>Answer</summary>

**B** — Try it 5, Task 4.

</details>

---

**Q10.** What does `git tag -v` print for a valid annotated tag that was never
signed?

- A) `Good signature`
- B) Nothing, and it succeeds
- C) `fatal: not a valid tag`
- D) The tag's contents, then `error: no signature found`

<details>
<summary>Answer</summary>

**D** — Try it 6, Task 5.

</details>

---

**Q11.** Where does the GPG signature of a tag made with `git tag -s` live?

- A) Inside the tag object, after the message
- B) In a separate `.sig` file in the repository
- C) In Git's config file
- D) On the remote, added at push time

<details>
<summary>Answer</summary>

**A** — Try it 6, Task 3. It is also why a changed copy of the object reports
`BAD signature` (Task 6).

</details>

---

**Q12.** A branch and a tag share one name. `git switch <name>` and then
`git log -1 <name>` are run. What happens?

- A) Git refuses both with a fatal error
- B) Both use the branch
- C) Both use the tag
- D) Each prints an ambiguity warning; `switch` uses the branch and `log` uses the tag

<details>
<summary>Answer</summary>

**D** — Break-Fix, Command 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 21b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````