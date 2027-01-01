# Demo 23b — BFG Repo-Cleaner

## Overview

Demo 23a covered `git filter-branch` and `git filter-repo`. BFG Repo-Cleaner is
the third tool people reach for when they must remove a secret or a large file
from history. It is a separate program (a `.jar` run with Java), narrower than
`filter-repo`, and it makes three design choices that the other two do not:
it matches files by **name** and never by path, it **protects your latest
commit** by default, and it expects a **mirror clone**.

**This demo is a platform-style demo (Type B with documentation-based
parts).** BFG itself was **not run** in this review: the `.jar` is distributed
through Maven Central, which this container cannot reach. What the demo does
instead:

- Every statement about BFG is labelled **Documentation-based** and names its
  source: BFG's own source code (a checkout of its repository, last commit
  dated 2025-01-18, version file `1.15.1-SNAPSHOT`), the usage page that
  lives in that same repository's `gh-pages` branch (read 2026-12-20), and the
  BFG cheat sheet in `git-filter-repo`'s documentation (a checkout of
  2026-12-04). You can open all three.
- Every Git-level fact the BFG workflow depends on (what a mirror clone and a
  push from it do, what name-only and path matching mean, what size-based
  stripping touches, the default replacement text, why old objects survive a
  ref update) is **replayed** in a Try it, with `git` and `git filter-repo`
  as stand-ins. A stand-in shows the Git behaviour; it does not show what BFG
  prints.

> **Back to the object model:** BFG removes blobs from history. A blob is a file's content stored under its hash (Demo 02, Part 3), and objects that nothing points to stay until `gc` removes them (Demo 03, Part 4; Demo 24).

**What this demo covers:**

- BFG's command surface and defaults, from its source (Part 1)
- The mirror-clone workflow and what a push from a mirror does (Try it 1)
- Name-only matching: what it would delete, shown with `filter-repo`'s
  `--use-base-name` (Try it 2)
- Size-based stripping: finding the large blobs, and what a size filter does
  to the latest commit (Try it 3)
- `--replace-text` and its default replacement (Try it 4)
- Why the old objects are still there after the refs move (Try it 5)
- Which of BFG, `filter-repo` and `filter-branch` to choose (Part 4)

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 23a complete | `filter-branch` backup refs, the three cleanup steps, `filter-repo` and its fresh-clone check | You can say why `git log --all` clean does not mean the object is gone |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| `git-filter-repo` | Needed for Try it 2, 3, 4 only (see Demo 23a, Part 2) | `git filter-repo --version` prints a version, not an error |
| Java 11 or later | Only to run BFG yourself. BFG's usage page says 1.14.0 was the last version that supported Java 8 | `java -version` |
| `bfg.jar` | Optional; not used by any Try it | — |

> Everything here runs in throwaway repositories. Nothing in this demo changes
> your own Git configuration or any repository you own.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| BFG's scope | Strip big blobs, delete files or folders by name, replace text, convert to Git LFS (documentation-based, Part 1) |
| Name-only matching | `--delete-files` and `--delete-folders` take a name or glob; a `/` in it is rejected by BFG's own option check; every file with that name is matched (documentation-based, with the Git-level effect replayed in Try it 2) |
| Protected latest commit | By default BFG leaves the blobs in `HEAD`'s tree alone and tells you which they are; `--protect-blobs-from` and `--no-blob-protection` change that (documentation-based) |
| Mirror clone | The usage page tells you to run BFG on a fresh `--mirror` clone, and a push from it updates every ref, deletions included (Try it 1) |
| Old objects | A tool that only moves refs leaves the old objects until `gc` runs, and tags hold them too (Try it 5) |
| Footers and placeholders | BFG's non-private mode adds a `Former-commit-id` footer; a size-stripped blob leaves a `.REMOVED.git-id` file (documentation-based) |
| Rotation | None of these tools undoes exposure (Demo 23a, Part 1) |

---

## Directory Structure

```
23b-bfg-repo-cleaner/
├── README.md                          # this file
├── 23b-bfg-repo-cleaner-anki.csv      # Anki flashcard deck
├── 23b-bfg-repo-cleaner-quiz.md       # standalone quiz
└── src/
    ├── try-it/                        # created by the Try it units
    ├── taskflow/                      # the walkthrough's repository
    ├── origin.git/                    # a bare copy standing in for the server
    ├── mirror.git/                    # the mirror clone
    └── break-fix/                     # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/origin.git/
src/mirror.git/
src/break-fix/
src/break-fix-origin.git/
src/bf-fresh/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 23a.*

1. `git log --all` finds nothing after you deleted the `refs/original/` refs.
   Name the next thing that can still hold the old content.
2. Why does `git filter-repo` refuse your working repository?
3. You amend the first of four commits. Which later commits conflict?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** The reflog (and then the object itself, until `git gc` deletes it).
`git cat-file -e <blob>` is the real test.

**2.** It does not look like a fresh clone (for example, more than one reflog
entry for `HEAD`). Clone fresh, or use `--force` on a repository you can
replace.

**3.** Only those that change the amended lines. Every commit from the amended
one on gets a new hash.

</details>

---

## Part 1 — BFG's Scope and Defaults (Documentation-based)

*Sources: BFG's `CLIConfig.scala`, `Reporter.scala`, `treeblobs.scala` and
`commits.scala` (repository checkout, last commit 2025-01-18); BFG's usage page
(the `index.html` in the `gh-pages` branch, read 2026-12-20). BFG was not run.*

BFG describes itself as an alternative to `git filter-branch` for two jobs:
removing big files, and removing passwords, credentials and other private
data. Its options, from the source:

| Option | What it does |
|---|---|
| `--delete-files <glob>` (`-D`) | delete files whose **name** matches, for example `'*.class'` or `'*.{txt,log}'` |
| `--delete-folders <glob>` | delete folders whose name matches |
| `--strip-blobs-bigger-than <size>` (`-b`) | strip blobs bigger than, for example, `1M` |
| `--strip-biggest-blobs <n>` (`-B`) | strip the `n` biggest blobs |
| `--strip-blobs-with-ids <file>` | strip the blobs whose object ids are listed |
| `--replace-text <file>` | replace matching text in file contents |
| `--filter-content-including`, `--filter-content-excluding` | limit which files `--replace-text` looks at |
| `--convert-to-git-lfs <glob>` | move matching files to Git LFS |
| `--protect-blobs-from <refs>` (`-p`) | protect the blobs in the latest version of these refs (default `HEAD`) |
| `--no-blob-protection` | allow BFG to change even your latest commit |
| `--private` | treat the rewrite as removing private data |

The repository argument comes last: `java -jar bfg.jar --delete-files id_rsa my-repo.git`.

**Defaults you need to know, and where they come from:**

- **Name-only.** For `--delete-files` and `--delete-folders` the option check
  in `CLIConfig.scala` fails when the expression contains `/`, with the text
  `*** Can only match on filename, NOT path *** - remove '/' path segments`.
  The usage page says the same: "matches on file name, not path within repo"
  appears in the option's own help text.
- **Latest commit protected.** The usage page: "By default the BFG doesn't
  modify the contents of your latest commit on your master (or 'HEAD')
  branch, even though it will clean all the commits before it." The protection
  is of **blobs** in that latest tree. The page adds that a protected file
  "will persist in your repository, even if the BFG deletes it from earlier
  commits", and that the protected commits' ids still change when earlier
  commits change. `Reporter.scala` prints `These are your protected commits,
  and so their contents will NOT be altered:` followed by one line per object,
  of the form `<type> <id> (protected by '<ref>')`. With `--no-blob-protection`
  it prints that you are "not protecting any commits".
- **Mirror clone.** The usage page's workflow is `git clone --mirror <url>`,
  then BFG on that bare copy, then `git reflog expire --expire=now --all && git
  gc --prune=now --aggressive`, then `git push`. The page says to back the
  mirror up first, and that because of `--mirror` the push "will update all
  refs on your remote server". Nothing in BFG's source checks that the
  repository is bare or a mirror: it is a recommendation, not a check.
- **Refs updated, objects not deleted.** The page: BFG "will update your
  commits and all branches and tags so they are clean, but it doesn't
  physically delete the unwanted stuff". That is what the `reflog expire` and
  `gc` line is for.
- **Private and non-private rewrites.** In the source, deleting files or
  folders or replacing text counts as removing private data, so BFG does not
  add anything to commit messages. A size-based strip counts as non-private:
  BFG adds a `Former-commit-id: <old id>` footer to every changed commit, and
  rewrites old commit ids inside messages as `<new id> [formerly <old id>]`.
  `--private` makes any rewrite private. This matters when the old ids should
  not be kept.
- **A stripped blob leaves a placeholder.** `--strip-blobs-bigger-than` and
  `--strip-biggest-blobs` replace the blob with a file named
  `<name>.REMOVED.git-id` that holds the old blob id (`BlobReplacer` in
  `treeblobs.scala`).
- **Size options need packed objects.** If no blob matches, the source prints
  `no large blobs matching criteria found in packfiles - does the repo need to
  be packed?`. The size options read the packed objects, so a repository with
  loose objects may need `git gc` first.
- **The default replacement text** for `--replace-text` is `***REMOVED***`.
  Each line of the file is a literal; the prefixes `regex:` and `glob:` are
  supported, and `==>` gives another replacement.
- **Java.** The usage page asks for Java 11 or later and says 1.14.0 was the
  last version for Java 8.

Where these are claims about what BFG prints or does at run time, treat them
as unverified: the source says what the code is written to do. The usage
page's speed claim ("10 - 720x faster" than `filter-branch`) is BFG's own, and
it was not measured here.

---

## Part 2 — Command Introductions

### Command introduction — `git clone --mirror` and a push from it

```
NAME
  git clone --mirror, git push (from a mirror) — a bare copy of every ref, and
  the push that sends every ref back

SYNTAX
  git clone --mirror <url> <name>.git
  git push                          from inside the mirror

OPTIONS
  --mirror   copy every ref (branches, tags and others), make the clone bare,
             and set remote.origin.mirror to true

WHY
  BFG's usage page tells you to run it on a mirror, so that every branch and
  tag is cleaned, and the push then updates all of them.

PRECONDITION
  # A push from a mirror clone is forced: it updates every ref to match, and
  #   deletes on the server the refs you deleted in the mirror (Try it 1).
  # Whether the server allows that is the server's setting.

SCENARIOS
  Cleaning every branch and tag of a repository at once.

WHAT IT DOES
  The clone is a bare repository with `remote.origin.mirror` set. A push
  sends all refs, as forced updates, and removes the ones that no longer exist.
```

> **Try it 1 — a mirror, and what a push from it does** · about 7 minutes
>
> A rewrite tool ends by moving refs. The `update-ref` lines below stand in for
> that step, so you can see the push on its own.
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
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> echo "app v1" > app.js && git add -A && git commit -q -m "Add app"
> echo "TOKEN=abc123" > secrets.env && git add -A && git commit -q -m "Add secrets.env"
> git tag v1
> git rm -q secrets.env && git commit -q -m "Remove secrets.env"
> git branch feature HEAD~2
> cd .. && git clone -q --bare src origin.git
> git clone -q --mirror origin.git m.git
> git -C m.git config user.name tryit && git -C m.git config user.email tryit@lab.local
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C m.git for-each-ref --format='%(refname)'
> # refs/heads/feature
> # refs/heads/main
> # refs/tags/v1
> ```
>
> **Task 1 — what kind of clone it is**
>
> ```bash
> git -C m.git rev-parse --is-bare-repository
> # true
> git -C m.git config --get remote.origin.mirror
> # true
> ```
>
> *Shows:* a mirror is bare and carries every ref, tag included.
>
> **Task 2 — move a ref, delete a branch, push**
>
> ```bash
> new=$(git -C m.git commit-tree 'main^{tree}' -m "Rewritten tip")
> git -C m.git update-ref refs/heads/main $new
> git -C m.git update-ref -d refs/heads/feature
> git -C m.git push 2>&1 | grep -E "deleted|forced"
> #  - [deleted]         feature
> #  + <h1>...<h2> main -> main (forced update)
> git -C origin.git for-each-ref --format='%(refname)'
> # refs/heads/main
> # refs/tags/v1
> ```
>
> *Shows:* a plain `git push` from the mirror forced `main` to the new commit
> and deleted `feature` on the server, with no `--force` and no branch name.
> That is what the usage page means by "update all refs". Check which refs you
> deleted in the mirror before pushing.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — BFG `--delete-files` and `--delete-folders` (Documentation-based)

```
NAME
  --delete-files, --delete-folders — remove every file or folder with a
  matching NAME from all commits (BFG; not run in this review)

SYNTAX
  java -jar bfg.jar --delete-files <glob> <repo>.git
  java -jar bfg.jar --delete-folders <glob> <repo>.git

OPTIONS
  <glob>   a name or a glob such as id_{dsa,rsa} or '*.env'; it may not
           contain a slash

WHY
  Removing a credential file wherever it was ever committed.

PRECONDITION
  # BFG's source rejects an expression with a "/" in it.
  # The match is on the final name only, so every file with that name goes,
  #   in every directory (source: it matches `e.filename`, the entry's name).
  # The latest commit is protected by default (Part 1).

SCENARIOS
  A key or password file committed under several names and paths.

WHAT IT DOES
  Removes the matching entries from every tree in the history.
```

`git filter-repo` has a flag made to copy this behaviour. Its BFG cheat sheet
converts `--delete-files id_{dsa,rsa}` to
`git filter-repo --use-base-name --path id_dsa --path id_rsa --invert-paths`,
and says why: BFG "operates directly on tree objects, which have no notion of
their leading path". Try it 2 uses that flag so you can see what a name-only
match removes. It shows `filter-repo`, not BFG.

> **Try it 2 — name against path, with `filter-repo` as the stand-in** · about
> 7 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once. The first
> line prints a message if `git-filter-repo` is missing.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> command -v git-filter-repo > /dev/null || echo "git-filter-repo is not on PATH: install it first (Demo 23a, Part 2)"
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> echo "app" > app.js && echo "root config" > config.js
> mkdir -p vendor/legacy && echo "legacy config" > vendor/legacy/config.js
> git add -A && git commit -q -m "Add files"
> cd .. && git clone -q --bare src origin.git
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C src ls-files
> # app.js
> # config.js
> # vendor/legacy/config.js
> ```
>
> **Task 1 — by path: only the root file goes**
>
> ```bash
> git clone -q origin.git w1 && cd w1
> git filter-repo --path config.js --invert-paths > ../o1.txt 2>&1
> git ls-tree -r --name-only HEAD
> # app.js
> # vendor/legacy/config.js
> cd ..
> ```
>
> *Shows:* `config.js` is the path of the top-level file only.
>
> **Task 2 — by name: both go**
>
> ```bash
> git clone -q origin.git w2 && cd w2
> git filter-repo --use-base-name --path config.js --invert-paths > ../o2.txt 2>&1
> git ls-tree -r --name-only HEAD
> # app.js
> cd ..
> ```
>
> *Shows:* with `--use-base-name`, `config.js` means any file with that name,
> so `vendor/legacy/config.js` went too. This is the match BFG's
> `--delete-files config.js` is documented to make.
>
> **Task 3 — a full path, to keep the other one**
>
> ```bash
> git clone -q origin.git w3 && cd w3
> git filter-repo --path vendor/legacy/config.js --invert-paths > ../o3.txt 2>&1
> git ls-tree -r --name-only HEAD
> # app.js
> # config.js
> cd ..
> ```
>
> *Shows:* removing only the nested file needs a path, which BFG's option check
> does not accept. For that case, use `filter-repo` (Part 4).
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — BFG `--strip-blobs-bigger-than` and `--strip-biggest-blobs` (Documentation-based)

```
NAME
  --strip-blobs-bigger-than, --strip-biggest-blobs — remove large blobs from
  history (BFG; not run in this review)

SYNTAX
  java -jar bfg.jar --strip-blobs-bigger-than 100M <repo>.git
  java -jar bfg.jar --strip-biggest-blobs 100 <repo>.git

OPTIONS
  <size>   a number with a unit, for example 128K, 1M
  <n>      how many of the biggest blobs

WHY
  A repository bloated by files that should never have been committed.

PRECONDITION
  # Blobs in the latest commit are protected by default (Part 1): a big file
  #   still in HEAD stays.
  # The size options read packed objects; BFG's source warns when it finds none.

SCENARIOS
  Shrinking a repository after someone committed a build output or a video.

WHAT IT DOES
  Replaces each matching blob with a small `<name>.REMOVED.git-id` file holding
  the old blob id, and counts as a non-private rewrite (it adds `Former-commit-id`
  footers).
```

Try it 3 finds the big blobs with plain Git, and then shows what a size filter
does to the latest commit when nothing protects it:

> **Try it 3 — find the large blobs, and strip them with `filter-repo`** · about
> 6 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> command -v git-filter-repo > /dev/null || echo "git-filter-repo is not on PATH: install it first (Demo 23a, Part 2)"
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> echo small > small.txt
> head -c 3000 /dev/zero | tr '\0' a > big.bin
> git add -A && git commit -q -m "Add files"
> git rm -q big.bin && git commit -q -m "Remove big.bin"
> head -c 3000 /dev/zero | tr '\0' b > big2.bin
> git add -A && git commit -q -m "Add big2.bin"
> cd .. && git clone -q --bare src origin.git
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C src log --oneline | wc -l
> # 3
> ```
>
> **Task 1 — which blobs are big, anywhere in history**
>
> ```bash
> cd src
> git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectsize) %(rest)' | grep '^blob' | sort -k2,2nr -k3,3
> # blob 3000 big.bin
> # blob 3000 big2.bin
> # blob 6 small.txt
> cd ..
> ```
>
> *Shows:* `big.bin` is not in the latest commit and still takes space in
> history; `big2.bin` is in the latest commit.
>
> **Task 2 — strip everything over 1 KB**
>
> ```bash
> git clone -q origin.git w && cd w
> git filter-repo --strip-blobs-bigger-than 1K > ../o.txt 2>&1; echo $?
> # 0
> git ls-tree -r --name-only HEAD
> # small.txt
> git log --oneline | wc -l
> # 1
> cd ..
> ```
>
> *Shows:* `filter-repo` applied the size filter to the latest commit too:
> `big2.bin` is gone, and two commits that became empty were dropped. BFG's
> default is the opposite for the latest commit: it keeps `big2.bin` (Part 1).
> You would remove it with an ordinary commit first.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — BFG `--replace-text` (Documentation-based)

```
NAME
  --replace-text — replace matching text in file contents, in every commit
  (BFG; not run in this review)

SYNTAX
  java -jar bfg.jar --replace-text <file> <repo>.git

OPTIONS
  <file>   one expression per line. A line is a literal by default; prefixes
           `regex:` and `glob:` are supported; `==>` gives the replacement.

WHY
  A secret that sits inside a file that must stay.

PRECONDITION
  # The latest commit is protected by default (Part 1).
  # BFG filters only files up to a size threshold, and you can limit it with
  #   --filter-content-including and --filter-content-excluding.

SCENARIOS
  A token inside a configuration file.

WHAT IT DOES
  Rewrites each matching text to the replacement, `***REMOVED***` if none is
  given. Counts as private data removal.
```

`filter-repo` took this idea and file format. Its cheat sheet notes one
difference: in a `regex:` line with `==>`, `filter-repo` writes `\1` where BFG
writes `$1`. Try it 4 replays the part both share:

> **Try it 4 — the default replacement text** · about 4 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> command -v git-filter-repo > /dev/null || echo "git-filter-repo is not on PATH: install it first (Demo 23a, Part 2)"
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> printf 'token=abc123\nname=taskflow\n' > config.js
> git add -A && git commit -q -m "Add config"
> cd .. && git clone -q --bare src origin.git
> printf 'abc123\n' > p.txt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat p.txt
> # abc123
> ```
>
> **Task 1 — a literal, no replacement given**
>
> ```bash
> git clone -q origin.git w && cd w
> git filter-repo --replace-text ../p.txt > ../o.txt 2>&1; echo $?
> # 0
> git show HEAD:config.js
> # token=***REMOVED***
> # name=taskflow
> ```
>
> *Shows:* a plain line is a literal, and the replacement is `***REMOVED***`,
> the same default BFG's usage page names. The rest of the file is untouched.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — the manual cleanup after a ref-moving rewrite

```
NAME
  git reflog expire, git gc --prune=now — delete the objects a rewrite left
  behind

SYNTAX
  git reflog expire --expire=now --all
  git gc --prune=now --aggressive

OPTIONS
  --expire=now   drop all reflog entries
  --prune=now    delete unreferenced objects now, not after the grace period

WHY
  BFG's usage page says BFG "doesn't physically delete the unwanted stuff"
  and gives this line to run in the mirror.

PRECONDITION
  # Every ref must have moved: a tag or another branch that still reaches the
  #   old commit keeps the object (Try it 5).
  # A bare repository keeps no reflog by default, so `reflog expire` has
  #   nothing to do there (Try it 5).
  # The server's copy is a different repository: pushing moves its refs, and
  #   its objects go when it runs its own gc (Part 3, Step 6).

SCENARIOS
  The last step of any cleanup that moves refs and does not repack, as BFG's
  page describes it.

WHAT IT DOES
  Removes the reflog entries and then deletes whatever no ref reaches.
```

> **Try it 5 — refs moved, objects still there** · about 6 minutes
>
> The `update-ref` lines stand in for a tool that moves refs and deletes
> nothing, which is what BFG's page says it does.
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> echo "app v1" > app.js && git add -A && git commit -q -m "Add app"
> echo "TOKEN=abc123" > secrets.env && git add -A && git commit -q -m "Add secrets.env"
> git tag v1
> git rm -q secrets.env && git commit -q -m "Remove secrets.env"
> git rev-parse v1:secrets.env > ../blob.txt
> cd .. && git clone -q --mirror src m.git
> git -C m.git config user.name tryit && git -C m.git config user.email tryit@lab.local
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C m.git reflog | wc -l
> # 0
> ```
>
> **Task 1 — move `main` to a history without the secret**
>
> ```bash
> new=$(git -C m.git commit-tree 'main^{tree}' -m "Clean history")
> git -C m.git update-ref refs/heads/main $new
> git -C m.git log --all --oneline -- secrets.env | sed 's/^[0-9a-f]* //'
> # Add secrets.env
> git -C m.git cat-file -e $(cat blob.txt) && echo present
> # present
> ```
>
> *Shows:* `main` is clean, and the old commit is still found: the tag `v1`
> points at it. A mirror carries tags, so a cleanup that skips them is not
> finished.
>
> **Task 2 — the cleanup line, with the tag still there**
>
> ```bash
> git -C m.git reflog expire --expire=now --all
> git -C m.git gc -q --prune=now --aggressive
> git -C m.git cat-file -e $(cat blob.txt) && echo present
> # present
> ```
>
> *Shows:* neither step helped: this repository has no reflog (the baseline
> count was 0), and the tag still reaches the object.
>
> **Task 3 — move the tag too**
>
> ```bash
> git -C m.git tag -d v1 > /dev/null
> git -C m.git gc -q --prune=now
> git -C m.git cat-file -e $(cat blob.txt) 2>/dev/null || echo gone
> # gone
> ```
>
> *Shows:* with every ref moved, `gc` deletes the object. (In practice you
> would move the tag to the rewritten commit, not delete it.)
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Reference — the protection options (Documentation-based, no Try it)

BFG's protection has no counterpart in Git or `filter-repo`: the `filter-repo`
cheat sheet says its author left the "protection" and "non-private" features
out on purpose, so that "any filters you specify will also be applied to HEAD".
So there is nothing to replay with a stand-in, and this review cannot show
BFG's output. From the source and the usage page:

```
bfg --delete-files secrets.env repo.git          # blobs in HEAD's tree are kept
bfg --protect-blobs-from main,release repo.git   # protect those refs' latest blobs
bfg --no-blob-protection --delete-files secrets.env repo.git   # also change HEAD
```

If the latest commit is dirty, the usage page says to "fix up your working copy"
and commit that first, then run BFG for the history.

---

## Part 3 — Walkthrough: A BFG-Style Cleanup, With Stand-Ins

One continuous run in `src/`, as `demoit`. It follows the order of BFG's usage
page (mirror, clean, cleanup line, push) and uses `git filter-repo` for the
cleaning step, because BFG was not run. Steps 6 and 7 hold the lesson that
applies to any tool: pushing does not clean the server's copy. Each step's
block holds commands only; the **Expected:** line says what to look for.

### Step 1 — Make the repository and the "server"

```bash
cd ~/git-mastery-labs/23b-bfg-repo-cleaner/src
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "app v1" > app.js
git add -A && git commit -q -m "Add app"
echo "TOKEN=abc123" > secrets.env
git add -A && git commit -q -m "Add secrets.env"
git rev-parse HEAD:secrets.env > ../blob.txt
git rm -q secrets.env && git commit -q -m "Remove secrets.env"
cd ..
git clone -q --bare taskflow origin.git
git -C origin.git cat-file -e $(cat blob.txt) && echo present
```

**Expected:** `present`. The latest commit is already clean, as BFG's page
asks.

### Step 2 — Clone a mirror

```bash
git clone -q --mirror origin.git mirror.git
git -C mirror.git rev-parse --is-bare-repository
git -C mirror.git config --get remote.origin.mirror
```

**Expected:** `true` and `true`.

### Step 3 — Look at the blob sizes

```bash
git -C mirror.git rev-list --objects --all | git -C mirror.git cat-file --batch-check='%(objecttype) %(objectsize) %(rest)' | grep -c '^blob'
```

**Expected:** `2`: two distinct blobs, `app.js` and `secrets.env`. Nothing here
is large; this is the command to find large ones (Try it 3).

### Step 4 — Clean (stand-in for the BFG run)

```bash
cd mirror.git
git filter-repo --path secrets.env --invert-paths > ../o4.txt 2>&1; echo $?
git log --all --oneline -- secrets.env | wc -l
git remote | wc -l
cd ..
```

**Expected:** `0`, `0`, `0`: it ran, no commit touches the file any more, and
`filter-repo` removed the `origin` remote. (BFG would not do the last; this is
the stand-in's behaviour.)

### Step 5 — Push everything back

```bash
cd mirror.git
git remote add origin ../origin.git
git push --force --mirror origin 2>&1 | grep -c "forced update"
cd ..
git -C origin.git log --all --oneline -- secrets.env | wc -l
```

**Expected:** a count of forced updates (`1`), then `0`. This is the command
`filter-repo --sensitive-data-removal` prints as a next step; a mirror clone
that still had its `origin` setting would do it with `git push`.

### Step 6 — The server's copy still holds the object

```bash
git -C origin.git cat-file -e $(cat blob.txt) && echo present
```

**Expected:** `present`. Pushing moved the server's refs; it did not delete the
old objects. Where the server is a hosting service, they go when the service
cleans up; GitHub's page says to contact support in some cases (Demo 23a,
Part 1; documentation, not run here). For this local stand-in you run the
cleanup yourself.

### Step 7 — Clean the stand-in server

```bash
git -C origin.git reflog expire --expire=now --all
git -C origin.git gc -q --prune=now
git -C origin.git cat-file -e $(cat blob.txt) 2>/dev/null || echo gone
```

**Expected:** `gone`.

---

## Part 4 — Decision Guide

*The BFG column is documentation-based (Part 1). The others were run in Demo
23a and in the Try it units here.*

| | `git filter-branch` | `git filter-repo` | BFG |
|---|---|---|---|
| Scope | Anything you can script | Paths, text, blobs, renames, restructures | Delete files and folders by name, strip blobs, replace text, convert to LFS |
| Matching | What your filter says | Full paths; `--use-base-name` for names (Try it 2) | Name or glob only, never a path |
| Latest commit | Rewritten like the rest | Rewritten like the rest (Try it 3) | Protected by default; `--no-blob-protection` |
| What it checks | Warns, keeps `refs/original/` (Demo 23a) | Fresh clone, or `--force` (Demo 23a) | Nothing in the source about the clone type; the page says use a mirror |
| After the run | Old objects stay until the three steps (Demo 23a) | Repacks and deletes the old objects (Demo 23a) | Refs updated, objects stay; run the cleanup line (Try it 5) |
| `origin` | Unchanged | Removed unless `--sensitive-data-removal` (Demo 23a) | Not stated in the sources read |
| Commit messages | Unchanged | Unchanged | Footer and `[formerly ...]` for size strips; none for file or text removal |
| Needs | Git | Python script | Java 11+ and the jar |

| Situation | Choose | Why |
|---|---|---|
| Remove one file at one path | `filter-repo` | Full paths (Try it 2, Task 3) |
| Remove every file named `id_rsa` anywhere | Either: BFG `--delete-files`, or `filter-repo --use-base-name` | Both match by name (Try it 2, Task 2) |
| The latest commit still has the secret | Commit its removal first, then either tool; with BFG that is required | BFG protects it; `filter-repo` rewrites it (Try it 3) |
| Shrink a repository, keep what is in HEAD | BFG | Its default protects the latest blobs |
| Shrink a repository, drop big files from HEAD too | `filter-repo --strip-blobs-bigger-than` | Applied to the latest commit too (Try it 3) |
| Old commit ids must not stay in messages | A file, folder or text removal in BFG, or `filter-repo` | Those add no footer (Part 1); a size strip does, unless `--private` |
| You cannot install Python or Java | `filter-branch` and the three steps | Built in (Demo 23a) |
| A real credential was pushed | Rotate it first | None of these undoes exposure (Demo 23a, Part 1) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# BEFORE
# ─────────────────────────────────────────────────────
java -version                               # 11 or later, to run BFG
git clone --mirror <url> <name>.git         # a bare copy of every ref
git -C <name>.git config --get remote.origin.mirror
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectsize) %(rest)' | grep '^blob' | sort -k2,2nr -k3,3 | head

# ─────────────────────────────────────────────────────
# BFG (documentation-based; not run in this review)
# ─────────────────────────────────────────────────────
# java -jar bfg.jar --delete-files <name-or-glob> <repo>.git
# java -jar bfg.jar --strip-blobs-bigger-than 100M <repo>.git
# java -jar bfg.jar --replace-text <file> <repo>.git
# java -jar bfg.jar --no-blob-protection ...

# ─────────────────────────────────────────────────────
# STAND-INS REPLAYED HERE
# ─────────────────────────────────────────────────────
git filter-repo --use-base-name --path <name> --invert-paths
git filter-repo --strip-blobs-bigger-than 1M
git filter-repo --replace-text <file>

# ─────────────────────────────────────────────────────
# AFTER
# ─────────────────────────────────────────────────────
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git cat-file -e <blob-id> && echo present      # the real test
git push --force --mirror origin               # send every ref
```

---

## What You Learned

- ✅ Read BFG's options and defaults from its source and usage page, and what
  was not verified (Part 1)
- ✅ Saw that a push from a mirror forces every ref and deletes the ones you
  removed (Try it 1)
- ✅ Saw what a name-only match removes, and what a path match keeps (Try it 2)
- ✅ Found large blobs with plain Git, and saw a size filter take the latest
  commit too (Try it 3)
- ✅ Replayed the default replacement text (Try it 4)
- ✅ Saw old objects survive a ref move, held by a tag and by a server's copy
  (Try it 5, Part 3)

---

## Key Takeaways

1. **BFG matches names, not paths.** Part 1 (its source rejects a `/`), and the Git-level effect in Try it 2: by name, `config.js` removed the nested file too, and only a full path kept it.

2. **BFG protects the blobs in your latest commit.** Part 1 (usage page and source): the file stays unless you commit its removal first, or pass `--no-blob-protection`. `filter-repo` does the opposite (Try it 3).

3. **The mirror is a recommendation, and a push from it is forceful.** Part 1: nothing in BFG's source checks the clone type. Try it 1: a plain `git push` forced `main` and deleted `feature` on the server.

4. **A ref-moving rewrite leaves the objects.** Try it 5: the tag kept the object, a bare mirror had no reflog for `reflog expire` to expire, and only once every ref had moved did `gc` delete it.

5. **Pushing does not clean the server.** Part 3, Step 6: after the forced push the server still had the blob. Its own cleanup removes it.

6. **A size strip leaves marks.** Part 1 (source): a `.REMOVED.git-id` file for each stripped blob, and `Former-commit-id` footers. File, folder and text removal add no footer.

7. **Rotation comes first.** None of the three tools undoes exposure (Demo 23a).

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git clone --mirror <url> <name>.git` | A bare copy of every ref |
| `git push` (from a mirror) | Force every ref to match and delete removed ones |
| `git push --force --mirror origin` | The same, from any repository |
| `git rev-list --objects --all \| git cat-file --batch-check=...` | List every object with its size |
| `git filter-repo --use-base-name --path <n> --invert-paths` | Remove by name (BFG's match) |
| `git filter-repo --strip-blobs-bigger-than <size>` | Strip large blobs, latest commit included |
| `git filter-repo --replace-text <file>` | Replace text; default `***REMOVED***` |
| `git reflog expire --expire=now --all` | Drop reflog entries |
| `git gc --prune=now --aggressive` | Delete unreferenced objects |
| `git cat-file -e <blob-id>` | Is the object still there? |
| `java -jar bfg.jar ...` | BFG (documentation-based) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| BFG: `*** Can only match on filename, NOT path ***` | A `/` in a `--delete-files` or `--delete-folders` expression (source text) | Give a name or glob; for one path, use `filter-repo --path` |
| A same-named file elsewhere also disappeared | Name-only matching (Try it 2) | Restore from backup and use a path-aware tool |
| The secret is still in the latest commit after BFG | Protected by default | Commit its removal first, or `--no-blob-protection` |
| Size strip found nothing | The size options read packed objects (source warning) | `git gc`, then run again |
| The "removed" object is still in the mirror | A tag or branch still reaches it, or no `gc` ran (Try it 5) | Move every ref, then `git gc --prune=now` |
| `reflog expire` seems to do nothing in the mirror | A bare repository has no reflog by default (Try it 5) | Expected; `gc --prune=now` is the step that matters |
| The server still has the old object after a forced push | Pushing moves refs only (Part 3, Step 6) | The server's own cleanup; for a hosting service, its support route |
| A plain `git push` deleted a branch | The repository is a mirror (Try it 1) | Check `git for-each-ref` in the mirror before pushing |
| `filter-repo` left no `origin` | It removes it (Demo 23a) | `git remote add origin <url>` |

---

## Break-Fix Scenario

The first three commands are replayed; the last three are documentation-based.
The `filter-repo` commands need the tool on `PATH`.

```bash
mkdir -p ~/git-mastery-labs/23b-bfg-repo-cleaner/src/break-fix
cd ~/git-mastery-labs/23b-bfg-repo-cleaner/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "app" > app.js && echo "root config" > config.js
mkdir -p vendor/legacy && echo "legacy config" > vendor/legacy/config.js
git add -A && git commit -q -m "Add files"
echo "SECRET=xyz" > secret.txt && git add -A && git commit -q -m "oops, a secret"
git tag v1
git rm -q secret.txt && git commit -q -m "Remove secret.txt"
git branch old-feature HEAD~2
git clone -q --bare . ../break-fix-origin.git
git clone -q --mirror ../break-fix-origin.git ../bf-mirror.git
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — "clean the mirror", then push
cd ../bf-mirror.git
git config user.name "demoit" && git config user.email "demoit@lab.local"
new=$(git commit-tree 'main^{tree}' -m "Clean history")
git update-ref refs/heads/main $new
git update-ref -d refs/heads/old-feature
git push 2>&1 | grep -E "deleted|forced" | sed 's/[0-9a-f]\{7,\}/<h>/g'

# Command 2 — the "clean" mirror still has the secret
git log --all --oneline -- secret.txt | sed 's/^[0-9a-f]* //'
git reflog expire --expire=now --all && git gc -q --prune=now --aggressive
git cat-file -e $(git -C ../break-fix rev-parse v1:secret.txt) && echo present

# Command 3 — remove one config.js "by name"
cd ..
git clone -q break-fix-origin.git bf-fresh && cd bf-fresh
git filter-repo --use-base-name --path config.js --invert-paths > ../o3.txt 2>&1
git ls-tree -r --name-only HEAD
```

```
# Scenario 4 (documentation-based) — bfg --delete-files secrets.env, and the
# latest commit still holds secrets.env. Is it removed from the latest commit?

# Scenario 5 (documentation-based) — bfg --delete-files config/secrets.env

# Scenario 6 (documentation-based) — a size strip, then someone finds
# "Former-commit-id" footers and files named *.REMOVED.git-id
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Command 1 — a push from a mirror**

```
 + <h>...<h> main -> main (forced update)
 - [deleted]         old-feature
```

The push deleted `old-feature` on the server too, and forced `main`, with no
warning. A mirror push makes the server match (Try it 1).

Fix: before pushing, list the mirror's refs (`git for-each-ref`) and keep only
the deletions you mean.

---

**Command 2 — "clean", but the secret is still there**

```
oops, a secret
present
```

The tag `v1` still points at the old commit, so `gc` could not delete the
object. The mirror had no reflog for `reflog expire` to touch (Try it 5).

Fix: move or delete every ref that reaches the old history, tags included, then
`git gc --prune=now`.

---

**Command 3 — a name match removes more than the one file**

```
app.js
```

`--use-base-name` removed `vendor/legacy/config.js` as well as the top-level
`config.js`. Name-only matching is what BFG's `--delete-files` documents.

Fix: for one file, use its path, `--path config.js --invert-paths` (Try it 2).

---

**Scenario 4 (documentation-based)**

No. BFG protects the blobs in the latest commit and leaves them (usage page and
source). It prints the protected objects. Commit the removal first, or pass
`--no-blob-protection`.

---

**Scenario 5 (documentation-based)**

BFG's option check fails with `*** Can only match on filename, NOT path ***`.
Use `--delete-files secrets.env`, knowing it matches every file of that name,
or use `git filter-repo --path config/secrets.env --invert-paths`.

---

**Scenario 6 (documentation-based)**

A size-based strip is a non-private rewrite in BFG's source: it adds a
`Former-commit-id` footer to changed commits and leaves a
`<name>.REMOVED.git-id` file in place of each stripped blob. If old ids should
not remain, use `--private`, or a file, folder or text removal, which add no
footer.

</details>

---

## Interview Prep

**Q1. A teammate wants to remove `src/config/secrets.env` with BFG. What happens?**
BFG's option check rejects an expression with a `/` (source; the message is `*** Can only match on filename, NOT path ***`). They can pass `secrets.env`, which matches every file of that name in every directory. For one path, `git filter-repo --path src/config/secrets.env --invert-paths` takes a full path (Try it 2). BFG itself was not run in this review.

**Q2. The secret is in the latest commit too. Does BFG remove it from there?**
Not by default. BFG protects the blobs in the latest commit of `HEAD` (`--protect-blobs-from` changes the refs), says so in its report, and the usage page tells you to commit the removal first. `--no-blob-protection` turns it off. `filter-repo` has no such protection (Try it 3).

**Q3. Why does BFG's page tell you to use a mirror clone?**
So that every branch and tag is cleaned, and the push updates all of them. BFG's source does not check for it, so it is a workflow recommendation. A push from a mirror forces every ref and deletes the ones you removed (Try it 1).

**Q4. BFG finished and you pushed. Is the secret gone from the server?**
Not necessarily. BFG's page says it updates refs and does not delete objects, hence the `reflog expire` and `gc` line. A push moves the server's refs, and the server's old objects stay until it cleans up (Part 3, Step 6). Check each repository with `git cat-file -e`. Rotate the credential regardless.

**Q5. When do you choose BFG over `filter-repo`?**
When the job is one of its three (files by name, big blobs, text) and you want the latest commit protected by default, and Java is fine. `filter-repo` when you need paths, renames or restructures, when you want the filter applied to the latest commit too, or when it should clean up after itself. The BFG column of Part 4 comes from its source and page; the speed claim on its page was not measured.

**Q6. What marks does a BFG size strip leave?**
By the source: a `<name>.REMOVED.git-id` file for each stripped blob, and a `Former-commit-id` footer on changed commits, unless `--private`. File, folder and text removal add no footer.

---

## What's Next

**Next: Demo 24 — GC & Internals Maintenance.** Why the `reflog expire` and
`gc --prune=now` pair from Demos 23a and 23b works, in that order, and what
`git prune` and `gc --auto` do.

After it, Section 6 is expected to close with Git hooks (Demo 25a) and Husky,
lint-staged and commitlint (Demo 25b). Neither has been reviewed, so this is
unchecked.

---

## References

| Topic | Resource |
|---|---|
| BFG Repo-Cleaner repository (source, README) | https://github.com/rtyley/bfg-repo-cleaner |
| BFG usage page (the repository's `gh-pages` branch) | https://rtyley.github.io/bfg-repo-cleaner/ |
| `git-filter-repo`: cheat sheet for converting from BFG | https://github.com/newren/git-filter-repo/blob/main/Documentation/converting-from-bfg-repo-cleaner.md |
| git-clone documentation (`--mirror`) | https://git-scm.com/docs/git-clone |
| git-gc documentation | https://git-scm.com/docs/git-gc |

---

## Appendix — Anki Cards

**23b-bfg-repo-cleaner-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::23b-bfg-repo-cleaner
#separator:Comma
#columns:Front,Back,Tags
"What does BFG's --delete-files match on?","The file NAME or a glob only. A '/' in the expression fails BFG's option check, and every file with that name is matched, in any directory (source and usage page; not run here).","demo23b bfg name-only"
"What did a name-only match remove in the filter-repo stand-in?","--use-base-name --path config.js --invert-paths removed the top-level config.js and vendor/legacy/config.js. A plain --path config.js removed only the top-level one.","demo23b bfg basename filter-repo"
"What does BFG do with the blobs in your latest commit by default?","It protects them (HEAD by default): they stay, and its report lists them. --protect-blobs-from changes the refs; --no-blob-protection allows changing them.","demo23b bfg protection"
"What does filter-repo do with the latest commit?","It applies the filter there too: --strip-blobs-bigger-than 1K removed big2.bin from the latest commit. Its author left BFG's protection out on purpose.","demo23b filter-repo head"
"Does BFG's source require a mirror clone?","No. The usage page recommends a fresh --mirror clone; nothing in the source checks for bare or mirror.","demo23b bfg mirror"
"What does a plain git push from a mirror clone do?","It forces every ref to match and deletes on the server the refs you deleted in the mirror, with no --force given.","demo23b mirror push"
"What does BFG's page say it does and does not do to objects?","It updates commits, branches and tags but does not physically delete the unwanted data; run git reflog expire --expire=now --all && git gc --prune=now --aggressive.","demo23b bfg gc"
"Why did gc not delete the secret in a mirror after a rewrite?","A tag still reached it. A bare mirror has no reflog by default, so reflog expire had nothing to do; every ref had to move.","demo23b gc tag mirror"
"After a forced push of cleaned history, does the server still hold the object?","Yes. Push moves the server's refs; its old objects go when it runs its own gc.","demo23b push server-copy"
"What does a BFG size strip leave behind?","A <name>.REMOVED.git-id file holding the old blob id, and a Former-commit-id footer on changed commits (unless --private). File, folder and text removal add no footer.","demo23b bfg removed-git-id footer"
"What is BFG's default replacement for --replace-text?","***REMOVED***; a line may carry 'regex:' or 'glob:' and '==>' for another replacement. filter-repo shares the default.","demo23b bfg replace-text"
"Which Java does BFG need?","Java 11 or later, per its usage page; 1.14.0 was the last version for Java 8.","demo23b bfg java"
"Why was BFG not run in this review?","Its jar comes from Maven Central, which the container could not reach. Claims about it are labelled documentation-based, with Git-level stand-ins replayed.","demo23b bfg not-run"
"How do you list the biggest blobs in a repository with plain Git?","git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectsize) %(rest)' | grep '^blob' | sort -k2,2nr","demo23b rev-list cat-file sizes"
```

---

## Appendix — Quiz

**23b-bfg-repo-cleaner-quiz.md:**

````markdown
# Quiz — Demo 23b: BFG Repo-Cleaner

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 24.

---

**Q1.** What does BFG's `--delete-files` match on?

- A) A full path from the top of the repository
- B) A name or glob, never a path
- C) The file's contents
- D) The file's size

<details>
<summary>Answer</summary>

**B** — Part 1 (documentation-based: BFG's option check rejects a `/`).

</details>

---

**Q2.** In Try it 2, which command removed both `config.js` files?

- A) `git filter-repo --path config.js --invert-paths`
- B) `git filter-repo --use-base-name --path config.js --invert-paths`
- C) `git filter-repo --path vendor/legacy/config.js --invert-paths`
- D) `git rm config.js`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q3.** By default, what does BFG do with a secret that is in the latest commit?

- A) Removes it with the rest
- B) Leaves it: the blobs in the latest commit are protected
- C) Stops with an error
- D) Moves it to a new branch

<details>
<summary>Answer</summary>

**B** — Part 1 (usage page and source; not run here).

</details>

---

**Q4.** What did `git filter-repo --strip-blobs-bigger-than 1K` do to a big
file in the latest commit (Try it 3)?

- A) Kept it
- B) Moved it to LFS
- C) Asked first
- D) Removed it

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2: `filter-repo` has no protection.

</details>

---

**Q5.** Does BFG's source check that the repository is a mirror clone?

- A) Yes, and refuses otherwise
- B) Yes, but only a warning
- C) No: the usage page recommends it
- D) Only for repositories over 1 GB

<details>
<summary>Answer</summary>

**C** — Part 1.

</details>

---

**Q6.** What did a plain `git push` from the mirror in Try it 1 do?

- A) Pushed `main` only
- B) Was refused
- C) Pushed only new refs
- D) Forced `main` and deleted `feature` on the server

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2.

</details>

---

**Q7.** After the refs moved in a mirror, `git cat-file -e` still found the
secret. What held it?

- A) The reflog
- B) The tag `v1`
- C) The working folder
- D) The index

<details>
<summary>Answer</summary>

**B** — Try it 5, Task 1. A bare mirror had no reflog.

</details>

---

**Q8.** After a forced push of cleaned history, is the old blob gone from the
server?

- A) Yes, immediately
- B) Only for tags
- C) No: the server's objects stay until its own cleanup
- D) Only with `--aggressive`

<details>
<summary>Answer</summary>

**C** — Part 3, Step 6.

</details>

---

**Q9.** What is the default replacement text for `--replace-text`?

- A) Nothing
- B) `REDACTED`
- C) `XXXX`
- D) `***REMOVED***`

<details>
<summary>Answer</summary>

**D** — Try it 4 (BFG's page names the same default).

</details>

---

**Q10.** What does a BFG size strip leave in place of a blob (per its source)?

- A) A `<name>.REMOVED.git-id` file
- B) An empty file with the same name
- C) A symbolic link
- D) Nothing

<details>
<summary>Answer</summary>

**A** — Part 1 (documentation-based).

</details>

---

**Q11.** Which Java does BFG's usage page ask for?

- A) Java 6
- B) Java 8 only
- C) Java 11 or later
- D) Any version

<details>
<summary>Answer</summary>

**C** — Prerequisites.

</details>

---

**Q12.** Why was BFG not run in this review?

- A) It does not work on Linux
- B) The jar could not be downloaded from Maven Central in the container
- C) It requires a licence
- D) It needs Python

<details>
<summary>Answer</summary>

**B** — hence the documentation-based labels and the stand-ins.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 24 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````