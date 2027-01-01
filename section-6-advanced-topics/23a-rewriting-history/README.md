# Demo 23a — Rewriting History: `git filter-branch`, `git filter-repo` and Deep Amend

## Overview

Every demo so far treated history as append-only. Sometimes that is not
acceptable: a credential was committed, a huge file went in by mistake, or a
typo several commits back needs fixing before the branch is shared. Git has
three ways to change old commits, and this demo runs each of them:

- `git filter-branch`, the old tool that is built into Git
- `git filter-repo`, the tool Git's own manual now points to (a separate
  program, installed on its own)
- a deep amend: interactive rebase with the `edit` action, for a commit that
  is not `HEAD`

The theme is the gap between "looks removed" and "is removed". After
`filter-branch` reports success, the secret is still in the repository: a
backup ref points at the old history, the reflog keeps it, and the objects
stay until `git gc` deletes them. The Try it blocks show each of those, and
each step that removes it.

> **Back to the object model:** a commit's hash covers its tree, parents, author, committer and message, so changing one commit changes the hash of every commit after it. The fields are in Demo 05 (Part 1); Demo 05 (Part 4) shows that the old objects stay in the repository.

**What this demo covers:**

- `git filter-branch` removing a file from all history, and the three places
  the old content survives (Try it 1, 2)
- `git filter-repo`: the fresh-clone check, what it does to your `origin`
  remote, replacing text, and `--sensitive-data-removal` (Try it 3, 4). These
  need the tool; Part 2 says how to get it
- Deep amend: which later commits conflict and which replay cleanly, and what
  happens to the hashes (Try it 5)
- Why history rewriting is not the fix for a leaked credential

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`. The walkthrough in Part 3 is the continuous
lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 15 complete | Interactive rebase, `edit`, resolving a conflict mid-rebase | You can resolve a rebase conflict and run `--continue` |
| Demo 18 complete | Why a rewritten branch needs a force push | You can say why a normal `git pull` fails on rewritten history |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| `git-filter-repo` | Needed for Try it 3 and 4 and Part 3 Step 9 only; see Part 2 | `git filter-repo --version` prints a version, not an error |

> Everything here runs in throwaway repositories. Nothing in this demo changes
> your own Git configuration or any repository you own.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Where old content survives | After a rewrite the old commits can still be held by a backup ref, by the reflog and by unreferenced objects that `git gc` has not deleted (Try it 1, 2, 5) |
| `git filter-branch` | Rewrites every commit with a filter; leaves `refs/original/` by default; the three-step cleanup (Try it 1, 2) |
| `git filter-repo` | Refuses a repository that does not look like a fresh clone, removes your `origin` remote, cleans up after itself (Try it 3) |
| Text replacement and sensitive data | `--replace-text` rewrites matching text in every commit; `--sensitive-data-removal` also prints what to do next (Try it 4) |
| Deep amend | `edit` stops at an old commit; only a later commit that changes the same lines conflicts; every commit from that point gets a new hash (Try it 5) |
| Rotation | Rewriting history does not undo exposure; GitHub's page says to revoke or rotate first (Part 1) |

---

## Directory Structure

```
23a-rewriting-history/
├── README.md                          # this file
├── 23a-rewriting-history-anki.csv     # Anki flashcard deck
├── 23a-rewriting-history-quiz.md      # standalone quiz
└── src/
    ├── try-it/                        # created by the Try it units
    ├── taskflow/                      # the walkthrough's repository
    ├── origin.git/                    # a bare copy the walkthrough clones from
    ├── fresh/                         # a fresh clone for filter-repo
    └── break-fix/                     # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/taskflow/
src/origin.git/
src/fresh/
src/break-fix/
src/break-fix-origin.git/
src/bf-fresh/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 22b.*

1. You added `text=auto` and a tracked CRLF file is still CRLF in the
   repository. What do you run?
2. A merge changes a file on both branches and the file has `-merge`. What
   does the working file hold afterwards?
3. `git archive HEAD` still contains a file you marked `export-ignore` in your
   working `.gitattributes`. Why?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `git add --renormalize .` and a commit. A plain `git add -A` does not
reprocess an unchanged file.

**2.** The current branch's version, with no conflict markers, and a conflict
reported. Choose a side with `git checkout --theirs` (or `--ours`), or combine
by hand.

**3.** The rule is not committed. `git archive HEAD` reads the committed
`.gitattributes`; commit it, or pass `--worktree-attributes`.

</details>

---

## Part 1 — "Removed From History" Is Three Claims

A rewrite tool reporting success says the branch now has new commits. It does
not say the old commits are gone. Three things can still hold them:

```
the old commits  <--  a ref (a backup branch, ORIG_HEAD, a tag, a remote branch)
                 <--  the reflog (kept for a while even after the ref is gone)
                 <--  the object database (stays until git gc deletes it)
```

and a fourth place is outside your repository: every clone, fork and cached
copy that exists already. This is why GitHub's page on removing sensitive data
(read 2026-12-19; stored copy dated 2026-12-15) says to "first revoke or
rotate the secret", and that once it is revoked or rotated you "generally don't
need to rewrite repository history". It keeps rewriting for data that "can't
be revoked or rotated, such as personal data or intellectual property". The
same page lists where the data can remain: in cached views by commit hash, in
forks, and in pull requests that reference it. That page is documentation;
none of it was run here.

The Try it units below take the first three one at a time.

---

## Part 2 — Command Introductions

### Command introduction — `git filter-branch`

```
NAME
  git filter-branch — rewrite branch history by running a filter over every
  commit (the old tool, built into Git)

SYNTAX
  git filter-branch [options] -- <rev-list-options>
  git filter-branch --index-filter '<cmd>' --prune-empty -- --all

OPTIONS
  --index-filter <cmd>   run <cmd> against the index of every rewritten
                         commit; the usual choice for removing tracked files
  --prune-empty          drop a commit that becomes empty after filtering
  --force                run even when refs/original/ already exists
  -- --all               rewrite every branch and tag

WHY
  It is Git's own way to remove a file or a secret from every commit that
  ever held it, with no extra program to install.

PRECONDITION
  # The filter must give the same result each time it runs.
  # It prints a warning first and recommends git filter-repo instead; read it
  #   (Try it 1). Set FILTER_BRANCH_SQUELCH_WARNING=1 to silence it once you
  #   have.
  # It saves the old branch tips in refs/original/. Those refs keep the old
  #   history reachable (Try it 1).

SCENARIOS
  Removing an accidentally committed secret. Stripping a large file that
  should never have been tracked.

WHAT IT DOES
  Runs a process for each commit, builds new commits with the filter applied,
  moves the branches to them, and writes refs/original/refs/heads/<branch>
  pointing at the old tips. Nothing is deleted.
```

> Newer Git prints the warning as shown in Try it 1. Its exact wording has
> changed between versions, so the demo quotes only the first line.

> **Try it 1 — the secret that survives `filter-branch`** · about 7 minutes
>
> `git filter-branch` prints progress with carriage returns, so its output goes
> to a file here and the file is read afterwards.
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
> echo "app v1" > app.js && git add -A && git commit -q -m "Initial commit"
> echo "SECRET_API_KEY=sk_live_abc123xyz" > config.js
> git add -A && git commit -q -m "Add config with accidental secret"
> git rev-parse HEAD:config.js > ../blob.txt
> echo "app v2" > app.js && git add -A && git commit -q -m "Update app"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | wc -l
> # 3
> git log --oneline -- config.js | wc -l
> # 1
> ```
>
> **Task 1 — remove `config.js` from every commit**
>
> ```bash
> git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch config.js' --prune-empty -- --all > ../fb.log 2>&1
> head -n 1 ../fb.log
> # WARNING: git-filter-branch has a glut of gotchas generating mangled history
> tail -n 1 ../fb.log
> # Ref 'refs/heads/main' was rewritten
> git log --oneline | wc -l
> # 2
> git log refs/heads/main --oneline -- config.js | wc -l
> # 0
> ```
>
> *Shows:* the warning is the first line, the branch was rewritten, and the
> `main` branch no longer has a commit that touches `config.js`. The commit
> that only added it was dropped by `--prune-empty`, leaving two.
>
> **Task 2 — look for it anyway**
>
> ```bash
> git log --all --oneline -- config.js | sed 's/^[0-9a-f]* //'
> # Add config with accidental secret
> git for-each-ref --format='%(refname)' refs/original/
> # refs/original/refs/heads/main
> git cat-file -e $(cat ../blob.txt) && echo present
> # present
> git cat-file -p $(cat ../blob.txt)
> # SECRET_API_KEY=sk_live_abc123xyz
> ```
>
> *Shows:* `git log --all` walks every ref, including `refs/original/`, and finds
> the commit. The file's contents are still readable by hash. The rewrite
> changed `main` and nothing else.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

Try it 2 removes the old content one holder at a time:

> **Try it 2 — the three cleanup steps, checked one by one** · about 8 minutes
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
> echo "app v1" > app.js && git add -A && git commit -q -m "Initial commit"
> echo "SECRET_API_KEY=sk_live_abc123xyz" > config.js
> git add -A && git commit -q -m "Add config with accidental secret"
> git rev-parse HEAD:config.js > ../blob.txt
> echo "app v2" > app.js && git add -A && git commit -q -m "Update app"
> FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch config.js' --prune-empty -- --all > ../fb.log 2>&1
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git for-each-ref --format='%(refname)' refs/original/
> # refs/original/refs/heads/main
> ```
>
> **Task 1 — delete the backup ref**
>
> ```bash
> git for-each-ref --format='%(refname)' refs/original/ | xargs -n1 git update-ref -d
> git log --all --oneline -- config.js | wc -l
> # 0
> git cat-file -e $(cat ../blob.txt) && echo present
> # present
> ```
>
> *Shows:* `git log --all` no longer finds it, and the object is still there.
> Looking at the log does not prove the content is gone.
>
> **Task 2 — `git gc` alone does not remove it**
>
> ```bash
> git gc -q --prune=now
> git cat-file -e $(cat ../blob.txt) && echo present
> # present
> git log -g --oneline -- config.js | wc -l
> # 1
> ```
>
> *Shows:* the reflog still names the old commit, so `gc` treats it as
> reachable. `git log -g` walks the reflog and finds it.
>
> **Task 3 — expire the reflog, then `gc`**
>
> ```bash
> git reflog expire --expire=now --all
> git gc -q --prune=now
> git cat-file -e $(cat ../blob.txt) 2>/dev/null || echo gone
> # gone
> ```
>
> *Shows:* with the ref, the reflog entry and the unreferenced object each
> dealt with, the content is gone from this repository. (`--aggressive` is not
> needed.) It is still in every other copy of the repository, and a secret
> that was pushed has to be rotated (Part 1).
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

### Command introduction — `git filter-repo`

```
NAME
  git filter-repo — rewrite history in one pass (a separate program; the
  replacement Git's own filter-branch manual points to)

SYNTAX
  git filter-repo --path <file> --invert-paths      remove a file everywhere
  git filter-repo --replace-text <file>             replace matching text
  git filter-repo --sensitive-data-removal ...      also print what to do next
  git filter-repo --force ...                       skip the fresh-clone check

OPTIONS
  --path <p> --invert-paths   keep everything except <p>
  --replace-text <file>       a file of `literal:` or `regex:` rules, each
                              `<from>==><to>`
  --sensitive-data-removal    fetch all refs from origin first, record the
                              first changed commits, and print follow-up steps
  --force                     rewrite even if the repository does not look
                              like a fresh clone

WHY
  filter-branch's manual calls its own approach full of gotchas. filter-repo
  checks that you are working on a disposable copy, cleans up afterwards, and
  keeps the origin from being overwritten by accident.

PRECONDITION
  # It must be installed (below).
  # It refuses a repository that does not look like a fresh clone, naming a
  #   reason such as an extra reflog entry (Try it 3).
  # It removes the `origin` remote, unless --sensitive-data-removal is used
  #   (Try it 3, 4).

SCENARIOS
  Removing a file or a secret from all history. Masking text in every
  commit. Restructuring paths.

WHAT IT DOES
  Parses the history once, writes a new one, repacks the repository, and
  deletes the old objects ("now repacking/cleaning..."), in one command.
```

**Getting it.** `git-filter-repo` is a single Python script. Its INSTALL.md
(read 2026-12-19, from the project's repository) says to download that one
file, keep its name (`git-filter-repo`, no extension) and put it on your
`PATH`; most package managers also carry it. With it on `PATH`, `git filter-repo`
works as a Git command. The replays below used a checkout of the project's
default branch dated 2026-12-04, with Python 3.13 and Git 2.56.1. GitHub's page
says `--sensitive-data-removal` needs version 2.47 or later. A release
installed from your package manager may differ from what this demo shows.

> The statements below about why the tool checks for a fresh clone are from
> the project's own README ("Writing copies of the original refs to a special
> namespace within the repo does not provide a user-friendly recovery
> mechanism"); the documentation's claims about speed were not measured here.

> **Try it 3 — the fresh-clone check, a fresh clone, and your `origin`** · about
> 8 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once. The first
> line prints a message if the tool is missing and nothing if it is there.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> command -v git-filter-repo > /dev/null || echo "git-filter-repo is not on PATH: install it first (Part 2)"
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> echo "app v1" > app.js && git add -A && git commit -q -m "Initial commit"
> echo "SECRET_API_KEY=sk_live_abc123xyz" > config.js
> git add -A && git commit -q -m "Add config with accidental secret"
> echo "app v2" > app.js && git add -A && git commit -q -m "Update app"
> git tag v1 && cd .. && git clone -q --bare src origin.git
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C src log --oneline | wc -l
> # 3
> ```
>
> **Task 1 — your working repository is not a fresh clone**
>
> ```bash
> cd src
> git filter-repo --path config.js --invert-paths > ../out1.txt 2>&1; echo $?
> # 1
> head -n 3 ../out1.txt
> # Aborting: Refusing to destructively overwrite repo history since
> # this does not look like a fresh clone.
> #   (expected at most one entry in the reflog for HEAD)
> cd ..
> ```
>
> *Shows:* it stopped before changing anything, and said why: this repository
> has three reflog entries for `HEAD`, and a clone has one. (The wording is
> from this version.) The message goes on to say "use --force"; Task 4 does.
>
> **Task 2 — a fresh clone**
>
> ```bash
> git clone -q origin.git work && cd work
> git filter-repo --path config.js --invert-paths > ../out2.txt 2>&1; echo $?
> # 0
> grep -E "NOTICE|Parsed|HEAD is now" ../out2.txt
> # NOTICE: Removing 'origin' remote; see 'Why is my origin removed?'
> # Parsed 3 commits
> # HEAD is now at <h1> Update app
> ```
>
> *Shows:* it ran, and it said it removed the `origin` remote.
>
> **Task 3 — what the rewrite left**
>
> ```bash
> git log --all --oneline | sed 's/^[0-9a-f]* //'
> # Update app
> # Initial commit
> git log --all --oneline -- config.js | wc -l
> # 0
> git remote | wc -l
> # 0
> git tag
> # v1
> git cat-file -e 1792dc0aec23fe302704688b68dd0112d0cbe431 2>/dev/null || echo gone
> # gone
> cd ..
> ```
>
> *Shows:* the file is gone from every commit, the tag `v1` follows the
> rewrite, there is no `origin` any more (to push back you add it again and
> force), and the old blob is already deleted: the tool did the cleanup that
> Try it 2 did by hand. (The blob id is the same on every machine, because
> it is the id of that exact text.)
>
> **Task 4 — `--force` on the working repository**
>
> ```bash
> cd src
> git filter-repo --force --path config.js --invert-paths > ../out4.txt 2>&1; echo $?
> # 0
> git log --oneline | wc -l
> # 2
> cd ..
> ```
>
> *Shows:* `--force` skips the check and the rewrite is irreversible here:
> there is no `refs/original/` to go back to.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Try it 4 — replacing text, and `--sensitive-data-removal`** · about 8 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> command -v git-filter-repo > /dev/null || echo "git-filter-repo is not on PATH: install it first (Part 2)"
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main src && cd src
> git config user.name tryit && git config user.email tryit@lab.local
> echo "app v1" > app.js && git add -A && git commit -q -m "Initial commit"
> echo "SECRET_API_KEY=sk_live_abc123xyz" > config.js
> git add -A && git commit -q -m "Add config with accidental secret"
> echo "app v2" > app.js && git add -A && git commit -q -m "Update app"
> cd .. && git clone -q --bare src origin.git
> printf 'literal:sk_live_abc123xyz==>REMOVED\n' > repl.txt
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat repl.txt
> # literal:sk_live_abc123xyz==>REMOVED
> ```
>
> **Task 1 — replace the text in every commit**
>
> ```bash
> git clone -q origin.git work && cd work
> git filter-repo --replace-text ../repl.txt > ../out1.txt 2>&1; echo $?
> # 0
> git log --oneline | wc -l
> # 3
> git show HEAD~1:config.js
> # SECRET_API_KEY=REMOVED
> git log --all --oneline -S sk_live | wc -l
> # 0
> cd ..
> ```
>
> *Shows:* all three commits are still there; the file stays and the key text
> in it was replaced, in the commit that added it.
>
> **Task 2 — `--sensitive-data-removal`**
>
> ```bash
> git clone -q origin.git work2 && cd work2
> git filter-repo --sensitive-data-removal --path config.js --invert-paths > ../out2.txt 2>&1; echo $?
> # 0
> grep -E "^NOTICE|You rewrote|NEXT STEPS|push --force" ../out2.txt
> # NOTICE: Fetching all refs from origin to make sure we rewrite
> # You rewrote 2 (of 3) commits.
> # NEXT STEPS FOR YOUR SENSITIVE DATA REMOVAL:
> #       git push --force --mirror origin
> git remote | wc -l
> # 1
> cd ..
> ```
>
> *Shows:* before rewriting it fetched every ref from `origin`, so that other
> refs holding the data are rewritten too. It reports how many commits
> changed, and prints the follow-up steps, among them the force push. Here
> `origin` is kept. The fetch can discard local-only work, which the manual
> says a fresh clone avoids.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

### Command introduction — deep amend with `git rebase -i` and `edit`

```
NAME
  git rebase -i, with the "edit" action — stop at an old commit so it can be
  amended in place

SYNTAX
  git rebase -i --root                start from the first commit
  git rebase -i <commit>~1            start just before <commit>
  git commit --amend                  change the commit it stopped at
  git rebase --continue               replay the commits after it

OPTIONS
  edit   in the todo list, replaces `pick` for the commit to change
  GIT_SEQUENCE_EDITOR   the program that edits the todo list; a `sed`
                        command makes the whole thing scriptable

WHY
  `git commit --amend` changes only the latest commit (Demo 08). Anything older
  needs the rebase to stop there.

PRECONDITION
  # Needs a clean working folder (Demo 15).
  # Every commit after the amended one is replayed on top of it. A commit that
  #   changes the lines you amended conflicts; one that changes other lines
  #   does not (Try it 5).

SCENARIOS
  Fixing a typo or a bug introduced several commits ago, before the branch is
  shared.

WHAT IT DOES
  Replays the commits one at a time, stops at the one marked `edit`, lets you
  change and amend it, then replays the rest. Every commit from the amended
  one on gets a new hash, because a hash covers the content and the parent.
```

> **Try it 5 — one conflict, new hashes, and the old history still there** · about
> 8 minutes
>
> The typo is on the last line of `app.js`. Two later commits change that file:
> one changes a line far from the typo and one changes the typo's own line.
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
> printf 'name=taskflow\nversion=1.0\nowner=team\nregion=eu\nretries=3\nmode=dve\n' > app.js
> git add -A && git commit -q -m "Add app.js"
> echo notes > other.txt && git add -A && git commit -q -m "Add other.txt"
> sed -i.bak 's/version=1.0/version=1.1/' app.js && rm app.js.bak
> git commit -q -am "Bump version"
> sed -i.bak 's/mode=dve/mode=prod/' app.js && rm app.js.bak
> git commit -q -am "Set mode"
> git branch backup
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --oneline | sed 's/^[0-9a-f]* //'
> # Set mode
> # Bump version
> # Add other.txt
> # Add app.js
> ```
>
> **Task 1 — stop at the first commit**
>
> ```bash
> GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/edit/'" git rebase -i --root > ../r1.txt 2>&1
> test -d .git/rebase-merge && echo "stopped"
> # stopped
> git log --oneline | sed 's/^[0-9a-f]* //'
> # Add app.js
> ```
>
> *Shows:* the rebase stopped with only the first commit checked out. (The
> `sed -i.bak` form works with both GNU and macOS `sed`.)
>
> **Task 2 — fix the typo and amend**
>
> ```bash
> sed -i.bak 's/dve/dev/' app.js && rm app.js.bak
> git add -A && git commit -q --amend --no-edit
> git show HEAD:app.js | tail -n 1
> # mode=dev
> ```
>
> *Shows:* the first commit now holds the correct line.
>
> **Task 3 — continue: the replay**
>
> ```bash
> git rebase --continue 2>&1 | grep -E "CONFLICT|could not apply"
> # CONFLICT (content): Merge conflict in app.js
> # error: could not apply <h1>... Set mode
> git status --porcelain
> # UU app.js
> git log --oneline | sed 's/^[0-9a-f]* //'
> # Bump version
> # Add other.txt
> # Add app.js
> ```
>
> *Shows:* `Add other.txt` and `Bump version` were replayed without trouble:
> `Bump version` changes a line far from the amended one. Only `Set mode`
> conflicts, because it changes the very line that was amended: its change
> is `dve` to `prod` and the line now says `dev`.
>
> **Task 4 — resolve it**
>
> ```bash
> printf 'name=taskflow\nversion=1.1\nowner=team\nregion=eu\nretries=3\nmode=prod\n' > app.js
> git add app.js
> GIT_EDITOR=true git rebase --continue 2>&1 | grep Successfully
> # Successfully rebased and updated refs/heads/main.
> ```
>
> *Shows:* one conflict, one resolution. (`GIT_EDITOR=true` accepts the
> commit message as it is.)
>
> **Task 5 — every hash changed, the old commits are still there**
>
> ```bash
> git log --oneline backup..main | wc -l
> # 4
> git show HEAD~3:app.js | tail -n 1
> # mode=dev
> git show backup~3:app.js | tail -n 1
> # mode=dve
> [ "$(git rev-parse ORIG_HEAD)" = "$(git rev-parse backup)" ] && echo "ORIG_HEAD is the old tip"
> # ORIG_HEAD is the old tip
> git log --all --oneline -S dve | sed 's/^[0-9a-f]* //'
> # Set mode
> # Add app.js
> ```
>
> *Shows:* all four commits on `main` are new (none is in `backup`), including
> `Add other.txt` whose content did not change; the first one holds the
> fixed typo. And the old commits are still there, held by the `backup`
> branch and by `ORIG_HEAD`: the same point as Try it 1. A rewrite leaves the
> old history in the reflog even when you hold no branch for it.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Remove a Secret, Then Fix an Old Commit

One continuous run in `src/`, as `demoit`. Each step's block holds commands
only; the **Expected:** line says what to look for. Step 9 needs
`git-filter-repo`; the others do not.

### Step 1 — Make the repository

```bash
cd ~/git-mastery-labs/23a-rewriting-history/src
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
printf 'name=taskflow\nversion=1.0\nowner=team\nregion=eu\nretries=3\nmode=dve\n' > app.js
git add -A && git commit -q -m "Add app.js"
echo "SECRET_API_KEY=sk_live_abc123xyz" > config.js
git add -A && git commit -q -m "Add config with accidental secret"
sed -i.bak 's/version=1.0/version=1.1/' app.js && rm app.js.bak
git commit -q -am "Bump version"
sed -i.bak 's/mode=dve/mode=prod/' app.js && rm app.js.bak
git commit -q -am "Set mode"
git clone -q --bare . ../origin.git
git log --oneline | wc -l
```

**Expected:** `4`. The bare copy `origin.git` stands for the published
repository; Step 9 clones it.

### Step 2 — Remove the secret with `filter-branch`

```bash
git rev-parse HEAD~2:config.js > ../blob.txt
git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch config.js' --prune-empty -- --all > ../fb.log 2>&1
head -n 1 ../fb.log
git log --oneline | wc -l
git log refs/heads/main --oneline -- config.js | wc -l
```

**Expected:** the first line of the warning (`WARNING: git-filter-branch has a
glut of gotchas generating mangled history`), then `3` and `0`: the commit
that only added `config.js` is gone and the branch looks clean.

### Step 3 — It is not gone

```bash
git log --all --oneline -- config.js | sed 's/^[0-9a-f]* //'
git for-each-ref --format='%(refname)' refs/original/
git cat-file -e $(cat ../blob.txt) && echo present
```

**Expected:** `Add config with accidental secret`; `refs/original/refs/heads/main`;
`present`.

### Step 4 — The full cleanup

```bash
git for-each-ref --format='%(refname)' refs/original/ | xargs -n1 git update-ref -d
git reflog expire --expire=now --all
git gc -q --prune=now
git log --all --oneline -- config.js | wc -l
git cat-file -e $(cat ../blob.txt) 2>/dev/null || echo gone
```

**Expected:** `0` and `gone`. All three steps ran: the backup ref, the reflog,
then `gc`.

### Step 5 — Deep amend: stop at the first commit

```bash
git branch backup
GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/edit/'" git rebase -i --root > ../r1.txt 2>&1
test -d .git/rebase-merge && echo "stopped"
```

**Expected:** `stopped`.

### Step 6 — Fix the typo and continue

```bash
sed -i.bak 's/dve/dev/' app.js && rm app.js.bak
git add -A && git commit -q --amend --no-edit
git rebase --continue 2>&1 | grep -E "CONFLICT|could not apply"
git status --porcelain
```

**Expected:** a `CONFLICT (content): Merge conflict in app.js` line, then
`error: could not apply <hash>... Set mode`, then `UU app.js`. `Bump version`
was replayed without a conflict; `Set mode` changes the amended line.

### Step 7 — Resolve it

```bash
printf 'name=taskflow\nversion=1.1\nowner=team\nregion=eu\nretries=3\nmode=prod\n' > app.js
git add app.js
GIT_EDITOR=true git rebase --continue 2>&1 | grep Successfully
```

**Expected:** `Successfully rebased and updated refs/heads/main.`

### Step 8 — Check what changed

```bash
git log --oneline | sed 's/^[0-9a-f]* //'
git log --oneline backup..main | wc -l
git show HEAD~2:app.js | tail -n 1
```

**Expected:** `Set mode`, `Bump version`, `Add app.js`; then `3`: every commit
is new; then `mode=dev`: the amended first commit holds the fixed line. (The
`config.js` commit was removed in Step 2, so there are three.)

### Step 9 — The same removal with `filter-repo`, on a fresh clone

```bash
cd ..
git clone -q origin.git fresh
cd fresh
git filter-repo --path config.js --invert-paths > ../out9.txt 2>&1; echo $?
grep -E "NOTICE|Parsed" ../out9.txt
git log --all --oneline -- config.js | wc -l
git remote | wc -l
```

**Expected:** `0`; `NOTICE: Removing 'origin' remote; see 'Why is my origin
removed?'` and `Parsed 4 commits`; then `0` and `0`.

---

## Part 4 — Decision Guide

| Situation | What to do | Why |
|---|---|---|
| A real credential was committed and pushed | Rotate or revoke it first | History rewriting does not undo exposure (Part 1) |
| You must remove a file or text from all history | `git filter-repo` on a fresh clone | One pass, cleans up, checks that the copy is disposable (Try it 3, 4) |
| You are told to use `filter-repo` and cannot install it | `git filter-branch`, then the three cleanup steps | It is built in, and it leaves backup refs (Try it 1, 2) |
| `git log --all` is clean after `filter-branch` | Also check `refs/original/`, the reflog and the object (`git cat-file -e`) | The old history survives in all three (Try it 2) |
| A typo is several commits back, not shared yet | `git rebase -i`, mark `edit`, amend, `--continue` | Only commits that change the same lines conflict (Try it 5) |
| The rewritten branch was already pushed | Everyone else must reconcile; force push is needed | Every hash from the change onward is new (Try it 5, Demo 18) |
| `git filter-repo` refuses to run | Make a fresh clone; use `--force` only on a repository you can replace | The check exists to protect the only copy (Try it 3) |
| After `filter-repo` you cannot push | `git remote add origin <url>`, then force push | It removed `origin` (Try it 3) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# FILTER-BRANCH (built into Git)
# ─────────────────────────────────────────────────────
git filter-branch --index-filter 'git rm --cached --ignore-unmatch <file>' --prune-empty -- --all
git for-each-ref refs/original/                       # backup refs
git for-each-ref --format='%(refname)' refs/original/ | xargs -n1 git update-ref -d
git reflog expire --expire=now --all
git gc --prune=now

# ─────────────────────────────────────────────────────
# IS IT REALLY GONE?
# ─────────────────────────────────────────────────────
git log --all --oneline -- <file>        # every ref
git log -g --oneline -- <file>           # the reflog
git cat-file -e <blob-id> && echo present # the object itself

# ─────────────────────────────────────────────────────
# FILTER-REPO (separate program, on a fresh clone)
# ─────────────────────────────────────────────────────
git filter-repo --path <file> --invert-paths
git filter-repo --replace-text <rules-file>
git filter-repo --sensitive-data-removal --path <file> --invert-paths
git filter-repo --force ...              # skip the fresh-clone check

# ─────────────────────────────────────────────────────
# DEEP AMEND
# ─────────────────────────────────────────────────────
git rebase -i --root                     # or: git rebase -i <commit>~1
# mark the commit `edit`, then:
git commit --amend
git rebase --continue
```

---

## What You Learned

- ✅ Found the secret still in the repository after `filter-branch`: in a
  backup ref, the reflog and an unreferenced object (Try it 1, 2)
- ✅ Removed it with the three steps and checked each one (Try it 2)
- ✅ Saw the fresh-clone check, the removed `origin`, text replacement and
  `--sensitive-data-removal` on real runs (Try it 3, 4)
- ✅ Deep-amended a commit, saw that only the commit changing the same line
  conflicted, and that all four hashes changed (Try it 5)
- ✅ Learned that rotation, not rewriting, is the first answer to a leaked
  credential (Part 1)

---

## Key Takeaways

1. **`filter-branch` leaves the old history reachable.** Try it 1, Task 2: `git log --all` found the commit through `refs/original/refs/heads/main`, and the file's contents could still be read.

2. **Three things hold the old content, and each needs its own step.** Try it 2: deleting the backup ref was not enough, `git gc` alone was not enough (the reflog kept it), and expiring the reflog then running `gc` removed it.

3. **`git log` clean does not mean removed.** Check `git cat-file -e <blob>`: the object was present after the first two steps although `git log --all` found nothing.

4. **`filter-repo` checks for a disposable copy.** Try it 3: a repository with a longer reflog was refused, naming the reflog; a fresh clone ran. Its README gives the reason: refs written into the repository are no easy way to recover. `--force` skips the check and the rewrite is then irreversible.

5. **`filter-repo` removes `origin` and cleans up.** Try it 3: no remote afterwards, and the old blob was already gone. With `--sensitive-data-removal` it keeps `origin`, fetches every ref first and prints follow-up steps (Try it 4).

6. **Rewriting history is not the first answer to a leaked credential.** Part 1: GitHub's page says to revoke or rotate first, and lists forks, pull requests and cached views as places the data can remain (documentation, not run here).

7. **A deep amend conflicts only where later commits touch the same lines.** Try it 5: `Bump version` replayed cleanly and `Set mode` conflicted. Every commit from the amended one on had a new hash, and the old ones stayed reachable through `backup` and `ORIG_HEAD`.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git filter-branch --index-filter '<cmd>' --prune-empty -- --all` | Rewrite all history (old tool) |
| `git for-each-ref refs/original/` | Look for filter-branch's backup refs |
| `git update-ref -d <ref>` | Delete a ref |
| `git reflog expire --expire=now --all` | Drop reflog entries |
| `git gc --prune=now` | Delete unreferenced objects |
| `git cat-file -e <id>` | Succeeds if the object exists |
| `git filter-repo --path <f> --invert-paths` | Remove a file from all history |
| `git filter-repo --replace-text <file>` | Replace text everywhere |
| `git filter-repo --sensitive-data-removal ...` | Also fetch all refs and print next steps |
| `git rebase -i --root` | Interactive rebase from the first commit |
| `git rebase --continue` | Replay the rest after `edit` |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A "removed" file still turns up in `git log --all` | `refs/original/` still points at the old history | Delete those refs, then expire the reflog and `gc` |
| `git log --all` is clean but `git cat-file -e` says present | The reflog or an unpruned object still holds it | `git reflog expire --expire=now --all`, then `git gc --prune=now` |
| `Aborting: Refusing to destructively overwrite repo history since this does not look like a fresh clone.` | The repository has history a clone would not (for example more than one reflog entry) | Clone fresh and run it there, or `--force` on a repository you can replace |
| `git: 'filter-repo' is not a git command` | The script is not on `PATH`, or is not named `git-filter-repo` | Install it (Part 2) |
| `fatal: 'origin' does not appear to be a git repository` after `filter-repo` | It removed `origin` | `git remote add origin <url>` |
| A deep amend stops with a conflict | A later commit changes the amended lines | Resolve, `git add`, `git rebase --continue` |
| `git rebase -i` stops at the wrong commit | The `edit` was put on the wrong line of the todo list | `git rebase --abort` and start again |
| Teammates see odd conflicts after you pushed a rewrite | They pulled onto a rewritten history | Re-clone, or reset their branch to the new one (Demo 18) |

---

## Break-Fix Scenario

The `filter-repo` commands need the tool on `PATH`.

```bash
mkdir -p ~/git-mastery-labs/23a-rewriting-history/src/break-fix
cd ~/git-mastery-labs/23a-rewriting-history/src/break-fix
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
echo "v1" > app.js && git add -A && git commit -q -m "Initial commit"
echo "SECRET=xyz" > secret.txt && git add -A && git commit -q -m "oops, a secret"
echo "v2" > app.js && git add -A && git commit -q -m "later work"
git clone -q --bare . ../break-fix-origin.git
```

Now run each broken command, diagnose the output, and fix it. No looking
anything up.

```bash
# Command 1 — remove the secret with filter-branch and declare victory
FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch secret.txt' --prune-empty -- --all > ../fb.log 2>&1
git log --all --oneline -- secret.txt | sed 's/^[0-9a-f]* //'

# Command 2 — use filter-repo on this same repository
git filter-repo --path secret.txt --invert-paths > ../out2.txt 2>&1; echo $?
head -n 2 ../out2.txt

# Command 3 — filter-repo on a fresh clone, then push back
git clone -q ../break-fix-origin.git ../bf-fresh
cd ../bf-fresh
git filter-repo --path secret.txt --invert-paths > ../out3.txt 2>&1
git push origin main 2>&1 | head -n 1

# Command 4 — fix the first commit's content
cd ../break-fix
GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/edit/'" git rebase -i --root > ../r4.txt 2>&1
echo "v1-fixed" > app.js && git add -A && git commit -q --amend --no-edit
git rebase --continue 2>&1 | grep -E "CONFLICT|could not apply"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — declaring victory after `filter-branch`**

```
oops, a secret
```

`git log --all` still finds the commit, through `refs/original/refs/heads/main`.
Looking at the branch alone would have missed it (Try it 1).

Fix: delete the backup refs, `git reflog expire --expire=now --all`, then
`git gc --prune=now`, and check with `git cat-file -e` that the object is gone
(Try it 2).

---

**Error 2 — `filter-repo` on a repository that is not a fresh clone**

```
1
Aborting: Refusing to destructively overwrite repo history since
this does not look like a fresh clone.
```

The repository has several reflog entries, which a fresh clone does not.

Fix: run it on a fresh clone (Command 3 does), or `--force` if this repository
can be replaced (Try it 3).

---

**Error 3 — pushing after `filter-repo`**

```
fatal: 'origin' does not appear to be a git repository
```

`filter-repo` removed the `origin` remote.

Fix: `git remote add origin <url>`, then push with `--force` (the history is
new). Before forcing, remember that everyone else has to reconcile (Demo 18).

---

**Error 4 — amending the first commit when a later commit changes the same line**

```
CONFLICT (content): Merge conflict in app.js
error: could not apply <hash>... later work
```

`later work` changes `v1` to `v2`, and the line now says `v1-fixed`.

Fix: put the intended final content in `app.js` (here `v2`), `git add app.js`,
`GIT_EDITOR=true git rebase --continue`. If you give up, `git rebase --abort`.

</details>

---

## Interview Prep

**Q1. A teammate ran `git filter-branch` to remove a leaked credential and `git log` looks clean. Is it gone?**
Not necessarily. `filter-branch` saves the old tips in `refs/original/`, so `git log --all` can still find the commit, and the reflog and the object database also hold it (Try it 1, 2). Removing it from this repository takes three steps: delete the backup refs, expire the reflog, run `gc --prune=now`. The check that settles it is `git cat-file -e <blob>`. Even then it is only gone from this copy.

**Q2. A credential was pushed. Do you rewrite history?**
Rotate or revoke it first. GitHub's page says that once a secret is revoked or rotated you generally do not need to rewrite history, and it reserves rewriting for data that cannot be revoked, such as personal data. It also says the data can remain in forks, in pull requests and in cached views (documentation, not run here). If you do rewrite, use `filter-repo` on a fresh clone, with `--sensitive-data-removal` for its follow-up list (Try it 4), and tell collaborators to re-clone.

**Q3. Why does `filter-repo` refuse your working repository?**
It checks that the repository looks like a fresh clone and gives a reason: here, more than one reflog entry for `HEAD` (Try it 3). Its README explains that copies of the old refs inside the repository are not a friendly way to recover, and that a disposable clone is. `--force` skips the check, and the rewrite is then irreversible.

**Q4. What does `filter-repo` do to your remotes?**
Unless you pass `--sensitive-data-removal`, it removes `origin` and says so (Try it 3), so a push needs the remote added again. With that flag it keeps `origin`, fetches all refs first, and prints the follow-up steps, including the force push (Try it 4).

**Q5. Amending a commit five back: which later commits conflict?**
Only those that change the lines you amended, as far as Git can tell. In Try it 5 one commit replayed cleanly and the one on the same line conflicted. Every commit from the amended one on gets a new hash, so a pushed branch needs a force push and a plan for the others (Demo 18).

**Q6. Does a rewrite leave the old commits anywhere?**
Yes: the reflog, `ORIG_HEAD` and any branch you made keep them (Try it 5, Task 5), and `filter-branch` adds `refs/original/`. `filter-repo` deletes the old objects as part of its run (Try it 3).

---

## What's Next

**Next: Demo 23b — BFG Repo-Cleaner.** The third tool for removing secrets and
large files, and how it compares.

After it, Section 6 is expected to continue with garbage collection and
internals maintenance (Demo 24), and Git hooks (Demo 25a) with Husky and
commitlint (Demo 25b). None of these has been reviewed, so this list is
unchecked.

---

## References

| Topic | Resource |
|---|---|
| git-filter-branch documentation | https://git-scm.com/docs/git-filter-branch |
| git-filter-repo repository (README, INSTALL, manual) | https://github.com/newren/git-filter-repo |
| GitHub: Removing sensitive data from a repository | https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository |
| git-rebase documentation | https://git-scm.com/docs/git-rebase |

---

## Appendix — Anki Cards

**23a-rewriting-history-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::23a-rewriting-history
#separator:Comma
#columns:Front,Back,Tags
"After git filter-branch removes a file, git log --all still shows the commit. Why?","filter-branch saves the old branch tips in refs/original/, and git log --all walks every ref. The file's contents can still be read by hash.","demo23a filter-branch refs-original"
"Which three things hold old content after a rewrite?","A ref (refs/original/, a backup branch, ORIG_HEAD), the reflog, and the object database until git gc deletes the object.","demo23a rewriting-history survival"
"Name the three steps that remove filter-branch's old content from a repository.","Delete the refs/original/ refs with git update-ref -d, git reflog expire --expire=now --all, then git gc --prune=now.","demo23a filter-branch cleanup"
"Backup ref deleted and git log --all is clean. Is the object gone?","Not necessarily: the reflog still names the old commit, so gc keeps it. Check with git cat-file -e <blob-id>.","demo23a reflog gc cat-file"
"Why does git filter-repo refuse a repository?","It does not look like a fresh clone (for example more than one reflog entry for HEAD). Run it on a fresh clone, or --force on a repository you can replace.","demo23a filter-repo fresh-clone"
"Why does filter-repo check for a fresh clone, according to its README?","Copies of the old refs inside the repository are not a user-friendly way to recover; wiping a disposable clone is an easier recovery.","demo23a filter-repo design"
"What does filter-repo do to the origin remote?","It removes it and prints a notice, so a push needs git remote add origin <url> first. With --sensitive-data-removal it keeps origin.","demo23a filter-repo origin-removed"
"What does --sensitive-data-removal add?","It fetches all refs from origin first, reports the first changed commits and prints next steps, including git push --force --mirror origin.","demo23a filter-repo sensitive-data-removal"
"Which file format does --replace-text read?","Lines of 'literal:<text>==><replacement>' or 'regex:<pattern>==><replacement>'.","demo23a filter-repo replace-text"
"A real credential was pushed. What comes first?","Revoke or rotate it. GitHub's page says rewriting is then generally not needed; data can remain in forks, pull requests and cached views.","demo23a rotation secrets"
"How do you stop an interactive rebase at an old commit?","Mark it edit in the todo list (GIT_SEQUENCE_EDITOR with sed can do it), amend, then git rebase --continue.","demo23a deep-amend edit"
"After amending commit 1 of 4, which later commits conflict?","Only those that change the amended lines. One replayed cleanly and the one on the same line conflicted in the replay.","demo23a deep-amend conflicts"
"After a deep amend, which hashes change?","Every commit from the amended one on, even those whose content did not change, because a hash covers the parent. Their old versions stay reachable through the reflog and ORIG_HEAD.","demo23a deep-amend hashes"
"How do you see that filter-repo cleaned up after itself?","git cat-file -e <blob-id> fails: the old object was already deleted, with no reflog or gc steps by hand.","demo23a filter-repo auto-cleanup"
```

---

## Appendix — Quiz

**23a-rewriting-history-quiz.md:**

````markdown
# Quiz — Demo 23a: Rewriting History

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 23b.

---

**Q1.** After `git filter-branch` removes a file, `git log --all` still shows
the commit. Why?

- A) The filter did not run
- B) `refs/original/` still points at the old history
- C) `git log --all` ignores rewritten commits
- D) The file was renamed

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 2.

</details>

---

**Q2.** You deleted the `refs/original/` refs, and `git log --all` is clean.
What does `git cat-file -e <blob>` say?

- A) The object is present: the reflog still holds it
- B) The object is gone
- C) It is an error
- D) It depends on the branch

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 1.

</details>

---

**Q3.** Which sequence removes the old content from the repository?

- A) `git push --force`
- B) `git gc --prune=now` alone
- C) Delete the backup refs, expire the reflog, then `git gc --prune=now`
- D) Run `filter-branch` again

<details>
<summary>Answer</summary>

**C** — Try it 2: `gc` alone left it because of the reflog.

</details>

---

**Q4.** `git filter-repo` aborts with "does not look like a fresh clone". What
do you do?

- A) Run it on a fresh clone
- B) Reinstall Git
- C) Delete `.git`
- D) Nothing; it cannot be run on a repository

<details>
<summary>Answer</summary>

**A** — Try it 3. `--force` is for a repository you can replace.

</details>

---

**Q5.** After a plain `git filter-repo` run, what has happened to `origin`?

- A) It points at the rewritten history
- B) It is unchanged
- C) It is renamed `upstream`
- D) It is removed

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2. A push needs `git remote add origin` first.

</details>

---

**Q6.** What does `--sensitive-data-removal` do that a plain run does not?

- A) It rotates the credential
- B) It fetches all refs from `origin` first and prints follow-up steps
- C) It deletes the remote repository
- D) It skips the fresh-clone check

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 2.

</details>

---

**Q7.** A secret was pushed. What does GitHub's page say to do first?

- A) Rewrite history with `filter-branch`
- B) Delete the repository
- C) Revoke or rotate the secret
- D) Ask the team to re-clone

<details>
<summary>Answer</summary>

**C** — Part 1 (documentation, not run here).

</details>

---

**Q8.** In a rule file for `--replace-text`, which line replaces literal text?

- A) `sk_live_abc123xyz -> REMOVED`
- B) `literal:sk_live_abc123xyz==>REMOVED`
- C) `replace sk_live_abc123xyz REMOVED`
- D) `s/sk_live_abc123xyz/REMOVED/`

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 1.

</details>

---

**Q9.** Which command stops an interactive rebase at the first commit, with
the `edit` action chosen by a script?

- A) `git rebase --continue`
- B) `git commit --amend`
- C) `git rebase -i <commit>`
- D) `GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/edit/'" git rebase -i --root`

<details>
<summary>Answer</summary>

**D** — Try it 5, Task 1.

</details>

---

**Q10.** After amending the first of four commits, which later commit
conflicts?

- A) All of them
- B) None
- C) Only those that change the amended lines
- D) Only the last one

<details>
<summary>Answer</summary>

**C** — Try it 5, Task 3: `Bump version` replayed cleanly, `Set mode` did not.

</details>

---

**Q11.** After the amend, which hashes changed?

- A) Only the amended commit
- B) Every commit from the amended one on
- C) None
- D) Only commits that conflicted

<details>
<summary>Answer</summary>

**B** — Try it 5, Task 5: all four were new.

</details>

---

**Q12.** After a deep amend, where is the old history still reachable?

- A) Nowhere
- B) Only on the remote
- C) In `refs/original/`
- D) In the reflog and `ORIG_HEAD`, and any branch you made

<details>
<summary>Answer</summary>

**D** — Try it 5, Task 5.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 23b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````