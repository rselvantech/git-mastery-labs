# Demo 14 — Conflict Resolution: Real Scenarios

## Overview

Demo 13 covered the case where merging goes cleanly — fast-forward, or
a 3-way merge that combines non-overlapping changes automatically. This
demo covers what happens when it doesn't: two histories touched the
same thing in genuinely incompatible ways, and Git needs a human
decision.

The single most important thing this demo establishes: a conflict is
not a special, broken state. It's an ordinary, well-defined moment where
the index temporarily holds **three versions** of a file instead of one
— and every resolution technique in this demo, from raw markers to
VS Code's UI to `git mergetool`, is really just a different way of
telling Git which of those three versions (or what combination) should
become the final one.

> **On `git mergetool` and VS Code:** real mergetool backends (`vimdiff`,
> `meld`, `kdiff3`, ...) need a visual editor that this demo cannot assume
> you have, so Try it 6 runs `git mergetool` with a tiny tool you define
> yourself. The VS Code section is written from VS Code's own documentation
> and is not run here, the same way as the GUI demos (12a–12c).

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1, 2 and 4 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder and can be
repeated at any time.

> **Back to the object model:** during a conflict the index holds up to three entries for a conflicted path, numbered by stage (1 base, 2 ours, 3 theirs), instead of one. The index and its stage column are in Demo 04 (Part 2).

**What this demo covers:**

- What a conflict actually is: the index holding stage 1 (common
  ancestor), stage 2 (`HEAD`/"ours"), and stage 3 (the merged-in
  branch/"theirs") simultaneously
- Reading and resolving conflict markers by hand
- `git checkout --ours` / `--theirs` — resolving without markers at all
- `git mergetool` — what it does, run with a tool you define yourself
- VS Code's conflict resolution UI — Accept Current/Incoming/Both, and
  the full Merge Editor
- **Five real, distinct conflict patterns** — not variations of the same
  thing: content, delete/modify, rename/rename, add/add, and binary

> **Checkpoint note:** five genuinely distinct conflict patterns, each
> needing its own reproduction and resolution — longer than the standard
> budget. One checkpoint is marked below.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 13 complete | Merge types, `git merge-base` | You can explain what a 3-way merge compares |
| Demo 04 complete | The index, staging | You can explain what `git add` does to `.git/index` |
| Git version | 2.56.1 or newer (the version this series is written for) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 14 uses its own isolated repository — `src/taskflow-conflict/`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Stage 1/2/3 during a conflict | The index temporarily holds three versions of a conflicted path — base, ours, theirs — instead of the normal single (stage 0) entry |
| Conflict markers | `<<<<<<< HEAD` / `=======` / `>>>>>>> branch` delimit "ours" from "theirs" directly in the file |
| `git checkout --ours` / `--theirs` | Resolve a whole file to one side entirely, without touching markers — the only option for binary files |
| `git merge --abort` | Cleanly exit a conflicted merge, returning to the pre-merge state exactly |
| `git mergetool` | Launches a configured external diff/merge tool against the conflicted files, stages the file when the tool succeeds, and keeps a `.orig` backup (Try it 6 runs it with a tool you define) |
| VS Code Accept Current/Incoming/Both | CodeLens-style buttons above each conflict block, applying per-block, not per-line |
| The 5 real patterns | Content, delete/modify, rename/rename, add/add, and binary conflicts — each with a genuinely different stage/marker/resolution shape |

---

## Directory Structure

```
14-conflict-resolution/
├── README.md                              # this file
├── 14-conflict-resolution-anki.csv        # Anki flashcard deck
├── 14-conflict-resolution-quiz.md         # standalone quiz
└── src/
    ├── try-it/                            # Try-it labs (created on demand)
    ├── taskflow-conflict/                 # isolated repo for this demo
    └── break-fix/                         # created when you run the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-conflict/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 13.*

1. What question does every `git merge` answer first, before deciding
   whether to fast-forward?
2. `git merge --squash` was just run. What's true immediately
   afterward, and how many parents will the eventual commit have?
3. What is Git's current default merge strategy, and what did it replace?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Whether the target branch is already an ancestor of the branch
being merged in — the same ancestry test as `git merge-base
--is-ancestor` (Demo 10).

**2.** Changes are staged, but no commit has been made yet — `--squash`
always stops at staging by design. The eventual commit (after a manual
`git commit`) will have exactly one parent, structurally identical to
an ordinary commit, with no record a merge or separate branch was involved.

**3.** `ort`, the default since Git 2.34 (2021; it was added in 2.33) — replacing the
previously-default `recursive` strategy.

</details>

---

## Part 1 — What a Conflict Actually Is

```
┌─────────────────────────────────────────────────────────────────────────┐
│  THE INDEX DURING A CONFLICT — THREE STAGES, ONE PATH                   │
│                                                                         │
│  Normal state:    app.js  stage 0   (one version, ready to commit)      │
│                                                                         │
│  During conflict: app.js  stage 1   the common ancestor's version       │
│                    app.js  stage 2   HEAD's version ("ours")            │
│                    app.js  stage 3   the merged-in branch's version     │
│                                       ("theirs")                        │
│                                                                         │
│  Resolving means writing a single stage-0 entry back for that path —    │
│  by editing the file and `git add`ing it, or by `checkout --ours`/      │
│  `--theirs` to pick one side wholesale, or by a GUI tool doing the      │
│  same thing under the hood.                                             │
└─────────────────────────────────────────────────────────────────────────┘
```

Try it 1 makes a real content conflict and shows the stages:

> **Try it 1 — a content conflict: three stages in the index** · about 5 minutes
>
> `main` and `feature/a` both changed the same line of `app.js` (`hello`):
> `main` to `hi`, the branch to `hello there`. The setup commits use fixed
> dates, so the graph lists them in the same order for everyone. `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit. A terminal also prints branch and tag names in parentheses after
> some hashes in `git log` output, for example `(HEAD -> main)`; the output
> here shows them only where the command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/a
> sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Change greeting on feature/a"
> git switch -q main
> sed "s/hello/hi/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am "Change greeting on main"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Change greeting on main
> # | * <h2> Change greeting on feature/a
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — merge and let Git stop**
>
> ```bash
> git merge feature/a
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # Automatic merge failed; fix conflicts and then commit the result.
> git status
> # On branch main
> # You have unmerged paths.
> #   (fix conflicts and run "git commit")
> #   (use "git merge --abort" to abort the merge)
> #
> # Unmerged paths:
> #   (use "git add <file>..." to mark resolution)
> #     both modified:   app.js
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> ```
>
> *Shows:* Git merges what it can, then stops: `CONFLICT (content)`, no
> merge commit yet. `git status` lists `app.js` as `both modified` under
> "Unmerged paths" and offers `git merge --abort`.
>
> **Task 2 — look at the three stages**
>
> ```bash
> git ls-files -s
> # 100644 <h4> 1    app.js
> # 100644 <h5> 2    app.js
> # 100644 <h6> 3    app.js
> git log --merge --oneline
> # <h1> Change greeting on main
> # <h2> Change greeting on feature/a
> ```
>
> *Shows:* the index holds three entries for `app.js` instead of one: stage
> 1 is the common ancestor, stage 2 is `main` ("ours") and stage 3 is
> `feature/a` ("theirs"). Their hashes differ because the three versions
> differ. `git log --merge` lists only the commits that touch the conflicted
> file on either side.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 2 — Command Introductions

### Reading and resolving conflict markers

```
NAME
  Conflict markers — <<<<<<< / ======= / >>>>>>>

WHY
  The most direct resolution path: the file itself shows both
  candidate versions, and you edit it into the single correct result.

WHAT THEY MEAN
  <<<<<<< HEAD           everything below this, down to the next
                          marker, is YOUR side (stage 2)
  =======                the dividing line
  >>>>>>> <branch-name>  everything above this, up from =======,
                          is THEIR side (stage 3) — the branch name
                          shown here is exactly what you're merging in

RESOLUTION
  Edit the file to the correct final content (delete the markers
  themselves — they are not valid syntax in the underlying language),
  then git add <file> and git commit (no -m needed if you want Git's
  auto-generated merge message).
```

> **Try it 2 — conflict markers: resolve by hand** · about 5 minutes
>
> The merge from the previous unit has already run and stopped on the
> conflict in `app.js`. The setup commits use fixed dates, so the graph
> lists them in the same order for everyone. `<h1>`, `<h2>` stand for hashes
> (yours differ): the same label means the same commit. A terminal also prints
> branch and tag names in parentheses after some hashes in `git log` output,
> for example `(HEAD -> main)`; the output here shows them only where the
> command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/a
> sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Change greeting on feature/a"
> git switch -q main
> sed "s/hello/hi/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am "Change greeting on main"
> git merge feature/a > /dev/null
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> # UU app.js
> ```
>
> **Task 1 — read the markers**
>
> ```bash
> cat app.js
> # function greet() {
> # <<<<<<< HEAD
> #   console.log('hi');
> # =======
> #   console.log('hello there');
> # >>>>>>> feature/a
> # }
> ```
>
> *Shows:* everything between `<<<<<<< HEAD` and `=======` is `main`'s side
> (stage 2); everything between `=======` and `>>>>>>> feature/a` is the
> branch's side (stage 3). The markers are not valid code: they must go.
>
> **Task 2 — write the final content and finish**
>
> ```bash
> printf '%s\n' "function greet() {" "  console.log('hi there');" "}" > app.js
> git add app.js
> git ls-files -s
> # 100644 <h1> 0    app.js
> git commit -q --no-edit
> git log --oneline --graph
> # *   <h2> Merge branch 'feature/a'
> # |\
> # | * <h3> Change greeting on feature/a
> # * | <h4> Change greeting on main
> # |/
> # * <h5> Initial project structure
> ```
>
> *Shows:* the file now holds one hand-written result, and `git add`
> collapsed the three entries into a single stage-0 entry. `git commit
> --no-edit` accepts Git's prepared merge message, and the graph shows the
> merge commit joining the two lines.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git checkout --ours` / `--theirs`

```
NAME
  git checkout --ours / --theirs <file> — take one side entirely

SYNTAX
  git checkout --ours <file>     replace the file with HEAD's version
                                    (stage 2)
  git checkout --theirs <file>   replace the file with the merged-in
                                    branch's version (stage 3)

OPTIONS
  none beyond choosing --ours or --theirs — there is no partial or
  line-level form of this command

WHY
  Sometimes the correct resolution genuinely is "keep one side
  completely, discard the other" — no line-by-line merging needed. This
  is also the ONLY resolution mechanism available for binary files,
  where markers can't exist at all.

PRECONDITION
  # Requires: an unresolved conflict on the given path (stages 2 and 3
  #   must actually exist for it). Still requires a follow-up
  #   `git add <file>` — this command alone only updates the working
  #   directory, not the index.

SCENARIOS
  A binary asset conflict (an image, a compiled artifact) where markers
  are impossible and one side's version is simply the one to keep. A
  known-good branch was accidentally merged in the wrong direction, and
  the fastest fix is discarding the incoming side entirely rather than
  resolving line by line.

WHAT IT DOES
  Copies the specified stage's version (2 for --ours, 3 for --theirs)
  into the working directory, replacing the conflicted content
  entirely. Still requires git add afterward to mark it resolved.
```

> **Try it 3 — `git checkout --theirs` and `--ours`: take one side** · about 5 minutes
>
> The same stopped merge: `app.js` is conflicted, with `main` ("ours")
> saying `hi` and `feature/a` ("theirs") saying `hello there`. The setup
> commits use fixed dates, so the graph lists them in the same order for
> everyone. `<h1>`, `<h2>` stand for hashes (yours differ): the same label
> means the same commit. A terminal also prints branch and tag names in
> parentheses after some hashes in `git log` output, for example
> `(HEAD -> main)`; the output here shows them only where the command has
> `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/a
> sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Change greeting on feature/a"
> git switch -q main
> sed "s/hello/hi/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am "Change greeting on main"
> git merge feature/a > /dev/null
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> # UU app.js
> ```
>
> **Task 1 — take their side**
>
> ```bash
> git checkout --theirs app.js
> # Updated 1 path from the index
> cat app.js
> # function greet() {
> #   console.log('hello there');
> # }
> git status -s
> # UU app.js
> ```
>
> *Shows:* the working file now holds the branch's version with no markers,
> but `"UU"` says the path is still unmerged: the index still has its three
> stages. `checkout` changed the file, not the index.
>
> **Task 2 — change your mind, then mark it resolved**
>
> ```bash
> git checkout --ours app.js
> # Updated 1 path from the index
> cat app.js
> # function greet() {
> #   console.log('hi');
> # }
> git add app.js
> git status -s
> git commit -q --no-edit
> git log --oneline -n 1
> # <h1> Merge branch 'feature/a'
> ```
>
> *Shows:* you can switch sides as often as you like until `git add` runs.
> After `git add` the path is resolved, the status has no `U` left, and the
> commit finishes the merge. Here the result is `main`'s own `hi`, so there
> is nothing for the status to show as changed.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

A binary file shows why `--ours` and `--theirs` matter most: markers are structurally impossible there.

> **Try it 4 — a binary conflict: no markers, pick a side** · about 5 minutes
>
> A `logo.png` file holds binary data (a PNG signature, a zero byte and a
> text tail) that `main` and `feature/logo` each changed. Git decides a file
> is binary when it finds a zero byte near the start. The setup commits use
> fixed dates, so the graph lists them in the same order for everyone.
> `<h1>`, `<h2>` stand for hashes (yours differ): the same label means the
> same commit. A terminal also prints branch and tag names in parentheses
> after some hashes in `git log` output, for example `(HEAD -> main)`; the
> output here shows them only where the command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf '\211PNG\r\n\032\n\0\0\0\001ORIGINAL' > logo.png
> git add logo.png
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Add logo.png'
> git switch -q -c feature/logo
> printf '\211PNG\r\n\032\n\0\0\0\001FEATUREVER' > logo.png
> at 2024-01-10T10:01:00+0000 git commit -q -am "Update logo on feature branch"
> git switch -q main
> printf '\211PNG\r\n\032\n\0\0\0\001MAINVER' > logo.png
> at 2024-01-10T10:02:00+0000 git commit -q -am "Update logo on main"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Update logo on main
> # | * <h2> Update logo on feature branch
> # |/
> # * <h3> Add logo.png
> ```
>
> **Task 1 — merge and look at the file**
>
> ```bash
> git merge feature/logo
> # warning: Cannot merge binary files: logo.png (HEAD vs. feature/logo)
> # Auto-merging logo.png
> # CONFLICT (content): Merge conflict in logo.png
> # Automatic merge failed; fix conflicts and then commit the result.
> file logo.png
> # logo.png: data
> grep -c "<<<<<<<" logo.png
> # 0
> ```
>
> *Shows:* `warning: Cannot merge binary files` and the conflict. The file
> is still just `data`, and the marker count is `0`: Git never writes
> markers into binary content, because they would corrupt it.
>
> **Task 2 — stages, then take one side**
>
> ```bash
> git ls-files -s
> # 100644 <h4> 1    logo.png
> # 100644 <h5> 2    logo.png
> # 100644 <h6> 3    logo.png
> git checkout --ours logo.png
> # Updated 1 path from the index
> tail -c 7 logo.png; echo
> # MAINVER
> git add logo.png
> git commit -q --no-edit
> git status -s
> ```
>
> *Shows:* all three stages exist, as for a text conflict. `git checkout
> --ours` is the only way out (or `--theirs`): the file is `main`'s
> `MAINVER`, `git add` resolves it and the merge commit finishes.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git merge --abort`

```
NAME
  git merge --abort — cleanly exit a conflicted merge

SYNTAX
  git merge --abort

OPTIONS
  none — takes no arguments

WHY
  Sometimes a conflict is more involved than expected mid-resolution,
  and starting over — or resolving it differently — is the right call.

PRECONDITION
  # Only valid while a merge is genuinely in progress (MERGE_HEAD
  #   exists). Refuses with "fatal: There is no merge to abort" if run
  #   outside a conflicted merge.

SCENARIOS
  Mid-resolution, the conflict turns out to be more involved than
  expected and starting fresh (perhaps after rebasing the source
  branch first) is faster than untangling markers by hand. A merge was
  started against the wrong branch entirely.

WHAT IT DOES
  Restores the working directory, index, and HEAD to exactly the
  pre-merge state. Nothing about the attempted merge is recorded
  anywhere afterward.
```

> **Try it 5 — `git merge --abort`: back to before the merge** · about 4 minutes
>
> `main` and `feature/a` changed the same line, as in the first unit;
> nothing is merged yet. The setup commits use fixed dates, so the graph
> lists them in the same order for everyone. `<h1>`, `<h2>` stand for hashes
> (yours differ): the same label means the same commit. A terminal also prints
> branch and tag names in parentheses after some hashes in `git log` output,
> for example `(HEAD -> main)`; the output here shows them only where the
> command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/a
> sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Change greeting on feature/a"
> git switch -q main
> sed "s/hello/hi/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am "Change greeting on main"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Change greeting on main
> # | * <h2> Change greeting on feature/a
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — start the merge, then abort it**
>
> ```bash
> git merge feature/a
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # Automatic merge failed; fix conflicts and then commit the result.
> git merge --abort
> git status
> # On branch main
> # nothing to commit, working tree clean
> cat app.js
> # function greet() {
> #   console.log('hi');
> # }
> ```
>
> *Shows:* after the abort the status is clean and `app.js` is exactly
> `main`'s version again: the working file, the index and the merge state
> are all back to before the merge.
>
> **Task 2 — abort when there is nothing to abort**
>
> ```bash
> git merge --abort
> # fatal: There is no merge to abort (MERGE_HEAD missing).
> ```
>
> *Shows:* Git refuses with `fatal: There is no merge to abort (MERGE_HEAD
> missing).` `MERGE_HEAD` is the file Git keeps in `.git/` while a merge is
> in progress.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git mergetool`

```
NAME
  git mergetool — launch a configured external tool against
                   conflicted files

SYNTAX
  git mergetool                    launch the configured default tool
  git mergetool --tool=<name>      launch a specific tool for this run
  git mergetool --tool-help        list the tools Git can see on this machine
  git config merge.tool <name>     set a default persistently

OPTIONS
  --tool=<name>   overrides the configured default tool for this run
                   only, without changing the persistent config
  --tool-help     prints the supported tools and whether each is available
                   here; most real backends (kdiff3, meld, vimdiff,
                   opendiff, p4merge and many more) need a graphical
                   session or a terminal-based visual editor

WHY
  For conflicts too complex to resolve confidently by reading raw
  markers, a visual three-pane (or similar) diff tool can make the
  decision clearer.

PRECONDITION
  # Requires: at least one unresolved conflict, and a configured tool
  #   (git config merge.tool <name>) — otherwise Git prompts
  #   interactively to choose one

SCENARIOS
  A conflict spans many intermixed changes across a large file, where
  reading raw markers is genuinely hard to reason about and a visual
  three-pane view would make the correct resolution obvious faster
  than editing text directly.

WHAT IT DOES
  Presents each conflicted file's three versions (base/ours/theirs) in
  the configured tool's interface. On exit, if the tool reports success,
  Git treats the file as resolved (stages it automatically). Typically
  creates a `.orig` backup of the pre-resolution conflicted file unless
  configured otherwise (`mergetool.keepBackup`).
```

A visual tool cannot be assumed on every machine, so Try it 6 defines a tool
of its own — a command that copies the incoming version over the conflicted
file — and runs `git mergetool` with it. What Git does around the tool (run
it, check its exit status, stage the result, keep a backup) is the same for
a real one.

> **Try it 6 — `git mergetool` with a tool that runs anywhere** · about 6 minutes
>
> The stopped merge from the earlier units. `git mergetool` normally starts
> a visual tool such as `vimdiff` or `meld`. To run it on any machine, this
> unit defines a tool of its own: a one-line command that copies the
> incoming version over the conflicted file. `$REMOTE` is the "theirs"
> version, `$MERGED` the file to resolve. `mergetool.prompt false` skips the
> "press Enter to start the tool" question. The setup commits use fixed
> dates, so the graph lists them in the same order for everyone. `<h1>`,
> `<h2>` stand for hashes (yours differ): the same label means the same
> commit. A terminal also prints branch and tag names in parentheses after
> some hashes in `git log` output, for example `(HEAD -> main)`; the output
> here shows them only where the command has `--decorate`.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/a
> sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Change greeting on feature/a"
> git switch -q main
> sed "s/hello/hi/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am "Change greeting on main"
> git merge feature/a > /dev/null
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git status -sb
> # ## main
> # UU app.js
> ```
>
> **Task 1 — define the tool**
>
> ```bash
> git config --local merge.tool tryit
> git config --local mergetool.tryit.cmd 'cp "$REMOTE" "$MERGED"'
> git config --local mergetool.prompt false
> ```
>
> *Shows:* all three settings go into this repository's own config, so
> nothing global changes. `merge.tool` names the default tool and
> `mergetool.<name>.cmd` says what it runs.
>
> **Task 2 — run it**
>
> ```bash
> git mergetool
> # Merging:
> # app.js
> #
> # Normal merge conflict for 'app.js':
> #   {local}: modified file
> #   {remote}: modified file
> git status -s
> # M  app.js
> # ?? app.js.orig
> cat app.js
> # function greet() {
> #   console.log('hello there');
> # }
> ```
>
> *Shows:* Git ran the tool for the conflicted file. Because it exited with
> success, Git staged the result itself (`"M "` in the first column), and
> the file holds the incoming version. `git mergetool --tool-help` lists the
> tools your machine knows; most real ones need a graphical session.
>
> **Task 3 — the backup and the commit**
>
> ```bash
> ls
> # app.js
> # app.js.orig
> rm app.js.orig
> git commit -q --no-edit
> git log --oneline -n 1
> # <h1> Merge branch 'feature/a'
> ```
>
> *Shows:* Git saved the conflicted version as `app.js.orig` (an untracked
> file you delete yourself, or switch off with `mergetool.keepBackup false`)
> and `git commit --no-edit` finishes the merge.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### VS Code's conflict resolution UI

```
NAME
  Accept Current Change / Accept Incoming Change / Accept Both Changes /
  Compare Changes — CodeLens buttons shown above each conflict block

WHY
  Same use case as raw markers, with the decision made by clicking
  rather than editing text directly.

MENU PATH (from the VS Code documentation, code.visualstudio.com/docs/
  sourcecontrol/merge-conflicts; not run in this demo)
  Open a conflicted file — VS Code shows each conflict block with
  buttons directly above it:
    Accept Current Change    keep "Current" (your branch's version,
                              i.e. "ours")
    Accept Incoming Change   keep "Incoming" (the branch being merged
                              in, i.e. "theirs")
    Accept Both Changes      keep both, current change first
    Compare Changes          open a side-by-side diff for that block

  For more complex conflicts, VS Code can also open a full 3-way Merge
  Editor (right-click the file under Merge Changes and choose "Open in
  Merge Editor", or use the "Resolve in Merge Editor" button): Incoming
  on the left, Current on the right, and a "Result" pane at the bottom
  that shows the resolved file that will be saved.

WORTH KNOWING
  These buttons apply per CONFLICT BLOCK, not per line. For a block
  with several intermixed changes, "Accept Current" or "Accept
  Incoming" is all-or-nothing for that whole block; finer control
  requires editing the result by hand. "Accept Both Changes" keeps both
  sides one after the other, which does not guarantee valid code.
```

---

> **Checkpoint:** stage 1/2/3, raw markers, `checkout --ours/--theirs`,
> `merge --abort`, `mergetool`, and VS Code's UI are all covered. The 5
> real patterns in Part 3 apply all of this — independent enough to
> stop here and resume without losing anything.

---

## Part 3 — Walkthrough: Five Real Conflict Patterns in `taskflow-conflict`

### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/14-conflict-resolution/src
mkdir taskflow-conflict && cd taskflow-conflict
git init -b main
git config user.name demoit
git config user.email demoit@lab.local
```

### Step 2 — Pattern 1: genuine content conflict

```bash
cat > app.js << 'EOF'
function greet() {
  console.log('hello');
}
EOF
git add -A
git commit -m "Initial project structure"

git switch -c feature/a
sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
git add -A
git commit -m "Change greeting on feature/a"

git switch main
sed "s/hello/hi/" app.js > app.tmp && mv app.tmp app.js
git add -A
git commit -m "Change greeting on main"

git merge feature/a
# CONFLICT (content): Merge conflict in app.js

git ls-files -s
# stages 1, 2, and 3 all present — the full three-way case

cat app.js
# resolve by hand: write the one result you want, markers gone
```

```bash
printf '%s\n' "function greet() {" "  console.log('hi there');" "}" > app.js
git add -A
git commit --no-edit
```

### Step 3 — Pattern 2: delete/modify

```bash
echo "legacy code" > old.js
git add -A
git commit -m "Add old.js"

git switch -c feature/delete
git rm old.js
git commit -m "Remove old.js"

git switch main
echo "legacy code v2" > old.js
git add -A
git commit -m "Update old.js on main"

git merge feature/delete
# CONFLICT (modify/delete): old.js deleted in feature/delete and
# modified in HEAD. Version HEAD of old.js left in tree.

git ls-files -s
# Observation: only stages 1 and 2 exist for old.js — no stage 3, since
# "theirs" has no version of the file at all.

# Resolve: keep the modification (or `git rm old.js` to honor the deletion)
git add old.js
git commit --no-edit
```

### Step 4 — Pattern 3: rename/rename (divergent renames)

```bash
cat > utils.js << 'EOF'
function calculate(a, b) {
  return a + b;
}
EOF
git add -A
git commit -m "Add utils.js"

git switch -c feature/rename-a
git mv utils.js helpers.js
git commit -m "Rename to helpers.js"

git switch main
git mv utils.js math-utils.js
git commit -m "Rename to math-utils.js"

git merge feature/rename-a
# CONFLICT (rename/rename): utils.js renamed to math-utils.js in HEAD
# and to helpers.js in feature/rename-a.

git status -s
# UA helpers.js / AU math-utils.js / DD utils.js
# helpers.js and math-utils.js BOTH exist on disk — no markers, since
# this is a naming conflict, not a content conflict. utils.js (the
# original name, deleted by both sides) is also unresolved.

# Resolve: pick the name to keep, and drop the other two paths
git rm helpers.js
git rm utils.js
git add math-utils.js
git commit --no-edit
```

> **Rename detection is smarter than you might expect.** A plain
> rename-plus-unrelated-content-edit (one side renames, the other side
> only edits content) usually merges automatically with no conflict at
> all under the `ort` strategy — Try it 7 shows it. It's specifically *divergent* renames (both sides rename the
> *same* file *differently*) that conflict.

### Step 5 — Pattern 4: add/add (independently created files)

```bash
git switch -c feature/config
echo "featureA setting" > config.js
git add -A
git commit -m "Add config.js on feature branch"

git switch main
echo "main setting" > config.js
git add -A
git commit -m "Add config.js on main independently"

git merge feature/config
# CONFLICT (add/add): Merge conflict in config.js

git ls-files -s
# Observation: only stages 2 and 3 — no stage 1, since the file never
# existed in the common ancestor at all. Markers still appear in the
# file, same as a content conflict, since there IS real content on
# both sides to compare.

# Resolve by hand, same marker mechanics as Pattern 1:
```

```bash
printf '%s\n' "main setting" "featureA setting" > config.js
git add -A
git commit --no-edit
```

### Step 6 — Pattern 5: binary conflict

```bash
python3 -c "open('logo.png','wb').write(bytes([0x89,0x50,0x4E,0x47,0x0D,0x0A,0x1A,0x0A,0,0,0,1]) + b'ORIGINAL')"
git add -A
git commit -m "Add logo.png"

git switch -c feature/logo
python3 -c "open('logo.png','wb').write(bytes([0x89,0x50,0x4E,0x47,0x0D,0x0A,0x1A,0x0A,0,0,0,1]) + b'FEATUREVER')"
git add -A
git commit -m "Update logo on feature branch"

git switch main
python3 -c "open('logo.png','wb').write(bytes([0x89,0x50,0x4E,0x47,0x0D,0x0A,0x1A,0x0A,0,0,0,1]) + b'MAINVER')"
git add -A
git commit -m "Update logo on main"

git merge feature/logo
# warning: Cannot merge binary files: logo.png (HEAD vs. feature/logo)
# CONFLICT (content): Merge conflict in logo.png

file logo.png
# logo.png: data — no markers inserted, none are possible

# Resolve wholesale:
git checkout --ours logo.png
git add logo.png
git commit --no-edit
```

### Step 7 — Verify final state

```bash
git log --oneline --all --graph
git status
# nothing to commit, working tree clean
```

---

## Part 4 — Pattern Reference: The 5 Real Conflict Types

| Pattern | Stages present | Markers appear? | Typical resolution |
|---|---|---|---|
| Content | 1 (base), 2 (ours), 3 (theirs) | Yes, in the file | Edit to correct result, `git add` |
| Delete/modify | 1 (base), 2 or 3 (whichever side kept it) | No — one side has no content at all | `git add` (keep) or `git rm` (honor deletion) |
| Rename/rename | Three paths, one stage each: the old name at 1 (`DD`), our new name at 2 (`AU`), their new name at 3 (`UA`) | No — it's a naming decision, not content | `git rm` the unwanted name, `git add` the kept one |
| Add/add | 2 (ours), 3 (theirs) — no stage 1, no common ancestor version | Yes, same as content | Edit to correct result, `git add` |
| Binary | 1 (base), 2 (ours), 3 (theirs) | **Never** — would corrupt the file | `git checkout --ours`/`--theirs`, `git add` |

> **Try it 7 — the other patterns: what the index shows** · about 8 minutes
>
> One repository, four branches cut from the same base, and `main` with its
> own changes: `main` edited `old.js`, added its own `config.js` and renamed
> `utils.js` to `math-utils.js`. `feature/delete` deletes `old.js`,
> `feature/config` adds a different `config.js`, `feature/rename-a` renames
> `utils.js` to `helpers.js`, and `feature/edit` only edits `utils.js`. `git
> ls-files -u` is `git ls-files -s` restricted to the unmerged paths. Long
> output lines are wrapped. The setup commits use fixed dates, so the graph
> lists them in the same order for everyone. `<h1>`, `<h2>` stand for hashes
> (yours differ): the same label means the same commit. A terminal also prints
> branch and tag names in parentheses after some hashes in `git log` output,
> for example `(HEAD -> main)`; the output here shows them only where the
> command has `--decorate`. Long output lines are wrapped.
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
> at() { _d=$1; shift; GIT_AUTHOR_DATE=$_d GIT_COMMITTER_DATE=$_d "$@"; }
> printf 'legacy code\n' > old.js
> printf '%s\n' 'function calculate(a, b) {' '  return a + b;' '}' > utils.js
> git add -A
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Base'
> git switch -q -c feature/delete && git rm -q old.js
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Remove old.js'
> git switch -q -c feature/config main
> echo 'featureA setting' > config.js && git add config.js
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Add config.js on the branch'
> git switch -q -c feature/rename-a main
> git mv utils.js helpers.js
> at 2024-01-10T10:01:00+0000 git commit -q -m 'Rename to helpers.js'
> git switch -q -c feature/edit main
> sed 's/a + b/a * b/' utils.js > utils.tmp && mv utils.tmp utils.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Edit utils.js"
> git switch -q main
> echo 'legacy code v2' > old.js
> echo 'main setting' > config.js && git add -A
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Update old.js, add config.js'
> git mv utils.js math-utils.js
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Rename to math-utils.js'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git branch
> #   feature/config
> #   feature/delete
> #   feature/edit
> #   feature/rename-a
> # * main
> git log --oneline
> # <h1> Rename to math-utils.js
> # <h2> Update old.js, add config.js
> # <h3> Base
> ```
>
> **Task 1 — delete / modify**
>
> ```bash
> git merge feature/delete
> # CONFLICT (modify/delete): old.js deleted in feature/delete and modified in
> #   HEAD.  Version HEAD of old.js left in tree.
> # Automatic merge failed; fix conflicts and then commit the result.
> git status -s
> # UD old.js
> git ls-files -u
> # 100644 <h4> 1    old.js
> # 100644 <h5> 2    old.js
> git merge --abort
> ```
>
> *Shows:* the branch deleted `old.js` and `main` changed it. Stage 1 and
> stage 2 exist but no stage 3, because "theirs" has no version of the file,
> and `"UD"` means "deleted by them". `git merge --abort` returns to a clean
> `main` before the next pattern.
>
> **Task 2 — add / add**
>
> ```bash
> git merge feature/config
> # Auto-merging config.js
> # CONFLICT (add/add): Merge conflict in config.js
> # Automatic merge failed; fix conflicts and then commit the result.
> git ls-files -u
> # 100644 <h6> 2    config.js
> # 100644 <h7> 3    config.js
> cat config.js
> # <<<<<<< HEAD
> # main setting
> # =======
> # featureA setting
> # >>>>>>> feature/config
> git merge --abort
> ```
>
> *Shows:* a file that both sides created independently has stages 2 and 3
> but no stage 1: the common ancestor never had it. Markers appear, because
> there is real content on both sides.
>
> **Task 3 — rename / rename**
>
> ```bash
> git merge feature/rename-a
> # CONFLICT (rename/rename): utils.js renamed to math-utils.js in HEAD and to
> #   helpers.js in feature/rename-a.
> # Automatic merge failed; fix conflicts and then commit the result.
> git status -s
> # UA helpers.js
> # AU math-utils.js
> # DD utils.js
> git ls-files -u
> # 100644 <h8> 3    helpers.js
> # 100644 <h8> 2    math-utils.js
> # 100644 <h8> 1    utils.js
> ls
> # config.js
> # helpers.js
> # math-utils.js
> # old.js
> git merge --abort
> ```
>
> *Shows:* both sides renamed `utils.js`, to different names. Three paths
> are involved, each with one stage: `utils.js` at stage 1 (`"DD"`, deleted
> by both), `math-utils.js` at stage 2 (`"AU"`, added by us) and
> `helpers.js` at stage 3 (`"UA"`, added by them). The three stages hold the
> same content, so they show one hash. Both new names exist on disk, with no
> markers: the conflict is about the name.
>
> **Task 4 — a rename with an edit does not conflict**
>
> ```bash
> git merge feature/edit --no-edit
> # Merge made by the 'ort' strategy.
> #  math-utils.js | 2 +-
> #  1 file changed, 1 insertion(+), 1 deletion(-)
> cat math-utils.js
> # function calculate(a, b) {
> #   return a * b;
> # }
> ```
>
> *Shows:* one side renamed the file, the other only edited its content, so
> Git carries the edit into the renamed file without asking. Only divergent
> renames conflict.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# DURING A CONFLICT
# ─────────────────────────────────────────────────────
git status                     # lists every unresolved path, with a
                                #   human-readable reason per path
git ls-files -s                # raw stage numbers — 1/2/3 per conflicted path
git log --merge                # show the commits involved in the conflict

# ─────────────────────────────────────────────────────
# RESOLVE
# ─────────────────────────────────────────────────────
# (edit markers by hand, then:)
git add <file>                 # marks a path resolved — collapses to stage 0
git checkout --ours <file>     # take your side wholesale, no markers needed
git checkout --theirs <file>   # take their side wholesale
git mergetool                  # launch a configured external tool

# ─────────────────────────────────────────────────────
# ESCAPE HATCH
# ─────────────────────────────────────────────────────
git merge --abort              # cleanly exit, back to pre-merge state exactly

# ─────────────────────────────────────────────────────
# FINISH
# ─────────────────────────────────────────────────────
git commit                     # (no -m needed for the auto-generated
                                #   merge message, once all paths are stage 0)
```

---

## What You Learned

- ✅ Saw, via `git ls-files -s`, exactly what the index holds for a
  conflicted path — up to three stages instead of the normal single
  stage-0 entry
- ✅ Distinguished five genuinely different conflict patterns by their
  stage count and marker presence alone, rather than treating every
  conflict as the same generic "content conflict"
- ✅ Resolved conflicts three ways on the same kind of problem —
  hand-editing markers, `git checkout --ours`/`--theirs` wholesale, and
  `git mergetool` run with a tool you defined yourself
- ✅ Learned from VS Code's documentation that its Accept Current /
  Incoming buttons work per conflict block, not per line
- ✅ Practiced the escape hatch, `git merge --abort`, and saw it restore
  the exact pre-merge state

---

## Key Takeaways

1. **A conflict is the index holding three stages of one path simultaneously — stage 1 (base), stage 2 (ours), stage 3 (theirs) — not a special broken state.** Try it 1 shows it with `git ls-files -s` during a real conflict. Every resolution technique in this demo, from hand-editing markers to `checkout --ours` to a GUI's Accept buttons, is really just writing a single stage-0 entry back for that path.

2. **Not every conflict has all three stages, and this tells you what kind of conflict it is before you even look at the file.** Try it 7 shows it: a content conflict has all three stages with real markers; an add/add conflict has stages 2 and 3 (no common ancestor) with markers; a delete/modify conflict has stages 1 and 2 with no markers at all (one side has nothing to show); a binary conflict has all three stages but can *never* have markers, since inserting text into binary content would corrupt it.

3. **Rename detection is smarter than commonly assumed — a rename plus an unrelated content edit usually merges automatically with no conflict.** Try it 7 shows it: only when both sides rename the *same* file *differently* (a genuine naming disagreement) does a rename/rename conflict actually occur.

4. **Binary conflicts can only be resolved wholesale, never edited.** Try it 4: merging two binary versions prints `warning: Cannot merge binary files`, leaving the file as raw, unmarked data — `git checkout --ours`/`--theirs` is the only resolution path.

5. **`git mergetool` runs whatever tool you configure, and its backend availability depends on your environment — most listed tools require a graphical session.** `git mergetool --tool-help` shows what your machine can use. Try it 6 shows the mechanics with a tool you define yourself: Git runs it, and if it exits successfully Git stages the file and leaves a `.orig` backup behind.

6. **VS Code's Accept Current/Incoming/Both buttons apply per conflict block, not per line** (per VS Code's documentation). A block with several intermixed changes is all-or-nothing for those buttons; finer control requires editing the result by hand.

---

## Quick Commands Reference

| Command | What it does |
|---|---|
| `git status` | Lists every unresolved path, with a human-readable reason per path |
| `git ls-files -s` | Raw stage numbers — 1/2/3 per conflicted path |
| `git log --merge` | Shows the commits involved in the conflict |
| `git add <file>` | Marks a path resolved — collapses to stage 0 |
| `git checkout --ours <file>` | Takes your side wholesale, no markers needed |
| `git checkout --theirs <file>` | Takes their side wholesale |
| `git mergetool` | Launches a configured external tool |
| `git merge --abort` | Cleanly exits, back to the pre-merge state exactly |
| `git commit` | Finishes a resolved merge (no `-m` needed for the auto-generated message) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git commit` refuses with "unmerged files" | At least one conflicted path hasn't been `git add`ed yet | `git status` to see which paths remain, resolve and `add` each one |
| A binary file shows raw garbage instead of conflict markers | Expected — Git never inserts markers into binary content (it treats a file as binary when it finds a zero byte near the start) | `git checkout --ours` or `--theirs`, then `git add` |
| `git mergetool` does nothing, asks which tool to use, or errors immediately | No configured tool, or the configured tool requires a graphical session that isn't available | Set `git config merge.tool <name>` to an available backend, or resolve manually with markers |
| VS Code's "Accept Current"/"Accept Incoming" isn't precise enough | These apply per conflict block, not per line | Edit directly in the Result pane (or the raw markers) for finer control |
| Merge got confusing partway through resolution | Normal — conflicts can be genuinely hard to reason about mid-resolution | `git merge --abort` to return to the exact pre-merge state and start over |
| `git merge --abort` says "There is no merge to abort (MERGE_HEAD missing)" | No merge is in progress — or `MERGE_HEAD` was deleted by hand (Break-Fix, Command 4) | If markers are still in the files after a hand deletion, `git reset --hard` returns to the pre-merge commit (Demo 08) |
| `git commit` still refuses after a rename/rename merge, though both new names are handled | The original name (`utils.js`, shown `DD`) is still unmerged | `git rm utils.js`, then commit |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/14-conflict-resolution/src/break-fix
cd ~/git-mastery-labs/14-conflict-resolution/src/break-fix
git init -b main
git config user.name demoit
git config user.email demoit@lab.local

echo "base" > app.js
git add -A
git commit -m "base commit"
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up. Each command
after the first starts with `git merge --abort`, to clear the previous
command's unfinished merge so it does not leak into the next one.

```bash
# Command 1 — try to commit before resolving everything
git switch -c feature/x
echo "x" >> app.js
git add -A
git commit -m "x change"
git switch main
echo "y" >> app.js
git add -A
git commit -m "y change"
git merge feature/x
git commit -m "resolved" --no-edit

# Command 2 — assume checkout --ours works without a following git add
git merge --abort
git switch -c feature/z
echo "z" >> app.js
git add -A
git commit -m "z change"
git switch main
echo "w" >> app.js
git add -A
git commit -m "w change"
git merge feature/z
git checkout --ours app.js
git commit --no-edit

# Command 3 — try to resolve a binary conflict by overwriting the file
git merge --abort
printf '\000\001\002\003A' > img.bin
git add -A && git commit -m "add img.bin"
git switch -c feature/bin
printf '\000\001\002\003B' > img.bin
git add -A && git commit -m "update on feature"
git switch main
printf '\000\001\002\003C' > img.bin
git add -A && git commit -m "update on main"
git merge feature/bin
printf 'RESOLVED' > img.bin
git status -s
git commit --no-edit

# Command 4 — forget git merge --abort exists, try to manually undo a conflict
git merge --abort
git switch -c feature/oops
echo "oops" >> app.js
git add -A && git commit -m "oops change"
git switch main
echo "conflict" >> app.js
git add -A && git commit -m "conflicting change"
git merge feature/oops
rm -rf .git/MERGE_HEAD .git/MERGE_MSG
git status
git merge --abort
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — committing before resolving everything**

The conflicted file was never resolved and `git add`ed, so `git commit`
refuses:
```
error: Committing is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit.
fatal: Exiting because of an unresolved conflict.
```
Fix: `git status` to see which paths remain unresolved, resolve (edit +
`git add`) each one, then commit.

---

**Error 2 — `checkout --ours` without a following `git add`**

This also produces the "unmerged files" refusal. `checkout --ours`
updates the WORKING DIRECTORY file to match your side, but the index
still holds the conflicted stage 1/2/3 entries until `git add` is run —
`checkout --ours` alone does not mark anything as resolved.

Fix: `git add app.js` after `checkout --ours`, then commit.

---

**Error 3 — overwriting a binary file by hand**

Git printed `warning: Cannot merge binary files` and left the file
without markers (it counts a file as binary when it finds a zero byte
near the start, which is why the file starts with `\000`). Overwriting
the file does not tell Git anything: `git status -s` still shows
`UU img.bin`, and `git commit` refuses with the same "unmerged files"
error until the path is `git add`ed. Writing arbitrary content also
throws away both real versions.

Fix: pick a real version with `git checkout --ours img.bin` (or
`--theirs`), then `git add img.bin`.

---

**Error 4 — manually deleting `.git/MERGE_HEAD` instead of `--abort`**

This leaves a half-way state. The working file still holds markers and
the index still holds the three stages (`git status` still lists `both
modified: app.js`), but Git no longer knows a merge is in progress,
since `MERGE_HEAD` is what tracks that: the status lost its "You have
unmerged paths ... use \"git merge --abort\"" lines, and `git merge --abort`
itself now refuses with `fatal: There is no merge to abort (MERGE_HEAD
missing).`

Fix: with no merge left to abort, `git reset --hard` puts the working
directory and index back on the commit `main` was at (Demo 08).
Prevention is the better fix: `git merge --abort` is the right tool
because it resets the working directory, the index AND the merge-tracking
files together, instead of deleting one file by hand.

</details>

---

## Interview Prep

**Q1. A developer says "I don't understand conflicts, they feel random." How would you explain, precisely, when a conflict happens and when it doesn't?**
It's not random — it comes down to exactly one thing: did both sides change something Git can't automatically reconcile? A 3-way merge (Demo 13) computes what changed on each side since the common ancestor and combines both sets of changes automatically whenever they don't overlap — different lines in the same file merge cleanly, as does one side renaming a file while the other only edits its content, thanks to rename detection. A conflict only occurs when there's a genuine ambiguity Git can't resolve on its own: the same lines changed differently, one side deleted what the other modified, both sides renamed the same file differently, or two binary files diverged with no way to combine byte-for-byte. Once you know which of those five patterns you're looking at, the "why" stops feeling random.

**Q2. Why can't Git put conflict markers into a binary file the way it does for text?**
Conflict markers are literal text inserted into the file's content — `<<<<<<< HEAD`, `=======`, `>>>>>>> branch` — which only makes sense for something a human can read and edit as text. A binary file's bytes have no concept of "lines" for markers to sit between; inserting text into arbitrary binary data would simply corrupt it, producing a file that's neither the original content nor anything meaningfully edittable. This is why binary conflicts can only be resolved wholesale — `git checkout --ours` or `--theirs` picks one complete version rather than attempting any kind of combination.

**Q3. What's actually different about a rename/rename conflict compared to a content conflict, in terms of what's in the working directory during the conflict?**
A content conflict leaves one file on disk, containing markers that show both candidate versions of its content. A rename/rename conflict is fundamentally about *naming*, not content — as Try it 7 shows, both proposed filenames end up existing simultaneously on disk (e.g., both `helpers.js` and `math-utils.js`), with no markers in either, because there's no content ambiguity to mark — the ambiguity is entirely about which name should survive. Resolution is a `git rm` of the unwanted new name and of the original name (which Git also reports as unmerged, `DD`), plus a `git add` of the kept one — not any text editing.

**Q4. Someone always resolves conflicts with "Accept Current Change" in VS Code without reading what they're discarding. What's the risk, and how would you push back constructively?**
"Accept Current" keeps your own branch's version of that entire conflict block and silently discards whatever the incoming branch changed there — which might be exactly the fix or feature the merge was supposed to bring in. The risk is invisible: no error occurs, the merge completes, and the discarded change simply never makes it into history, often without anyone noticing until much later when the same bug or missing feature resurfaces. The constructive fix isn't necessarily "never use the buttons" — they're genuinely useful for real accept-one-side cases — but always reading the Incoming pane first, and defaulting to "Compare Changes" or the full Merge Editor when a block looks non-trivial, rather than reflexively clicking Accept Current on autopilot.

**Q5. What does `git mergetool` actually do when it launches, and what should you check before relying on it in a new environment?**
Per Git's own documentation, it presents each conflicted file's three versions (base/ours/theirs) in whichever external tool is configured — `kdiff3`, `meld`, `vimdiff`, and similar — and if that tool reports success on exit, Git automatically stages the file as resolved, typically after saving a `.orig` backup of the pre-resolution content. What's worth checking first: most of those backends require either a graphical session or a terminal-based visual interface — running `git mergetool --tool-help` shows which ones Git can use on this machine, which is worth discovering before a conflict is in progress, not during one. Try it 6 shows the same mechanics with a tool defined as a one-line command.

---

## What's Next

**Next: Demo 15 — Rebasing: How It Actually Works.**
Demo 15 covers rebase versus merge — the same end goal reached through
a fundamentally different history shape — interactive rebase in full
(previewed via SourceTree's panel in Demo 12a), the golden rule of
rebasing (connecting directly to Demo 08's amend/reset shared-history
warnings), and `git rebase --onto`.

---

## References

| Topic | Resource |
|---|---|
| git-merge documentation (conflict section) | https://git-scm.com/docs/git-merge |
| git-mergetool documentation | https://git-scm.com/docs/git-mergetool |
| Pro Git — Basic Merge Conflicts | https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging |
| VS Code merge conflict resolution | https://code.visualstudio.com/docs/sourcecontrol/overview#_merge-conflicts |

---

## Appendix — Anki Cards

**14-conflict-resolution-anki.csv:**

```
#deck:git-mastery-labs::Section 4 - Merging, Rebasing & Conflict Resolution::14-conflict-resolution
#separator:Comma
#columns:Front,Back,Tags
"What does the index actually hold for a conflicted path, and what do stages 1, 2, and 3 each represent?","Instead of one normal stage-0 entry, the index holds up to three: stage 1 = the common ancestor's version, stage 2 = HEAD's version ('ours'), stage 3 = the merged-in branch's version ('theirs'). Resolving a conflict means collapsing these back into a single stage-0 entry, however that's achieved.","demo14 conflict stages index"
"A delete/modify conflict has how many stages present, and why is that different from a content conflict?","Only 1 and 2 (or 1 and 3, depending on which side deleted) — never all three, and no markers appear. One side has literally no content for that path (it was deleted), so there's nothing to compare textually. A content conflict has all three stages and real markers, since both sides have actual content to compare.","demo14 delete-modify stages no-markers"
"During an add/add conflict, what stages are present in the index, and why is there no stage 1?","Stages 2 (ours) and 3 (theirs) only — no stage 1, because the file never existed in the common ancestor at all; it was created independently, with different content, on both branches. Unlike a delete/modify conflict, markers DO appear in the file, since there is real content on both sides to compare textually.","demo14 add-add stages no-common-ancestor"
"Why does a rename plus an unrelated content edit usually merge automatically, while a rename/rename conflict does not?","Git's rename detection (part of the ort strategy) can apply one side's content edit into the other side's renamed file automatically when only one side renamed it. A rename/rename conflict specifically requires BOTH sides to rename the SAME file DIFFERENTLY — a genuine naming disagreement Git can't resolve on its own, since there's no way to know which name should win.","demo14 rename-rename rename-detection ort"
"During a rename/rename conflict, what does the working directory actually contain, and are there any markers?","Both proposed filenames exist simultaneously on disk (e.g. both helpers.js and math-utils.js) — no markers in either file, since the conflict is about naming, not content. Resolution is git rm on the unwanted name and git add on the kept one.","demo14 rename-rename working-directory resolution"
"Why can't Git insert conflict markers into a binary file?","Markers are literal text inserted between lines of readable content. Binary data has no concept of 'lines' for markers to sit between — inserting text would corrupt the file rather than produce something editable. Try it 4 shows it: a binary conflict prints 'Cannot merge binary files' and leaves the file as unmarked, raw data.","demo14 binary markers corruption"
"How do you resolve a binary file conflict, given that markers are impossible?","git checkout --ours <file> or git checkout --theirs <file> — picking one complete version wholesale, no line-by-line combination possible. Still requires a follow-up git add to actually mark the path as resolved; checkout alone only updates the working directory, not the index.","demo14 binary checkout-ours checkout-theirs"
"In a rename/rename conflict, which paths are unmerged and at which stages?","Three paths, one stage each: the original name at stage 1 (shown DD, deleted by both), our new name at stage 2 (AU) and their new name at stage 3 (UA). Resolving needs git rm for the original and the unwanted new name, and git add for the kept name.","demo14 rename-rename stages"
"What does git merge --abort actually restore, and why is it safer than manually deleting merge-related files?","It restores the working directory, index, AND .git/MERGE_HEAD/MERGE_MSG together, atomically, back to the exact pre-merge state. Manually deleting files like MERGE_HEAD individually risks a half-consistent state — Git no longer thinks a merge is in progress, but the working directory and index may still show unresolved conflict content.","demo14 merge-abort atomic safety"
"What does git mergetool actually do when it launches, and what happens automatically if the configured tool reports success on exit?","It presents each conflicted file's three versions (base/ours/theirs) in the configured external tool's interface. If the tool reports success on exit, Git automatically stages the file as resolved — typically after saving a .orig backup of the pre-resolution content unless mergetool.keepBackup is configured otherwise.","demo14 mergetool configuration auto-stage"
"What is a real, documented limitation of VS Code's Accept Current/Accept Incoming buttons?","They apply per CONFLICT BLOCK, not per individual line. A block containing several intermixed changes is all-or-nothing for these buttons — finer, line-level control requires manually editing directly in the Result pane (or the raw markers) instead.","demo14 vscode accept-current per-block-limitation"
```

---

## Appendix — Quiz

**14-conflict-resolution-quiz.md:**

````markdown
# Quiz — Demo 14: Conflict Resolution: Real Scenarios

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 15.

---

**Q1.** During a genuine content conflict, what does `git ls-files -s`
show for the conflicted path?

- A) One entry, stage 0
- B) No entries at all
- C) Three entries — stages 1, 2, and 3
- D) An entry per line changed

<details>
<summary>Answer</summary>

**C** — stage 1 (common ancestor), stage 2 (ours), stage 3 (theirs) —
shown in Try it 1.

</details>

---

**Q2.** A delete/modify conflict occurs. Does the conflicted file
contain markers like `<<<<<<< HEAD`?

- A) No — one side has no content at all, so there's nothing to mark textually
- B) Yes, always
- C) Only if the file is large
- D) Only in binary files

<details>
<summary>Answer</summary>

**A** — Try it 7: a delete/modify conflict has only stages 1 and 2,
with no markers, since one side genuinely has no version of the file to
compare against.

</details>

---

**Q3.** An add/add conflict occurs — a file was created independently,
with different content, on both branches. What stages appear, and do
markers show up in the file?

- A) Stages 1, 2, and 3, with markers
- B) Stages 2 and 3 only, with no markers at all
- C) No stages appear — Git refuses the merge entirely
- D) Stages 2 and 3 only (no stage 1), but markers still appear since real content exists on both sides

<details>
<summary>Answer</summary>

**D** — Try it 7: no stage 1 exists because the file was never in
the common ancestor, but markers appear anyway since both sides have
real, comparable content — unlike a delete/modify conflict, where one
side has nothing to show.

</details>

---

**Q4.** Why does a rename plus an unrelated content edit usually merge
automatically, without conflicting?

- A) Git ignores renames entirely
- B) Rename detection can apply the content edit into the renamed file automatically when only one side renamed it
- C) It always conflicts — there's no automatic case
- D) Only `--no-ff` merges handle renames

<details>
<summary>Answer</summary>

**B** — Try it 7: a plain rename-plus-edit merged with zero
conflict. Rename/rename conflicts specifically require BOTH sides to
rename the SAME file DIFFERENTLY.

</details>

---

**Q5.** During a rename/rename conflict, what appears in the working
directory?

- A) One file, with markers showing both proposed names
- B) Neither file exists until resolved
- C) Both proposed filenames exist simultaneously on disk, no markers in either
- D) The original filename only

<details>
<summary>Answer</summary>

**C** — Try it 7: both `helpers.js` and `math-utils.js` existed at
once; the conflict is about naming, not content, so no markers appear.

</details>

---

**Q6.** Why can't a binary file conflict use markers?

- A) Markers are text inserted between lines — binary data has no line concept, so inserting text would corrupt it
- B) Git doesn't support binary files at all
- C) Binary conflicts don't actually exist
- D) Only `.png` files are affected

<details>
<summary>Answer</summary>

**A** — Try it 4: merging two binary versions prints
`warning: Cannot merge binary files`, leaving the file as unmarked, raw
data.

</details>

---

**Q7.** How is a binary file conflict resolved, given markers are
impossible?

- A) It cannot be resolved
- B) Editing the raw bytes directly is required
- C) `git merge --abort` is the only option
- D) `git checkout --ours` or `--theirs`, then `git add`

<details>
<summary>Answer</summary>

**D** — Try it 4: `checkout --ours`/`--theirs` picks one complete
version wholesale; `git add` is still required afterward to mark it resolved.

</details>

---

**Q8.** What does `git merge --abort` actually restore?

- A) Only the working directory
- B) The working directory, index, and merge-tracking files together, atomically, to the exact pre-merge state
- C) Only `.git/MERGE_HEAD`
- D) Nothing — it just prints a message

<details>
<summary>Answer</summary>

**B** — a full, atomic restoration, which is why it's safer than
manually deleting merge-related files individually.

</details>

---

**Q9.** If the tool launched by `git mergetool` reports success on exit,
what does Git do automatically?

- A) Commits the merge immediately with no message
- B) Nothing — you must still run `git add` yourself
- C) Stages the resolved file automatically, typically after saving a `.orig` backup
- D) Deletes the `.orig` backup automatically

<details>
<summary>Answer</summary>

**C** — Try it 6: a successful exit from the configured tool causes Git
to stage the file as resolved on your behalf, usually leaving a `.orig`
backup unless `mergetool.keepBackup` says otherwise.

</details>

---

**Q10.** What is a real, documented limitation of VS Code's "Accept
Current Change" / "Accept Incoming Change" buttons?

- A) They apply per conflict block, not per individual line
- B) They don't work on `.js` files
- C) They require a paid VS Code license
- D) They only work with GitLens installed

<details>
<summary>Answer</summary>

**A** — per VS Code's documentation, a block with several intermixed
changes is all-or-nothing for these buttons; finer control requires
editing the result by hand.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (10/10) | Import Anki cards, move to Demo 15 |
| 80–99% (8–9/10) | Review the wrong answers, then proceed |
| 60–79% (6–7/10) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/10) | Re-read this demo and redo the walkthrough before proceeding |
````