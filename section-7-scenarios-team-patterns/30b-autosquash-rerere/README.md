# Demo 30b — Autosquash, `rerere` in a Rebase & Squashing at GitHub

## Overview

Three ways to keep a branch's history tidy, and one way to keep a repeated
conflict from costing you twice.

- **Fold a fix into the commit it belongs to.** Demo 15's interactive rebase
  can do this by hand: change `pick` to `fixup`, then move the line. `git commit
  --fixup` labels the fix when you make it, and `--autosquash` does the moving
  and relabelling when you rebase.
- **Resolve the same conflict once.** Demo 20 recorded and reused a resolution
  with `rerere`, including in a rebase. This demo uses it on a rebase that hits
  two conflicts in a row, replays that rebase from scratch, and shows two things
  Demo 20 did not: what `rerere status` prints at each point, and what happens
  when `rerere` was switched on too late.
- **Squash at merge time.** GitHub's "Squash and merge" does on its side what
  `--autosquash` helps you do locally. This part is **documentation-based**.

Everything about Git below was **replayed** on Git 2.56.1. The Try it units
were also replayed on 2.43.0 and give the same output. One behaviour differs
between the two versions and is called out where it appears: from Git 2.44 an
explicit `--autosquash` also works without `-i`.

**What this demo covers:**

- `git commit --fixup` and `--squash`, and what `rebase -i --autosquash` does
  to the todo list (Try it 1, Try it 2, Steps 1–3)
- `rebase.autosquash`, `--no-autosquash`, and exactly which rebases the setting
  reaches (Try it 3, Steps 4–5)
- `rerere` through a two-conflict rebase and a repeat of it (Try it 4,
  Steps 6–10)
- GitHub's "Squash and merge": fast-forward, the default message, and the
  short-lived-branch advice (Part 3, documentation-based)

> **Checkpoint note:** Part 4's walkthrough runs 10 steps in two repositories.
> A natural stopping point is after Step 5, once the autosquash steps are done;
> a matching marker sits there. Steps 6–10 start a new repository.

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 4 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 13 complete | `--no-ff` merges, and `--squash` as the local way to combine a branch into one commit | You can say what `git merge --squash` leaves for you to do |
| Demo 15 complete | Interactive rebase: `pick`, `squash`, `fixup`, `reword`, `drop` | You can say what the todo list controls |
| Demo 20 complete | `rerere` recording a resolution and reusing it, in a merge and in a rebase | You can say what `rerere` still leaves for you to do |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 30b uses its own repositories under `src/`: `taskflow/`, `rerere-test/`
> and `break-fix/`. It does not depend on any repository from an earlier demo.
> Part 1's Try it units build theirs in `src/try-it/`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git commit --fixup <commit>` | Makes a commit whose subject is `fixup! ` plus the target's subject; the commit's changes are what you staged (Try it 1) |
| `git commit --squash <commit>` | The same with `squash! `, and a message of your own that is kept (Try it 2) |
| `rebase -i --autosquash` | Moves each `fixup!`/`squash!` commit under its target and changes `pick` to `fixup`/`squash` (Try it 1, Try it 2, Step 3) |
| `fixup` versus `squash` | `fixup` drops the fix commit's message; `squash` keeps it and combines the two (Try it 2, Step 3) |
| `rebase.autosquash` | Set to `true`, it applies `--autosquash` to every `rebase -i`; a plain `git rebase` ignores it; `--no-autosquash` turns it off for one run (Try it 3, Steps 4–5) |
| `rerere` through a rebase | Records one resolution per conflict, reapplies each on a repeat, and leaves the path unmerged until you `add` (Try it 4, Steps 6–10) |
| `rerere status` | Lists the path while a conflict is open; prints nothing once `rerere` has reapplied a resolution, though `git status` still shows the path unmerged (Try it 4, Step 9) |
| `rerere` must be on first | A conflict resolved while it was off is never recorded (Break-Fix 3) |
| GitHub "Squash and merge" | One commit on the base branch, by fast-forward; the default message depends on repository settings and commit count (Part 3) |

---

## Directory Structure

```
30b-autosquash-rerere/
├── README.md                              # this file
├── 30b-autosquash-rerere-anki.csv         # Anki flashcard deck
├── 30b-autosquash-rerere-quiz.md          # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it units
    ├── todo.sh                            # helper the walkthrough creates
    ├── taskflow/                          # Steps 1–5 (autosquash)
    ├── rerere-test/                       # Steps 6–10 (rerere)
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/todo.sh
src/taskflow/
src/rerere-test/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 30a.*

1. `git worktree remove` succeeds on a clean worktree. What happens to the
   branch that was checked out there?
2. `git worktree add ../x hotfix` fails when `hotfix` is checked out in another
   worktree. What does Git do, and which message names the other one?
3. `git sparse-checkout set frontend` runs with no `init` before it. What does
   it leave tracked?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** It stays. `remove` deletes the directory and its registration, not the
branch (Demo 30a, Try it 2).

**2.** It refuses: `fatal: 'hotfix' is already used by worktree at '<path>'`,
and `switch` refuses the same way (Demo 30a, Try it 1).

**3.** Everything. Sparse checkout changes only which files are written into
the working directory; the index and history are untouched (Demo 30a, Try it 3).

</details>

---

## Part 1 — Folding a Fix In: `--fixup`, `--squash`, `--autosquash`

**The problem it solves:** you find a mistake in a commit that is not the last
one, on a branch nobody has merged yet. The fix belongs inside that commit, not
beside it as a "fix typo" entry in the final history.

**Documentation-based.** Two statements below come from Git's own pages and are
quoted. Read 2026-12-26.

- The `rebase.autoSquash` configuration entry: "If set to true, enable the
  `--autosquash` option of git-rebase by default for interactive mode. This can
  be overridden with the `--no-autosquash` option."
- The Git 2.44 release notes: "`git rebase --autosquash` is now enabled for
  non-interactive rebase, but it is still incompatible with the apply backend."

I did not read the `--fixup`/`--squash` options text on the `git commit` page
this session; what those two options do is shown by replay, not quoted.

### Command introduction — `git commit --fixup` / `--squash` and `--autosquash`

```bash
NAME
  git commit --fixup / --squash -- make a commit labelled for a later
  rebase; git rebase -i --autosquash -- act on those labels

SYNTAX
  git commit -a --fixup <commit>        subject becomes "fixup! <its subject>"
  git commit -a --squash <commit> -m <text>
                                        subject "squash! <its subject>",
                                        <text> becomes the body
  git rebase -i --autosquash <base>     reorder and relabel in the todo list
  git rebase -i --no-autosquash <base>  leave the todo list as it is
  git config rebase.autosquash true     --autosquash for every `rebase -i`

OPTIONS
  --fixup <commit>    Label the new commit as a fix for <commit>.
  --squash <commit>   Same, but the new commit's message is kept for you to
                      combine with the target's.
  --autosquash        In the todo list, put each labelled commit directly
                      under its target and change its action to `fixup` or
                      `squash`.
  --no-autosquash     Override the configuration for one run.

WHY
  Labelling a fix when you make it costs nothing; finding the line and
  rewriting its action later, by hand, every time, does.

PRECONDITION
  The target commit must be in the range being rebased. A `--fixup` commit is
  an ordinary commit until a rebase with autosquash runs over it.

SCENARIOS
  A review comment lands on a commit three back; a typo appears in an early
  commit of a branch you are about to open a pull request from.

WHAT IT DOES
  Nothing is moved when you commit. At rebase time the todo list is rewritten
  before it reaches your editor: the labelled commit moves under its target
  and
  `pick` becomes `fixup` (target's message kept, fix's message dropped) or
  `squash` (both messages kept, in an editor you can change). Matching is by
  the subject text after the label.
```

The Try it units use a small helper so the todo list can be shown without
opening an editor. `GIT_SEQUENCE_EDITOR` names the program Git runs on the todo
list; here it is a script that prints each line as `action subject` and changes
nothing, and `GIT_EDITOR=true` accepts any message as given. In your own work
you leave both unset and Git opens your editor.

> **Try it 1 — a `fixup!` commit, and what `--autosquash` does with it** ·
> about 7 minutes
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in `try-it/repo`;
> paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> cat > todo.sh <<'EOF'
> #!/bin/sh
> grep '^[a-z]' "$1" |
  awk '{a=$1; $1=""; $2=""; sub(/^ +/,""); sub(/^# /,""); print a, $0}' >&2
> EOF
> chmod +x todo.sh
> export GIT_SEQUENCE_EDITOR="$PWD/todo.sh" GIT_EDITOR=true
> git init -q -b main repo && cd repo
> git config user.name tryit && git config user.email tryit@lab.local
> plan() { git rebase -q -i "$@" 2>&1 | grep -E '^(pick|fixup|squash) '; }
> echo v1 > app.js && git add -A && git commit -q -m "feat: add app"
> echo s1 > search.js && git add -A && git commit -q -m "feat: add search"
> echo o > other.js && git add -A && git commit -q -m "other work"
> echo s2 > search.js
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # other work
> # feat: add search
> # feat: add app
> git diff --name-only
> # search.js
> ```
>
> **Task 1 — commit the fix with `--fixup`**
>
> ```bash
> git commit -q -a --fixup HEAD~1
> git log --format=%s
> # fixup! feat: add search
> # other work
> # feat: add search
> # feat: add app
> ```
>
> *Shows:* the new commit's subject is `fixup! ` plus the subject of the commit
> `HEAD~1` named. Nothing else changed: it sits on top like any commit.
>
> **Task 2 — a rebase without `--autosquash` leaves it where it is**
>
> ```bash
> plan --root
> # pick feat: add app
> # pick feat: add search
> # pick other work
> # pick fixup! feat: add search
> ```
>
> *Shows:* the todo list in the order the commits were made, the fix as an
> ordinary `pick`. (`plan` is the helper from Setup: it runs
> `git rebase -i` and prints the todo list your editor would have shown.)
>
> **Task 3 — with `--autosquash` it moves and changes action**
>
> ```bash
> plan --autosquash --root
> # pick feat: add app
> # pick feat: add search
> # fixup fixup! feat: add search
> # pick other work
> git log --format=%s
> # other work
> # feat: add search
> # feat: add app
> cat search.js
> # s2
> ```
>
> *Shows:* two separate changes to the todo list: the commit moved under its
> target, and `pick` became `fixup`. The history now has no fix commit, the
> target kept its own message, and `search.js` holds the fixed content.
>
> *End of Try it 1. Tasks run in order. To clean up:
> `cd ../../.. && rm -rf src/try-it && unset GIT_SEQUENCE_EDITOR GIT_EDITOR`.*

> **Try it 2 — `--squash` keeps the message** · about 6 minutes
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> cat > todo.sh <<'EOF'
> #!/bin/sh
> grep '^[a-z]' "$1" |
  awk '{a=$1; $1=""; $2=""; sub(/^ +/,""); sub(/^# /,""); print a, $0}' >&2
> EOF
> chmod +x todo.sh
> export GIT_SEQUENCE_EDITOR="$PWD/todo.sh" GIT_EDITOR=true
> git init -q -b main repo && cd repo
> git config user.name tryit && git config user.email tryit@lab.local
> plan() { git rebase -q -i "$@" 2>&1 | grep -E '^(pick|fixup|squash) '; }
> echo v1 > app.js && git add -A && git commit -q -m "feat: add app"
> echo s1 > search.js && git add -A && git commit -q -m "feat: add search"
> echo o > other.js && git add -A && git commit -q -m "other work"
> echo s2 > search.js
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # other work
> # feat: add search
> # feat: add app
> ```
>
> **Task 1 — commit with `--squash` and a message of your own**
>
> ```bash
> git commit -q -a --squash HEAD~1 -m "also handle empty query"
> git log -1 --format=%s
> # squash! feat: add search
> git log -1 --format=%b | grep .
> # also handle empty query
> ```
>
> *Shows:* the subject is labelled `squash! `; the text from `-m` is the body.
>
> **Task 2 — `--autosquash` turns it into `squash`**
>
> ```bash
> plan --autosquash --root
> # pick feat: add app
> # pick feat: add search
> # squash squash! feat: add search
> # pick other work
> git log --format=%s
> # other work
> # feat: add search
> # feat: add app
> git log -n 1 --format=%B HEAD~1 | grep .
> # feat: add search
> # also handle empty query
> ```
>
> *Shows:* `squash` keeps both messages, so the combined message has the
> target's subject and your text. With `fixup` the second line would be gone.
> Here `GIT_EDITOR=true` accepted the combined message as it stood; with a real
> editor, Git opens it at this point so you can rewrite it.
>
> *End of Try it 2. Tasks run in order. To clean up:
> `cd ../../.. && rm -rf src/try-it && unset GIT_SEQUENCE_EDITOR GIT_EDITOR`.*

> **Try it 3 — `rebase.autosquash`: what it reaches and what it does not** ·
> about 8 minutes
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over). It ends with a `fixup!` commit on top.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> cat > todo.sh <<'EOF'
> #!/bin/sh
> grep '^[a-z]' "$1" |
  awk '{a=$1; $1=""; $2=""; sub(/^ +/,""); sub(/^# /,""); print a, $0}' >&2
> EOF
> chmod +x todo.sh
> export GIT_SEQUENCE_EDITOR="$PWD/todo.sh" GIT_EDITOR=true
> git init -q -b main repo && cd repo
> git config user.name tryit && git config user.email tryit@lab.local
> plan() { git rebase -q -i "$@" 2>&1 | grep -E '^(pick|fixup|squash) '; }
> echo v1 > app.js && git add -A && git commit -q -m "feat: add app"
> echo s1 > search.js && git add -A && git commit -q -m "feat: add search"
> echo o > other.js && git add -A && git commit -q -m "other work"
> echo s2 > search.js && git commit -q -a --fixup HEAD~1
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --format=%s
> # fixup! feat: add search
> # other work
> # feat: add search
> # feat: add app
> git config rebase.autosquash || echo "not set"
> # not set
> ```
>
> **Task 1 — set it, then override it for one run**
>
> ```bash
> git config rebase.autosquash true
> plan --no-autosquash --root
> # pick feat: add app
> # pick feat: add search
> # pick other work
> # pick fixup! feat: add search
> ```
>
> *Shows:* `--no-autosquash` beats the setting: the list is as if it were unset.
>
> **Task 2 — with the setting and no flag, `rebase -i` autosquashes**
>
> ```bash
> plan --root
> # pick feat: add app
> # pick feat: add search
> # fixup fixup! feat: add search
> # pick other work
> git log --format=%s
> # other work
> # feat: add search
> # feat: add app
> ```
>
> *Shows:* the setting alone is enough for an interactive rebase.
>
> **Task 3 — a plain `git rebase` does not use the setting**
>
> ```bash
> echo s3 > search.js && git commit -q -a --fixup HEAD~1
> git rebase -q --root
> git log --format=%s
> # fixup! feat: add search
> # other work
> # feat: add search
> # feat: add app
> ```
>
> *Shows:* with `rebase.autosquash` still `true`, a rebase without `-i` leaves
> the `fixup!` commit alone. The setting reaches only `rebase -i`. (On Git 2.44
> or newer an explicit `git rebase --autosquash` does work without `-i`; the
> walkthrough's Step 5 shows it.)
>
> **Task 4 — the setting takes only true or false**
>
> ```bash
> git config rebase.autosquash always
> git rebase --root 2>&1 | head -n 1
> # fatal: bad boolean config value 'always' for 'rebase.autosquash'
> git config rebase.autosquash true
> ```
>
> *Shows:* `always` is not a value this Git accepts, and the rebase stops with a
> fatal error rather than ignoring it. Put the setting back before going on.
>
> *End of Try it 3. Tasks run in order. To clean up:
> `cd ../../.. && rm -rf src/try-it && unset GIT_SEQUENCE_EDITOR GIT_EDITOR`.*

---

## Part 2 — `rerere` Through a Rebase

Demo 20 showed `rerere` recording a resolution and reusing it, in a merge and
in a rebase. Two things were left unsaid there, and this part shows them:

- A rebase replays commits one at a time, so one rebase can stop on several
  conflicts. `rerere` records one resolution per conflict, and a repeat of the
  rebase reapplies each in turn.
- `git rerere status` prints the path while the conflict is open, and nothing
  once `rerere` has reapplied the resolution, while `git status` still lists
  the path as unmerged.

### Command introduction — `git rerere` in a rebase

```bash
NAME
  git rerere -- reuse recorded resolution of conflicted merges

SYNTAX
  git config rerere.enabled true    turn recording on for this repository
  git rerere status                 paths rerere is tracking right now
  git rerere remaining              paths still unresolved
  git rerere diff                   the recorded state against the file now

OPTIONS
  (none used here; the commands above take no flags in this demo)

WHY
  A branch you rebase more than once, or several branches that hit the same
  conflict, make you resolve identical text again and again.

PRECONDITION
  `rerere.enabled` must be true BEFORE the conflict appears. A conflict met
  while it was off is never recorded (Break-Fix 3).

SCENARIOS
  Rebasing a long-running branch onto a moving `main` several times;
  rebuilding a branch after a mistake and replaying the same conflicts.

WHAT IT DOES
  At a conflict, `rerere` stores the conflicted text (the "preimage").
  When you resolve it and continue, it stores your resolution. The next
  time the same conflicted text appears, it writes your resolution into the
  file and prints
  `Resolved '<path>' using previous resolution.` The path stays unmerged:
  you run `git add` and `git rebase --continue` yourself.
```

> **Try it 4 — a two-conflict rebase, recorded and replayed** · about 10 minutes
>
> `rr` keeps only the lines `rerere` and the conflict print, so the output does
> not contain commit hashes.
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over). It makes a `feature` branch with two commits that
> both conflict with a later change on `main`, and a copy of it called
> `feature-retry`.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main repo && cd repo
> git config user.name tryit && git config user.email tryit@lab.local
> export GIT_EDITOR=true   # no editor for `--continue`
> rr() { grep -E '^(CONFLICT|Recorded|Resolved)'; }
> echo base > app.js && git add app.js && git commit -q -m "base"
> git switch -q -c feature
> echo "feature 1" > app.js && git commit -q -a -m "feature change"
> echo "feature 2" > app.js && git commit -q -a -m "feature change 2"
> git branch feature-retry
> git switch -q main
> echo "main 1" > app.js && git commit -q -a -m "main change"
> git config rerere.enabled true
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch --format='%(refname:short)'
> # feature
> # feature-retry
> # main
> git config rerere.enabled
> # true
> ```
>
> **Task 1 — the first conflict is recorded**
>
> ```bash
> git switch -q feature
> git rebase main 2>&1 | rr
> # CONFLICT (content): Merge conflict in app.js
> # Recorded preimage for 'app.js'
> git rerere status
> # app.js
> ```
>
> *Shows:* the rebase stopped on its first commit, `rerere` stored the conflicted
> text, and `rerere status` lists the path because the conflict is open.
>
> **Task 2 — resolve both conflicts**
>
> ```bash
> echo "resolved: main + feature 1" > app.js
> git add -A
> git rebase --continue 2>&1 | rr
> # Recorded resolution for 'app.js'.
> # CONFLICT (content): Merge conflict in app.js
> # Recorded preimage for 'app.js'
> echo "resolved: main + feature 2" > app.js
> git add -A
> git rebase --continue 2>&1 | rr
> # Recorded resolution for 'app.js'.
> ls .git/rr-cache | wc -l
> # 2
> ```
>
> *Shows:* continuing recorded the first resolution, and the rebase then stopped
> on the second commit with a second conflict. Two conflicts, two entries in
> `.git/rr-cache`.
>
> **Task 3 — the same rebase again, from the copy**
>
> ```bash
> git switch -q feature-retry
> git rebase main 2>&1 | rr
> # CONFLICT (content): Merge conflict in app.js
> # Resolved 'app.js' using previous resolution.
> cat app.js
> # resolved: main + feature 1
> ```
>
> *Shows:* `feature-retry` holds the same two commits `feature` held before its
> rebase, so it hits the same conflict. `rerere` wrote your resolution into the
> file at once.
>
> **Task 4 — `rerere` is done, Git is not**
>
> ```bash
> echo "rerere status: [$(git rerere status)]"
> # rerere status: []
> echo "rerere remaining: [$(git rerere remaining)]"
> # rerere remaining: []
> git status --short
> # UU app.js
> ```
>
> *Shows:* `rerere` reports nothing, because as far as it is concerned the
> work is finished. `git status` still lists `app.js` as unmerged (`UU`), since
> the resolution has not been staged. Only `git add` clears that.
>
> **Task 5 — finish, the second conflict reapplied too**
>
> ```bash
> git add -A
> git rebase --continue 2>&1 | rr
> # CONFLICT (content): Merge conflict in app.js
> # Resolved 'app.js' using previous resolution.
> cat app.js
> # resolved: main + feature 2
> git add -A
> git rebase --continue >/dev/null 2>&1
> git log --format=%s
> # feature change 2
> # feature change
> # main change
> # base
> ```
>
> *Shows:* each conflict in the repeat was resolved by its own recorded
> resolution, and the rebase finished after two `add` and two `--continue`
> steps. No editing was needed.
>
> *End of Try it 4. Tasks run in order. To clean up:
> `cd ../../.. && rm -rf src/try-it && unset GIT_EDITOR`.*

---

## Part 3 — GitHub's "Squash and merge"

**Documentation-based.** There is nothing to replay: the merge happens on
GitHub. Sources, read this session:

- Pull request merges (GitHub Docs),
  https://docs.github.com/en/pull-requests/reference/pull-request-merges, stored
  copy retrieved 2026-12-15.
- Configuring commit squashing for pull requests (GitHub Docs),
  https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests,
  stored copy retrieved 2026-11-03.

What the first page says, quoted:

- "Pull requests with squashed commits are merged using the fast-forward
  option." The same page says of the default "Merge pull request" option that
  the pull request "is merged using the --no-ff option", the behaviour of
  Demo 13. So a squash merge adds no merge commit.
- "When you squash and merge, GitHub generates a default commit message that you
  can edit."
- "The default message can include the pull request title, pull request
  description, or commit information, depending on repository settings and the
  number of commits in the pull request."
- "Squash merging works best for short-lived branches."

What the second page says about the default, quoted: the default is "the commit
title and message if the pull request contains only 1 commit" and "the pull
request title and list of commits if the pull request contains 2 or more
commits". A maintainer can instead choose "just the pull request title, the pull
request title and commit details, or the pull request title and description".

The reference page, as I could read it, does not spell out the single- versus
many-commit rule or the consequence of keeping a squashed branch alive. Two
older copies do, and I read only search-result excerpts of them:

- Enterprise Server 3.20 copy: "If you keep working on the same head branch
  after a squash merge, later pull requests can include commits that were
  already squashed into the base" (the excerpt ends there).
- Enterprise Server 3.0 copy: "If you continue to squash and merge pull requests
  for a long-running head branch, you will have to resolve the same conflicts
  repeatedly."

**Unchecked:** the current github.com wording of those two last passages, which
settings each repository has by default, and who may change the setting (the
second page does not say).

What follows from the quoted text, as reasoning and not as a quotation:

- If the repository's setting uses the pull request title as the subject, a
  team can hold pull request titles to Conventional Commits (Demo 25b) and let
  the commits inside the branch stay rough. What reaches `main` is the squashed
  commit, which is what `semantic-release` (Demo 29) reads.
- The long-lived-branch advice is where Part 2 applies: a branch kept alive
  after a squash merge is a branch you will rebase repeatedly, and `rerere`
  saves you resolving the repeated conflicts twice. It does not stop them
  recurring.
- The local counterparts are Demo 13's `git merge --squash` (you write the
  message) and this demo's `--autosquash` (you shape a branch before it opens as
  a pull request). They are not what GitHub runs, and I did not compare their
  results with GitHub's.

---

## Part 4 — Walkthrough: tidy a branch, then repeat a rebase

Two repositories, run in order: `src/taskflow/` for Steps 1–5 and
`src/rerere-test/` for Steps 6–10.

> **Note:** As in Demos 07–09 and 26–30a, every committing step begins with
> `export` lines pinning the author and committer dates, each with an explicit
> `+0000` offset, so every hash quoted here is identical on your machine. Step
> 10 ends with the `unset` that releases them.

### Step 1 — Base history, and the helper editor

The `cat` creates the same todo-list printer Part 1 used, in `src/todo.sh`.

```bash
mkdir -p ~/git-mastery-labs/30b-autosquash-rerere/src
cd ~/git-mastery-labs/30b-autosquash-rerere/src
mkdir taskflow
cd taskflow
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
cat > ../todo.sh <<'EOF'
#!/bin/sh
grep '^[a-z]' "$1" |
  awk '{a=$1; $1=""; $2=""; sub(/^ +/,""); sub(/^# /,""); print a, $0}' >&2
EOF
chmod +x ../todo.sh
export GIT_SEQUENCE_EDITOR="$PWD/../todo.sh" GIT_EDITOR=true
export GIT_AUTHOR_DATE="2024-10-02T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:00:00+0000"
echo v1 > app.js
git add -A
git commit -q -m "feat: add initial app"
export GIT_AUTHOR_DATE="2024-10-02T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:05:00+0000"
echo "search v1" > search.js
git add -A
git commit -q -m "feat: add search feature"
export GIT_AUTHOR_DATE="2024-10-02T09:10:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:10:00+0000"
echo other > other.js
git add -A
git commit -q -m "unrelated: other work"
git log --oneline
# 80ceca1 unrelated: other work
# 72f0e98 feat: add search feature
# f4c47bb feat: add initial app
```

### Step 2 — A fixup and a squash, both labelled

```bash
export GIT_AUTHOR_DATE="2024-10-02T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:15:00+0000"
echo "search v2" > search.js
git commit -q -a --fixup HEAD~1
export GIT_AUTHOR_DATE="2024-10-02T09:20:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:20:00+0000"
echo "search v3" > search.js
git commit -q -a --squash HEAD~2 -m "also handle empty query"
git log --oneline
# ea5b7ae squash! feat: add search feature
# 9331a26 fixup! feat: add search feature
# 80ceca1 unrelated: other work
# 72f0e98 feat: add search feature
# f4c47bb feat: add initial app
```

### Step 3 — `--autosquash` handles both at once

The `grep` keeps only the todo lines.

```bash
git rebase -q -i --autosquash --root 2>&1 | grep -E '^(pick|fixup|squash) '
# pick feat: add initial app
# pick feat: add search feature
# fixup fixup! feat: add search feature
# squash squash! feat: add search feature
# pick unrelated: other work
```

```bash
git log --oneline
git log --format=%B -n 1 HEAD~1
cat search.js
# 998ed06 unrelated: other work
# 947838e feat: add search feature
# f4c47bb feat: add initial app
# feat: add search feature
#
# also handle empty query
#
# search v3
```

`fixup` dropped its message and kept the target's. `squash` kept both, with
`GIT_EDITOR=true` accepting the combined text; in your own terminal, an editor
opens there.

### Step 4 — Make it the default, then switch it off once

With the setting on, `--no-autosquash` leaves the list alone; with no flag at
all, the setting does the work.

```bash
git config rebase.autosquash true
export GIT_AUTHOR_DATE="2024-10-02T09:30:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:30:00+0000"
echo "search v4" > search.js
git commit -q -a --fixup HEAD~1
git rebase -q -i --no-autosquash --root 2>&1 | grep -E '^(pick|fixup|squash) '
# pick feat: add initial app
# pick feat: add search feature
# pick unrelated: other work
# pick fixup! feat: add search feature
```

```bash
git rebase -q -i --root 2>&1 | grep -E '^(pick|fixup|squash) '
git log --oneline
# pick feat: add initial app
# pick feat: add search feature
# fixup fixup! feat: add search feature
# pick unrelated: other work
# 0ac0efb unrelated: other work
# 6418418 feat: add search feature
# f4c47bb feat: add initial app
```

### Step 5 — What the setting does not reach

> **Checkpoint:** Steps 1–5 finish the autosquash work. Steps 6–10 start a new
> repository and need nothing from these five.

A plain `git rebase`, with `rebase.autosquash` still `true`:

```bash
export GIT_AUTHOR_DATE="2024-10-02T09:40:00+0000"
export GIT_COMMITTER_DATE="2024-10-02T09:40:00+0000"
echo "search v5" > search.js
git commit -q -a --fixup HEAD~1
git rebase -q --root
git log --oneline
# e79cb7d fixup! feat: add search feature
# 0ac0efb unrelated: other work
# 6418418 feat: add search feature
# f4c47bb feat: add initial app
```

The fix is still on top. An explicit `--autosquash`, without `-i`:

```bash
git rebase -q --autosquash --root
git log --oneline
# 57c46dd unrelated: other work
# 7ec2e7f feat: add search feature
# f4c47bb feat: add initial app
```

On Git 2.56.1 the fix folded into its target. On 2.43.0 I replayed the same two
commands and the second left the history as the first did, with the `fixup!`
commit still on top, which fits the 2.44 release note quoted in Part 1.

### Step 6 — A rebase that conflicts, with `rerere` on

A new repository. `feature-retry` is a copy of `feature` made before the rebase.

```bash
cd ~/git-mastery-labs/30b-autosquash-rerere/src
export GIT_EDITOR=true
mkdir rerere-test
cd rerere-test
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
export GIT_AUTHOR_DATE="2024-10-03T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-10-03T09:00:00+0000"
echo base > app.js
git add -A
git commit -q -m "base"
git switch -q -c feature
export GIT_AUTHOR_DATE="2024-10-03T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-10-03T09:05:00+0000"
echo "feature 1" > app.js
git commit -q -a -m "feature change"
export GIT_AUTHOR_DATE="2024-10-03T09:10:00+0000"
export GIT_COMMITTER_DATE="2024-10-03T09:10:00+0000"
echo "feature 2" > app.js
git commit -q -a -m "feature change 2"
git branch feature-retry
git switch -q main
export GIT_AUTHOR_DATE="2024-10-03T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-10-03T09:15:00+0000"
echo "main 1" > app.js
git commit -q -a -m "main change"
git switch -q feature
git config rerere.enabled true
export GIT_AUTHOR_DATE="2024-10-03T09:20:00+0000"
export GIT_COMMITTER_DATE="2024-10-03T09:20:00+0000"
git rebase main 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
git rerere status
# CONFLICT (content): Merge conflict in app.js
# Recorded preimage for 'app.js'
# app.js
```

### Step 7 — Resolve both conflicts

The second block is the second conflict, met after the first `--continue`.

```bash
echo "resolved: main + feature 1" > app.js
git add -A
git rebase --continue 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
# Recorded resolution for 'app.js'.
# CONFLICT (content): Merge conflict in app.js
# Recorded preimage for 'app.js'
```

```bash
echo "resolved: main + feature 2" > app.js
git add -A
git rebase --continue 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
ls .git/rr-cache | wc -l
# Recorded resolution for 'app.js'.
# 2
```

### Step 8 — The same rebase again, from the copy

`rerere` writes the recorded resolution into the file as the rebase stops.

```bash
git switch -q feature-retry
export GIT_AUTHOR_DATE="2024-10-03T09:25:00+0000"
export GIT_COMMITTER_DATE="2024-10-03T09:25:00+0000"
git rebase main 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
cat app.js
# CONFLICT (content): Merge conflict in app.js
# Resolved 'app.js' using previous resolution.
# resolved: main + feature 1
```

### Step 9 — `rerere` reports nothing; `git status` still does

```bash
echo "rerere status: [$(git rerere status)]"
echo "rerere remaining: [$(git rerere remaining)]"
echo "rerere diff: [$(git rerere diff)]"
git status --short
# rerere status: []
# rerere remaining: []
# rerere diff: []
# UU app.js
```

### Step 10 — Finish, and release the clock

```bash
git add -A
git rebase --continue 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
cat app.js
git add -A
git rebase --continue >/dev/null 2>&1
git log --oneline
# CONFLICT (content): Merge conflict in app.js
# Resolved 'app.js' using previous resolution.
# resolved: main + feature 2
# 6ca15e5 feature change 2
# 64f96aa feature change
# e7441a6 main change
# 45e70cc base
```

```bash
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE GIT_SEQUENCE_EDITOR GIT_EDITOR
```

---

## Part 5 — Decision Guide

| Situation | Reach for | Why |
|---|---|---|
| A fix belongs in an earlier commit of an unpublished branch, no message needed | `git commit --fixup <commit>`, then `rebase -i --autosquash` | The target's message is kept, the fix's dropped |
| The fix adds something worth saying in the message | `git commit --squash <commit> -m …` | Both messages are kept for you to combine |
| You always autosquash | `git config rebase.autosquash true` | Applies to `rebase -i`; a plain `rebase` needs an explicit `--autosquash` (2.44 or newer) |
| The same branch will be rebased several times, or the same conflict recurs | `git config rerere.enabled true` before the first conflict | One resolution per conflict, reapplied on a repeat |
| The branch is already pushed and others use it | Do not rewrite it | Autosquash rewrites history (Demo 15, Demo 23a) |
| A pull request's commits are rough and the base branch should get one commit | GitHub "Squash and merge" | One commit, by fast-forward (Part 3) |
| The individual commits are worth keeping | A merge commit, or rebase and merge | Squashing discards them as separate commits |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# AUTOSQUASH
# ─────────────────────────────────────────────────────
git commit -a --fixup <commit>        # label: "fixup! <subject>"
git commit -a --squash <commit> -m "text"   # label: "squash! <subject>"
git rebase -i --autosquash <base>     # reorder and relabel
git rebase -i --no-autosquash <base>  # leave the todo list alone
git config rebase.autosquash true     # default for `rebase -i` only
git rebase --autosquash <base>        # without -i: Git 2.44 or newer

# ─────────────────────────────────────────────────────
# RERERE
# ─────────────────────────────────────────────────────
git config rerere.enabled true        # BEFORE the first conflict
git rerere status                     # lists the path only while the
                                      # conflict is open
git status --short                    # UU until you `git add`
ls .git/rr-cache | wc -l              # one entry per recorded conflict
```

---

## What You Learned

- ✅ Made a `fixup!` and a `squash!` commit and saw `--autosquash` move each
  under its target and change `pick` to `fixup` or `squash` (Try it 1, Try it 2)
- ✅ Told `fixup` from `squash` by the message that survives (Try it 2, Step 3)
- ✅ Found out what `rebase.autosquash` reaches, and that an explicit
  `--autosquash` reaches further from Git 2.44 (Try it 3, Step 5)
- ✅ Replayed a two-conflict rebase with `rerere` and read `rerere status` at
  each stage (Try it 4)
- ✅ Read, from GitHub's own pages, how "Squash and merge" merges and what its
  default message is built from (Part 3)

---

## Key Takeaways

1. **`--autosquash` makes two changes to the todo list.** The labelled commit moves under its target, and `pick` becomes `fixup` or `squash`. Neither is done at commit time.
2. **`fixup` drops the fix's message; `squash` keeps it.** With `squash` you get an editor to combine the two.
3. **`rebase.autosquash true` reaches `rebase -i`, not a plain `rebase`.** Replayed on 2.43.0 and 2.56.1. From 2.44 an explicit `--autosquash` also works without `-i`.
4. **The setting takes only `true` or `false`.** `always` stops the rebase with a fatal error.
5. **`rerere` records one resolution per conflict, including inside one rebase.** A repeat reapplies each in turn.
6. **`rerere status` empty does not mean the path is staged.** Read `git status`; run `git add` and `--continue`.
7. **`rerere` must be on before the conflict.** A resolution made while it was off is never recorded.
8. **GitHub squash-merges by fast-forward and builds the default message from repository settings and commit count.** Per GitHub's pages, read 2026-11-03 and 2026-12-15.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git commit -a --fixup <commit>` | Commit a fix labelled for `<commit>` |
| `git commit -a --squash <commit> -m "…"` | Same, keeping a message |
| `git rebase -i --autosquash <base>` | Reorder and relabel fix commits |
| `git rebase -i --no-autosquash <base>` | Override the setting once |
| `git config rebase.autosquash true` | Autosquash every `rebase -i` |
| `git config rerere.enabled true` | Record resolutions (before the conflict) |
| `git rerere status` | Paths `rerere` is tracking now |
| `git add -A && git rebase --continue` | The manual finish, after reapplication too |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `fixup!` commit stays a `pick` at the end of the todo list | `--autosquash` was not passed and the setting is off | Pass `--autosquash`, or set `rebase.autosquash true` |
| The same, with the setting on | The rebase was not interactive | Use `rebase -i`, or `--autosquash` on Git 2.44 or newer |
| The same, with the flag on | The subject after `fixup! ` matches no earlier commit (a typo, or the target was reworded) | Amend the fix commit's message to the target's current subject (Break-Fix 2) |
| The fix landed in the wrong commit | `--fixup` named the wrong commit, often `HEAD` instead of `HEAD~1` | Redo it naming the right commit (Break-Fix 1) |
| `fatal: bad boolean config value 'always' for 'rebase.autosquash'` | The setting takes only true or false | `git config rebase.autosquash true` |
| `rerere status` prints nothing but `git status` shows `UU` | `rerere` reapplied the resolution; the path is not staged | `git add -A && git rebase --continue` |
| `rerere` did not reapply a resolution | It was off at the first conflict, or the conflicted text differs | Turn it on before the first conflict; compare the text (Break-Fix 3) |

---

## Break-Fix Scenario

The setup builds one repository with three commits. Each scenario starts a
branch from `main`, so they do not affect each other.

```bash
mkdir -p ~/git-mastery-labs/30b-autosquash-rerere/src
cd ~/git-mastery-labs/30b-autosquash-rerere/src
mkdir break-fix
cd break-fix
git init -q -b main
git config user.name demoit
git config user.email demoit@lab.local
cat > ../todo.sh <<'EOF'
#!/bin/sh
grep '^[a-z]' "$1" |
  awk '{a=$1; $1=""; $2=""; sub(/^ +/,""); sub(/^# /,""); print a, $0}' >&2
EOF
chmod +x ../todo.sh
export GIT_SEQUENCE_EDITOR="$PWD/../todo.sh" GIT_EDITOR=true
export GIT_AUTHOR_DATE="2024-11-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:00:00+0000"
echo v0 > readme.txt
git add -A
git commit -q -m "chore: init"
export GIT_AUTHOR_DATE="2024-11-01T09:05:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:05:00+0000"
echo "login v1 (typo)" > login.js
git add -A
git commit -q -m "feat: add login"
export GIT_AUTHOR_DATE="2024-11-01T09:10:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:10:00+0000"
echo "logout v1" > logout.js
git add -A
git commit -q -m "feat: add logout"
git log --oneline
# fc4d285 feat: add logout
# 543c084 feat: add login
# d67a62e chore: init
```

Now run each scenario and diagnose it. No looking anything up.

**Scenario 1 — a fix meant for the login commit**

```bash
git switch -q -c s1 main
export GIT_AUTHOR_DATE="2024-11-01T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:15:00+0000"
echo "login v2 (fixed)" > login.js
git commit -q -a --fixup HEAD
git rebase -q -i --autosquash HEAD~3 2>&1 | grep -E '^(pick|fixup|squash) '
```

Before you read on: which commit does the fix end up in, and why?

**Scenario 2 — a fix commit written by hand**

```bash
git switch -q -c s2 main
export GIT_AUTHOR_DATE="2024-11-01T09:20:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:20:00+0000"
echo "login v2 (fixed)" > login.js
git commit -q -a -m "fixup! feat: add logn"
git rebase -q -i --autosquash HEAD~3 2>&1 | grep -E '^(pick|fixup|squash) '
```

Before you read on: what does the todo list show, and why?

**Scenario 3 — `rerere` switched on after the first resolution**

```bash
git switch -q -c s3 main
echo one > app.js
git add -A
git commit -q -m "add app"
git switch -q -c s3-first
echo "first side" > app.js
git commit -q -a -m "first side"
git branch s3-second
git switch -q s3
echo "main side" > app.js
git commit -q -a -m "main side"
git switch -q s3-first
git rebase s3 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
echo "resolved by hand" > app.js
git add -A
git rebase --continue >/dev/null 2>&1
git config rerere.enabled true
git switch -q s3-second
git rebase s3 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
```

Before you read on: does the second rebase reuse the resolution you made in the
first? What did you have to do first?

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Scenario 1: the fix went to the logout commit.**

```bash
git switch -q -c s1 main
export GIT_AUTHOR_DATE="2024-11-01T09:15:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:15:00+0000"
echo "login v2 (fixed)" > login.js
git commit -q -a --fixup HEAD
git rebase -q -i --autosquash HEAD~3 2>&1 | grep -E '^(pick|fixup|squash) '
# pick feat: add login
# pick feat: add logout
# fixup fixup! feat: add logout
```

```bash
git log --oneline
git show --stat --format=%s HEAD | grep -v '^$' 
# c000276 feat: add logout
# 543c084 feat: add login
# d67a62e chore: init
# feat: add logout
#  login.js  | 2 +-
#  logout.js | 1 +
#  2 files changed, 2 insertions(+), 1 deletion(-)
```

`--fixup HEAD` names the commit at the tip, `feat: add logout`, so the label
reads `fixup! feat: add logout` and the fix folded into that commit. The
`login.js` change appears in the logout commit's file list, and the login commit
still holds the old text. Nothing is broken; the wrong target was named.

Fix: name the commit that holds the bug, here `HEAD~1`:

```bash
git switch -q -c s1-fixed main
echo "login v2 (fixed)" > login.js
git commit -q -a --fixup HEAD~1
git rebase -q -i --autosquash HEAD~3 2>&1 | grep -E '^(pick|fixup|squash) '
git show --stat --format=%s HEAD~1 | grep -v '^$' 
# pick feat: add login
# fixup fixup! feat: add login
# pick feat: add logout
# feat: add login
#  login.js | 1 +
#  1 file changed, 1 insertion(+)
```

The fix is now in the login commit's changes.

**Scenario 2: nothing moved.**

```bash
git switch -q -c s2 main
export GIT_AUTHOR_DATE="2024-11-01T09:20:00+0000"
export GIT_COMMITTER_DATE="2024-11-01T09:20:00+0000"
echo "login v2 (fixed)" > login.js
git commit -q -a -m "fixup! feat: add logn"
git rebase -q -i --autosquash HEAD~3 2>&1 | grep -E '^(pick|fixup|squash) '
# pick feat: add login
# pick feat: add logout
# pick fixup! feat: add logn
```

The todo list shows the commit as an ordinary `pick` at the end. In my replay,
autosquash moves a commit only when the text after `fixup! ` matches an earlier
commit's subject, and `feat: add logn` matches none. A typed message can be
wrong in a way a `--fixup` one cannot.

Fix: correct the subject to the target's, then rebase again.

```bash
git commit -q --amend -m "fixup! feat: add login"
git rebase -q -i --autosquash HEAD~3 2>&1 | grep -E '^(pick|fixup|squash) '
git log --oneline
# pick feat: add login
# fixup fixup! feat: add login
# pick feat: add logout
# 570bbcf feat: add logout
# 9eb6e73 feat: add login
# d67a62e chore: init
```

**Scenario 3: no.**

```bash
git switch -q -c s3 main
echo one > app.js
git add -A
git commit -q -m "add app"
git switch -q -c s3-first
echo "first side" > app.js
git commit -q -a -m "first side"
git branch s3-second
git switch -q s3
echo "main side" > app.js
git commit -q -a -m "main side"
git switch -q s3-first
git rebase s3 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
echo "resolved by hand" > app.js
git add -A
git rebase --continue >/dev/null 2>&1
git config rerere.enabled true
git switch -q s3-second
git rebase s3 2>&1 | grep -E '^(CONFLICT|Recorded|Resolved)'
# CONFLICT (content): Merge conflict in app.js
# CONFLICT (content): Merge conflict in app.js
# Recorded preimage for 'app.js'
```

The first line is the conflict with `rerere` still off. The second rebase
stopped again, and `Recorded preimage` is the first sign `rerere` has seen
anything: it started recording at this conflict, not the earlier one. No
`Resolved` line appears because nothing had been recorded to reuse.

```bash
git rerere status
ls .git/rr-cache | wc -l
# app.js
# 1
```

The cache holds one entry, the preimage of the second conflict, and no
resolution.

Fix: `git config rerere.enabled true` before any conflict you may meet twice.
For this one, resolve it by hand once more and continue; the next repeat will
be reapplied.

</details>

```bash
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE GIT_SEQUENCE_EDITOR GIT_EDITOR
```

---

## Interview Prep

**Q1. What does `--autosquash` change in the todo list?**
Two things. It moves each `fixup!` or `squash!` commit directly under the commit whose subject it names, and it changes `pick` to `fixup` or `squash`. Without it the list is in commit order with every line a `pick` (Try it 1).

**Q2. Does `rebase.autosquash true` apply to every rebase?**
To every interactive one. On 2.43.0 and 2.56.1 a plain `git rebase` left a `fixup!` commit alone with the setting on (Try it 3). From Git 2.44 an explicit `--autosquash` works without `-i`, but the setting still does not.

**Q3. When do you want `squash` and when `fixup`?**
`fixup` when the fix needs no explanation: the target's message stays alone. `squash` when what you added deserves a line in the message: both are kept and an editor lets you combine them (Try it 2).

**Q4. After `rerere` reapplies a resolution, `git rerere status` is empty. Is the rebase ready to continue?**
Not yet. `rerere` is finished, but the path is still unmerged in the index until `git add`. Run `git add` and `git rebase --continue`, then look at `git status` if the next conflict does not appear (Try it 4, Task 4).

**Q5. Why might "Squash and merge" lead you to rebase a branch repeatedly, and what does `rerere` do about it?**
GitHub's pages advise squash merging for short-lived branches and note that a branch kept alive afterwards can bring conflicts back (Part 3). If you do keep one alive and rebase it repeatedly, `rerere` reuses each conflict's recorded resolution. It does not prevent the conflict.

---

## What's Next

Demo 31, GitHub Pages and hosting, is the last demo in the series. It covers
the two publishing sources, the Actions deploy workflow, publishing a build
folder to a `gh-pages` branch, and custom domains; most of it is from GitHub's
pages, not replayed. Section 7's milestone follows it.

---

## References

| Topic | Resource |
|---|---|
| `git rebase` (`--autosquash`, `rebase.autoSquash`) | https://git-scm.com/docs/git-rebase |
| `rebase.autoSquash` configuration entry (quoted in Part 1) | https://code.googlesource.com/git/+/HEAD/Documentation/config/rebase.adoc |
| Git 2.44 release notes (quoted in Part 1) | https://www.kernel.org/pub/software/scm/git/docs/RelNotes/2.44.0.adoc |
| `git commit` (`--fixup`, `--squash`) | https://git-scm.com/docs/git-commit |
| `git rerere` | https://git-scm.com/docs/git-rerere |
| Pull request merges, GitHub Docs (quoted in Part 3) | https://docs.github.com/en/pull-requests/reference/pull-request-merges |
| Configuring commit squashing, GitHub Docs (quoted in Part 3) | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests |

The `git commit`, `git rerere` and `git rebase` pages were not read this
session; they are listed as places to look, not as sources for any claim above.

---

## Appendix — Anki Cards

**30b-autosquash-rerere-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::30b-autosquash-rerere
#separator:Comma
#columns:Front,Back,Tags
"What two things does --autosquash do to a fixup! commit in the todo list?","Moves it directly under the commit whose subject it names, and changes pick to fixup. Without --autosquash it stays an ordinary pick in commit order.","demo30b autosquash todo-list"
"What is the difference between a fixup! and a squash! commit at rebase time?","fixup keeps only the target's message. squash keeps both messages and opens an editor so you can combine them.","demo30b fixup-vs-squash"
"Does rebase.autosquash true affect a plain git rebase with no -i?","No. It applies to rebase -i. An explicit git rebase --autosquash does work without -i from Git 2.44; on 2.43.0 it does not.","demo30b rebase-autosquash-config"
"What happens with git config rebase.autosquash always?","The rebase stops with: fatal: bad boolean config value 'always' for 'rebase.autosquash'. The setting takes only true or false.","demo30b rebase-autosquash-config values"
"A fixup! commit stays a pick at the end of the todo list. What is the likely cause if --autosquash was passed?","The text after 'fixup! ' matches no earlier commit's subject, for example a typo in a hand-written message or a target that was reworded.","demo30b autosquash troubleshooting"
"You ran git commit --fixup HEAD but meant the commit before it. What happens at autosquash?","The fix folds into the tip commit, not the one holding the bug. Name the right commit, for example HEAD~1.","demo30b fixup target"
"After rerere reapplies a resolution, git rerere status is empty. What is still left to do?","git status still lists the path as unmerged (UU). Run git add, then git rebase --continue.","demo30b rerere status"
"Why must rerere.enabled be true before the first conflict?","The conflicted text is recorded when the conflict appears. A conflict resolved while rerere was off is never recorded, so a repeat is not reapplied.","demo30b rerere enabled-first"
"How does GitHub's Squash and merge combine the commits, per GitHub's reference page?","Into a single commit on the base branch; the page says pull requests with squashed commits are merged using the fast-forward option.","demo30b github squash-merge"
```

---

## Appendix — Quiz

**30b-autosquash-rerere-quiz.md:**

````markdown
# Quiz — Demo 30b: Autosquash, rerere in a Rebase & Squashing at GitHub

> One correct answer per question unless stated otherwise.
> Target: 80% or above (8 of 10) before the Section 7 milestone.

---

**Q1.** What does `--autosquash` do to a `fixup!` commit in the todo list?

- A) Deletes it and applies its changes to the last commit
- B) Moves it under its target and changes `pick` to `fixup`
- C) Moves it to the end and keeps `pick`
- D) Changes `pick` to `fixup` but leaves it in place

<details>
<summary>Answer</summary>

**B** — both changes happen at rebase time (Try it 1).

</details>

---

**Q2.** Which message does the result keep after a `fixup`?

- A) Both messages, combined
- B) The fix commit's message
- C) A new message from the editor
- D) The target commit's message only

<details>
<summary>Answer</summary>

**D** — `fixup` drops the fix commit's message (Try it 2, Step 3).

</details>

---

**Q3.** With `rebase.autosquash true`, what does a plain `git rebase --root` (no `-i`) do to a `fixup!` commit?

- A) Leaves it where it is
- B) Folds it into its target
- C) Moves it but keeps `pick`
- D) Stops with an error

<details>
<summary>Answer</summary>

**A** — the setting reaches `rebase -i` only (Try it 3, Task 3).

</details>

---

**Q4.** Which statement about `git rebase --autosquash` without `-i` is correct?

- A) It never works
- B) It works only with `rebase.autosquash true`
- C) It works from Git 2.44; on 2.43.0 the `fixup!` commit stays
- D) It works only with the apply backend

<details>
<summary>Answer</summary>

**C** — per the 2.44 release notes, and replayed on both versions (Step 5).

</details>

---

**Q5.** What happens with `git config rebase.autosquash always`?

- A) It autosquashes every rebase
- B) It is treated as `true`
- C) It is ignored silently
- D) The next rebase stops with a fatal error about a bad boolean value

<details>
<summary>Answer</summary>

**D** — the setting takes only true or false (Try it 3, Task 4).

</details>

---

**Q6.** `git commit --fixup HEAD` is run when the bug is in `HEAD~1`. Where does the fix end up after autosquash?

- A) In the commit holding the bug
- B) In the tip commit, which `HEAD` named
- C) In a new commit
- D) Nowhere; autosquash refuses

<details>
<summary>Answer</summary>

**B** — the label names the commit you pointed at (Break-Fix 1).

</details>

---

**Q7.** A hand-written commit with subject `fixup! feat: add logn` is rebased with `--autosquash`. Its action is:

- A) `fixup`, under `feat: add login`
- B) `drop`
- C) `pick`, left at the end
- D) `squash`

<details>
<summary>Answer</summary>

**C** — no earlier subject matches the text after `fixup! ` (Break-Fix 2).

</details>

---

**Q8.** `rerere` has just reapplied a resolution during a rebase. What does `git rerere status` print?

- A) Nothing, while `git status` still shows the path unmerged
- B) The path, until `git add` runs
- C) The path, with the word `resolved`
- D) An error

<details>
<summary>Answer</summary>

**A** — `rerere` is done; the index is not (Try it 4, Task 4).

</details>

---

**Q9.** You resolved a conflict, then ran `git config rerere.enabled true`, then met the same conflict again. What happens?

- A) The first resolution is reapplied
- B) Git asks which resolution to use
- C) The rebase fails with a fatal error
- D) The conflict stops the rebase again, with no earlier resolution to reuse

<details>
<summary>Answer</summary>

**D** — nothing was recorded the first time (Break-Fix 3).

</details>

---

**Q10.** Per GitHub's pull-request-merges page, how are pull requests with squashed commits merged?

- A) Using the fast-forward option
- B) Using `--no-ff`
- C) With a merge commit that has two parents
- D) By rebasing each commit

<details>
<summary>Answer</summary>

**A** — quoted in Part 3; stored copy retrieved 2026-12-15.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 10/10 | Import the Anki cards and continue to Demo 31 |
| 8–9 | Review the wrong answer(s), then proceed |
| 6–7 | Re-read the relevant section, retry those questions |
| Below 6 | Re-read this demo and redo the walkthrough before proceeding |
````