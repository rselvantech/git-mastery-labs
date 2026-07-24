# Demo 06 — File Lifecycle & Basic Workflow

## Overview

In Section 1 you built Git's internal machinery from scratch — blobs,
trees, commits, the index, HEAD, and branch refs — using plumbing commands.
In Demo 05 you ran your first `git commit` and watched it call `write-tree`,
`commit-tree`, and `update-ref` internally.

Section 2 starts here. The commands are the same ones you will type in
every real Git session. The difference from Section 1 is perspective:
instead of examining what happens inside `.git/objects/`, you are now
working from the outside — editing files, checking status, staging changes,
and committing — on a real project with a realistic structure.

This demo covers the complete file lifecycle: every state a tracked file
can be in, how to move between states deliberately, and the daily workflow
patterns that keep a repository clean and readable.

**What this demo covers:**

- The four file lifecycle states — untracked, staged, modified, unmodified
- `git status` — reading it precisely, including the short format
- `git add` — all useful patterns for daily work
- `git commit` — message discipline, what makes a good commit
- `git restore --staged` — unstaging files (requires HEAD; introduced here)
- `git restore <file>` — discarding working directory changes
- A realistic multi-file project workflow from first file to third commit

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Section 1 complete | Demos 01–05 done; Section 1 milestone passed | `git log --oneline` and `git cat-file` work |
| Git version | 2.28.0 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 06 uses its own isolated repository — `src/taskflow/`.
> It does not depend on any repo from a previous demo.
> The project is a small Node.js task manager called `taskflow`.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Untracked | A file Git has never seen — not in the index, not in any commit |
| Staged | A file whose current version is in the index, ready for the next commit |
| Modified | A tracked file that has changed since the last `git add` |
| Unmodified | A tracked file whose working directory content matches the index and HEAD |
| `git status` | How to read both the long and short formats precisely |
| `git add` patterns | When to use `git add <file>`, `.`, `-A`, and `-p` |
| `git commit` | What makes a commit message useful, and what makes it useless |
| `git restore --staged` | Unstage a file — returns it from staged back to modified or untracked |
| `git restore <file>` | Discard working directory changes — returns a modified file to its last staged or committed state |
| `git add -p` | Stage individual hunks within a file — commit exactly what you choose, nothing more |
| `git show :file` | See a file's current staged version directly from the index |

---

## Directory Structure

```
06-file-lifecycle-workflow/
├── README.md                              # this file
├── 06-file-lifecycle-workflow-anki.csv    # Anki flashcard deck
├── 06-file-lifecycle-workflow-quiz.md     # standalone quiz
└── src/
    ├── taskflow/                          # isolated repo for this demo
    └── break-fix/                         # isolated break-fix environment
```

```
# .gitignore entries for this demo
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
contains a commit hash directly. Detached HEAD occurs when you checkout
a specific commit hash, a tag, or a remote branch directly.

**3.** `cat .git/refs/heads/main` shows `$COMMIT_2`'s hash — the branch
now points to the second commit. `$COMMIT_1` still exists as an object in
`.git/objects/` and is still reachable (as the parent of `$COMMIT_2`);
the branch pointer moved forward to `$COMMIT_2` but nothing deleted or
modified `$COMMIT_1`.

</details>

---

## Part 1 — The Four File Lifecycle States

Every file in a Git repository is always in exactly one of four states.
Understanding these states is what makes `git status` readable rather
than confusing.

```
┌─────────────────────────────────────────────────────────────────────┐
│  THE FOUR FILE LIFECYCLE STATES                                     │
│                                                                     │
│  UNTRACKED ──── git add ────► STAGED ──── git commit ──► UNMODIFIED│
│      ▲                          │                            │      │
│      │                 git restore                           │      │
│      │                 --staged                              │      │
│      │                          │                            │      │
│      │                          ▼                        (edit)     │
│      │                       MODIFIED ◄────────────────────┘      │
│      │                          │                                   │
│      │                   git restore                                │
│      │                   <file>                                     │
│      │                          │                                   │
│      └──────────────────────────┘                                   │
│       (git rm --cached returns staged back to untracked)            │
│                                                                     │
│  UNTRACKED   Git has never seen this file. Not in the index,        │
│              not in any commit. git status shows it as "??"         │
│                                                                     │
│  STAGED      The file's current version is in .git/index,          │
│              ready to be included in the next commit.               │
│              git status shows "A " (new) or "M " (modified).        │
│                                                                     │
│  MODIFIED    Git is tracking this file, but it has changed          │
│              since the last git add. The working directory          │
│              version differs from the index.                        │
│              git status shows " M".                                 │
│                                                                     │
│  UNMODIFIED  The working directory, index, and HEAD all have        │
│              the same version of this file. Nothing to report.      │
│              git status does not show this file at all.             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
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
AM        A         M         New file staged, then modified again before commit
 D        (space)   D         Deleted from disk, deletion not yet staged
D         D         (space)   Deletion staged (next commit will delete this file)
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
you can read it, every environment becomes immediately readable.

```
diff --git a/src/tasks.js b/src/tasks.js      ← which file changed
index 72eabcb..d790e92 100644                  ← old blob hash..new blob hash
--- a/src/tasks.js                             ← "before" version
+++ b/src/tasks.js                             ← "after" version
@@ -11,3 +11,8 @@ class TaskManager {         ← hunk header
 }                                             ← context line (unchanged)
                                               ← context line (blank)
 module.exports = TaskManager;                 ← context line (unchanged)
+                                              ← line ADDED
+TaskManager.prototype.done = function(id) {   ← line ADDED
+  const task = this.tasks.find(t => t.id);   ← line ADDED
+  if (task) task.done = true;                ← line ADDED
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
side-by-side view. The same information, just colour-coded instead of `+`/`-`.

---

### `git diff` vs `git restore` — how each selects its two sources

Both commands work on two of the three areas. The rule for remembering:

```
WITHOUT --staged/--cached  → the "right side" is the WORKING DIRECTORY
WITH    --staged/--cached  → the "right side" is the INDEX

git diff                   reads: INDEX       → WORKING DIR
git diff --cached          reads: HEAD        → INDEX
git diff HEAD              reads: HEAD        → WORKING DIR + INDEX

git restore <file>         writes: INDEX      → WORKING DIR  (destructive)
git restore --staged       writes: HEAD       → INDEX

Memory rule: --staged always means the INDEX is the target or right-hand side.
             Without it, the WORKING DIRECTORY is the target/right-hand side.
```

---

## Part 2 — Command Introductions

### Command introduction — git status

```
NAME
  git status — show the state of the working directory and staging area

SYNTAX
  git status                    full output with explanations
  git status -s                 short format (XY columns)
  git status --short            same as -s
  git status -b                 short format plus branch info
  git status --porcelain        machine-readable short format (stable across versions)

WHY
  git status is your primary navigation tool in daily Git work. It shows
  you exactly where you are: what is staged, what is not, what Git does
  not know about. It does not change anything — it only reports state.
  Run it constantly. There is no cost to running it too often.

PRECONDITION
  # Requires: a git repository (git init must have run)
  # Fails with: "fatal: not a git repository" if run outside a repo

SCENARIOS
  Check state before staging anything:
    git status
  Quick overview while working:
    git status -s
  Use in a script that needs stable output:
    git status --porcelain   (output format guaranteed stable across Git versions)

WHAT IT DOES
  Compares three things simultaneously:
  1. HEAD (last commit) vs index → "Changes to be committed" (staged)
  2. Index vs working directory → "Changes not staged for commit" (unstaged)
  3. Working directory vs index (untracked paths) → "Untracked files"
  Each file appears in whichever category describes its current state.
  A file can appear in both (1) and (2) if it was staged, then modified again.
```

### Command introduction — git restore --staged

```
NAME
  git restore --staged — restore a file's index entry to its HEAD version,
                         effectively unstaging the file

SYNTAX
  git restore --staged <file>
  git restore --staged .          unstage everything currently staged

WHY
  In Demo 04 you used git rm --cached to remove files from the index in a
  repo with no commits yet. Now that commits exist, git restore --staged is
  the right tool for unstaging — it restores the index entry to the last
  committed version (HEAD), rather than removing the entry entirely.
  The file stays on disk in both cases. No working directory content is lost.

PRECONDITION
  # Requires: at least one commit (HEAD must be resolvable)
  # Fails with: "fatal: could not resolve HEAD" in a repo with no commits
  # Use: git rm --cached <file> instead if no commits exist yet (Demo 04)
  The file must currently be in the index (staged).

SCENARIOS
  Unstage a modification to a tracked file:
    git restore --staged src/tasks.js
    # → index restored to HEAD's version of src/tasks.js
    # → git status shows " M src/tasks.js" (modified, unstaged)
  Unstage a brand-new file that was never committed:
    git restore --staged config.env
    # → index entry removed (file was not in HEAD, so nothing to restore to)
    # → git status shows "?? config.env" (untracked — back to before git add)
    # → file still on disk, unchanged
  Unstage everything and start over:
    git restore --staged .
    # → all staged changes removed; working dir unchanged

WHAT IT DOES
  For a file that EXISTS in HEAD (previously committed):
    Reads the file's version from HEAD (the last commit).
    Writes that version into .git/index, replacing the staged version.
    git status shows the file as " M" (modified but unstaged).

  For a file that does NOT exist in HEAD (new file, never committed):
    Removes the file's entry from .git/index entirely.
    git status shows the file as "??" (untracked).
    This is equivalent to git rm --cached for new files.

  In both cases: working directory file is completely untouched.
  In both cases: blobs in .git/objects/ are untouched — the previously
    staged blob becomes unreachable but is not immediately deleted;
    git gc will remove it after gc.pruneExpire (default: 2 weeks).

  vs git rm --cached:
    git restore --staged → restores index to HEAD's version (requires HEAD)
    git rm --cached      → removes the entry from the index entirely
    Use git restore --staged for day-to-day unstaging once commits exist.
    Use git rm --cached when you want to stop tracking a file entirely.
```

### Command introduction — git restore

```
NAME
  git restore — restore working directory files to a known state

SYNTAX
  git restore <file>              restore file to its staged (index) version
  git restore --source=HEAD <file> restore file to HEAD's version explicitly
  git restore .                   restore all modified files to staged versions

WHY
  You edited a file, made a mess, and want to undo all working directory
  changes back to the last staged or committed version. git restore <file>
  is the precise, scoped way to do this — it touches only the working
  directory, not the index or any commits.

PRECONDITION
  # Requires: the file must be tracked (in the index or in HEAD)
  # Fails silently on untracked files (nothing to restore to)
  # Caution: this is destructive — working directory changes are discarded
  #   permanently. There is no undo. The lost changes are not in any commit
  #   and are not in the reflog. Run git diff before using this.

SCENARIOS
  Discard all edits to one file since the last git add:
    git restore src/app.js
    # → src/app.js reverts to the version in the index
  Discard all working directory changes across all tracked files:
    git restore .
    # → all modified files revert to their index versions
  Restore to HEAD's version (bypassing the index):
    git restore --source=HEAD src/app.js
    # → src/app.js reverts to the committed version

WHAT IT DOES
  Copies the file's content from the index (or from --source, if specified)
  into the working directory, overwriting whatever is there.
  Does NOT touch the index — staged content is unaffected.
  Does NOT create or modify any commits or objects.
  Changes discarded by this command are NOT recoverable through Git.
  (Unsaved IDE changes may be recoverable through your editor's local history.)

  vs git restore --staged:
    git restore --staged → fixes the index, leaves working dir alone
    git restore          → fixes the working dir, leaves the index alone
    To undo both: git restore --staged <file> && git restore <file>
```

---

## Part 3 — Walkthrough: Real Project from First File to Third Commit

The project is `taskflow` — a small Node.js task manager. You are the
first developer. Nothing exists yet.

### Step 1 — Initialise the repository

```bash
cd ~/git-mastery-labs/06-file-lifecycle-workflow/src
mkdir taskflow
cd taskflow
git init

# Set identity — git commit requires user.name and user.email to populate
# the author and committer fields; fails with "Author identity unknown" if unset.
git config user.name "Demo User"
git config user.email "demo@lab.local"

# Confirm clean state — nothing tracked, nothing staged
git status
# On branch main
# No commits yet
# nothing to commit (create/copy files and use "git add" to track)
```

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

### Step 3 — Observe the untracked state

```bash
# All files are untracked — Git sees them but is not tracking them
git status
# On branch main
# No commits yet
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         README.md
#         package.json
#         src/
# nothing added to commit but untracked files present

git status -s
# ?? README.md
# ?? package.json
# ?? src/
# "??" = untracked. Git sees these files but has no history for them.
```

### Step 4 — Stage the files and observe the staged state

```bash
# Stage everything for the initial commit
git add -A

git status
# On branch main
# No commits yet
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#         new file:   README.md
#         new file:   package.json
#         new file:   src/index.js
#         new file:   src/tasks.js

git status -s
# A  README.md
# A  package.json
# A  src/index.js
# A  src/tasks.js
# "A " = added to index (staged new file). Left column is index status.
```

### Step 5 — Make the first commit

```bash
git commit -m "Initial project structure

Add README, package.json, and core task manager implementation.
- TaskManager class with add() and list() methods
- Entry point wired to TaskManager instance"

# [main (root-commit) <hash>] Initial project structure
#  4 files changed, 25 insertions(+)
#  create mode 100644 README.md
#  create mode 100644 package.json
#  create mode 100644 src/index.js
#  create mode 100644 src/tasks.js

git status
# On branch main
# nothing to commit, working tree clean
# All four files are now UNMODIFIED — working dir = index = HEAD
```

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
# On branch main
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git restore <file>..." to discard changes in working directory)
#         modified:   src/tasks.js

git status -s
#  M src/tasks.js
# " M" = modified but NOT staged. Space in left column = nothing staged.
# M in right column = working directory has changes vs index.

# Confirm what changed
git diff src/tasks.js
# diff --git a/src/tasks.js b/src/tasks.js
# +
# +TaskManager.prototype.done = function(id) {
# +  const task = this.tasks.find(t => t.id === id);
# +  if (task) task.done = true;
# +};
```

### Step 7 — Stage the change and observe the staged-modified state

```bash
git add src/tasks.js

git status -s
# M  src/tasks.js
# "M " = M in LEFT column = modification staged.
# Space in right = working dir matches the staged version.

# Verify before/after staging:
git status
# On branch main
# Changes to be committed:
#   modified:   src/tasks.js

# What exactly will be committed?
git diff --cached src/tasks.js
# Shows the done() addition — this is what the next commit will contain.

# Make another edit WITHOUT staging it — append a version comment
echo "" >> src/tasks.js
echo "// version 0.1.0" >> src/tasks.js

git status -s
# MM src/tasks.js
# MM = BOTH columns: staged change (left M) AND further unstaged change (right M).

git diff              # unstaged only: the version comment line
git diff --cached     # staged only: the done() method
git diff HEAD         # total: both changes combined
```

### Step 8 — Inspect all three versions before deciding what to do

```bash
# Version 1 — HEAD (last committed version)
git show HEAD:src/tasks.js
# Original TaskManager class — no done() method, no version comment

# Version 2 — Index (staged version)
git show :src/tasks.js
# Leading colon = read from index (not HEAD, not disk)
# TaskManager class WITH done() method, WITHOUT the version comment

# Version 3 — Working directory
cat src/tasks.js
# TaskManager class WITH done() method AND version comment

git status -s
# MM src/tasks.js  ← confirm both columns still active
```

> `git show :filename` (colon prefix, no commit ref) reads the file's
> current staged version directly from `.git/index` — the only way to
> see exactly what is staged for a specific file.

Current picture:
```
HEAD:     original class only
Index:    class + done() method    ← staged in Step 7
Workdir:  class + done() + comment ← just appended
```

### Step 9 — Unstage with git restore --staged

```bash
# Decision: you want to stage only done() without the version comment.
# First, unstage everything back to HEAD:
git restore --staged src/tasks.js

git status -s
#  M src/tasks.js   ← space in left = nothing staged; M in right = working dir changed

# Verify all three areas after the restore:
git show HEAD:src/tasks.js   # HEAD: original (unchanged)
git show :src/tasks.js       # Index: back to HEAD version — done() gone from index
cat src/tasks.js             # Working dir: still has done() + comment (untouched)

# What happened to the blob that was staged (done() version)?
# It still exists in .git/objects/ — git restore --staged never deletes blobs.
# But it is now UNREACHABLE — nothing in the index, any commit, or any ref points to it.
# It will be removed by git gc after gc.pruneExpire (default: 2 weeks).
```

### Command introduction — git add -p

```
NAME
  git add -p — interactively stage individual hunks within a file

SYNTAX
  git add -p               review all unstaged changes interactively
  git add -p <file>        review changes in one specific file

WHY
  The scenario above — done() method AND version comment in the same file,
  wanting only the done() method — is exactly what git add -p exists for.
  Instead of staging everything (git add <file>) or nothing
  (git restore --staged), git add -p walks you through each change
  hunk by hunk so you can decide precisely what goes into the next commit.

PRECONDITION
  # Requires: unstaged changes (working dir differs from index)
  # Requires: changes must be separable into hunks (context lines between them)
  # Note: if two changes are adjacent with no context lines between them,
  #   git will present them as one hunk. Use 's' to try splitting further.

SCENARIOS
  Stage one change from a file with multiple unrelated changes:
    git add -p src/tasks.js
    → shows each hunk, y = stage it, n = skip it
  Stage part of a large refactor as a separate logical commit:
    git add -p src/app.js

WHAT IT DOES
  Reads the diff between the working directory and the index.
  Splits it into hunks — groups of nearby changed lines.
  For each hunk, shows the diff and prompts:
    y  stage this hunk
    n  do not stage this hunk
    s  split into smaller hunks (when context lines allow)
    q  quit — leave remaining hunks unstaged
    ?  show all options
  After responding, the index contains exactly the hunks you said y to.
```

### Step 10 — Use git add -p to stage only the done() method

```bash
# Current state: working dir has done() + version comment, nothing staged
git status -s
#  M src/tasks.js

git add -p src/tasks.js
# Git presents each hunk for a decision:
#
# Hunk 1 — the done() method addition:
# @@ -9,3 +9,8 @@ class TaskManager {
#  }
#
#  module.exports = TaskManager;
# +
# +TaskManager.prototype.done = function(id) {
# +  const task = this.tasks.find(t => t.id === id);
# +  if (task) task.done = true;
# +};
# Stage this hunk [y,n,s,q,a,d,e,?]? y        ← type y and Enter
#
# Hunk 2 — the version comment:
# @@ -17,0 +22,2 @@
# +
# +// version 0.1.0
# Stage this hunk [y,n,s,q,a,d,e,?]? n        ← type n and Enter

# Verify the result
git status -s
# MM src/tasks.js
# Left M = done() staged. Right M = version comment still unstaged.

git diff --cached src/tasks.js   # shows done() only — correct
git diff src/tasks.js            # shows version comment only — will NOT be committed

git show :src/tasks.js           # index: class + done() method, no comment
cat src/tasks.js                 # working dir: class + done() + comment
```

### Step 11 — Discard the unwanted working directory change

```bash
# Version comment is on disk but not staged. You do not want it.
# Always confirm what will be discarded first:
git diff src/tasks.js
# Shows the version comment — permanently discarded if you proceed.

git restore src/tasks.js

git status -s
# M  src/tasks.js   ← left M only: done() staged, working dir now matches index

cat src/tasks.js
# TaskManager class + done() method only — version comment gone.

git show :src/tasks.js   # index and working dir now match (both have done())
```

> **WARNING:** `git restore` discards working directory changes permanently.
> They are NOT in any commit and are NOT in the reflog.
> Always run `git diff` first to confirm what you are discarding.

### Step 12 — Make a clean second commit

```bash
# done() is already staged cleanly from Steps 10-11.
git diff --cached   # confirm: done() method only — version comment absent

git commit -m "Add done() method to TaskManager

Mark a task as complete by ID. Returns silently if the ID
does not exist — no error thrown, consistent with list() behaviour."

git log --oneline
# <hash>  Add done() method to TaskManager
# <hash>  Initial project structure
```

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
# ?? src/storage.js   ← new file, untracked

git add src/storage.js
git status -s
# A  src/storage.js   ← staged new file

git commit -m "Add file-based storage layer

Persist tasks to .tasks.json in the working directory.
Enables tasks to survive between process restarts."

git log --oneline
# <hash>  Add file-based storage layer
# <hash>  Add done() method to TaskManager
# <hash>  Initial project structure
```

### Step 14 — Verify the final state

```bash
# Clean working tree
git status
# On branch main
# nothing to commit, working tree clean

# Three commits, all files unmodified
git log --oneline
# <hash>  Add file-based storage layer
# <hash>  Add done() method to TaskManager
# <hash>  Initial project structure

# Five tracked files
git ls-files
# README.md
# package.json
# src/index.js
# src/storage.js
# src/tasks.js
```

---

## Part 4 — State Transitions: Complete Reference

Every lifecycle transition with the command that causes it:

| From | To | Command | What happens |
|---|---|---|---|
| Untracked | Staged | `git add <file>` | Blob created, index entry created |
| Staged | Untracked | `git rm --cached <file>` | Index entry removed; blob stays in `.git/objects/` |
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
git diff HEAD                 # working dir + index vs HEAD (everything changed)
```

---

## Key Takeaways

1. **Every tracked file is always in exactly one of four states: untracked, staged, modified, or unmodified.** `git status` tells you the current state of every file that is not unmodified. An empty `git status` output after a commit means all files are unmodified — it does not mean Git forgot them.

2. **`git status -s` shows two columns: index state (left) and working directory state (right).** `M ` (M left, space right) = staged modification. ` M` (space left, M right) = unstaged modification. `MM` = staged modification with further unstaged edits on top. `??` = untracked. Reading both columns eliminates all guessing.

3. **`git restore --staged` and `git restore` fix different areas and are safe to combine.** `git restore --staged <file>` fixes the index (unstages) without touching the working directory — the previously staged blob becomes unreachable in `.git/objects/` but is not immediately deleted; `git gc` removes it after `gc.pruneExpire`. `git restore <file>` fixes the working directory without touching the index. To undo both: run both commands in sequence. `git restore` is destructive — working directory changes discarded by it are permanently gone with no Git recovery path.

4. **`git restore --staged` requires at least one commit; `git rm --cached` does not.** In Demo 04 you used `git rm --cached` in a repo with no commits yet — `git restore --staged` would have failed there with `fatal: could not resolve HEAD`. In Section 2, commits always exist before you reach this command, so `git restore --staged` is the right daily-use tool. Use `git rm --cached` specifically when you want to stop tracking a file entirely.

5. **A commit message has a subject and an optional body separated by a blank line.** The subject is imperative ("Add done() method"), under 72 characters, and describes *what* the commit does. The body describes *why* — the reasoning, constraints, or context that the code itself does not express. A message that only says "fix" or "update" is worse than useless — it forces every future reader to diff the commit to understand it.

6. **`git add -p` stages individual hunks, not whole files.** When a file has multiple unrelated changes, `git add -p` lets you walk through each diff hunk and choose exactly what goes into the next commit. The index gets only the hunks you approved; the rest remain as unstaged working directory changes. This is the standard way to build clean, atomic commits from messy working directory state.

7. **`git show :filename` reads the staged version directly from the index.** The leading colon prefix (no commit ref) is the syntax for reading from `.git/index`. Combined with `git show HEAD:filename` (last committed) and `cat filename` (working directory), these three commands let you inspect all three versions of a file simultaneously before any restore or commit decision.

8. **`git add .` stages from the current directory downward; `git add -A` stages the entire repository.** Running `git add .` from a subdirectory leaves changes in sibling directories unstaged. When in doubt, run from the repo root or use `git add -A`. Check with `git status` before committing to confirm you staged everything you intended.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git restore --staged` fails: "could not resolve HEAD" | No commits exist yet | Use `git rm --cached <file>` instead; `git restore --staged` requires HEAD |
| `git restore <file>` ran but edits are still gone | Expected — working dir changes discarded by this command are permanent | Check your IDE's local history (VS Code: Timeline panel); not recoverable through Git |
| `git status` shows a file in both staged and unstaged sections | File was staged, then edited again without re-staging | `git add <file>` to stage the latest version, or `git restore --staged <file>` to unstage |
| `git status` is empty after edits | Not in a git repo, or edits are in a directory Git is ignoring | `git status` from repo root; check `.gitignore` |
| Commit rejected: "Author identity unknown" | `user.name` or `user.email` not set | `git config user.name "Name"` and `git config user.email "email"` |
| `git add .` missed some files | Run from a subdirectory — `add .` is scoped to current dir | Run `git add -A` from repo root, or `cd` to repo root first |

---

## Break-Fix Scenario

```bash
cd ~/git-mastery-labs/06-file-lifecycle-workflow/src/break-fix
git init
git config user.name "Demo User"
git config user.email "demo@lab.local"

cat > app.js << 'EOF'
console.log('hello');
EOF

cat > config.json << 'EOF'
{ "debug": false }
EOF
```

Now run each broken command, diagnose the error from the output alone,
and fix it. No looking anything up.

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

Git returns:
```
Nothing specified, nothing added.
hint: Maybe you wanted to say 'git add .'?
```

`git add` with no argument stages nothing. A path, `.`, or `-A` is required.

Fix: `git add .` or `git add -A`

---

**Error 2 — `git commit "Add app.js and config.json"` (missing `-m` flag)**

Git opens the editor, or errors about the message format.

A bare string after `git commit` is treated as a filename to restrict
the commit to, not as a message. The `-m` flag is required.

Fix: `git commit -m "Add app.js and config.json"`

---

**Error 3 — `git restore app.js` after staging (wrong command for the goal)**

This does not error — but it is the wrong tool. `git restore app.js`
copies the index version into the working directory. Since `app.js` was
just staged with the new line, the working directory already matches the
index (both have "world"). Running `git restore app.js` is a no-op —
nothing changes, `git status -s` still shows `M ` (staged).

The goal was to **unstage** the change (remove from index), not overwrite
the working directory.

Fix: `git restore --staged app.js`

After the fix: `git status -s` shows ` M app.js` — modification now
unstaged, still in working directory. The staged version is gone from
the index; working directory is untouched.

---

**Error 4 — `git restore --staged config.json` on an unstaged file (silent wrong tool)**

This does not error — but it does nothing useful. `config.json` was
modified in the working directory only (`_M` state — never staged).
`git restore --staged` restores the index to HEAD's version, but the
index already matches HEAD for `config.json` (nothing was staged). It
is a silent no-op. `git status` still shows ` M config.json` and
`cat config.json` still shows `{ "debug": true }`.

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
Both affect only the index; both leave the working directory file untouched. The difference is in what they do to the index entry and when they are available. `git restore --staged` restores the index entry to its HEAD version — it requires at least one commit to exist (HEAD must be resolvable) and is the natural daily-use unstage tool in a repo with history. `git rm --cached` removes the index entry entirely — it has no HEAD dependency, works in repos with zero commits, and is the right tool when you want to stop tracking a file completely (typically paired with adding the filename to `.gitignore` and committing). In a repo with commits, both commands leave the file as an unstaged modification or untracked file; the practical difference is mostly intent: restore-staged = "undo my staging," rm-cached = "stop tracking this."

**Q3. What makes a good commit message? Give a real example of a poor one and an improved version.**
A good commit message has a subject line (imperative mood, under 72 characters, describes what the commit does) and an optional body (blank line separator, explains why — the reasoning or constraints that the code itself doesn't express). The subject should make sense in the sentence "If applied, this commit will ___." Poor example: `"fix stuff"` — tells no one what was fixed, what file, or why. Improved: `"Fix null pointer in TaskManager.done() when ID not found"` with body: `"Previously done() called .done on undefined when no task matched the ID, throwing TypeError in production. Now returns silently, consistent with list() behaviour for empty results."` The improved version tells any future reader what changed and why, without opening a diff.

**Q4. A developer uses `git restore src/app.js` to discard some experimental edits and then asks "can I get those changes back through git?" What is the accurate answer?**
No — not through Git. `git restore <file>` overwrites the working directory file from the index without creating any Git object for the discarded content. The discarded changes were never staged, never committed, and are not in the reflog (which tracks ref movements, not discarded working directory content). The only potential recovery paths are: the IDE's local file history (VS Code has a Timeline panel that saves local file versions), the operating system's filesystem snapshots if any exist (Time Machine on macOS, VSS on Windows), or the developer's memory. This is why the command introduction warns to run `git diff` first — once `git restore` runs, the working directory changes are gone from Git's perspective permanently.

---

## What's Next

**Demo 07 — Inspecting History: The Full Toolkit**

```
✓ git log with all useful flags — --oneline, --graph, --all, --stat,
  --since, --author, --grep, --diff-filter, -S, -G
✓ git show — inspect any commit, tag, or object
✓ git shortlog — summarise history by author
✓ git log -p — see the diff for every commit
✓ Real patterns: find who changed a line, find when a bug was introduced
```

---

## References

| Topic | Resource |
|---|---|
| git-status documentation | https://git-scm.com/docs/git-status |
| git-add documentation | https://git-scm.com/docs/git-add |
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
"Name the four file lifecycle states in Git and describe what each means.","Untracked: Git has never seen this file — not in the index, not in any commit. Staged: the file's current version is in .git/index, ready for the next commit. Modified: Git is tracking this file but it has changed since the last git add — the working directory differs from the index. Unmodified: working directory, index, and HEAD all have the same version — git status does not show this file at all.","demo06,lifecycle,states"
"git status -s shows 'MM src/tasks.js'. What does each M mean?","Left M = the index has a staged modification (the change was git added). Right M = the working directory has further changes since the last git add. Both columns are non-empty, meaning there is a staged version and a separately-modified working directory version. git diff shows only the right-column (unstaged) changes. git diff --cached shows only the left-column (staged) changes.","demo06,status,short-format"
"What is the difference between git restore --staged and git restore?","git restore --staged <file> — restores the index entry to HEAD's version. Unstages the file. Working directory is untouched. Requires a resolvable HEAD. git restore <file> — restores the working directory file to the index version. Discards working directory changes. Destructive and not recoverable through Git. Index is untouched. To undo both staged and working dir changes: run both commands.","demo06,restore,restore-staged,difference"
"You run git restore src/app.js. Can you get those working directory changes back through Git?","No. git restore overwrites the working directory file from the index without creating any Git object for the discarded content. The changes were never staged, never committed, and are not in the reflog. Potential recovery only through: IDE local file history (VS Code Timeline), OS filesystem snapshots (Time Machine, VSS), or developer memory. Always run git diff before using git restore to confirm what will be discarded.","demo06,restore,destructive,recovery"
"What is the difference between git restore --staged and git rm --cached?","Both affect only the index; both leave the working directory file untouched. git restore --staged: restores the index entry to HEAD's version — requires at least one commit, is the daily-use unstage tool. git rm --cached: removes the index entry entirely — no HEAD dependency, works in zero-commit repos, use when stopping tracking of a file (pair with .gitignore). In a repo with commits, git restore --staged is the right choice for simple unstaging.","demo06,restore-staged,rm-cached,difference"
"git add . vs git add -A — what is the key difference?","git add . stages all changes from the current directory downward. Files in parent or sibling directories are not affected. git add -A stages all changes across the entire repository regardless of current directory. Both are recursive within their scope; both stage new files, modifications, and deletions. Use git add -A from the repo root when you want to capture everything everywhere.","demo06,add,add-A,scope"
"What are the subject line rules for a good git commit message?","Imperative mood (Add, Fix, Update — not Added, Fixed, Updated). Under 72 characters. No period at the end. Describes what the commit does, not how. Should complete the sentence: 'If applied, this commit will ___'. Separated from the body by a blank line. The body explains why, not how — the code shows how.","demo06,commit,message,discipline"
"git status shows a file in both 'Changes to be committed' and 'Changes not staged'. What are the three options?","1. git add <file> — update the staged version to the current working dir; next commit includes all edits. 2. git restore --staged <file> — unstage the earlier version; index returns to HEAD; both edits remain on disk as unstaged. 3. git commit — commit the currently staged (older) version; newer working dir edits remain as unstaged modifications for next commit.","demo06,status,staged-and-modified,options"
"What does 'git status shows nothing' mean after a commit?","All tracked files are in the unmodified state — working directory, index, and HEAD all have the same version of every file. It does NOT mean Git forgot the files. git ls-files lists all tracked files regardless of status. An empty git status output is the correct, expected state after a clean commit with no pending changes.","demo06,status,unmodified,empty-output"
"What does git add -p do, and when would you use it?","git add -p enters interactive hunk-by-hunk staging mode. Git shows each diff hunk and asks: y (stage it), n (skip it), s (split into smaller hunks), q (quit). Use it when a file has multiple unrelated changes and you want to commit only some of them — for example, a bug fix and an unrelated refactor in the same file. The result is the index containing exactly the hunks you said y to, with the rest remaining as unstaged working directory changes.","demo06,add,add-p,interactive,hunks"
"You want to stop tracking secrets.env without deleting it from disk, and prevent it from being tracked again. What is the exact sequence?","1. git rm --cached secrets.env — removes from index, keeps file on disk. 2. echo 'secrets.env' >> .gitignore — prevents re-tracking. 3. git add .gitignore — stage the .gitignore update. 4. git commit -m 'Stop tracking secrets.env, add to .gitignore' — commit both changes. Verify: git status should show secrets.env as neither tracked nor untracked (it is now ignored).","demo06,rm-cached,gitignore,untrack"
```

---

## Appendix — Quiz

**06-file-lifecycle-workflow-quiz.md:**

````markdown
# Quiz — Demo 06: File Lifecycle & Basic Workflow

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 07.

---

**Q1.** `git status -s` shows ` M src/app.js`. What is the state of
`src/app.js`?

- A) Staged — the modification is ready to commit
- B) Modified but not staged — the working directory has changes not yet added
- C) Untracked — Git has never seen this file
- D) Unmodified — no changes since last commit

<details>
<summary>Answer</summary>

**B** — ` M` (space left, M right) means the right column (working
directory vs index) has a modification, and the left column (index vs
HEAD) does not — nothing is staged. The file is tracked and modified
on disk, but `git add` has not run since the last commit.

Trap: A would show `M ` (M left, space right).

</details>

---

**Q2.** `git status -s` shows `MM src/tasks.js`. Which commands show
different output?

- A) `git diff` and `git diff --cached` show the same output
- B) `git diff` shows the unstaged changes; `git diff --cached` shows the staged changes
- C) `git diff HEAD` shows nothing because the file has not been committed
- D) `git diff --cached` shows nothing because the working dir changes are newer

<details>
<summary>Answer</summary>

**B** — `MM` means both the index (left M) and working directory (right M)
have changes relative to the other. `git diff` compares working dir vs index
— shows only the unstaged portion. `git diff --cached` compares index vs HEAD
— shows only the staged portion. `git diff HEAD` shows both combined.

</details>

---

**Q3.** You run `git restore --staged src/config.js`. What changes and
what stays the same?

- A) The working directory file is discarded; the index entry stays
- B) The index entry is restored to HEAD's version; the working directory file is untouched
- C) Both the index and working directory are restored to HEAD's version
- D) The file is removed from the index and from the working directory

<details>
<summary>Answer</summary>

**B** — `git restore --staged` only affects the index — it restores the
index entry to HEAD's version of that file. The working directory file is
completely untouched: your edits remain on disk exactly as they were.
After this command, `git status` shows the file as modified but unstaged.

Trap: C describes running both `git restore --staged` and `git restore`.
D describes `git rm`.

</details>

---

**Q4.** You run `git restore src/app.js` to discard experimental changes.
Can you recover those changes through Git?

- A) Yes — they are in the reflog
- B) Yes — they are in `.git/objects/` as an orphaned blob
- C) No — the changes were never staged or committed; they are permanently gone from Git's perspective
- D) Yes — `git fsck --lost-found` recovers them

<details>
<summary>Answer</summary>

**C** — `git restore` overwrites the working directory file from the index
without creating any Git object. The discarded content was never in the
index, never committed, and is not in the reflog (which tracks ref
movements, not discarded working directory content). Only non-Git recovery
paths exist: IDE local history, OS snapshots.

Trap: A is wrong — the reflog records HEAD movements, not discarded edits.
B is wrong — no blob was written for the discarded working directory content.

</details>

---

**Q5.** What is the key difference between `git restore --staged` and
`git rm --cached`?

- A) `git restore --staged` requires HEAD to exist; `git rm --cached` does not
- B) `git rm --cached` deletes the file from disk; `git restore --staged` does not
- C) `git restore --staged` removes the index entry; `git rm --cached` restores it to HEAD
- D) They are equivalent — use whichever you prefer

<details>
<summary>Answer</summary>

**A** — `git restore --staged` restores the index to HEAD's version and
therefore requires a resolvable HEAD (at least one commit). `git rm --cached`
removes the index entry entirely and has no HEAD dependency — it works in
repos with zero commits. In normal daily use with commits present, both
achieve a similar visible result (file becomes unstaged), but their intent
and preconditions differ.

Trap: B is wrong — neither command deletes the file from disk.
C has the descriptions backwards.

</details>

---

**Q6.** You are in `src/utils/` and run `git add .`. Which files are staged?

- A) All changed files in the entire repository
- B) Only files in `src/utils/` and its subdirectories
- C) Only `src/utils/` — the directory itself, not its contents
- D) All files in `src/` and its subdirectories

<details>
<summary>Answer</summary>

**B** — `git add .` stages all changes from the current directory downward.
Running it from `src/utils/` stages only that subtree. Files in `src/` root,
the repo root, or sibling directories are not staged. Use `git add -A` from
the repo root to stage everything everywhere.

Trap: A describes `git add -A`. D would require running from `src/`.

</details>

---

**Q7.** Which commit subject line best follows convention?

- A) `"updated the task manager"`
- B) `"Fix: null pointer when done() called with unknown ID"`
- C) `"Add done() method to TaskManager"`
- D) `"This commit adds a done method that marks tasks complete."`

<details>
<summary>Answer</summary>

**C** — Imperative mood, under 72 characters, no period, describes what
the commit does without explaining how.

A is past tense (should be present/imperative) and vague.
B has a prefix label (`Fix:`) and a colon — valid in Conventional Commits
format but not required in plain Git style; the description is specific though.
D is past tense, over-explains, and ends with a period — subject line
should not be a full sentence.

If your team uses Conventional Commits, B is actually correct for that
convention. C is correct for plain Git commit message style.

</details>

---

**Q8.** `git status` shows nothing after you make edits. What are the
two most likely causes?

- A) Git crashed, and you are not in a repository
- B) The files are untracked and `.gitignore` is hiding them, OR the files are unmodified
- C) The edits are automatically committed by Git
- D) You need to run `git fetch` to refresh status

<details>
<summary>Answer</summary>

**B** — Two causes for empty `git status`: (1) all tracked files are
unmodified (working dir = index = HEAD) — the normal state after a clean
commit; (2) the edited files are untracked AND listed in `.gitignore` — Git
sees them but suppresses them from status output. Use `git status --ignored`
to see ignored files explicitly.

Trap: C is wrong — Git never auto-commits. D is wrong — `git fetch` affects
remote tracking, not local status.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 8/8 | Import Anki CSV and move to Demo 07 |
| 7/8 | Review the wrong answer, then proceed |
| 6/8 | Re-read the relevant README section, retry quiz |
| Below 6/8 | Re-read Demo 06 and redo the walkthrough before proceeding |
````