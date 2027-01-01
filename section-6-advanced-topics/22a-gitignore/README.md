# Demo 22a — .gitignore Mastery

## Overview

Every demo so far has assumed you know how to keep build output, secrets and
operating-system junk out of Git. This demo is where that assumption is
earned. `.gitignore` looks simple, a text file of patterns, and it has sharp
edges: a negation that silently does nothing, a pattern that matches at a
depth you did not mean, a file that stays tracked however many patterns you
add, and a diagnostic command whose exit status means different things in
different forms. Each of those is reproduced here on Git 2.56.1, not only
described.

This demo goes deeper into theory than a typical syntax list, because the
traps all come from a few mechanisms and the mechanisms are worth seeing.

> **Back to the object model:** "tracked" means "has an entry in the index". The index, and how `git add` and `git rm --cached` change it, are in Demo 04.

**What this demo covers:**

- Pattern syntax: comments, `*`, `?`, `[...]`, `**`, the trailing slash, the
  leading and middle slash, and `!`
- **The most common `.gitignore` bug**: a negation inside an excluded
  directory does nothing. Two natural-looking fixes are tested: one fails
  and one works
- Anchored and unanchored patterns, and the depth each one matches
- Why a tracked file stays tracked, and what to do about it
- The ignore sources and the order they win in: a nested `.gitignore`, the
  parent `.gitignore`, `.git/info/exclude`, and the global file
- `git check-ignore`: its three forms, what each prints, and what each exit
  status means
- Adding an ignored file anyway (`git add -f`)

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 04 complete | Staging area; tracked and untracked files | You can say how an untracked file differs from an ignored one |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> The walkthrough uses one local repository, `src/taskflow/`. Nothing in this
> demo changes your own Git configuration: the global-ignore step uses a
> setting in the repository, which Git reads the same way.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Pattern syntax | `#` comment, `*` any run of characters, `?` one character, `[ab]` one of a set, `**` any number of directories, trailing `/` directories only, `!` re-include (Try it 1, 3) |
| Negation inside an excluded directory | `vendor/` then `!vendor/pkg/file.txt` does nothing; so does `vendor/*` then `!vendor/pkg/file.txt`, because `vendor/pkg` is itself matched; `vendor/*` then `!vendor/pkg/` works (Try it 2) |
| Anchoring | A pattern with no slash except a trailing one matches at any depth; a slash at the start or in the middle ties it to the directory that holds the `.gitignore` (Try it 3) |
| Already-tracked files | `.gitignore` does not apply to a file Git already tracks, and `git check-ignore` stays silent about it until it is untracked (Try it 4) |
| Ignore sources | Nested `.gitignore` over a parent one, over `.git/info/exclude`, over the global file (Try it 5) |
| `git check-ignore` exit status | 0 when any path given is ignored, 1 when none is. `-v` prints the deciding pattern, a negation too, and its exit status still follows ignored-or-not; `-v` and `-q` cannot be combined (Try it 6) |
| Forcing an ignored file | `git add` refuses an ignored path and names `-f`; a force-added file is tracked from then on (Try it 1, 4) |

---

## Directory Structure

```
22a-gitignore/
├── README.md                # this file
├── 22a-gitignore-anki.csv   # Anki flashcard deck
├── 22a-gitignore-quiz.md    # standalone quiz
└── src/
    ├── try-it/              # created by the Try it units
    ├── taskflow/            # the walkthrough's repository
    ├── global-ignore        # the walkthrough's stand-in global ignore file
    └── break-fix/           # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the .gitignore files created inside taskflow/ as lab content)
src/try-it/
src/taskflow/
src/global-ignore
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 21c.*

1. With immutable releases on, in what order do you delete a release and its
   tag?
2. Once an immutable release has used a tag name and both are deleted, can
   the name be used again?
3. After publishing an immutable release, what can still be edited?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** The release first. The tag cannot be deleted while the release exists.

**2.** No. GitHub's page says the name cannot be reused, even if the
repository is deleted and recreated. Release a new version number.

**3.** The title, the notes, and whether it is a pre-release or the latest.
The tag and the attached files are locked.

</details>

---

## Part 1 — What `.gitignore` Controls

Almost every confusion about `.gitignore` comes from one of a few mechanisms,
not from flakiness. `.gitignore` only decides whether Git *offers* to track a
path it does not already know about: it says nothing about a path already in
the index (Try it 4), and when more than one ignore source could apply there
are fixed rules for which wins (Try it 5). Git also does not look inside a
directory it has already excluded, which is behind the most common bug of all
(Try it 2). The rest of this demo reproduces each mechanism.

Pattern syntax, in the order the Git documentation lists it, with the Try it
that shows each:

```
#comment          A line starting with # is a comment (Try it 1)
*.log             * matches any run of characters except /      (Try it 1)
?.tmp             ? matches one character except /              (Try it 1)
[ab].txt          [ab] matches one character of the set         (Try it 1)
build/            a trailing / matches directories only          (Try it 1)
/config/          a leading / ties it to the .gitignore's folder (Try it 3)
a/config/         a slash in the middle also ties it             (Try it 3)
**/temp.cache     **/ matches in any number of directories       (Try it 3)
a/**/z/           /**/ matches zero or more directories between  (Try it 3)
!keep.txt         ! re-includes a path an earlier pattern matched (Try it 2)
```

The last pattern that matches a path decides it.

---

## Part 2 — Command Introductions

### Command introduction — `git check-ignore`

```
NAME
  git check-ignore — show which pattern, if any, decides whether a path is
                     ignored

SYNTAX
  git check-ignore <path>...        print the paths that are ignored
  git check-ignore -q <path>        print nothing; the exit status answers
  git check-ignore -v <path>...     print source:line:pattern for the path
  git check-ignore --no-index <path>  also look at paths that are tracked
  git check-ignore -v -n <path>     with -v, also show paths no pattern matched

OPTIONS
  -q, --quiet     print nothing; use the exit status
  -v, --verbose   print "<file>:<line>:<pattern><TAB><path>" for the pattern
                  that decided the path, including a `!` negation
  -n, --non-matching   with -v, print paths that matched nothing, as
                  "::<TAB><path>"
  --no-index      do not look in the index: a tracked file is judged by the
                  patterns like any other

WHY
  Judging by eye whether a path is ignored goes wrong with negations and
  several ignore sources. This command asks Git, with the same matching Git
  itself uses.

PRECONDITION
  # A path that is tracked prints nothing and gives status 1, whatever the
  #   patterns say, unless --no-index is given (Try it 4).
  # -v and -q cannot be combined: "fatal: cannot have both --quiet and
  #   --verbose" (Try it 6).

SCENARIOS
  Finding which line of which file keeps a file out of `git status`.
  A script that needs to know whether a path is ignored.

WHAT IT DOES
  Runs each path through the ignore sources and prints, depending on the
  form, the ignored paths, nothing, or the deciding pattern. The exit
  status is 0 when one or more of the paths given is ignored, 1 when none
  is, and 128 on a fatal error. (Try it 6 reads all three forms on three
  kinds of path.)
```

Try it 1 uses it on the basic patterns:

> **Try it 1 — the basic patterns, and adding an ignored file** · about 6
> minutes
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
> printf '# comment line, not a pattern\n*.log\nbuild/\n.env\n?.tmp\n[ab].txt\n' > .gitignore
> mkdir -p logs build
> touch logs/debug.log build/out.bin .env x.tmp xx.tmp a.txt c.txt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain | wc -l
> # 3
> ```
>
> **Task 1 — each pattern, and the line that matched**
>
> ```bash
> git check-ignore -v logs/debug.log build/out.bin .env x.tmp a.txt
> # .gitignore:2:*.log	logs/debug.log
> # .gitignore:3:build/	build/out.bin
> # .gitignore:4:.env	.env
> # .gitignore:5:?.tmp	x.tmp
> # .gitignore:6:[ab].txt	a.txt
> ```
>
> *Shows:* `-v` names the file, the line and the pattern. Line 1, the comment,
> is never a match. (The gap before each path is a tab.)
>
> **Task 2 — paths that do not match**
>
> ```bash
> git check-ignore xx.tmp c.txt; echo $?
> # 1
> ```
>
> *Shows:* `?` is exactly one character, so `xx.tmp` is not `?.tmp`, and
> `[ab]` is a set, so `c.txt` is not matched. Nothing is printed and the
> status is 1.
>
> **Task 3 — a trailing slash means directories only**
>
> ```bash
> rm -rf build && touch build
> git check-ignore build; echo $?
> # 1
> git status --porcelain | grep build
> # ?? build
> ```
>
> *Shows:* `build/` matches a directory named `build`, never a file. Once
> `build` is a file, it is not ignored and `git status` offers it.
>
> **Task 4 — add an ignored file**
>
> ```bash
> git add logs/debug.log 2>&1 | head -n 2
> # The following paths are ignored by one of your .gitignore files:
> # logs/debug.log
> git add -f logs/debug.log
> git status --porcelain | grep debug
> # A  logs/debug.log
> ```
>
> *Shows:* `git add` refuses an ignored path (and prints a hint naming `-f`,
> worded differently in older Git versions). With `-f` the file is staged
> anyway, and from then on it is tracked: Try it 4 shows what that means.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Negation, and the Directory Trap

A `!` pattern re-includes something an earlier pattern matched. It has one
rule you cannot work round: **Git does not look inside a directory that is
already excluded.** The Git documentation puts it as "it is not possible to
re-include a file if a parent directory of that file is excluded", and gives
the performance reason.

So the two lines look alike and behave differently:

```
dist/*                    excludes what is IN dist/, not dist/ itself
!dist/important.txt       works: Git still walks into dist/

vendor/                   excludes the directory itself
!vendor/pkg/file.txt      never evaluated: Git does not go in
```

A tempting repair is to change `vendor/` to `vendor/*`. That fixes one level,
and fails at two: `vendor/pkg` is itself something `vendor/*` matches, so the
directory is excluded and the file inside it is out of reach again. The repair
that works re-includes the **directory** first. Try it 2 tests all three.

> **Try it 2 — negation, the trap, and two repairs** · about 8 minutes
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
> mkdir -p dist vendor/pkg
> echo keep > dist/important.txt && echo drop > dist/temp.txt
> echo v > vendor/pkg/file.txt && echo w > vendor/pkg/other.txt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain
> # ?? dist/
> # ?? vendor/
> ```
>
> **Task 1 — a negation that works**
>
> ```bash
> printf 'dist/*\n!dist/important.txt\n' > .gitignore
> git check-ignore -v dist/important.txt dist/temp.txt; echo $?
> # .gitignore:2:!dist/important.txt	dist/important.txt
> # .gitignore:1:dist/*	dist/temp.txt
> # 0
> git status --porcelain --ignored | grep dist
> # ?? dist/
> # !! dist/temp.txt
> ```
>
> *Shows:* `dist/*` excludes the contents, so Git still goes in and line 2 can
> re-include `important.txt`. `-v` prints the negation for it and the
> excluding pattern for `temp.txt`. `git status` lists `dist/` as untracked
> (it holds one visible file) and `temp.txt` as ignored.
>
> **Task 2 — the trap**
>
> ```bash
> printf 'vendor/\n!vendor/pkg/file.txt\n' > .gitignore
> git check-ignore -v vendor/pkg/file.txt
> # .gitignore:1:vendor/	vendor/pkg/file.txt
> ```
>
> *Shows:* the pattern that decided is `vendor/` on line 1. The negation on
> line 2 was never reached: Git did not look inside `vendor/`.
>
> **Task 3 — the repair that looks right, and is not**
>
> ```bash
> printf 'vendor/*\n!vendor/pkg/file.txt\n' > .gitignore
> git check-ignore -v vendor/pkg/file.txt
> # .gitignore:1:vendor/*	vendor/pkg/file.txt
> ```
>
> *Shows:* still ignored, now by `vendor/*`. That pattern matches `vendor/pkg`,
> the directory, so the file inside it is again beyond a negation.
>
> **Task 4 — the repair that works**
>
> ```bash
> printf 'vendor/*\n!vendor/pkg/\n' > .gitignore
> git check-ignore vendor/pkg/file.txt; echo $?
> # 1
> git status --porcelain --untracked-files=all | grep vendor
> # ?? vendor/pkg/file.txt
> # ?? vendor/pkg/other.txt
> ```
>
> *Shows:* re-including the directory `vendor/pkg/` lets Git look inside it,
> and everything inside is now offered.
>
> **Task 5 — keep only one file from inside**
>
> ```bash
> printf 'vendor/*\n!vendor/pkg/\nvendor/pkg/*\n!vendor/pkg/file.txt\n' > .gitignore
> git status --porcelain --ignored --untracked-files=all | grep vendor
> # ?? vendor/pkg/file.txt
> # !! vendor/pkg/other.txt
> ```
>
> *Shows:* to keep one file out of a directory two levels down, re-include
> the directory, exclude its contents again, then re-include the one file.
> Each level needs its own pair.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Depth: Anchored and Unanchored Patterns

A pattern with no `/` (other than a trailing one) matches at **any depth**. A
`/` at the start or in the middle ties the pattern to the directory that holds
the `.gitignore`. That is the opposite of what many people assume: the bare
pattern is the more permissive one.

> **Try it 3 — how deep does a pattern match?** · about 6 minutes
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
> mkdir -p config a/config a/b/config a/x/y/z
> touch config/f.txt a/config/f.txt a/b/config/f.txt
> touch temp.cache a/x/temp.cache a/x/y/z/temp.cache
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain
> # ?? a/
> # ?? config/
> # ?? temp.cache
> ```
>
> **Task 1 — no slash: any depth**
>
> ```bash
> echo "config/" > .gitignore
> git check-ignore config/f.txt a/config/f.txt a/b/config/f.txt
> # config/f.txt
> # a/config/f.txt
> # a/b/config/f.txt
> ```
>
> *Shows:* `config/` matched at the top, one level down and two levels down.
>
> **Task 2 — leading slash: the top only**
>
> ```bash
> echo "/config/" > .gitignore
> git check-ignore config/f.txt a/config/f.txt a/b/config/f.txt
> # config/f.txt
> ```
>
> *Shows:* `/config/` matches only the top-level `config/`.
>
> **Task 3 — a slash in the middle also anchors**
>
> ```bash
> echo "a/config/" > .gitignore
> git check-ignore config/f.txt a/config/f.txt a/b/config/f.txt
> # a/config/f.txt
> ```
>
> *Shows:* `a/config/` is read from the `.gitignore`'s own folder, so it
> matches `a/config/` and not `a/b/config/`.
>
> **Task 4 — `**/` for any depth, explicitly**
>
> ```bash
> echo "/temp.cache" > .gitignore
> git check-ignore -v temp.cache a/x/temp.cache
> # .gitignore:1:/temp.cache	temp.cache
> echo "**/temp.cache" > .gitignore
> git check-ignore -v temp.cache a/x/temp.cache a/x/y/z/temp.cache
> # .gitignore:1:**/temp.cache	temp.cache
> # .gitignore:1:**/temp.cache	a/x/temp.cache
> # .gitignore:1:**/temp.cache	a/x/y/z/temp.cache
> ```
>
> *Shows:* anchored, only the top one matches; with `**/` all three do,
> including the top one, because `**/` also matches zero directories.
>
> **Task 5 — `/**/` between two names**
>
> ```bash
> echo "a/**/z/" > .gitignore
> git check-ignore -v a/x/y/z/temp.cache
> # .gitignore:1:a/**/z/	a/x/y/z/temp.cache
> ```
>
> *Shows:* `a/**/z/` matches a `z` directory under `a` at any depth below it.
>
> **Task 6 — a bare name matches a file and a directory's contents**
>
> ```bash
> echo "cache" > .gitignore
> mkdir -p src/nested/cache && touch src/cache src/nested/cache/tmp
> git check-ignore -v src/cache src/nested/cache/tmp
> # .gitignore:1:cache	src/cache
> # .gitignore:1:cache	src/nested/cache/tmp
> ```
>
> *Shows:* with no slash at all, `cache` matches the file `src/cache` and the
> directory `src/nested/cache/`, so everything inside it too. Add a trailing
> slash to mean directories only (Try it 1, Task 3).
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### A Tracked File Stays Tracked

`.gitignore` is consulted for files Git does not yet track. For a file already
in the index it has no effect: the file keeps showing as modified. And
`git check-ignore` agrees with that, which is easy to miss: it stays silent
for a tracked file, even when a pattern names it, until you pass
`--no-index`.

> **Try it 4 — the file that will not be ignored** · about 6 minutes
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
> echo one > app.js && git add -A && git commit -q -m 'Track app.js'
> echo two >> app.js
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain
> #  M app.js
> ```
>
> **Task 1 — add it to `.gitignore`**
>
> ```bash
> echo app.js > .gitignore
> git status --porcelain
> #  M app.js
> # ?? .gitignore
> ```
>
> *Shows:* the pattern changed nothing for `app.js`. It is still tracked and
> still modified; only `.gitignore` itself is new.
>
> **Task 2 — ask `check-ignore`**
>
> ```bash
> git check-ignore app.js; echo $?
> # 1
> git check-ignore --no-index -v app.js
> # .gitignore:1:app.js	app.js
> git ls-files -i -c --exclude-standard
> # app.js
> ```
>
> *Shows:* plain `check-ignore` says nothing and exits 1, because the file is
> tracked. With `--no-index` the pattern is found. The last command lists the
> tracked files that match an ignore pattern: a quick audit for files that are
> tracked and should not be.
>
> **Task 3 — the repair: `git rm --cached`**
>
> ```bash
> git rm --cached app.js
> # rm 'app.js'
> git add .gitignore && git commit -q -m 'Untrack app.js, ignore it'
> git status --porcelain
> ls app.js
> # app.js
> git ls-files | wc -l
> # 1
> git check-ignore -v app.js
> # .gitignore:1:app.js	app.js
> ```
>
> *Shows:* `git rm --cached` removed `app.js` from the index and left the file
> on disk. The status is now clean (it printed nothing), `.gitignore` is the
> only tracked file, and `check-ignore` now reports the pattern. Anyone else
> who pulls the commit loses the file from their working folder unless they
> keep a copy: untracking is a change to history for everyone.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Which Source Wins

Git reads ignore patterns from four places. The Git documentation lists them
from highest precedence to lowest:

1. patterns given on the command line (for commands that take them)
2. a `.gitignore` in the path's own directory, then in each parent directory
   up to the top, the one **nearer the path** overriding the farther
3. `$GIT_DIR/info/exclude` (`.git/info/exclude`), local to this repository,
   never committed
4. the file named by `core.excludesFile`; when that is unset, Git reads
   `$XDG_CONFIG_HOME/git/ignore`, which is `~/.config/git/ignore` by default

Within one source, the last matching pattern wins.

> **Try it 5 — each source beats the one below it** · about 8 minutes
>
> The global file is made here with a setting **in the repository**
> (`core.excludesFile` can be set anywhere Git reads configuration), so your
> own `~/.gitconfig` is not touched. Git reads it the same way as a global
> one.
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> echo '*.swp' > global-ignore
> git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> git config core.excludesFile ../global-ignore
> mkdir docs && touch docs/index.html notes.txt a.swp b.swp
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git check-ignore -v a.swp
> # ../global-ignore:1:*.swp	a.swp
> ```
>
> **Task 1 — the global file ignores `b.swp` too; a nested file beats a parent**
>
> ```bash
> echo '*.html' > .gitignore
> echo '!index.html' > docs/.gitignore
> git check-ignore -v docs/index.html
> # docs/.gitignore:1:!index.html	docs/index.html
> git status --porcelain --untracked-files=all --ignored | grep index
> # ?? docs/index.html
> ```
>
> *Shows:* the root `.gitignore` excludes `*.html`; the one in `docs/` is
> nearer the file and re-includes it. The file is offered, not ignored.
> (`--untracked-files=all` lists the file; without it `git status` would show
> only `docs/`.)
>
> **Task 2 — `.gitignore` beats `.git/info/exclude`**
>
> ```bash
> echo 'notes.txt' >> .git/info/exclude
> git check-ignore -v notes.txt
> # .git/info/exclude:7:notes.txt	notes.txt
> echo '!notes.txt' >> .gitignore
> git check-ignore -v notes.txt
> # .gitignore:2:!notes.txt	notes.txt
> ```
>
> *Shows:* first the exclude file ignores it (the line number is its own;
> the file starts with comment lines). Then a `.gitignore` negation wins.
>
> **Task 3 — `.git/info/exclude` beats the global file**
>
> ```bash
> echo '!a.swp' >> .git/info/exclude
> git check-ignore -v a.swp
> # .git/info/exclude:8:!a.swp	a.swp
> git check-ignore -v b.swp
> # ../global-ignore:1:*.swp	b.swp
> ```
>
> *Shows:* the repository's exclude file re-includes `a.swp` against the
> global `*.swp`, while `b.swp`, which nothing re-includes, is still ignored by
> the global file. So the order is: nested `.gitignore`, parent `.gitignore`,
> `.git/info/exclude`, global file.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

`.git/info/exclude` suits personal scratch files; the global file suits your
own editor and operating-system files (`*.swp`, `.DS_Store`). The default
global location (`~/.config/git/ignore`) was also replayed, under a temporary
home folder, and is read when `core.excludesFile` is unset.

---

### `git check-ignore` Exit Status, by Form

`check-ignore` documents its exit status as 0 when "one or more of the
provided paths is ignored" and 1 when none is. The three forms agree with that
on an ignored path and on a path no pattern mentions. They differ on a path
that a **negation** decides:

> **Try it 6 — the three forms on three kinds of path** · about 6 minutes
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
> printf '*.bak\n!important.bak\n' > .gitignore
> touch x.bak important.bak plain.txt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain
> # ?? .gitignore
> # ?? important.bak
> # ?? plain.txt
> ```
>
> **Task 1 — an ignored path, a negated path, an unmentioned path**
>
> ```bash
> for f in x.bak important.bak plain.txt; do
>   git check-ignore -q "$f"; echo "$f  plain/-q: $?"
>   git check-ignore -v "$f" > /dev/null; echo "$f  -v: $?"
> done
> # x.bak  plain/-q: 0
> # x.bak  -v: 0
> # important.bak  plain/-q: 1
> # important.bak  -v: 0
> # plain.txt  plain/-q: 1
> # plain.txt  -v: 1
> ```
>
> *Shows:* the odd row is `important.bak`, which a negation decides:
> plain and `-q` say 1 (not ignored); `-v` says 0, because it found and
> printed a matching pattern, the `!` line. The file is not ignored
> (`git status` lists it). If you only want an ignored-or-not answer, use
> the plain or `-q` form; if you need the reason, use `-v` and read the
> pattern: a leading `!` means "re-included".
>
> **Task 2 — what `-v` prints for the three**
>
> ```bash
> git check-ignore -v x.bak important.bak plain.txt
> # .gitignore:1:*.bak	x.bak
> # .gitignore:2:!important.bak	important.bak
> git check-ignore -v -n plain.txt
> # ::	plain.txt
> ```
>
> *Shows:* `plain.txt` is left out unless you add `-n`, which prints `::` for a
> path no pattern matched.
>
> **Task 3 — `-v` and `-q` do not combine**
>
> ```bash
> git check-ignore -v -q x.bak; echo $?
> # fatal: cannot have both --quiet and --verbose
> # 128
> ```
>
> *Shows:* a script that writes `-v -q` to get "quiet but with detail" gets a
> fatal error and status 128, not an answer.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Every Trap, in One Repository

One continuous run in `src/`, as `demoit`. Each step's block holds commands
only; the **Expected:** line says what to look for.

### Step 1 — Create the repository and the starter `.gitignore`

```bash
cd ~/git-mastery-labs/22a-gitignore/src
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
cat > .gitignore << 'EOF'
# comment line, ignored entirely
*.log
build/
.env
EOF
mkdir -p logs build
touch logs/debug.log build/output.bin .env
git check-ignore -v logs/debug.log build/output.bin .env
```

**Expected:** three lines, `.gitignore:2:*.log`, `.gitignore:3:build/` and
`.gitignore:4:.env`, each followed by its path.

### Step 2 — A negation that works

```bash
mkdir -p dist
echo "keep me" > dist/important.txt
echo "drop me" > dist/temp.txt
printf 'dist/*\n!dist/important.txt\n' >> .gitignore
git check-ignore -v dist/important.txt dist/temp.txt
git status --porcelain --ignored | grep dist
```

**Expected:** the negation `.gitignore:6:!dist/important.txt` for the first
path and `.gitignore:5:dist/*` for the second; `git status` lists `?? dist/`
and `!! dist/temp.txt`.

### Step 3 — The trap, and the repair

```bash
mkdir -p vendor/pkg
echo "vendored" > vendor/pkg/file.txt
printf 'vendor/\n!vendor/pkg/file.txt\n' >> .gitignore
git check-ignore -v vendor/pkg/file.txt
```

**Expected:** `.gitignore:7:vendor/` (the directory pattern decided; the
negation on line 8 was never reached).

```bash
sed -i.bak -e 's#^vendor/$#vendor/*#' -e 's#^!vendor/pkg/file.txt$#!vendor/pkg/#' .gitignore
rm .gitignore.bak
git check-ignore vendor/pkg/file.txt; echo $?
```

**Expected:** no path printed, then `1`. Lines 7 and 8 are now `vendor/*` and
`!vendor/pkg/`, so the directory is re-included and the file is offered. (The
`sed -i.bak` form works with both GNU and macOS `sed`.)

### Step 4 — Anchored and unanchored

```bash
mkdir -p config a/config a/b/config
touch config/f.txt a/config/f.txt a/b/config/f.txt
echo "config/" >> .gitignore
git check-ignore config/f.txt a/config/f.txt a/b/config/f.txt
```

**Expected:** all three paths: a pattern with no leading slash matches at any
depth.

```bash
sed -i.bak 's#^config/$#/config/#' .gitignore
rm .gitignore.bak
git check-ignore config/f.txt a/config/f.txt a/b/config/f.txt
```

**Expected:** only `config/f.txt`: the leading slash anchors it to the top.

### Step 5 — A tracked file stays tracked

```bash
echo "v1" > app.js
git add app.js .gitignore
git commit -q -m "Track app.js"
echo "more code" >> app.js
echo "app.js" >> .gitignore
git status --porcelain -- app.js .gitignore
git check-ignore app.js; echo "exit: $?"
git check-ignore --no-index -v app.js
```

**Expected:** ` M .gitignore` and ` M app.js` (both modified: `.gitignore` was
committed, then changed); then `exit: 1` with nothing printed; then
`.gitignore:10:app.js`, the line of the new pattern, followed by the path.

### Step 6 — Untrack it

```bash
git rm --cached app.js
git add .gitignore
git commit -q -m "Untrack app.js, now ignored"
git status --porcelain -- app.js .gitignore
ls app.js
```

**Expected:** `rm 'app.js'`; then the path-limited `git status` prints nothing,
and `ls` still shows `app.js`.

### Step 7 — The nested `.gitignore`

```bash
mkdir -p docs
echo "*.html" >> .gitignore
echo "keep this" > docs/index.html
echo "!index.html" > docs/.gitignore
git status --porcelain --ignored --untracked-files=all | grep index.html
```

**Expected:** `?? docs/index.html`: the nearer, nested file re-included what
the root file excluded.

### Step 8 — `.git/info/exclude` and the global file

```bash
echo "my-local-scratch.txt" >> .git/info/exclude
echo "scratch" > my-local-scratch.txt
git check-ignore -v my-local-scratch.txt
echo "*.swp" > ../global-ignore
git config core.excludesFile ../global-ignore
echo "x" > important.swp
git check-ignore -v important.swp
echo "!important.swp" >> .gitignore
git check-ignore -v important.swp
```

**Expected:** the first line names `.git/info/exclude` and its line number; the
second names `../global-ignore:1:*.swp`; after the `.gitignore` negation the
third names `.gitignore` and the `!important.swp` pattern. The global file is
the lowest source, so a repository pattern overrides it.

### Step 9 — Read the exit statuses

```bash
git check-ignore important.swp; echo "plain exit: $?"
git check-ignore -q important.swp; echo "-q exit: $?"
git check-ignore -v important.swp; echo "-v exit: $?"
```

**Expected:** `plain exit: 1`, `-q exit: 1`, then the `.gitignore` line and
`-v exit: 0`. The same file gives 1 in two forms and 0 in the third, because
`-v` reports the matching pattern, which is a negation.

---

## Part 4 — Decision Guide

| Situation | What to do | Why |
|---|---|---|
| A file still shows in `git status` though it is in `.gitignore` | `git ls-files -i -c --exclude-standard`, then `git rm --cached <file>` | It is tracked; `.gitignore` does not apply (Try it 4) |
| A negation inside an excluded directory does nothing | Exclude `dir/*`, then re-include each directory on the path with `!dir/sub/` | Git does not look inside an excluded directory (Try it 2) |
| A pattern matches too deep | Add a leading slash: `/pattern` | A bare pattern matches at any depth (Try it 3) |
| A pattern should match at every depth | `**/pattern` | Explicit, and includes the top (Try it 3) |
| You do not know which line ignores a file | `git check-ignore -v <path>` | Names the file, line and pattern (Try it 1) |
| A script needs ignored or not | `git check-ignore -q <path>` and test the status | `-v` also exits 0 for a negated path (Try it 6) |
| A file you want is ignored | `git add -f <file>` | Forces it in; it is then tracked (Try it 1) |
| Personal scratch files for one repository | `.git/info/exclude` | Never committed (Try it 5) |
| Editor and OS files, in every repository | `core.excludesFile` | The lowest source; repositories can override it (Try it 5) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# DIAGNOSE
# ─────────────────────────────────────────────────────
git check-ignore -v <path>...          # file:line:pattern, a "!" pattern included
git check-ignore -q <path>             # status only: 0 ignored, 1 not ignored
git check-ignore --no-index -v <path>  # also judge a tracked file
git check-ignore -v -n <path>          # also show paths no pattern matched
git ls-files -i -c --exclude-standard  # tracked files that match a pattern
git status --porcelain --ignored       # ignored paths show as "!!"
git status --porcelain --ignored --untracked-files=all   # expand untracked dirs

# ─────────────────────────────────────────────────────
# UNTRACK, OR FORCE
# ─────────────────────────────────────────────────────
git rm --cached <file>                 # stop tracking, keep the file
git rm -r --cached <dir>               # the same for a directory
git add -f <file>                      # add an ignored file anyway

# ─────────────────────────────────────────────────────
# SOURCES (highest first)
# ─────────────────────────────────────────────────────
# .gitignore in the path's folder, then each parent folder
# .git/info/exclude                    # this repository only, never committed
git config core.excludesFile <path>    # the global file (usually --global)
```

---

## What You Learned

- ✅ Read the basic patterns and checked each with `git check-ignore -v`
  (Try it 1)
- ✅ Saw a negation fail inside an excluded directory, saw `vendor/*` fail
  one level deeper, and used a directory re-include that works (Try it 2)
- ✅ Matched at any depth, at the top only, and in between (Try it 3)
- ✅ Found a tracked file that `.gitignore` could not hide, and untracked it
  (Try it 4)
- ✅ Put the four sources in order with a test for each neighbouring pair
  (Try it 5)
- ✅ Read `check-ignore`'s exit status in each form, and the combination
  that is refused (Try it 6)

---

## Key Takeaways

1. **A negation cannot reach inside an excluded directory.** Try it 2, Task 2: `vendor/` then `!vendor/pkg/file.txt` still reported `vendor/`. Git does not look inside a directory it has excluded.

2. **`vendor/*` is not a full repair.** Try it 2, Task 3: the file two levels down was still ignored, now by `vendor/*`, because `vendor/pkg` is itself matched. Re-include the directory (`!vendor/pkg/`), as in Task 4. Only a file directly inside the directory can be re-included by `dist/*` and `!dist/file` (Task 1).

3. **No slash means any depth; a leading or middle slash anchors.** Try it 3: `config/` matched at three depths, `/config/` at one, `a/config/` at one, and `**/temp.cache` at all three, top included.

4. **`.gitignore` does nothing to a tracked file, and `check-ignore` is silent about it.** Try it 4: `M app.js` stayed, and `git check-ignore app.js` printed nothing and exited 1 until `--no-index`. `git rm --cached` is the repair, and `git ls-files -i -c --exclude-standard` finds such files.

5. **The sources win in a fixed order.** Try it 5: nested `.gitignore`, parent `.gitignore`, `.git/info/exclude`, global file; each neighbouring pair was tested.

6. **For an ignored-or-not answer, use the plain or `-q` form.** Try it 6: for a negated file they exit 1, and `-v` exits 0 because it found a matching pattern. `-v` is for reading the reason, and `-v -q` is a fatal error.

7. **`git add` refuses an ignored path, and `-f` makes it tracked.** Try it 1, Task 4, and Try it 4: after that `.gitignore` no longer applies to it.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git check-ignore -v <path>` | Which file, line and pattern decided the path |
| `git check-ignore -q <path>` | Status only: 0 ignored, 1 not |
| `git check-ignore --no-index -v <path>` | Judge a tracked file too |
| `git check-ignore -v -n <path>` | Also print paths no pattern matched (`::`) |
| `git ls-files -i -c --exclude-standard` | Tracked files that match an ignore pattern |
| `git status --porcelain --ignored` | Ignored paths shown as `!!` |
| `git rm --cached <file>` | Stop tracking, keep the file |
| `git rm -r --cached <dir>` | The same for a directory |
| `git add -f <file>` | Add an ignored file anyway |
| `.git/info/exclude` | Local ignore patterns, never committed |
| `git config core.excludesFile <path>` | The global ignore file (usually with `--global`) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A file inside an excluded directory will not un-ignore | The directory itself is excluded, so Git does not look inside | Exclude `dir/*` and re-include each directory on the path with `!dir/sub/` |
| `dir/*` plus `!dir/sub/file` still ignores the file | `dir/sub` is itself matched by `dir/*` | Add `!dir/sub/` (Try it 2) |
| A file is in `.gitignore` and still shows as modified | It is tracked | `git rm --cached <file>` and commit |
| `git check-ignore <file>` prints nothing for a file that is in `.gitignore` | The file is tracked | Add `--no-index`, or untrack it |
| A pattern ignores files at depths you did not expect | No slash in it, so it matches at every depth | `/pattern` to anchor it |
| A script's check-ignore status is `0` for a file that is not ignored | It used `-v`, which exits 0 on a negation | Use the plain or `-q` form |
| `fatal: cannot have both --quiet and --verbose` | `-v` and `-q` together | Use one |
| `git add <file>` says the path is ignored | An ignore pattern matches | Fix the pattern, or `git add -f` |
| An untracked folder shows as one line (`?? dir/`) | `git status` collapses an untracked directory | `--untracked-files=all` |
| A global pattern does not apply in one repository | A nearer source re-includes it | Look for a `!` pattern in `.gitignore` or `.git/info/exclude` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/22a-gitignore/src/break-fix
cd ~/git-mastery-labs/22a-gitignore/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — exclude a directory except for one file two levels down
mkdir -p node_modules/keep-this-plugin
echo "plugin code" > node_modules/keep-this-plugin/index.js
cat > .gitignore << 'EOF'
node_modules/*
!node_modules/keep-this-plugin/index.js
EOF
git check-ignore -v node_modules/keep-this-plugin/index.js

# Command 2 — add a tracked config file to .gitignore, expect it to go quiet
echo "config=1" > settings.local
git add settings.local && git commit -q -m "add settings.local"
echo "config=2" > settings.local
echo "settings.local" > .gitignore
git status --porcelain -- settings.local

# Command 3 — a pattern meant for one folder only
mkdir -p src/nested/cache
touch src/cache src/nested/cache/tmp
echo "cache" >> .gitignore
git check-ignore -v src/cache src/nested/cache/tmp

# Command 4 — a script that wants ignored-or-not, quietly
echo "*.bak" > .gitignore
echo "!important.bak" >> .gitignore
echo "x" > important.bak
git check-ignore -v -q important.bak; echo "status: $?"
git check-ignore -v important.bak > /dev/null; echo "-v status: $?"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — a negation under a pattern that already matched the directory**

```
.gitignore:1:node_modules/*	node_modules/keep-this-plugin/index.js
```

This is `vendor/*` from Try it 2 again. `node_modules/*` matches the directory
`node_modules/keep-this-plugin`, so the file inside is out of reach of the
negation on line 2.

Fix: re-include the directory: `!node_modules/keep-this-plugin/`. If only
`index.js` should stay and the rest of that directory be ignored, add
`node_modules/keep-this-plugin/*` and `!node_modules/keep-this-plugin/index.js`
after it.

---

**Error 2 — expecting `.gitignore` to quiet a tracked file**

```
 M settings.local
```

`settings.local` is tracked, so the pattern has no effect (Try it 4).

Fix: `git rm --cached settings.local`, then commit.

---

**Error 3 — a bare name is any-depth**

```
.gitignore:2:cache	src/cache
.gitignore:2:cache	src/nested/cache/tmp
```

`cache` has no slash, so it matched the file `src/cache` and everything under
the directory `src/nested/cache/`. If only the top-level `src/cache` was meant,
that was not what was written.

Fix: `/src/cache`, to anchor it; or `cache/` if only directories were meant.

---

**Error 4 — combining `-v` and `-q`**

```
fatal: cannot have both --quiet and --verbose
status: 128
-v status: 0
```

The two options cannot be combined, so the first command did not answer
anything: 128 is an error, not "ignored" and not "not ignored". And the `-v`
form, run alone, exits 0 for `important.bak` although the file is not ignored:
the pattern it matched is the negation.

Fix: for a script, `git check-ignore -q important.bak`, which exits 1 for this
file. Use `-v` only to read the reason.

</details>

---

## Interview Prep

**Q1. A teammate added `!important-file.txt` under an ignored `logs/` and the file still does not show in `git status`. Why?**
When a directory is excluded with `logs/`, Git does not look inside it, so the negation is never evaluated (Try it 2, Task 2). If the file sits directly in the directory, excluding the contents instead (`logs/*`) lets the negation work (Task 1). If it sits deeper, each directory on the way has to be re-included too: `logs/*`, `!logs/sub/`, and so on. Changing `logs/` to `logs/*` alone does not fix the deeper case (Task 3).

**Q2. A pattern is in `.gitignore` and the file still shows as modified. Why?**
The file is already tracked, and `.gitignore` only decides whether Git offers to track something new (Try it 4). The confusing part is that `git check-ignore` is silent about a tracked file; `--no-index` shows the pattern. `git rm --cached <file>` stops tracking it and leaves the file on disk. Remember that untracking is a commit: teammates who pull it will lose the file from their working folder.

**Q3. Which wins if the global ignore file and a repository's `.gitignore` disagree?**
The repository. The order is a nested `.gitignore`, the parent `.gitignore`, `.git/info/exclude`, then the global file, and each neighbouring pair was tested (Try it 5). It fits their purposes: the global file holds your own broad preferences (editor files, `.DS_Store`), and a project must be able to override them.

**Q4. Which `git check-ignore` form do you script against, and why not the others?**
Plain or `-q`: they exit 0 when a path is ignored and 1 when it is not, negations included (Try it 6). `-v` is for reading why: it prints the deciding pattern, a negation too, and its exit status is 0 whenever a pattern is found, so a negated file exits 0 although it is not ignored. And `-v -q` together is a fatal error (status 128).

**Q5. How would you find every file in a repository that is tracked although it matches an ignore pattern?**
`git ls-files -i -c --exclude-standard` lists them (Try it 4, Task 2). Then untrack the ones that should not be tracked with `git rm --cached`.

---

## What's Next

**Next: Demo 22b — `.gitattributes`.** It is expected to cover a different
mechanism: not whether a path is tracked, but how Git treats it (line endings,
diff drivers). Demo 22b has not been reviewed yet, so this description is
unchecked.

After it, Section 6 is expected to continue with rewriting history (Demo
23a), repository clean-up tools (Demo 23b), garbage collection and internals
maintenance (Demo 24), Git hooks (Demo 25a), and Husky, lint-staged and
commitlint (Demo 25b). None of these has been reviewed, so this list is
unchecked.

---

## References

| Topic | Resource |
|---|---|
| gitignore documentation | https://git-scm.com/docs/gitignore |
| git-check-ignore documentation | https://git-scm.com/docs/git-check-ignore |
| git-rm documentation (`--cached`) | https://git-scm.com/docs/git-rm |

---

## Appendix — Anki Cards

**22a-gitignore-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::22a-gitignore
#separator:Comma
#columns:Front,Back,Tags
"You write 'vendor/' and then '!vendor/pkg/file.txt'. Is the file un-ignored?","No. Git does not look inside a directory that is excluded, so the negation is never evaluated; check-ignore -v still names 'vendor/'.","demo22a gitignore negation-trap excluded-directory"
"You change 'vendor/' to 'vendor/*' and keep '!vendor/pkg/file.txt'. Does the file come back?","No. 'vendor/*' matches the directory vendor/pkg, so the file inside it is again out of reach. Re-include the directory with '!vendor/pkg/'.","demo22a gitignore negation vendor-star"
"How do you keep exactly one file from a directory two levels down?","'vendor/*', then '!vendor/pkg/', then 'vendor/pkg/*', then '!vendor/pkg/file.txt'. Each level needs its own exclude and re-include.","demo22a gitignore negation nested"
"What is the matching depth of 'config/' against '/config/'?","'config/' (no leading slash) matches at any depth. '/config/' matches only in the folder that holds the .gitignore. A slash in the middle ('a/config/') anchors too.","demo22a gitignore anchoring pattern-depth"
"What does '**/temp.cache' match that '/temp.cache' does not?","temp.cache at any depth below the top. '**/' also matches zero directories, so the top-level one matches too.","demo22a gitignore double-star"
"Does adding a tracked file to .gitignore stop it showing as modified?","No. .gitignore only affects files Git does not yet track. Use git rm --cached <file> and commit.","demo22a gitignore already-tracked rm-cached"
"git check-ignore app.js prints nothing for a tracked file that is in .gitignore. Why, and how do you see the pattern?","Tracked files are not judged by the patterns, so it exits 1. Add --no-index to see the matching pattern.","demo22a gitignore check-ignore no-index"
"How do you list tracked files that match an ignore pattern?","git ls-files -i -c --exclude-standard","demo22a gitignore ls-files audit"
"Does git rm --cached delete the file from disk?","No. It removes it from the index and leaves the working-folder copy. It is still a commit: teammates who pull it lose the file from their folders.","demo22a gitignore rm-cached"
"What are the ignore sources, highest precedence first?","A .gitignore in the path's own folder, then each parent folder's; .git/info/exclude; the global file (core.excludesFile, by default ~/.config/git/ignore). Within a source the last matching pattern wins.","demo22a gitignore precedence ignore-sources"
"Which git check-ignore form do you script against, and why not -v?","Plain or -q: 0 when ignored, 1 when not, negations included. -v exits 0 whenever it finds a matching pattern, so a negated (not ignored) file exits 0.","demo22a gitignore check-ignore exit-status"
"What happens with git check-ignore -v -q?","'fatal: cannot have both --quiet and --verbose' and exit status 128.","demo22a gitignore check-ignore combined-flags"
"What does a trailing slash do in 'build/'?","It matches directories only. If build is a file, it is not ignored by 'build/'. Without the slash, 'build' matches a file or a directory.","demo22a gitignore trailing-slash"
"What does git add do with an ignored path?","It refuses and lists the path with a hint naming -f. git add -f stages it anyway, and from then on it is tracked.","demo22a gitignore add-force"
```

---

## Appendix — Quiz

**22a-gitignore-quiz.md:**

````markdown
# Quiz — Demo 22a: .gitignore Mastery

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 22b.

---

**Q1.** You write `vendor/` and then `!vendor/pkg/file.txt`. Is the file
un-ignored?

- A) No: Git does not look inside an excluded directory
- B) Yes, a negation always wins
- C) Only if the negation comes first
- D) Only with `git add -f`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 2.

</details>

---

**Q2.** You change `vendor/` to `vendor/*` and keep `!vendor/pkg/file.txt`.
What is the result?

- A) The file is un-ignored
- B) Git reports a syntax error
- C) Only `vendor/pkg` is un-ignored
- D) The file is still ignored, by `vendor/*`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 3. `vendor/*` matches the directory `vendor/pkg`.
Re-include that directory with `!vendor/pkg/`.

</details>

---

**Q3.** What is the difference in depth between `config/` and `/config/`?

- A) None
- B) `/config/` matches at any depth
- C) `config/` matches at any depth; `/config/` only at the top
- D) Both match only at the top

<details>
<summary>Answer</summary>

**C** — Try it 3, Tasks 1 and 2.

</details>

---

**Q4.** A file is in `.gitignore` and still shows ` M` in `git status`. What
is the likely cause?

- A) A bug in Git
- B) The file is already tracked
- C) The pattern has a trailing slash
- D) `.gitignore` must be committed first

<details>
<summary>Answer</summary>

**B** — Try it 4. Untrack it with `git rm --cached`.

</details>

---

**Q5.** `git check-ignore app.js` prints nothing and exits 1, though
`app.js` is named in `.gitignore`. Why?

- A) The pattern is misspelt
- B) `-v` was not given
- C) The file is tracked, so patterns are not applied unless `--no-index` is given
- D) `.gitignore` has not been staged

<details>
<summary>Answer</summary>

**C** — Try it 4, Task 2.

</details>

---

**Q6.** Which is the correct order of ignore sources, highest first?

- A) Global file, `.git/info/exclude`, `.gitignore`
- B) `.git/info/exclude`, `.gitignore`, global file
- C) All equal
- D) `.gitignore` (nested, then parent), `.git/info/exclude`, global file

<details>
<summary>Answer</summary>

**D** — Try it 5, each neighbouring pair.

</details>

---

**Q7.** For a file that a `!` pattern re-includes, what do plain
`git check-ignore` and `git check-ignore -v` exit with?

- A) 0 and 0
- B) 1 and 1
- C) 1 and 0
- D) 0 and 1

<details>
<summary>Answer</summary>

**C** — Try it 6, Task 1: `-v` exits 0 because it found a matching pattern,
the negation.

</details>

---

**Q8.** What does `git check-ignore -v -q x.bak` do?

- A) Prints the pattern quietly
- B) Prints nothing and exits 0
- C) Exits 1
- D) Stops with `cannot have both --quiet and --verbose` and status 128

<details>
<summary>Answer</summary>

**D** — Try it 6, Task 3.

</details>

---

**Q9.** Does `git rm --cached <file>` delete the file from disk?

- A) Yes
- B) No: it removes it from the index only
- C) Only if the file is ignored
- D) Only with `-f`

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 3.

</details>

---

**Q10.** `build/` is the pattern and `build` is a regular file. Is it ignored?

- A) Yes
- B) Only if tracked
- C) Only at the top level
- D) No: a trailing slash matches directories only

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 3.

</details>

---

**Q11.** Which command lists tracked files that match an ignore pattern?

- A) `git ls-files -i -c --exclude-standard`
- B) `git status --ignored`
- C) `git check-ignore -v .`
- D) `git clean -n`

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 2.

</details>

---

**Q12.** `git add logs/debug.log` is refused because the path is ignored. After
`git add -f logs/debug.log` and a commit, what does `.gitignore` do to that
file?

- A) Ignores it again at the next status
- B) Nothing: it is tracked, so patterns no longer apply to it
- C) Deletes it
- D) Marks it `!!`

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 4 and Try it 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 22b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````