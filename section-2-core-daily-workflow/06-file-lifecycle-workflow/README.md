# Demo 06 — File Lifecycle & Basic Workflow

## Overview

In Section 1 you built Git's internal machinery from scratch — blobs,
trees, commits, the index, HEAD, and branch refs — using plumbing commands.
In Demo 05 you ran your first `git commit` and saw it do the same work as
`write-tree`, `commit-tree`, and `update-ref`, internally, in one command.

Section 2 starts here. The commands are the same ones you will type in
every real Git session. The difference from Section 1 is perspective:
instead of examining what happens inside `.git/objects/`, you are now
working from the outside — editing files, checking status, staging changes,
and committing — on a real project with a realistic structure.

This demo covers the complete file lifecycle: every state a tracked file
can be in, how to move between states deliberately, and the daily workflow
patterns that keep a repository clean and readable.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1 and 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder, so you can do
any of them, in any order, before or after the walkthrough.

**What this demo covers:**

- The four file lifecycle states — untracked, staged, modified, unmodified
- `git status` — reading it precisely, including the short format
- `git add` — all useful patterns for daily work
- `git add -p` — staging individual hunks of a file
- `git commit` — message discipline, what makes a good commit
- `git restore --staged` — unstaging files (requires HEAD; introduced here)
- `git restore <file>` — discarding working directory changes
- `git show HEAD:<file>` and `git show :<file>` — reading a file's
  committed and staged versions
- A comparison of `git restore --staged`, `git restore` and
  `git rm --cached` — which area each one fixes
- A realistic multi-file project workflow from first file to third commit

> **Checkpoint note:** This demo has two halves. Part 1 is concepts — the
> four lifecycle states, how to read `git status -s` and a diff, and which
> command moves a file where. Parts 2–4 are hands-on — the commands, a
> walkthrough, and a decision guide. A checkpoint after Part 1 marks a
> natural place to stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 1 complete | Demos 01–05 done; Section 1 milestone passed | `git log --oneline` and `git cat-file` work |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 06 uses its own isolated repository — `src/taskflow/`.
> It does not depend on any repo from a previous demo.
> The project is a small Node.js task manager called `taskflow`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| **Untracked** | A file in your working directory that Git has never seen — it does not exist in the index (staging area) or in any past commit. |
| **Unmodified** | A tracked file whose contents in your working directory perfectly match the index and the `HEAD` commit. |
| **Modified** | A tracked file whose working-directory contents differ from the index — either entirely unstaged, or edited again after part of it was staged. |
| **Staged** | A file (or specific hunk) whose current snapshot has been added to the index via `git add` and is prepped to be included in the next commit. |
| **`git status`** | Introduced in Demo 03 (default long format, the three sections, the untracked list). Here it goes further: the high-density short format (`-s`) and its two-column codes, the branch line (`-sb`), and how its output maps onto the four lifecycle states. |
| **`git add` patterns** | How and when to stage changes using explicit file paths (`git add <file>`), current directory scope (`.`), the entire repository tree (`-A`), or interactive hunk selection (`-p`). |
| **`git commit`** | How Git records a snapshot of staged changes into project history, along with best practices for writing clear, actionable commit messages vs. unhelpful ones. |
| **`git restore --staged`** | Unstages a file by clearing its snapshot from the index, returning it back to modified or untracked state. |
| **`git restore <file>`** | Discards working directory changes, resetting the file back to its last staged or committed version. *(Caution: uncommitted, unstaged edits are permanently erased.)* |
| **`git add -p`** | Interactively reviews and stages individual "hunks" (blocks) of code within a single file, allowing you to create clean, atomic commits even if multiple changes were made. |
| **`git show :<file>`** | Inspects and displays the exact state of a file as it currently exists inside the Git index (staging area), before it gets committed to history. |
| **restore --staged vs restore vs rm --cached** | Which area each command fixes (the index, the working directory, or tracking itself), and why each needs a different starting state. |

---

## Directory Structure

```
06-file-lifecycle-workflow/
├── README.md                             # this file
├── 06-file-lifecycle-workflow-anki.csv   # Anki flashcard deck
├── 06-file-lifecycle-workflow-quiz.md    # standalone quiz
└── src/
    ├── try-it/                           # Try-it labs (created when you run one)
    ├── taskflow/                         # isolated repo for this demo
    └── break-fix/                        # Break-Fix (created when run)
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 05.*

1. You run `git commit-tree <tree> -m "message"` and the command succeeds.
   Is the commit now part of your repository's history? What additional
   step is required?

2. What does `.git/HEAD` contain in normal attached state? What does it
   contain in detached HEAD state?

3. You run `git update-ref refs/heads/main $COMMIT_2` after previously
   running `git update-ref refs/heads/main $COMMIT_1`. What does
   `cat .git/refs/heads/main` now show, and what happened to `$COMMIT_1`?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** No. `git commit-tree` writes a commit object to `.git/objects/` and
returns its hash, but nothing points to it — no branch, no HEAD resolution.
The commit is unreachable from any ref. The additional step is
`git update-ref refs/heads/<branch> <commit-hash>`, which writes the hash
into the branch file, making the commit the tip of that branch.

**2.** Normal (attached): `.git/HEAD` contains `ref: refs/heads/main` — a
symbolic reference to the current branch file. Detached: `.git/HEAD`
contains a commit hash directly. Detached HEAD occurs when you check out
a specific commit hash, a tag, or a remote branch directly (Demo 11
covers it in full).

**3.** `cat .git/refs/heads/main` shows `$COMMIT_2`'s hash — the branch
now points to the second commit. `$COMMIT_1` still exists as an object in
`.git/objects/` and is still reachable (as the parent of `$COMMIT_2`);
the branch pointer moved forward to `$COMMIT_2` but nothing deleted or
modified `$COMMIT_1`.

</details>

---

## Part 1 — The Four File Lifecycle States

**A real-life picture first.** Think of preparing a document to send to
a client. Your **desk** holds the draft you are typing right now (the
working directory). The **outbox tray** holds the pages you have chosen
to send next (the index, also called the staging area). The **filing
cabinet** holds pages already filed, each one a saved snapshot (the
commits; `HEAD` is the newest one on your current branch). Section 1
built these three places with plumbing commands; the four lifecycle
states below describe where one file sits among them.

```
┌───────────────────────┐ ┌───────────────────────┐ ┌───────────────────────┐
│ DESK                  │ │ OUTBOX TRAY           │ │ FILING CABINET        │
│ (working directory)   │ │ (index / staging)     │ │ (commits)             │
│                       │ │                       │ │                       │
│ the files you are     │ │ the changes you chose │ │ saved snapshots:      │
│ editing right now     │ │ for the next snapshot │ │ A ─ B ─ C             │
│                       │ │                       │ │       ▲ you are here  │
└───────────────────────┘ └───────────────────────┘ └───────────────────────┘

         ── git add ──►                ── git commit ──►
  A page moves from the desk to the tray with git add, and from the tray
  to the cabinet with git commit.
```

Every file in a Git repository is always in exactly one of four states.
Understanding these states is what makes `git status` readable rather
than confusing.

```
┌──────────────────────────────────────────────────────────────────────┐
│  THE FOUR FILE LIFECYCLE STATES — FORWARD PROGRESSION                │
│                                                                      │
│                   git add                git commit                  │
│   UNTRACKED ───────────► STAGED ───────────────────────► UNMODIFIED  │
│                            ▲                                 │       │
│                            │ git add (re-stage)  (edit file) │       │
│                            │                                 ▼       │
│                            └──────────────────────────── MODIFIED    │
│                                                                      │
│  UNTRACKED   Git has never seen this file. git status shows "??"     │
│  STAGED      Current version is in .git/index. git status: "A "/"M " │
│  MODIFIED    Working directory differs from the index. Shows " M".   │
│  UNMODIFIED  Working dir = index = HEAD. Not shown by git status.    │
│                                                                      │
│  This diagram shows only the FORWARD path: add → commit → edit →     │
│  add again. The undo commands (git restore, git restore --staged and │
│  git rm --cached) move a file BACKWARD through these same states;    │
│  the comparison at the end of Part 2 shows which one goes where.     │
└──────────────────────────────────────────────────────────────────────┘
```

Where each state actually lives. The box names `git restore` and
`git restore --staged`; both are introduced in Part 2, and here they
only show which way a change travels:

```
┌────────────────────────────────────────────────────────────────────────┐
│  THE THREE AREAS — WHERE EACH STATE ACTUALLY LIVES                     │
│                                                                        │
│  WORKING DIRECTORY        INDEX (.git/index)       REPOSITORY          │
│  (your actual files)      (the staging area)       (.git/objects)      │
│  ┌──────────────┐  add    ┌──────────────┐  commit ┌──────────────┐    │
│  │ file on disk │────────►│ staged       │────────►│ committed    │    │
│  │              │◄────────│ version      │◄────────│ version      │    │
│  └──────────────┘ restore └──────────────┘ restore └──────────────┘    │
│                   <file>                   --staged                    │
│                                                                        │
│  UNTRACKED   exists ONLY in working directory — no index entry,        │
│              no commit                                                 │
│  STAGED      exists in working directory AND index — index entry       │
│              may or may not match the last commit yet                  │
│  MODIFIED    exists in all three, but working directory ≠ index        │
│  UNMODIFIED  exists in all three, and all three MATCH exactly          │
│                                                                        │
│  Every command in this demo does exactly one of these things:          │
│    git add               working directory  →  index                   │
│    git commit            index              →  repository              │
│    git restore <file>    index              →  working directory       │
│                          (copies the index's version OVER the          │
│                           working directory — why it's destructive)    │
│    git restore --staged  repository (HEAD)  →  index                   │
│                          (copies HEAD's version over the index —       │
│                           or removes the index entry if the file       │
│                           was never in HEAD at all)                    │
└────────────────────────────────────────────────────────────────────────┘
```

### What git status --short means

`git status --short` (or `git status -s`) shows two fixed-width columns before
each filename. Position 1 is always the index status; position 2 is always
the working tree status. A space in a column means "nothing to report there":

```
Position: 1 2  filename
           X Y  filename

X = index status    (left)  — index vs HEAD
Y = working tree    (right) — working dir vs index
```

```
Output    X(left)   Y(right)  Meaning
─────────────────────────────────────────────────────────────────────
??        ?         ?         Untracked — Git has never seen this file
A         A         (space)   Staged new file — in index, not in HEAD
M         M         (space)   Modification staged, working dir matches index
 M        (space)   M         Modified on disk, NOT yet staged
MM        M         M         Staged change + further unstaged change on top
AM        A         M         New file staged, then modified again
 D        (space)   D         Deleted from disk, deletion not yet staged
D         D         (space)   Deletion staged (next commit deletes the file)
```

**Real-time use cases for `git status -s`:**

```
When -s is better than the long form:

1. Many files changed — 20 modified files fills the screen with verbose
   help text. git status -s shows all 20 in compact form.

2. Working fast — you want a quick sanity check between edits without
   reading "use git add... use git restore..." every time.

3. In scripts — use --porcelain for guaranteed stable output across Git
   versions, but -s works for quick interactive one-liners.

4. Shell prompts — many prompts parse git status -s to count staged/
   unstaged files and display them inline (e.g. "main !2 +1").

When to use the long form:
  - You are new to a repo and want Git's own contextual hints.
  - You are explaining state to someone else who needs the context.
  - You are unsure what state you are in.
```

### The unmodified state is invisible

Git does not show unmodified files in `git status`. An empty `git status`
output after a commit does not mean Git forgot your files — it means all
tracked files are in the unmodified state (working directory = index = HEAD).
This is normal and correct.

---

### Reading the diff output — and doing it in VS Code

The unified diff format is worth learning. It is identical in the terminal,
on GitHub/GitLab pull requests, and in VS Code's Source Control view. Once
you can read it, every environment becomes immediately readable. This is the
real diff from Step 6 of the walkthrough:

```
diff --git a/src/tasks.js b/src/tasks.js      ← which file changed
index 72eabcb..d790e92 100644                  ← old blob hash..new blob hash
--- a/src/tasks.js                             ← "before" version
+++ b/src/tasks.js                             ← "after" version
@@ -11,3 +11,8 @@ class TaskManager {         ← hunk header
 }                                             ← context line (unchanged)
                                               ← context line (blank)
 module.exports = TaskManager;                 ← context line (unchanged)
+                                              ← line ADDED (blank)
+TaskManager.prototype.done = function(id) {   ← line ADDED
+  const task = this.tasks.find(t => t.id === id);  ← line ADDED
+  if (task) task.done = true;                 ← line ADDED
+};                                            ← line ADDED

Hunk header:  @@ -11,3 +11,8 @@
  -11,3 = in the OLD file, hunk starts at line 11, spans 3 lines
  +11,8 = in the NEW file, hunk starts at line 11, spans 8 lines
  Difference (8 - 3 = 5) = net lines added in this hunk

Line prefixes:
  (space) = unchanged context line — shown for orientation
  +       = line added in the new version
  -       = line removed from the old version
```

**The same diff in VS Code:** Open Source Control panel (`Ctrl+Shift+G`),
click any modified file. Green = added lines, red = removed lines,
no highlight = context. Click the split icon in the diff header for a
side-by-side view. The same information, just color-coded instead of `+`/`-`.

---

### `git diff` — which two areas does each form compare?

The three forms of `git diff` you will use daily differ only in which
two areas they put side by side:

```
git diff             INDEX → WORKING DIR   unstaged changes
git diff --cached    HEAD  → INDEX         staged changes (the next commit)
git diff HEAD        HEAD  → WORKING DIR   staged and unstaged together

Memory rule: no flag = unstaged, --cached = staged, HEAD = both together.
```

`git diff HEAD` compares the last commit with the working directory
and never looks at the index (the git-diff documentation describes
this form as the changes in your working tree relative to the named
commit). It therefore shows staged and unstaged edits together, but a
change you staged and then reverted on disk is invisible to it.

> **Try it 1 — staged and modified at once: the `"MM"` state** · about 3 minutes
>
> A project with one commit. `git restore --source=HEAD` (Part 2) here only
> puts the file on disk back to HEAD's content. The `index` line shows blob
> hashes, which depend only on the file contents, so yours match.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> git add -A
> git commit -q -m "Initial project structure"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — stage an edit, then restore the file from HEAD**
>
> ```bash
> echo "marker" >> src/index.js
> git add src/index.js
> git restore --source=HEAD src/index.js
> git status -s
> # MM src/index.js   <- two letters: staged and modified
> git diff HEAD
> # (prints nothing: the file on disk matches HEAD)
> git diff --cached
> # diff --git a/src/index.js b/src/index.js
> # index 9e710a3..3ab63b0 100644
> # --- a/src/index.js
> # +++ b/src/index.js
> # @@ -2,3 +2,4 @@ const TaskManager = require('./tasks');
> #  const tm = new TaskManager();
> #
> #  module.exports = tm;
> # +marker
> ```
>
> *Shows:* the file on disk is back at HEAD, yet the index still holds the
> edit, so `git diff HEAD` is empty while `git diff --cached` shows it.
>
> **Task 2 — clean up**
>
> ```bash
> git restore --staged src/index.js
> git status -s
> # (prints nothing: clean tree again)
> ```
>
> *Shows:* `git restore --staged` brings the index back to HEAD; nothing is
> left to report.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** the change is staged, so `git diff --cached` shows
> it; the file on disk equals HEAD, so `git diff HEAD` prints
> nothing. Only the index differs, and `git diff HEAD` does not read
> the index.

> **Checkpoint:** Part 1 covers the concepts — you can stop here and
> resume at Part 2 without losing anything. Parts 2–4 are hands-on: the
> commands, the walkthrough, and the decision guide.

---

## Part 2 — Command Introductions

Five commands are the subject of this demo. `git add` and `git commit`
were taught in Demos 04 and 05; here you add `git add -p` and the
message discipline around `git commit`. Each block below introduces
one command, and the **Try it** units after it let you run it yourself.
Every unit builds its own throwaway repository, so you can read a block
without having run anything; blob hashes depend only on file contents,
so the ones you see are the ones you get. After the five commands, a
comparison subsection puts `git restore --staged`, `git restore` and
`git rm --cached` side by side. Part 3 uses the commands in order.

### Command introduction — `git status`

> **Introduced in Demo 03; here it goes further.** Demo 03 taught the
> default long format: the three sections and the untracked list. This
> block adds the short format and its two-column codes, the branch line,
> and the mapping onto the four lifecycle states. It does not repeat the
> basic reading.

```
NAME
  git status — show the state of the working directory and staging area
  (introduced in Demo 03; extended here)

SYNTAX
  git status              full output with explanations
  git status -s           short format (XY columns)
  git status -sb          short format plus a branch line
  git status --porcelain  machine-readable short format (stable across
                          Git versions)

OPTIONS
  -s, --short    two status columns before each filename: index (left)
                 and working tree (right)
  -b, --branch   add a "## <branch>" line to the short format
  --porcelain    like -s, but the format is guaranteed stable for scripts

WHY
  Demo 03 showed you how to read it. This demo adds what makes it fast:
  the two-column short format, a branch line, and the lifecycle states.
  It does not change anything — it only reports state. Run it
  constantly; there is no cost to running it too often.

PRECONDITION
  # Requires: a Git repository. Outside one it fails with "fatal: not a
  #   git repository (or any of the parent directories): .git".

SCENARIOS
  Real life: before handing in your work you glance at the desk and the
  outbox tray: what is still being written, what is ready to send, and
  what is lying around that you never meant to include.
  Check state before staging anything: git status
  Quick overview while working:        git status -s
  A script that needs stable output:   git status --porcelain

WHAT IT DOES
  Same three-way comparison as in Demo 03 (HEAD vs index, index vs
  working directory, paths not in the index). New here: a file can appear
  in both the staged and unstaged columns (`"MM"`) if it was staged, then
  modified again, and each column letter corresponds to a lifecycle state
  (below). Read-only.
```

> **Try it 2 — `git status`: untracked, then modified** · about 4 minutes
>
> Four files on disk and no commit yet, then the first commit and an edit.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## No commits yet on main
> # ?? README.md
> # ?? package.json
> # ?? src/
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — before the first commit**
>
> ```bash
> git status
> # On branch main
> #
> # No commits yet
> #
> # Untracked files:
> #   (use "git add <file>..." to include in what will be committed)
> #     README.md
> #     package.json
> #     src/
> #
> # nothing added to commit but untracked files present (use "git add" to track)
> ```
>
> *Shows:* `No commits yet` and every file untracked: nothing is tracked
> until `git add`.
>
> **Task 2 — commit, then edit a file**
>
> ```bash
> git add -A
> git commit -q -m "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const task = this.tasks.find(t => t.id === id);
>   if (task) task.done = true;
> };
> EOF
> git status
> # On branch main
> # Changes not staged for commit:
> #   (use "git add <file>..." to update what will be committed)
> #   (use "git restore <file>..." to discard changes in working directory)
> #     modified:   src/tasks.js
> #
> # no changes added to commit (use "git add" and/or "git commit -a")
> git status -sb
> # ## main
> #  M src/tasks.js
> ```
>
> *Shows:* after the commit the edit appears under `Changes not staged for
> commit`; the short form is one line per file plus a branch line.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** the long form spells out the next command to type; the
> short form is the same information in two columns. `" M"` (space, then M)
> means modified on disk and not staged.

---

### Command introduction — `git restore --staged`

```
NAME
  git restore --staged — restore a file's index entry to its HEAD version,
                         effectively unstaging the file

SYNTAX
  git restore --staged <file>    unstage one file
  git restore --staged .         unstage everything currently staged

OPTIONS
  --staged   act on the index (restore it from HEAD) instead of the
             working directory

WHY
  In Demo 04 you used git rm --cached to remove files from the index in a
  repo with no commits yet. Now that commits exist, git restore --staged
  is the right tool for unstaging — it restores the index entry to the
  last committed version (HEAD) rather than removing the entry entirely.
  The file stays on disk either way. No working directory content is lost.

PRECONDITION
  # Requires: at least one commit (HEAD must be resolvable). In a repo
  #   with no commits it fails with "fatal: could not resolve 'HEAD'" —
  #   use git rm --cached <file> there instead (Demo 04).
  # The file should currently be staged. On a file that is not staged it
  #   is a silent no-op: exit status 0, no output, nothing changes.

SCENARIOS
  Real life: you put a page in the outbox tray by mistake. Taking it back
  out leaves the page on your desk; it just will not go out with the
  next batch.
  Unstage a modification to a tracked file: git restore --staged <file>
    → the index goes back to HEAD's version; status shows " M"
  Unstage a brand-new file that was never committed:
    → the index entry is removed; status shows "??"; the file stays on disk
  Unstage everything at once: git restore --staged .
    → tracked files become " M", new files become "??"; every working
      directory edit is untouched

WHAT IT DOES
  For a file that EXISTS in HEAD: reads its version from HEAD, writes that
  into .git/index over the staged version. Status shows " M".
  For a file that does NOT exist in HEAD (new, never committed): removes
  the file's entry from .git/index entirely. Status shows "??". This
  matches git rm --cached for new files.
  In both cases the working directory file is untouched. The previously
  staged blob stays in .git/objects/ but is now unreachable; git gc
  removes it after gc.pruneExpire (default 2 weeks; Demo 03 teaches
  git gc and its settings).

  vs git rm --cached: restore --staged puts HEAD's version back (needs
  HEAD); rm --cached removes the entry entirely (no HEAD needed). Use
  restore --staged for day-to-day unstaging once commits exist.
```

> **Try it 3 — `git restore --staged`: unstage a file** · about 3 minutes
>
> A project with one commit.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> git add -A
> git commit -q -m "Initial project structure"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — unstage a tracked file**
>
> ```bash
> echo "## Usage" >> README.md
> git add README.md
> git status -s
> # M  README.md
> git restore --staged README.md
> git status -s
> #  M README.md
> git restore README.md
> ```
>
> *Shows:* the tracked file goes back to modified (`" M"`); the edit is
> still on disk.
>
> **Task 2 — unstage a brand-new file**
>
> ```bash
> echo "DEBUG=1" > config.env
> git add config.env
> git status -s
> # A  config.env
> git restore --staged config.env
> git status -s
> # ?? config.env
> ls config.env
> # config.env
> ```
>
> *Shows:* the new file goes back to untracked (`"??"`) and is still on
> disk.
>
> **Task 3 — clean up**
>
> ```bash
> rm config.env
> git status -s
> # (prints nothing: clean tree again)
> ```
>
> *Shows:* `rm` removes the file Git never tracked; nothing else is left.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** the tracked file goes back to modified (`" M"`); the new
> file goes back to untracked (`"??"`). Neither file disappeared from disk.

> **Try it 4 — `git restore --staged` with no commit yet** · about 2 minutes
>
> A repository with no commits: there is no `HEAD` to restore from.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## No commits yet on main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — try to unstage**
>
> ```bash
> echo "hello" > n.txt
> git add n.txt
> git restore --staged n.txt
> # fatal: could not resolve 'HEAD'
> ```
>
> *Shows:* with no commit there is no `HEAD` version to put back, so the
> command fails. (Git 2.43.0 printed `could not resolve HEAD`, without the
> quotes.)
>
> **Task 2 — the tool for this case**
>
> ```bash
> git rm --cached n.txt
> # rm 'n.txt'
> git status -s
> # ?? n.txt
> ```
>
> *Shows:* `git rm --cached` drops the index entry and needs no `HEAD`; the
> file stays on disk.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Black-box command:** `git init` creates an empty repository
> (`-b main` names its first branch). It is used here only to get a
> repository with no commits; the command is taught in Demo 02.

> **Observation:** with no commit there is no HEAD to restore the index
> from, so `git restore --staged` fails; `git rm --cached n.txt` is the
> tool there (Demo 04).

---

### Command introduction — `git restore`

```
NAME
  git restore — restore working directory files to a known state

SYNTAX
  git restore <file>                 restore a file to its staged version
  git restore --source=HEAD <file>   restore a file to HEAD's version
  git restore .                      restore all modified files

OPTIONS
  --source=<commit>   take the content from that commit instead of the
                      index (default source: the index)

WHY
  You edited a file, made a mess, and want to undo all working directory
  changes back to the last staged or committed version. git restore
  <file> is the precise, scoped way to do this — it touches only the
  working directory, not the index or any commits.

PRECONDITION
  # Requires: the file must be tracked (in the index or in HEAD). An
  #   untracked path fails loudly — "error: pathspec '<file>' did not
  #   match any file(s) known to git", exit status 1 — because there is
  #   nothing in the index or HEAD to restore it from.
  # Caution: destructive. Discarded edits are in no commit and not in the
  #   reflog; there is no undo through Git. Run git diff first.

SCENARIOS
  Real life: you scribbled all over a draft and want the clean copy
  back. You copy the page from the outbox tray over the one on your
  desk, and the scribbles are gone for good.
  Discard all edits to one file since the last git add:
    git restore src/app.js
  Discard all working directory changes across tracked files:
    git restore .
  Restore to HEAD's version, bypassing the index:
    git restore --source=HEAD src/app.js
    This differs from plain git restore only when the file has a staged
    change that is not committed yet: plain restore uses the staged
    version, --source=HEAD goes straight to the last commit.

WHAT IT DOES
  Copies the file's content from the index (or from --source) into the
  working directory, overwriting what is there. It does NOT touch the
  index — staged content is unaffected — and creates no commits or
  objects. Discarded changes are not recoverable through Git (an editor's
  local history may still have them).

  vs git restore --staged: --staged fixes the index and leaves the working
  directory alone; plain restore fixes the working directory and leaves
  the index alone. To undo both:
    git restore --staged <file> && git restore <file>
```

> **Try it 5 — `git restore`: discard changes on disk** · about 3 minutes
>
> A project with one commit. The `index` line shows blob hashes, which
> depend only on the file contents, so yours match.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> git add -A
> git commit -q -m "Initial project structure"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — discard an edit**
>
> ```bash
> echo "## Usage" >> README.md
> git diff README.md
> # diff --git a/README.md b/README.md
> # index e94cd6d..7ad23ce 100644
> # --- a/README.md
> # +++ b/README.md
> # @@ -3,3 +3,4 @@ A lightweight task management CLI.
> #
> #  ## Installation
> #  npm install -g taskflow
> # +## Usage
> git restore README.md
> git status -s
> # (prints nothing: the file matches the index again)
> ```
>
> *Shows:* the file on disk is back to what the index holds; the status is
> empty.
>
> **Task 2 — a file Git has never heard of**
>
> ```bash
> echo "DEBUG=1" > config.env
> git restore config.env
> # error: pathspec 'config.env' did not match any file(s) known to git
> rm config.env
> ```
>
> *Shows:* `restore` only works on paths Git knows; an untracked file is
> refused.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Try it 6 — `git restore` with and without `--source`** · about 4 minutes
>
> A line is staged and another is added on disk, so the index and the
> working directory differ.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> git add -A
> git commit -q -m "Initial project structure"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — plain restore copies the index back**
>
> ```bash
> echo "staged" >> README.md
> git add README.md
> echo "disk" >> README.md
> git restore README.md
> tail -1 README.md
> # staged
> git status -s
> # M  README.md
> ```
>
> *Shows:* plain `git restore` takes the version from the index: the staged
> line survives, the disk line is gone.
>
> **Task 2 — --source=HEAD copies the last commit**
>
> ```bash
> echo "disk2" >> README.md
> git restore --source=HEAD README.md
> tail -1 README.md
> # npm install -g taskflow
> git status -s
> # MM README.md
> ```
>
> *Shows:* `--source=HEAD` takes HEAD's version for the file and leaves the
> index alone, so the file is `"MM"`.
>
> **Task 3 — clean up**
>
> ```bash
> git restore --staged README.md
> git restore README.md
> git status -s
> # (prints nothing: clean tree again)
> ```
>
> *Shows:* unstage first, then discard what is left on disk.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** plain `git restore` brought back the staged line;
> `--source=HEAD` brought back HEAD's last line and left the staged
> change in the index, so the file is now `"MM"`.

---

### Command introduction — `git show` (brief)

```
NAME
  git show — display a file's content as of a commit or of the index

SYNTAX
  git show HEAD:<file>   a file's content as of the last commit
  git show :<file>       a file's current STAGED version (the index)

OPTIONS
  none — HEAD:<file> and :<file> are revision:path arguments, not flags.

WHY
  A quick single command to look at one specific version of a file without
  checking anything out. This demo uses it (Step 8) to compare HEAD's, the
  index's, and the working directory's versions of the same file. Full
  depth — commit inspection, diff output, and every git show variant — is
  Demo 07's subject; this is just enough to use it here.

PRECONDITION
  # Requires: a commit for HEAD:<file>, and the path present in that
  #   version. A missing path fails with "fatal: path '<file>' does not
  #   exist in 'HEAD'". For :<file> a missing path fails with "fatal: path
  #   '<file>' does not exist (neither on disk nor in the index)".

SCENARIOS
  Real life: before sending a report you compare the copy in the filing
  cabinet, the one in the outbox tray and the one on your desk, without
  moving any of them.
  Compare the three versions of a file before deciding whether to restore
  or commit. Read exactly what is staged, without opening the file on disk.

WHAT IT DOES
  Reads the blob for that path from the given commit's tree (HEAD:<file>)
  or from the index (:<file>) and prints it. The leading colon with no
  revision before it is the syntax for the index. Read-only.
```

> **Try it 7 — one file, three versions: HEAD, index, disk** · about 3 minutes
>
> A staged `done()` method plus a later edit on disk.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> git add -A
> git commit -q -m "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const task = this.tasks.find(t => t.id === id);
>   if (task) task.done = true;
> };
> EOF
> git add src/tasks.js
> sed -i "1i // version 0.1.0" src/tasks.js
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> # MM src/tasks.js
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — count `done` in each version**
>
> ```bash
> git show HEAD:src/tasks.js | grep -c "prototype.done"
> # 0
> git show :src/tasks.js | grep -c "prototype.done"
> # 1
> grep -c "prototype.done" src/tasks.js
> # 1
> ```
>
> *Shows:* HEAD does not have the method (0); the index and the disk both do
> (1).
>
> **Task 2 — read the first line of each**
>
> ```bash
> git show :src/tasks.js | head -1
> # class TaskManager {
> head -1 src/tasks.js
> # // version 0.1.0
> ```
>
> *Shows:* the version comment exists only on disk: the index version starts
> with `class`.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** three versions, three different answers. HEAD has no
> `done()`; the index has it but no comment; the disk has both.

---

### Command introduction — `git add -p`

```
NAME
  git add -p — interactively stage individual hunks within a file

SYNTAX
  git add -p              review all unstaged changes interactively
  git add -p <file>       review changes in one specific file

OPTIONS
  -p, --patch   go through each hunk and ask what to do. Answers:
    y  stage this hunk                n  do not stage this hunk
    a  stage this and all later hunks d  skip this and all later hunks
    q  quit — leave the rest unstaged e  edit the hunk by hand
    s  split into smaller hunks (offered only when the hunk can be split)
    ?  show all options
    j J K g /   move between hunks

WHY
  The scenario in the walkthrough — a done() method AND a version comment
  in the same file, but only the done() method belongs in the next commit
  — is exactly what git add -p exists for. Instead of staging everything
  (git add <file>) or nothing, it walks you through each change so you
  decide precisely what goes into the commit.

PRECONDITION
  # Requires: unstaged changes. With none it prints "No changes.".
  # Hunks are groups of nearby changed lines. Changes with no unchanged
  #   line between them form ONE hunk, and s cannot split it (the prompt
  #   is [y,n,q,a,d,e,p,P,?], with no s) — use e to edit it by hand. Nearby
  #   changes with an unchanged line between them also share a hunk, but
  #   there s is offered and splits it. Edits far enough apart (7
  #   unchanged lines in this demo) arrive as separate hunks.

SCENARIOS
  Real life: you fixed a typo and also started rewriting a paragraph on
  the same page. You send the typo fix today and keep the rewrite on
  your desk.
  Stage one change from a file with several unrelated changes:
    git add -p src/tasks.js
  Stage part of a larger refactor as its own logical commit:
    git add -p src/app.js

WHAT IT DOES
  Reads the diff between the working directory and the index, splits it
  into hunks, and prompts for each. After you answer, the index contains
  exactly the hunks you said y to; everything else stays as unstaged
  working directory changes.
```

> **Try it 8 — `git add -p`: stage one hunk of two** · about 4 minutes
>
> Two separate edits in one file. The `printf` types the answers `n` and `y`
> for you, so they are not echoed: the next hunk starts on the same line as
> the prompt. The `index` line shows blob hashes, which depend only on the
> file contents, so yours match. Long output lines are wrapped.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> mkdir src
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
>
> ## Installation
> npm install -g taskflow
> EOF
> cat > package.json << 'EOF'
> {
>   "name": "taskflow",
>   "version": "0.1.0",
>   "description": "Lightweight task management CLI",
>   "main": "src/index.js"
> }
> EOF
> cat > src/index.js << 'EOF'
> const TaskManager = require('./tasks');
> const tm = new TaskManager();
>
> module.exports = tm;
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() {
>     this.tasks = [];
>   }
>   add(title) {
>     this.tasks.push({ id: this.tasks.length + 1, title, done: false });
>   }
>   list() {
>     return this.tasks;
>   }
> }
>
> module.exports = TaskManager;
> EOF
> git add -A
> git commit -q -m "Initial project structure"
> sed -i "1i // version 0.1.0" src/tasks.js
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const task = this.tasks.find(t => t.id === id);
>   if (task) task.done = true;
> };
> EOF
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> #  M src/tasks.js
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — answer n, then y**
>
> ```bash
> printf 'n\ny\n' | git add -p src/tasks.js
> # diff --git a/src/tasks.js b/src/tasks.js
> # index 72eabcb..5c6ad7f 100644
> # --- a/src/tasks.js
> # +++ b/src/tasks.js
> # @@ -1,3 +1,4 @@
> # +// version 0.1.0
> #  class TaskManager {
> #    constructor() {
> #      this.tasks = [];
> # (1/2) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? @@ -11,3 +12,8 @@
> #   class TaskManager {
> #  }
> #
> #  module.exports = TaskManager;
> # +
> # +TaskManager.prototype.done = function(id) {
> # +  const task = this.tasks.find(t => t.id === id);
> # +  if (task) task.done = true;
> # +};
> # (2/2) Stage this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]?
> git status -s
> # MM src/tasks.js
> ```
>
> *Shows:* the first hunk (the comment) stays unstaged, the second
> (`done()`) is staged, so the file is `"MM"`. (Git 2.43.0 offered fewer
> keys in the prompt: no `k`, `K`, `p` or `P`.)
>
> **Task 2 — check what was staged**
>
> ```bash
> git diff --cached --stat
> #  src/tasks.js | 5 +++++
> #  1 file changed, 5 insertions(+)
> git diff --stat
> #  src/tasks.js | 1 +
> #  1 file changed, 1 insertion(+)
> ```
>
> *Shows:* the index holds the 5 added `done()` lines; the disk still has
> the version comment as the only unstaged change.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** two hunks, because 7 unchanged lines separate the two
> edits. The index now holds only `done()`; the comment is still an
> unstaged change on the right-hand `M`.

---

### `git restore --staged`, `git restore` and `git rm --cached` — which area does each one fix?

You have now met all three, so this is the place to compare them. They
all "undo" something, but each one fixes a different place, and mixing
them up either does nothing or throws work away.

**A real-life picture.** You put a page in the outbox tray, then kept
scribbling on the copy on your desk. *Restore --staged* takes the page
back out of the tray: the desk copy, scribbles and all, stays on the
desk. *Restore* copies the tray page over the desk copy, so the
scribbles are gone. *Rm --cached* tells the filing system to stop
tracking the page at all: the desk copy stays, but Git no longer keeps
track of it.

The same picture with Git's states (this is the diagram Part 1 used to
carry; it belongs here, after all three commands are introduced):

```
┌────────────────────────────────────────────────────────────────────────────┐
│  UNDOING A STATE — WHICH COMMAND GOES WHERE                                │
│                                                                            │
│   STAGED ─────────────────────────────────────► MODIFIED                   │
│      │        git restore --staged                 │                       │
│      │        (file already exists in HEAD)        │ git restore <file>    │
│      │                                             │ (discard — working    │
│      │ git restore --staged                        │ dir only)             │
│      │ (file is NEW, never committed)              ▼                       │
│      │ — or: git rm --cached (same result)    UNMODIFIED                   │
│      ▼                                                                     │
│   UNTRACKED                                                                │
│                                                                            │
│  THE KEY DISTINCTION, drawn out precisely:                                 │
│                                                                            │
│    git restore --staged <file>   → touches the INDEX only                  │
│                                    STAGED → MODIFIED   (if in HEAD)        │
│                                    STAGED → UNTRACKED  (if new file)       │
│                                                                            │
│    git restore <file>            → touches the WORKING DIRECTORY only      │
│                                    MODIFIED → UNMODIFIED                   │
│                                    NEVER goes to UNTRACKED — that          │
│                                    would require removing the              │
│                                    file's index entry too, which           │
│                                    plain git restore never does            │
│                                                                            │
│    git rm --cached <file>        → touches the INDEX only, removes         │
│                                    the entry entirely (not restored        │
│                                    to HEAD's version — just gone)          │
│                                    new file:      STAGED → UNTRACKED       │
│                                    file in HEAD:  a staged deletion        │
│                                    ("D ") plus an untracked file           │
└────────────────────────────────────────────────────────────────────────────┘
```

**What is the same, what differs:**

| | `git restore --staged <file>` | `git restore <file>` | `git rm --cached <file>` |
|---|---|---|---|
| Changes the index | Yes — copies HEAD's version in (removes the entry for a new file) | No | Yes — removes the entry |
| Changes the working directory | No | Yes — overwritten from the index | No |
| Needs a commit (HEAD) | Yes | No — the file must be in the index | No |
| Result for a file already in HEAD | `" M"` — the edit stays on disk | The unstaged edit is gone | `"D "` plus `"??"` — a staged deletion and an untracked file |
| Destructive | No | **Yes** — discarded edits cannot be recovered through Git | No, but it stages a deletion |
| Typical use | "Keep this out of the next commit" | "Throw away my edits" | "Stop tracking this file" |

- **Same:** all three work on one path and none creates a commit.
- **Differ:** which of the two areas (index, working directory) they
  change, whether they need HEAD, and whether anything is lost.

The two `restore` forms also differ in what they copy from where:

```
git restore <file>       copies INDEX → WORKING DIR   discards my unstaged
                         (destructive)                edits
git restore --staged     copies HEAD  → INDEX         unstages my changes
```

Which one do I use?

```
┌───────────────────────────────────────────────────────────────────────┐
│ What do you want to do with the file?                                 │
│   │                                                                   │
│   ├── keep it out of the next commit, keep my edits                   │
│   │       ──► git restore --staged <file>                             │
│   │                                                                   │
│   ├── throw my unstaged edits away                                    │
│   │       ──► git restore <file>                                      │
│   │                                                                   │
│   └── stop tracking it, keep the file on disk                         │
│           ──► git rm --cached <file>                                  │
└───────────────────────────────────────────────────────────────────────┘
```

> **Try it 9 — three ways to undo, side by side** · about 5 minutes
>
> The same file handled three ways.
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
> rm -rf try-it && mkdir try-it && cd try-it
> git init -q -b main
> git config user.name tryit
> git config user.email tryit@lab.local
> echo "line1" > f.txt
> git add f.txt
> git commit -q -m "Add f.txt"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — `restore --staged`: line2 staged, line3 on disk**
>
> ```bash
> echo "line2" >> f.txt
> git add f.txt
> echo "line3" >> f.txt
> git status -s
> # MM f.txt
> git restore --staged f.txt
> git status -s
> #  M f.txt
> cat f.txt
> # line1
> # line2
> # line3
> git restore f.txt
> ```
>
> *Shows:* only the index changed; both lines are still on disk.
>
> **Task 2 — `restore`: the same start**
>
> ```bash
> echo "line2" >> f.txt
> git add f.txt
> echo "line3" >> f.txt
> git restore f.txt
> git status -s
> # M  f.txt
> cat f.txt
> # line1
> # line2
> git restore --staged f.txt
> git restore f.txt
> ```
>
> *Shows:* only the disk changed; the staged line survived and line3 is
> gone.
>
> **Task 3 — `rm --cached` from a clean tree**
>
> ```bash
> git rm --cached f.txt
> # rm 'f.txt'
> git status -s
> # D  f.txt
> # ?? f.txt
> cat f.txt
> # line1
> git restore --staged f.txt
> ```
>
> *Shows:* the file leaves the index but stays on disk: staged deletion plus
> untracked.
>
> **Task 4 — `rm --cached` refuses on the `"MM"` state**
>
> ```bash
> echo "line2" >> f.txt
> git add f.txt
> echo "line3" >> f.txt
> git rm --cached f.txt
> # error: the following file has staged content different from both the
> # file and the HEAD:
> #     f.txt
> # (use -f to force removal)
> git restore --staged f.txt
> git restore f.txt
> ```
>
> *Shows:* Git refuses because the staged content differs from both HEAD and
> the file.
>
> ---
> *End of Try it 9. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** read what each method left behind. After
> `restore --staged` the file is `" M"` (right-hand column only): all
> three lines are still on disk. After `restore` the right-hand column
> is clear and `line3` is gone, but the staged `line2` is still in the
> index. After `rm --cached` the file is deleted from the index (`"D "`)
> and still on disk (`"??"`). The fourth case shows Git protecting
> you: `rm --cached` refuses when the staged content matches neither
> the file nor HEAD, because removing the entry would lose the staged
> version.

---

## Part 3 — Walkthrough: Real Project from First File to Third Commit

The project is `taskflow` — a small Node.js task manager. You are the
first developer. Nothing exists yet. After each step, the **Expected**
line says what you should see. Commit hashes depend on the clock, so
yours will differ.

### Step 1 — Initialize the repository

```bash
cd ~/git-mastery-labs/06-file-lifecycle-workflow
mkdir -p src
cd src
mkdir taskflow
cd taskflow
git init -b main

# Set identity — git commit needs user.name and user.email to fill in the
# author and committer fields; without them it fails with
# "Author identity unknown".
git config user.name "demoit"
git config user.email "demoit@lab.local"

# Confirm clean state — nothing tracked, nothing staged
git status
```

> **Black-box command:** `git init -b main` creates an empty repository
> whose first branch is named `main`. It is used here only to get one;
> the command is taught in Demo 02.

**Expected:** `git status` prints `On branch main`, `No commits yet`, and
`nothing to commit (create/copy files and use "git add" to track)`.

### Step 2 — Create the project files

```bash
mkdir -p src

cat > README.md << 'EOF'
# taskflow
A lightweight task management CLI.

## Installation
npm install -g taskflow
EOF

cat > package.json << 'EOF'
{
  "name": "taskflow",
  "version": "0.1.0",
  "description": "Lightweight task management CLI",
  "main": "src/index.js"
}
EOF

cat > src/index.js << 'EOF'
const TaskManager = require('./tasks');
const tm = new TaskManager();

module.exports = tm;
EOF

cat > src/tasks.js << 'EOF'
class TaskManager {
  constructor() {
    this.tasks = [];
  }
  add(title) {
    this.tasks.push({ id: this.tasks.length + 1, title, done: false });
  }
  list() {
    return this.tasks;
  }
}

module.exports = TaskManager;
EOF
```

**Expected:** no output — four files now exist on disk.

### Step 3 — Observe the untracked state

```bash
# All files are untracked — Git sees them but is not tracking them
git status
git status -s
```

**Expected:** `git status` shows `No commits yet` and an `Untracked
files:` section listing `README.md`, `package.json`, and `src/`, ending
with `nothing added to commit but untracked files present (use "git add"
to track)`. `git status -s` prints `"??" README.md`, `"??" package.json`, and
`"??" src/`. `"??"` = untracked: Git sees these files but has no history for
them.

### Step 4 — Stage the files and observe the staged state

```bash
# Stage everything for the initial commit
git add -A

git status
git status -s
```

**Expected:** `git status` shows a `Changes to be committed:` section
with the hint `(use "git rm --cached <file>..." to unstage)` (there is no
commit yet, so no `restore`), and four `new file:` lines — `README.md`,
`package.json`, `src/index.js`, `src/tasks.js`. `git status -s` prints
four lines starting `"A "` (`"A " README.md`, …). `"A "` = added to the index
(a staged new file); the left column is the index status.

### Step 5 — Make the first commit

```bash
git commit -m "Initial project structure

Add README, package.json, and core task manager implementation.
- TaskManager class with add() and list() methods
- Entry point wired to TaskManager instance"

git status
```

**Expected:** `[main (root-commit) <hash>] Initial project structure`,
then `4 files changed, 28 insertions(+)` and four `create mode 100644`
lines (`README.md`, `package.json`, `src/index.js`, `src/tasks.js`).
`git status` then prints `On branch main` and `nothing to commit, working
tree clean` — all four files are now unmodified: working dir = index =
HEAD.

> **Commit message discipline:** The first line (subject) is a concise
> imperative summary under 72 characters. A blank line separates it from
> the body. The body explains *why* and *what*, not *how* (the code shows
> how). A message like "initial commit" or "added files" is not useful —
> anyone reading the log three months later cannot tell what changed or why.

### Step 6 — Edit a file and observe the modified state

```bash
# Add a done() method to TaskManager
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.done = function(id) {
  const task = this.tasks.find(t => t.id === id);
  if (task) task.done = true;
};
EOF

git status
git status -s

# Confirm what changed
git diff src/tasks.js
```

**Expected:** `git status` shows `Changes not staged for commit:` with the
hints to `git add` and `git restore`, and `modified:   src/tasks.js`,
ending `no changes added to commit (use "git add" and/or "git commit
-a")`. `git status -s` prints `" M" src/tasks.js` — the space in the left
column means nothing is staged; the M in the right column means the
working directory differs from the index. `git diff` shows the hunk
`@@ -11,3 +11,8 @@ class TaskManager {` with five added lines: a blank
line and the four lines of the `done()` method.

### Step 7 — Stage the change and observe the staged-modified state

```bash
git add src/tasks.js

git status -s
git status
git diff --cached src/tasks.js

# Make another edit WITHOUT staging it — add a version comment at the TOP
# of the file. It goes at the top on purpose: the two edits sit far apart,
# so Step 10 sees them as two separate hunks.
{ echo "// version 0.1.0"; cat src/tasks.js; } > src/tasks.js.tmp
mv src/tasks.js.tmp src/tasks.js

git status -s

git diff              # unstaged only
git diff --cached     # staged only
git diff HEAD         # total: both changes combined
```

**Expected:** after `git add`, `git status -s` prints `"M " src/tasks.js` —
M in the LEFT column means the modification is staged, and the space on
the right means the working directory matches the staged version. `git
status` shows only `Changes to be committed:` with `modified:
src/tasks.js`. `git diff --cached` shows the `done()` addition (`@@ -11,3
+11,8 @@`) — this is what the next commit would contain. After the second
edit, `git status -s` prints `"MM" src/tasks.js`: BOTH columns are set — a
staged change and a further unstaged change on top. `git diff` shows only
the new comment (`@@ -1,3 +1,4 @@`, `+// version 0.1.0`); `git diff
--cached` still shows only `done()`; `git diff HEAD` shows both hunks
(`@@ -1,3 +1,4 @@` and `@@ -11,3 +12,8 @@`) because it compares HEAD
with the working directory directly.

### Step 8 — Inspect all three versions before deciding what to do

```bash
# Version 1 — HEAD (last committed version)
git show HEAD:src/tasks.js

# Version 2 — Index (staged version)
# Leading colon = read from the index (not HEAD, not disk)
git show :src/tasks.js

# Version 3 — Working directory
cat src/tasks.js

git status -s
```

**Expected:** HEAD's version is the original class only — no `done()`
method and no version comment. The index version is the class WITH the
`done()` method and WITHOUT the comment. The working directory version
has the comment on the first line AND the `done()` method. `git status
-s` still prints `"MM" src/tasks.js`.

> `git show :filename` (colon prefix, no commit ref) reads the file's
> current staged version directly from `.git/index` — the only way to
> see exactly what is staged for a specific file.

Current picture:

```
HEAD:     original class only
Index:    class + done() method       ← staged in Step 7
Workdir:  comment + class + done()    ← comment added at the top
```

### Step 9 — Unstage with git restore --staged

```bash
# Decision: you want to stage only done() without the version comment.
# First, unstage everything back to HEAD:
git restore --staged src/tasks.js

git status -s

# Verify all three areas after the restore:
git show HEAD:src/tasks.js   # HEAD: original (unchanged)
git show :src/tasks.js       # Index: back to HEAD's version
cat src/tasks.js             # Working dir: still has the comment + done()
```

**Expected:** `git status -s` prints `" M" src/tasks.js` — nothing staged, the
working directory differs. The HEAD and index versions are now identical
(no `done()`); the working directory is untouched (comment and `done()`).

What happened to the blob that was staged (the `done()` version)? It
still exists in `.git/objects/` — `git restore --staged` never deletes
blobs. But it is now unreachable: nothing in the index, any commit, or
any ref points to it. `git gc` removes it after `gc.pruneExpire` (default
2 weeks; `git gc` and its settings are Demo 03's subject).

### Step 10 — Use git add -p to stage only the done() method

```bash
git status -s

git add -p src/tasks.js
# hunk 1 of 2 — the version comment:   type n
# hunk 2 of 2 — the done() method:     type y

git status -s
git diff --cached src/tasks.js    # shows done() only — correct
git diff src/tasks.js             # shows the version comment only

git show :src/tasks.js            # index: class + done(), no comment
cat src/tasks.js                  # working dir: comment + class + done()
```

**Expected:** the first `git status -s` prints `" M" src/tasks.js`. `git
add -p` shows two hunks in turn, each ending with a prompt like `(1/2)
Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]?` (Git 2.43.0 listed fewer keys). Hunk 1 is `@@ -1,3 +1,4 @@`
with `+// version 0.1.0` — answer `n`. Hunk 2 is `@@ -11,3 +12,8 @@ class
TaskManager {` with the `done()` method — answer `y`. Afterward `git
status -s` prints `"MM" src/tasks.js`: the left M is `done()` staged, the
right M is the version comment still unstaged. `git diff --cached` shows
`done()` only; `git diff` shows the version comment only, which will NOT
be committed. `git show :src/tasks.js` has `done()` without the comment;
`cat` shows both.

### Step 11 — Discard the unwanted working directory change

```bash
# The version comment is on disk but not staged. You do not want it.
# Always confirm what will be discarded first:
git diff src/tasks.js

git restore src/tasks.js

git status -s
cat src/tasks.js
git show :src/tasks.js
```

**Expected:** `git diff` shows the version comment — it is permanently
discarded if you proceed. After `git restore`, `git status -s` prints `M
src/tasks.js` (left M only): `done()` is staged and the working directory
now matches the index. `cat` shows the class and the `done()` method, and
the first line is `class TaskManager {` — the version comment is gone.
`git show :src/tasks.js` matches.

> **WARNING:** `git restore` discards working directory changes permanently.
> They are NOT in any commit and are NOT in the reflog.
> Always run `git diff` first to confirm what you are discarding.

### Step 12 — Make a clean second commit

```bash
# done() is already staged cleanly from Steps 10-11.
git diff --cached   # confirm: done() method only — version comment absent

git commit -m "Add done() method to TaskManager

Mark a task as complete by ID. Returns silently if the ID
does not exist — no error thrown, consistent with list() behavior."

git log --oneline
```

**Expected:** `git diff --cached` shows the `done()` addition only. The
commit prints `[main <hash>] Add done() method to TaskManager` and `1
file changed, 5 insertions(+)`. `git log --oneline` lists two commits,
newest first: `Add done() method to TaskManager`, then `Initial project
structure`.

### Step 13 — Add a new file and make a third commit

```bash
cat > src/storage.js << 'EOF'
const fs = require('fs');
const FILE = '.tasks.json';

function load() {
  if (!fs.existsSync(FILE)) return [];
  return JSON.parse(fs.readFileSync(FILE, 'utf8'));
}

function save(tasks) {
  fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
}

module.exports = { load, save };
EOF

git status -s

git add src/storage.js
git status -s

git commit -m "Add file-based storage layer

Persist tasks to .tasks.json in the working directory.
Enables tasks to survive between process restarts."

git log --oneline
```

**Expected:** the first `git status -s` prints `"??" src/storage.js` — a
new, untracked file. After `git add` it prints `"A " src/storage.js`. The
commit prints `[main <hash>] Add file-based storage layer`, `1 file
changed, 13 insertions(+)`, and `create mode 100644 src/storage.js`. `git
log --oneline` lists three commits, newest first.

### Step 14 — Verify the final state

```bash
# Clean working tree
git status

# Three commits, all files unmodified
git log --oneline

# Five tracked files
git ls-files
```

**Expected:** `git status` says `On branch main` and `nothing to commit,
working tree clean`. `git log --oneline` lists the three commits.
`git ls-files` lists `README.md`, `package.json`, `src/index.js`,
`src/storage.js`, and `src/tasks.js`.

---

## Part 4 — Decision Guide: Which Command Moves a File Between States?

Every lifecycle transition with the command that causes it:

| From | To | Command | What happens |
|---|---|---|---|
| Untracked | Staged | `git add <file>` | Blob created, index entry created |
| Staged | Untracked | `git rm --cached <file>` | Index entry removed; blob stays in `.git/objects/`. For a file already in HEAD it also stages the file's deletion (`"D "`) |
| Staged | Modified | `git restore --staged <file>` | Index restored to HEAD version; working dir unchanged |
| Modified | Staged | `git add <file>` | New blob created (or reused if no change); index updated |
| Staged | Unmodified | `git commit` | Commit created; index and working dir now match HEAD |
| Unmodified | Modified | Edit the file | Working dir changes; index and HEAD unchanged |
| Modified | Unmodified | `git restore <file>` | Working dir overwritten from index; **destructive** |
| Any | Unmodified | `git commit` (after staging) | All staged changes become HEAD; unstaged edits remain |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# CHECK STATUS
# ─────────────────────────────────────────────────────
git status                    # full status with explanations
git status -s                 # short format: XY columns + filename
git status -sb                # short format + branch info

# ─────────────────────────────────────────────────────
# INSPECT VERSIONS ACROSS ALL THREE AREAS
# ─────────────────────────────────────────────────────
git show HEAD:<file>          # file's content as of last commit (HEAD)
git show :<file>              # file's current STAGED version (index)
cat <file>                    # file's current working directory version

# ─────────────────────────────────────────────────────
# STAGE
# ─────────────────────────────────────────────────────
git add <file>                # stage a specific file
git add <directory>           # stage all files in a directory recursively
git add .                     # stage all changes from current dir downward
git add -A                    # stage all changes across the entire repo
git add -p                    # interactive — stage individual hunks (Step 10)

# ─────────────────────────────────────────────────────
# COMMIT
# ─────────────────────────────────────────────────────
git commit -m "subject"                      # commit with one-line message
git commit -m "subject" -m "body paragraph"  # commit with subject + body
git commit                                   # open editor for message

# ─────────────────────────────────────────────────────
# UNSTAGE AND DISCARD
# ─────────────────────────────────────────────────────
git restore --staged <file>   # unstage — restore index to HEAD (needs HEAD)
git restore --staged .        # unstage everything
git restore <file>            # discard working dir changes — DESTRUCTIVE
git restore .                 # discard all working dir changes — DESTRUCTIVE
git rm --cached <file>        # remove from index entirely (no HEAD needed)

# ─────────────────────────────────────────────────────
# COMPARE
# ─────────────────────────────────────────────────────
git diff                      # working dir vs index (unstaged changes)
git diff --cached             # index vs HEAD (staged changes = next commit)
git diff HEAD                 # HEAD vs working dir: staged + unstaged
```

---

## What You Learned

- ✅ Took a file through all four lifecycle states — untracked, staged,
  modified, unmodified — and read each one in both the long and the short
  form of `git status`
- ✅ Recognized the `"MM"` state and used `git diff`, `git diff --cached`,
  and `git diff HEAD` to see the staged change, the unstaged change, and
  the total
- ✅ Compared a file's HEAD, staged, and working directory versions with
  `git show HEAD:<file>`, `git show :<file>`, and `cat`
- ✅ Used `git add -p` to stage one hunk of a file and leave the other
  unstaged, so a commit contained exactly one logical change
- ✅ Told `git restore --staged` (fixes the index) apart from `git restore`
  (fixes the working directory — destructive) and undid each on purpose
- ✅ Built three commits with subject-and-body messages and finished on a
  clean working tree with five tracked files

---

## Key Takeaways

1. **Every tracked file is always in exactly one of four states: untracked, staged, modified, or unmodified.** `git status` tells you the current state of every file that is not unmodified. An empty `git status` output after a commit means all files are unmodified — it does not mean Git forgot them.

2. **`git status -s` shows two columns: index state (left) and working directory state (right).** `"M "` (M left, space right) = staged modification. `" M"` (space left, M right) = unstaged modification. `"MM"` = staged modification with further unstaged edits on top. `"??"` = untracked. Reading both columns eliminates all guessing.

3. **`git restore --staged` and `git restore` fix different areas and are safe to combine.** `git restore --staged <file>` fixes the index (unstages) without touching the working directory — the previously staged blob becomes unreachable in `.git/objects/` but is not immediately deleted; `git gc` (Demo 03) removes it after `gc.pruneExpire`. `git restore <file>` fixes the working directory without touching the index. To undo both: run both commands in sequence. `git restore` is destructive — working directory changes discarded by it are permanently gone with no Git recovery path. `git restore <file>` also fails loudly (not silently) on a genuinely untracked file — there's nothing in the index or HEAD to restore from.

4. **`git restore --staged` requires at least one commit; `git rm --cached` does not.** In Demo 04 you used `git rm --cached` in a repo with no commits yet — `git restore --staged` would have failed there with `fatal: could not resolve 'HEAD'`. In Section 2, commits always exist before you reach this command, so `git restore --staged` is the right daily-use tool. Use `git rm --cached` specifically when you want to stop tracking a file entirely.

5. **A commit message has a subject and an optional body separated by a blank line.** The subject is imperative ("Add done() method"), under 72 characters, and describes *what* the commit does. The body describes *why* — the reasoning, constraints, or context that the code itself does not express. A message that only says "fix" or "update" is worse than useless — it forces every future reader to diff the commit to understand it.

6. **`git add -p` stages individual hunks, not whole files.** When a file has multiple unrelated changes, `git add -p` lets you walk through each diff hunk and choose exactly what goes into the next commit. The index gets only the hunks you approved; the rest remain as unstaged working directory changes. This is the standard way to build clean, atomic commits from messy working directory state.

7. **`git show :filename` reads the staged version directly from the index.** The leading colon prefix (no commit ref) is the syntax for reading from `.git/index`. Combined with `git show HEAD:filename` (last committed) and `cat filename` (working directory), these three commands let you inspect all three versions of a file simultaneously before any restore or commit decision.

8. **`git add .` stages from the current directory downward; `git add -A` stages the entire repository.** Running `git add .` from a subdirectory leaves changes in sibling directories unstaged. When in doubt, run from the repo root or use `git add -A`. Check with `git status` before committing to confirm you staged everything you intended.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git init -b main` | Initialize a new empty repository whose first branch is `main` (taught in Demo 02) |
| `git config user.name "Name"` | Set the author name for this repository only |
| `git config user.email "email"` | Set the author email for this repository only |
| `git status` | Full state of the repo, with hints |
| `git status -s` | Short format: index column, working tree column, filename |
| `git status -sb` | Short format plus a `## <branch>` line |
| `git status --porcelain` | Stable, machine-readable short format for scripts |
| `git add <file>` | Stage a file |
| `git add .` | Stage all changes from the current directory down |
| `git add -A` | Stage all changes in the whole repository |
| `git add -p` | Stage individual hunks interactively |
| `git commit -m "subject"` | Commit staged changes |
| `git commit -m "subject" -m "body"` | Commit with a subject and a body paragraph |
| `git restore <file>` | Discard working directory changes — destructive |
| `git restore .` | Discard all working directory changes — destructive |
| `git restore --staged <file>` | Unstage — restores the index to HEAD's version (needs HEAD) |
| `git restore --staged .` | Unstage everything |
| `git restore --source=HEAD <file>` | Restore from HEAD, bypassing the index |
| `git rm --cached <file>` | Remove from the index entirely; keep the file on disk |
| `git show HEAD:<file>` | File's content as of the last commit |
| `git show :<file>` | File's current staged version (from the index) |
| `git diff` | Working directory vs index — unstaged changes |
| `git diff --cached` | Index vs HEAD — staged changes |
| `git diff HEAD` | HEAD vs the working directory — staged and unstaged changes together |
| `git log --oneline` | One line per commit |
| `git ls-files` | List tracked files |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git restore --staged` fails: "could not resolve 'HEAD'" (Git 2.43.0 printed it without the quotes) | No commits exist yet | Use `git rm --cached <file>` instead; `git restore --staged` requires HEAD |
| `git restore <file>` fails: "pathspec did not match any file(s) known to git" | The file is genuinely untracked — nothing in the index or HEAD to restore from | This is expected, not a bug — `restore` only works on tracked files; stage it first if you meant to keep it |
| `git restore <file>` ran but edits are still gone | Expected — working dir changes discarded by this command are permanent | Check your IDE's local history (VS Code: Timeline panel); not recoverable through Git |
| `git status` shows a file in both staged and unstaged sections | File was staged, then edited again without re-staging | `git add <file>` to stage the latest version, or `git restore --staged <file>` to unstage |
| `git status` shows nothing after edits | The edits are in paths that `.gitignore` ignores (outside a repo Git errors with `fatal: not a git repository` instead) | Check `.gitignore` and `git status --ignored` |
| `git add -p` offers one big hunk and no `s` option | The changes are adjacent — no unchanged lines between them, so the hunk cannot be split | Type `e` to edit the hunk by hand, or make the edits far enough apart that unchanged lines separate them |
| Commit rejected: "Author identity unknown" | `user.name` or `user.email` not set | `git config user.name "Name"` and `git config user.email "email"` |
| `git add .` missed some files | Run from a subdirectory — `add .` is scoped to current dir | Run `git add -A` from repo root, or `cd` to repo root first |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/06-file-lifecycle-workflow/src/break-fix
cd ~/git-mastery-labs/06-file-lifecycle-workflow/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

cat > app.js << 'EOF'
console.log('hello');
EOF

cat > config.json << 'EOF'
{ "debug": false }
EOF
```

Now run each broken command, diagnose the error from the output alone,
and fix it. No looking anything up. Fix Commands 1 and 2 as you go, so a
commit exists before Commands 3 and 4.

```bash
# Command 1 — stage both files
git add

# Command 2 — commit them
git commit "Add app.js and config.json"

# Command 3 — edit app.js, then unstage it
echo "console.log('world');" >> app.js
git add app.js
git restore app.js

# Command 4 — discard working directory changes to config.json
# (config.json is modified in working dir only — NOT staged)
echo '{ "debug": true }' > config.json
git restore --staged config.json
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — `git add` (no path specified)**

This is not an error at all: Git prints a hint and exits with status 0.
```
Nothing specified, nothing added.
hint: Maybe you wanted to say 'git add .'?
hint: Disable this message with "git config set advice.addEmptyPathspec false"
```

(Git 2.43.0 worded the last hint `Turn this message off by running "git config
advice.addEmptyPathspec false"`.)

`git add` with no argument stages nothing. A path, `.`, or `-A` is required.

Fix: `git add .` or `git add -A`

---

**Error 2 — `git commit "Add app.js and config.json"` (missing `-m` flag)**

Git returns:
```
error: pathspec 'Add app.js and config.json' did not match any
  file(s) known to git   (wrapped)
```

A bare string after `git commit` (with nothing preceding it as a flag) is
treated as a pathspec — Git tries to interpret it as a filename to
restrict the commit to. Since no file named `"Add app.js and config.json"`
exists, Git refuses outright rather than committing with an empty or
garbled message. The `-m` flag is required to supply a message.

Fix: `git commit -m "Add app.js and config.json"`

---

**Error 3 — `git restore app.js` after staging (wrong command for the goal)**

This does not error — but it is the wrong tool. `git restore app.js`
copies the index version into the working directory. Since `app.js` was
just staged with the new line, the working directory already matches the
index (both have "world"). Running `git restore app.js` is a no-op —
nothing changes, `git status -s` still shows `"M "` (staged).

The goal was to **unstage** the change (remove from index), not overwrite
the working directory.

Fix: `git restore --staged app.js`

After the fix: `git status -s` shows `" M" app.js` — modification now
unstaged, still in working directory. The staged version is gone from
the index; working directory is untouched.

---

**Error 4 — `git restore --staged config.json` on an unstaged file**

This does not error — but it does nothing useful: it exits with
code 0, prints nothing and changes no state. `config.json` was modified in
the working directory only (`" M"` state — never staged). `git restore
--staged` restores the index to HEAD's version, but the index already
matches HEAD for `config.json` (nothing was staged). It is a genuine
silent no-op. `git status` still shows `" M" config.json` and
`cat config.json` still shows `{ "debug": true }`.

(This needs a commit to exist. In a repository with no commits the same
command fails with `fatal: could not resolve 'HEAD'`.)

The goal was to **discard the working directory change** (make the file
match the last commit). That requires `git restore` without `--staged`.

Fix: `git restore config.json`

After the fix: `git status -s` shows no entry for `config.json`
(back to unmodified). `cat config.json` shows `{ "debug": false }`.

</details>

---

## Interview Prep

**Q1. A developer says "I staged my changes but then edited the file again — now git status shows it in both sections. What do I do?" Walk through the state and all options.**
The file has two distinct versions: the staged version (in the index, from the last `git add`) and the working directory version (with the newer edits). Both are correct — Git is reporting them accurately. Three options depending on the goal: (1) `git add <file>` to update the staged version to the current working directory state — the next commit will include all edits; (2) `git restore --staged <file>` to unstage the earlier version — the index returns to HEAD, both edits remain on disk as unstaged modifications; (3) `git commit` immediately — commits the staged (older) version only, leaving the newer working directory edits as unstaged modifications for the next commit. The right choice depends on whether the newer edits should be part of this commit.

**Q2. What is the difference between `git restore --staged` and `git rm --cached`? When would you use each?**
Both affect only the index; both leave the working directory file untouched. The difference is in what they do to the index entry and when they are available. `git restore --staged` restores the index entry to its HEAD version — it requires at least one commit to exist (HEAD must be resolvable) and is the natural daily-use unstage tool in a repo with history. `git rm --cached` removes the index entry entirely — it has no HEAD dependency, works in repos with zero commits, and is the right tool when you want to stop tracking a file completely (typically paired with adding the filename to `.gitignore` and committing). On a file that is already committed the results differ: `git restore --staged` leaves an ordinary unstaged modification (or nothing, if the file matches HEAD), whereas `git rm --cached` leaves a staged deletion (`"D "` in `git status -s`) plus an untracked copy of the file — the next commit will remove it from the repository. For a brand-new staged file the two end the same way: untracked. So the practical difference is intent and consequence: restore-staged = "undo my staging," rm-cached = "stop tracking this."

**Q3. What makes a good commit message? Give a real example of a poor one and an improved version.**
A good commit message has a subject line (imperative mood, under 72 characters, describes what the commit does) and an optional body (blank line separator, explains why — the reasoning or constraints that the code itself doesn't express). The subject should make sense in the sentence "If applied, this commit will ___." Poor example: `"fix stuff"` — tells no one what was fixed, what file, or why. Improved: `"Fix null pointer in TaskManager.done() when ID not found"` with body: `"Previously done() called .done on undefined when no task matched the ID, throwing TypeError in production. Now returns silently, consistent with list() behavior for empty results."` The improved version tells any future reader what changed and why, without opening a diff.

**Q4. A developer uses `git restore src/app.js` to discard some experimental edits and then asks "can I get those changes back through git?" What is the accurate answer?**
No — not through Git. `git restore <file>` overwrites the working directory file from the index without creating any Git object for the discarded content. The discarded changes were never staged, never committed, and are not in the reflog (which tracks ref movements, not discarded working directory content). The only potential recovery paths are: the IDE's local file history (VS Code has a Timeline panel that saves local file versions), the operating system's filesystem snapshots if any exist (Time Machine on macOS, VSS on Windows), or the developer's memory. This is why the command introduction warns to run `git diff` first — once `git restore` runs, the working directory changes are gone from Git's perspective permanently.

---

## What's Next

**Next: Demo 07 — Inspecting History: The Full Toolkit.**
You can now make clean commits; Demo 07 is about reading them back. It
covers `git log` with all its useful flags — `--oneline`, `--graph`,
`--all`, `--stat`, `--since`, `--author`, `--grep`, `--diff-filter`, `-S`,
and `-G` — and `git show` for inspecting any commit, tag, or object,
`git shortlog` to summarize history by author, and `git log -p` to see the
diff for every commit. It ends with real patterns: finding who changed a
file, and when a bug was introduced.

Following that: **Demo 08 — Undoing Changes: Every Scenario**, then
**Demo 09 — Stashing, Cleaning & The Reflog**, which closes Section 2.

---

## References

| Topic | Resource |
|---|---|
| git-status documentation | https://git-scm.com/docs/git-status |
| git-add documentation | https://git-scm.com/docs/git-add |
| git-diff documentation | https://git-scm.com/docs/git-diff |
| git-commit documentation | https://git-scm.com/docs/git-commit |
| git-restore documentation | https://git-scm.com/docs/git-restore |
| Pro Git — Recording Changes | https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository |
| Conventional Commits | https://www.conventionalcommits.org |

---

## Appendix — Anki Cards

**06-file-lifecycle-workflow-anki.csv:**

```
#deck:git-mastery-labs::Section 2 - Core Daily Workflow::06-file-lifecycle-workflow
#separator:Comma
#columns:Front,Back,Tags
"Name the four file lifecycle states in Git and describe what each means.","Untracked: Git has never seen this file — not in the index, not in any commit. Staged: the file's current version is in .git/index, ready for the next commit. Modified: Git is tracking this file but it has changed since the last git add — the working directory differs from the index. Unmodified: working directory, index, and HEAD all have the same version — git status does not show this file at all.","demo06 lifecycle states"
"git status -s shows ""MM"" src/tasks.js. What does each M mean?","Left M = the index has a staged modification (the change was git added). Right M = the working directory has further changes since the last git add. Both columns are non-empty, meaning there is a staged version and a separately-modified working directory version. git diff shows only the right-column (unstaged) changes. git diff --cached shows only the left-column (staged) changes.","demo06 status short-format"
"What is the difference between git restore --staged and git restore?","git restore --staged <file> — restores the index entry to HEAD's version. Unstages the file. Working directory is untouched. Requires a resolvable HEAD. git restore <file> — restores the working directory file to the index version. Discards working directory changes. Destructive and not recoverable through Git. Index is untouched. To undo both staged and working dir changes: run both commands.","demo06 restore restore-staged difference"
"You run git restore src/app.js. Can you get those working directory changes back through Git?","No. git restore overwrites the working directory file from the index without creating any Git object for the discarded content. The changes were never staged, never committed, and are not in the reflog. Potential recovery only through: IDE local file history (VS Code Timeline), OS filesystem snapshots (Time Machine, VSS), or developer memory. Always run git diff before using git restore to confirm what will be discarded.","demo06 restore destructive recovery"
"What is the difference between git restore --staged and git rm --cached?","Both affect only the index; both leave the working directory file untouched. git restore --staged: restores the index entry to HEAD's version — requires at least one commit, is the daily-use unstage tool. git rm --cached: removes the index entry entirely — no HEAD dependency, works in zero-commit repos, use when stopping tracking of a file (pair with .gitignore). In a repo with commits, git restore --staged is the right choice for simple unstaging.","demo06 restore-staged rm-cached difference"
"git add . vs git add -A — what is the key difference?","git add . stages all changes from the current directory downward. Files in parent or sibling directories are not affected. git add -A stages all changes across the entire repository regardless of current directory. Both are recursive within their scope; both stage new files, modifications, and deletions. Use git add -A from the repo root when you want to capture everything everywhere.","demo06 add add-A scope"
"What are the subject line rules for a good git commit message?","Imperative mood (Add, Fix, Update — not Added, Fixed, Updated). Under 72 characters. No period at the end. Describes what the commit does, not how. Should complete the sentence: 'If applied, this commit will ___'. Separated from the body by a blank line. The body explains why, not how — the code shows how.","demo06 commit message discipline"
"git status shows a file in both 'Changes to be committed' and 'Changes not staged'. What are the three options?","1. git add <file> — update the staged version to the current working dir; next commit includes all edits. 2. git restore --staged <file> — unstage the earlier version; index returns to HEAD; both edits remain on disk as unstaged. 3. git commit — commit the currently staged (older) version; newer working dir edits remain as unstaged modifications for next commit.","demo06 status staged-and-modified options"
"What does 'git status shows nothing' mean after a commit?","All tracked files are in the unmodified state — working directory, index, and HEAD all have the same version of every file. It does NOT mean Git forgot the files. git ls-files lists all tracked files regardless of status. An empty git status output is the correct, expected state after a clean commit with no pending changes.","demo06 status unmodified empty-output"
"What does git add -p do, and when would you use it?","git add -p enters interactive hunk-by-hunk staging mode. Git shows each diff hunk and asks: y (stage it), n (skip it), s (split into smaller hunks), q (quit). Use it when a file has multiple unrelated changes and you want to commit only some of them — for example, a bug fix and an unrelated refactor in the same file. The result is the index containing exactly the hunks you said y to, with the rest remaining as unstaged working directory changes.","demo06 add add-p interactive hunks"
"You want to stop tracking secrets.env without deleting it from disk, and prevent it from being tracked again. What is the exact sequence?","1. git rm --cached secrets.env — removes from index, keeps file on disk. 2. echo 'secrets.env' >> .gitignore — prevents re-tracking. 3. git add .gitignore — stage the .gitignore update. 4. git commit -m 'Stop tracking secrets.env, add to .gitignore' — commit both changes. Verify: git status should show secrets.env as neither tracked nor untracked (it is now ignored).","demo06 rm-cached gitignore untrack"
"You want to read the staged version of src/tasks.js without touching the working directory or HEAD. What command, and what does the syntax mean?","git show :src/tasks.js — the leading colon with no revision before it means read from the index. git show HEAD:src/tasks.js reads the last committed version instead, and cat src/tasks.js reads the working directory version. Together they show all three versions of the file.","demo06 show index versions"
"You run git add with no path. Is that an error, and what does Git print?","Not an error: Git prints 'Nothing specified, nothing added.' plus hints such as 'Maybe you wanted to say git add .' and exits with status 0 without staging anything. A path, . or -A is required.","demo06 add break-fix no-path"
"You run git commit 'Add app.js' and forget -m. What happens and why?","Git fails with 'error: pathspec 'Add app.js' did not match any file(s) known to git' and exit status 1. A bare string after git commit is treated as a pathspec, not a message. Use git commit -m 'Add app.js'.","demo06 commit break-fix message"
"You run git restore --staged config.json on a file you only edited and never staged. What happens?","Nothing — exit status 0, no output, no state change. The index already matches HEAD for that file, so there is nothing to restore. The edit is still on disk as an unstaged change. To discard it, use git restore config.json (without --staged).","demo06 restore-staged break-fix no-op"
"You stage app.js and then run git restore app.js hoping to unstage it. What did that do?","Nothing useful. git restore <file> copies the index version over the working directory, and they already match, so it is a no-op and app.js is still staged. To unstage, use git restore --staged app.js.","demo06 restore break-fix wrong-tool"
```

---

## Appendix — Quiz

**06-file-lifecycle-workflow-quiz.md:**

````markdown
# Quiz — Demo 06: File Lifecycle & Basic Workflow

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 07.

---

**Q1.** A diff hunk header reads `@@ -11,3 +11,8 @@`. What does this tell you?

- A) Lines 11-3 were removed, lines 11-8 were added
- B) The file has 11 hunks total, with 3 conflicts and 8 clean merges
- C) In the old file, the hunk starts at line 11 spanning 3 lines; in the new file, it starts at line 11 spanning 8 lines — net 5 lines added
- D) Line 11 changed 3 times before settling on its final 8-character value

<details>
<summary>Answer</summary>

**C** — The format is `@@ -old_start,old_count +new_start,new_count @@`.
`-11,3` means the old version's hunk starts at line 11 and spans 3 lines;
`+11,8` means the new version's hunk also starts at line 11 but spans 8
lines. The difference (8 − 3 = 5) is the net number of lines added by
this hunk.

</details>

---

**Q2.** What is the difference between `git show HEAD:src/app.js` and
`git show :src/app.js`?

- A) `HEAD:file` shows the last committed version; `:file` (no ref) shows the current staged version from the index
- B) They are identical — both show the last committed version
- C) `:file` only works if the file was just added; `HEAD:file` works for any tracked file
- D) `HEAD:file` reads from disk; `:file` reads from the last commit

<details>
<summary>Answer</summary>

**A** — `HEAD:<file>` dereferences HEAD to a commit, then reads the file
from that commit's tree. `:<file>` (leading colon, no ref before it) is
special syntax meaning "read from the index" — the current staged
version, which may differ from both HEAD and the working directory.

</details>

---

**Q3.** Without `--staged`/`--cached`, what does `git diff` compare the
index against, and what does `git restore <file>` copy content from?

- A) Both use the working directory as their reference point
- B) `git diff` uses HEAD; `git restore` uses the working directory
- C) There's no consistent pattern between the two commands
- D) Both use the index (staging area) as their reference point — diff shows what differs from it, restore copies from it

<details>
<summary>Answer</summary>

**D** — Without `--staged`, the index is the consistent reference point
for both commands: `git diff` shows how the working directory differs
from the index, and `git restore <file>` overwrites the working
directory with the index's version. Adding `--staged`/`--cached` shifts
the reference point to HEAD instead, for both commands' equivalents.

</details>

---

**Q4.** Why would a script use `git status --porcelain` instead of
`git status -s`?

- A) `--porcelain` is faster to execute
- B) `--porcelain` output format is guaranteed stable across Git versions, making it safe for scripts to parse; `-s` has no such guarantee
- C) `--porcelain` shows more detail than `-s`
- D) They are exactly the same flag, just different names

<details>
<summary>Answer</summary>

**B** — `--porcelain` exists specifically as a stable, machine-readable
contract for scripts — its format won't change between Git versions the
way the human-facing `-s`/`--short` output theoretically could. For
interactive one-off use, `-s` is fine; for anything parsed by a script,
`--porcelain` is the safer choice.

</details>

---

**Q5.** During `git add -p`, Git shows one hunk that contains two
separate changes with an unchanged line between them. What can you do?

- A) Type `s` — Git splits the hunk wherever unchanged lines separate the changes
- B) Nothing — the hunk must be staged or skipped as a whole
- C) Type `e` to abort the entire add -p session
- D) Re-run `git add -p` with a `--force-split` flag

<details>
<summary>Answer</summary>

**A** — `s` splits the current hunk into smaller pieces at the unchanged
lines between changes, and Git offers it only when such a boundary
exists. If the changes are truly adjacent, with no unchanged line
between them, the prompt shows `[y,n,q,a,d,e,p,P,?]` with no `s`, and `e`
(edit the hunk by hand) is the only way to separate them. `e` does not
abort the session; `q` does.

</details>

---

**Q6.** A new file exists in your working directory but `git status`
doesn't list it as untracked. What's the most likely cause, assuming the
file genuinely hasn't been staged or committed?

- A) Git only shows the first 10 untracked files by default
- B) `git status` has a bug and needs `git gc` to refresh
- C) The file (or its path) matches a pattern in `.gitignore`
- D) Untracked files only appear after `git add`

<details>
<summary>Answer</summary>

**C** — `.gitignore` patterns suppress matching paths from the untracked
files list entirely — Git still "sees" them if you look explicitly
(`git status --ignored`), but the normal `git status` output hides them
by design, since ignored files are usually build artifacts or local
config that shouldn't clutter status output.

</details>

---

**Q7.** Which of these correctly describes what `git restore --staged
<file>` touches?

- A) The working directory only
- B) Both the index and the working directory
- C) Only the commit history — it creates a new commit undoing the file
- D) The index only — copying HEAD's version into it; the working directory is untouched

<details>
<summary>Answer</summary>

**D** — `git restore --staged` writes HEAD's version of the file into
the index (or removes the index entry, if the file was never in HEAD).
It never touches the working directory or creates any new commit — the
file on disk is exactly as it was before the command ran.

</details>

---

**Q8.** What does `git restore --source=HEAD <file>` do differently from
plain `git restore <file>`?

- A) Nothing — they're aliases
- B) Plain `git restore <file>` restores from the index by default; `--source=HEAD` explicitly restores from the last commit instead, bypassing whatever is currently staged
- C) `--source=HEAD` requires a merge in progress
- D) `--source=HEAD` restores the working directory AND unstages in one step

<details>
<summary>Answer</summary>

**B** — Plain `git restore <file>` defaults to using the index as its
source. `--source=HEAD` overrides that default and pulls from the last
commit instead — the two only actually differ in outcome when the file
has staged changes that haven't been committed yet.

</details>

---

**Q9.** `git status -s` prints `MM src/tasks.js`. What does it mean?

- A) A modification is staged, and the file was edited again afterward — the index differs from HEAD and the working directory differs from the index
- B) The file has a merge conflict on both sides
- C) The file was modified in two different commits
- D) The file was modified twice in the working directory and nothing is staged

<details>
<summary>Answer</summary>

**A** — The left column compares the index against HEAD; the right column
compares the working directory against the index. Two Ms means both
differ: there is a staged change and a further unstaged change on top.
`git diff --cached` shows the staged part; `git diff` shows the unstaged
part.

</details>

---

**Q10.** You run `git restore --staged notes.txt` in a brand-new
repository that has no commits yet. What happens?

- A) It unstages the file normally
- B) It silently deletes the file from disk
- C) It fails with `fatal: could not resolve 'HEAD'` — use `git rm --cached notes.txt` when there are no commits
- D) It creates an initial empty commit first

<details>
<summary>Answer</summary>

**C** — `git restore --staged` restores the index from HEAD, and with no
commits there is no HEAD to resolve. `git rm --cached` has no HEAD
dependency, so it is the tool for unstaging before the first commit.

</details>

---

**Q11.** Which commit subject line follows the conventions taught in
this demo?

- A) `fixed stuff.`
- B) `Fix null pointer in TaskManager.done() when ID not found`
- C) `Updated the task manager code and also changed several other things in the storage layer.`
- D) `WIP`

<details>
<summary>Answer</summary>

**B** — A good subject is imperative ("Fix"), under 72 characters, has no
trailing period, and says what the commit does. It should complete the
sentence "If applied, this commit will ___." The others are vague, past
tense, too long, or tell a future reader nothing.

</details>

---

**Q12.** You run `git add .` from inside `src/utils/` after editing files
in both `src/` and `src/utils/`. What gets staged?

- A) Everything in the repository
- B) Nothing — `git add .` only works from the repository root
- C) Only the files in `src/`
- D) Only the changes under `src/utils/` — `git add .` is scoped to the current directory; `git add -A` would stage the whole repository

<details>
<summary>Answer</summary>

**D** — `git add .` stages changes from the current directory downward.
The edit in `src/` is left unstaged. Use `git add -A`, or run from the
repository root, to stage everything.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 07 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````