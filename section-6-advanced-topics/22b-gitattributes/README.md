# Demo 22b — .gitattributes Mastery

## Overview

`.gitignore` (Demo 22a) decides which paths Git offers to track.
`.gitattributes` decides **how Git treats paths it tracks**: how line endings
are stored and checked out, whether a file is diffed or merged as text, what
a diff shows, and what goes into an archive. It never excludes anything from
tracking.

The trap this demo is built around is the same shape as the tracked-file trap
in Demo 22a, with a different repair: adding a rule to `.gitattributes` does
not re-process files Git already tracks. A plain `git add -A` finds nothing
to do for a file whose bytes on disk have not changed, so a committed CRLF
file stays CRLF in the repository after `text=auto` is added. The repair is
`git add --renormalize`. The demo also separates three places a line ending
can sit (the repository blob, the index, the working file), because most
confusion comes from looking at the wrong one.

> **Back to the object model:** Git hashes the bytes of a file, so changing its line endings changes the blob's hash even when the text looks the same. Hashing and blobs are in Demo 02 (Parts 1 and 3).

**What this demo covers:**

- Line endings: `text=auto`, `text eol=lf`, `text eol=crlf`, and how to read
  the three places with `git ls-files --eol`
- Why a rule added later needs `git add --renormalize`, and what a fresh
  checkout then does, which depends on the platform (`core.eol` simulates it)
- Marking a path `-diff`, `-merge` or `binary`, and what Git already does for
  a file that holds a NUL byte
- A custom diff driver: `diff=<name>` plus `diff.<name>.textconv`
- `export-ignore` and `git archive`, and which copy of `.gitattributes` the
  archive reads
- `git check-attr`, which asks Git what an attribute resolves to

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 22a complete | `.gitignore` and the tracked-file trap | You can say why `.gitignore` does nothing to a tracked file |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Every Try it sets `core.autocrlf false` in its own throwaway repository, so a
> global `core.autocrlf` of your own cannot change what you see. Nothing in
> this demo changes your own Git configuration.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Three places for a line ending | The repository blob, the index and the working file can differ; `git ls-files --eol` prints the index and working ones side by side (Try it 1) |
| `text=auto` on a new file | The first `git add` converts CRLF to LF in what is stored (Try it 1) |
| A rule added after the file was tracked | A plain `git add -A` does not reprocess an unchanged file; `git add --renormalize` does (Try it 1, 2) |
| Checkout | A fresh checkout writes the working file in the ending the attributes and `core.eol` ask for, so the same commit gives LF on one platform and CRLF on another (Try it 2) |
| `eol=lf`, `eol=crlf` | The ending of the working file is fixed by the rule (Try it 3) |
| `-diff`, `-merge`, `binary` | What each switches off; Git already treats a file with a NUL byte as binary, so `-diff` matters most for text-looking data (Try it 4, 5) |
| Diff drivers | `diff=<name>` does nothing alone; `diff.<name>.textconv` supplies the command (Try it 6) |
| `export-ignore` | Leaves a path out of `git archive`, from the committed `.gitattributes` unless told otherwise (Try it 7) |

---

## Directory Structure

```
22b-gitattributes/
├── README.md                     # this file
├── 22b-gitattributes-anki.csv    # Anki flashcard deck
├── 22b-gitattributes-quiz.md     # standalone quiz
└── src/
    ├── try-it/                   # created by the Try it units
    ├── taskflow/                 # the walkthrough's repository
    └── break-fix/                # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the .gitattributes files created inside taskflow/ as lab content)
src/try-it/
src/taskflow/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 22a.*

1. `vendor/*` and `!vendor/pkg/file.txt` still leave the file ignored. What
   do you change?
2. A file is named in `.gitignore` and still shows ` M`. Why, and what is the
   repair?
3. For a path that a `!` pattern re-includes, which `git check-ignore` form
   exits 0 and which exits 1?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Re-include the directory: `vendor/*`, then `!vendor/pkg/`. `vendor/*`
matches the directory `vendor/pkg`, so a negation on the file inside it is
never reached.

**2.** The file is already tracked, and `.gitignore` only decides what Git
offers to track. `git rm --cached <file>` and a commit untrack it.

**3.** `-v` exits 0, because it found a matching pattern (the `!` line). The
plain and `-q` forms exit 1, because the path is not ignored.

</details>

---

## Part 1 — What `.gitattributes` Controls

A line in `.gitattributes` is a pattern followed by attributes:

```
*.txt   text=auto        # a value
*.sh    text eol=lf      # two attributes: set, and a value
*.bin   -diff -merge     # unset
*.md    diff=shout       # names a driver defined in configuration
NOTES.md export-ignore   # set
```

An attribute can be **set** (`text`), **unset** (`-diff`), given a **value**
(`eol=lf`) or **unspecified** (never mentioned). `git check-attr` reports which
of the four a path has (Try it 3, 4). Your rules live in a `.gitattributes`
file that you commit, so every clone applies them. `.git/info/attributes`
holds rules that stay on your machine (Try it 7).

Three places hold a line ending, and they are not always the same:

```
working file  --git add-->  index (and the blob it points to)  --git checkout-->  working file
   CRLF here    clean step     stored as LF                       smudge step         LF or CRLF here
```

`git ls-files --eol` prints the middle and the left (`i/` and `w/`) next to the
attribute that applies. Reading it before and after each step is the fastest
way through this demo.

---

## Part 2 — Command Introductions

### Command introduction — `git ls-files --eol` and `git add --renormalize`

```
NAME
  git ls-files --eol, git add --renormalize — see which line ending is stored
  and on disk, and re-run the attribute rules over tracked files

SYNTAX
  git ls-files --eol [<path>...]      i/<index> w/<working> attr/<rule> <path>
  git add --renormalize <pathspec>    re-stage tracked files through the
                                      current rules
  git add --renormalize .             everything under the current folder

OPTIONS
  --eol          prints, per path, the line ending in the index (i/), the
                 line ending in the working file (w/) and the attribute
                 setting that applies (attr/)
  --renormalize  applies the current text and eol rules to files that are
                 already tracked, whether or not their bytes on disk changed

WHY
  A line-ending rule is applied when a file is added and when it is checked
  out. A tracked file that has not changed gives `git add` no reason to look
  at it again, so a rule written after the file was committed does nothing
  until something forces the add.

PRECONDITION
  # Only tracked files need --renormalize. A file staged for the first time is
  #   always converted (Try it 1).
  # --renormalize changes the index, not the working file: the working file
  #   keeps its ending until it is rewritten, for example by a checkout
  #   (Try it 2).

SCENARIOS
  Adding `text=auto` to a repository that already has history. Finding out why
  a rule "does nothing" for one old file.

WHAT IT DOES
  Runs each file through the clean step of the current rules and stages the
  result, so a file stored as CRLF is stored as LF when text=auto applies.
  The commit that follows records that change.
```

> In `i/` and `w/`: `lf` or `crlf` is the ending, `mixed` means both occur,
> `none` means no line ending (an empty file, or a one-line file with none),
> `-text` means Git does not treat the file as text. The blank after
> `attr/` means no rule applies.

Try it 1 shows the trap on a tracked file and the immediate conversion of a new one:

> **Try it 1 — `text=auto`: a tracked file against a new one** · about 6 minutes
>
> `od -c` prints the bytes of a file, so `\r` and `\n` can be seen.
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
> git config core.autocrlf false
> printf 'line1\r\nline2\r\n' > win.txt
> git add -A && git commit -q -m 'CRLF file, no attributes'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git ls-files --eol
> # i/crlf  w/crlf  attr/                 	win.txt
> ```
>
> **Task 1 — add the rule the obvious way**
>
> ```bash
> echo '*.txt text=auto' > .gitattributes
> git add -A
> git status --porcelain
> # A  .gitattributes
> git commit -q -m 'Add text=auto'
> git ls-files --eol
> # i/lf    w/lf    attr/                 	.gitattributes
> # i/crlf  w/crlf  attr/text=auto        	win.txt
> git show HEAD:win.txt | od -c | head -n 1
> # 0000000   l   i   n   e   1  \r  \n   l   i   n   e   2  \r  \n
> ```
>
> *Shows:* only `.gitattributes` was staged. `win.txt` is not in the status
> at all, because its bytes did not change, and the stored copy is still
> CRLF even though the rule now applies to it (`attr/text=auto`).
>
> **Task 2 — a new file takes the rule at once**
>
> ```bash
> printf 'a\r\nb\r\n' > new.txt
> git add new.txt 2>&1
> # warning: in the working copy of 'new.txt', CRLF will be replaced by LF the next time Git touches it
> git ls-files --eol new.txt
> # i/lf    w/crlf  attr/text=auto        	new.txt
> git show :new.txt | od -c | head -n 1
> # 0000000   a  \n   b  \n
> ```
>
> *Shows:* the first `git add` of a file converts it: the index has LF
> (`i/lf`) while the working file is still CRLF (`w/crlf`). Git says so, and
> says the working file will change "the next time Git touches it".
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

Try it 2 does the repair, and then a checkout, on the platform you are on and on one you are not:

> **Try it 2 — `--renormalize`, then checkout, here and on Windows** · about 7
> minutes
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
> git config core.autocrlf false
> printf 'line1\r\nline2\r\n' > win.txt
> git add -A && git commit -q -m 'CRLF file, no attributes'
> echo '*.txt text=auto' > .gitattributes
> git add -A && git commit -q -m 'Add text=auto'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git ls-files --eol win.txt
> # i/crlf  w/crlf  attr/text=auto        	win.txt
> ```
>
> **Task 1 — renormalize**
>
> ```bash
> git add --renormalize .
> git status --porcelain
> # M  win.txt
> git commit -q -m 'Renormalize'
> git ls-files --eol win.txt
> # i/lf    w/crlf  attr/text=auto        	win.txt
> ```
>
> *Shows:* now Git sees a change to stage: `M ` in the first column means
> staged. The index holds LF, and the working file is still CRLF.
>
> **Task 2 — a fresh checkout rewrites the working file**
>
> ```bash
> rm win.txt && git checkout -q win.txt
> git ls-files --eol win.txt
> # i/lf    w/lf    attr/text=auto        	win.txt
> ```
>
> *Shows:* on Linux and macOS the checkout wrote LF. Git writes the "native"
> ending for `text=auto`, which is LF here.
>
> **Task 3 — the same commit on a platform whose native ending is CRLF**
>
> ```bash
> git config core.eol crlf
> rm win.txt && git checkout -q win.txt
> git ls-files --eol win.txt
> # i/lf    w/crlf  attr/text=auto        	win.txt
> git status --porcelain | wc -l
> # 0
> git config --unset core.eol
> ```
>
> *Shows:* `core.eol` is the setting that says which ending is native. Set to
> `crlf` it stands in for a Windows checkout (it is a stand-in: this was not
> run on Windows). The commit is the same, the working file is CRLF, and Git
> reports no change, because it compares after conversion. `text=auto` stores
> LF and lets each platform get its own ending; `eol=` (Try it 3) fixes it.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — the `text` and `eol` attributes

```
NAME
  text, eol — what ending Git stores and what it writes on checkout

SYNTAX
  *.txt  text=auto      treat as text if Git's content check says so
  *.sh   text eol=lf    text; the working file always gets LF
  *.bat  text eol=crlf  text; the working file always gets CRLF

OPTIONS
  text=auto   Git decides per file whether it is text, and converts CRLF to
              LF in what is stored if it is
  text        always text
  eol=lf      the working file is LF after checkout
  eol=crlf    the working file is CRLF after checkout

WHY
  A shell script with CRLF breaks on Linux (the shebang line ends in `\r`). A
  batch file with LF can break on Windows. Rules in the repository make
  every clone agree, whatever each person's editor does.

PRECONDITION
  # A rule applies when a file is added or checked out. For a file already
  #   tracked, use `git add --renormalize` after adding the rule (Try it 2).

SCENARIOS
  A cross-platform team where some editors save CRLF and some save LF, so every
  line shows as changed in diffs.

WHAT IT DOES
  On add: converts CRLF to LF in what is stored, and warns that the working
  file will be rewritten. On checkout: writes the ending the rule names.
```

> This demo shows the effect on checkout and in `git ls-files --eol`. Whether a
> particular editor or `#!` line fails on a given system is a separate fact
> that was not run here.

> **Try it 3 — `eol=lf` and `eol=crlf`, and `git check-attr`** · about 6
> minutes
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
> git config core.autocrlf false
> printf '*.sh text eol=lf\n*.bat text eol=crlf\n' > .gitattributes
> git add .gitattributes && git commit -q -m 'Add eol rules'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git ls-files | wc -l
> # 1
> ```
>
> **Task 1 — a CRLF script, and an LF batch file**
>
> ```bash
> printf 'line1\r\nline2\r\n' > s.sh
> printf 'x\ny\n' > r.bat
> git add s.sh r.bat 2>&1
> # warning: in the working copy of 'r.bat', LF will be replaced by CRLF the next time Git touches it
> # warning: in the working copy of 's.sh', CRLF will be replaced by LF the next time Git touches it
> git ls-files --eol r.bat s.sh
> # i/lf    w/lf    attr/text eol=crlf    	r.bat
> # i/lf    w/crlf  attr/text eol=lf      	s.sh
> ```
>
> *Shows:* both are stored as LF. The batch file's working file is LF and will be
> rewritten to CRLF; the script's working file is CRLF and will be rewritten.
>
> **Task 2 — commit, delete, check out**
>
> ```bash
> git commit -q -m 'Add scripts'
> rm s.sh r.bat && git checkout -q s.sh r.bat
> od -c s.sh | head -n 1
> # 0000000   l   i   n   e   1  \n   l   i   n   e   2  \n
> od -c r.bat | head -n 1
> # 0000000   x  \r  \n   y  \r  \n
> ```
>
> *Shows:* `eol=lf` gave LF and `eol=crlf` gave CRLF, whatever was committed
> and whatever platform this ran on.
>
> **Task 3 — ask Git what applies**
>
> ```bash
> git check-attr text eol -- s.sh r.bat
> # s.sh: text: set
> # s.sh: eol: lf
> # r.bat: text: set
> # r.bat: eol: crlf
> git check-attr eol -- README.md
> # README.md: eol: unspecified
> ```
>
> *Shows:* `git check-attr <attribute>... -- <path>...` prints one line per
> attribute and path: `set`, `unset`, a value, or `unspecified`.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `-diff`, `-merge` and `binary`

```
NAME
  -diff, -merge, binary — stop Git treating a path as text

SYNTAX
  *.dat  -diff          never show a line diff for these paths
  *.cfg  -merge         never merge these paths line by line
  *.img  binary         shorthand for -diff -merge -text

OPTIONS
  -diff    git diff prints "Binary files ... differ"
  -merge   a merge that changes the path on both sides is a conflict, and the
           current branch's version is left in the working file
  binary   a macro: unsets diff, merge and text

WHY
  Line-based diffing and merging make sense for text. For data that looks like
  text but is not, a line merge can produce a file that is wrong without any
  warning.

PRECONDITION
  # Git already treats a file with a NUL byte as binary, with no attribute at
  #   all (Try it 4). The attributes matter most for content that looks like
  #   text.

SCENARIOS
  A generated data file that people should never merge by hand. A format
  where a line merge would be meaningless.

WHAT IT DOES
  Changes only what Git does with the path in diff and merge. It does not
  change what is stored or whether the path is tracked.
```

> **Try it 4 — a NUL file, a text-looking file, and the `binary` macro** · about
> 6 minutes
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
> git config core.autocrlf false
> printf '\000\001binary-v1' > p.bin
> printf 'one\ntwo\n' > t.dat
> git add -A && git commit -q -m 'Add files, no attributes'
> printf '\000\002binary-v2' > p.bin
> printf 'one\nTWO\n' > t.dat
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain
> #  M p.bin
> #  M t.dat
> ```
>
> **Task 1 — no attribute at all**
>
> ```bash
> git diff p.bin | tail -n 1
> # Binary files a/p.bin and b/p.bin differ
> git diff t.dat | tail -n 2
> # -two
> # +TWO
> ```
>
> *Shows:* with no attribute, Git still calls the file with a NUL byte binary,
> and diffs the text-looking one line by line.
>
> **Task 2 — `-diff` on the text-looking file**
>
> ```bash
> echo '*.dat -diff' > .gitattributes
> git diff t.dat | tail -n 1
> # Binary files a/t.dat and b/t.dat differ
> git check-attr diff merge -- t.dat p.bin
> # t.dat: diff: unset
> # t.dat: merge: unspecified
> # p.bin: diff: unspecified
> # p.bin: merge: unspecified
> ```
>
> *Shows:* `-diff` made a text-looking file report as binary. `p.bin` needs no
> attribute for that. (`unset` is what `-diff` gives; `unspecified` is a
> path no rule mentions.)
>
> **Task 3 — the `binary` macro**
>
> ```bash
> echo '*.img binary' >> .gitattributes
> git check-attr -a -- x.img
> # x.img: binary: set
> # x.img: diff: unset
> # x.img: merge: unset
> # x.img: text: unset
> ```
>
> *Shows:* `binary` is shorthand: it sets itself and unsets `diff`, `merge` and
> `text`.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Try it 5 — what `-merge` does to a merge** · about 7 minutes
>
> The two branches change different lines of two files that differ only in
> their name: `c.txt`, which merges, and `c.cfg`, which has `-merge`.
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
> git config core.autocrlf false
> echo '*.cfg -merge' > .gitattributes
> printf 'a\nb\nc\nd\ne\n' > c.cfg && printf 'a\nb\nc\nd\ne\n' > c.txt
> git add -A && git commit -q -m base
> git switch -q -c side
> printf 'a\nb\nc\nd\nE-side\n' > c.cfg && printf 'a\nb\nc\nd\nE-side\n' > c.txt
> git commit -q -am 'side changes the last line'
> git switch -q main
> printf 'A-main\nb\nc\nd\ne\n' > c.cfg && printf 'A-main\nb\nc\nd\ne\n' > c.txt
> git commit -q -am 'main changes the first line'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 2
> ```
>
> **Task 1 — merge**
>
> ```bash
> git merge side 2>&1
> # warning: Cannot merge binary files: c.cfg (HEAD vs. side)
> # Auto-merging c.cfg
> # CONFLICT (content): Merge conflict in c.cfg
> # Auto-merging c.txt
> # Automatic merge failed; fix conflicts and then commit the result.
> git status --porcelain
> # UU c.cfg
> # M  c.txt
> ```
>
> *Shows:* the two edits were on different lines and `c.txt` merged. `c.cfg`
> has `-merge`, so Git did not try: the same two edits are a conflict.
>
> **Task 2 — what the conflicted file holds**
>
> ```bash
> cat c.cfg
> # A-main
> # b
> # c
> # d
> # e
> cat c.txt
> # A-main
> # b
> # c
> # d
> # E-side
> ```
>
> *Shows:* there are no conflict markers: `c.cfg` is the current branch's file
> unchanged, so `E-side` is missing. `c.txt` has both edits.
>
> **Task 3 — resolve it by choosing a whole file**
>
> ```bash
> git checkout --theirs c.cfg 2>&1
> # Updated 1 path from the index
> cat c.cfg
> # a
> # b
> # c
> # d
> # E-side
> git add c.cfg && git commit -q -m 'Merge side'
> git log --oneline | wc -l
> # 4
> ```
>
> *Shows:* with `-merge` you pick one side's whole file, or combine the two
> by hand. Choosing `--theirs` kept `E-side` and lost `A-main`.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `diff=<driver>` and `diff.<driver>.textconv`

```
NAME
  diff=<driver>, diff.<driver>.textconv — change the text Git diffs

SYNTAX
  .gitattributes:           *.md  diff=shout
  git config diff.shout.textconv <command>

OPTIONS
  diff=<name>             picks a driver by name
  diff.<name>.textconv    a command; Git runs it on a temporary copy of each
                          version and diffs the output
  git diff --no-textconv  shows the real content instead

WHY
  A format that Git sees as binary, or a text format that diffs badly, can be
  shown as readable text for review. The stored content does not change.

PRECONDITION
  # Both halves are needed. `diff=<name>` alone changes nothing (Try it 6).
  # The command takes the file name as its argument and prints text.

SCENARIOS
  A word-processor or PDF file shown as extracted text. Minified content shown
  in a readable form.

WHAT IT DOES
  Runs the command on the old and the new version and compares the two
  outputs. It applies to `git diff`, `git log -p` and `git show`.
```

> The Try it uses a deliberately visible command, one that upper-cases the
> text, so you can see the command ran. Real drivers (a document-to-text
> tool, say) were not run here.

> **Try it 6 — a driver that upper-cases** · about 6 minutes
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
> git config core.autocrlf false
> printf '#!/bin/sh\ntr a-z A-Z < "$1"\n' > upper.sh && chmod +x upper.sh
> echo '*.md diff=shout' > .gitattributes
> echo 'Some prose line one.' > r.md
> git add -A && git commit -q -m one
> echo 'Some prose line one, changed.' > r.md
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status --porcelain
> #  M r.md
> ```
>
> **Task 1 — the attribute alone**
>
> ```bash
> git diff r.md | tail -n 2
> # -Some prose line one.
> # +Some prose line one, changed.
> ```
>
> *Shows:* `diff=shout` names a driver that does not exist yet, so the diff is
> ordinary.
>
> **Task 2 — add the command**
>
> ```bash
> git config diff.shout.textconv "$PWD/upper.sh"
> git diff r.md | tail -n 2
> # -SOME PROSE LINE ONE.
> # +SOME PROSE LINE ONE, CHANGED.
> git diff --no-textconv r.md | tail -n 2
> # -Some prose line one.
> # +Some prose line one, changed.
> ```
>
> *Shows:* with the command set, the diff is of its output. The file itself
> is unchanged, and `--no-textconv` shows what is really there.
>
> **Task 3 — other commands use it too**
>
> ```bash
> git commit -q -am two
> git show --format=%s | tail -n 2
> # -SOME PROSE LINE ONE.
> # +SOME PROSE LINE ONE, CHANGED.
> git check-attr diff -- r.md
> # r.md: diff: shout
> ```
>
> *Shows:* `git show` (and `git log -p`) use the driver as well, and
> `check-attr` names it.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — `export-ignore` and `git archive`

```
NAME
  export-ignore — leave a path out of git archive

SYNTAX
  NOTES.md  export-ignore
  docs/     export-ignore
  git archive [--worktree-attributes] --format=tar|zip <tree-ish>

OPTIONS
  export-ignore            the path is not in the archive; it stays tracked
  --worktree-attributes    also read .gitattributes from the working folder

WHY
  Internal notes, CI files and test data belong in the repository and not in
  the release tarball.

PRECONDITION
  # `git archive` reads the attributes of the tree it archives, that is the
  #   committed .gitattributes, not the file you are editing (Try it 7).

SCENARIOS
  A release archive built from a tag.

WHAT IT DOES
  Builds the archive from the named commit and applies export-ignore from the
  committed .gitattributes in that commit (and from .git/info/attributes).
```

> **Try it 7 — which `.gitattributes` the archive reads** · about 7 minutes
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
> git config core.autocrlf false
> mkdir docs && echo n > NOTES.md && echo d > docs/a.md && echo c > keep.txt
> printf 'NOTES.md export-ignore\ndocs/ export-ignore\n' > .gitattributes
> git add -A && git commit -q -m one
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git ls-files
> # .gitattributes
> # NOTES.md
> # docs/a.md
> # keep.txt
> ```
>
> **Task 1 — what the archive holds**
>
> ```bash
> git archive --format=tar HEAD | tar -t
> # .gitattributes
> # keep.txt
> git status --porcelain | wc -l
> # 0
> ```
>
> *Shows:* `NOTES.md` and the whole of `docs/` are missing from the archive and
> still tracked (all four files are in `git ls-files`). A rule `docs/` with a
> slash covers the folder. `.gitattributes` itself is in the archive, unless you
> give it its own `export-ignore`.
>
> **Task 2 — a rule that is not committed**
>
> ```bash
> echo 'keep.txt export-ignore' >> .gitattributes
> git archive --format=tar HEAD | tar -t
> # .gitattributes
> # keep.txt
> git archive --worktree-attributes --format=tar HEAD | tar -t
> # .gitattributes
> ```
>
> *Shows:* the new line is in the working file only, so the plain archive
> ignores it. With `--worktree-attributes` it applies. Commit the rule, or
> pass the option.
>
> **Task 3 — a rule kept on this machine**
>
> ```bash
> git checkout -q -- .gitattributes
> echo 'keep.txt export-ignore' >> .git/info/attributes
> git archive --format=tar HEAD | tar -t
> # .gitattributes
> git check-attr export-ignore -- NOTES.md keep.txt
> # NOTES.md: export-ignore: set
> # keep.txt: export-ignore: set
> ```
>
> *Shows:* `.git/info/attributes` is read by the archive and is never
> committed, so nobody else's archive is affected.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: One Repository, Every Attribute

One continuous run in `src/`, as `demoit`. Each step's block holds commands
only; the **Expected:** line says what to look for.

### Step 1 — Make the repository and a CRLF file

```bash
cd ~/git-mastery-labs/22b-gitattributes/src
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
git config core.autocrlf false
printf 'line1\r\nline2\r\n' > windows-style.txt
git add -A
git commit -q -m "Add a CRLF file, no attributes"
git ls-files --eol
```

**Expected:** one line, `i/crlf  w/crlf  attr/` followed by the path: stored
as CRLF, with no rule.

### Step 2 — Add `text=auto` the obvious way

```bash
echo '*.txt text=auto' > .gitattributes
git add -A
git status --porcelain
git commit -q -m "Add text=auto"
git ls-files --eol windows-style.txt
```

**Expected:** only `A  .gitattributes` in the status. Then `i/crlf  w/crlf`
with `attr/text=auto`: the stored copy is still CRLF.

### Step 3 — Renormalize

```bash
git add --renormalize .
git status --porcelain
git commit -q -m "Renormalize"
git ls-files --eol windows-style.txt
```

**Expected:** `M  windows-style.txt` staged; afterwards `i/lf    w/crlf`.

### Step 4 — A fresh checkout

```bash
rm windows-style.txt && git checkout -q windows-style.txt
git ls-files --eol windows-style.txt
```

**Expected:** `i/lf    w/lf`. On a platform whose native ending is CRLF this
line would read `w/crlf` (Try it 2).

### Step 5 — `eol=lf` on a new file

```bash
printf '*.sh text eol=lf\n' >> .gitattributes
printf 'line1\r\nline2\r\n' > script.sh
git add -A
git commit -q -m "Add script.sh"
rm script.sh && git checkout -q script.sh
git ls-files --eol script.sh
```

**Expected:** a warning that CRLF will be replaced by LF; the commit succeeds;
`i/lf    w/lf` with `attr/text eol=lf`.

### Step 6 — Binary files

```bash
printf '*.dat -diff\n' >> .gitattributes
printf '\000\001binary' > data.bin
printf 'one\ntwo\n' > data.dat
git add -A
git commit -q -m "Add data files"
printf '\000\002binary-changed' > data.bin
printf 'one\nTWO\n' > data.dat
git diff data.bin data.dat | grep -c 'Binary files'
```

**Expected:** `2`: the NUL file is binary with no attribute, and `data.dat` is
by its `-diff`.

### Step 7 — A diff driver

```bash
git checkout -q -- data.bin data.dat
printf '#!/bin/sh\ntr a-z A-Z < "$1"\n' > upper.sh
chmod +x upper.sh
printf '*.md diff=shout\n' >> .gitattributes
echo "Some prose line one." > README-test.md
git add -A
git commit -q -m "Add README-test.md and the driver script"
echo "Some prose line one, changed." > README-test.md
git diff README-test.md | tail -n 2
git config diff.shout.textconv "$PWD/upper.sh"
git diff README-test.md | tail -n 2
```

**Expected:** first the ordinary two lines (`-Some prose line one.`,
`+Some prose line one, changed.`), then the same two upper-cased.

### Step 8 — `export-ignore`

```bash
git checkout -q -- README-test.md
echo "internal notes" > NOTES.md
printf 'NOTES.md export-ignore\n' >> .gitattributes
git add -A
git commit -q -m "Add NOTES.md with export-ignore"
git archive --format=tar HEAD | tar -t | grep -c NOTES.md
git ls-files | grep -c NOTES.md
```

**Expected:** `0` (not in the archive), then `1` (still tracked).

### Step 9 — Read every rule back

```bash
git check-attr -a -- windows-style.txt script.sh data.dat README-test.md NOTES.md
```

**Expected:** `text: auto` for `windows-style.txt`; `text: set` and `eol: lf`
for `script.sh`; `diff: unset` for `data.dat`; `diff: shout` for
`README-test.md`; `export-ignore: set` for `NOTES.md`. `NOTES.md` also shows
`diff: shout`, because `*.md` matches it too.

---

## Part 4 — Decision Guide

| Situation | What to do | Why |
|---|---|---|
| A rule was added and an old file is unchanged | `git add --renormalize .`, then commit | A plain `git add -A` does not reprocess it (Try it 1, 2) |
| Which ending is stored and which is on disk? | `git ls-files --eol <path>` | Prints `i/` and `w/` and the rule (Try it 1) |
| The working file still has the old ending after renormalizing | Rewrite it: `rm <file>` and `git checkout <file>` | The index changed, the working file did not (Try it 2) |
| One team, several platforms, one ending for storage | `* text=auto` | Stores LF, each platform gets its native ending (Try it 2) |
| A file must have one ending on every platform | `text eol=lf` or `text eol=crlf` | The working file is fixed by the rule (Try it 3) |
| A data file must never be diffed or merged by line | `-diff -merge`, or `binary` | Diff prints "Binary files"; a merge is a conflict (Try it 4, 5) |
| A binary format should show readable diffs | `diff=<name>` and `diff.<name>.textconv` | Git diffs the command's output (Try it 6) |
| A path should stay out of release archives | `export-ignore`, committed | The archive reads the committed file (Try it 7) |
| An `export-ignore` rule that only you want | `.git/info/attributes` | Read by the archive, never committed (Try it 7) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# DIAGNOSE
# ─────────────────────────────────────────────────────
git ls-files --eol [<path>]            # i/ index, w/ working file, attr/ the rule
git check-attr <attr>... -- <path>...  # set, unset, a value, or unspecified
git check-attr -a -- <path>            # every attribute that applies
git diff --no-textconv <path>          # the real content, not the driver's output

# ─────────────────────────────────────────────────────
# APPLY A NEW RULE TO TRACKED FILES
# ─────────────────────────────────────────────────────
git add --renormalize .                # then commit
rm <file> && git checkout <file>       # rewrite the working file

# ─────────────────────────────────────────────────────
# RULES (in .gitattributes)
# ─────────────────────────────────────────────────────
# *.txt text=auto           store LF, native ending on checkout
# *.sh  text eol=lf         working file LF
# *.bat text eol=crlf       working file CRLF
# *.dat -diff               no line diff
# *.cfg -merge              no line merge
# *.img binary              -diff -merge -text
# *.md  diff=<name>         plus: git config diff.<name>.textconv <command>
# NOTES.md export-ignore    left out of git archive

# ─────────────────────────────────────────────────────
# ARCHIVE
# ─────────────────────────────────────────────────────
git archive --format=tar HEAD | tar -t                          # committed rules
git archive --worktree-attributes --format=tar HEAD | tar -t    # working file too
```

---

## What You Learned

- ✅ Read the three places a line ending sits with `git ls-files --eol`
  (Try it 1)
- ✅ Saw `text=auto` convert a new file at once and leave a tracked one alone,
  and repaired it with `git add --renormalize` (Try it 1, 2)
- ✅ Saw that a checkout writes the ending the platform and rules ask for, with
  `core.eol` standing in for Windows (Try it 2)
- ✅ Fixed the working-file ending with `eol=lf` and `eol=crlf` (Try it 3)
- ✅ Told what Git does with no attribute (NUL means binary) from what `-diff`,
  `-merge` and `binary` add (Try it 4, 5)
- ✅ Built a diff driver and saw that the attribute alone does nothing (Try it 6)
- ✅ Left files out of an archive, and found which `.gitattributes` it reads
  (Try it 7)

---

## Key Takeaways

1. **A rule added later does not reprocess an unchanged tracked file.** Try it 1, Task 1: after `text=auto` and a commit, `git ls-files --eol` still said `i/crlf`. `git add --renormalize .` stages the change (Try it 2, Task 1).

2. **A new file is converted by its first `git add`.** Try it 1, Task 2: `i/lf` with `w/crlf` and a warning. The trap is only for files that were tracked before the rule.

3. **Renormalizing changes the index and the next checkout, not the file on disk.** Try it 2: `i/lf  w/crlf` after the commit, `w/lf` after `rm` and `git checkout`.

4. **What a checkout writes for `text=auto` depends on the platform.** Try it 2, Task 3: with `core.eol` set to `crlf`, the same commit gave `w/crlf` and Git reported no change. This was a stand-in, not a Windows run. `eol=lf` and `eol=crlf` give the same result everywhere (Try it 3).

5. **Git already treats a file with a NUL byte as binary.** Try it 4, Task 1. `-diff` matters for content that looks like text (Task 2), and `binary` is a macro for `-diff -merge -text` (Task 3).

6. **`-merge` turns a clean merge into a conflict with no markers.** Try it 5: the same two edits merged in `c.txt` and conflicted in `c.cfg`, which kept only the current branch's lines.

7. **`diff=<name>` does nothing without `diff.<name>.textconv`.** Try it 6: the diff was ordinary until the command was set, and `--no-textconv` shows the real content.

8. **`git archive` reads the committed `.gitattributes`.** Try it 7: an uncommitted `export-ignore` line had no effect until `--worktree-attributes`, and `.git/info/attributes` also applies.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git ls-files --eol [<path>]` | Index and working-file endings, and the rule |
| `git add --renormalize .` | Reprocess tracked files through the current rules |
| `git check-attr <attr> -- <path>` | The value an attribute has for a path |
| `git check-attr -a -- <path>` | Every attribute for a path |
| `git config diff.<name>.textconv <command>` | The command behind `diff=<name>` |
| `git diff --no-textconv <path>` | The diff of the real content |
| `git archive --format=tar HEAD \| tar -t` | What an archive would hold |
| `git archive --worktree-attributes ...` | Also read the working `.gitattributes` |
| `git config core.eol <lf\|crlf\|native>` | The ending `text=auto` writes on checkout |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A new `.gitattributes` rule does nothing to an old file | Tracked and unchanged, so `git add -A` skips it | `git add --renormalize .`, commit |
| The file still has CRLF right after renormalizing | The index changed, the working file did not | `rm <file> && git checkout <file>` |
| `warning: ... CRLF will be replaced by LF the next time Git touches it` | The rule will rewrite the working file on a later add or checkout | Expected; the stored copy is already converted |
| `git diff` of a text-looking data file shows lines | No `-diff` rule | `*.ext -diff` |
| A merge of a data file conflicts with no markers | `-merge` is set, so Git keeps the current branch's file | Choose a side with `git checkout --theirs <file>`, or combine by hand |
| `diff=<name>` changes nothing | No `diff.<name>.textconv` in configuration | `git config diff.<name>.textconv <command>` |
| `export-ignore` has no effect on the archive | The line is not committed | Commit it, or `--worktree-attributes`, or use `.git/info/attributes` |
| `git status` is clean but `export-ignore` was added | `export-ignore` never affects status or tracking | Check with `git archive ... \| tar -t` |
| Results differ from this demo on Windows | The installer's `core.autocrlf` or `core.eol` differ | Set `core.autocrlf false` in the repository, as the Try it units do |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/22b-gitattributes/src/break-fix
cd ~/git-mastery-labs/22b-gitattributes/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
git config core.autocrlf false
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — add text=auto to a tracked file, expect an LF blob
printf 'a\r\nb\r\n' > notes.txt
git add -A && git commit -q -m "add notes.txt with CRLF"
echo "*.txt text=auto" > .gitattributes
git add -A && git commit -q -m "add text=auto"
git ls-files --eol notes.txt

# Command 2 — a data file that conflicts with no markers
echo "*.cfg -merge" >> .gitattributes
printf 'a\nb\nc\nd\ne\n' > c.cfg
git add -A && git commit -q -m "add c.cfg"
git switch -q -c side
printf 'a\nb\nc\nd\nE-side\n' > c.cfg && git commit -q -am "side"
git switch -q main
printf 'A-main\nb\nc\nd\ne\n' > c.cfg && git commit -q -am "main"
git merge side 2>&1
cat c.cfg
git merge --abort

# Command 3 — diff=custom, nothing else
echo "custom" > data.custom
echo "*.custom diff=custom" >> .gitattributes
git add -A && git commit -q -m "add data.custom"
echo "custom changed" > data.custom
git diff data.custom | tail -n 2

# Command 4 — export-ignore, then archive
git checkout -q -- data.custom
echo "internal" > INTERNAL.md
git add -A && git commit -q -m "add INTERNAL.md"
echo "INTERNAL.md export-ignore" >> .gitattributes
git archive --format=tar HEAD | tar -t | grep -c INTERNAL.md
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — a tracked file, a rule added later**

```
i/crlf  w/crlf  attr/text=auto        	notes.txt
```

The stored copy is still CRLF (`i/crlf`) though the rule applies: `git add -A`
had no reason to reprocess an unchanged file (Try it 1).

Fix: `git add --renormalize .`, then commit. `git ls-files --eol notes.txt`
then reads `i/lf`. To rewrite the working file too: `rm notes.txt && git checkout notes.txt`.

---

**Error 2 — `-merge` on a file that was edited on both sides**

```
warning: Cannot merge binary files: c.cfg (HEAD vs. side)
Auto-merging c.cfg
CONFLICT (content): Merge conflict in c.cfg
Automatic merge failed; fix conflicts and then commit the result.
A-main
b
c
d
e
```

`-merge` stops Git merging the file line by line, so the two edits to
different lines conflict, and the working file is the current branch's version
without markers. `E-side` is not in it.

Fix: choose a side with `git checkout --theirs c.cfg` (or `--ours`), or edit
the file by hand to hold both changes, then `git add c.cfg` and commit. If a
line merge is wanted for this file, remove `-merge` for it.

---

**Error 3 — a driver name with no configuration**

```
-custom
+custom changed
```

An ordinary line diff. `diff=custom` names a driver, and no `diff.custom.textconv`
is set, so Git has nothing to run.

Fix: `git config diff.custom.textconv <command>`, where the command takes a file
name and prints text.

---

**Error 4 — `export-ignore` that is not committed**

```
1
```

`INTERNAL.md` is still in the archive: `git archive HEAD` reads the
`.gitattributes` in the commit, and the new line is only in the working file.

Fix: commit `.gitattributes`, then archive again (the count is `0`); or archive
with `--worktree-attributes`. The file stays tracked either way.

</details>

---

## Interview Prep

**Q1. A teammate adds `text=auto` and the committed CRLF file still has CRLF in the repository. Why, and what do you run?**
The file was tracked before the rule, and its bytes on disk did not change, so `git add -A` found nothing to do (Try it 1). `git add --renormalize .` stages the converted copy; commit it. `git ls-files --eol <file>` shows `i/lf` afterwards. A file staged for the first time does not have this problem, because its first `add` converts it.

**Q2. After renormalizing, the file on disk is still CRLF. Is something wrong?**
No. The index changed and the working file did not (Try it 2, Task 1). The working file is rewritten the next time Git writes it, for instance after `rm` and `git checkout`. What it becomes depends on the rule: `eol=lf` and `eol=crlf` fix it, and `text=auto` follows the platform's native ending, which `core.eol` sets. Git reports no change when a working file differs from the index only in ending.

**Q3. Why choose `eol=lf` over `text=auto` for a shell script?**
`text=auto` stores LF and lets each platform get its native ending on checkout, so a Windows checkout writes CRLF (Try it 2, Task 3). `eol=lf` fixes the working file at LF everywhere (Try it 3), which is the point for a file whose ending can matter to the program that reads it. This demo shows the checkout result; it did not run a script on Windows.

**Q4. What do `-diff` and `-merge` change, and what does Git do with no attribute?**
With no attribute, Git already calls a file with a NUL byte binary (Try it 4, Task 1). `-diff` makes a text-looking file print "Binary files ... differ" (Task 2). `-merge` makes a change on both sides a conflict, with no markers and the current branch's file in the working folder (Try it 5). `binary` sets both and `-text`.

**Q5. How do you get a readable diff of a format Git treats as binary?**
A diff driver: `diff=<name>` in `.gitattributes` and `git config diff.<name>.textconv <command>`. The command prints the text to compare (Try it 6). The attribute alone changes nothing, and `--no-textconv` shows the real content. The Try it used an upper-casing command so the effect was visible; a real converter for a particular format was not run here.

**Q6. A release archive still contains a file you marked `export-ignore`. Why?**
The line is probably not committed: `git archive HEAD` reads the `.gitattributes` in the commit (Try it 7, Task 2). Commit it, or use `--worktree-attributes`, or put the line in `.git/info/attributes` if it is only for you.

---

## What's Next

**Next: Demo 23a — Rewriting History.** `git filter-branch`, `git filter-repo`
and amending an old commit.

After it, Section 6 is expected to continue with another clean-up tool
(Demo 23b), garbage collection and internals maintenance (Demo 24), Git hooks
(Demo 25a), and Husky, lint-staged and commitlint (Demo 25b). None of these
has been reviewed, so this list is unchecked.

---

## References

| Topic | Resource |
|---|---|
| gitattributes documentation | https://git-scm.com/docs/gitattributes |
| git-ls-files documentation (`--eol`) | https://git-scm.com/docs/git-ls-files |
| git-check-attr documentation | https://git-scm.com/docs/git-check-attr |
| git-archive documentation (`export-ignore`) | https://git-scm.com/docs/git-archive |

---

## Appendix — Anki Cards

**22b-gitattributes-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::22b-gitattributes
#separator:Comma
#columns:Front,Back,Tags
"You add text=auto and commit. A tracked CRLF file is unchanged on disk. Is the stored copy LF now?","No. git add -A has no reason to reprocess an unchanged file, so git ls-files --eol still shows i/crlf. git add --renormalize . then a commit converts it.","demo22b gitattributes renormalize text-auto"
"Does a new file need --renormalize for text=auto?","No. Its first git add converts it (i/lf, w/crlf) and warns that the working file will be rewritten.","demo22b gitattributes text-auto new-file"
"What does git ls-files --eol print?","For each path: i/<ending in the index>, w/<ending in the working file> and attr/<the rule that applies>. Endings are lf, crlf, mixed, none or -text.","demo22b gitattributes ls-files-eol diagnostic"
"After --renormalize and a commit, what ending does the working file have?","The one it had before: the index changed, not the file on disk. It changes when Git rewrites it, for example after rm and git checkout.","demo22b gitattributes renormalize working-file"
"What ending does a checkout write for text=auto?","The platform's native one, set by core.eol: LF on Linux and macOS, CRLF where core.eol is crlf. A stand-in with core.eol crlf gave w/crlf for the same commit.","demo22b gitattributes core-eol checkout"
"How does eol=lf differ from text=auto?","eol=lf fixes the working file at LF on every platform. text=auto stores LF and writes the platform's native ending on checkout.","demo22b gitattributes eol-lf text-auto"
"Does Git need an attribute to treat a file with a NUL byte as binary?","No. With no attribute, git diff already prints 'Binary files ... differ' for it.","demo22b gitattributes binary nul-byte"
"What does -diff change for a text-looking file?","git diff prints 'Binary files ... differ' instead of a line diff.","demo22b gitattributes diff-unset"
"What does -merge do when both branches change the file?","It is a conflict with no markers: 'Cannot merge binary files', and the working file is the current branch's version. Choose a side with git checkout --theirs or combine by hand.","demo22b gitattributes merge-unset conflict"
"What does the binary attribute stand for?","A macro: it sets binary and unsets diff, merge and text.","demo22b gitattributes binary-macro"
"What two things does a custom diff driver need?","diff=<name> in .gitattributes and git config diff.<name>.textconv <command>. The attribute alone gives an ordinary diff.","demo22b gitattributes diff-driver textconv"
"How do you see the real diff when a textconv driver is set?","git diff --no-textconv <path>","demo22b gitattributes no-textconv"
"Which .gitattributes does git archive HEAD read?","The one committed in HEAD, plus .git/info/attributes. An uncommitted line is ignored unless --worktree-attributes is given.","demo22b gitattributes export-ignore archive"
"What does git check-attr text eol -- <path> print?","One line per attribute: 'set', 'unset', a value such as lf, or 'unspecified'.","demo22b gitattributes check-attr diagnostic"
```

---

## Appendix — Quiz

**22b-gitattributes-quiz.md:**

````markdown
# Quiz — Demo 22b: .gitattributes Mastery

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 23a.

---

**Q1.** You add `text=auto` and commit. A tracked CRLF file did not change on
disk. What does `git ls-files --eol` show for it?

- A) `i/lf`, because the rule now applies
- B) `i/crlf`: a plain `git add -A` did not reprocess it
- C) `i/mixed`
- D) An error

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 1. `git add --renormalize .` repairs it.

</details>

---

**Q2.** Does a file staged for the first time need `--renormalize` for
`text=auto` to apply?

- A) Yes, always
- B) Only on Windows
- C) Only if it has a shebang line
- D) No: its first `git add` converts it

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2: `i/lf` with `w/crlf`.

</details>

---

**Q3.** Right after `git add --renormalize .` and a commit, what does
`git ls-files --eol` show for the file?

- A) `i/lf` and `w/crlf`
- B) `i/crlf` and `w/lf`
- C) `i/lf` and `w/lf`
- D) `i/crlf` and `w/crlf`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 1: the index changed, the working file did not.

</details>

---

**Q4.** What decides the ending a `text=auto` file gets on checkout?

- A) Always LF
- B) Always CRLF
- C) The platform's native ending, which `core.eol` sets
- D) The ending it was committed with

<details>
<summary>Answer</summary>

**C** — Try it 2, Tasks 2 and 3: LF here, CRLF with `core.eol` set to `crlf`.

</details>

---

**Q5.** A file has `text eol=crlf`. What does a checkout write, on any
platform?

- A) LF
- B) CRLF
- C) Whatever the editor used
- D) The native ending

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 2.

</details>

---

**Q6.** With no attribute at all, what does `git diff` print for a file that
holds a NUL byte?

- A) A line diff
- B) An error
- C) Nothing
- D) `Binary files ... differ`

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 1.

</details>

---

**Q7.** What does `-diff` change for a file that looks like text?

- A) `git diff` prints `Binary files ... differ`
- B) Nothing
- C) The file is no longer tracked
- D) It is merged differently

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 2.

</details>

---

**Q8.** Both branches change different lines of a file that has `-merge`.
What happens on `git merge`?

- A) A clean merge
- B) Conflict markers in the file
- C) A conflict, and the working file is the current branch's version
- D) The merge is refused

<details>
<summary>Answer</summary>

**C** — Try it 5. There are no markers; `E-side` was missing from the file.

</details>

---

**Q9.** `*.md diff=shout` is committed, and nothing else is set. What does
`git diff` show for a changed `.md` file?

- A) An error
- B) An ordinary line diff
- C) A binary diff
- D) An upper-cased diff

<details>
<summary>Answer</summary>

**B** — Try it 6, Task 1. `diff.shout.textconv` is also needed.

</details>

---

**Q10.** You add `export-ignore` to the working `.gitattributes` and do not
commit it. Does `git archive HEAD` leave the file out?

- A) Yes
- B) No: it reads the committed file, unless `--worktree-attributes` is given
- C) Only for `.md` files
- D) Only on a tag

<details>
<summary>Answer</summary>

**B** — Try it 7, Task 2.

</details>

---

**Q11.** What does `git check-attr` print for a path no rule mentions?

- A) `unset`
- B) An error
- C) `unspecified`
- D) Nothing

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 3.

</details>

---

**Q12.** Which attribute set is the `binary` macro shorthand for?

- A) Sets `diff` and `merge`
- B) Unsets `diff`, `merge` and `text`
- C) Sets `text` and `eol`
- D) Unsets `export-ignore`

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 3.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 23a |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````