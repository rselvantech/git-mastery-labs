# Demo 25b — Husky, lint-staged & commitlint

## Overview

Demo 25a ended on a gap: hooks in `.git/hooks/` are not copied by `clone`, and
`core.hooksPath` can point Git at a tracked directory, but every contributor has
to set it. Husky is a small npm package that does exactly that: it keeps your
hook scripts in a tracked `.husky/` directory and sets `core.hooksPath` for you
whenever the project's `prepare` script runs. `lint-staged` and commitlint are
separate tools that people call from those hooks: one runs checks on the staged
files, the other checks the commit message.

**This demo is a tool demo (Type B with documentation-based parts).** What was
run and what was not:

- **Husky was run.** The npm registry could not be reached from the review
  container (`getaddrinfo ENOTFOUND registry.npmjs.org`), so Husky was installed
  from a checkout of its repository (version 9.1.7, commit `3f0023d` of
  2026-03-20) with `npm install --save-dev file:<folder>` instead of
  `npm install --save-dev husky`. Every Husky Try it below was replayed that way;
  the package from the registry was not downloaded or compared with the checkout.
- **`lint-staged` and commitlint were not run.** Their dependencies cannot be
  installed without the registry. Their parts are **Documentation-based**, from
  their own repositories (lint-staged 17.7.1, commit `ef74d6e` of 2026-12-20;
  `@commitlint/cli` 21.3.0, commit `bc516a1` of 2026-12-21) and their manuals,
  read 2026-12-21. What they print is quoted from those manuals and not
  reproduced here.
- Git's own behaviour (which hooks `--no-verify` skips) was replayed with plain
  `git` in Try it 4.

**What this demo covers:**

- What `husky init` changes, and where `core.hooksPath` really points (Try it 1)
- How a hook runs through Husky, what `HUSKY=0` and `-n` do (Try it 2)
- Why the `prepare` script is what makes a fresh clone work (Try it 3)
- Which hooks `--no-verify` skips and which it does not (Try it 4)
- `lint-staged` and commitlint: what they are for and how they are wired
  (Part 1, documentation-based)

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. Try it 1 to 3 need Node.js, npm and
registry access. The walkthrough in Part 3 is the continuous lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 25a complete | Hooks, `--no-verify`, why `clone` copies no hooks, `core.hooksPath` | You can say what `git config core.hooksPath .githooks` does |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Node.js and npm | Husky 9.1.7 needs Node 18 or later (its `package.json`); the lint-staged checkout asks for 22.22.1 or later, and commitlint's manual asks for 22.18 or later | `node --version` |
| Registry access | Try it 1 to 3 and the walkthrough run `npm install` | `npm view husky version` prints a version |

> Everything here runs in throwaway repositories. The Try it units do not touch
> your global Git configuration: `core.hooksPath` is set in the throwaway
> repository only.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| What Husky is | A package that writes hook stubs and sets `core.hooksPath`; the hook scripts are ordinary tracked files in `.husky/` (Try it 1) |
| Where the path points | At `.husky/_`, a generated and self-ignored directory, not at `.husky/` (Try it 1) |
| No executable bit needed | A `.husky/pre-commit` file runs without `chmod +x`, because the stub runs it with `sh` (Try it 2) |
| The `prepare` script | Runs after a plain `npm install`; it is what sets `core.hooksPath` in a fresh clone (Try it 3) |
| `HUSKY=0` | Skips the setup and also skips running hooks (Try it 2 and 3) |
| `--no-verify` | Skips `pre-commit`, `commit-msg`, and `pre-merge-commit`, not `prepare-commit-msg` (Try it 4) |
| `lint-staged` | Runs your commands on the staged files and adds their changes to the commit (documentation-based) |
| commitlint | Checks a commit message from the `commit-msg` hook (documentation-based) |

---

## Directory Structure

```
25b-husky-lint-staged-commitlint/
├── README.md                                       # this file
├── 25b-husky-lint-staged-commitlint-anki.csv       # Anki flashcard deck
├── 25b-husky-lint-staged-commitlint-quiz.md        # standalone quiz
└── src/
    ├── try-it/                                     # created by the Try it units
    ├── taskflow/                                   # the walkthrough's repository
    ├── remote.git/                                 # a bare repository standing in for a server
    ├── teammate/                                   # a clone, to show the prepare script
    ├── break-fix/                                  # created by the Break-Fix Scenario
    └── bf-teammate/                                # a clone made in the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/remote.git/
src/teammate/
src/break-fix/
src/break-fix-remote.git/
src/bf-teammate/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 25a.*

1. A `pre-commit` hook file is not executable. What does Git do?
2. Does `git push -n` skip a `pre-push` hook?
3. A teammate clones your repository, which has hooks in a tracked folder. Are
   the hooks active for them?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** It does not run the hook and prints a hint that it was ignored because it
is not set as executable. The commit goes ahead.

**2.** No. `-n` on `git push` is `--dry-run`; the hook still runs.
`git push --no-verify` skips it.

**3.** Not until `core.hooksPath` points at that folder: `clone` copies the files
but not the setting.

</details>

---

## Part 1 — What Each Tool Is (Documentation-based, and Husky from source)

*Sources: Husky's `index.js`, `bin.js`, the `husky` script and its `docs/` (checkout
of 9.1.7, commit `3f0023d`, 2026-03-20); lint-staged's `README.md` (17.7.1,
commit `ef74d6e`, 2026-12-20); commitlint's `docs/guides/local-setup.md` and
`@commitlint/config-conventional/src/index.ts` (cli 21.3.0, commit `bc516a1`,
2026-12-21); the `githooks` manual page (git-scm.com/docs/githooks.html, read
2026-12-21). You can open all of them. Husky's behaviour below was replayed
(Try it 1 to 3); the rest is what those pages say.*

### Husky

Husky's `index.js` (the part that `husky` runs) does four things:

1. Stops with `HUSKY=0 skip install` if the environment variable `HUSKY` is `0`.
2. Stops if there is no `.git` in the current folder.
3. Runs `git config core.hooksPath .husky/_`.
4. Writes into `.husky/_/` a `.gitignore` containing `*`, a script named `h`, and
   one small stub for each of 14 hook names, each of which runs `h`.

The script `h` looks for `.husky/<hook-name>`, stops quietly if it is not a file,
exits 0 at once when `HUSKY` is `0`, puts `node_modules/.bin` first on the
`PATH`, and runs the file with `sh -e`. If the file fails it prints
`husky - <hook> script failed (code <n>)`.

`husky init` (`bin.js`) sets `scripts.prepare` to `husky` in `package.json`,
runs the steps above, creates `.husky/`, and writes `.husky/pre-commit` containing
`npm test` (or the package manager it was started with, followed by `test`).

### lint-staged (documentation-based)

Its README says: it runs the commands you configure on the staged files; the file
names are appended to the command; "Lint-staged will automatically add any
modifications to the commit as long as there are no errors"; by default it creates
a `git stash` backup first; and `--fail-on-changes` makes it fail instead of
adding changes. It is not a hook: its README tells you to run it from
`.husky/pre-commit` as `npx lint-staged`.

```json
{
  "lint-staged": {
    "*.js": "eslint --fix",
    "*.{css,md,json}": "prettier --write"
  }
}
```

### commitlint (documentation-based)

Its local-setup guide says: "commitlint runs on the `commit-msg` hook, not on
git's `pre-commit` hook." The Husky wiring it gives for Husky 9 is:

```
npx husky init
echo "npx --no -- commitlint --edit \$1" > .husky/commit-msg
```

`--edit` takes the name of the message file, which is the argument Git gives a
`commit-msg` hook (Demo 25a, Try it 2). Why `pre-commit` cannot work follows from
Git: the `githooks` page says `pre-commit` "is invoked before obtaining the
proposed commit log message", so there is no message to check yet.

The type list of `@commitlint/config-conventional` is, in its source:
`build, chore, ci, docs, feat, fix, perf, refactor, revert, style, test`. The
guide shows this failure (the first line is as printed in the guide, which was
written with lint-staged output above it):

```
git commit -m "foo: this will fail"
⧗   --- input ---
foo: this will fail
✖   type must be one of [build, chore, ci, docs, feat, fix, perf, refactor, revert, style, test] [type-enum]

✖   found 1 problems, 0 warnings
husky - commit-msg script failed (code 1)
```

and says that since v8.0.0 commitlint prints nothing when there are no problems;
`--verbose` prints a positive result.

**Not checked in this demo:** what lint-staged and commitlint print when you run
them, their configuration files, Windows, and package managers other than npm.

---

## Part 2 — Command Introductions

### Command introduction — `npx husky init`

```
NAME
  husky init — wire a project to Husky

SYNTAX
  npm install --save-dev husky
  npx husky init

OPTIONS
  none for `init`; the bare `husky` command (what `prepare` runs) takes an
  optional directory name, default `.husky`

WHY
  So the hook scripts live in a tracked folder and Git is pointed at them.

PRECONDITION
  # Run it in the folder that holds `package.json` and `.git`: Husky stops when
  #   there is no `.git` there (Part 1).
  # `HUSKY=0` in the environment makes it do nothing (Try it 3, Task 4).

SCENARIOS
  Setting up shared hooks for a Node project.

WHAT IT DOES
  Sets `scripts.prepare` to `husky`, sets `core.hooksPath` to `.husky/_`, writes
  the stubs, and creates `.husky/pre-commit`.
```

> **Try it 1 — what `husky init` changes** · about 8 minutes
>
> Needs Node.js, npm and registry access.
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
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> printf '{\n  "name": "try-it",\n  "private": true,\n  "scripts": {\n    "test": "echo tests ok"\n  }\n}\n' > package.json
> echo node_modules > .gitignore
> git add -A && git commit -q -m "base"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git config --get core.hooksPath; echo "exit $?"
> # exit 1
> ```
>
> **Task 1 — install and initialise**
>
> ```bash
> npm install --save-dev husky > /dev/null 2>&1; echo "exit $?"
> # exit 0
> npx husky init; echo "exit $?"
> # exit 0
> ```
>
> **Task 2 — what changed**
>
> ```bash
> git config --get core.hooksPath
> # .husky/_
> node -p "require('./package.json').scripts.prepare"
> # husky
> cat .husky/pre-commit
> # npm test
> ```
>
> *Shows:* the path is `.husky/_`, not `.husky/`; `prepare` is `husky`; and the
> sample hook runs the project's `test` script.
>
> **Task 3 — the generated folder**
>
> ```bash
> ls -A .husky/_ | wc -l
> # 17
> cat .husky/_/.gitignore; echo
> # *
> git status --short --untracked-files=all
> #  M package.json
> # ?? .husky/pre-commit
> # ?? package-lock.json
> ```
>
> *Shows:* `.husky/_` holds 17 entries (14 stubs, `h`, `husky.sh` and a
> `.gitignore`), and its `*` ignores the whole folder, including that file. Git
> sees only `.husky/pre-commit`: the stubs are generated, never committed.
>
> **Task 4 — the first commit runs the hook**
>
> ```bash
> git add -A && git commit -q -m "Keep calm and commit" 2>&1 | grep -x "tests ok"
> # tests ok
> ```
>
> *Shows:* `npm test` ran as a `pre-commit` hook (its output line is `tests ok`).
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — writing a hook, and `HUSKY=0`

```
NAME
  .husky/<hook-name> — a shell script that Husky's stub runs

SYNTAX
  .husky/<hook-name>             any of the 14 names Husky writes stubs for
  HUSKY=0 git commit ...         skip every Husky hook for one command

OPTIONS
  HUSKY=0   no hooks run (`h` exits 0 before the script)

WHY
  To keep hook logic in tracked files, with no `chmod +x` and no copying.

PRECONDITION
  # The hook name must be one of the 14 stubs (Part 1).
  # The script runs with `sh -e`: a failing command stops it with that status.

SCENARIOS
  Running a test, a linter or `lint-staged` before a commit.

WHAT IT DOES
  Git runs `.husky/_/<hook>`, which runs `.husky/<hook>`.
```

> **Try it 2 — a hook through Husky** · about 8 minutes
>
> Needs Node.js, npm and registry access.
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> printf '{\n  "name": "try-it",\n  "private": true,\n  "scripts": {\n    "test": "echo tests ok"\n  }\n}\n' > package.json
> echo node_modules > .gitignore
> git add -A && git commit -q -m "base"
> npm install --save-dev husky > /dev/null 2>&1 && npx husky init
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git config --get core.hooksPath
> # .husky/_
> git log --oneline | wc -l
> # 1
> ```
>
> **Task 1 — two hooks, no `chmod`**
>
> ```bash
> printf 'echo "pre-commit ran"\n' > .husky/pre-commit
> printf 'echo "commit-msg got: $1"\n' > .husky/commit-msg
> ls -l .husky/pre-commit | cut -c4
> # -
> echo a > a.txt && git add -A
> git commit -q -m "add a" 2>&1
> # pre-commit ran
> # commit-msg got: .git/COMMIT_EDITMSG
> ```
>
> *Shows:* neither script is executable (`-` in the owner's execute slot) and both
> ran, because the stub runs them with `sh`. The `commit-msg` script got the
> message file's name as `$1`, as in Demo 25a.
>
> **Task 2 — a failing hook**
>
> ```bash
> printf 'echo "checking..."\nexit 1\n' > .husky/pre-commit
> echo b > b.txt && git add -A
> git commit -q -m "add b" 2>&1; echo "exit $?"
> # checking...
> # husky - pre-commit script failed (code 1)
> # exit 1
> git log --oneline | wc -l
> # 2
> ```
>
> *Shows:* Husky adds its own line with the hook's name and exit status, and the
> commit is aborted.
>
> **Task 3 — `HUSKY=0` and `-n`**
>
> ```bash
> HUSKY=0 git commit -q -m "add b with HUSKY=0"; echo "exit $?"
> # exit 0
> echo c > c.txt && git add -A
> git commit -q -m "add c" -n; echo "exit $?"
> # exit 0
> git log --oneline | wc -l
> # 4
> ```
>
> *Shows:* with `HUSKY=0` the failing hook did not run at all (not only the setup
> is skipped, as Part 1 said), and `git commit -n` (`--no-verify`) skipped it too.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — the `prepare` script and a fresh clone

```
NAME
  prepare — an npm script that runs after a plain `npm install`

SYNTAX
  "scripts": { "prepare": "husky" }
  npm install

OPTIONS
  npm install --ignore-scripts   do not run lifecycle scripts, `prepare` included
  HUSKY=0 npm install            run `prepare`; Husky then stops (Part 1)

WHY
  `clone` copies `.husky/pre-commit` but not the setting that points Git at it.
  `prepare` sets it on every contributor's machine.

PRECONDITION
  # `husky` must be installed when `prepare` runs: it is a dev dependency, so a
  #   production-only install may fail (Husky's how-to suggests `husky || true`).

SCENARIOS
  A teammate clones the repository and runs `npm install`.

WHAT IT DOES
  Runs `husky`, which runs `git config core.hooksPath .husky/_`.
```

> **Try it 3 — why a clone needs `npm install`** · about 10 minutes
>
> Needs Node.js, npm and registry access.
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q --bare -b main remote.git
> git init -q -b main work && cd work
> git config user.name tryit && git config user.email tryit@lab.local
> printf '{\n  "name": "try-it",\n  "private": true,\n  "scripts": {\n    "test": "echo tests ok"\n  }\n}\n' > package.json
> echo node_modules > .gitignore
> npm install --save-dev husky > /dev/null 2>&1 && npx husky init
> git add -A && git commit -q -m "Add husky" > /dev/null 2>&1
> git remote add origin ../remote.git && git push -q origin main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git ls-remote --heads origin | wc -l
> # 1
> ```
>
> **Task 1 — a clone gets the hook file, not the wiring**
>
> ```bash
> cd .. && git clone -q remote.git copy && cd copy
> git config user.name tryit && git config user.email tryit@lab.local
> git config --get core.hooksPath; echo "exit $?"
> # exit 1
> ls .husky
> # pre-commit
> echo x > x.txt && git add -A && git commit -q -m "x" 2>&1; echo "exit $?"
> # exit 0
> ```
>
> *Shows:* `.husky/pre-commit` came with the clone (it is a tracked file), but
> nothing runs it: the commit printed nothing.
>
> **Task 2 — without the scripts, still not wired**
>
> ```bash
> npm install --ignore-scripts > /dev/null 2>&1
> git config --get core.hooksPath; echo "exit $?"
> # exit 1
> ```
>
> *Shows:* the dependencies are installed and `core.hooksPath` is still unset:
> `prepare` did not run.
>
> **Task 3 — a plain `npm install`**
>
> ```bash
> npm install > /dev/null 2>&1
> git config --get core.hooksPath
> # .husky/_
> echo y > y.txt && git add -A && git commit -q -m "y" 2>&1 | grep -x "tests ok"
> # tests ok
> ```
>
> *Shows:* `prepare` ran and the hook is active in the clone.
>
> **Task 4 — `HUSKY=0` at install time**
>
> ```bash
> git config --unset core.hooksPath
> HUSKY=0 npm install > /dev/null 2>&1
> git config --get core.hooksPath; echo "exit $?"
> # exit 1
> ```
>
> *Shows:* `prepare` ran and Husky did nothing (`HUSKY=0 skip install`).
> That is why a CI job sets it. A shell that exports `HUSKY=0` also skips hooks at
> commit time (Try it 2, Task 3).
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — `--no-verify` and `prepare-commit-msg`

```
NAME
  git commit --no-verify — skip the hooks that can be bypassed

SYNTAX
  git commit --no-verify
  git merge --no-verify

OPTIONS
  --no-verify   skip `pre-commit` and `commit-msg` (commit); `pre-merge-commit`
                and `commit-msg` (merge); `pre-push` on a push

WHY
  Husky does not change what the flag covers; knowing the limit matters when a
  repository has other hooks.

PRECONDITION
  # `prepare-commit-msg` is not suppressed (githooks page; Try it 4).
  # On `git push`, `-n` is `--dry-run`, not this flag (Demo 25a, Try it 4).

SCENARIOS
  Saving a work-in-progress commit.

WHAT IT DOES
  Git does not run the bypassable hooks for that command. The hooks stay installed.
```

> **Try it 4 — what `--no-verify` leaves running** · about 6 minutes
>
> Plain Git; no npm needed.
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
> echo "base" > app.js && git add -A && git commit -q -m "base"
> for h in pre-commit prepare-commit-msg commit-msg; do
>   printf '#!/bin/sh\necho "%s ran"\n' "$h" > .git/hooks/$h
>   chmod +x .git/hooks/$h
> done
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 1
> ```
>
> **Task 1 — a normal commit**
>
> ```bash
> echo "v2" > app.js && git add -A
> git commit -q -m "feat: v2" 2>&1
> # pre-commit ran
> # prepare-commit-msg ran
> # commit-msg ran
> ```
>
> *Shows:* all three hooks run, in this order.
>
> **Task 2 — with `--no-verify`**
>
> ```bash
> echo "v3" > app.js && git add -A
> git commit -q -m "feat: v3" --no-verify 2>&1
> # prepare-commit-msg ran
> ```
>
> *Shows:* `pre-commit` and `commit-msg` were skipped and `prepare-commit-msg`
> still ran. If that hook exits non-zero, the commit aborts even with the flag.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Husky in `taskflow`

One continuous run in `src/`, as `demoit`. It sets Husky up, writes two hooks,
shares them through a remote, and shows what a teammate has to do. It needs
Node.js, npm and registry access. Each step's block holds commands only; the
**Expected:** line says what to look for.

### Step 1 — Make the repository and the "server"

```bash
cd ~/git-mastery-labs/25b-husky-lint-staged-commitlint/src
git init -q --bare -b main remote.git
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
printf '{\n  "name": "taskflow",\n  "private": true,\n  "scripts": {\n    "test": "echo tests ok"\n  }\n}\n' > package.json
echo node_modules > .gitignore
git add -A && git commit -q -m "base commit"
git remote add origin ../remote.git
```

### Step 2 — Install and initialise Husky

```bash
npm install --save-dev husky > /dev/null 2>&1; echo "exit $?"
npx husky init
git config --get core.hooksPath
```

**Expected:** `exit 0`, then `.husky/_`.

### Step 3 — Two hooks

```bash
printf 'echo "pre-commit ran"\n' > .husky/pre-commit
printf 'echo "commit-msg got: $1"\n' > .husky/commit-msg
git add -A
git commit -q -m "Add husky and two hooks" 2>&1
git ls-files .husky
```

**Expected:** `pre-commit ran` and `commit-msg got: .git/COMMIT_EDITMSG`, then the
tracked files `.husky/commit-msg` and `.husky/pre-commit`. The generated
`.husky/_` is not listed.

### Step 4 — Share it

```bash
git push -q origin main
git ls-remote --heads origin | wc -l
```

**Expected:** `1`.

### Step 5 — A teammate clones

```bash
cd ..
git clone -q remote.git teammate
cd teammate
git config user.name "teammate"
git config user.email "teammate@lab.local"
git config --get core.hooksPath; echo "exit $?"
echo "x" > x.txt && git add -A && git commit -q -m "first change" 2>&1; echo "exit $?"
```

**Expected:** `exit 1` (no `core.hooksPath`), then `exit 0` with no hook output: the
hook files are there and nothing runs them.

### Step 6 — The teammate runs `npm install`

```bash
npm install > /dev/null 2>&1
git config --get core.hooksPath
echo "y" > y.txt && git add -A && git commit -q -m "second change" 2>&1
```

**Expected:** `.husky/_`, then `pre-commit ran` and `commit-msg got:
.git/COMMIT_EDITMSG`.

### Step 7 — Skip the hooks, two ways

```bash
echo "z" > z.txt && git add -A
HUSKY=0 git commit -q -m "third change"; echo "exit $?"
echo "w" > w.txt && git add -A
git commit -q -m "fourth change" --no-verify; echo "exit $?"
git log --oneline | wc -l
```

**Expected:** `exit 0` twice with no hook output, then `6` commits.

---

## Part 4 — Decision Guide

| You want to | Use | Why |
|---|---|---|
| Hooks only on your machine | Raw `.git/hooks/` (Demo 25a) | Nothing to install; not shared |
| Shared hooks, no Node project | A tracked folder and `git config core.hooksPath` (Demo 25a, Try it 6) | Plain Git; each person sets it once |
| Shared hooks in an npm project | Husky and the `prepare` script | The setting is applied on `npm install` (Try it 3) |
| Checks on staged files only | `lint-staged`, called from `.husky/pre-commit` | Documentation-based (Part 1) |
| A commit-message convention | commitlint, called from `.husky/commit-msg` | Documentation-based (Part 1) |
| Skip hooks once | `git commit --no-verify` or `-n` | Not `prepare-commit-msg` (Try it 4) |
| Skip every Husky hook for a command, or in CI | `HUSKY=0` | Setup and hooks (Try it 2 and 3) |

**Mind the old hooks:** after Husky sets `core.hooksPath`, hooks in `.git/hooks`
are no longer used (Demo 25a, Try it 6, Task 3; Break-Fix 2).

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# IS HUSKY WIRED?
# ─────────────────────────────────────────────────────
git config --get core.hooksPath      # .husky/_ when wired; nothing, exit 1, when not
ls -A .husky/_ | head -3             # generated stubs (not tracked)
git ls-files .husky                  # your hook scripts (tracked)
node -p "require('./package.json').scripts.prepare"   # husky

# ─────────────────────────────────────────────────────
# RUN AND SKIP
# ─────────────────────────────────────────────────────
npm run prepare                      # set core.hooksPath now
HUSKY=0 git commit -m "..."          # no Husky hook runs
git commit --no-verify               # pre-commit and commit-msg skipped; prepare-commit-msg still runs
HUSKY=2 git commit -m "..."          # Husky's `h` script runs `set -x` (read in its source, not replayed)
```

---

## What You Learned

- ✅ Ran Husky and saw that `core.hooksPath` is `.husky/_`, a generated folder
  that ignores itself
- ✅ Ran hook scripts that have no executable bit
- ✅ Saw why a fresh clone needs `npm install`, and what `--ignore-scripts` and
  `HUSKY=0` do to it
- ✅ Saw that `--no-verify` leaves `prepare-commit-msg` running
- ✅ Read how `lint-staged` and commitlint are wired (documentation-based; not run)

---

## Key Takeaways

1. **Husky is two things: tracked hook scripts and a `core.hooksPath` setting.** It adds no Git feature (Try it 1).

2. **The path is `.husky/_`.** Your scripts are in `.husky/`; the generated stubs in `.husky/_` ignore themselves (Try it 1).

3. **`prepare` is what wires a clone.** `clone` copies the files, not the setting; `npm install` runs `prepare` (Try it 3).

4. **`HUSKY=0` skips the setup and the hooks.** It is a blunt switch, for CI or one command (Try it 2 and 3).

5. **`--no-verify` does not skip `prepare-commit-msg`.** It does skip `pre-commit`, `commit-msg` and `pre-merge-commit` (Try it 4; githooks page).

6. **Husky replaces the hooks directory.** Old hooks in `.git/hooks` stop running (Break-Fix 2).

7. **`lint-staged` and commitlint are called from hooks.** Their behaviour here is from their manuals, not from a run.

---

## Quick Commands Reference

| Command | What it does |
|---|---|
| `npm install --save-dev husky` | Add Husky |
| `npx husky init` | Set `prepare`, wire Git, create `.husky/pre-commit` |
| `npm run prepare` | Wire Git now |
| `git config --get core.hooksPath` | Where Git looks for hooks |
| `HUSKY=0 git commit ...` | Skip Husky hooks for one command |
| `git commit --no-verify` / `-n` | Skip `pre-commit` and `commit-msg` |
| `echo "npx lint-staged" > .husky/pre-commit` | Run lint-staged (documented) |
| `echo "npx --no -- commitlint --edit \$1" > .husky/commit-msg` | Run commitlint (documented) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Hooks do nothing in a fresh clone | `prepare` has not run | `npm install` (not `--ignore-scripts`), or `npm run prepare` |
| `git config --get core.hooksPath` prints nothing after `npm install` | `HUSKY=0` was set, or there is no `.git` in the folder where `husky` ran | Unset `HUSKY`; run from the repository root |
| An old hook in `.git/hooks` stopped running | `core.hooksPath` now points at `.husky/_` | Move the logic into `.husky/<hook-name>` |
| `husky - <hook> script failed (code N)` | The script in `.husky/` exited with N | Fix the command; run the file with `sh -e` by hand |
| `npm install` fails in CI at `prepare` | `husky` is not installed (production install) or CI should not wire hooks | `HUSKY=0` for the job, or `"prepare": "husky || true"` (Husky's how-to) |
| commitlint never checks messages | It is called from `pre-commit` | Call it from `.husky/commit-msg` (its guide) |

---

## Break-Fix Scenario

Commands 1 to 3 were replayed with Husky; Scenario 4 is documentation-based. They
need Node.js, npm and registry access.

```bash
mkdir -p ~/git-mastery-labs/25b-husky-lint-staged-commitlint/src/break-fix
cd ~/git-mastery-labs/25b-husky-lint-staged-commitlint/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
printf '{\n  "name": "break-fix",\n  "private": true,\n  "scripts": {\n    "test": "echo tests ok"\n  }\n}\n' > package.json
echo node_modules > .gitignore
git add -A && git commit -q -m "base"
git init -q --bare -b main ../break-fix-remote.git
git remote add origin ../break-fix-remote.git
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — set up Husky in a project that already has a raw hook
printf '#!/bin/sh\necho "old raw hook ran"\n' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
npm install --save-dev husky > /dev/null 2>&1 && npx husky init
printf 'echo "new husky hook ran"\n' > .husky/pre-commit
echo a > a.txt && git add -A
git commit -q -m "add a" 2>&1

# Command 2 — a teammate's clone "has Husky" but the hook never runs
git push -q origin main
cd .. && git clone -q break-fix-remote.git bf-teammate && cd bf-teammate
git config user.name "teammate" && git config user.email "teammate@lab.local"
npm install --ignore-scripts > /dev/null 2>&1
echo b > b.txt && git add -A && git commit -q -m "add b" 2>&1; echo "exit $?"

# Command 3 — CI installs with HUSKY=0; later a developer's machine does too
git config --unset core.hooksPath 2>/dev/null
export HUSKY=0
npm install > /dev/null 2>&1
git config --get core.hooksPath; echo "exit $?"
unset HUSKY
```

```
# Scenario 4 (documentation-based) — commitlint is called from
# .husky/pre-commit, "just to be safe", as well as from .husky/commit-msg.
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Command 1 — the old hook did not run**

```
new husky hook ran
```

`husky init` set `core.hooksPath` to `.husky/_`, so Git no longer looks in
`.git/hooks` (Demo 25a, Try it 6, Task 3). The old script is still there and is
never run.

Fix: move what it did into `.husky/pre-commit`, and delete the old file.

---

**Command 2 — no hook in the clone**

```
exit 0
```

`--ignore-scripts` skipped `prepare`, so `core.hooksPath` was never set (Try it 3,
Task 2). `.husky/pre-commit` exists, and nothing runs it.

Fix: `npm install` without the flag, or `npm run prepare`.

---

**Command 3 — still not wired**

```
exit 1
```

With `HUSKY=0`, `prepare` ran and Husky stopped. `core.hooksPath` is unset
(`exit 1`). That is intended for CI. On a developer machine it leaves the clone
unprotected, and a shell that exports it also skips hooks at commit time.

Fix: unset `HUSKY` and run `npm install` (or `npm run prepare`).

---

**Scenario 4 (documentation-based)**

commitlint's guide says it runs on `commit-msg`, "not on git's `pre-commit` hook".
At `pre-commit` time there is no commit message yet (githooks page), so a
`pre-commit` call has nothing to check. Keep it only in `.husky/commit-msg`.

</details>

---

## Interview Prep

**Q1. What does Husky add to Git?**
Nothing new. It writes stubs into a generated `.husky/_` folder, points `core.hooksPath` there, and each stub runs your tracked `.husky/<hook>` script with `sh -e` (Part 1, Try it 1 and 2). The sharing comes from your scripts being tracked files, and from the `prepare` script applying the setting on each machine (Try it 3).

**Q2. A new teammate cloned the repository and their commits skip the hooks. Why?**
`clone` copies `.husky/pre-commit` but not `core.hooksPath`. Until `npm install` runs `prepare` (not with `--ignore-scripts`, and not with `HUSKY=0`), nothing is wired (Try it 3).

**Q3. What does `HUSKY=0` do?**
At install time Husky stops with `HUSKY=0 skip install`; at commit time the stub exits 0 before running your script. It is the switch for CI and for one-off bypasses of every Husky hook (Try it 2 and 3). `--no-verify` is Git's own flag and covers only some hooks (Try it 4).

**Q4. Does `--no-verify` skip every hook?**
No. It skips `pre-commit` and `commit-msg` on a commit, `pre-merge-commit` on a merge, and `pre-push` on a push. The githooks page says `prepare-commit-msg` "is not suppressed by the `--no-verify` option", and Try it 4 shows it still runs.

**Q5. Where does commitlint run, and why not at `pre-commit`?**
At `commit-msg`, with `--edit $1` reading the message file Git passes. Its guide says so; and Git runs `pre-commit` before there is a message (githooks page). This part was not run here.

**Q6. After adding Husky, an old script in `.git/hooks/pre-commit` never runs. Why?**
`core.hooksPath` replaced the directory Git looks in (Break-Fix 1).

---

## What's Next

**Section 6 ends with its milestone** (Cold Recall, Hands-On Practical,
Command Quiz and Pass Criteria across Demos 21a–25b).

**Next: Demo 26 — Branching Strategies**, the first demo of Section 7. It builds
a Git Flow, a GitHub Flow and a Trunk-Based repository and reads their commit
graphs; it uses no hooks.

---

## References

| Topic | Resource |
|---|---|
| Husky (source and docs) | https://github.com/typicode/husky |
| Husky documentation | https://typicode.github.io/husky/ |
| lint-staged | https://github.com/lint-staged/lint-staged |
| commitlint local setup | https://commitlint.js.org/guides/local-setup.html |
| commitlint repository (`config-conventional` source) | https://github.com/conventional-changelog/commitlint |
| githooks documentation | https://git-scm.com/docs/githooks |

---

## Appendix — Anki Cards

**25b-husky-lint-staged-commitlint-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::25b-husky-lint-staged-commitlint
#separator:Comma
#columns:Front,Back,Tags
"What does husky init set core.hooksPath to?","The generated folder .husky/_ , not .husky/. Replayed with Husky 9.1.7.","demo25b husky hooks-path"
"Why is .husky/_ never committed?","Husky writes a .gitignore containing * inside it, which ignores the whole folder. Your scripts in .husky/ are tracked.","demo25b husky generated-folder"
"Does a .husky/pre-commit file need chmod +x?","No. The stub in .husky/_ is executable and runs your file with sh -e. Replayed: a non-executable hook ran.","demo25b husky no-chmod"
"What does Husky print when a hook script fails?","husky - <hook> script failed (code N), and the commit is aborted.","demo25b husky failure-line"
"What makes Husky work in a fresh clone?","The prepare script (husky), which npm install runs and which sets core.hooksPath. clone copies .husky/pre-commit but not the setting.","demo25b husky prepare"
"What does npm install --ignore-scripts do to a Husky clone?","prepare does not run, so core.hooksPath stays unset and no hook runs. Replayed.","demo25b husky ignore-scripts"
"What does HUSKY=0 do?","At install, Husky stops (HUSKY=0 skip install); at commit time the stub exits 0 before your script. It skips setup and hooks.","demo25b husky husky-zero"
"What does --no-verify not skip?","prepare-commit-msg (githooks page). Replayed: it still ran with --no-verify. It does skip pre-commit and commit-msg.","demo25b no-verify prepare-commit-msg"
"Which hook runs commitlint, and why not pre-commit?","commit-msg, with commitlint --edit $1. Git runs pre-commit before there is a message. From commitlint's guide and the githooks page; not run here.","demo25b commitlint commit-msg"
"What is lint-staged's relation to hooks?","It is not a hook; you call it from .husky/pre-commit (npx lint-staged). It runs your commands on staged files and adds their changes to the commit (README, not run).","demo25b lint-staged"
"What happens to an old .git/hooks/pre-commit after husky init?","It no longer runs: core.hooksPath now points at .husky/_. Replayed.","demo25b husky old-hooks"
"Why does HUSKY=0 npm install leave a clone unprotected?","prepare runs and Husky stops, so core.hooksPath is not set. Fine for CI, not for a developer machine.","demo25b husky ci"
```

---

## Appendix — Quiz

**25b-husky-lint-staged-commitlint-quiz.md:**

````markdown
# Quiz — Demo 25b: Husky, lint-staged & commitlint

> One correct answer per question unless stated otherwise.
> Target: 80% or above before the Section 6 milestone.

---

**Q1.** What does `husky init` set `core.hooksPath` to?

- A) `.git/hooks`
- B) `.husky`
- C) `.husky/_`
- D) `node_modules/.bin`

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 2.

</details>

---

**Q2.** Why is `.husky/_` not committed?

- A) Git never tracks folders that start with `_`
- B) It contains a `.gitignore` with `*`
- C) It is listed in `.git/info/exclude`
- D) `npm` deletes it before every commit

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 3.

</details>

---

**Q3.** A `.husky/pre-commit` file has no executable bit. What happens at commit?

- A) It is ignored with a hint
- B) It runs, because the stub runs it with `sh`
- C) The commit is blocked
- D) Husky sets the bit on the first run

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 1.

</details>

---

**Q4.** What does `git commit -n` do with a failing Husky `pre-commit`?

- A) Runs it as a dry run
- B) Runs it and ignores the result
- C) Skips it
- D) Asks for confirmation

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 3 (`-n` is `--no-verify` on commit).

</details>

---

**Q5.** A teammate cloned and ran `npm install --ignore-scripts`. What is `core.hooksPath`?

- A) `.husky/_`
- B) `.husky`
- C) Empty and unset
- D) `.git/hooks`

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 2.

</details>

---

**Q6.** Which script in `package.json` applies Husky's setting after `npm install`?

- A) `postinstall`
- B) `husky`
- C) `test`
- D) `prepare`

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2; Try it 3, Task 3.

</details>

---

**Q7.** What does `HUSKY=0` do?

- A) Skips Husky's setup and Husky's hooks
- B) Only skips the setup
- C) Only skips hooks at commit time
- D) Deletes `.husky`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 3; Try it 3, Task 4.

</details>

---

**Q8.** Which hook does `--no-verify` not skip?

- A) `pre-commit`
- B) `commit-msg`
- C) `pre-merge-commit`
- D) `prepare-commit-msg`

<details>
<summary>Answer</summary>

**D** — Try it 4; githooks page.

</details>

---

**Q9.** Which Git hook is commitlint wired to?

- A) `commit-msg`
- B) `pre-commit`
- C) `pre-push`
- D) `post-commit`

<details>
<summary>Answer</summary>

**A** — Part 1 (documentation-based).

</details>

---

**Q10.** What appears after the failing hook script's own output?

- A) Nothing
- B) `husky - <hook> script failed (code N)`
- C) A stack trace
- D) `git: hook rejected the commit`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q11.** After `husky init`, an executable script in `.git/hooks/pre-commit` ...

- A) runs before the Husky hook
- B) runs after the Husky hook
- C) no longer runs
- D) is moved to `.husky`

<details>
<summary>Answer</summary>

**C** — Break-Fix 1.

</details>

---

**Q12.** Is lint-staged itself a Git hook?

- A) Yes, it installs `pre-commit`
- B) Yes, it replaces Husky
- C) No, it runs only on `git push`
- D) No, you call it from a hook such as `.husky/pre-commit`

<details>
<summary>Answer</summary>

**D** — Part 1 (documentation-based).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to the Section 6 milestone |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
````