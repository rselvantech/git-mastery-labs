# Demo 28 — Scenario: Debugging with Git

## Overview

Demo 16 taught `bisect` by hand and with `git bisect run`; Demo 07 taught
`log -S`, `-G` and `--grep`. Both answer "which commit?" by *searching
history*. This demo adds the third route: `git blame`, which starts from a
line in the file you have now and asks which commit wrote it. It also shows
what blame does with a whitespace-only commit and with a line that was moved or
copied from another file. Then it shows when `bisect run` and `-S`/`-G`
mislead, and how to catch that before you trust the answer.

Every Git behaviour below was **replayed** on Git 2.56.1 (and the Try it units
on 2.43.0 with the same output). The wording of the `-C`, `-M` and
`--score-debug` options is **documentation-based**: Part 2 names the page and the
day it was read.

**What this demo covers:**

- `git blame`: plain, `-s`, `-L` and `-w`, and what each does to attribution
  (Try it 1, Step 1)
- The three `-C` levels, each isolated by a scenario built to succeed at that
  level and fail below it (Try it 2, Steps 2–4)
- The detection threshold and `--score-debug`: why a short copied line is not
  found even at three `-C` (Step 5)
- `-S` against `-G` on the same history, as an application of Demo 07 (Step 6)
- `bisect run` as an application of Demo 16: the script has to exist and work
  at every commit it is run on (Try it 3, Step 7, Break-Fix 1 and 2)

> **Checkpoint note:** Part 3's walkthrough runs 7 steps in one repository. A
> natural stopping point is after Step 4, once the three `-C` levels are done;
> a matching marker sits there. Steps 5–7 continue in the same repository.

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 16 complete | Manual `bisect`, and `git bisect run` with its exit-status rules (its Try it 5) | You can say which exit status means good, bad and skip |
| Demo 07 complete | `git log -S`, `-G` and `--grep` | You can say what `-S` counts |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2, with a POSIX `sh` | — |

> Demo 28 uses its own repositories: `src/taskflow/` for the walkthrough and
> `src/break-fix/`. It does not depend on any repository from an earlier demo,
> and it needs no language runtime: the test scripts are plain `sh`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git blame <file>` | Names, for each line, the last commit that changed it; `-s` drops the author and date, `-L` limits the lines (Try it 1) |
| `git blame -w` | Treats a whitespace-only change as if it had not happened, so the line is blamed on the commit before it (Try it 1) |
| `git blame -C`, `-C -C`, `-C -C -C` | Three widening searches for the file a line was moved or copied from: files changed in the same commit, then also the commit that created the file, then any commit (Try it 2, Steps 2–4) |
| What a successful `-C` reports | The commit that first wrote the line in the *source* file, not the commit that moved it (Step 2) |
| The `-C` threshold and `--score-debug` | A copied line is only found if enough letters and digits match (40 by default for `-C`); `--score-debug` prints the score (Step 5) |
| `-S` against `-G` | `-S` counts occurrences of a string; `-G` matches changed lines by regex, so it also finds a whitespace-only edit (Step 6) |
| `bisect run` needs its script everywhere | A script tracked only late in history is missing from older checkouts; put it outside the repository (Try it 3, Break-Fix 1) |
| The good boundary is an assumption | `bisect` trusts the commit you call good; one you did not test can make the answer wrong (Break-Fix 2) |

---

## Directory Structure

```
28-debugging-with-git/
├── README.md                         # this file
├── 28-debugging-with-git-anki.csv    # Anki flashcard deck
├── 28-debugging-with-git-quiz.md     # standalone quiz
└── src/
    ├── try-it/                       # created by the Try it units
    ├── taskflow/                     # the walkthrough's repository (Part 3)
    ├── bisect-tools/                 # Step 7's test script, outside the history
    └── break-fix/                    # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/bisect-tools/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 27.*

1. `git reset --hard HEAD~1` was a mistake. What is the fastest way back, and
   why does it work?
2. A branch was force-deleted and `git log --all` shows nothing. Where is the
   commit still named?
3. `git fsck --lost-found` is run while `HEAD`'s reflog still holds a dropped
   commit. What does it print, and what does plain `git fsck` print?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `git reset --hard ORIG_HEAD`: `reset` wrote the commit `HEAD` pointed at
before it into `ORIG_HEAD` (Demo 27, Try it 1). Only the latest `reset`,
`merge` or rebase that wrote it counts; another one overwrites it.

**2.** In the hash `git branch -D` printed, and in `HEAD`'s reflog, which
recorded the commits made while the branch was checked out (Demo 27, Steps
5–8).

**3.** It lists the commit as dangling, because it does not count reflog
entries. Plain `git fsck` counts them, so it lists nothing (Demo 27, Try it 2).

</details>

---

## Part 1 — Which Tool Answers Which "Which Commit"

Three questions sound alike and need three tools:

| You know | You want | Tool | How it finds the commit |
|---|---|---|---|
| A line in the file today | The commit that wrote it | `git blame` | Walks back from the line, following its content |
| A string or a pattern | The commit that added, removed or changed it | `git log -S` / `-G` (Demo 07) | Searches every commit's diff |
| A test that passes in the past and fails now | The first commit where it fails | `git bisect run` (Demo 16) | Binary search, with the test as the judge |

Blame is the only one that starts from the current file, so it is the
quickest when you have a suspicious line. It can also answer with the wrong
commit: a formatting commit that touched the line last, or a commit that only
moved it. Part 2 introduces `git blame` and the options that look past both.

---

## Part 2 — Command Introduction

### Command introduction — `git blame`

```bash
NAME
  git blame -- show, for each line of a file, the commit that last changed it

SYNTAX
  git blame <file>               one line of output per line of the file
  git blame -s <file>            leave out the author and the date
  git blame -L <a>,<b> <file>    only lines a to b
  git blame -w <file>            ignore whitespace when comparing versions
  git blame -C <file>            also look for lines moved or copied from
                                 other files (repeat for a wider search)

OPTIONS
  -s               Suppress the author name and timestamp from the output.
  -L <a>,<b>       Annotate only the line range given.
  -w               Ignore whitespace when comparing the parent's version and
                   the child's to find where the lines came from.
  -C[<num>]        In addition to -M, detect lines moved or copied from other
                   files that were modified in the same commit. Given twice,
                   it additionally looks for copies from other files in the
                   commit that creates the file. Given three times, it
                   additionally looks for copies from other files in any
                   commit. <num> is the lower bound on the number of
                   alphanumeric characters that must be detected as
                   moving or copying for the lines to be associated with the
                   parent commit; the default is 40.
  --score-debug    Include the score: the number of alphanumeric characters
                   detected as having been moved, which must be above a
                   threshold for blame to treat the lines as moved.
  (-M, the within-file form, defaults to 20 and is not used in this demo; see
  `git help blame` for the rest)

WHY
  Blame answers "who or what wrote this line" from the file you have, with no
  test to write and no range to guess. It is only as good as its attribution:
  a cosmetic commit or a move is the last commit to touch the line, but not
  the one you are looking for. -w and -C look past those two cases.

PRECONDITION
  The file is tracked and has history. -C needs the source of the moved or
  copied line to be a tracked file at that point in history.

SCENARIOS
  Hunting for the commit that introduced a bad line, when the last commit to
  touch it is a whitespace cleanup, a reformat, a move or a copy.

WHAT IT DOES
  For each line, walks back through history to the commit where that line's
  content first appeared in its current form, comparing each commit with its
  parent. -w makes that comparison ignore whitespace. -C makes it also try
  to match the line against other files. Once -C names a source file, blame
  keeps following the line through that file's own history, so it reports
  where the content was first written, not the commit that moved it (Step 2).
```

*Documentation read 2026-12-22:* the option wording above is taken from the
`git blame` page, https://git-scm.com/docs/git-blame. The three `-C` levels
and the threshold are from there; the replays in Try it 2 and Steps 2–5 are the
check that they hold on 2.56.1 and 2.43.0.

> **Try it 1 — `blame`, `-L`, `-s` and `-w`** · about 6 minutes
>
> `<h>` would stand for a hash; none are printed here. A small `who` function
> prints the subject of the commit blame names, so the output is the same on
> every machine.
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
> git commit -q --allow-empty -m "Initial commit"
> who() { git blame --porcelain "$@" | sed -n 's/^summary //p'; }
> printf 'function add(a, b) { return a + b; }\nexports.add = add;\n' > calc.js
> git add calc.js && git commit -q -m "add calc"
> printf 'function add(a, b) { return a - b; }\nexports.add = add;\n' > calc.js
> git commit -q -am "refactor add"
> printf 'function  add(a, b) { return a - b; }\nexports.add = add;\n' > calc.js
> git commit -q -am "whitespace only"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # whitespace only
> # refactor add
> # add calc
> # Initial commit
> ```
>
> **Task 1 — plain blame**
>
> ```bash
> who -L 1,1 calc.js
> # whitespace only
> ```
>
> *Shows:* the last commit to touch line 1 is the cosmetic one. That is true
> and not useful.
>
> **Task 2 — ignore whitespace**
>
> ```bash
> who -w -L 1,1 calc.js
> # refactor add
> ```
>
> *Shows:* with `-w` the whitespace edit is treated as no change, so the line
> is blamed on the commit before it.
>
> **Task 3 — a line range, and the readable form**
>
> ```bash
> who -L 2,2 calc.js
> # add calc
> git blame -s -L 1,1 calc.js | sed 's/^[0-9a-f^]* //'
> # 1) function  add(a, b) { return a - b; }
> ```
>
> *Shows:* line 2 was never touched after the first commit, so `-L 2,2` names
> `add calc`. `-s` leaves only the hash, the line number and the line; the
> `sed` removes the hash, which differs on your machine.
>
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Try it 2 — the three `-C` levels** · about 8 minutes
>
> Each file below is built so that one `-C` level finds it and the levels
> below it do not.
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> who() { git blame --porcelain "$@" | sed -n 's/^summary //p'; }
> L='function capitalizeFirstLetter(s) { return s.charAt(0).toUpperCase(); }'
> printf '%s\n' "$L" > a.js && git add a.js && git commit -q -m "add a.js"
> printf 'x = 1\n' > c.js && git add c.js && git commit -q -m "add c.js"
> printf '// noise\n' >> a.js && git commit -q -am "noise in a.js"
> printf 'y = 2\n%s\n' "$L" > b.js && git add b.js
> git commit -q -m "create b.js, copying a line"
> printf '%s\n' "$L" >> c.js && git commit -q -am "append to c.js"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s -3
> # append to c.js
> # create b.js, copying a line
> # noise in a.js
> ```
>
> **Task 1 — plain blame on the copy in `b.js`**
>
> ```bash
> who -L 2,2 b.js
> # create b.js, copying a line
> who -C -L 2,2 b.js
> # create b.js, copying a line
> ```
>
> *Shows:* a single `-C` looks at files changed in the same commit as the line.
> `a.js` was not changed in the commit that created `b.js`, so nothing is found.
>
> **Task 2 — the second `-C`**
>
> ```bash
> who -C -C -L 2,2 b.js
> # add a.js
> ```
>
> *Shows:* the second `-C` also searches the commit that created `b.js`, which
> is this commit, and finds the line in `a.js`. The answer is `add a.js`, the
> commit that first wrote the line, not `create b.js`.
>
> **Task 3 — a copy into a file that already existed**
>
> ```bash
> who -L 2,2 c.js
> # append to c.js
> who -C -C -L 2,2 c.js
> # append to c.js
> who -C -C -C -L 2,2 c.js
> # add a.js
> ```
>
> *Shows:* `c.js` was created long before the copy, and `a.js` was not changed
> in the copying commit, so only the third `-C`, which searches any commit,
> finds it.
>
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Debugging with Git

One continuous run in `src/taskflow/`. Steps 2–4 each build a scenario that
succeeds at exactly one `-C` level. Step 7 uses `bisect run` on the same
history.

> **Note:** As in Demos 07–09 and 26–27, every committing step begins with a
> pinned author and committer date, each with an explicit `+0000` offset, so
> every hash quoted here is identical on your machine. The walkthrough
> identity is `demoit`. The last step unsets the dates again.

### Step 1 — Three commits: the bug, and a whitespace edit on top

```bash
mkdir -p ~/git-mastery-labs/28-debugging-with-git/src
cd ~/git-mastery-labs/28-debugging-with-git/src
mkdir taskflow && cd taskflow
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
export GIT_AUTHOR_DATE="2024-06-04T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:00:00+0000"
printf 'function add(a, b) { return a + b; }\nmodule.exports = { add };\n' > calc.js
git add -A
git commit -q -m "add calc with working addition"
export GIT_AUTHOR_DATE="2024-06-04T09:02:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:02:00+0000"
printf 'function add(a, b) { return a - b; }\nmodule.exports = { add };\n' > calc.js
git commit -q -am "refactor: simplify add function"
export GIT_AUTHOR_DATE="2024-06-04T09:03:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:03:00+0000"
printf 'function  add(a, b) { return a - b; }\nmodule.exports = { add };\n' > calc.js
git commit -q -am "whitespace only: extra space"
git blame -s -L 1,1 calc.js
git blame -s -w -L 1,1 calc.js
```

Expected: the second commit turns `+` into `-` (the bug) and the third only adds
a space. Plain blame names the whitespace commit; `-w` names the refactor.

```bash
# cd3cb24 1) function  add(a, b) { return a - b; }
# 79ee892 1) function  add(a, b) { return a - b; }
```

The first line is `whitespace only: extra space` (`cd3cb24`), the second is
`refactor: simplify add function` (`79ee892`), the commit that wrote the bug.

### Step 2 — Scenario A: a line moved out of a file changed in the same commit

```bash
export GIT_AUTHOR_DATE="2024-06-04T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:05:00+0000"
mkdir -p lib
printf 'function formatDateForDisplay(dateObject) { return dateObject.toISOString().split("T")[0]; }\nmodule.exports = { formatDateForDisplay };\n' > lib/date-utils.js
git add -A
git commit -q -m "add date-utils.js with formatDateForDisplay"
export GIT_AUTHOR_DATE="2024-06-04T09:10:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:10:00+0000"
printf 'module.exports = {};\n' > lib/date-utils.js
printf 'function formatDateForDisplay(dateObject) { return dateObject.toISOString().split("T")[0]; }\n' >> calc.js
git commit -q -am "move formatDateForDisplay from date-utils.js into calc.js"
git blame -s -L 3,3 calc.js | cut -c1-60
git blame -s -C -L 3,3 calc.js | cut -c1-60
```

Expected: `date-utils.js` is emptied and the same line is appended to `calc.js` in
one commit. Plain blame names that move commit; one `-C` finds the source file.

```bash
# a6f9f96 3) function formatDateForDisplay(dateObject) { retur
# 4fe8f05 lib/date-utils.js 3) function formatDateForDisplay(d
```

`a6f9f96` is the move commit; `4fe8f05` is `add date-utils.js with
formatDateForDisplay`. A single `-C` found the file because `date-utils.js`
was changed in this very commit, and it printed the source file name beside
the hash. It reports `4fe8f05`, the commit that first wrote the line, not the
move.

### Step 3 — Scenario B: a new file that copies from an untouched one

```bash
export GIT_AUTHOR_DATE="2024-06-04T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:15:00+0000"
printf 'function capitalizeFirstLetter(inputString) { return inputString.charAt(0).toUpperCase() + inputString.slice(1); }\nmodule.exports = { capitalizeFirstLetter };\n' > lib/string-utils.js
git add -A
git commit -q -m "add string-utils.js with capitalizeFirstLetter"
export GIT_AUTHOR_DATE="2024-06-04T09:16:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:16:00+0000"
printf '// noop 1\n' >> lib/string-utils.js
git commit -q -am "unrelated change 1"
export GIT_AUTHOR_DATE="2024-06-04T09:22:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:22:00+0000"
printf '// noop 2\n' >> lib/string-utils.js
git commit -q -am "unrelated change 2"
export GIT_AUTHOR_DATE="2024-06-04T09:30:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:30:00+0000"
mkdir -p lib2
printf 'function toUpperSnake(inputString) { return inputString.toUpperCase(); }\nfunction capitalizeFirstLetter(inputString) { return inputString.charAt(0).toUpperCase() + inputString.slice(1); }\n' > lib2/text-utils.js
git add -A
git commit -q -m "create text-utils.js, borrowing capitalizeFirstLetter"
git blame -s -L 2,2 lib2/text-utils.js | cut -c1-60
git blame -s -C -L 2,2 lib2/text-utils.js | cut -c1-60
git blame -s -C -C -L 2,2 lib2/text-utils.js | cut -c1-60
```

Expected: `string-utils.js` sits untouched for two commits, then `text-utils.js` is
created with one of its lines. A single `-C` should not find it, because the
source was not changed in this commit; the second should, because this commit
created the file.

```bash
# 93e01ed 2) function capitalizeFirstLetter(inputString) { ret
# 93e01ed 2) function capitalizeFirstLetter(inputString) { ret
# 974d264 lib/string-utils.js 2) function capitalizeFirstLette
```

The first two lines are the same: `93e01ed` is `create text-utils.js,
borrowing capitalizeFirstLetter`. The third names `974d264`, `add
string-utils.js with capitalizeFirstLetter`, and the file it came from.

### Step 4 — Scenario C: a copy appended to a file that already existed

```bash
export GIT_AUTHOR_DATE="2024-06-04T09:35:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:35:00+0000"
printf 'function capitalizeFirstLetter(inputString) { return inputString.charAt(0).toUpperCase() + inputString.slice(1); }\n' >> calc.js
git commit -q -am "also add string helper to calc.js"
git blame -s -L 4,4 calc.js | cut -c1-60
git blame -s -C -L 4,4 calc.js | cut -c1-60
git blame -s -C -C -L 4,4 calc.js | cut -c1-60
git blame -s -C -C -C -L 4,4 calc.js | cut -c1-60
```

Expected: `calc.js` already existed, and `string-utils.js` was not changed in this
commit. One and two `-C` should find nothing; only the third, which searches any
commit, should.

```bash
# 4a81ec0 4) function capitalizeFirstLetter(inputString) { ret
# 4a81ec0 4) function capitalizeFirstLetter(inputString) { ret
# 4a81ec0 4) function capitalizeFirstLetter(inputString) { ret
# 974d264 lib/string-utils.js 4) function capitalizeFirstLette
```

The first three name `4a81ec0`, `also add string helper to calc.js`; the
fourth names `974d264` again.

> **Checkpoint:** The three `-C` levels are done. Steps 5–7 do not depend on
> anything you would lose by stopping here, except the repository itself.

### Step 5 — A copy too short to be found

```bash
export GIT_AUTHOR_DATE="2024-06-04T09:40:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:40:00+0000"
printf 'const ok = true;\n' >> lib/string-utils.js
git commit -q -am "add a short flag line to string-utils.js"
export GIT_AUTHOR_DATE="2024-06-04T09:45:00+0000"
export GIT_COMMITTER_DATE="2024-06-04T09:45:00+0000"
printf 'const ok = true;\n' >> calc.js
git commit -q -am "add the same short flag line to calc.js"
git blame -s -C -C -C --score-debug -L 4,4 calc.js | cut -c1-60
git blame -s -C -C -C --score-debug -L 5,5 calc.js
```

Expected: line 4 is Scenario C's copy again, and line 5 is the same pattern with
a 16-character line, far under the threshold of 40 letters and digits.

```bash
# 974d264 93 01 lib/string-utils.js 4) function capitalizeFirs
# 697d480 12 01 5) const ok = true;
```

The first number after the hash is the score: 93 for the long line, which is
over 40, and 12 for `const ok = true;`, under it. At
12 the line is attributed to `697d480`, the commit that added it to
`calc.js`. "Not found" and "too short to score" print the same, so
`--score-debug` is how you tell them apart.

### Step 6 — `log -S` against `-G` on the same history

```bash
git log -S"return a - b" --format='%h %s'
git log -G"return a [+-] b" --format='%h %s'
```

Expected: `-S` counts occurrences of the string, so it names only the commit
where that count changed. `-G` matches any changed line against the regex.

```bash
# 79ee892 refactor: simplify add function
# cd3cb24 whitespace only: extra space
# 79ee892 refactor: simplify add function
# 40677a1 add calc with working addition
```

`-S` named the refactor only: the whitespace edit rewrote the line but left the
number of `return a - b` occurrences at one. `-G` named three: the commit that
added the first matching line, the refactor, and the whitespace edit, which
changed a line that matches. Demo 07 covers the options; this is the same
pair applied to a bug hunt. Blame and `-S` agree on the refactor here, and only
`-w` makes blame agree with them.

### Step 7 — `bisect run` on this history

The history now has a good commit, the bug, and later commits. Mark the first
commit good and `HEAD` bad, and let a script judge. The script lives outside
the repository so every checkout can see it.

```bash
mkdir -p ../bisect-tools
printf '#!/bin/sh\ngrep -q "a + b" calc.js\n' > ../bisect-tools/t.sh
git bisect start HEAD "$(git rev-list --max-parents=0 HEAD)" > /dev/null 2>&1
git bisect run sh "$PWD/../bisect-tools/t.sh" > /dev/null 2>&1
git log -1 --format=%s refs/bisect/bad
git bisect reset > /dev/null 2>&1
git status --short
```

Expected: the test passes while `calc.js` contains `a + b` and fails once it
does not. The first failing commit is the refactor.

```bash
# refactor: simplify add function
```

`git status --short` prints nothing: the checkouts left no change behind. This
is the application of Demo 16: `git bisect run` and the exit-status rules are
unchanged. What this demo adds is Break-Fix 1: the script has to be reachable
from every commit that gets checked out. Finish by unsetting the pinned dates:

```bash
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
```

> **Try it 3 — `bisect run` with a script that lives outside the history** ·
> about 6 minutes
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> git commit -q --allow-empty -m "Initial commit"
> printf 'return a + b\n' > calc.js && git add calc.js && git commit -q -m c1
> for i in 2 3 4 5; do echo "// $i" >> calc.js; git commit -q -am "c$i"; done
> printf 'return a - b\n' > calc.js && git commit -q -am "c6 bug"
> for i in 7 8; do echo "// $i" >> calc.js; git commit -q -am "c$i"; done
> printf 'grep -q "a + b" calc.js\n' > t.sh
> git add t.sh && git commit -q -m "c9 add t.sh"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s -3
> # c9 add t.sh
> # c8
> # c7
> ```
>
> **Task 1 — the script is not in the old commits**
>
> ```bash
> git cat-file -e HEAD:t.sh 2>/dev/null; echo "HEAD $?"
> # HEAD 0
> git cat-file -e HEAD~8:t.sh 2>/dev/null; echo "HEAD~8 $?"
> # HEAD~8 128
> ```
>
> *Shows:* `t.sh` is tracked at `HEAD` and absent eight commits back. Every
> checkout between those points that predates `c9` has no `t.sh` to run.
>
> **Task 2 — run it from outside the history**
>
> ```bash
> cp t.sh /tmp/t28.sh
> git bisect start HEAD HEAD~8 > /dev/null 2>&1
> git bisect run sh /tmp/t28.sh > /dev/null 2>&1
> git log -1 --format=%s refs/bisect/bad
> # c6 bug
> git bisect reset > /dev/null 2>&1
> ```
>
> *Shows:* with the script at a fixed path outside the repository, every
> checkout can run it, and bisect names the commit that wrote the bug.
>
> **Task 3 — leave nothing behind**
>
> ```bash
> git status --short
> git log -1 --format=%s
> # c9 add t.sh
> rm -f /tmp/t28.sh
> ```
>
> *Shows:* `bisect reset` returned to `main`, and the working tree is clean.
>
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 4 — Decision Guide: Which Tool for Which "Which Commit"

| Symptom or goal | Tool | Why this one |
|---|---|---|
| A test tells good from bad across a range of commits | `git bisect run <script>` | Fewest checkouts; only as reliable as the script and its starting boundary (Step 7, Break-Fix 1–2) |
| You have a suspicious line in the current file | `git blame -L <a>,<b> <file>` | Starts from the line, no test needed (Try it 1) |
| The blamed commit only changed whitespace | `git blame -w` | Ignores whitespace when comparing versions (Try it 1, Step 1) |
| The line was moved from a file changed in the same commit | `git blame -C` | Narrowest `-C` search (Step 2) |
| The line was copied when the file was created | `git blame -C -C` | Adds the commit that created the file (Step 3) |
| The line was copied from a commit unrelated to this file | `git blame -C -C -C` | Adds any commit in history (Step 4) |
| `-C -C -C` finds nothing for a line that looks copied | `git blame --score-debug` | A score below the threshold means "too short to match" (Step 5) |
| When did an exact string appear or disappear | `git log -S"<string>"` | Counts occurrences (Step 6) |
| Every commit that changed a line matching a pattern | `git log -G"<regex>"` | Matches changed lines, so it includes edits that kept the match (Step 6) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# BLAME
# ─────────────────────────────────────────────────────
git blame -s -L <a>,<b> <file>     # lines a to b, no author or date
git blame -s -w <file>             # ignore whitespace-only commits
git blame -s -C <file>             # + other files changed in that commit
git blame -s -C -C <file>          # + the commit that created the file
git blame -s -C -C -C <file>       # + any commit
git blame --score-debug -C -C -C <file>   # print the match score

# ─────────────────────────────────────────────────────
# PICKAXE AND REGEX SEARCH (Demo 07)
# ─────────────────────────────────────────────────────
git log -S"<string>" --oneline     # commits where the count changed
git log -G"<regex>" --oneline      # commits where a matching line changed
git log -S"<string>" --oneline -- <path>   # only that path

# ─────────────────────────────────────────────────────
# BISECT RUN (Demo 16)
# ─────────────────────────────────────────────────────
git bisect start <bad> <good>
git bisect run sh /absolute/path/outside/the/repo/test.sh
git log -1 --format=%s refs/bisect/bad    # the first bad commit
git bisect reset
```

---

## What You Learned

- ✅ Used `git blame` with `-L`, `-s` and `-w`, and saw `-w` skip a
  whitespace-only commit (Try it 1, Step 1)
- ✅ Isolated the three `-C` levels, each finding a copy at one level and not
  below it, and saw that `-C` reports the commit that first wrote the line in
  the source file (Try it 2, Steps 2–4)
- ✅ Read `--score-debug` to tell a copy that is too short to match from one
  that is not there (Step 5)
- ✅ Compared `-S` and `-G` on the same history (Step 6)
- ✅ Ran `bisect run` with a script outside the repository, and saw why a
  script tracked late in history gives a wrong answer (Try it 3, Step 7,
  Break-Fix 1)
- ✅ Saw that an untested "good" boundary can make bisect name the wrong
  commit (Break-Fix 2)

---

## Key Takeaways

1. **Plain `blame` names the last commit to touch the line, whatever the commit did.** A whitespace commit or a move is blamed even when it is not the change you want (Try it 1, Step 2).
2. **`blame -w` skips whitespace-only commits.** The line was blamed on the refactor once the extra space was ignored (Try it 1, Step 1).
3. **The three `-C` levels search wider each time:** files changed in the same commit, then also the commit that created the file, then any commit (Try it 2, Steps 2–4). The documentation and the replays agree.
4. **A successful `-C` reports where the line was first written, not the move.** Step 2's single `-C` named `add date-utils.js`, not the move commit.
5. **`-C` matches only enough text.** The default is 40 letters and digits; `--score-debug` showed 93 for a long line and 12 for a short one (Step 5).
6. **`-S` counts a string; `-G` matches changed lines.** On the same history `-S` named one commit and `-G` named three (Step 6).
7. **`bisect run` needs its script at every checkout.** A script tracked only at `HEAD` made bisect name the second commit of the range (Break-Fix 1); a script at a fixed path outside the repository named the right one (Try it 3).
8. **The good commit is an assumption, so test it.** Calling an untested commit good made bisect name the wrong one (Break-Fix 2).

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git blame -s -L <a>,<b> <file>` | Blame lines a to b without the author and date |
| `git blame -w <file>` | Ignore whitespace-only changes |
| `git blame -C <file>` | Also look in files changed in the same commit |
| `git blame -C -C <file>` | Also the commit that created the file |
| `git blame -C -C -C <file>` | Also any commit in history |
| `git blame --score-debug -C -C -C <file>` | Print the match score |
| `git log -S"<string>" --oneline` | Commits where the number of occurrences changed |
| `git log -G"<regex>" --oneline` | Commits where a line matching the regex changed |
| `git log -S"<string>" -- <path>` | The same, restricted to a path |
| `git log -1 --format=%s refs/bisect/bad` | Subject of the first bad commit after a bisect |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `blame` names a commit that only changed whitespace | The last commit to touch the line was cosmetic | `git blame -w` |
| `blame -C` names the commit that did the move, not the original | The source was not changed in this commit, or the file is new | Add a second `-C`; for a copy into an old file, a third (Steps 3–4) |
| `-C -C -C` still names the copying commit | No tracked source holds the line, or the line is shorter than the threshold | `--score-debug`: a score under 40 means too short; raise the match by blaming a longer block |
| `git log -S"<string>"` prints nothing for a string you can see | A path filter (`-- <path>`) excludes the file that holds it, or the case differs | Drop the path, check the case (Break-Fix 3) |
| `bisect run` names a commit that has nothing to do with the bug | The script was missing or failing for a reason other than the bug at some checkouts, or the good boundary was never tested | Put the script outside the repository; run it by hand at the good commit and at `HEAD` first (Break-Fix 1–2) |
| `bisect run` stops with `bogus exit code` | The script exited with 127 (a command or file not found), which bisect rejects as bogus | Run the script by hand; fix the command or path it cannot find (Break-Fix 1) |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/28-debugging-with-git/src/break-fix
cd ~/git-mastery-labs/28-debugging-with-git/src/break-fix
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
export GIT_AUTHOR_DATE="2024-07-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-07-01T09:00:00+0000"
echo 'return a + b' > calc.js
git add -A
git commit -q -m "c1 add"
for i in 2 3 4 5; do
  export GIT_AUTHOR_DATE="2024-07-01T09:0$i:00+0000"
  export GIT_COMMITTER_DATE="2024-07-01T09:0$i:00+0000"
  echo "// $i" >> calc.js
  git commit -q -am "c$i unrelated"
done
export GIT_AUTHOR_DATE="2024-07-01T09:06:00+0000"
export GIT_COMMITTER_DATE="2024-07-01T09:06:00+0000"
echo 'return a - b' > calc.js
git commit -q -am "c6 refactor"
for i in 7 8; do
  export GIT_AUTHOR_DATE="2024-07-01T09:0$i:00+0000"
  export GIT_COMMITTER_DATE="2024-07-01T09:0$i:00+0000"
  echo "// $i" >> calc.js
  git commit -q -am "c$i unrelated"
done
export GIT_AUTHOR_DATE="2024-07-01T09:09:00+0000"
export GIT_COMMITTER_DATE="2024-07-01T09:09:00+0000"
printf '#!/bin/sh\ngrep -q "a + b" calc.js\n' > t.sh
git add t.sh
git commit -q -m "c9 add t.sh"
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
cp t.sh /tmp/outside-t.sh
```

The bug is in `c6 refactor`: from there `calc.js` no longer contains `a + b`.
Run each scenario in order, diagnose it, and state the fix. No looking
anything up.

```bash
# Scenario 1 — the script is tracked in the repository, but only at HEAD
git bisect start HEAD HEAD~8 > /dev/null 2>&1
git bisect run sh ./t.sh > /dev/null 2>&1
git log -1 --format=%s refs/bisect/bad
git bisect reset > /dev/null 2>&1
# Is that the commit that wrote the bug? What is the first commit that
# bisect tested that has no t.sh, and what does sh do about it?

# Scenario 2 — a good boundary that was never tested
git bisect start HEAD HEAD~2 > /dev/null 2>&1
git bisect run sh /tmp/outside-t.sh > /dev/null 2>&1
git log -1 --format=%s refs/bisect/bad
git bisect reset > /dev/null 2>&1
# The script is outside the repository this time, and it is correct. Why is
# the answer still wrong, and how would you have caught it before running?

# Scenario 3 — a teammate says API_URL is in the repo, and -S finds nothing
export GIT_AUTHOR_DATE="2024-07-01T10:00:00+0000"
export GIT_COMMITTER_DATE="2024-07-01T10:00:00+0000"
mkdir config
printf 'API_URL=https://example.test\n' > config/app.env
git add -A
git commit -q -m "add config/app.env with API_URL"
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
git log -S"API_URL" --oneline -- calc.js | wc -l | tr -d ' '
# Is "it has been there since the start" a reason for zero results?
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — a script tracked only at `HEAD`**

```bash
git bisect start HEAD HEAD~8 > /dev/null 2>&1
git bisect run sh ./t.sh > /dev/null 2>&1
git log -1 --format=%s refs/bisect/bad
# c2 unrelated
git bisect reset > /dev/null 2>&1
git cat-file -e HEAD~8:t.sh 2>/dev/null; echo $?
# 128
```

No: `c2 unrelated` is the second commit of the range, nowhere near the bug. `t.sh`
was added in `c9`, so every older checkout has no `./t.sh`. Here `sh` could not
open it and exited with a failure status; `bisect run` reads any status from 1 to
127 (except 125) as "bad". Every checkout that lacked the file therefore
looked like a bug, and bisect converged on the oldest ones. Run through
`bash ./t.sh` instead, the missing file is exit 127 and bisect stops with
`error: bogus exit code 127 for 'good' revision` rather than naming anything
(replayed on 2.56.1). Which of the two you get depends on the `sh` on the
machine; neither is an answer.

Fix: run the script from a path outside the repository
(`git bisect run sh /tmp/outside-t.sh`), or keep it untracked in the working
tree, as Demo 16 does. Do not rely on it being committed in the range.

```bash
git bisect start HEAD HEAD~8 > /dev/null 2>&1
git bisect run sh /tmp/outside-t.sh > /dev/null 2>&1
git log -1 --format=%s refs/bisect/bad
# c6 refactor
git bisect reset > /dev/null 2>&1
```

---

**Error 2 — a good boundary that was never tested**

```bash
git bisect start HEAD HEAD~2 > /dev/null 2>&1
git bisect run sh /tmp/outside-t.sh > /dev/null 2>&1
git log -1 --format=%s refs/bisect/bad
# c8 unrelated
git bisect reset > /dev/null 2>&1
git log -1 --format=%s HEAD~2
# c7 unrelated
git checkout -q HEAD~2; sh /tmp/outside-t.sh; echo $?; git checkout -q main
# 1
```

`HEAD~2` is `c7`, and `c7` is already bad: the bug came in at `c6`. Bisect
does not test the commit you call good, so it took `c7` as clean and found
that `c8` fails. The answer is the first bad commit *after your boundary*,
not the first bad commit.

Fix: run the script by hand at the commit you call good, and at `HEAD`, before
`bisect run`. A good boundary has to pass and a bad one has to fail; if the
good one fails, move it back.

---

**Error 3 — `-S` finding nothing with a path filter**

```bash
git log -S"API_URL" --oneline -- calc.js | wc -l | tr -d ' '
# 0
git log -S"API_URL" --format=%s
# add config/app.env with API_URL
git log -S"API_URL" --format=%s -- config
# add config/app.env with API_URL
```

The string is in `config/app.env`, not in `calc.js`, so the `-- calc.js`
filter excluded the commit. A string present from a project's first commit is
still found by `-S`, so "since the start" is not a reason for zero results. A
path filter that excludes the file, or a case that differs (`api_url`),
is much more likely; both of those were replayed and return nothing.

Fix: drop the path, or point it at the right file.

</details>

---

## Interview Prep

**Q1. `git bisect run` finished and named a commit that has nothing to do with the bug. What do you check first?**
Whether the script ran correctly at every checkout and whether the good boundary really passes. A script tracked only at `HEAD` is missing from the older checkouts, and a missing file reads as "bad" (Break-Fix 1). An untested good commit can shift the answer by one (Break-Fix 2). Run the script by hand at both ends first.

**Q2. `blame` names a whitespace commit. How do you find the real change?**
`git blame -w`: it ignores whitespace when comparing a commit with its parent, so the line is blamed on the commit before the cosmetic one (Try it 1, Step 1). If the line was moved, add `-C`.

**Q3. What is the difference between `blame -C`, `-C -C` and `-C -C -C`?**
Search scope: one `-C` looks at other files changed in the same commit, two also at the commit that created the file, three at any commit (Try it 2, Steps 2–4). Use the narrowest that finds it; the wider levels cost more time.

**Q4. When `-C` finds a moved line, why is the commit it names older than the move?**
Once it has a source file it keeps following the line through that file's history, so it reports where the line was first written, not the commit that moved it (Step 2).

**Q5. `-C -C -C` names the copying commit anyway. Is `-C` broken?**
Check `--score-debug`. A score under the threshold (40 letters and digits by default) means the line was too short to be matched, which prints the same as "not found" (Step 5).

**Q6. When do you use `-S` and when `-G`?**
`-S` for when an exact string appeared or disappeared: it counts occurrences. `-G` for any commit that changed a line matching a regex, including edits that kept the match, such as a whitespace edit (Step 6).

---

## What's Next

**Next: Demo 29 — GitHub Actions CI Pipeline.**

Section 7 continues with continuous integration: workflow triggers, a test job that
can block a merge, and `semantic-release` run from GitHub Actions.

---

## References

| Topic | Resource |
|---|---|
| git-blame (`-C`, `-M`, `-w`, `-L`, `-s`, `--score-debug`; read 2026-12-22) | https://git-scm.com/docs/git-blame |
| git-bisect (`bisect run`, exit status) | https://git-scm.com/docs/git-bisect |
| git-log (`-S`, `-G`) | https://git-scm.com/docs/git-log |

---

## Appendix — Anki Cards

**28-debugging-with-git-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::28-debugging-with-git
#separator:Comma
#columns:Front,Back,Tags
"git blame names a whitespace-only commit. What fixes it?","git blame -w: it ignores whitespace when comparing a commit with its parent, so the line is blamed on the commit before it. (Try it 1)","demo28 blame whitespace"
"What does a single git blame -C search?","Other files changed in the same commit as the blamed line, for lines moved or copied from them. (Step 2)","demo28 blame c-levels"
"What does the second -C add?","The commit that created the file being blamed. (Step 3)","demo28 blame c-levels"
"What does the third -C add?","Any commit in history. It is the level that finds a copy appended to an old file from an unrelated commit. (Step 4)","demo28 blame c-levels"
"When -C finds a moved line, which commit does blame name?","The commit that first wrote the line in the source file, not the move. Blame keeps following the line through the source's history. (Step 2)","demo28 blame c-source"
"-C -C -C finds nothing for a line that looks copied. What do you check?","git blame --score-debug: the first number is the score, the letters and digits matched, and it must exceed the threshold (40 by default). A short line scores too low. (Step 5)","demo28 blame score"
"Difference between git log -S and -G?","-S counts occurrences of a string and names commits where the count changed. -G names commits where a changed line matches the regex, even if the match stayed. (Step 6)","demo28 log pickaxe"
"Why can bisect run name a commit that is not the bug when the script is tracked late?","Older checkouts do not have the script, so the run fails there and reads as bad. Run the script from a path outside the repository. (Break-Fix 1)","demo28 bisect script"
"Why can an untested good commit give a wrong bisect answer?","Bisect does not test it, so a commit that is already bad is taken as clean and the answer is the first bad commit after it. Run the script at both ends first. (Break-Fix 2)","demo28 bisect boundary"
"git log -S with a string X and a path filter prints nothing, but X is in the repo. Why?","The path filter excludes the file that holds it, or the case differs. A string present since the first commit is still found. (Break-Fix 3)","demo28 log pickaxe path"
```

---

## Appendix — Quiz

**28-debugging-with-git-quiz.md:**

````markdown
# Quiz — Demo 28: Debugging with Git

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 29.

---

**Q1.** `git bisect run` names a commit that has nothing to do with the bug. The test script is tracked only at `HEAD`. What is the cause?

- A) The range had too many commits
- B) Older checkouts have no script, so the run fails there and reads as bad
- C) `bisect` cannot use a shell script
- D) `git bisect reset` was run first

<details>
<summary>Answer</summary>

**B** — Break-Fix 1. Run the script from a path outside the repository.

</details>

---

**Q2.** What does `git blame -w` change?

- A) Ignores whitespace when comparing a commit with its parent, so a whitespace-only commit is skipped
- B) Nothing; it only changes the output colour
- C) Limits the output to one line
- D) Searches other files

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 2.

</details>

---

**Q3.** What does a single `git blame -C` search?

- A) Any commit in history
- B) Only the file being blamed
- C) Other files changed in the same commit as the line
- D) Only the commit that created the file

<details>
<summary>Answer</summary>

**C** — Step 2. The second `-C` adds the commit that created the file; the third adds any commit.

</details>

---

**Q4.** `-C` finds a moved line. Which commit does blame name?

- A) The commit that did the move
- B) The commit that first wrote the line in the source file
- C) The newest commit in the repository
- D) A random commit in the file's history

<details>
<summary>Answer</summary>

**B** — Step 2: it named `add date-utils.js`, not the move commit.

</details>

---

**Q5.** A function is copied into `calc.js`, which already existed, from a file that was not changed in that commit. Which level of `-C` first finds the source?

- A) One
- B) Two
- C) None; `-C` cannot find copies
- D) Three

<details>
<summary>Answer</summary>

**D** — Step 4 and Try it 2, Task 3: one and two named the copying commit.

</details>

---

**Q6.** `-C -C -C` shows nothing for a short line that looks copied. What do you check first?

- A) Whether `.gitignore` lists the file
- B) Whether `core.autocrlf` is set
- C) Whether the repository is shallow
- D) The score from `--score-debug`: it must exceed the threshold, 40 by default

<details>
<summary>Answer</summary>

**D** — Step 5: 12 for `const ok = true;`, 93 for the long line.

</details>

---

**Q7.** Which statement about `-S` and `-G` is correct?

- A) `-S` takes a regex and `-G` does not
- B) `-S` names commits where the number of occurrences changed; `-G` names commits where a changed line matches
- C) They always return the same commits
- D) `-G` only searches binary files

<details>
<summary>Answer</summary>

**B** — Step 6: one commit for `-S`, three for `-G`.

</details>

---

**Q8.** Why did `-G` name the whitespace-only commit and `-S` not?

- A) `-G` ignores whitespace
- B) `-S` only searches the first commit
- C) `-G` is a bug
- D) The edit changed a line that matches, but left the number of occurrences unchanged

<details>
<summary>Answer</summary>

**D** — Step 6.

</details>

---

**Q9.** `git log -S"API_URL" -- calc.js` prints nothing, but the string is in `config/app.env`. What is the best explanation?

- A) The path filter excludes the file that holds the string
- B) `-S` cannot find a string that has been there since the start
- C) `-S` needs `-G` as well
- D) The repository is too small

<details>
<summary>Answer</summary>

**A** — Break-Fix 3. Dropping the path finds it.

</details>

---

**Q10.** You run `git bisect start HEAD HEAD~2` and then `bisect run`. `HEAD~2` was never tested and is already bad. What does bisect name?

- A) The commit that wrote the bug
- B) `HEAD~2` itself
- C) The first bad commit after `HEAD~2`
- D) Nothing; it refuses to run

<details>
<summary>Answer</summary>

**C** — Break-Fix 2. Test the good boundary by hand first.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 10/10 | Import the Anki cards and move to Demo 29 |
| 8–9 | Review the wrong answers, then proceed |
| 6–7 | Re-read the relevant sections, retry those questions |
| Below 6 | Re-read this demo and redo the walkthrough before proceeding |
````