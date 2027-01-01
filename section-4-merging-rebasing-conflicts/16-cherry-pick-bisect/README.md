# Demo 16 — Cherry-pick & Bisect

## Overview

Section 4 has covered whole-history operations — merging entire
branches (Demo 13), resolving whatever conflicts result (Demo 14),
replaying an entire branch's commits (Demo 15). This closing demo
covers two more surgical tools: taking exactly *one* commit's changes
without the rest of its branch, and finding exactly *one* commit
responsible for a bug out of potentially hundreds.

Both tools reuse mechanisms you already understand. Cherry-pick uses
the identical replay mechanism from Demo 15's rebase — just for a
single commit instead of a whole branch. Bisect uses the identical
reachability model from Demo 10 — walking history efficiently instead
of linearly.

> **Back to the object model:** a cherry-pick writes a new commit with the same change and a new hash, because a commit's hash covers its parent and committer as well as its content. The commit fields are in Demo 05 (Part 1); author versus committer is in Demo 05 (Part 3).

**What this demo covers:**

- `git cherry-pick <hash>` — applying one commit's changes onto the
  current branch, keeping the original author while updating the
  committer
- `git cherry-pick <range>` — applying several commits in one operation
- Cherry-pick conflicts — the same `--continue`/`--skip`/`--abort`
  triad as rebase (Demo 15); `git revert`, cherry-pick's inverse, stops
  and resumes with the same three words
- `git bisect` — manual, step-by-step binary search through history
- `git bisect run` — the same search, fully automated with a pass/fail
  script
- **Applying bisect to a real, documented regression** in the public
  `sindresorhus/ky` repository — the same repo used for the walkthroughs
  in Demos 12a–12c — where the synthetic 10-commit demo repo becomes a
  history of real size and real complexity (50 commits between two
  release tags)

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 15 complete | Rebase's replay mechanism, conflict resolution | You can explain why a rebased commit gets a new hash |
| Demo 10 complete | Reachability, ancestry | You can explain what `git merge-base` computes |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |
| Internet connection, Node.js 22+ and `tsc`, for Part 4 | Try it 6 clones the real, public `sindresorhus/ky` repository (as Demos 12a–12c do), builds it from its TypeScript source and runs it | `node --version`, `tsc --version`, you can reach github.com |

> Demo 16 uses its own isolated repository — `src/taskflow-history/` —
> for the Part 3 walkthrough. The Try it units build their own throwaway
> repositories in `src/try-it/`; Try it 6 (Part 4) clones the real
> `sindresorhus/ky` repository there.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git cherry-pick <hash>` | Replays a single commit's diff onto the current branch — same replay mechanism as rebase, applied to one commit |
| Author vs. committer on a cherry-pick | The original author's identity and date are preserved; the committer becomes whoever performs the pick, at the current time |
| `git cherry-pick <A>^..<B>` | Applies a range of commits, in order, in one operation |
| Cherry-pick conflicts | Identical `--continue` / `--skip` / `--abort` triad as `git rebase` (Demo 15) |
| `git revert` conflicts | Reverting an older commit that later commits changed stops with the same hints and the same three exits (Try it 3, Tasks 5–6) |
| `git bisect` (manual) | Binary search through history — each step halves the remaining candidates, converging in roughly `log2(N)` steps instead of `N` |
| `git bisect run <script>` | The identical search, fully automated — the script's exit code drives every step (0 = good, 1–127 = bad except 125 = skip, above 127 aborts) |
| Bisect at real scale | Why `log2(N)` savings become the actual point once `N` is in the hundreds or thousands, not just a mathematical curiosity from a 10-commit demo |

---

## Directory Structure

```
16-cherry-pick-bisect/
├── README.md                              # this file
├── 16-cherry-pick-bisect-anki.csv         # Anki flashcard deck
├── 16-cherry-pick-bisect-quiz.md          # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── taskflow-history/                  # walkthrough repo (Part 3)
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow-history/
src/break-fix/
```

> Part 4's clone of `sindresorhus/ky` lives inside `src/try-it/` too, so the
> single `src/try-it/` line above covers it.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 15.*

1. Does a rebased commit keep its original hash? What pattern does this
   match from Demo 08?
2. What are the three ways to exit a rebase conflict?
3. What does `git rebase --onto main feature-base feature-topic` do to
   `feature-base`'s own commit?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** No — every replayed commit gets a new hash, even with identical
content. Same "new object, new hash" pattern as Demo 08's `amend`.

**2.** `git rebase --continue` (after resolving), `git rebase --skip`
(drop the current commit, move on), `git rebase --abort` (cancel
entirely, return to the exact pre-rebase state).

**3.** It's excluded entirely — genuinely absent from the resulting
branch, not just left out of that particular operation.

</details>

---

## Part 1 — Two Surgical Tools, Two Mechanisms You Already Know

```
┌─────────────────────────────────────────────────────────────────────────┐
│  CHERRY-PICK = REBASE'S REPLAY MECHANISM, FOR ONE COMMIT                │
│                                                                         │
│  git rebase main         replays EVERY commit unique to this branch     │
│  git cherry-pick <hash>  replays exactly ONE commit, from anywhere      │
│                          reachable — same replay, new hash. The original│
│                          commit is not replaced: it stays on its own    │
│                          branch, untouched                              │
│                                                                         │
│  BISECT = REACHABILITY (DEMO 10), SEARCHED EFFICIENTLY                  │
│                                                                         │
│  Linear search: check commit 1, 2, 3, ... N — up to N steps             │
│  Bisect:        check the MIDDLE of the remaining range each time —     │
│                  roughly log2(N) steps, converging fast even across     │
│                  hundreds of commits                                    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Part 2 — Command Introductions

### Command introduction — `git cherry-pick`

```
NAME
  git cherry-pick <commit> — apply one commit's changes onto the
                              current branch

SYNTAX
  git cherry-pick <hash>          apply a single commit
  git cherry-pick <A>^..<B>       apply a range, in order
  git cherry-pick --continue      resume after resolving a conflict
  git cherry-pick --skip          skip the current commit
  git cherry-pick --abort         cancel, return to the pre-pick state

OPTIONS
  --no-edit   with --continue: keep the message Git prepared instead of
              opening your editor (used in Try it 3)
  Not used in this demo — see `git cherry-pick --help`: `-n`/`--no-commit`
  (stage without committing) and `-x` (append a "cherry picked from"
  trailer).

WHY
  A specific fix or feature exists on one branch, but is needed on
  another WITHOUT bringing along everything else that branch has —
  merging or rebasing the whole branch would include unrelated work.

PRECONDITION
  # Requires: the target commit to be reachable from somewhere (any
  #   branch, or even a hash you have written down)
  # Can conflict, exactly like a merge or rebase, if the current
  #   branch has diverged incompatibly since the common history

SCENARIOS
  Backporting a single, already-tested bug fix from a release branch
  onto an older maintained release branch, without pulling in
  unrelated feature work that also landed since the fix. Grabbing one
  teammate's fix from their in-progress feature branch to unblock your
  own work, before their branch is ready to merge as a whole.

WHAT IT DOES
  Computes the target commit's diff (relative to its own parent), then
  applies that diff onto the current branch's tip as a brand new
  commit. The AUTHOR identity and original author date are preserved
  from the source commit; the COMMITTER identity and date are set to
  whoever runs the cherry-pick, right now — this is how you can tell,
  looking at a commit later, both who originally wrote something and
  who brought it into this branch.
```

Try it 1 shows a single cherry-pick, with an author and a committer who are different people:

> **Try it 1 — cherry-pick one commit: author and committer** · about 8 minutes
>
> `hotfix` holds one commit, "Fix critical bug", written by someone else
> ("Original Author"). `main` has its own unrelated commit and is checked
> out. You are `tryit`, the person who will do the pick. `git log
> --format=fuller` shows author and committer side by side.
> `GIT_COMMITTER_DATE` fixes the time of the pick; without it, Git uses the
> moment you run the command. The setup commits use fixed dates, so the
> output is the same for everyone. `<h1>`, `<h2>` stand for hashes (yours
> differ): the same label means the same commit. A terminal also prints branch
> and tag names in parentheses after some hashes in `git log` output, for
> example `(HEAD -> main)`; the output here shows them only where the command
> has `--decorate`.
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
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c hotfix
> echo "critical fix" >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'Fix critical bug' \
>   --author='Original Author <original@lab.local>'
> git switch -q main
> echo "unrelated" > readme.md
> git add readme.md
> at 2024-01-10T10:02:00+0000 git commit -q -m 'Unrelated main progress'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --graph --all --decorate
> # * <h1> (HEAD -> main) Unrelated main progress
> # | * <h2> (hotfix) Fix critical bug
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — see who wrote the hotfix**
>
> ```bash
> git log -n 1 --format=fuller hotfix
> # commit <h2>
> # Author:     Original Author <original@lab.local>
> # AuthorDate: Wed Jan 10 10:01:00 2024 +0000
> # Commit:     tryit <tryit@lab.local>
> # CommitDate: Wed Jan 10 10:01:00 2024 +0000
> #
> #     Fix critical bug
> ```
>
> *Shows:* author and committer are different people here: "Original Author"
> wrote the change, `tryit` made the commit object on `hotfix`.
>
> **Task 2 — pick it onto `main`**
>
> ```bash
> GIT_COMMITTER_DATE=2024-02-01T09:00:00+0000 git cherry-pick hotfix
> # [main <h4>] Fix critical bug
> #  Author: Original Author <original@lab.local>
> #  Date: Wed Jan 10 10:01:00 2024 +0000
> #  1 file changed, 1 insertion(+)
> git log -n 1 --format=fuller
> # commit <h4>
> # Author:     Original Author <original@lab.local>
> # AuthorDate: Wed Jan 10 10:01:00 2024 +0000
> # Commit:     tryit <tryit@lab.local>
> # CommitDate: Thu Feb 1 09:00:00 2024 +0000
> #
> #     Fix critical bug
> git log --oneline --graph --all --decorate
> # * <h4> (HEAD -> main) Fix critical bug
> # * <h1> Unrelated main progress
> # | * <h2> (hotfix) Fix critical bug
> # |/
> # * <h3> Initial project structure
> ```
>
> *Shows:* the pick made a new commit on `main` with a new hash, and
> `hotfix` is untouched, so the same change now exists as two commits. The
> `Author:` and `AuthorDate:` lines are exactly the original's: the person
> and the time of the original work. `Commit:` and `CommitDate:` are whoever
> ran the pick (you) and when (here, the fixed time).
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

Try it 2 picks a range, applied in order:

> **Try it 2 — cherry-pick a range: the caret decides** · about 8 minutes
>
> `feature` has three commits, "Step 1" to "Step 3", each adding a line to
> `app.js`; the tags `step1` and `step3` mark the ends of the range you
> want. `main` has an unrelated commit and is checked out. The setup commits
> use fixed dates, so the output is the same for everyone. `<h1>`, `<h2>`
> stand for hashes (yours differ): the same label means the same commit. A
> terminal also prints branch and tag names in parentheses after some hashes
> in `git log` output, for example `(HEAD -> main)`; the output here shows
> them only where the command has `--decorate`.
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
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c feature
> echo step1 >> app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'Step 1'
> git tag step1
> echo step2 >> app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am 'Step 2'
> git tag step2
> echo step3 >> app.js
> at 2024-01-10T10:03:00+0000 git commit -q -am 'Step 3'
> git tag step3
> git switch -q main
> echo "unrelated" > readme.md
> git add readme.md
> at 2024-01-10T10:04:00+0000 git commit -q -m 'Unrelated main progress'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --graph --all --decorate
> # * <h1> (HEAD -> main) Unrelated main progress
> # | * <h2> (tag: step3, feature) Step 3
> # | * <h3> (tag: step2) Step 2
> # | * <h4> (tag: step1) Step 1
> # |/
> # * <h5> Initial project structure
> ```
>
> **Task 1 — range without the caret**
>
> ```bash
> git cherry-pick step1..step3
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # error: could not apply <h3>... Step 2
> # hint: After resolving the conflicts, mark them with
> # hint: "git add/rm <pathspec>", then run
> # hint: "git cherry-pick --continue".
> # hint: You can instead skip this commit with "git cherry-pick --skip".
> # hint: To abort and get back to the state before "git cherry-pick",
> # hint: run "git cherry-pick --abort".
> # hint: Disable this message with "git config set advice.mergeConflict false"
> git status -sb
> # ## main
> # UU app.js
> ```
>
> *Shows:* `step1..step3` means "reachable from `step3` but not from
> `step1`": that leaves out "Step 1" itself, so the pick starts with "Step
> 2", whose change was written on top of the "step1" line. That line is
> missing on `main`, so the pick conflicts. `git status -sb` shows `"UU"`,
> the file is unmerged (Demo 14).
>
> **Task 2 — back out**
>
> ```bash
> git cherry-pick --abort
> git log --oneline
> # <h1> Unrelated main progress
> # <h5> Initial project structure
> ```
>
> *Shows:* `--abort` cancels the whole pick and leaves `main` exactly as it
> was.
>
> **Task 3 — range with the caret**
>
> ```bash
> git cherry-pick step1^..step3
> # [main <h6>] Step 1
> #  Date: Wed Jan 10 10:01:00 2024 +0000
> #  1 file changed, 1 insertion(+)
> # [main <h7>] Step 2
> #  Date: Wed Jan 10 10:02:00 2024 +0000
> #  1 file changed, 1 insertion(+)
> # [main <h8>] Step 3
> #  Date: Wed Jan 10 10:03:00 2024 +0000
> #  1 file changed, 1 insertion(+)
> git log --oneline
> # <h8> Step 3
> # <h7> Step 2
> # <h6> Step 1
> # <h1> Unrelated main progress
> # <h5> Initial project structure
> ```
>
> *Shows:* `step1^` is the parent of "Step 1", so the range now starts at
> "Step 1" and includes it. Three separate new commits were made, in their
> original order.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Cherry-pick conflicts

Try it 3 leaves one conflict three ways, the same triad as Demo 15's rebase:

> **Try it 3 — a cherry-pick conflict: abort, skip, continue** · about 14 minutes
>
> `hotfix` and `main` each rewrote the only line of `app.js` differently, so
> picking the hotfix onto `main` conflicts. The lab leaves the conflict
> three ways, starting over each time. The setup commits use fixed dates, so
> the output is the same for everyone. `<h1>`, `<h2>` stand for hashes
> (yours differ): the same label means the same commit. A terminal also prints
> branch and tag names in parentheses after some hashes in `git log` output,
> for example `(HEAD -> main)`; the output here shows them only where the
> command has `--decorate`. Tasks 5 and 6 add `git revert`, which stops the
> same way.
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
> echo base > app.js
> git add app.js
> at 2024-01-10T10:00:00+0000 git commit -q -m 'Initial project structure'
> git switch -q -c hotfix
> echo "fix: validate input" > app.js
> at 2024-01-10T10:01:00+0000 git commit -q -am 'Fix input validation'
> git switch -q main
> echo "main: refactor" > app.js
> at 2024-01-10T10:02:00+0000 git commit -q -am 'Refactor app.js'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --graph --all --decorate
> # * <h1> (HEAD -> main) Refactor app.js
> # | * <h2> (hotfix) Fix input validation
> # |/
> # * <h3> Initial project structure
> ```
>
> **Task 1 — pick and look at the conflict**
>
> ```bash
> git cherry-pick hotfix
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # error: could not apply <h2>... Fix input validation
> # hint: After resolving the conflicts, mark them with
> # hint: "git add/rm <pathspec>", then run
> # hint: "git cherry-pick --continue".
> # hint: You can instead skip this commit with "git cherry-pick --skip".
> # hint: To abort and get back to the state before "git cherry-pick",
> # hint: run "git cherry-pick --abort".
> # hint: Disable this message with "git config set advice.mergeConflict false"
> git status -sb
> # ## main
> # UU app.js
> cat app.js
> # <<<<<<< HEAD
> # main: refactor
> # =======
> # fix: validate input
> # >>>>>>> <h2> (Fix input validation)
> ```
>
> *Shows:* same markers as Demo 14, and the same three exits as a rebase
> (Demo 15), named in Git's hints: `--continue`, `--skip` and `--abort`. Git
> does not make a commit: the pick is paused.
>
> **Task 2 — get out with `--abort`**
>
> ```bash
> git cherry-pick --abort
> git status -sb
> # ## main
> ```
>
> *Shows:* back to a clean `main`: nothing is left of the pick.
>
> **Task 3 — give up on that commit with `--skip`**
>
> ```bash
> git cherry-pick hotfix > /dev/null 2>&1
> git cherry-pick --skip
> git status -sb
> # ## main
> git log --oneline
> # <h1> Refactor app.js
> # <h3> Initial project structure
> ```
>
> *Shows:* the first command repeats the conflict (its output is hidden).
> `--skip` drops the commit being applied and ends the pick: `main` has no
> new commit. With one commit, the result looks like `--abort`; inside a
> range, `--skip` would carry on with the next commit.
>
> **Task 4 — resolve and continue**
>
> ```bash
> git cherry-pick hotfix > /dev/null 2>&1
> printf '%s\n' "fix: validate input" "main: refactor" > app.js
> git add app.js
> git cherry-pick --continue --no-edit
> # [main <h4>] Fix input validation
> #  Date: Wed Jan 10 10:01:00 2024 +0000
> #  1 file changed, 1 insertion(+)
> git log --oneline
> # <h4> Fix input validation
> # <h1> Refactor app.js
> # <h3> Initial project structure
> ```
>
> *Shows:* the conflict again, resolved by writing the file you want, then
> `git add` and `git cherry-pick --continue`. `--no-edit` keeps the commit
> message the pick prepared; without it your editor opens on it.
>
> **Task 5 — `git revert` stops the same way**
>
> ```bash
> git revert HEAD~1
> # Auto-merging app.js
> # CONFLICT (content): Merge conflict in app.js
> # error: could not revert <h1>... Refactor app.js
> # hint: After resolving the conflicts, mark them with
> # hint: "git add/rm <pathspec>", then run
> # hint: "git revert --continue".
> # hint: You can instead skip this commit with "git revert --skip".
> # hint: To abort and get back to the state before "git revert",
> # hint: run "git revert --abort".
> # hint: Disable this message with "git config set advice.mergeConflict false"
> git status -sb
> # ## main
> # UU app.js
> cat app.js
> # <<<<<<< HEAD
> # fix: validate input
> # main: refactor
> # =======
> # base
> # >>>>>>> parent of <h1> (Refactor app.js)
> ```
>
> *Shows:* `git revert` applies the opposite of a commit's change, with the
> same machinery as a cherry-pick. `HEAD~1` is "Refactor app.js", which the
> fix on top of it has since built on, so undoing it conflicts. The hints,
> the markers and the pause (no commit is made) are the cherry-pick ones, with
> `revert` in place of `cherry-pick`.
>
> **Task 6 — leave the revert three ways**
>
> ```bash
> git revert --abort
> git status -sb
> # ## main
> git revert HEAD~1 > /dev/null 2>&1
> git revert --skip
> git status -sb
> # ## main
> git revert HEAD~1 > /dev/null 2>&1
> echo base > app.js
> git add app.js
> git revert --continue --no-edit > /dev/null
> git log --oneline
> # <h5> Revert "Refactor app.js"
> # <h4> Fix input validation
> # <h1> Refactor app.js
> # <h3> Initial project structure
> ```
>
> *Shows:* the same three exits as before. `--abort` leaves a clean `main`;
> `--skip` drops the commit being reverted; after you write the file you want
> (here the original line, which is what the revert intended) and `git add`
> it, `--continue --no-edit` makes the revert commit on top of the history.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Same three-way triad as rebase, different command prefix.**
> `--continue`, `--skip`, `--abort` all exist here too — cherry-pick is
> built on the same replay-and-possibly-conflict mechanism as rebase,
> just scoped to one commit at a time. `git revert` runs on the same
> machinery, so it stops and resumes with the same three words (Try it 3,
> Tasks 5–6).

---

### Command introduction — `git bisect` (manual)

```
NAME
  git bisect — binary search through history to find a specific commit

SYNTAX
  git bisect start                start a bisect session
  git bisect bad [<commit>]       mark a commit as exhibiting the bug
                                    (defaults to HEAD)
  git bisect good <commit>        mark a commit as known NOT to have it
  git bisect good / git bisect bad   (during the session) — answer for
                                       whichever commit was just checked out
  git bisect reset                end the session, return to your
                                    original branch

OPTIONS
  none beyond the bad/good/reset subcommands already shown in SYNTAX.

WHY
  Linearly checking every commit to find which one introduced a bug
  takes up to N steps for N commits. Bisect exploits the fact that
  "buggy" and "not buggy" partition history into two contiguous
  regions (assuming the bug wasn't fixed and reintroduced) — the same
  way binary search beats linear search on any sorted data.

PRECONDITION
  # Requires: git bisect start first, then at least one 'bad' and one
  #   'good' commit before Git can compute a midpoint — until both
  #   exist, bisect reports "waiting for 'good' commit(s)" (Break-Fix
  #   Error 3 shows the exact message).

SCENARIOS
  A regression was reported against the current release, and it isn't
  obvious which of the dozens of commits since the last known-good
  release introduced it. A test that passed last week now fails, and
  the fastest way to find the responsible commit is narrowing the
  range in half repeatedly rather than reading every diff in order.

WHAT IT DOES
  Once given one known-good and one known-bad commit, checks out the
  commit roughly halfway between them. You test it and report "good" or
  "bad." Bisect halves the remaining range again based on your answer,
  repeating until exactly one commit remains — the first bad one.
```

Try it 4 finds a bug planted at commit 7 of a 10-commit history, in 3 test steps instead of checking all 10:

> **Try it 4 — manual bisect: find the commit that broke `add`** · about 10 minutes
>
> A 10-commit history. `calc.sh` defines `add`; "commit 7" quietly changed
> `+` into `-`, and every later commit kept the bug. Nothing says which
> commit did it, so you will find it by testing. The test is the one-line
> command `sh -c '. ./calc.sh; add 5 3'`: it prints 8 when `add` is right
> and 2 when it is broken. The setup commits use fixed dates, so the output
> is the same for everyone. `<h1>`, `<h2>` stand for hashes (yours differ):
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
> echo 'add() { echo $(($1 + $2)); }' > calc.sh
> echo "note 1" > notes.txt
> git add calc.sh notes.txt
> at 2024-01-10T10:00:00+0000 git commit -q -m 'commit 1: add function'
> for i in 2 3 4 5 6; do
>   echo "note $i" >> notes.txt
>   d=2024-01-10T10:0$((i-1)):00+0000
>   at $d git commit -q -am "commit $i: harmless change"
> done
> echo 'add() { echo $(($1 - $2)); }' > calc.sh
> at 2024-01-10T10:06:00+0000 git commit -q -am \
>   'commit 7: harmless-looking refactor'
> for i in 8 9 10; do
>   echo "note $i" >> notes.txt
>   d=2024-01-10T10:0$((i-1)):00+0000
>   at $d git commit -q -am "commit $i: harmless change"
> done
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline
> # <h1> commit 10: harmless change
> # <h2> commit 9: harmless change
> # <h3> commit 8: harmless change
> # <h4> commit 7: harmless-looking refactor
> # <h5> commit 6: harmless change
> # <h6> commit 5: harmless change
> # <h7> commit 4: harmless change
> # <h8> commit 3: harmless change
> # <h9> commit 2: harmless change
> # <h10> commit 1: add function
> sh -c '. ./calc.sh; add 5 3'
> # 2
> ```
>
> **Task 1 — start, and mark the two ends**
>
> ```bash
> git bisect start
> # status: waiting for both 'good' and 'bad' commits
> git bisect bad HEAD
> # status: waiting for 'good' commit(s), 'bad' commit known
> git bisect good HEAD~9
> # Bisecting: 4 revisions left to test after this (roughly 2 steps)
> # [<h6>] commit 5: harmless change
> ```
>
> *Shows:* `HEAD` is known bad (the baseline test printed 2) and `HEAD~9`,
> "commit 1", is known good. With both, Git checked out a commit about
> halfway between and says how many candidates remain.
>
> **Task 2 — test the commit Git picked**
>
> ```bash
> sh -c '. ./calc.sh; add 5 3'
> # 8
> git bisect good
> # Bisecting: 2 revisions left to test after this (roughly 1 step)
> # [<h4>] commit 7: harmless-looking refactor
> ```
>
> *Shows:* it printed 8, so the bug is not here yet: you answered `good`.
> Everything up to this commit is cleared in one step and Git moved to the
> middle of the rest.
>
> **Task 3 — test again**
>
> ```bash
> sh -c '. ./calc.sh; add 5 3'
> # 2
> git bisect bad
> # Bisecting: 0 revisions left to test after this (roughly 0 steps)
> # [<h5>] commit 6: harmless change
> ```
>
> *Shows:* it printed 2: this commit is bad, so the first bad commit is this
> one or an earlier one in the remaining range.
>
> **Task 4 — the last candidate**
>
> ```bash
> sh -c '. ./calc.sh; add 5 3'
> # 8
> git bisect good
> # <h4> is the first 'bad' commit
> # commit <h4>
> # Author: tryit <tryit@lab.local>
> # Date:   Wed Jan 10 10:06:00 2024 +0000
> #
> #     commit 7: harmless-looking refactor
> #
> #  calc.sh | 2 +-
> #  1 file changed, 1 insertion(+), 1 deletion(-)
> ```
>
> *Shows:* it printed 8, so the commit just after it is the first bad one.
> Git names it and prints its details: three tests for ten commits
> (`log2(10)` is about 3.3).
>
> **Task 5 — end the session**
>
> ```bash
> git bisect reset
> # Previous HEAD position was <h5> commit 6: harmless change
> # Switched to branch 'main'
> git status -sb
> # ## main
> ```
>
> *Shows:* `git bisect reset` returns to the branch you started from. Until
> you run it, the repository stays in the bisect session.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git bisect run` (automated)

```
NAME
  git bisect run <script> — run the identical search fully automatically

SYNTAX
  git bisect start
  git bisect bad HEAD
  git bisect good <known-good-commit>
  git bisect run <script-or-command>

OPTIONS
  none beyond the script or command passed as the argument itself —
  it can be any executable: a shell script, a test runner invocation,
  or a one-line command.

WHY
  Manual bisect still requires a human to test and answer "good" or
  "bad" at every step. If the test can be scripted — a unit test, an
  assertion, anything with a clear pass/fail — the entire search can
  run unattended.

PRECONDITION
  # Same as manual bisect: requires a bad and a good commit set first.
  #   Additionally requires the script to be executable and to give a
  #   reliable, deterministic pass/fail signal — an unreliable script
  #   produces a fast, wrong answer instead of a slow, correct one
  #   (see Interview Prep Q4).

SCENARIOS
  A regression has a clear, scriptable reproduction — an existing unit
  test now fails, or a one-off assertion script can check the buggy
  behavior directly — and running that check by hand at every bisect
  step would be tedious and error-prone across a long history.

WHAT IT DOES
  At each step, runs the given script against the currently checked-out
  commit. Exit code 0 means "good"; 1 to 127 means "bad", except 125,
  which means "cannot test this commit" (skip it); above 127 stops the
  search. Bisect uses that result exactly the way it would use a manual
  git bisect good/bad answer, continuing automatically until converged.
```

Try it 5 finds the same commit in the same history, driven by a script:

> **Try it 5 — automatic bisect: let a script answer** · about 8 minutes
>
> The same 10-commit history. `test_add.sh` (already created for you,
> untracked) exits 0 when `add 5 3` gives 8 and 1 otherwise. `git
> bisect run` uses that exit code in place of your `good` or `bad`. The
> setup commits use fixed dates, so the output is the same for everyone.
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
> echo 'add() { echo $(($1 + $2)); }' > calc.sh
> echo "note 1" > notes.txt
> git add calc.sh notes.txt
> at 2024-01-10T10:00:00+0000 git commit -q -m 'commit 1: add function'
> for i in 2 3 4 5 6; do
>   echo "note $i" >> notes.txt
>   d=2024-01-10T10:0$((i-1)):00+0000
>   at $d git commit -q -am "commit $i: harmless change"
> done
> echo 'add() { echo $(($1 - $2)); }' > calc.sh
> at 2024-01-10T10:06:00+0000 git commit -q -am \
>   'commit 7: harmless-looking refactor'
> for i in 8 9 10; do
>   echo "note $i" >> notes.txt
>   d=2024-01-10T10:0$((i-1)):00+0000
>   at $d git commit -q -am "commit $i: harmless change"
> done
> printf '#!/bin/sh\n. ./calc.sh\ntest "$(add 5 3)" = 8\n' > test_add.sh
> chmod +x test_add.sh
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline
> # <h1> commit 10: harmless change
> # <h2> commit 9: harmless change
> # <h3> commit 8: harmless change
> # <h4> commit 7: harmless-looking refactor
> # <h5> commit 6: harmless change
> # <h6> commit 5: harmless change
> # <h7> commit 4: harmless change
> # <h8> commit 3: harmless change
> # <h9> commit 2: harmless change
> # <h10> commit 1: add function
> ./test_add.sh; echo "exit code: $?"
> # exit code: 1
> ```
>
> **Task 1 — check the script on both ends**
>
> ```bash
> git switch -q --detach HEAD~9
> ./test_add.sh; echo "exit code: $?"
> # exit code: 0
> git switch -q main
> ```
>
> *Shows:* before trusting a script, run it on a commit you know is good: it
> exits 0 there (and 1 on `HEAD`, as the baseline showed). A script that
> gets this wrong gives a fast wrong answer.
>
> **Task 2 — let `bisect run` do the search**
>
> ```bash
> git bisect start
> # status: waiting for both 'good' and 'bad' commits
> git bisect bad HEAD
> # status: waiting for 'good' commit(s), 'bad' commit known
> git bisect good HEAD~9
> # Bisecting: 4 revisions left to test after this (roughly 2 steps)
> # [<h6>] commit 5: harmless change
> git bisect run ./test_add.sh
> # running './test_add.sh'
> # Bisecting: 2 revisions left to test after this (roughly 1 step)
> # [<h4>] commit 7: harmless-looking refactor
> # running './test_add.sh'
> # Bisecting: 0 revisions left to test after this (roughly 0 steps)
> # [<h5>] commit 6: harmless change
> # running './test_add.sh'
> # <h4> is the first 'bad' commit
> # commit <h4>
> # Author: tryit <tryit@lab.local>
> # Date:   Wed Jan 10 10:06:00 2024 +0000
> #
> #     commit 7: harmless-looking refactor
> #
> #  calc.sh | 2 +-
> #  1 file changed, 1 insertion(+), 1 deletion(-)
> # bisect found first 'bad' commit
> ```
>
> *Shows:* the same steps as the manual lab, with nobody typing `good` or
> `bad`: same culprit, same three tests.
>
> **Task 3 — end the session**
>
> ```bash
> git bisect reset
> # Previous HEAD position was <h5> commit 6: harmless change
> # Switched to branch 'main'
> ```
>
> *Shows:* back on `main`.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Cherry-pick and Bisect in `taskflow-history`

### Step 1 — Set up a hotfix scenario for cherry-pick

```bash
cd ~/git-mastery-labs/16-cherry-pick-bisect/src
mkdir taskflow-history && cd taskflow-history
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "base" > app.js
git add -A
git commit -m "Initial project structure"

git switch -c hotfix
echo "critical fix" >> app.js
git add -A
git commit -m "Fix critical bug" \
  --author="Original Author <original@lab.local>"
FIX_HASH=$(git rev-parse HEAD)

git switch main
echo "unrelated main progress" >> readme.md
git add -A
git commit -m "Unrelated main progress"
```

### Step 2 — Cherry-pick the fix, verify author preservation

```bash
git cherry-pick $FIX_HASH
git log -n 1 --format=fuller
# Author: and AuthorDate: show the ORIGINAL identity and date
# Commit: and CommitDate: show demoit, now
```

### Step 3 — Cherry-pick a range

```bash
git switch -c feature
echo "step1" >> app.js
git add -A
git commit -m "Step 1"
S1=$(git rev-parse HEAD)
echo "step2" >> app.js
git add -A
git commit -m "Step 2"
echo "step3" >> app.js
git add -A
git commit -m "Step 3"
S3=$(git rev-parse HEAD)

git switch main
git cherry-pick $S1^..$S3
git log --oneline
```

### Step 4 — Build a history with a real bug for bisect

```bash
git switch -c bisect-demo
echo 'add() { echo $(($1 + $2)); }' > calc.sh
echo "note 1" > notes.txt
git add -A
git commit -m "commit 1: add function"

for i in 2 3 4 5 6; do
  echo "note $i" >> notes.txt
  git add -A
  git commit -m "commit $i: harmless change"
done

# The actual bug: a + turned into a -
echo 'add() { echo $(($1 - $2)); }' > calc.sh
git add -A
git commit -m "commit 7: harmless-looking refactor"

for i in 8 9 10; do
  echo "note $i" >> notes.txt
  git add -A
  git commit -m "commit $i: harmless change"
done

git log --oneline
```

### Step 5 — Find it manually

```bash
git bisect start
git bisect bad HEAD
git bisect good HEAD~9        # "commit 1"

sh -c '. ./calc.sh; add 5 3'
# 8 means good, 2 means bad — decide from this

git bisect good               # or: git bisect bad
# repeat the test and the answer until bisect announces the first bad commit

git bisect reset
```

### Step 6 — Find it automatically

```bash
printf '#!/bin/sh\n. ./calc.sh\ntest "$(add 5 3)" = 8\n' > test_add.sh
chmod +x test_add.sh

git bisect start
git bisect bad HEAD
git bisect good HEAD~9
git bisect run ./test_add.sh
# identical result, zero manual testing

git bisect reset
```

### Step 7 — Verify final state

```bash
git switch main
git status -sb
# ## main
# ?? test_add.sh
```

`test_add.sh` is untracked on purpose: bisect checks out old commits that
do not have it, and an untracked file survives every checkout.

---

## Part 4 — Real-Repo Application: Bisecting a Documented Regression in `sindresorhus/ky`

**Why this Part exists:** the synthetic repo in Try its 4 and 5 has
exactly 10 commits — enough to prove the mechanism, but too small to make
bisect's value obvious. `log2(10) ≈ 3.3` is a modest saving over
checking all 10 by hand. A real, actively maintained project has dozens
to thousands of commits between two releases. Between the two `ky`
release tags used here there are 50: Git needs 6 tests (`log2(50) ≈ 5.6`)
where checking by hand could take up to 50.

**The real regression:** `ky` release `v2.0.2` includes the commit
`346f898`, "Fix tuple `searchParams` mutations leaking across init-hook
requests (#861)". The `init` hook is new in `ky` version 2: it lets your
code change a request's options just before the request is made. When the
`searchParams` option was a list of pairs, a hook that changed a pair in
place changed it for the next request too, because `ky` copied the list
without copying the pairs inside it. One call's options quietly affecting
a later, supposedly independent call is easy to introduce, hard to spot by
reading code, and easy to test for with a script: `probe.mjs` in the
lab below makes two requests and checks whether the second one saw the
first one's change. It is a cut-down copy of the test that #861 added.

**The boundaries:** `v1.14.3` is the last release of `ky` version 1, and
`v2.0.1` is the last release before the fix, so it still has the bug.
Try it 6 checks both ends with the script before it bisects.

> **Try it 6 — bisect a real regression in `ky`** · about 15 minutes
>
> `ky` is a real HTTP client library. Its `init` hook (new in version 2) had
> a bug, fixed in `v2.0.2` by commit "Fix tuple `searchParams` mutations
> leaking across init-hook requests (#861)": an `init` hook that changed an
> option in place changed it for the next request too. You will find where
> the bug first appears between two release tags. Needs an internet
> connection (the setup clones the repository), Node.js 22 or newer and the
> TypeScript compiler (`tsc`, for example from `npm install -g typescript`).
> The setup also writes two small files next to the clone: `probe.mjs` makes
> two requests and checks whether the second one saw the first one's change,
> and `check.sh` builds `ky` from the source at the current commit and runs
> the probe. Both live outside the clone, so checking out other commits does
> not remove them. The history between these two tags does not change, so
> the commit counts and hashes below are the same for everyone. Long output
> lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git clone -q https://github.com/sindresorhus/ky.git
> cat > probe.mjs <<'EOF'
> let seeds = [];
> try {
>   const {default: ky} = await import('./ky/distribution/index.js');
>   const api = ky.extend({
>     searchParams: [['id', 'seed']],
>     hooks: {init: [options => {
>       seeds.push(options.searchParams[0][1]);
>       options.searchParams[0][1] = String(seeds.length);
>     }]},
>   });
>   const fetch = async () => new Response('ok');
>   await api.get('https://example.com', {fetch});
>   await api.get('https://example.com', {fetch});
> } catch (error) {
>   console.log('could not run:', error.message);
>   process.exit(125);
> }
> console.log('seeds seen by the hook:', seeds.join(',') || '(none)');
> process.exit(seeds[1] === 'seed' || seeds.length < 2 ? 0 : 1);
> EOF
> cat > check.sh <<'EOF'
> #!/bin/sh
> # exit 0 = good (no leak), 1 = bad (leak), 125 = cannot be tested
> cd "$(dirname "$0")" || exit 125
> rm -rf ky/distribution
> tsc ky/source/index.ts --outDir ky/distribution --rootDir ky/source \
>   --target es2022 --module nodenext --skipLibCheck --noCheck \
>   --declaration false > /dev/null 2>&1
> [ -f ky/distribution/index.js ] || exit 125
> node probe.mjs
> EOF
> chmod +x check.sh
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat ky/.git/HEAD
> # ref: refs/heads/main
> git -C ky tag --list v1.14.3 v2.0.0 v2.0.1 v2.0.2
> # v1.14.3
> # v2.0.0
> # v2.0.1
> # v2.0.2
> git -C ky rev-list --count v1.14.3..v2.0.1
> # 50
> ```
>
> **Task 1 — check the script on both ends**
>
> ```bash
> git -C ky switch -q --detach v1.14.3
> ./check.sh; echo "exit code: $?"
> # seeds seen by the hook: (none)
> # exit code: 0
> git -C ky switch -q --detach v2.0.1
> ./check.sh; echo "exit code: $?"
> # seeds seen by the hook: seed,1
> # exit code: 1
> git -C ky switch -q main
> ```
>
> *Shows:* in `v1.14.3` the `init` hook does not exist, so nothing runs and
> nothing leaks (exit 0, good). In `v2.0.1` the hook sees `seed` on the
> first request and `1` on the second: the first request's change leaked
> (exit 1, bad). If you see exit code 125 instead, the build or Node is not
> set up: fix that first.
>
> **Task 2 — bisect between the two tags**
>
> ```bash
> git -C ky bisect start
> # status: waiting for both 'good' and 'bad' commits
> git -C ky bisect bad v2.0.1
> # status: waiting for 'good' commit(s), 'bad' commit known
> git -C ky bisect good v1.14.3
> # Bisecting: 24 revisions left to test after this (roughly 5 steps)
> # [eaf0b80b23b7b85e4040f525a12521d727395420] Add `NetworkError` class and
> #   tighten retry logic (#842)
> git -C ky bisect run ../check.sh
> # running '../check.sh'
> # seeds seen by the hook: seed,1
> # Bisecting: 12 revisions left to test after this (roughly 4 steps)
> # [101c74ba1a133622c8c04975c414d83e5e7593c3] Make `beforeError` hook receive
> #   all errors (#829)
> # running '../check.sh'
> # seeds seen by the hook: (none)
> # Bisecting: 6 revisions left to test after this (roughly 3 steps)
> # [648e25df5890a5992335aac429076aa392b373a4] Document and test URL
> #   modification in `beforeRequest` hook
> # running '../check.sh'
> # seeds seen by the hook: (none)
> # Bisecting: 3 revisions left to test after this (roughly 2 steps)
> # [90c6d00c990b35be4d6f5567796e4e99ad3f40f0] Treat hook errors as fatal
> #   outside retry handling (#834)
> # running '../check.sh'
> # seeds seen by the hook: (none)
> # Bisecting: 1 revision left to test after this (roughly 1 step)
> # [191057d135c1cfe07f9fa16978c2482969ccac20] Tweaks
> # running '../check.sh'
> # seeds seen by the hook: (none)
> # Bisecting: 0 revisions left to test after this (roughly 0 steps)
> # [87c6740ca236f58822f922322c7b183c18214a1b] Add `init` hook (#841)
> # running '../check.sh'
> # seeds seen by the hook: seed,1
> # 87c6740ca236f58822f922322c7b183c18214a1b is the first 'bad' commit
> # commit 87c6740ca236f58822f922322c7b183c18214a1b
> # Author: Sindre Sorhus <sindresorhus@gmail.com>
> # Date:   Wed Mar 25 13:37:15 2026 +0700
> #
> #     Add `init` hook (#841)
> #
> #  readme.md             |  32 ++++-
> #  source/core/Ky.ts     |   5 +
> #  source/index.ts       |   1 +
> #  source/types/hooks.ts |  56 +++++++-
> #  source/utils/merge.ts |   1 +
> #  test/hooks.ts         | 365
> #   ++++++++++++++++++++++++++++++++++++++++++++++++++
> #  6 files changed, 457 insertions(+), 3 deletions(-)
> # bisect found first 'bad' commit
> ```
>
> *Shows:* 50 commits separate the tags, and Git needed 6 tests instead of
> up to 50. The first bad commit is the one that added the `init` hook: the
> feature and the bug arrived together. Bisect finds where a symptom first
> appears; reading that commit (and the later fix, #861) is still your job.
> (The width of the `+++` bars in the file list depends on your terminal,
> and the author line is the commit's public author.)
>
> **Task 3 — end the session**
>
> ```bash
> git -C ky bisect reset
> # Previous HEAD position was 87c6740 Add `init` hook (#841)
> # Switched to branch 'main'
> # Your branch is up to date with 'origin/main'.
> git -C ky status -sb
> # ## main...origin/main
> ```
>
> *Shows:* back on `main` of the clone.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### What Try it 6 shows

The mechanism is the same as Try it 5, with one difference that is the
whole point of this Part: the range is real. Fifty commits separate
`v1.14.3` and `v2.0.1`; Git ran the script 6 times instead of up to 50.

Read the result carefully, though. The first bad commit is "Add `init`
hook (#841)": the feature and the bug arrived together, because the
hook shipped without copying the pairs. Bisect answers "which commit first
shows the symptom", and the script decides what the symptom is. A commit
before the hook simply does not run the hook, so the script says
"good" for it. Whether that commit is "the mistake" or just "where the
behaviour began" is a judgement you make by reading it, and the fix
(`346f898`, in `v2.0.2`) shows what was missing.

---

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# CHERRY-PICK
# ─────────────────────────────────────────────────────
git cherry-pick <hash>            # apply one commit
git cherry-pick <A>^..<B>          # apply a range, in order
git cherry-pick --continue         # resume after resolving a conflict
git cherry-pick --skip             # skip the current commit
git cherry-pick --abort            # cancel, return to pre-pick state

# ─────────────────────────────────────────────────────
# BISECT — MANUAL
# ─────────────────────────────────────────────────────
git bisect start
git bisect bad [<commit>]          # mark bad (defaults to HEAD)
git bisect good <commit>           # mark known good
git bisect good / git bisect bad   # answer for the checked-out commit
git bisect reset                   # end session, return to your branch

# ─────────────────────────────────────────────────────
# BISECT — AUTOMATED
# ─────────────────────────────────────────────────────
git bisect run <script>            # exit 0 = good, 1-127 = bad, 125 = skip,
                                   # above 127 stops the search
```

---

## What You Learned

- ✅ Saw that cherry-pick reuses rebase's exact replay
  mechanism from Demo 15, scoped to a single, explicitly chosen commit
  instead of an entire branch
- ✅ Confirmed a cherry-picked commit's author and committer fields
  genuinely differ — the original author/date preserved, the committer
  set to whoever performed the pick, right now
- ✅ Resolved a cherry-pick conflict using the identical
  `--continue`/`--skip`/`--abort` triad from Demo 15's rebase, proving
  it's the same mechanism, not a separate one to learn
- ✅ Found a deliberately introduced bug in a 10-commit history in
  exactly 3 test steps with manual `git bisect`, then reproduced the
  identical result fully automated with `git bisect run`
- ✅ Ran `git bisect run` on a real, documented regression in
  `sindresorhus/ky`: 50 commits between two release tags, found in 6
  tests, and saw that bisect reports where a symptom first appears,
  which is not always where a mistake was made
- ✅ Practiced goal-directed command recall (Break-Fix Section B) —
  writing the right command from a stated need alone, with no error
  output to diagnose from

---

## Key Takeaways

1. **Cherry-pick is rebase's exact replay mechanism, scoped to a single commit.** Try it 1: a cherry-picked commit gets a new hash, just like every replayed commit in Demo 15's rebase — the same underlying operation, applied to one commit instead of a whole branch's worth.

2. **Cherry-pick preserves the original author's identity and date, but sets the committer to whoever performs the pick, right now.** Try it 1 uses two different people: the resulting commit's author lines showed the original person and original timestamp, while the committer lines showed the person running the cherry-pick at the time of the pick — a real, permanent record of both who wrote something and who brought it into this branch.

3. **Cherry-pick conflicts use the identical `--continue`/`--skip`/`--abort` triad as rebase (Demo 15), not a separate mechanism.** Try it 3: the exact same hint text pattern, the exact same resolution steps, and `--skip` and `--abort` work the same way. Try it 3, Tasks 5–6: `git revert` of an older commit that later commits changed stops with the same hint text and the same three exits.

4. **Bisect converges in roughly `log2(N)` steps, not `N` — shown, not just claimed.** In Try it 4, a bug at commit 7 of a 10-commit history was identified in exactly 3 test steps, matching `log2(10) ≈ 3.3` closely. Across hundreds of commits, this difference is the entire point — linear checking becomes impractical while bisect stays fast.

5. **`git bisect run` produces the identical result to manual bisect, with zero human interaction, once the test itself can be scripted.** Try it 5: the same 10-commit history, the same culprit commit, driven entirely by a script's exit code (0 = good, 1–127 = bad, 125 = skip this commit) rather than typed `good`/`bad` answers.

6. **A 10-commit demo proves the mechanism; a real project's history proves the motivation.** Try it 6's real, documented `ky` regression sits somewhere in 50 commits between two release tags, and Git needed 6 tests. It also showed what bisect does not do: it found the commit where the behaviour began (the one that added the feature), and deciding what that means is still reading work.

7. **Both tools assume a clean partition of history — bisect assumes the bug wasn't fixed and reintroduced; cherry-pick assumes the target commit's diff makes sense applied elsewhere.** Neither tool verifies this assumption for you; a bisect result is only as reliable as "good" and "bad" being contiguous regions, and a cherry-pick can conflict or silently produce something semantically wrong if the surrounding context has changed enough.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git cherry-pick <hash>` | Applies one commit onto the current branch |
| `git cherry-pick <A>^..<B>` | Applies a range of commits, in order |
| `git cherry-pick --continue` / `--skip` / `--abort` | Resumes, skips, or cancels a cherry-pick after a conflict |
| `git bisect start` | Begins a bisect session |
| `git bisect bad [<commit>]` / `good <commit>` | Marks a commit as bad (defaults to HEAD) or known good |
| `git bisect reset` | Ends the session, returning to the original branch |
| `git bisect run <script>` | Runs the entire search automatically, driven by the script's exit code (0 good, 1–127 bad, 125 skip) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Cherry-picked commit's author looks wrong | Actually correct — author is preserved from the original commit, not the person running the pick | Check the committer line (not author) to see who actually performed the cherry-pick |
| `git revert <commit>` stops with CONFLICT | Later commits changed the same lines the revert has to undo | Edit the file, `git add` it, then `git revert --continue`; or `git revert --skip` or `--abort` |
| `git cherry-pick` conflicts unexpectedly | The current branch has diverged enough that the commit's diff no longer applies cleanly | Resolve like any conflict (Demo 14): edit, `git add`, `git cherry-pick --continue` |
| Bisect seems to be taking many steps for a small number of commits | Possibly answering `good`/`bad` incorrectly at some step, splitting an already-narrow range incorrectly | `git bisect log` to review every step taken so far; `git bisect reset` and restart carefully if a mistake is suspected |
| `git bisect run <script>` finishes instantly with a wrong answer | The script's exit code logic is inverted, or it doesn't actually test the right thing | Manually run the script against a known-good and known-bad commit first, confirming it exits 0 and non-zero correctly, before trusting `bisect run` |
| Forgot to `git bisect reset` | The repository is left checked out at whatever commit bisect landed on, and `git status` says "You are currently bisecting". Switching branch by hand only prints `warning: you are switching branch while bisecting`; the session stays open | `git bisect reset` returns to the original branch cleanly at any point |
| Try it 6 shows a different commit count, or `bad revision 'v1.14.3'` | The clone is incomplete (for example a shallow clone) or the tags are missing | Run the setup again: it clones the whole repository. The history between two release tags does not change, so the count is 50 for everyone |
| `git bisect run` stops with "exit code ... is < 0 or >= 128" or "only 'skip'ped commits left" | The script returned a code above 127, or 125 (skip) for every candidate left | Make the script return 0 or 1 for commits it can test, and 125 only for commits it cannot (for example one that does not build) |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/16-cherry-pick-bisect/src/break-fix
cd ~/git-mastery-labs/16-cherry-pick-bisect/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "base" > app.js
git add -A
git commit -m "base commit"
```

Now run each broken command, diagnose the error or unexpected output
from the output alone, and fix it. No looking anything up.

```bash
# Command 1 — cherry-pick a commit that doesn't actually exist anywhere reachable
git cherry-pick 0000000

# Command 2 — cherry-pick a range with the wrong end of the ^ syntax
git switch -c feature/range
echo "s1" >> app.js
git add -A
git commit -m "Step 1"
S1=$(git rev-parse HEAD)
echo "s2" >> app.js
git add -A
git commit -m "Step 2"
S2=$(git rev-parse HEAD)
git switch main
git cherry-pick $S1..$S2

# (clean up the stopped cherry-pick before Command 3)
git cherry-pick --abort

# Command 3 — start a bisect but never mark a good commit
git bisect start
git bisect bad HEAD

# (end that session before Command 4)
git bisect reset

# Command 4 — give bisect a file name as a commit, then leave by hand
git bisect start
git bisect bad feature/range
git bisect good app.js
git bisect good main
git switch main
git status
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — cherry-picking a nonexistent hash**

Git returns:
```
fatal: bad revision '0000000'
```
Not a bug — that hash genuinely doesn't resolve to any object. Cherry-pick
requires a real, reachable commit reference.

Fix: use an actual commit hash, found via `git log`.

---

**Error 2 — `$S1..$S2` instead of `$S1^..$S2`**

`$S1..$S2` (no caret) means "commits reachable from `$S2` but not from
`$S1`" — which EXCLUDES `$S1` itself, attempting to cherry-pick only
"Step 2." Since "Step 2"'s diff was written expecting "Step 1"'s line to
already be present, applying it without that context produces a real
conflict:
```
CONFLICT (content): Merge conflict in app.js
error: could not apply ...: Step 2
```
This is not always the outcome — a genuinely independent later commit
might apply cleanly even with an earlier one excluded. Here, the two
commits weren't independent, so the missing context surfaced as a
conflict rather than a silent, incomplete result.

Fix: `git cherry-pick --abort` to cleanly back out, then re-run with
`$S1^..$S2` — the caret makes the range inclusive of `$S1` itself.

---

**Error 3 — bisect with only a bad commit marked, no good commit**

Git returns:
```
status: waiting for both 'good' and 'bad' commits
status: waiting for 'good' commit(s), 'bad' commit known
```
Not an error exactly — real status messages, one after each command.
Bisect cannot begin narrowing anything until it has both endpoints of the
range.

Fix: `git bisect good <a-known-good-commit-hash>`.

---

**Error 4 — a file name as a commit, then leaving without `reset`**

`git bisect good app.js` fails — `app.js` isn't a valid commit
reference:
```
error: Bad rev input: app.js
```
The session carries on, and `git bisect good main` then gives Git both
ends: it checks out "Step 1", the middle commit, on a detached `HEAD`.
`git switch main` after that only prints a warning:
```
warning: you are switching branch while bisecting
```
and `git status` still says `You are currently bisecting, started from
branch 'main'`. You are back on the branch, but the session is still
open: the next `git bisect good` or `bad` would check out a commit again
and move you off `main`.

Fix: always `git bisect reset` to properly end a session — don't rely
on manually switching branches to "get out" of bisect.

</details>

---

### Break-Fix Section B — Write the Command for This Goal

Section A gave you broken commands to diagnose from their output.
This section is the opposite skill: no error to read, no output to
interpret — just a stated goal. Write the exact command (or command
sequence) that accomplishes it, from memory, before checking the
answer.

**B1.** You have a known-good commit hash `a1b2c3d` and `HEAD` is
known to exhibit a bug. Write the commands to start a bisect session
using these as the two boundaries.

**B2.** You've just found the culprit commit through a bisect session.
Write the single command to cleanly end the session and return to your
original branch.

**B3.** You have a pass/fail script `./run-tests.sh` and want Git to
run the entire bisect search unattended, using `HEAD` as bad and the
tag `v1.0` as good. Write the full command sequence.

**B4.** A fix exists as commit `def456` on a `hotfix` branch. You're
currently on `main` and want that exact fix applied here, with the
original author's identity preserved. Write the command.

**B5.** You want to apply three consecutive commits — from `step1`
through `step3`, inclusive of `step1` itself — onto your current
branch, in their original order, in one operation. Write the command.

**B6.** A cherry-pick you just started produced a conflict you don't
want to resolve right now. Write the command to cancel it entirely and
return to exactly the state you were in before it started.

<details>
<summary>Reveal answers — attempt all six from memory first</summary>

**B1.**
```bash
git bisect start
git bisect bad HEAD
git bisect good a1b2c3d
```

**B2.**
```bash
git bisect reset
```

**B3.**
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0
git bisect run ./run-tests.sh
```

**B4.**
```bash
git cherry-pick def456
```

**B5.**
```bash
git cherry-pick step1^..step3
```
The caret before `..` is what makes the range inclusive of `step1` —
without it (`step1..step3`), `step1` itself would be excluded, exactly
the mistake diagnosed in Section A's Error 2.

**B6.**
```bash
git cherry-pick --abort
```

</details>

---

## Interview Prep

**Q1. A teammate asks "why not just merge the whole hotfix branch instead of cherry-picking one commit from it?" What's the actual trade-off?**
Merging brings in everything on that branch — every commit, including anything unrelated or still in progress. Cherry-picking takes exactly the one commit needed, with nothing else attached. The trade-off is precision versus completeness: cherry-pick is the right tool when only a specific fix is needed elsewhere (e.g., backporting a bug fix to a release branch without bringing that branch's other, unrelated work), while merging is right when the goal genuinely is to bring in an entire branch's history. Cherry-picking also duplicates that commit's content under a new hash on the target branch — the same change now exists as two different commit objects in the repository's history, which merging avoids.

**Q2. Why does a cherry-picked commit show a different author and committer, and why does that distinction matter?**
The author is preserved from the original commit — the person who actually wrote that change, and when. The committer is set to whoever performs the cherry-pick, at the time they do it. This matters for attribution and auditing: months later, `git log` (or `git blame`) on that commit still correctly credits the original author for the change itself, while the committer field separately shows who brought it into this particular branch and when — useful for understanding how a fix propagated across branches without losing track of who actually solved the underlying problem.

**Q3. Why does `git bisect` scale so much better than manually checking commits one by one, and what's the actual mathematical reason?**
Because it's a binary search rather than a linear scan. Checking commits one at a time in order takes up to N steps for N commits in the worst case. Bisect exploits that "good" and "bad" partition history into two contiguous regions (assuming the bug wasn't fixed and later reintroduced) — each test eliminates roughly half of the remaining candidates, the same principle as binary search on sorted data. In Try it 4, 10 commits took only 3 tests, and the gap only widens with scale — 1,000 commits would take roughly 10 steps with bisect versus up to 1,000 checked one by one.

**Q4. When would `git bisect run` NOT be a good fit, even if a bug clearly exists somewhere in history?**
When the "good or bad" test can't actually be automated reliably — a bug that only manifests through manual visual inspection, intermittent/flaky behavior that doesn't reproduce consistently on every run, or a regression that requires human judgment to recognize (like "this UI looks slightly off") rather than a clear pass/fail condition. `bisect run`'s entire value depends on the script's exit code being a trustworthy signal; if the test itself is unreliable, automating it just produces a fast, confident, wrong answer instead of a slow, correct one. (`bisect run` does have an escape hatch for commits that cannot be tested at all, such as one that does not build: the script exits 125 and Git skips that commit.) Manual bisect remains the right tool whenever the actual verification step needs a human.

**Q5. Why does practicing bisect on a 10-commit demo repo understate the tool's actual value, and what changes at real scale?**
At 10 commits, `log2(10) ≈ 3.3` steps versus up to 10 linear checks is a modest, easy-to-shrug-off saving — someone could reasonably just check all 10 by hand and barely notice the difference. Try it 6's real regression in `ky` sits among 50 commits between two real release tags, and Git needed 6 tests. At larger scale, `log2(N)` stays small (roughly 7 steps for 128 commits, roughly 10 for 1,000) while linear checking becomes genuinely impractical to do by hand. The mechanism doesn't change between the two cases — only the size of the problem it's solving, which is exactly why a real-repo example matters for understanding *why* the tool exists, not just *how* it works.

---

## What's Next

**Section 4 is complete.** Take the Section 4 milestone
(`00d-section-4-milestone.md`: Cold Recall, Hands-On Practical, Command
Quiz, Pass Criteria across Demos 13–16) before Section 5 begins.

**Section 5** moves to remotes and collaboration — `git fetch` vs
`pull`, `push`, tracking branches, and everything in this series so far
applied across multiple people's repositories instead of one local one.

> This description of Section 5 has not been reviewed yet, so it is
> unchecked.

---

## References

| Topic | Resource |
|---|---|
| git-cherry-pick documentation | https://git-scm.com/docs/git-cherry-pick |
| git-bisect documentation | https://git-scm.com/docs/git-bisect |
| Pro Git — Debugging with Git (bisect) | https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git |
| `sindresorhus/ky` — releases (real tags used in Part 4) | https://github.com/sindresorhus/ky/releases |
| `sindresorhus/ky` — repository | https://github.com/sindresorhus/ky |

---

## Appendix — Anki Cards

**16-cherry-pick-bisect-anki.csv:**

```
#deck:git-mastery-labs::Section 4 - Merging, Rebasing & Conflict Resolution::16-cherry-pick-bisect
#separator:Comma
#columns:Front,Back,Tags
"What underlying mechanism does git cherry-pick reuse from Demo 15's rebase?","The exact same replay mechanism — computing a commit's diff and reapplying it as a brand new commit with a new hash on top of the current branch. Rebase applies this to every commit unique to a branch; cherry-pick applies it to exactly one commit chosen explicitly.","demo16 cherry-pick rebase-mechanism replay"
"When you cherry-pick a commit, what happens to its author and committer fields?","The AUTHOR identity and original date are preserved from the source commit. The COMMITTER identity and date are set to whoever performs the cherry-pick, right now. Try it 1 shows it with two different people: the author lines show the original person and time, the committer lines show the person running the pick and when.","demo16 cherry-pick author committer preservation"
"What are the three ways to exit a cherry-pick conflict, and how do they compare to rebase's equivalents?","git cherry-pick --continue (after resolving), --skip (drop this commit, move on), --abort (cancel entirely, return to pre-pick state) — identical in name and behavior to rebase's --continue/--skip/--abort triad from Demo 15, since cherry-pick uses the same underlying replay-and-possibly-conflict mechanism.","demo16 cherry-pick conflict continue-skip-abort"
"What is the difference between git cherry-pick A..B and git cherry-pick A^..B?","A..B (no caret) means commits reachable from B but not from A — EXCLUDING A itself. A^..B (caret before ..) means starting from A's parent, making the range INCLUSIVE of A. Forgetting the caret excludes a commit that later commits' diffs may depend on — this can surface as a real conflict (if the excluded commit's context was needed) rather than always failing silently.","demo16 cherry-pick range-syntax caret"
"During Demo 16's Break-Fix, git bisect good app.js was run. What went wrong?","app.js isn't a valid commit reference, so Git refuses with 'error: Bad rev input: app.js'. git bisect good/bad both require an actual commit reference (a hash, tag, or branch), not an arbitrary file path.","demo16 bisect break-fix invalid-rev"
"Why does git bisect converge faster than checking commits one at a time, and roughly how many steps does it take for N commits?","It's a binary search, not a linear scan — each test eliminates roughly half the remaining candidates, since 'good' and 'bad' partition history into two contiguous regions. Roughly log2(N) steps for N commits. Try it 4: 10 commits took exactly 3 tests to find the bug-introducing commit, matching log2(10) \u2248 3.3 closely.","demo16 bisect binary-search log2n"
"What does git bisect run actually automate, and what does its script's exit code mean?","It automates the entire manual bisect loop — at each step, it runs the given script against the currently checked-out commit instead of asking a human. Exit code 0 means 'good'; 1 to 127 means 'bad'; 125 means 'cannot test this commit, skip it'; above 127 stops the search. Try it 5: identical result to the manual session on the same history, with zero human interaction.","demo16 bisect-run exit-code automation"
"What assumption does git bisect rely on that it does NOT verify for you?","That 'good' and 'bad' commits form two contiguous regions in history — i.e. the bug was introduced once and never fixed-then-reintroduced. If that assumption is false (the bug appears, gets fixed, then reappears later), bisect's binary search logic breaks down and can converge on a misleading or wrong commit.","demo16 bisect assumption contiguous-regions"
"When is git bisect run NOT a good fit, even though a bug clearly exists somewhere in history?","When the pass/fail test can't be reliably automated — bugs requiring manual visual inspection, intermittent/flaky behavior that doesn't reproduce consistently, or regressions needing human judgment rather than a clear scriptable condition. bisect run's value depends entirely on the script's exit code being trustworthy; an unreliable test just produces a fast, confident, wrong answer.","demo16 bisect-run limitations unreliable-test"
"In Demo 16's Try it 6, which commit does bisect report as the first bad one for the ky init-hook leak, and what does that tell you?","Add `init` hook (#841): the commit that introduced the init hook. Before it, the hook does not exist, so the test script reports good; from it on, the leak is present until the fix in v2.0.2 (#861). Bisect reports where the symptom first appears; whether that is a mistake or just where the behaviour began is for you to judge by reading the commit.","demo16 bisect real-repo ky first-bad-commit"
"In git bisect run, what does a script exit code of 125 mean?","Skip: this commit cannot be tested (for example it does not build), so Git neither marks it good nor bad and tries another. Codes 1 to 127 other than 125 mean bad; a code above 127 stops the search.","demo16 bisect-run exit-code skip"
"Why does bisecting a 10-commit synthetic repo understate git bisect's actual value compared to a real project's history?","log2(10) \u2248 3.3 steps versus up to 10 linear checks is a modest saving that's easy to shrug off by hand. A real release range (like ky's v1.14.3 to v2.0.1, 50 commits) already needs only 6 tests, and log2(N) stays small (~7 steps for 128 commits) while linear checking becomes genuinely impractical — the same mechanism, a much more convincing reason to use it.","demo16 bisect real-scale log2n motivation"
"Reverting an older commit that later commits changed stops with a conflict. How do you leave that state?","The same triad as cherry-pick and rebase: git revert --continue (after resolving the file and git add), git revert --skip (drop the commit being reverted), git revert --abort (back to before the revert). Nothing is committed while the revert is paused.","demo16 revert conflict triad"
```

---

## Appendix — Quiz

**16-cherry-pick-bisect-quiz.md:**

````markdown
# Quiz — Demo 16: Cherry-pick & Bisect

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 4 milestone.

---

**Q1.** What underlying mechanism does `git cherry-pick` reuse from
Demo 15's rebase?

- A) Nothing — they are unrelated
- B) Cherry-pick is a Demo 15 feature, not a separate command
- C) The same replay mechanism — computing a commit's diff and reapplying it as a new commit
- D) The same conflict-avoidance algorithm

<details>
<summary>Answer</summary>

**C** — Try it 1: a cherry-picked commit gets a new hash, exactly
like every replayed commit in a rebase, just scoped to one commit
instead of a whole branch.

</details>

---

**Q2.** After cherry-picking a commit, what does the resulting commit's
author field show?

- A) The original author's identity and original date, preserved from the source commit
- B) The person who performed the cherry-pick, at the current time
- C) It's left blank
- D) A combination of both identities

<details>
<summary>Answer</summary>

**A** — Try it 1 uses two different people: the author lines showed
the original person and timestamp; the committer lines showed whoever ran
the cherry-pick, and when.

</details>

---

**Q3.** What is the difference between `git cherry-pick A..B` and
`git cherry-pick A^..B`?

- A) No difference
- B) `A^..B` only works on merge commits
- C) `A..B` is invalid syntax
- D) `A..B` excludes commit A itself; `A^..B` includes it

<details>
<summary>Answer</summary>

**D** — the caret shifts the range to start from A's parent, making A
itself part of the range. Excluding A can surface as a real conflict
(Try it 2) if a later commit's diff depended on A's
context, rather than always failing silently.

</details>

---

**Q4.** What are the three ways to exit a cherry-pick conflict?

- A) `--fix`, `--resolve`, `--done`
- B) `--continue`, `--skip`, `--abort`
- C) Only `--abort` exists
- D) `--merge`, `--rebase`, `--reset`

<details>
<summary>Answer</summary>

**B** — identical triad to `git rebase` from Demo 15, since cherry-pick
uses the same underlying mechanism. `git revert` stops and resumes with the
same three words (Try it 3, Tasks 5–6).

</details>

---

**Q5.** Roughly how many test steps did `git bisect` take to find a bug
in the 10-commit history of Try it 4?

- A) 10
- B) 1
- C) 3
- D) 5

<details>
<summary>Answer</summary>

**C** — exactly 3 real test steps, closely matching `log2(10) ≈ 3.3` —
binary search, not linear scan.

</details>

---

**Q6.** What does an exit code of 1 mean when a script is used with
`git bisect run <script>`?

- A) The current commit is "bad" — the same as answering `git bisect bad` manually
- B) The script crashed and bisect should be restarted
- C) The current commit is "good"
- D) Bisect ignores exit codes entirely

<details>
<summary>Answer</summary>

**A** — exit 0 means good and 1 to 127 means bad (except 125, which
means "cannot test this commit, skip it"), driving the automated search
exactly like manual answers would.

</details>

---

**Q7.** What assumption does `git bisect` rely on that it does NOT
verify for you?

- A) That every commit has a unique author
- B) That the repository has fewer than 100 commits
- C) That all commits are signed
- D) That "good" and "bad" commits form two contiguous regions in history

<details>
<summary>Answer</summary>

**D** — if the bug was introduced, fixed, then reintroduced later,
this contiguous-regions assumption breaks and bisect's logic can
converge on a misleading result.

</details>

---

**Q8.** When is `git bisect run` NOT a good fit?

- A) Never — it always works regardless of the bug
- B) When the pass/fail test can't be reliably automated — e.g. requires manual visual inspection or is flaky
- C) When there are fewer than 5 commits
- D) When the repository has more than one branch

<details>
<summary>Answer</summary>

**B** — `bisect run`'s value depends entirely on the script's exit code
being a trustworthy signal; an unreliable test produces a fast, wrong
answer instead of a slow, correct one.

</details>

---

**Q9.** In Try it 6, why is `v1.14.3` a valid "good" boundary for the
real `ky` regression, rather than a later tag?

- A) It's the most recent tag overall
- B) It's chosen arbitrarily — any tag would work
- C) It's the last version 1 release: it comes from before the `init` hook that carried the bug existed
- D) It's the tag where the fix actually landed

<details>
<summary>Answer</summary>

**C** — the bug arrived with the `init` hook, during `v2.0.0`'s
development; `v1.14.3`, the final `v1.x` release, predates the hook, so
the script reports it good. The fix landed later, in `v2.0.2`.

</details>

---

**Q10.** Why does a real project's history make a more convincing case
for `git bisect`'s value than the 10-commit synthetic demo in Try it 4?

- A) `log2(N)` savings are modest at N=10 but become the actual point once N is in the dozens or hundreds, which is realistic for a real release cycle
- B) Real projects always have more bugs
- C) `git bisect` doesn't work correctly on small repositories
- D) Real repositories don't require a `good` commit to be specified

<details>
<summary>Answer</summary>

**A** — the mechanism is identical either way; only the scale changes,
and scale is exactly where bisect's advantage over linear checking
stops being a curiosity and becomes genuinely necessary.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (10/10) | Import the Anki cards and move to the Section 4 milestone document |
| 80–99% (8–9/10) | Review the wrong answers, then proceed |
| 60–79% (6–7/10) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/10) | Re-read this demo and redo the walkthrough before proceeding |
````