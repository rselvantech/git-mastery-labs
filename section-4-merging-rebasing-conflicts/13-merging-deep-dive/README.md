# Demo 13 — Merging Deep Dive: All Merge Types

## Overview

Section 3 built the mental model this demo depends on: a branch is a
pointer, and two branches can diverge from a common ancestor
(`git merge-base`, Demo 10). This demo is about what happens when you
deliberately bring divergent histories back together — and it turns out
"merge" isn't one operation. It's five genuinely different ones, and
Git picks between the first two automatically unless you tell it
otherwise.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Part 1 and Part 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder and can be
repeated at any time.

> **Back to the object model:** a merge commit is an ordinary commit with two `parent` lines. The commit object's fields, and `git cat-file -p` on a commit, are in Demo 05 (Part 1).

**What this demo covers:**

- Fast-forward merges — when Git can just move a pointer, no new commit
- Which branches a merge has absorbed: `git branch --merged` and
  `--no-merged` (Try it 2)
- Real 3-way merges — a genuine merge commit with two parents, combining
  divergent changes automatically when they don't overlap
- `--no-ff` — forcing a merge commit even when a fast-forward is possible
- `--squash` — combining a branch's commits into one, with zero
  merge-tracking metadata left behind
- `--ff-only` — refusing to merge unless a fast-forward is genuinely
  possible, shown with its real refusal message
- Undoing a merge commit: a plain `git revert` refuses, `git revert -m 1`
  works (Try it 3)
- Git's current default merge strategy (**ort**, which became the default
  in Git 2.34 and replaced the older "recursive" you may see in older
  material)

> **Checkpoint note:** five genuinely distinct merge behaviors are
> covered here, each with its own command intro and Try it — longer than
> the standard budget. One checkpoint is marked below.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 3 milestone passed | Confirms reachability (Demo 10), `merge-base`, and branch-pointer fundamentals are solid before merging depends on them directly | You passed the Section 3 milestone's Cold Recall and Hands-On Practical |
| Demo 10 complete | `git merge-base`, reachability | You can explain what `git merge-base` returns and why |
| Demo 09 complete | `git stash`, in case a merge needs to be paused | `git stash --help` works |
| Git version | 2.56.1 or newer (the version this series is written for) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 13 uses its own isolated repository — `src/taskflow-merge/`. It
> does not depend on any repo from a previous demo.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Fast-forward merge | No new commit — the branch pointer simply moves forward, since the target is already a descendant |
| `git branch --merged` | Lists the branches whose tips are already ancestors of the current branch — after a merge, the merged branch shows up in it; `--no-merged` lists the rest (Try it 2, Task 3) |
| 3-way merge | A real merge commit with two parents, created when both sides have diverged and their changes don't overlap |
| `--no-ff` | Forces a merge commit even when a fast-forward would otherwise happen — preserves the fact that a branch existed |
| `--squash` | Stages a branch's combined changes with NO commit and NO merge-tracking metadata — you commit it yourself, as an ordinary single-parent commit |
| `--ff-only` | Refuses to merge unless a fast-forward is genuinely possible — a real refusal message (Try it 6), not a silent fallback |
| Undoing a merge commit | `git revert` refuses a merge commit until `-m 1` names the mainline parent (Try it 3, Tasks 4–5); the revert is a new commit and the merge stays in the history |
| The `ort` strategy | Git's current default merge strategy (default since 2.34; added in 2.33) — the name you'll see in real merge output, replacing the older `recursive` |

---

## Directory Structure

```
13-merging-deep-dive/
├── README.md                              # this file
├── 13-merging-deep-dive-anki.csv          # Anki flashcard deck
├── 13-merging-deep-dive-quiz.md           # standalone quiz
└── src/
    ├── try-it/                            # Try-it labs (created on demand)
    ├── taskflow-merge/                    # isolated repo for this demo
    └── break-fix/                         # created when you run the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-merge/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 12c.*

1. Does GitLens replace any native VS Code Source Control functionality?
   What are GitLens's two most distinctive additions?
2. How does GitLens's AI-assisted conflict resolution actually work —
   is every proposed resolution applied automatically?
3. Across SourceTree, VS Code, and GitLens, what stays constant
   regardless of which tool performs an operation?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** No — everything native to VS Code (staging, committing,
branching, basic stashing) works identically with or without GitLens.
Its two most distinctive additions are inline blame (authorship context)
and the File Heatmap (recency context) — both shown directly in the
editor while working, neither available in native VS Code or SourceTree.

**2.** It processes every conflicted file in parallel, proposing a
resolution for each as a reviewable diff with reasoning. No — not
everything is applied automatically: low-confidence resolutions are
marked "Needs Review" and remain conflicted until a human decides.

**3.** The underlying Git model — every commit, branch, and stash entry
is identical regardless of which tool performed the operation, since all
three ultimately call the same `git` operations underneath. What
differs is friction and available context, not what a commit actually is.

</details>

---

## Part 1 — What a Merge Actually Decides

```
┌─────────────────────────────────────────────────────────────────────────┐
│  THE ONE QUESTION EVERY MERGE ANSWERS FIRST                             │
│                                                                         │
│  "Is the target branch already an ancestor of what I'm merging in?"     │
│   (this is exactly git merge-base --is-ancestor from Demo 10)           │
│                                                                         │
│  YES → a fast-forward is POSSIBLE                                       │
│         Git's default: just move the pointer, no new commit             │
│         --no-ff: force a merge commit anyway                            │
│         --ff-only: succeeds (this is the case it's designed for)        │
│                                                                         │
│  NO  → the branches have genuinely diverged                             │
│         Git's default: a real 3-way merge, new commit, two parents      │
│         --ff-only: REFUSES — a fast-forward genuinely isn't possible    │
│         --squash: combines the divergent branch's changes, but          │
│                    commits nothing and creates no parent link at all    │
└─────────────────────────────────────────────────────────────────────────┘
```

Demo 10's ancestry test asks exactly that question. Try it 1 runs it, with
the exit status (`$?`) as the answer:

> **Try it 1 — the ancestry question: can this merge fast-forward?** · about 4 minutes
>
> A project with one commit on `main`, and a branch `feature/ff` with one
> more commit on top of it (the setup commits use fixed dates, so the graph
> below lists them in the same order for everyone). `main` has not moved
> since the branch was created. `git merge-base --is-ancestor` is Demo 10's
> silent yes/no test: it prints nothing and answers with its exit status
> (`$?`). `<h1>`, `<h2>` stand for hashes (yours differ): the same label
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
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" \
>   "function farewell() {" "  console.log('bye');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/ff
> echo "// ff work" >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Add ff work"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Add ff work
> # * <h2> Initial project structure
> ```
>
> **Task 1 — is `main` an ancestor of the branch?**
>
> ```bash
> git merge-base --is-ancestor main feature/ff; echo $?
> # 0
> ```
>
> *Shows:* `0` means yes: `main` is already part of the branch's history, so
> the branch is simply further along and a fast-forward is possible.
>
> **Task 2 — make `main` move on, then ask again**
>
> ```bash
> echo "unrelated" > README.md
> git add README.md
> git commit -q -m "Unrelated main work"
> git log --oneline --all --graph
> # * <h3> Unrelated main work
> # | * <h1> Add ff work
> # |/
> # * <h2> Initial project structure
> git merge-base --is-ancestor main feature/ff; echo $?
> # 1
> ```
>
> *Shows:* `1` means no. `main` now has a commit the branch does not, so the
> two have diverged (the graph shows the fork) and a fast-forward is no
> longer possible.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 2 — Command Introductions

### Command introduction — `git merge` (fast-forward, the default case)

```
NAME
  git merge <branch> — bring another branch's commits into the current branch

SYNTAX
  git merge <branch>          default behavior — fast-forward if possible,
                                otherwise a real 3-way merge
  git merge --no-ff <branch>  force a merge commit, even if FF is possible
  git merge --ff-only <branch> refuse unless a fast-forward is possible
  git merge --squash <branch> combine changes, commit nothing

OPTIONS
  --no-ff, --squash, --ff-only — each changes the fast-forward/3-way
  decision itself, rather than being an ordinary tweak to output. Each
  gets its own Command Introduction below instead of being duplicated
  here.

WHY
  This is the actual point of having branches at all — Demo 10 covered
  creating and diverging them; this is bringing them back together.

PRECONDITION
  # Requires: a clean working directory (or Git will refuse if the
  #   merge would overwrite uncommitted changes — same protection
  #   switch gives you, Demo 10)

SCENARIOS
  Merging a short-lived feature branch that hasn't diverged from main
  — the common case in a fast-moving trunk-based workflow. Bringing a
  long-lived branch up to date when both sides have made independent,
  non-overlapping changes.

WHAT IT DOES, IN THE FAST-FORWARD CASE
  If the current branch's tip is a direct ancestor of the branch being
  merged, Git does the minimum possible: moves the current branch's ref
  to point at the other branch's tip. No new commit. No merge metadata.
  Indistinguishable, afterward, from having committed directly on this
  branch the whole time.
```

> **Try it 2 — fast-forward: the pointer moves, no new commit** · about 5 minutes
>
> The project and the `feature/ff` branch from the ancestry unit, with
> `main` checked out. The branch has one commit that `main` lacks; nothing
> else differs. `<h1>`, `<h2>` stand for hashes (yours differ): the same
> label means the same commit. A terminal also prints branch and tag names in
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
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" \
>   "function farewell() {" "  console.log('bye');" "}" > app.js
> git add app.js && git commit -q -m 'Initial project structure'
> git switch -q -c feature/ff
> echo "// ff work" >> app.js
> git commit -q -am "Add ff work"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Add ff work
> # * <h2> Initial project structure
> ```
>
> **Task 1 — merge the branch**
>
> ```bash
> git merge feature/ff
> # Updating <h2>..<h1>
> # Fast-forward
> #  app.js | 1 +
> #  1 file changed, 1 insertion(+)
> git log --oneline
> # <h1> Add ff work
> # <h2> Initial project structure
> ```
>
> *Shows:* `Fast-forward` is Git saying it only moved the pointer. `main`
> now ends at the same commit as the branch, and no merge commit exists.
>
> **Task 2 — count the parents of `HEAD`**
>
> ```bash
> git cat-file -p HEAD | grep parent
> # parent <h2>
> ```
>
> *Shows:* exactly one `parent` line: the commit `main` now points at is the
> ordinary commit made on the branch, so nothing in the history says it was
> ever merged.
>
> **Task 3 — ask Git which branches are merged**
>
> ```bash
> git branch --merged
> #   feature/ff
> # * main
> git branch --no-merged | wc -l
> # 0
> ```
>
> *Shows:* `--merged` lists every branch whose tip is already an ancestor of
> the branch you are on, so `feature/ff` now appears next to `main`;
> `--no-merged` lists nothing (the count is 0) because no branch has commits
> `main` lacks.
> Before Task 1, `git branch --no-merged` would have listed `feature/ff`.
> This is the ancestry test from Demo 10, applied to every branch at once.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git merge --no-ff`

```
NAME
  git merge --no-ff <branch> — force a real merge commit, even when a
                       fast-forward would otherwise happen

SYNTAX
  git merge --no-ff <branch>   force a merge commit regardless of
                                 whether a fast-forward was possible

OPTIONS
  none — --no-ff itself takes no further flags

WHY
  A fast-forward leaves no trace that a branch ever existed — the
  history reads as if you'd committed directly on main the whole time.
  --no-ff preserves that a branch existed and was merged, at the cost
  of an extra commit in the history.

PRECONDITION
  # Requires: a clean working directory, same as any merge (Demo 10).

SCENARIOS
  Merging a feature branch into main when the team wants history to
  show exactly when each feature landed, even though the branch itself
  never diverged enough to force a real merge on its own. Enforcing a
  "every feature gets a merge commit" policy for auditability.

WHAT IT DOES
  Creates a merge commit with two parents (current branch tip, and the
  merged branch's tip) regardless of whether a fast-forward was
  possible. Same commit shape as a genuine 3-way merge, even in a case
  where Git would otherwise have taken the simpler path.
```

> **Try it 3 — `--no-ff`: a merge commit even when a fast-forward is possible** · about 6 minutes
>
> The project with a branch `feature/noff` that has one commit on top of an
> unmoved `main`: exactly the situation that fast-forwards by default.
> `<h1>`, `<h2>` stand for hashes (yours differ): the same label means the
> same commit. A terminal also prints branch and tag names in parentheses
> after some hashes in `git log` output, for example `(HEAD -> main)`; the
> output here shows them only where the command has `--decorate`. The last
> two tasks undo the merge commit with `git revert`.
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
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" \
>   "function farewell() {" "  console.log('bye');" "}" > app.js
> git add app.js && git commit -q -m 'Initial project structure'
> git switch -q -c feature/noff
> echo "// noff work" >> app.js
> git commit -q -am "Add noff work"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Add noff work
> # * <h2> Initial project structure
> ```
>
> **Task 1 — confirm a fast-forward would be possible**
>
> ```bash
> git merge-base --is-ancestor main feature/noff; echo $?
> # 0
> ```
>
> *Shows:* `0`: without `--no-ff` this merge would fast-forward.
>
> **Task 2 — force a merge commit**
>
> ```bash
> git merge --no-ff feature/noff --no-edit
> # Merge made by the 'ort' strategy.
> #  app.js | 1 +
> #  1 file changed, 1 insertion(+)
> git log --oneline --graph
> # *   <h3> Merge branch 'feature/noff'
> # |\
> # | * <h1> Add noff work
> # |/
> # * <h2> Initial project structure
> ```
>
> *Shows:* Git creates a merge commit anyway (`--no-edit` accepts the
> default message). The graph shows the branch as a separate line that
> rejoins `main`.
>
> **Task 3 — count the parents of `HEAD`**
>
> ```bash
> git cat-file -p HEAD | grep parent
> # parent <h2>
> # parent <h1>
> ```
>
> *Shows:* two `parent` lines: `main`'s previous tip and the branch tip. A
> plain `git merge` here would have produced none.
>
> **Task 4 — try to undo the merge with a plain `git revert`**
>
> ```bash
> git revert HEAD
> # error: commit <h3> is a merge but no -m option was given.
> # fatal: revert failed
> ```
>
> *Shows:* Git refuses and says why (the message prints the full hash). A
> merge commit has two parents, so "the change this commit made" depends on
> which parent you compare it with. `-m` says which.
>
> **Task 5 — undo it with `-m 1`**
>
> ```bash
> git revert -m 1 HEAD --no-edit > /dev/null
> git log --oneline --graph
> # * <h4> Revert "Merge branch 'feature/noff'"
> # *   <h3> Merge branch 'feature/noff'
> # |\
> # | * <h1> Add noff work
> # |/
> # * <h2> Initial project structure
> tail -2 app.js
> #   console.log('bye');
> # }
> ```
>
> *Shows:* `-m 1` names the first parent (`main`'s side) as the mainline, so
> the revert undoes what the merge brought in from the other parent: the
> `// noff work` line is gone. The revert is an ordinary new commit on top;
> the merge and the branch's commit stay in the history.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### The default 3-way merge — genuine divergence, no conflict

> **Try it 4 — a 3-way merge: both sides changed, no overlap** · about 5 minutes
>
> `main` changed the `farewell()` line and `feature/greeting` changed the
> `greet()` line of the same file, so each side has one commit the other
> lacks. The setup commits use fixed dates, so the graph lists them in the
> same order for everyone. `<h1>`, `<h2>` stand for hashes (yours differ):
> the same label means the same commit. A terminal also prints branch and tag
> names in parentheses after some hashes in `git log` output, for example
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
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" \
>   "function farewell() {" "  console.log('bye');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/greeting
> sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Update greeting"
> git switch -q main
> sed "s/bye/goodbye/" app.js > app.tmp && mv app.tmp app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am "Update farewell"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Update farewell
> # | * <h2> Update greeting
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — merge the branch**
>
> ```bash
> git merge feature/greeting --no-edit
> # Auto-merging app.js
> # Merge made by the 'ort' strategy.
> #  app.js | 2 +-
> #  1 file changed, 1 insertion(+), 1 deletion(-)
> ```
>
> *Shows:* a real merge: `Auto-merging app.js`, then `Merge made by the
> 'ort' strategy.` Git took the change from each side because they touch
> different lines.
>
> **Task 2 — both changes are in the file**
>
> ```bash
> cat app.js
> # function greet() {
> #   console.log('hello there');
> # }
> # function farewell() {
> #   console.log('goodbye');
> # }
> ```
>
> *Shows:* `hello there` comes from the branch and `goodbye` from `main`.
>
> **Task 3 — count the parents of `HEAD`**
>
> ```bash
> git cat-file -p HEAD | grep parent
> # parent <h1>
> # parent <h2>
> ```
>
> *Shows:* two parents: the merge commit joins the two lines of history.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **This is what "3-way" refers to:** Git compares three trees — the
> common ancestor (found via the same `merge-base` computation from
> Demo 10), and each branch's current tip — to compute what changed on
> each side since the split, then combines both sets of changes.

---

### Command introduction — `git merge --squash`

```
NAME
  git merge --squash — combine a branch's changes with NO commit and
                        NO merge-tracking metadata

SYNTAX
  git merge --squash <branch>

OPTIONS
  none — --squash itself takes no further flags

WHY
  Same motivation as Demo 08's `reset --soft` squash pattern — several
  small "wip" commits on a branch, combined into one clean commit — but
  applied at merge time instead of before merging.

PRECONDITION
  # Same clean-working-directory requirement as any merge

SCENARIOS
  A solo feature branch accumulated a string of "wip" or exploratory
  commits during development, and the team's convention is one clean
  commit per feature on main. The branch's exploratory commits were
  useful while writing the code but would just add noise to main's
  permanent history.

WHAT IT DOES
  Computes the combined diff of everything on the target branch since
  it diverged, and STAGES it — exactly like a very large `git add`.
  Does NOT create a commit. Does NOT record any parent relationship to
  the branch being squashed — the eventual commit you make yourself is
  a completely ordinary, single-parent commit. Git's history has zero
  record that a merge — or even that the source branch — ever existed.
```

> **Try it 5 — `--squash`: staged, never committed, no parent link** · about 5 minutes
>
> The project with a branch `feature/squash` that holds two "wip" commits on
> top of an unmoved `main`. `<h1>`, `<h2>` stand for hashes (yours differ):
> the same label means the same commit. A terminal also prints branch and tag
> names in parentheses after some hashes in `git log` output, for example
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
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" \
>   "function farewell() {" "  console.log('bye');" "}" > app.js
> git add app.js && git commit -q -m 'Initial project structure'
> git switch -q -c feature/squash
> echo "// s1" >> app.js
> git commit -q -am "wip: part 1"
> echo "// s2" >> app.js
> git commit -q -am "wip: part 2"
> git switch -q main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> wip: part 2
> # * <h2> wip: part 1
> # * <h3> Initial project structure
> ```
>
> **Task 1 — squash-merge the branch**
>
> ```bash
> git merge --squash feature/squash
> # Updating <h3>..<h1>
> # Fast-forward
> # Squash commit -- not updating HEAD
> #  app.js | 2 ++
> #  1 file changed, 2 insertions(+)
> git status -sb
> # ## main
> # M  app.js
> git log --oneline
> # <h3> Initial project structure
> ```
>
> *Shows:* `Squash commit -- not updating HEAD` says it all: the combined
> change is staged (`"M "` in the first column) and `main` has not moved.
> The log still shows only the initial commit.
>
> **Task 2 — make the commit yourself**
>
> ```bash
> git commit -q -m "Add squashed feature work"
> git cat-file -p HEAD | grep parent
> # parent <h3>
> git log --oneline
> # <h4> Add squashed feature work
> # <h3> Initial project structure
> ```
>
> *Shows:* one `parent` line: an ordinary commit. The two "wip" commits
> appear nowhere in `main`'s history.
>
> **Task 3 — Git does not know the branch was merged**
>
> ```bash
> git branch --no-merged main
> #   feature/squash
> ```
>
> *Shows:* `feature/squash` is still listed as not merged: nothing links the
> squash commit to the branch's own commits (`--no-merged` is from Demo 10).
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

> **Checkpoint:** fast-forward, `--no-ff`, the default 3-way merge, and
> `--squash` are all covered. `--ff-only` remains — independent enough
> that you can stop here and resume without losing anything.

---

### Command introduction — `git merge --ff-only`

```
NAME
  git merge --ff-only — refuse to merge unless a fast-forward is
                         genuinely possible

SYNTAX
  git merge --ff-only <branch>   succeed only if the target is already
                                   an ancestor of the source; otherwise
                                   refuse with a fatal error

OPTIONS
  none — --ff-only itself takes no further flags

WHY
  Some workflows want a guarantee that main's history stays perfectly
  linear — no merge commits, ever, on that branch. --ff-only makes that
  a hard requirement instead of a habit: if a real merge would be
  needed, the command fails loudly instead of silently doing one.

PRECONDITION
  # Fails immediately, with a clear message, if the branches have
  #   genuinely diverged — this IS the expected, correct behavior in
  #   that case, not an error to work around blindly

SCENARIOS
  A protected main branch where the team enforces "no merge commits,
  ever" as a CI-checked policy. A pre-merge script that needs to
  guarantee a fast-forward is genuinely still possible before doing
  anything irreversible.

WHAT IT DOES
  Checks the same ancestry question from Part 1. If true, behaves
  exactly like a default fast-forward merge. If false, refuses entirely
  — no merge commit is created, nothing changes.
```

> **Try it 6 — `--ff-only`: the refusal and the success** · about 5 minutes
>
> The project with a branch `feature/ffonly` and `main` that has picked up
> its own commit since the branch was created: the two have diverged. The
> setup commits use fixed dates, so the graph lists them in the same order
> for everyone. `<h1>`, `<h2>` stand for hashes (yours differ): the same
> label means the same commit. A terminal also prints branch and tag names in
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
> printf '%s\n' "function greet() {" "  console.log('hello');" "}" \
>   "function farewell() {" "  console.log('bye');" "}" > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature/ffonly
> echo "// feature work" >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am "Feature commit"
> git switch -q main
> echo "unrelated" > README.md
> git add README.md
> at 2024-01-10T10:02:00+0000 git commit -q -m "Unrelated main commit"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all --graph
> # * <h1> Unrelated main commit
> # | * <h2> Feature commit
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — ask for a fast-forward-only merge**
>
> ```bash
> git merge --ff-only feature/ffonly; echo $?
> # hint: Diverging branches can't be fast-forwarded, you need to either:
> # hint:
> # hint:     git merge --no-ff
> # hint:
> # hint: or:
> # hint:
> # hint:     git rebase
> # hint:
> # hint: Disable this message with "git config set advice.diverging false"
> # fatal: Not possible to fast-forward, aborting.
> # 128
> git status -sb
> # ## main
> git log --oneline --all --graph
> # * <h1> Unrelated main commit
> # | * <h2> Feature commit
> # |/
> # * <h3> Initial project structure
> ```
>
> *Shows:* Git refuses (`fatal: Not possible to fast-forward, aborting.`,
> exit status 128) and prints a hint with the two ways forward. Nothing
> changed: no merge commit, nothing staged, the graph as before.
>
> **Task 2 — remove the divergence, then try again**
>
> ```bash
> git reset -q --hard HEAD~1
> git merge --ff-only feature/ffonly
> # Updating <h3>..<h2>
> # Fast-forward
> #  app.js | 1 +
> #  1 file changed, 1 insertion(+)
> git log --oneline
> # <h2> Feature commit
> # <h3> Initial project structure
> ```
>
> *Shows:* `git reset --hard HEAD~1` puts `main` back at the commit the
> branch started from (Demo 08), so a fast-forward is possible and
> `--ff-only` behaves exactly like a plain merge.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: All Five Merge Behaviors in `taskflow-merge`

### Step 1 — Set up the baseline project

```bash
cd ~/git-mastery-labs/13-merging-deep-dive/src
mkdir taskflow-merge && cd taskflow-merge
git init -b main
git config user.name demoit
git config user.email demoit@lab.local

cat > app.js << 'EOF'
function greet() {
  console.log('hello');
}
function farewell() {
  console.log('bye');
}
EOF
git add -A
git commit -m "Initial project structure"

git log --oneline
# expected: single initial commit
```

### Step 2 — Fast-forward: the default, no-divergence case

```bash
git switch -c feature/ff
echo "// ff work" >> app.js
git add -A
git commit -m "Add ff work"
git switch main

git merge feature/ff
# expected: Fast-forward, no merge commit created
git log --oneline
# expected: single linear history — main's pointer just moved
```

### Step 3 — `--no-ff`: preserve the branch's existence deliberately

```bash
git switch -c feature/noff
echo "// noff work" >> app.js
git add -A
git commit -m "Add noff work"
git switch main

git merge --no-ff feature/noff -m "Merge feature/noff"
git log --oneline --graph
# expected: a merge commit exists here even though a fast-forward was
# available — compare against Step 2's linear shape
```

### Step 4 — A genuine 3-way merge, both sides diverged

```bash
git switch -c feature/greeting
sed "s/hello/hello there/" app.js > app.tmp && mv app.tmp app.js
git add -A
git commit -m "Update greeting"

git switch main
sed "s/bye/goodbye/" app.js > app.tmp && mv app.tmp app.js
git add -A
git commit -m "Update farewell"

git log --oneline --all --graph
# expected: real divergence — both branches have a unique commit

git merge feature/greeting -m "Merge feature/greeting"
# expected: Auto-merging app.js, no conflict
cat app.js
# expected: both changes present — combined automatically
```

### Step 5 — `--squash`: combine without any merge record

```bash
git switch -c feature/squash
echo "// s1" >> app.js
git add -A
git commit -m "wip: part 1"
echo "// s2" >> app.js
git add -A
git commit -m "wip: part 2"

git switch main
git merge --squash feature/squash
git status -s
# expected: staged, not committed

git commit -m "Add squashed feature work"
git cat-file -p HEAD | grep parent
# expected: exactly one parent line
```

### Step 6 — `--ff-only`: verify both outcomes

```bash
# The refusal case — create real divergence first:
git switch -c feature/ffonly
echo "// feature work" >> app.js
git add -A
git commit -m "Feature commit"
git switch main
echo "unrelated main work" >> README.md
git add -A
git commit -m "Unrelated main commit"

git merge --ff-only feature/ffonly
# expected: fatal: Not possible to fast-forward, aborting.

# Clean up this branch's divergence for a real success case instead:
git switch -c feature/clean feature/ffonly
git switch main
git reset --hard HEAD~1
git merge --ff-only feature/clean
# expected: Fast-forward succeeds, since no divergence exists this time
```

### Step 7 — Verify final state

```bash
git log --oneline --all --graph
git status
# expected: nothing to commit, working tree clean
```

---

## Part 4 — Decision Guide: Which Merge Type Do You Actually Need?

| Symptom / Goal | Command | Why this one |
|---|---|---|
| Bring in a branch with no divergence, don't care about history shape | `git merge <branch>` (default) | Fast-forwards automatically — simplest, no extra commit |
| Bring in a branch, want the fact it existed preserved in history | `git merge --no-ff <branch>` | Forces a merge commit even when a fast-forward would erase that record |
| Branches genuinely diverged, changes don't overlap | `git merge <branch>` (default) | Real 3-way merge, auto-combines cleanly |
| Several messy "wip" commits, want one clean commit at merge time | `git merge --squash <branch>` | Combines everything, but you write one clean commit yourself — zero merge metadata |
| Need a guarantee that `main` never gets a merge commit | `git merge --ff-only <branch>` | Refuses loudly instead of silently creating one |
| Branches conflict on the same lines | *(none of the above alone)* | Full conflict resolution — Demo 14 |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# INSPECT BEFORE MERGING
# ─────────────────────────────────────────────────────
git merge-base --is-ancestor <target> <source>  # will this fast-forward?
git log --oneline --all --graph                 # visualize divergence first

# ─────────────────────────────────────────────────────
# MERGE — four command forms
# ─────────────────────────────────────────────────────
git merge <branch>              # default: fast-forward if possible, else 3-way
git merge --no-ff <branch>      # force a merge commit regardless
git merge --squash <branch>     # stage combined changes, commit nothing
git merge --ff-only <branch>    # refuse unless a fast-forward is possible

# ─────────────────────────────────────────────────────
# INSPECT AFTER MERGING
# ─────────────────────────────────────────────────────
git cat-file -p HEAD | grep parent   # count parents: 1 = ff/squash, 2 = real merge
git log --oneline --graph            # visualize the resulting shape
```

---

## What You Learned

- ✅ Saw that a fast-forward merge creates no new commit at
  all, while `--no-ff` forces one anyway, even in a situation that
  would otherwise fast-forward
- ✅ Used `git branch --merged` to see that a merged branch's tip is an
  ancestor of `main`, and `--no-merged` to list what is still unmerged
- ✅ Watched a genuine 3-way merge automatically combine two branches'
  non-overlapping changes into a real, two-parent merge commit
- ✅ Confirmed `--squash` always stops at staging, producing a final
  commit structurally indistinguishable from an ordinary one-parent
  commit — with the source branch's own commits nowhere in history
- ✅ Reproduced `--ff-only`'s real refusal message on genuinely
  divergent branches, and confirmed it behaves identically to a plain
  merge when a fast-forward is actually possible
- ✅ Read `ort` directly out of real merge output as Git's current
  default strategy, in place of the older `recursive` name

---

## Key Takeaways

1. **Every merge starts by answering one question: is the target already an ancestor of the source?** This is the exact ancestry test from Demo 10's `git merge-base --is-ancestor`. Yes means a fast-forward is possible; no means a real 3-way merge is required. Every flag in this demo changes what happens on one side of that same fork, not the underlying question itself.

2. **A fast-forward creates no new commit — Try it 2 shows the resulting commit has exactly one parent, indistinguishable from having committed directly on the branch.** `--no-ff` exists specifically to prevent this indistinguishability when preserving a branch's existence in history matters more than a linear log.

3. **A genuine 3-way merge combines both sides' independent changes automatically when they don't touch the same lines.** In Try it 4, two branches that each modified a different function in the same file merged cleanly with no conflict, producing a real two-parent commit.

4. **`--squash` produces a commit structurally identical to an ordinary commit — one parent, no merge metadata, and the source branch's own commits nowhere in the resulting history.** Try it 5: `git cat-file -p` on the squash-merge result shows exactly one parent line, the same shape as any regular commit. The combined content is present; the fact that it came from a separate branch, or from two "wip" commits, is not recorded anywhere.

5. **`--ff-only` fails loudly and immediately when divergence exists — Try it 6 shows the real refusal message, which explicitly suggests `--no-ff` or `rebase` as next steps.** This is the correct, intended behavior in that case, not an error to route around by default — it exists specifically to make "no merge commits on this branch, ever" an enforced guarantee rather than a habit.

6. **Git's current default merge strategy is `ort`, not `recursive`.** Seen in every real merge commit's output in this demo ("Merge made by the 'ort' strategy"). Older documentation or tutorials referencing "recursive" as the default are describing a prior Git version — `ort` was added in Git 2.33 and became the default in 2.34; `recursive` still exists as an option.

7. **A merge commit can be undone, but you must say which side to keep.** In Try it 3 a plain `git revert` on the merge fails with "is a merge but no -m option was given"; `git revert -m 1` adds a new commit that undoes what the other parent brought in and leaves the history intact.

8. **`git branch --merged` answers the ancestry question for every branch at once.** After the fast-forward in Try it 2, `feature/ff` appears in `git branch --merged` and nothing appears in `git branch --no-merged`: the same test as `git merge-base --is-ancestor` (Demo 10), run across all branches.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git merge-base --is-ancestor <target> <source>` | Checks whether the target branch is already an ancestor of the source — determines whether a fast-forward is possible |
| `git log --oneline --all --graph` | Visualizes commit history and divergence across all branches |
| `git branch --merged` / `--no-merged` | Lists branches whose tips are (or are not) already ancestors of the current branch |
| `git merge <branch>` | Merges a branch: fast-forwards if possible, otherwise creates a real 3-way merge commit |
| `git merge --no-ff <branch>` | Forces a merge commit even when a fast-forward is possible |
| `git merge --squash <branch>` | Stages a branch's combined changes with no commit and no merge-tracking metadata |
| `git merge --ff-only <branch>` | Merges only if a fast-forward is genuinely possible; refuses loudly otherwise |
| `git cat-file -p HEAD \| grep parent` | Shows HEAD's parent commit(s) — one line means fast-forward or squash, two means a real merge |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git merge <branch>` didn't create a commit | This was a fast-forward — expected behavior, not a failure | Use `git merge --no-ff <branch>` if a merge commit was actually wanted |
| `git merge --ff-only` refuses with "Not possible to fast-forward" | Genuine divergence exists — this is the intended behavior | Use `git merge --no-ff` for a real merge commit, or `git rebase` (later demo) if a linear history is required |
| `git merge --squash` didn't actually commit anything | This is correct — squash always stops at staging, by design | Run `git commit` yourself afterward |
| Can't tell if a commit came from a merge or a squash | Both can look identical in `git log --oneline` | Check parent count: `git cat-file -p <hash> \| grep parent` — one line means fast-forward or squash, two means a real merge |
| `git revert <merge>` fails with "is a merge but no -m option was given" | A merge commit has two parents, so Git cannot tell which side to undo | `git revert -m 1 <merge>` keeps the first parent's side (usually `main`) and undoes what the other parent brought in |
| Merge output says "Merge made by the 'ort' strategy" and this looks unfamiliar | `ort` replaced `recursive` as Git's default strategy in 2.34 | Not an error — this is expected, current output |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/13-merging-deep-dive/src/break-fix
cd ~/git-mastery-labs/13-merging-deep-dive/src/break-fix
git init -b main
git config user.name demoit
git config user.email demoit@lab.local

echo "base" > app.js
git add -A
git commit -m "base commit"
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — expected a merge commit, got none
git switch -c feature/a
echo "a" >> app.js
git add -A
git commit -m "feature a work"
git switch main
git merge feature/a

# Command 2 — assumed --ff-only always fails on any merge
git switch -c feature/b
echo "b" >> app.js
git add -A
git commit -m "feature b work"
git switch main
git merge --ff-only feature/b

# Command 3 — squash merge, forgot the follow-up commit
git switch -c feature/c
echo "c1" >> app.js
git add -A
git commit -m "wip c1"
git switch main
git merge --squash feature/c
git log --oneline

# Command 4 — tried to --ff-only merge genuinely divergent branches
# (first finish Command 3's squash, or its staged change leaks into feature/d)
git commit -m "squash c"
git switch -c feature/d
echo "d" >> app.js
git add -A
git commit -m "feature d work"
git switch main
echo "unrelated" >> README.md
git add -A
git commit -m "unrelated main work"
git merge --ff-only feature/d
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — expected a merge commit, `git merge` produced none**

Not a bug — `main` was a direct ancestor of `feature/a`, so this
fast-forwarded by default, exactly as covered in this demo. `git log
--oneline` shows a single linear history with no merge commit.

The alternative, if a merge commit had been the goal: run
`git merge --no-ff feature/a` from the start — there's nothing to undo,
since nothing went wrong.

---

**Error 2 — assumed `--ff-only` always fails**

This succeeds, not fails — `main` and `feature/b` have not diverged
(`main` never moved after `feature/b` was created), so a fast-forward
genuinely is possible, and `--ff-only` behaves identically to a plain
merge in this case. `--ff-only` only refuses when a real fast-forward
isn't possible — it doesn't refuse merges in general.

---

**Error 3 — squash merge with no follow-up commit**

`git log --oneline` after the squash still shows the pre-merge history
only — `git status -s` would show `M app.js` staged. This is not a bug;
`--squash` always stops at staging by design, as Try it 5 shows.

Fix: `git commit -m "<message>"` to actually finalize it.

---

**Error 4 — `--ff-only` on genuinely divergent branches**

Git returns:
```
hint: Diverging branches can't be fast-forwarded, you need to either:
hint:
hint: 	git merge --no-ff
hint:
hint: or:
hint:
hint: 	git rebase
hint:
hint: Disable this message with "git config set advice.diverging false"
fatal: Not possible to fast-forward, aborting.
```

Correct, intended behavior — `main` picked up its own commit after
`feature/d` diverged, so no fast-forward is possible. This is exactly
what `--ff-only` is for: refusing rather than silently falling back to
a real merge.

Fix: use `git merge --no-ff feature/d` if a merge commit is acceptable,
or `git rebase` (a later demo) if linear history is required.

</details>

---

## Interview Prep

**Q1. A colleague says "fast-forward merges are always better because they don't create extra commits." Do you agree?**
Not unconditionally — it's a real trade-off, not a strict improvement. A fast-forward is simpler and keeps history linear, but it also erases any record that a branch existed at all; the history reads exactly as if the work had been committed directly on the target branch the whole time. For short-lived, single-purpose branches that's often fine and even preferable. For longer-running feature branches, teams often prefer `--no-ff` specifically so the history preserves "this was a distinct unit of work merged at this point" — which matters for later questions like "when did this feature actually land" or reverting an entire feature as one unit. Neither is universally correct; it depends on what the team wants their history to communicate.

**Q2. What's the practical difference between `--squash` and a real merge, in terms of what ends up in the repository's history?**
A real merge (fast-forward or 3-way) preserves the source branch's actual commits and, in the 3-way case, records the merge itself as a two-parent commit — the full shape of what happened is recoverable from history. `--squash` combines the branch's changes into a single, ordinary, one-parent commit with zero record that a merge or a separate branch was ever involved — as Try it 5 shows, the resulting commit is structurally indistinguishable from any regular commit. The practical effect: `git log` on a squash-merged repository shows clean, single-commit-per-feature history, at the cost of losing the individual incremental commits and the explicit merge relationship entirely.

**Q3. Why would a team enforce `--ff-only` as a policy on their main branch?**
To make linear history a guarantee rather than a convention people might forget to follow. Without `--ff-only`, an ordinary `git merge` will silently create a merge commit the moment any divergence exists — which might be an accident (someone else merged something in the meantime) rather than a deliberate choice. `--ff-only` converts that silent fallback into a loud, immediate failure, shown by the real refusal message in Try it 6, forcing a deliberate decision (rebase first, or explicitly allow a merge commit) rather than letting history accumulate merge commits by default.

**Q4. What does "Merge made by the 'ort' strategy" in real merge output actually tell you, and why might someone be confused seeing it for the first time?**
It's confirming which merge strategy algorithm Git used to combine the two histories — `ort` has been Git's default since version 2.34 (2021), replacing the previously-default `recursive` strategy. Someone confused by it has likely learned Git from material written before that change, where `recursive` was the name they'd expect to see. Functionally, for the vast majority of everyday merges, this distinction doesn't change what you need to do — it's worth recognizing mainly so unfamiliar terminology in real merge output doesn't read as an error or something unusual happening.

---

## What's Next

**Next: Demo 14 — Conflict Resolution: Real Scenarios.**
Demo 14 covers what actually triggers a conflict — both sides touching
the same lines — along with conflict markers and the index's stage
1/2/3 during an unresolved merge, VS Code's conflict resolution UI and
`git mergetool`, five real conflict patterns, and GitLens's AI-assisted
conflict resolution, now fully hands-on after being introduced
conceptually in Demo 12c.

Following that: **Demo 15 — Rebasing**, then **Demo 16 — Cherry-Pick &
Bisect**.

---

## References

| Topic | Resource |
|---|---|
| git-merge documentation | https://git-scm.com/docs/git-merge |
| git-merge-base documentation | https://git-scm.com/docs/git-merge-base |
| Merge strategies (`ort` and others) | https://git-scm.com/docs/merge-strategies |
| Pro Git — Basic Branching and Merging | https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging |

---

## Appendix — Anki Cards

**13-merging-deep-dive-anki.csv:**

```
#deck:git-mastery-labs::Section 4 - Merging, Rebasing & Conflict Resolution::13-merging-deep-dive
#separator:Comma
#columns:Front,Back,Tags
"What single question does every git merge answer first, before deciding how to proceed?","Is the target branch already an ancestor of the branch being merged in? This is exactly the ancestry test from git merge-base --is-ancestor (Demo 10). Yes means a fast-forward is possible; no means a real 3-way merge is required. Every merge flag changes what happens on one side of this same fork, not the underlying question.","demo13 merge ancestry merge-base"
"Does a fast-forward merge create a new commit? How many parents does the resulting HEAD have?","No new commit — the branch pointer simply moves forward. The resulting HEAD has exactly one parent, structurally indistinguishable from having committed directly on that branch the whole time.","demo13 fast-forward no-new-commit"
"What does git merge --no-ff do differently from a plain git merge when a fast-forward is possible?","It forces a real merge commit with two parents anyway, even though a fast-forward would otherwise happen with none. This preserves the fact that a separate branch existed and was merged, at the cost of an extra commit in the history.","demo13 no-ff merge-commit"
"git merge --squash was run, then git status shows staged changes. What is missing, and is this a bug?","Not a bug — --squash always stops at staging by design. It stages the combined diff of everything on the branch but creates no commit and no merge metadata. A separate git commit is required to actually finalize it, and that commit will have exactly ONE parent — no record that a merge happened.","demo13 squash no-commit by-design"
"After a squash merge and a follow-up commit, how many parents does the resulting commit have, and what does this mean for the source branch's individual commits?","Exactly one parent — structurally identical to any ordinary commit. The source branch's individual commits (even multiple 'wip' commits) are nowhere in the resulting history; only their combined final content is present, with zero record that they ever existed as separate commits or that a branch was involved.","demo13 squash parent-count history"
"git merge --ff-only fails with 'Not possible to fast-forward, aborting.' What triggered this, and is it a bug?","Not a bug — this is --ff-only's entire purpose. The target branch has genuinely diverged (picked up its own commit since the source branch was created), so a fast-forward isn't possible. --ff-only refuses rather than silently falling back to a real merge, exactly as designed.","demo13 ff-only refusal divergence"
"Two branches diverged and each modified a DIFFERENT function in the same file. What happens on a default git merge?","A genuine 3-way merge succeeds automatically with no conflict, since the changes don't touch the same lines. Git computes the diff each side made since the common ancestor (found the same way git merge-base does) and combines both sets of changes into a new two-parent merge commit.","demo13 three-way-merge no-conflict auto-combine"
"After git merge feature/ff fast-forwards main, what do git branch --merged and git branch --no-merged print on main?","--merged lists feature/ff and main (every branch whose tip is already an ancestor of the current branch); --no-merged prints nothing. Before the merge, --no-merged would have listed feature/ff.","demo13 merge branch-merged"
"What is Git's current default merge strategy, and what did it replace?","'ort', the default since Git 2.34 (2021; it was added in 2.33) — replacing the previously-default 'recursive' strategy. Every real merge's output in the demo includes the line 'Merge made by the ort strategy.' Older material referencing 'recursive' as the default describes a prior Git version; recursive still exists as an option but is no longer default.","demo13 ort-strategy recursive default-changed"
"During Demo 13's Break-Fix, git merge --ff-only succeeded on a branch that had NOT diverged from main. Does --ff-only always fail?","No — --ff-only only refuses when a real fast-forward genuinely isn't possible. Here main and the feature branch hadn't diverged, so --ff-only behaved identically to a plain merge and succeeded; it doesn't refuse merges in general.","demo13 ff-only break-fix misconception"
"Why does git revert on a merge commit fail with 'is a merge but no -m option was given', and what fixes it?","A merge commit has two parents, so 'the change it made' depends on which parent is compared against. git revert -m 1 <merge> keeps the first parent's (mainline) side and undoes what the other parent brought in; the revert is a new commit and the merge stays in history.","demo13 merge revert -m"
```

---

## Appendix — Quiz

**13-merging-deep-dive-quiz.md:**

````markdown
# Quiz — Demo 13: Merging Deep Dive — All Merge Types

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 14.

---

**Q1.** What question does `git merge` answer first, before deciding
whether to fast-forward or create a merge commit?

- A) Which branch has more commits
- B) Whether the target branch is already an ancestor of the branch being merged in
- C) Whether the working directory is clean
- D) Whether the remote is reachable

<details>
<summary>Answer</summary>

**B** — the exact ancestry test from `git merge-base --is-ancestor`
(Demo 10). This determines whether a fast-forward is even possible.

</details>

---

**Q2.** A fast-forward merge just happened. How many parents does the
resulting `HEAD` commit have?

- A) One
- B) Zero
- C) Two
- D) It varies

<details>
<summary>Answer</summary>

**A** — no new commit is created at all; the branch pointer simply
moves to the existing commit, which has whatever parent count it
already had (one, in the normal case).

</details>

---

**Q3.** What does `--no-ff` change about a merge that would otherwise
fast-forward?

- A) Nothing — it's a no-op in that case
- B) It refuses to merge at all
- C) It forces a real merge commit with two parents, even though a fast-forward was possible
- D) It squashes the changes instead

<details>
<summary>Answer</summary>

**C** — Try it 3 shows the resulting commit has two parent lines, unlike
the single-parent result a plain fast-forward would have produced. That second
parent is also why `git revert` on this merge needs `-m` (Try it 3, Task 4).

</details>

---

**Q4.** `git merge --squash <branch>` was just run. What is true
immediately afterward?

- A) A new commit exists with two parents
- B) Changes are staged, but no commit has been made yet
- C) The merge failed silently
- D) The source branch was deleted

<details>
<summary>Answer</summary>

**B** — `--squash` always stops at staging, by design. A separate
`git commit` is required to finalize it.

</details>

---

**Q5.** After finishing a squash merge with a follow-up commit, how many
parents does that commit have?

- A) Two — one for each branch
- B) Zero
- C) It depends on how many commits were on the squashed branch
- D) One — structurally identical to an ordinary commit

<details>
<summary>Answer</summary>

**D** — shown by `git cat-file -p HEAD | grep parent` in Try it 5: exactly one
parent line, with no record that a merge or separate branch was involved.

</details>

---

**Q6.** `git merge --ff-only <branch>` fails with "Not possible to
fast-forward, aborting." What does this indicate?

- A) The branches have genuinely diverged, and this is the correct, intended refusal
- B) A bug in Git
- C) The branch doesn't exist
- D) There are uncommitted changes

<details>
<summary>Answer</summary>

**A** — this is `--ff-only`'s entire purpose: refuse rather than
silently create a merge commit when a real fast-forward isn't possible.

</details>

---

**Q7.** Two branches each modified a different function in the same
file since diverging. What happens on a default `git merge`?

- A) A conflict, requiring manual resolution
- B) The merge is refused
- C) A real 3-way merge succeeds automatically, combining both changes
- D) Only one branch's change survives

<details>
<summary>Answer</summary>

**C** — Try it 4: since the changes don't touch the same lines,
Git combines both automatically into a two-parent merge commit with no
conflict.

</details>

---

**Q8.** What is Git's current default merge strategy, visible in real
merge output as "Merge made by the '___' strategy"?

- A) recursive
- B) resolve
- C) octopus
- D) ort

<details>
<summary>Answer</summary>

**D** — `ort`, the default since Git 2.34 (2021; added in 2.33), replacing the
previously-default `recursive` strategy.

</details>

---

**Q9.** `git merge feature/ff` just fast-forwarded `main`. On `main`, what
does `git branch --merged` list?

- A) Only `main`
- B) Nothing
- C) Both `feature/ff` and `main`
- D) Only `feature/ff`

<details>
<summary>Answer</summary>

**C** — `--merged` lists every branch whose tip is already an ancestor of
the current branch, and after a fast-forward that includes `feature/ff`
(Try it 2, Task 3). `--no-merged` would print nothing.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import Anki cards, move to Demo 14 |
| 80–99% (8/9) | Review the wrong answers, then proceed |
| 60–79% (6–7/9) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/9) | Re-read this demo and redo the walkthrough before proceeding |
````