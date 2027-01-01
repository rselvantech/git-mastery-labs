# Demo 07 — Inspecting History: The Full Toolkit

## Overview

In Demo 06 you built three commits on the `taskflow` project. In real
teams, a repository accumulates hundreds or thousands of commits from
multiple contributors. The history is only useful if you can navigate it
— finding which commit introduced a bug, who changed a file and why,
all commits by a specific author in the last two weeks, or every commit
that added or deleted a particular function.

This demo covers every `git log` option you will reach for in daily work,
plus `git show` and `git shortlog`. By the end you will be able to answer
any question about a repository's history without guessing at flags.

**How to use the labs.** The walkthrough in Part 3 is the continuous lab.
The **Try it** blocks in Parts 1 and 2 are optional, independent practice:
each builds its own throwaway repository in a `try-it` folder, so you can do
any of them, in any order, before or after the walkthrough. In a terminal,
`git log` also prints branch names in parentheses after some hashes, for
example `(HEAD -> main)`; the output shown has them only where the command
has `--decorate`.

**What this demo covers:**

- `git log` — all practical options in depth
- Format flags: `--oneline`, `--stat`, `-p`, `--format`
- Filter flags: `--since`/`--until`, `--author`, `--grep`, `--diff-filter`
- Dates in filters — which date is compared, and why a date with no
  time of day is unreliable
- Graph flags: `--graph`, `--all` — read on a straight history and on
  a fork
- Search flags: `-S` (pickaxe), `-G` (regex pickaxe), compared side by
  side with `--grep`
- `HEAD~N` — naming a commit by counting parents back from `HEAD`
- `git show` — inspect any single commit, tag, or object
- `git shortlog` — summarize history by contributor
- Real patterns: who changed a file, when a bug was introduced

> **Checkpoint note:** This demo has two halves. Part 1 is concepts — how
> `git log` works, how `HEAD~N` counts back, which flags change what is
> shown versus which commits appear, and how dates are compared.
> Parts 2–4 are hands-on — the
> commands, a walkthrough, and a decision guide. A checkpoint after Part 1
> marks a natural place to stop and resume.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 06 complete | File lifecycle and workflow understood | `git status` and `git commit` comfortable |
| Git version | 2.56.1 or newer | `git --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Demo 07 uses its own isolated repository — `src/taskflow/` — built in
> Step 1 with a realistic 7-commit history across two contributors. Every
> date in the setup carries an explicit `+0000` timezone, so the hashes
> and dates you see are identical on every machine.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `git log` traversal | How `git log` walks the parent chain; why order is newest-first |
| Format flags | How `--oneline`, `--stat`, `-p`, and `--format` change what is shown per commit |
| Filter flags | How `--since`, `--author`, `--grep`, `--diff-filter` restrict which commits appear |
| Dates in filters | Which date `--since`/`--until` compare, and why a date without a time of day gives different results at different hours |
| Graph flags | What `--graph` and `--all` show and when each is useful, on a straight history and on a fork |
| `HEAD~N` | How to name a commit by counting parents back from `HEAD`, and why the number counts links, not days |
| `~N` vs `^N` | `~` follows first parents; `^N` picks the Nth parent of a merge; `HEAD^2:file` and `:/text` name a file or search by message |
| Pickaxe search | How `-S` and `-G` find the commit that added or removed a string or pattern |
| Search flags compared | When to reach for `--grep` (the message), `-S` (a count) or `-G` (a changed line) |
| `git show` | How to inspect any single commit, including its diff |
| `git shortlog` | How to count commits per contributor |
| `git log -p` | How to see the full diff for every commit in one command |

---

## Directory Structure

```
07-inspecting-history/
├── README.md                        # this file
├── 07-inspecting-history-anki.csv   # Anki flashcard deck
├── 07-inspecting-history-quiz.md    # standalone quiz
└── src/
    ├── try-it/                      # Try-it labs (created when you run one)
    ├── taskflow/                    # isolated repo with pre-built history
    └── break-fix/                   # Break-Fix (created when run)
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 06.*

1. `git status -s` shows `"MM" src/tasks.js`. What does each column mean,
   and what do `git diff` vs `git diff --cached` each show for this file?

2. You run `git restore src/app.js` to discard changes. Can you recover
   those working directory changes through Git? Why or why not?

3. What is the difference between `git restore --staged` and
   `git rm --cached`? When would you use each?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Left `M` = modification staged (index differs from HEAD). Right `M` =
further modification in working directory (working dir differs from index).
`git diff` shows only the right column — the unstaged portion (working dir
vs index). `git diff --cached` shows only the left column — the staged
portion (index vs HEAD). `git diff HEAD` shows both combined.

**2.** No. `git restore <file>` overwrites the working directory file from
the index without creating any Git object. The discarded content was never
staged, never committed, and is not in the reflog. Only non-Git recovery
paths exist: IDE local history (VS Code Timeline), OS filesystem snapshots.

**3.** `git restore --staged <file>` restores the index entry to HEAD's
version — unstages without removing tracking. Requires HEAD to exist (at
least one commit). Use for everyday unstaging. `git rm --cached <file>`
removes the index entry entirely — stops Git tracking the file. No HEAD
required; works in zero-commit repos. Use when you want to untrack a file,
typically paired with `.gitignore`.

</details>

---

## Part 1 — How git log Works, and Which Flag Does What

### The parent chain — there is no history file

Every commit stores a pointer to its parent. `git log` starts at HEAD,
reads that commit, follows its parent pointer to the previous commit, and
keeps going until it reaches the root commit, which has no parent. That is
why the output is newest-first. Nothing is read from a separate history
file — the chain is the history, and the flags you pass change what is
shown at each commit or which commits appear, not where the data comes
from.

**A real-life picture first.** Think of a stack of dated meeting notes
where every sheet has one line at the top: "continues from sheet …".
To read the whole story you start at the newest sheet and follow that
line back, sheet by sheet, until you reach a sheet that continues from
nothing. `git log` does exactly that. In Git's words, each commit
stores its **parent** (the commit just before it), `HEAD` is the commit
you are on, and the first commit — the **root** — has no parent.

The demo history you will build in Step 1, drawn that way (an arrow
points from a commit to its parent):

```
 4979856 ◄─ e0320e6 ◄─ 991e2e1 ◄─ 874d32e ◄─ 4abadee ◄─ ae7226a ◄─ a11cbf9
 Initial    done()     Storage    CLI        Tests      Fix        Bump
 (root)                                                            (newest)
 HEAD~6     HEAD~5     HEAD~4     HEAD~3     HEAD~2     HEAD~1     HEAD
```

### Naming a commit by counting back: `HEAD~N`

Demo 05 first defined `HEAD~N` (and `HEAD^{tree}`) in its Part 2 legend
and the `git rev-parse` introduction. This section does not redefine
them; it shows how the same notation reads against a `git log` listing.

The bottom row of the drawing is a code you will type in Part 2 and
Part 3 (`git show HEAD~2`, for instance). `HEAD~N` means "start at
`HEAD` and step back N parents":

| Name | Means | In this demo |
|---|---|---|
| `HEAD` | the commit you are on | `a11cbf9` Bump version to 0.2.0 |
| `HEAD~1` | its parent, one step back | `ae7226a` Fix variable name collision in done() |
| `HEAD~2` | two steps back | `4abadee` Add unit tests for TaskManager |
| `HEAD~6` | six steps back — here the root commit | `4979856` Initial project structure |

The number counts parent links. It does not count days, and it does not
skip commits by another author.

### `~` versus `^` — which parent?

`HEAD~N` counts back along **first parents**. A normal commit has one
parent, so there is nothing to choose. A **merge commit** has two or
more, and `^N` is how you pick one: `HEAD^1` is the first parent and
`HEAD^2` the second. (`HEAD^` alone means `HEAD^1`.) The history in this
demo is a straight line, so every commit has exactly one parent and
`~1` and `^1` are the same thing here. The merge below is a small
separate example.

> **Try it 1 — naming a parent: `~N`, `^1` and `^2` on a merge** · about 5 minutes
>
> A small history with one merge, to see which commit each spelling names.
> `git merge` only creates the two-parent commit here; it is taught later in
> the series. `<h1>`, `<h2>` stand for hashes (yours differ): the same label
> means the same commit.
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
> **Task 1 — build a history with a merge**
>
> ```bash
> echo a > a.txt
> git add a.txt
> git commit -q -m "Add a"
> echo b > b.txt
> git add b.txt
> git commit -q -m "Add b"
> git switch -qc side
> echo s > s.txt
> git add s.txt
> git commit -q -m "Add s on side"
> git switch -q main
> echo c > c.txt
> git add c.txt
> git commit -q -m "Add c on main"
> git merge -q --no-ff -m "Merge side" side
> git log --oneline --graph
> # *   <h1> Merge side
> # |\
> # | * <h2> Add s on side
> # * | <h3> Add c on main
> # |/
> # * <h4> Add b
> # * <h5> Add a
> ```
>
> *Shows:* the merge commit sits on top and joins two lines: `side` and
> `main`.
>
> **Task 2 — name each parent**
>
> ```bash
> git log --oneline -1 HEAD
> # <h1> Merge side
> git log --oneline -1 HEAD~1
> # <h3> Add c on main
> git log --oneline -1 HEAD^1
> # <h3> Add c on main
> git log --oneline -1 HEAD^2
> # <h2> Add s on side
> git log --oneline -1 HEAD~2
> # <h4> Add b
> git log --oneline -1 HEAD^2~1
> # <h4> Add b
> ```
>
> *Shows:* `~1` and `^1` both name the first parent (the branch you were
> on); `^2` names the branch merged in; `HEAD^2~1` steps back once from
> there.
>
> **Task 3 — a parent that does not exist, a file, a search**
>
> ```bash
> git rev-parse --verify HEAD^3
> # fatal: Needed a single revision
> git show HEAD^2:s.txt
> # s
> git log --oneline -1 :/"Add b"
> # <h4> Add b
> ```
>
> *Shows:* a merge has two parents, so `^3` fails; `<commit>:<file>` prints
> the file as it was there; `:/text` finds the newest commit whose message
> matches.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

| Name | Means | Result |
|---|---|---|
| `HEAD` | the merge commit | `Merge side` |
| `HEAD~1`, `HEAD^1` | first parent (the branch you were on) | `Add c on main` |
| `HEAD^2` | second parent (the branch merged in) | `Add s on side` |
| `HEAD~2` | the first parent of the first parent | `Add b` |
| `HEAD^2~1` | one step back from the second parent | `Add b` |
| `HEAD^3` | a third parent; this merge has two | fails |

Two more forms name a file or search by message. Both are used from
Part 2 on:

| Spelling | Means | Result above |
|---|---|---|
| `HEAD^2:s.txt` | that file as it was in that commit | prints `s` |
| `:/Add b` | the newest commit whose message matches the text | `Add b` |

A third family, `@{N}` (`stash@{0}`, `HEAD@{1}`, `@{-1}`), does not walk
parents at all. It walks the **reflog**, a local log of where one name
pointed over time. Demo 09 teaches it.

A **stash** (Demo 09) is also stored as a commit with more than one
parent, so `^N` works on it too: `stash@{0}^1` is the commit the stash was
made on and `stash@{0}^2` is a commit recording the index. The two
families can be combined: `stash@{0}~1` first takes the newest stash from
the reflog, then steps to its first parent. That is the same commit as
`stash@{0}^1`, not the older stash (which is `stash@{1}`). Demo 09 shows
this live.

### Format flags vs filter flags

Every `git log` flag does one of two jobs. Format flags change how each
commit is shown; filter flags decide which commits are shown at all.
Every flag in the box below is introduced in Part 2; read the box now
as a map.

```
FILTER flags — which commits appear     FORMAT flags — how each is shown
────────────────────────────────────    ────────────────────────────────────
--since / --until   committer date      --oneline   hash + subject
--author            author name/email   --stat      + files changed
--grep              commit message      -p          + full diff
--diff-filter       files added/changed --format    custom placeholders
-S / -G             code content        --graph     ASCII topology
-<n>  (e.g. -3)     how many commits    --decorate  branch/tag labels
-- <path>           commits touching it --date=…    how dates are printed
```

The three search flags — `--grep`, `-S` and `-G` — look alike and
answer different questions. A comparison at the end of Part 2 sets
them side by side once all three have been used.

### Which date, and which time?

Three facts about dates in `git log` filters (the flags themselves are
introduced in Part 2):

- `--since` and `--until` compare the **committer** date, not the author
  date. Demo 05 explains the two fields; they differ for commits that
  were rewritten after the fact, such as rebased or cherry-picked ones
  (taught later in the series), where the gap can be weeks.
- A date **with no time of day** — `--since="2024-01-14"` — borrows the
  **current time of day**. Commits made earlier on that day than the
  moment you run the command fall outside `--since`, and commits made
  later than that moment fall outside `--until`. Run the same command in
  the morning and in the afternoon and you can get different commits. Give
  an explicit time — `--since="2024-01-14 00:00"` — for a window that is
  the same every time.
- Relative dates such as `"1 week ago"` and `"1 week"` behave the same.

> **Checkpoint:** Part 1 covers the concepts — you can stop here and
> resume at Part 2 without losing anything. Parts 2–4 are hands-on: the
> commands, the walkthrough, and the decision guide.

---

## Part 2 — Command Introductions

Three commands are the subject of this demo. `git log` was introduced at
surface level in Demo 05, and `git show HEAD:<file>` and `git show :<file>`
in Demo 06; here you learn all three in full. Each block below introduces
one command, and the **Try it** units after it let you run it yourself.
Every date in the demo history is fixed, so the hashes you see are the
hashes you will get. After the
three commands, a comparison subsection sets `--grep`, `-S` and `-G`
side by side. Part 3 uses the commands in order.

### The demo history used by every block below

Every Try it unit below rebuilds the same repository, the one Step 1
builds: seven commits on `main` by two authors, a clean working tree,
and `HEAD` at `a11cbf9`. The table lists it:

| Name | Commit | Author | Date (UTC, 2024) | Subject | Files |
|---|---|---|---|---|---|
| `HEAD~6` | `4979856` | Alice Dev | Jan 10 09:00 | Initial project structure | `README.md`, `package.json`, `src/tasks.js` added |
| `HEAD~5` | `e0320e6` | Alice Dev | Jan 11 10:00 | Add done() method to TaskManager | `src/tasks.js` modified |
| `HEAD~4` | `991e2e1` | Bob Ops | Jan 12 14:00 | Add file-based storage layer | `src/storage.js` added |
| `HEAD~3` | `874d32e` | Alice Dev | Jan 13 09:30 | Add CLI entry point with add/list commands | `src/cli.js` added |
| `HEAD~2` | `4abadee` | Bob Ops | Jan 14 11:00 | Add unit tests for TaskManager | `tests/tasks.test.js` added |
| `HEAD~1` | `ae7226a` | Alice Dev | Jan 15 16:00 | Fix variable name collision in done() | `src/tasks.js` modified |
| `HEAD` | `a11cbf9` | Bob Ops | Jan 16 09:00 | Bump version to 0.2.0 | `package.json` modified |

Only Try it 5 adds to it: it builds a second branch, `side`, and says so.

### Command introduction — `git log`

```
NAME
  git log — show commit history by traversing parent pointers from HEAD

SYNTAX
  git log                            full history from HEAD
  git log --oneline                  one line per commit: hash + subject
  git log --stat                     files changed per commit
  git log -p [-- <path>]             full diff per commit
  git log --format="<placeholders>"  custom output
  git log --since=<d> --until=<d>    filter by committer date
  git log --author=<pattern>         filter by author name or email
  git log --grep=<pattern>           filter by commit message
  git log -S "<string>"              commits that changed a string's count
  git log -G "<regex>"               commits with a matching changed line
  git log --diff-filter=A|M|D|R      filter by what happened to files
  git log --graph --all --decorate   topology across all branches

OPTIONS
  Format:   --oneline, --stat, -p, --name-only, --format="…",
            --date=format:"%Y-%m-%d"
            placeholders: %h short hash, %H full hash, %an author name,
            %ae author email, %ad author date, %cd committer date,
            %s subject, %b body
  Filter:   --since / --until, --author, --grep (add -i for
            case-insensitive; several --grep flags are OR unless you add
            --all-match), --diff-filter=A (added) M (modified) D (deleted)
            R (renamed), -S, -G, -<n> (only n commits), -- <path>
  Graph:    --graph, --all (every branch and tag), --decorate (labels)
  Most flags take their value as --flag=value or --flag value; the two
  forms are identical.

WHY
  git log is how you answer every "what happened?" question about a repo's
  history. Knowing one flag means knowing how to check recent commits.
  Knowing all flags means being able to answer forensic questions: who
  touched this function, when did this bug appear, what changed in the last
  sprint, how many commits did each team member make this month.

PRECONDITION
  # Requires: at least one commit. With none it fails with "fatal: your
  #   current branch 'main' does not have any commits yet".
  # git log opens a pager by default. Use git --no-pager log … to bypass
  #   it, or set core.pager "" (Demo 01).
  # --since/--until compare the COMMITTER date. A date with no time of day
  #   borrows the current time of day, so give an explicit time
  #   ("2024-01-14 00:00") when you want the same result every run.
  # --author, --grep, -S and -G are case-sensitive; add -i for
  #   case-insensitive matching of --author and --grep.

SCENARIOS
  Real life: you inherit a shared folder of dated project notes. Before
  touching anything you flip through them: newest first, then only one
  person's notes, then only those that mention "storage".
  Quick check of recent activity:      git log --oneline -5
  Find a teammate's recent work:       git log --oneline --author="name"
  Review a window of work:
    git log --oneline --since="2024-01-14 00:00" --until="2024-01-16 23:59"
  Trace when a bug was introduced:     git log -S "suspect-string"
  Full repository picture across branches:
    git log --oneline --graph --all --decorate

WHAT IT DOES
  Reads HEAD → resolves to the current commit hash.
  Reads that commit's parent field → resolves to the previous commit.
  Continues following parent fields until reaching a root commit (no parent).
  Prints each commit according to the format flags provided.
  Applies filter flags to include/exclude commits from output.
  There is no history file — git log traverses the parent chain on demand.
```

> **Try it 2 — `git log`: the format flags** · about 4 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo.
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — one line per commit, then one commit in full**
>
> ```bash
> git log --oneline
> # a11cbf9 Bump version to 0.2.0
> # ae7226a Fix variable name collision in done()
> # 4abadee Add unit tests for TaskManager
> # 874d32e Add CLI entry point with add/list commands
> # 991e2e1 Add file-based storage layer
> # e0320e6 Add done() method to TaskManager
> # 4979856 Initial project structure
> git log -1
> # commit a11cbf95adebf7d4b6201945adb57c9094ee61f0
> # Author: Bob Ops <bob@taskflow.io>
> # Date:   Tue Jan 16 09:00:00 2024 +0000
> #
> #     Bump version to 0.2.0
> ```
>
> *Shows:* `--oneline` is hash and subject; plain `git log` adds author,
> date and the message.
>
> **Task 2 — add the files each commit changed**
>
> ```bash
> git log --oneline --stat -3
> # a11cbf9 Bump version to 0.2.0
> #  package.json | 2 +-
> #  1 file changed, 1 insertion(+), 1 deletion(-)
> # ae7226a Fix variable name collision in done()
> #  src/tasks.js | 4 ++--
> #  1 file changed, 2 insertions(+), 2 deletions(-)
> # 4abadee Add unit tests for TaskManager
> #  tests/tasks.test.js | 6 ++++++
> #  1 file changed, 6 insertions(+)
> ```
>
> *Shows:* `--stat` lists each commit's files with a count of added and
> removed lines.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Try it 3 — `git log`: the filter flags** · about 5 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo.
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — by author, and by message**
>
> ```bash
> git log --oneline --author="Alice"
> # ae7226a Fix variable name collision in done()
> # 874d32e Add CLI entry point with add/list commands
> # e0320e6 Add done() method to TaskManager
> # 4979856 Initial project structure
> git log --oneline --grep="TaskManager"
> # 4abadee Add unit tests for TaskManager
> # e0320e6 Add done() method to TaskManager
> ```
>
> *Shows:* `--author` matches the author name or email; `--grep` matches the
> commit message.
>
> **Task 2 — by what happened to files**
>
> ```bash
> git log --oneline --diff-filter=A --name-only
> # 4abadee Add unit tests for TaskManager
> # tests/tasks.test.js
> # 874d32e Add CLI entry point with add/list commands
> # src/cli.js
> # 991e2e1 Add file-based storage layer
> # src/storage.js
> # 4979856 Initial project structure
> # README.md
> # package.json
> # src/tasks.js
> ```
>
> *Shows:* `--diff-filter=A` keeps the commits that added a file;
> `--name-only` prints which.
>
> **Task 3 — by date, with an explicit time**
>
> ```bash
> git log --oneline --since="2024-01-14 00:00" --until="2024-01-16 23:59"
> # a11cbf9 Bump version to 0.2.0
> # ae7226a Fix variable name collision in done()
> # 4abadee Add unit tests for TaskManager
> ```
>
> *Shows:* a date with a time gives the same window every time you run it.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `--grep="TaskManager"` finds two commits because only
> two *messages* contain the word — "Initial project structure" does not.
> `--name-only` prints the filenames straight under each subject line.

> **Try it 4 — `git log`: search the code, and a short graph** · about 5 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo.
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — count a string with -S**
>
> ```bash
> git log --oneline -S "TaskManager"
> # 4abadee Add unit tests for TaskManager
> # 874d32e Add CLI entry point with add/list commands
> # e0320e6 Add done() method to TaskManager
> # 4979856 Initial project structure
> git log --oneline -S "done" -- src/tasks.js
> # e0320e6 Add done() method to TaskManager
> # 4979856 Initial project structure
> ```
>
> *Shows:* `-S` lists the commits where the number of occurrences of the
> string changed; `-- <path>` limits it to one file.
>
> **Task 2 — match changed lines with -G**
>
> ```bash
> git log --oneline -G "t\.done|task\.done"
> # ae7226a Fix variable name collision in done()
> # e0320e6 Add done() method to TaskManager
> ```
>
> *Shows:* `-G` takes a regular expression and lists the commits with an
> added or removed line that matches.
>
> **Task 3 — a short graph with branch labels**
>
> ```bash
> git log --oneline --graph --all --decorate -3
> # * a11cbf9 (HEAD -> main) Bump version to 0.2.0
> # * ae7226a Fix variable name collision in done()
> # * 4abadee Add unit tests for TaskManager
> ```
>
> *Shows:* with one branch the graph is a straight line; `(HEAD -> main)`
> labels the tip.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `-S "TaskManager"` finds four commits — any commit that
> added a line containing the word, including the CLI file and the
> `done()` method, not just the tests. `-S "done"` skips the Fix commit:
> it rewrote a line but the count of `done` in the file did not change.
> `-G` finds it, because a changed line matches.

> **Try it 5 — `git log --graph --all`: a history that forks** · about 5 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo. Part 3, Step 12
> adds one more commit, on a branch `side`, with the Fix commit as its
> parent. `git commit-tree` and `git update-ref` (Demo 05) build it without
> a branching command.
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — add a commit on a second branch**
>
> ```bash
> SIDE=$(by bob 2024-01-15T18:00 git commit-tree -p HEAD~1 \
>   -m "Try a side experiment" 'HEAD~1^{tree}')
> echo $SIDE
> # c1f73650a3b20af7d28441ec20f2e5c581585916
> git update-ref refs/heads/side $SIDE
> git branch
> # * main
> #   side
> ```
>
> *Shows:* the new commit has the Fix commit as its parent but is on no
> branch until `update-ref` points `side` at it. The hash is the same for
> everyone: same tree, parent, author and date.
>
> **Task 2 — see the fork, then the straight view**
>
> ```bash
> git log --oneline --graph --all --decorate
> # * a11cbf9 (HEAD -> main) Bump version to 0.2.0
> # | * c1f7365 (side) Try a side experiment
> # |/
> # * ae7226a Fix variable name collision in done()
> # * 4abadee Add unit tests for TaskManager
> # * 874d32e Add CLI entry point with add/list commands
> # * 991e2e1 Add file-based storage layer
> # * e0320e6 Add done() method to TaskManager
> # * 4979856 Initial project structure
> git log --oneline --graph
> # * a11cbf9 Bump version to 0.2.0
> # * ae7226a Fix variable name collision in done()
> # * 4abadee Add unit tests for TaskManager
> # * 874d32e Add CLI entry point with add/list commands
> # * 991e2e1 Add file-based storage layer
> # * e0320e6 Add done() method to TaskManager
> # * 4979856 Initial project structure
> git log --oneline --all
> # a11cbf9 Bump version to 0.2.0
> # c1f7365 Try a side experiment
> # ae7226a Fix variable name collision in done()
> # 4abadee Add unit tests for TaskManager
> # 874d32e Add CLI entry point with add/list commands
> # 991e2e1 Add file-based storage layer
> # e0320e6 Add done() method to TaskManager
> # 4979856 Initial project structure
> ```
>
> *Shows:* `--all` shows `side`; without it only the current branch is
> followed, so the history looks straight.
>
> ---
> *End of Try it 5. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** with `--graph --all` the history is no longer a
> straight line: `main` and `side` each have one commit on top of the
> same parent, and `|/` marks where the two lines join, at `ae7226a`.
> Without `--all`, `git log` follows only the current branch, so the
> `side` commit is invisible and the chain looks straight. `--all` also
> works without `--graph`: it simply lists the extra commit.

---

### Command introduction — `git show`

```
NAME
  git show — show any Git object with its full details and diff

SYNTAX
  git show                     the most recent commit (HEAD), with its diff
  git show <commit>            a specific commit
  git show HEAD~2              the commit two steps before HEAD
  git show --stat <commit>     the commit summary without the diff
  git show <commit>:<path>     a file's content as of that commit
  git show <commit> -- <path>  the commit, with its diff limited to a path

OPTIONS
  --stat      metadata plus a per-file summary, no line-by-line diff
  -- <path>   limit the diff to one path
  <commit>:<path> is a revision:path argument, not a flag
  <commit>    HEAD, HEAD~N (N parents back from HEAD, see Part 1), a
              hash, or a branch name

WHY
  git log tells you which commits exist. git show tells you exactly what
  one specific commit contains — the full metadata and the complete diff.
  It is the natural next step after git log: find the commit in the log,
  then git show it to read what actually changed. Demo 06 used the
  HEAD:<file> and :<file> forms; this demo covers the rest.

PRECONDITION
  # Requires: a valid commit hash or ref. For <commit>:<path> the path
  #   must exist at that commit, or Git fails with "fatal: path '<path>'
  #   does not exist in '<commit>'".
  # WATCH THE COLON: git show <commit> <path> (a space instead of the
  #   colon) does NOT error. It succeeds, but shows the whole commit with
  #   its diff limited to that path — the same as
  #   git show <commit> -- <path> — NOT the file's content. It is a silent
  #   wrong-tool trap: the output looks plausible.

SCENARIOS
  Real life: from that folder of notes you pull out one sheet and read
  it closely — what it says and what it changed — or you read an old
  version of one page as it was back then.
  Inspect the most recent commit in full:         git show
  Read a specific commit found in git log:        git show ae7226a
  See what a file looked like six commits ago:    git show HEAD~6:src/tasks.js
  Quick summary of a commit, no diff:             git show --stat HEAD~2

WHAT IT DOES
  For a commit, prints its metadata (hash, author, date, message) and the
  diff it introduced. For <commit>:<path>, prints that file's content as it
  existed in the commit's tree. Read-only — nothing is checked out.
```

> **Try it 6 — `git show`: a commit, a file, and the missing colon** · about 5 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo.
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — a commit with its diff**
>
> ```bash
> git --no-pager show HEAD
> # commit a11cbf95adebf7d4b6201945adb57c9094ee61f0
> # Author: Bob Ops <bob@taskflow.io>
> # Date:   Tue Jan 16 09:00:00 2024 +0000
> #
> #     Bump version to 0.2.0
> #
> # diff --git a/package.json b/package.json
> # index aeb0207..bbce5dd 100644
> # --- a/package.json
> # +++ b/package.json
> # @@ -1 +1 @@
> # -{ "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> # +{ "name": "taskflow", "version": "0.2.0", "main": "src/cli.js" }
> ```
>
> *Shows:* metadata plus the diff the commit introduced.
>
> **Task 2 — a file as it was, and a commit summary**
>
> ```bash
> git --no-pager show HEAD~6:src/tasks.js
> # class TaskManager {
> #   constructor() { this.tasks = []; }
> #   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
> #   list() { return this.tasks; }
> # }
> # module.exports = TaskManager;
> git --no-pager show --stat HEAD~2
> # commit 4abadee4abf48136401b0ef355556876b6ff3a69
> # Author: Bob Ops <bob@taskflow.io>
> # Date:   Sun Jan 14 11:00:00 2024 +0000
> #
> #     Add unit tests for TaskManager
> #
> #  tests/tasks.test.js | 6 ++++++
> #  1 file changed, 6 insertions(+)
> ```
>
> *Shows:* `<commit>:<path>` prints the file's content at that commit;
> `--stat` drops the line-by-line diff.
>
> **Task 3 — a space instead of the colon**
>
> ```bash
> git --no-pager show HEAD~6 src/tasks.js
> # commit 4979856796ecfb0adfa5ea8d01d41971507ac75b
> # Author: Alice Dev <alice@taskflow.io>
> # Date:   Wed Jan 10 09:00:00 2024 +0000
> #
> #     Initial project structure
> #
> # diff --git a/src/tasks.js b/src/tasks.js
> # new file mode 100644
> # index 0000000..31b3941
> # --- /dev/null
> # +++ b/src/tasks.js
> # @@ -0,0 +1,6 @@
> # +class TaskManager {
> # +  constructor() { this.tasks = []; }
> # +  add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
> # +  list() { return this.tasks; }
> # +}
> # +module.exports = TaskManager;
> ```
>
> *Shows:* no error: Git shows the whole commit with its diff limited to
> that path, not the file's content.
>
> ---
> *End of Try it 6. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** without the colon Git prints the commit and a *diff* of
> the file, not the file itself.

---

### Command introduction — `git shortlog`

```
NAME
  git shortlog — summarize commit history grouped by author

SYNTAX
  git --no-pager shortlog -s -n HEAD          commits per author, sorted
  git --no-pager shortlog -s -n --since=<d> HEAD   the same, in a window
  git --no-pager shortlog -n HEAD             each author's commit subjects

OPTIONS
  -s, --summary   count only — no subject lines
  -n, --numbered  sort by number of commits, descending
  <rev>           the commit to start from (HEAD)
  --since, --until, --author, --grep and the other git log filters also work

WHY
  git shortlog answers "who contributed what?" — useful for team
  retrospectives, recognizing contributions, or auditing activity. It uses
  the same filter flags as git log.

PRECONDITION
  # Requires: at least one commit.
  # With NO revision given and standard input NOT a terminal (a script, a
  #   pipe, CI), git shortlog reads the log from standard input instead of
  #   the repository, and prints nothing (or waits). Pass HEAD — it is
  #   harmless in a terminal and required everywhere else.
  # Use git --no-pager shortlog for short output that must not page.

SCENARIOS
  Real life: at the end of a project the team lead counts how many
  sheets each person contributed: a tally, not a reading.
  Count commits per author:           git --no-pager shortlog -s -n HEAD
  Count commits since a specific date:
    git --no-pager shortlog -s -n --since="2024-01-13 00:00" HEAD

WHAT IT DOES
  Reads every commit reachable from the given revision (filtered by any
  flags), groups the commits by the Author field, and prints a summary
  table or the full list of subjects per author. Read-only.
```

> **Try it 7 — `git shortlog`: who did how much** · about 4 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo.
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — count commits per author**
>
> ```bash
> git --no-pager shortlog -s -n HEAD
> #      4    Alice Dev
> #      3    Bob Ops
> git --no-pager shortlog -s -n --since="2024-01-13 00:00" HEAD
> #      2    Alice Dev
> #      2    Bob Ops
> ```
>
> *Shows:* `-s` counts, `-n` sorts by count; `--since` narrows the window.
>
> **Task 2 — list each author's subjects**
>
> ```bash
> git --no-pager shortlog -n HEAD
> # Alice Dev (4):
> #       Initial project structure
> #       Add done() method to TaskManager
> #       Add CLI entry point with add/list commands
> #       Fix variable name collision in done()
> #
> # Bob Ops (3):
> #       Add file-based storage layer
> #       Add unit tests for TaskManager
> #       Bump version to 0.2.0
> #
> ```
>
> *Shows:* without `-s` every subject is listed under its author.
>
> **Task 3 — no revision, and standard input is not a terminal**
>
> ```bash
> git --no-pager shortlog -s -n < /dev/null
> # (prints nothing)
> ```
>
> *Shows:* with no revision and no terminal, `shortlog` reads the log from
> standard input, not the repository, so it prints nothing.
>
> ---
> *End of Try it 7. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** inside each author's list the subjects run oldest
> first, the opposite of `git log`.

---

### `git log --grep`, `-S` and `-G` — which search finds the commit you want?

You have now used all three, so this is the place to compare them. They
all "search the log", but each one looks at something different, and
using the wrong one prints nothing or the wrong commits.

**A real-life picture.** Back to the stack of meeting notes. `--grep` is
reading only the title line of each sheet (the commit message). `-S` is
asking, for each sheet, "did the number of times this exact word appears
in the notes change here?" `-G` is asking "did this sheet add or cross
out any line that looks like this pattern?"

The same picture in Git, using the Fix commit `ae7226a`, which changed
two lines in `src/tasks.js`:

```
-  const t = this.tasks.find(t => t.id === id);
-  if (t) t.done = true;
+  const task = this.tasks.find(t => t.id === id);
+  if (task) task.done = true;

search               looks at          does it list the Fix commit?
--grep="done"        the message       yes: the message says "in done()"
-S "done"            count of "done"   NO: one removed, one added, the
                                       count did not change
-G "task\.done"      changed lines     yes: an added line matches
```

**What is the same, what differs:**

| | `--grep="<pattern>"` | `-S "<string>"` | `-G "<regex>"` |
|---|---|---|---|
| Searches | The commit **message** | The **code** | The **code** |
| Pattern | A regular expression | An exact string (not a regex) | A regular expression |
| Matches a commit when | the message contains it | the number of occurrences of the string changed | an added or removed line matches |
| Lists a commit that rewrote a line but kept the count | Only if the message matches | No | Yes |
| Typical use | "Which commits mention X?" | "When did this exact text appear or disappear?" | "When did any line like this change?" |

- **Same:** all three filter which commits appear, are case-sensitive
  (`--grep` accepts `-i`), and can be combined with the format flags.
- **Differ:** what they read (message or code), whether the pattern is
  a regex, and whether they look at counts or at changed lines.

Which one do I use?

```
┌───────────────────────────────────────────────────────────────────────┐
│ What do you remember about the commit you are looking for?            │
│   │                                                                   │
│   ├── words from its message                                          │
│   │       ──► git log --grep="words"                                  │
│   │                                                                   │
│   ├── an exact piece of code that appeared or disappeared             │
│   │       ──► git log -S "exact string"                               │
│   │                                                                   │
│   └── a kind of line (a pattern) that was added or changed            │
│           ──► git log -G "regex"                                      │
└───────────────────────────────────────────────────────────────────────┘
```

> **Try it 8 — `--grep`, `-S` and `-G` side by side** · about 4 minutes
>
> The seven-commit history from Part 3, Step 1, rebuilt here: two authors
> (Alice Dev and Bob Ops, chosen per commit with the `by` helper) and fixed
> dates, so the hashes are the ones quoted in this demo. The question: which
> commit renamed `t` to `task` inside `done()`?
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
> by() { # by <alice|bob> <date> <command...>: run it as that author
>   case $1 in alice) N="Alice Dev"; E=alice@taskflow.io ;;
>     bob) N="Bob Ops"; E=bob@taskflow.io ;; esac
>   _d="$2:00+0000"; shift 2
>   GIT_AUTHOR_NAME=$N GIT_AUTHOR_EMAIL=$E GIT_AUTHOR_DATE=$_d \
>   GIT_COMMITTER_NAME=$N GIT_COMMITTER_EMAIL=$E GIT_COMMITTER_DATE=$_d "$@"; }
> ci() { by "$1" "$2" git commit -q -m "$3"; }
> mkdir -p src tests
> cat > README.md << 'EOF'
> # taskflow
> A lightweight task management CLI.
> EOF
> cat > src/tasks.js << 'EOF'
> class TaskManager {
>   constructor() { this.tasks = []; }
>   add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
>   list() { return this.tasks; }
> }
> module.exports = TaskManager;
> EOF
> cat > package.json << 'EOF'
> { "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
> EOF
> git add -A
> ci alice 2024-01-10T09:00 "Initial project structure"
> cat >> src/tasks.js << 'EOF'
>
> TaskManager.prototype.done = function(id) {
>   const t = this.tasks.find(t => t.id === id);
>   if (t) t.done = true;
> };
> EOF
> git add src/tasks.js
> ci alice 2024-01-11T10:00 "Add done() method to TaskManager"
> cat > src/storage.js << 'EOF'
> const fs = require('fs');
> const FILE = '.tasks.json';
> function load() {
>   return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
> }
> function save(tasks) {
>   fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
> }
> module.exports = { load, save };
> EOF
> git add src/storage.js
> ci bob 2024-01-12T14:00 "Add file-based storage layer"
> cat > src/cli.js << 'EOF'
> const TaskManager = require('./tasks');
> const { load, save } = require('./storage');
> const tm = new TaskManager();
> tm.tasks = load();
> const [,, cmd, ...args] = process.argv;
> if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
> if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
> EOF
> git add src/cli.js
> ci alice 2024-01-13T09:30 "Add CLI entry point with add/list commands"
> cat > tests/tasks.test.js << 'EOF'
> const TaskManager = require('../src/tasks');
> test('add creates a task', () => {
>   const tm = new TaskManager();
>   tm.add('write tests');
>   expect(tm.list()).toHaveLength(1);
> });
> EOF
> git add tests/
> ci bob 2024-01-14T11:00 "Add unit tests for TaskManager"
> sed -i -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
>        -e 's/if (t) t.done/if (task) task.done/' src/tasks.js
> git add src/tasks.js
> by alice 2024-01-15T16:00 git commit -q -F - << 'EOF'
> Fix variable name collision in done()
>
> 't' conflicted with loop variable in some environments.
> Renamed to 'task' for clarity and safety.
> EOF
> sed -i 's/"version": "0.1.0"/"version": "0.2.0"/' package.json
> git add package.json
> ci bob 2024-01-16T09:00 "Bump version to 0.2.0"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git status -sb
> # ## main
> cat .git/HEAD
> # ref: refs/heads/main
> git rev-parse --short HEAD
> # a11cbf9
> ```
>
> **Task 1 — ask four ways**
>
> ```bash
> git log --oneline --grep="done"
> # ae7226a Fix variable name collision in done()
> # e0320e6 Add done() method to TaskManager
> git log --oneline -S "done"
> # e0320e6 Add done() method to TaskManager
> # 4979856 Initial project structure
> git log --oneline -G "task\.done"
> # ae7226a Fix variable name collision in done()
> git log --oneline -S "task.done"
> # ae7226a Fix variable name collision in done()
> ```
>
> *Shows:* `--grep` reads messages; `-S "done"` misses the Fix commit
> because the count of `done` did not change; `-G` and `-S "task.done"` find
> it.
>
> ---
> *End of Try it 8. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** `--grep="done"` finds the Fix commit only because its
> message happens to say "done()", and it also lists the `done()` commit
> for the same reason. `-S "done"` misses the Fix commit (the count of
> `done` did not change) and lists the Initial commit, whose file has
> `done: false`. `-G "task\.done"` finds exactly the commit that added
> such a line. `-S "task.done"` also finds it, because that string did
> not exist before the Fix commit: `-S` works when the text itself is
> new.

---

## Part 3 — Walkthrough: Interrogating a Real History

After each step, the **Expected** line says what you should see. Every
hash and date is fixed by the setup, so yours will match.

### Step 1 — Create the repository and build history

```bash
cd ~/git-mastery-labs/07-inspecting-history
mkdir -p src
cd src
mkdir taskflow && cd taskflow
git init -b main
git config user.name "Alice Dev"
git config user.email "alice@taskflow.io"

# Commit 1 — initial structure (Alice, Jan 10)
mkdir -p src tests
cat > README.md << 'EOF'
# taskflow
A lightweight task management CLI.
EOF
cat > src/tasks.js << 'EOF'
class TaskManager {
  constructor() { this.tasks = []; }
  add(title) { this.tasks.push({ id: Date.now(), title, done: false }); }
  list() { return this.tasks; }
}
module.exports = TaskManager;
EOF
cat > package.json << 'EOF'
{ "name": "taskflow", "version": "0.1.0", "main": "src/cli.js" }
EOF
git add -A
GIT_AUTHOR_DATE="2024-01-10T09:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-10T09:00:00+0000" \
git commit -m "Initial project structure"

# Commit 2 — add done() method (Alice, Jan 11)
cat >> src/tasks.js << 'EOF'

TaskManager.prototype.done = function(id) {
  const t = this.tasks.find(t => t.id === id);
  if (t) t.done = true;
};
EOF
git add src/tasks.js
GIT_AUTHOR_DATE="2024-01-11T10:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-11T10:00:00+0000" \
git commit -m "Add done() method to TaskManager"

# Commit 3 — storage layer (Bob, Jan 12)
git config user.name "Bob Ops"
git config user.email "bob@taskflow.io"
cat > src/storage.js << 'EOF'
const fs = require('fs');
const FILE = '.tasks.json';
function load() {
  return fs.existsSync(FILE) ? JSON.parse(fs.readFileSync(FILE)) : [];
}
function save(tasks) {
  fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
}
module.exports = { load, save };
EOF
git add src/storage.js
GIT_AUTHOR_DATE="2024-01-12T14:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-12T14:00:00+0000" \
git commit -m "Add file-based storage layer"

# Commit 4 — CLI entry point (Alice, Jan 13)
git config user.name "Alice Dev"
git config user.email "alice@taskflow.io"
cat > src/cli.js << 'EOF'
const TaskManager = require('./tasks');
const { load, save } = require('./storage');
const tm = new TaskManager();
tm.tasks = load();
const [,, cmd, ...args] = process.argv;
if (cmd === 'add') { tm.add(args.join(' ')); save(tm.tasks); }
if (cmd === 'list') { tm.list().forEach(t => console.log(t)); }
EOF
git add src/cli.js
GIT_AUTHOR_DATE="2024-01-13T09:30:00+0000" \
GIT_COMMITTER_DATE="2024-01-13T09:30:00+0000" \
git commit -m "Add CLI entry point with add/list commands"

# Commit 5 — unit tests (Bob, Jan 14)
git config user.name "Bob Ops"
git config user.email "bob@taskflow.io"
cat > tests/tasks.test.js << 'EOF'
const TaskManager = require('../src/tasks');
test('add creates a task', () => {
  const tm = new TaskManager();
  tm.add('write tests');
  expect(tm.list()).toHaveLength(1);
});
EOF
git add tests/
GIT_AUTHOR_DATE="2024-01-14T11:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-14T11:00:00+0000" \
git commit -m "Add unit tests for TaskManager"

# Commit 6 — bug fix (Alice, Jan 15)
git config user.name "Alice Dev"
git config user.email "alice@taskflow.io"
sed -e 's/const t = this.tasks.find/const task = this.tasks.find/' \
    -e 's/if (t) t.done/if (task) task.done/' \
    src/tasks.js > src/tasks.js.tmp
mv src/tasks.js.tmp src/tasks.js
git add src/tasks.js
GIT_AUTHOR_DATE="2024-01-15T16:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-15T16:00:00+0000" \
git commit -m "Fix variable name collision in done()

't' conflicted with loop variable in some environments.
Renamed to 'task' for clarity and safety."

# Commit 7 — version bump (Bob, Jan 16)
git config user.name "Bob Ops"
git config user.email "bob@taskflow.io"
sed 's/"version": "0.1.0"/"version": "0.2.0"/' package.json > package.json.tmp
mv package.json.tmp package.json
git add package.json
GIT_AUTHOR_DATE="2024-01-16T09:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-16T09:00:00+0000" \
git commit -m "Bump version to 0.2.0"
git log --oneline
```

> **Black-box command:** `git init -b main` creates an empty repository
> whose first branch is named `main`. It is used here only to get one;
> the command is taught in Demo 02. The `git config`
> lines switch the author between commits to simulate two contributors,
> and the `+0000` on every date makes the history identical on every
> machine.

**Expected:** `git log --oneline` lists seven commits, newest first —
`a11cbf9 Bump version to 0.2.0`, `ae7226a Fix variable name collision in
done()`, `4abadee Add unit tests for TaskManager`, `874d32e Add CLI entry
point with add/list commands`, `991e2e1 Add file-based storage layer`,
`e0320e6 Add done() method to TaskManager`, `4979856 Initial project
structure`.

### Step 2 — Full log vs oneline

```bash
git log
git log --oneline
```

**Expected:** the full log prints, per commit, `commit <40-character
hash>`, `Author: <name> <email>`, `Date:   <date>`, and the indented
message — newest first, so the top entry is Bob Ops's `Bump version to
0.2.0`, dated `Tue Jan 16 09:00:00 2024 +0000`. The one-line view prints
the same seven commits as in Step 1.

### Step 3 — --stat: files changed per commit

```bash
git log --oneline --stat
```

**Expected:** under each subject line, the files that commit changed with
line counts, then a summary. The Fix commit shows `src/tasks.js | 4 ++--`
and `1 file changed, 2 insertions(+), 2 deletions(-)`; the Bump commit
shows `package.json | 2 +-`.

> **When to use `--stat`:** code review, understanding the scope of each
> commit at a glance, or finding which commits touched a particular file
> without reading the full diff.

### Step 4 — -p: full diff per commit

```bash
# The full diff for the 2 most recent commits
git log -p -2

# Every change ever made to one file, commit by commit
git log -p src/tasks.js
```

**Expected:** `git log -p -2` prints the Bump commit and the Fix commit,
each followed by its complete unified diff. `git log -p src/tasks.js`
prints three commits — Fix, `done()`, and Initial — each with only the
`src/tasks.js` part of its diff. `-2` counts commits after any path
filter.

> **When to use `-p`:** understanding exactly what changed in a specific
> commit, or reviewing a sequence of changes to one file over time.

### Step 5 — --format: custom output

```bash
git log --format="%h %an %s"

git log --format="%ad %an: %s" --date=format:"%Y-%m-%d"
```

**Expected:** the first command prints seven lines newest first, such as
`a11cbf9 Bob Ops Bump version to 0.2.0` and, last, `4979856 Alice Dev
Initial project structure`. The second prints `2024-01-16 Bob Ops: Bump
version to 0.2.0`, `2024-01-15 Alice Dev: Fix variable name collision in
done()`, and so on back to `2024-01-10`. Placeholders used: `%h` short
hash, `%an` author name, `%s` subject, `%ad` author date.

### Step 6 — --since and --until: filter by date

```bash
# An explicit window — the same result every time
git log --oneline --since="2024-01-14 00:00" --until="2024-01-16 23:59"

# The space form is identical to the = form
git log --oneline --since "2024-01-14 00:00" --until "2024-01-16 23:59"

# No time of day — the result depends on when you run it
git log --oneline --since="2024-01-14" --until="2024-01-16"

# Relative dates: the demo history is from 2024, so both print nothing
git log --oneline --since="1 week ago"
git log --oneline --since="1 week"
```

**Expected:** the first two commands print the same three commits: Bump,
Fix, and Tests (Jan 14–16). The third prints two or three of them, and
which ones depends on the time of day you run it: with no time of day, a
date borrows the current one, so commits made earlier on Jan 14 than
"now" fall outside `--since`, and commits made later on Jan 16 than "now"
fall outside `--until`. Run it in the morning and again in the afternoon
to see the difference. The last two commands print nothing — nothing in
this history is a week old — and behave identically, so `"1 week"` needs
no `ago`.

> **`--since`/`--until` filter by committer date, not author date.** This
> matters for rebased or cherry-picked commits, where author and committer
> dates can differ significantly (Demo 05 explains the two fields; rebase
> and cherry-pick come later in the series). To see committer dates
> explicitly: `git log --format="%cd %s" --date=format:"%Y-%m-%d"`.

### Step 7 — --author: filter by contributor

```bash
git log --oneline --author="Alice"
git log --oneline --author="Bob"
git log --oneline --author="alice@taskflow.io"

git log --oneline --author="ALICE"
git log --oneline --author="ALICE" -i
```

**Expected:** `--author="Alice"` prints Alice's four commits — Fix, CLI,
`done()`, and Initial. `--author="Bob"` prints Bob's three — Bump, Tests,
and Storage. The email form prints Alice's four. `--author="ALICE"` prints
nothing: the match is case-sensitive; adding `-i` prints Alice's four
again. (A lowercase `alice` would also match here, because the email
`alice@taskflow.io` contains it.)

> `--author` matches against the `Author: name <email>` line, and a
> partial match is enough. Use the email for unambiguous filtering.

### Step 8 — --grep: filter by commit message

```bash
git log --oneline --grep="storage"
git log --oneline --grep="TaskManager"

git log --oneline --grep="ADD"
git log --oneline --grep="taskmanager" -i

git log --oneline --grep="Add" --grep="CLI"
git log --oneline --grep="Add" --grep="CLI" --all-match
```

**Expected:** `--grep="storage"` prints `Add file-based storage layer`.
`--grep="TaskManager"` prints two commits, Tests and `done()` — "Initial
project structure" does not contain the word. `--grep="ADD"` prints
nothing: `--grep` is case-sensitive, so it does not match "Add". With `-i`,
`"taskmanager"` prints the same two commits as `"TaskManager"`. Two
`--grep` flags without `--all-match` are OR: four commits contain "Add" or
"CLI" (Tests, CLI, Storage, `done()`). With `--all-match` they are AND:
only `Add CLI entry point with add/list commands`.

### Step 9 — --diff-filter: filter by what happened to files

```bash
# A = Added, M = Modified, D = Deleted, R = Renamed
git log --oneline --diff-filter=A
git log --oneline --diff-filter=M
git log --oneline --diff-filter=A --name-only
```

**Expected:** `--diff-filter=A` prints the four commits that added files —
Tests, CLI, Storage, and Initial. `--diff-filter=M` prints the three that
only modified existing files — Bump, Fix, and `done()`. With `--name-only`
each added-file commit is followed by the files it added: `tests/
tasks.test.js`, `src/cli.js`, `src/storage.js`, and for Initial `README.md`,
`package.json`, and `src/tasks.js` — with no blank lines between commits.

### Step 10 — -S: find commits that changed the count of a string

The pickaxe flags answer "when did this string first appear (or
disappear) from the codebase?" — not "which commits mention it in their
message" (that is `--grep`).

```bash
git log --oneline -S "TaskManager"

git log --oneline -S "done" -- src/tasks.js

git log --oneline -S "TaskManager.prototype.done"
```

**Expected:** `-S "TaskManager"` prints four commits — Tests, CLI,
`done()`, and Initial — because in each of them the number of occurrences
of `TaskManager` in the code changed. `-S "done" -- src/tasks.js` prints
two: `done()` and Initial (the initial file has `done: false`). The Fix
commit is missing because it rewrote a line without changing how many
times `done` occurs in the file. `-S "TaskManager.prototype.done"` prints
one commit: `Add done() method to TaskManager` — the way to find when a
function was introduced.

### Step 11 — -G: regex pickaxe

```bash
git log --oneline -G "t\.done|task\.done"

git log --oneline -G "^function |^[A-Z].* = function"
```

**Expected:** the first command prints two commits — Fix and `done()` —
because a line matching `t.done` or `task.done` was added or removed in
each. The Fix commit shows up here even though `-S "done"` skipped it: the
line changed, so `-G` matches it. The second prints Storage and `done()`,
the two commits that added a function definition.

> **When to use `-S` vs `-G`:**
> - `-S "exact string"` — you know the exact text and want to find
>   when its count in the codebase changed (added or removed).
> - `-G "regex"` — you want to find commits where any added/removed line
>   matches a pattern (e.g. all function definitions, all `console.log`
>   calls).

### Step 12 — --graph and --all, on a straight history and on a fork

```bash
git log --oneline --graph
git log --oneline --graph --all --decorate

# Make the history fork, using two commands from Demo 05. The first
# prints a hash; the second points a new branch, side, at it.
GIT_AUTHOR_DATE="2024-01-15T18:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-15T18:00:00+0000" \
git commit-tree -p HEAD~1 -m "Try a side experiment" HEAD~1^{tree}
git update-ref refs/heads/side c1f73650a3b20af7d28441ec20f2e5c581585916

git log --oneline --graph
git log --oneline --graph --all --decorate
git log --oneline --all
```

**Expected:** the first two commands print seven lines, each starting
with `* ` — one commit each on a straight chain; with `--decorate` the
top line shows `(HEAD -> main)` after the hash (in a terminal Git adds
that label automatically), and `--all` adds nothing yet because there
is only one branch. `git commit-tree` prints
`c1f73650a3b20af7d28441ec20f2e5c581585916` when your Step 1 identity
is Bob Ops; if it prints a different hash, copy that one into the
`update-ref` line instead. After that, `--graph` alone still prints the
same seven-line chain, because `side` is not the current branch. With
`--all --decorate` the graph forks: `a11cbf9 (HEAD -> main)` on the
left, `| * c1f7365 (side)` beside it, `|/` where the lines join, then
`ae7226a` and the older commits as one chain. `git log --oneline --all`
lists eight commits, with `c1f7365` second. Steps 13 and 14 start from
`HEAD`, so `side` does not change their output.

### Step 13 — git show in practice

```bash
# The most recent commit, in full
git --no-pager show HEAD

# A specific past commit — the Fix commit
git --no-pager show HEAD~1

# What src/tasks.js looked like at the initial commit
git --no-pager show HEAD~6:src/tasks.js

# The same without the colon — a different result
git --no-pager show HEAD~6 src/tasks.js

# Quick summary — commit info and file list, no diff
git --no-pager show --stat HEAD~2
```

**Expected:** `show HEAD` prints the Bump commit's metadata and a diff of
`package.json` changing `"version": "0.1.0"` to `"0.2.0"`. `show HEAD~1`
prints the Fix commit — its message body and a diff renaming `t` to
`task` on two lines. `show HEAD~6:src/tasks.js` prints the file itself as
it was in the initial commit: six lines starting `class TaskManager {`.
Without the colon, `show HEAD~6 src/tasks.js` prints the whole initial
commit with a diff of the file (`new file mode 100644`, every line
prefixed `+`) — not the file's content. `show --stat HEAD~2` prints the
Tests commit's metadata plus `tests/tasks.test.js | 6 ++++++` and `1 file
changed, 6 insertions(+)`.

### Step 14 — git shortlog in practice

```bash
git --no-pager shortlog -s -n HEAD

git --no-pager shortlog -s -n --since="2024-01-13 00:00" HEAD

git --no-pager shortlog -n HEAD
```

**Expected:** the first prints `4  Alice Dev` and `3  Bob Ops`. The
second, limited to Jan 13 onward, prints `2  Alice Dev` and `2  Bob Ops`.
The third lists each author's commit subjects under their name, oldest
first: Alice's four, then Bob's three.

---

## Part 4 — Decision Guide: Which Command Answers the Question?

| Question | Command | Why this one |
|---|---|---|
| Which commits mention a word in their message? | `git log --oneline --grep="word"` (add `-i` for any case) | `--grep` searches messages only |
| When did an exact string appear or disappear? | `git log --oneline -S "string"` | Counts occurrences of the string in the code |
| When did a line matching a pattern change? | `git log --oneline -G "regex"` | Matches the content of added and removed lines |
| When was a function introduced? | `git log --oneline -S "TaskManager.prototype.done"` | The exact function text appears in one commit |
| What changed in one file over its lifetime? | `git log -p src/tasks.js` | The path limits both the commits and the diff |
| Which commits added files, and which files? | `git log --oneline --diff-filter=A --name-only` | `A` keeps only commits that added files |
| What shipped in a window of time? | `git log --oneline --since="2024-01-13 00:00" --until="2024-01-16 23:59"` | Explicit times give the same window every run |
| Who contributed how much? | `git --no-pager shortlog -s -n HEAD` | Counts commits per author |
| What did a file look like at an earlier commit? | `git show HEAD~6:src/tasks.js` | The colon prints the content; a space prints a diff |
| What was the commit N steps back? | `git --no-pager show --stat HEAD~N` | `~N` counts parent links back from `HEAD` |
| What does one commit contain? | `git --no-pager show <hash>` (add `--stat` for a summary) | Metadata plus the full diff |
| What does the whole repository look like across branches? | `git log --oneline --graph --all --decorate` | `--all` includes every branch and tag |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# CORE FORMAT FLAGS
# ─────────────────────────────────────────────────────
git log --oneline                          # hash + subject, one line
git log --stat                             # + files and line counts
git log -p                                 # + full diff per commit
git log --format="%h %an %s"              # custom: hash, author, subject
git log --format="%ad %s" --date=format:"%Y-%m-%d"  # with formatted date

# ─────────────────────────────────────────────────────
# FILTER FLAGS
# ─────────────────────────────────────────────────────
git log --since="2024-01-14 00:00"        # date: explicit time
git log --until="2024-01-16 23:59"        # upper date bound
git log --since="2 weeks ago"             # date: relative
git log --author="Alice"                  # by author (case-sensitive)
git log --author="alice" -i               # case-insensitive
git log --grep="keyword"                  # by message content
git log --grep="A" --grep="B" --all-match # AND logic (both must match)
git log --diff-filter=A                   # only commits that Added files
git log --diff-filter=M                   # only commits that Modified files
git log --diff-filter=D                   # only commits that Deleted files

# ─────────────────────────────────────────────────────
# PICKAXE SEARCH
# ─────────────────────────────────────────────────────
git log -S "string"                       # count of "string" changed
git log -G "regex"                        # added/removed line matches regex
git log -S "string" -- path/to/file       # pickaxe restricted to one file

# ─────────────────────────────────────────────────────
# GRAPH FLAGS
# ─────────────────────────────────────────────────────
git log --oneline --graph                 # ASCII commit graph
git log --oneline --graph --all --decorate  # all branches + labels
git log --oneline --all                   # every branch, no graph

# ─────────────────────────────────────────────────────
# INSPECT A SPECIFIC COMMIT
# ─────────────────────────────────────────────────────
git --no-pager show                       # show HEAD commit in full
git --no-pager show <hash>                # show a specific commit
git --no-pager show --stat <hash>         # commit info + file list, no diff
git --no-pager show <hash>:<file>         # file content at that commit
git --no-pager show HEAD~2                # the commit two parents back

# ─────────────────────────────────────────────────────
# CONTRIBUTOR SUMMARY
# ─────────────────────────────────────────────────────
git --no-pager shortlog -s -n HEAD        # commit count per author, sorted
git --no-pager shortlog -s -n --since="2024-01-13 00:00" HEAD  # filtered
```

---

## What You Learned

- ✅ Read the same seven-commit history in several shapes — `--oneline`,
  `--stat`, `-p`, and `--format` — and saw that format flags change what
  each commit shows
- ✅ Narrowed the history with `--since`/`--until`, `--author`, `--grep`,
  and `--diff-filter`, and learned that a date with no time of day gives
  different results at different hours
- ✅ Told `-S` (count of an exact string) from `-G` (a matching changed
  line) by watching the Fix commit appear in one and not the other
- ✅ Read a single commit and a file at an earlier commit with `git show`,
  and hit the missing-colon trap that prints a diff instead of content
- ✅ Counted contributions with `git shortlog`, and learned to pass `HEAD`
  so it works in scripts and pipes
- ✅ Matched each forensic question — who, when, what, how much — to the
  command that answers it

---

## Key Takeaways

1. **`git log` traverses the parent chain — it reads no history file.** Every `git log` invocation follows parent pointers from HEAD backward to the root commit on demand. The flags you pass change what is shown at each commit, not where the data comes from.

2. **Format flags change what is displayed per commit; filter flags change which commits appear.** `--oneline`, `--stat`, `-p`, `--format` are format flags — they affect every commit that passes the filters. `--since`, `--author`, `--grep`, `--diff-filter`, `-S`, `-G` are filter flags — they remove commits from the output entirely.

3. **`-S` finds commits where the number of occurrences of a string changed; `-G` finds commits where an added or removed line matches a regex.** They are not the same: `-S "foo"` does not match a commit where "foo" exists in both the before and after versions with the same count — only where the count changed. `-G "foo"` matches any commit where a line containing "foo" was added or removed.

4. **`--all` is required to see branches other than the current one.** `git log` without `--all` shows only the current branch's ancestry. In a multi-branch repository, the most useful combination is `git log --oneline --graph --all --decorate`. Verified live: once a `side` branch forks from the Fix commit, `git log --oneline --graph` still prints a straight chain of seven commits, and only `--all` adds `c1f7365 (side)` and the fork.

5. **`git show <hash>:<file>` shows a file's content at a specific commit without checking it out — the colon is mandatory, and its absence is a silent trap, not a loud error.** `git show <hash> <file>` (space instead of colon) doesn't fail — it silently shows the commit's diff restricted to that path instead, which is easy to mistake for the intended output.

6. **Use `git --no-pager` before `git log`, `git show`, and `git shortlog` in scripts or when you want output without interactive paging, and pass `HEAD` to `git shortlog` outside a terminal.** The pager (usually `less`) is appropriate for interactive use but blocks scripts and terminal pipes. Setting `git config core.pager ""` disables the pager globally; `git --no-pager` disables it for one command. Separately, when no revision is given and standard input is not a terminal, `git shortlog` reads the log from stdin instead of the repository and prints nothing — `git shortlog -s -n HEAD` works everywhere.

7. **A date with no time of day borrows the current time of day, so `--since="2024-01-14"` can return different commits in the morning and the afternoon.** `--since` and `--until` compare the committer date. Give an explicit time — `--since="2024-01-14 00:00"` — for a window that is the same on every run. Relative dates such as `"1 week"` and `"1 week ago"` behave the same.

8. **`HEAD~N` names the commit N parents back from `HEAD`.** `HEAD` is the commit you are on, `HEAD~1` is its parent, and in the demo history `HEAD~6` is the root commit `4979856`. The number counts parent links, not days and not one author's commits, so `git show HEAD~6:src/tasks.js` prints the file as it was in the first commit.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `git init -b main` | Initialize a new empty repository whose first branch is `main` (taught in Demo 02) |
| `git config user.name "Name"` | Set the author name for this repository only |
| `git config user.email "email"` | Set the author email for this repository only |
| `git add <file>` | Stage a file (used by the Step 1 setup) |
| `git commit -m "message"` | Commit the staged changes (used by the Step 1 setup) |
| `git log` | Full history from HEAD |
| `git log --oneline` | One line per commit: short hash and subject |
| `git log --oneline -3` | Only the 3 most recent commits |
| `git log --stat` | Files changed per commit, with line counts |
| `git log -p` | Full diff for every commit |
| `git log -p -- <file>` | Full history of one file, with only that file's diff |
| `git log --format="%h %an %s"` | Custom output using placeholders |
| `git log --format="%ad %an: %s" --date=format:"%Y-%m-%d"` | Custom output with the date printed as year-month-day |
| `git log --since="<date time>" --until="<date time>"` | Commits in a window, by committer date |
| `git log --author="<name>"` | Filter by author name or email (case-sensitive; add `-i`) |
| `git log --grep="<text>"` | Filter by commit message (case-sensitive; add `-i`) |
| `git log --grep="A" --grep="B" --all-match` | Message must match both patterns |
| `git log --diff-filter=A` | Only commits that added files (`M`, `D`, `R` for the others) |
| `git log --oneline --diff-filter=A --name-only` | Those commits, with the added filenames |
| `git log -S "<string>"` | Commits that changed the count of an exact string |
| `git log -S "<string>" -- <file>` | The same search, limited to one file |
| `git log -G "<regex>"` | Commits with an added or removed line matching a regex |
| `git log --oneline --graph --all --decorate` | Commit graph across every branch and tag |
| `git log --oneline --all` | Every commit on every branch and tag, without the graph |
| `git --no-pager show <commit>` | A commit's metadata and full diff |
| `git --no-pager show HEAD~N` | The commit N parents back from `HEAD` |
| `git --no-pager show --stat <commit>` | A commit's metadata and per-file summary |
| `git --no-pager show <commit>:<file>` | A file's content as of that commit |
| `git --no-pager shortlog -s -n HEAD` | Commits per author, sorted by count |
| `git --no-pager shortlog -n HEAD` | Each author's commit subjects |
| `git commit-tree -p <parent> -m "message" <tree>` | Write a commit object; prints its hash (Step 12 uses it to build a side branch) |
| `git update-ref refs/heads/<name> <hash>` | Point a branch at a commit (Step 12) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git log` opens `less` and waits | Default pager enabled | Press `q` to exit; or prepend `git --no-pager log` to bypass |
| `git log --author="Alice"` shows no results | Author string doesn't match the name or email in commits (the match is case-sensitive) | Check exact name with `git log --format="%an %ae"`, match it precisely, or add `-i` |
| `git log --grep="keyword"` shows no results | Grep is case-sensitive by default | Add `-i` for case-insensitive: `git log --grep="keyword" -i` |
| `git log -S "string"` shows no results | The string count never changed — it was there from the start or never changed | Verify with `git log -G "string"` which matches line content more broadly |
| `git log --since="2024-01-14"` returns different commits at different times of day | A date with no time of day borrows the current time of day | Give an explicit time: `--since="2024-01-14 00:00"` |
| `git log --since="1 week ago"` shows nothing on the demo repo | The demo history is from January 2024 — nothing is a week old | Use absolute dates with explicit times for this repo |
| `git log --since="1 week ago"` shows unexpected commits | Date is based on committer date, not author date | Use `--format="%cd %s" --date=format:"%Y-%m-%d"` to see committer dates |
| `git show <hash> <file>` (no colon) shows a diff, not file content | Missing colon — this doesn't error, it silently restricts the commit's diff to that path instead | Use `git show <hash>:<file>` with the colon for raw file content |
| `git shortlog` prints nothing, or waits, in a script or pipe | With no revision and stdin not a terminal, it reads the log from stdin | Pass a revision: `git --no-pager shortlog -s -n HEAD` |

---

## Break-Fix Scenario

### Setup

```bash
mkdir -p ~/git-mastery-labs/07-inspecting-history/src/break-fix
cd ~/git-mastery-labs/07-inspecting-history/src/break-fix
git init -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"

echo "v1" > app.js
git add app.js
GIT_AUTHOR_DATE="2024-01-01T09:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-01T09:00:00+0000" \
git commit -m "Add app.js"

echo "v2" > app.js
git add app.js
GIT_AUTHOR_DATE="2024-01-05T10:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-05T10:00:00+0000" \
git commit -m "Update app.js with v2"

echo "config" > config.js
git add config.js
GIT_AUTHOR_DATE="2024-01-10T11:00:00+0000" \
GIT_COMMITTER_DATE="2024-01-10T11:00:00+0000" \
git commit -m "Add settings module"
```

Run each command manually and diagnose from the actual output before
fixing anything. Not every command below produces a loud error — three of
the four succeed or print nothing rather than failing.

```bash
# Command 1 — you meant to see commits from just the first week of January
git log --oneline --since "2024-01-01" --until "2024-01-6 days"

# Command 2 — find the commit that introduced the string "config"
git log --oneline --grep="config"

# Command 3 — see what app.js looked like in the very first commit
git show HEAD~2 app.js

# Command 4 — count total commits in the repo
git log --oneline | count
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Command 1 — a date with no time of day, and a malformed `--until`**

There is no error. The result depends on when you run it. Run in the
early morning, it prints both commits from the first week:
```
b99953d Update app.js with v2
d885fd0 Add app.js
```
Run in the afternoon, it prints only the first:
```
b99953d Update app.js with v2
```
Two things are going on. `--since "2024-01-01"` has no time of day, so it
means January 1 at the *current* time of day; the "Add app.js" commit was
made at 09:00, so it falls outside the window whenever you run the command
after 09:00. And `--until "2024-01-6 days"` is not a valid date, but Git
accepts it silently rather than complaining. (The space between the flag
and its value is not the problem — `--since "2024-01-01"` and
`--since="2024-01-01"` are identical.)

Fix: `git log --oneline --since="2024-01-01 00:00" --until="2024-01-07 00:00"`
— an explicit time and a real date. It prints both commits, every time.

---

**Command 2 — `--grep="config"` prints nothing**

There is no error and no output. `--grep` searches the **commit message**,
and the third commit's message is "Add settings module" — it never says
"config". The string `config` is in the *code* (`config.js` contains it),
which is what the pickaxe searches.

Fix: `git log --oneline -S "config"` — prints `a51c4e9 Add settings module`.

---

**Command 3 — `git show HEAD~2 app.js` (missing colon): no error**

This does **not** error. It prints the full commit (message, author,
date) followed by a diff — because without the colon, `app.js` is a
pathspec restricting the commit's diff (the same as
`git show HEAD~2 -- app.js`), not "show this file's content at this
commit":
```
commit d885fd0ac83cbf504dfa42da629cf9e392ade4ba
Author: demoit <demoit@lab.local>
Date:   Mon Jan 1 09:00:00 2024 +0000

    Add app.js

diff --git a/app.js b/app.js
new file mode 100644
```

Fix: `git show HEAD~2:app.js` — prints `v1`.

---

**Command 4 — `git log --oneline | count` (not a valid command)**

The shell returns "command not found" — the exact wording varies by shell
(`bash: count: command not found`; `sh: 1: count: not found`; zsh:
`zsh: command not found: count`). `count` is not a standard Unix command.
The standard tool for counting lines from a pipe is `wc -l`.

Fix: `git log --oneline | wc -l` — prints `3` (macOS pads the number with
spaces).

</details>

---

## Interview Prep

**Q1. A colleague runs `git log --author="ALICE"` and gets no results even though Alice made commits. What are the two most likely causes?**
The `--author` flag matches against the full "Author: name \<email\>" field with a case-sensitive partial match. Two common causes: first, the case does not match — `ALICE` does not match `Alice Dev` or the lowercase email, so add `-i` for case-insensitive matching (a lowercase `alice` would match an `alice@…` email, which is why the case test needs uppercase). Second, the commit was made with a different name or email than the one in the filter — the same person under a different identity string. Diagnose with `git log --format="%an %ae"` to see the exact author name and email stored in each commit, then match against that precisely.

**Q2. What is the difference between `git log --grep="done"` and `git log -S "done"`?**
`--grep="done"` searches the commit **message** — it finds commits whose subject line or body contains the word "done." `git log -S "done"` is the pickaxe — it searches the **code content** for commits where the number of occurrences of the string "done" in the codebase changed (increased or decreased). A commit that added `function done()` to a file would appear in `-S "done"` but only in `--grep` if its message also contained the word "done." They answer fundamentally different questions: `--grep` is "which commits mentioned X?"; `-S` is "which commits changed the count of X in the code?"

**Q3. You need to find out when a particular function was deleted from the codebase. What command would you use?**
`git log -S "functionName"` finds commits where the number of occurrences of "functionName" changed — this includes both the commit that added it and the commit that removed it. To narrow to only the deletion, combine with `--diff-filter=D`: `git log -S "functionName" --diff-filter=D` — but `--diff-filter=D` filters by file deletion, not line deletion, so this only works if the function's entire file was deleted. For a function deleted from within a file, use `git log -S "functionName"` and read the results — if the function was added in one commit and later a commit shows the count decreased, that's the deletion commit. Verify by reading the commit's diff: `git show <hash>`.

**Q4. What does `git log --graph --all --decorate --oneline` show that plain `git log --oneline` does not?**
Three things: `--graph` adds an ASCII art visualization of the commit topology (straight lines for linear history, branches and merges shown as diverging/converging lines). `--all` includes commits on every branch and tag in the repository, not just the current branch's ancestors — without `--all`, commits on other branches are invisible. `--decorate` adds branch names, tag names, and HEAD labels next to the commit hashes they point to, making the graph readable by showing which branch is which. Together these three flags show the complete state of the repository's history across all branches — the closest thing to a repository-wide map of what has happened.

---

## What's Next

**Next: Demo 08 — Undoing Changes: Every Scenario.**
You can now read history; Demo 08 is about changing it safely. It
revisits `git restore <file>` and `git restore --staged`, then covers
`git reset` in its three modes — `--soft`, `--mixed`, and `--hard` — which
move HEAD with or without touching the index and working directory;
`git revert`, which creates a new commit that undoes an earlier one; and
`git commit --amend`, which rewrites the last commit. It ends with a
decision guide for which undo command fits which situation, and the old
`git checkout -- <file>` compared with the newer `git restore`.

Following that: **Demo 09 — Stashing, Cleaning & The Reflog**, which closes
Section 2.

---

## References

| Topic | Resource |
|---|---|
| git-log documentation | https://git-scm.com/docs/git-log |
| git-show documentation | https://git-scm.com/docs/git-show |
| git-shortlog documentation | https://git-scm.com/docs/git-shortlog |
| Pretty formats reference | https://git-scm.com/docs/pretty-formats |
| Pro Git — Viewing Commit History | https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History |

---

## Appendix — Anki Cards

**07-inspecting-history-anki.csv:**

```
#deck:git-mastery-labs::Section 2 - Core Daily Workflow::07-inspecting-history
#separator:Comma
#columns:Front,Back,Tags
"What is the difference between git log --grep='done' and git log -S 'done'?","--grep searches the commit MESSAGE for the word 'done'. -S (pickaxe) searches the CODE CONTENT for commits where the number of occurrences of 'done' changed (added or removed). They answer different questions: --grep = 'which commits mentioned X in their message?'; -S = 'which commits changed the count of X in the codebase?'","demo07 log grep pickaxe"
"git log -S 'string' shows no results even though you know the string is in the code. What is the most likely cause?","The string exists in the code but its COUNT never changed — it was added once and never removed or added again. -S only matches commits where the number of occurrences increased or decreased. If the string was there from the start and never touched again, -S finds nothing. Use -G 'string' instead, which matches commits where any added or removed LINE contains the pattern.","demo07 log pickaxe S G"
"What does git log --diff-filter=A show?","Only commits that Added at least one new file to the repository. Other values: M = commits that Modified existing files, D = commits that Deleted files, R = commits that Renamed files. Combine with --name-only to also see which files were added/modified/deleted in each matching commit.","demo07 log diff-filter"
"What is the difference between git log -S and git log -G?","-S 'string' finds commits where the NUMBER OF OCCURRENCES of the exact string changed (count increased or decreased). -G 'regex' finds commits where any ADDED OR REMOVED LINE matches the given regex pattern. Use -S for exact strings, -G for patterns. -G is more inclusive: a commit that rewrites a line containing the pattern appears in -G but may not appear in -S if the count of the string stayed the same.","demo07 log pickaxe S G difference"
"You want to see what src/app.js looked like three commits ago without checking it out. What is the exact command?","git show HEAD~3:src/app.js — The colon between the commit ref and the filename is mandatory. Without the colon, Git does NOT error — it silently interprets 'src/app.js' as a pathspec restricting the commit's diff instead, which is easy to mistake for the intended file-content output.","demo07 show file-at-commit"
"What does git log --all add compared to git log without it?","Without --all, git log shows only the current branch's ancestor chain — commits on other branches are completely invisible. --all includes every commit reachable from any branch, tag, or ref in the repository. Essential in a multi-branch repo for seeing the full picture. Combine with --graph and --decorate: git log --oneline --graph --all --decorate.","demo07 log all branches"
"How do you count the number of commits each author made across the entire repository?","git --no-pager shortlog -s -n HEAD — -s = summary mode (count only, no subject lines), -n = sort by count descending, HEAD = start from the current commit. The --no-pager prefix prevents the pager from blocking the output. Filter by date with --since='2024-01-13 00:00'.","demo07 shortlog authors"
"git log --author='Alice' returns no results even though Alice made commits. What are the two most likely causes and how do you diagnose?","1. Case sensitivity: --author is case-sensitive by default. Add -i for case-insensitive matching. 2. Name mismatch: the name in the commits may differ from 'Alice' (e.g. 'Alice Dev' vs 'alice@company.com'). Diagnose with: git log --format='%an %ae' to see the exact author name and email in each commit, then match precisely.","demo07 log author troubleshooting"
"What is the difference between git log --stat and git log -p?","--stat shows a summary per commit: which files changed and how many lines were added/removed. -p shows the full unified diff for every commit — the exact lines added and removed. --stat is for understanding scope at a glance; -p is for reading exactly what changed. Combine with a filename to restrict to one file: git log -p src/app.js.","demo07 log stat p difference"
"What does --all-match do when combined with multiple --grep flags?","By default, multiple --grep flags use OR logic — a commit matches if it satisfies ANY of the grep patterns. Adding --all-match switches to AND logic — a commit only appears if it matches ALL of the grep patterns. Example: git log --grep='Add' --grep='CLI' without --all-match = either word in the message. With --all-match = both words must appear.","demo07 log grep all-match"
"Where does git log get the history it displays?","From the parent pointers stored inside each commit object. git log starts at HEAD and follows each commit's parent pointer backward until it reaches the root commit, which has none. There is no separate history file; the flags change what is shown and which commits appear, not where the data comes from.","demo07 log internals parent-chain"
"Which git log flags are format flags and which are filter flags?","Format flags change how each commit is shown: --oneline, --stat, -p, --format, --graph, --decorate. Filter flags change which commits appear: --since, --until, --author, --grep, --diff-filter, -S, -G, -n, and a path after --. Format flags affect every commit that passes the filters; filter flags remove commits from the output.","demo07 log format-flags filter-flags"
"git shortlog -s -n prints nothing when you run it in a script or through a pipe. Why, and what is the fix?","With no revision given and standard input not a terminal, git shortlog reads the log from standard input instead of the repository, so it prints nothing (or waits). Pass a revision: git --no-pager shortlog -s -n HEAD works in a terminal and everywhere else.","demo07 shortlog stdin scripts"
"You want git log output in a script without the pager getting in the way. What do you use?","git --no-pager log ... disables the pager for one command; git config core.pager '' disables it globally. The pager (usually less) suits interactive use but blocks scripts and pipes.","demo07 log pager no-pager"
"git log --since='2024-01-14' returns different commits when you run it in the morning and in the afternoon. Why, and what is the fix?","A date with no time of day borrows the current time of day. Commits made earlier on Jan 14 than the moment you run the command fall outside --since, and with --until, commits made later than that moment fall outside it. Give an explicit time, such as --since='2024-01-14 00:00', for a window that is the same on every run.","demo07 log dates since time-of-day"
"You run git log --oneline | count and get 'command not found'. What is the fix?","count is not a standard Unix command. Use wc -l to count lines from a pipe: git log --oneline | wc -l. (On macOS wc pads the number with spaces.)","demo07 log break-fix wc"
"In the demo history, which commit is HEAD~2, and what does the number count?","HEAD~2 is 4abadee (Add unit tests for TaskManager). The number counts parent links back from HEAD: HEAD is a11cbf9, HEAD~1 is ae7226a (the Fix commit), HEAD~2 is 4abadee, and HEAD~6 is the root commit 4979856. It counts steps along the parent chain, not days and not one author's commits.","demo07 log head-tilde parent-chain"
"git log --until '2024-01-6 days' prints no error. What does Git do with that date, and what do you write instead?","Git does not reject it: its date parser ignores ' days' and reads the value as January 6 at the current time of day, so the window quietly changes with the hour you run it. Write a real date with an explicit time, such as --until='2024-01-07 00:00'.","demo07 log dates until break-fix"
"git log --grep='config' prints nothing, although config.js was added three commits ago. Why, and what finds it?","--grep searches the commit message, and the message ('Add settings module') never says config. The word is in the code, so use the pickaxe: git log --oneline -S 'config' finds the commit that added it.","demo07 log grep pickaxe break-fix"
"In a merge commit, what is the difference between HEAD~1 and HEAD^2?","HEAD~1 steps back along first parents, so it is the first parent (the branch you were on). HEAD^2 picks the second parent (the branch that was merged in). With one parent, ~1 and ^1 are the same; ^2 exists only for merges, and a stash commit has up to three parents.","demo07 revision parents"
```

---

## Appendix — Quiz

**07-inspecting-history-quiz.md:**

````markdown
# Quiz — Demo 07: Inspecting History — The Full Toolkit

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 08.

---

**Q1.** `git log --since="1 week ago"` filters commits based on which
date field?

- A) The author date
- B) The committer date
- C) Whichever date is earlier
- D) The file's last-modified timestamp on disk

<details>
<summary>Answer</summary>

**B** — `--since`/`--until` filter by committer date, not author date.
This matters most for rebased or cherry-picked commits, where the two
dates can differ significantly — the original work might be weeks old
(author date) even though the commit was just replayed today (committer
date).

</details>

---

**Q2.** In `git log --format`, what's the difference between `%h` and `%H`?

- A) `%h` is the author hash; `%H` is the committer hash
- B) They're identical — case doesn't matter in format strings
- C) `%h` shows the hash in hex; `%H` shows it in binary
- D) `%h` is the abbreviated commit hash; `%H` is the full 40-character hash

<details>
<summary>Answer</summary>

**D** — Lowercase `%h` gives the short, abbreviated hash (the same one
`--oneline` uses). Uppercase `%H` gives the complete 40-character SHA-1.
Case matters throughout `git log`'s format placeholders — `%an`/`%ae` vs.
`%cn`/`%ce` similarly distinguish author from committer fields.

</details>

---

**Q3.** `git log --grep="Bugfix"` finds nothing, even though a commit
message contains "bugfix" (lowercase). What's happening?

- A) `--grep` is case-sensitive by default — add `-i` for case-insensitive matching
- B) `--grep` only searches the first line of the commit message
- C) `--grep` requires the exact phrase, not a substring
- D) Commit messages are stored in a case-normalized format

<details>
<summary>Answer</summary>

**A** — `--grep` performs a case-sensitive substring match by default:
`--grep="ADD"` finds nothing against commits saying "Add"
unless `-i` is added. This is a common source of "no results" confusion.

</details>

---

**Q4.** What does `git show --stat <hash>` output, compared to plain
`git show <hash>`?

- A) Identical output — `--stat` has no effect on `git show`
- B) Only the commit message, no file information at all
- C) Commit metadata and a summary of files changed/lines added/removed, without the full diff
- D) The full diff plus a duplicate stat block

<details>
<summary>Answer</summary>

**C** — `--stat` gives you the commit's metadata (author, date, message)
plus a per-file summary of changes, without the actual line-by-line diff
content. Useful for a quick "what did this commit touch, and how much"
check without reading the full diff.

</details>

---

**Q5.** What does `git log -S "done" -- src/tasks.js` search, compared to
`git log -S "done"` alone?

- A) The pickaxe search is restricted to commits that changed the string's count specifically within `src/tasks.js`, ignoring changes to that string elsewhere
- B) Identical results — the file path is ignored
- C) It searches for the string "done" only in filenames, not file content
- D) It requires the file to currently contain the word "done"

<details>
<summary>Answer</summary>

**A** — Appending `-- <path>` after a pickaxe search scopes the result to
commits where the count of the string changed within that specific file.
If "done" appeared or disappeared in some other file, that commit won't
show up when the search is scoped this way.

</details>

---

**Q6.** Where does `git log` actually get the history it displays from?

- A) A dedicated `.git/history` file, updated on every commit
- B) The reflog at `.git/logs/HEAD`
- C) A cached index rebuilt on each `git log` call
- D) The parent pointers stored inside each commit object, traversed from HEAD backward

<details>
<summary>Answer</summary>

**D** — There is no history file. Every commit object stores a pointer
to its parent(s); `git log` starts at HEAD and follows those pointers
backward, one commit at a time, until it reaches a root commit with no
parent. The flags you pass affect what's displayed and which commits are
included — not where the underlying data comes from.

</details>

---

**Q7.** What does `git log --oneline --diff-filter=A --name-only` show?

- A) Only the filenames of files that were deleted
- B) A count of how many files were added in total
- C) Commits that added at least one new file, each followed by the names of the newly added files
- D) Every file ever added, regardless of which commit added it, with no commit grouping

<details>
<summary>Answer</summary>

**C** — `--diff-filter=A` restricts to commits that added at least one new
file; `--name-only` then lists the filenames involved in each matching
commit, grouped under that commit's line. Useful for auditing exactly
which files entered the repo and in which commit.

</details>

---

**Q8.** What does `git log -p -3 src/tasks.js` output?

- A) The 3 most recently modified files in the repository
- B) The 3 most recent commits that changed `src/tasks.js`, each showing only its `src/tasks.js` diff
- C) The last 3 commits in the repository, each with the full diff of every file they touched
- D) An error — `-p` and a filename cannot be combined

<details>
<summary>Answer</summary>

**B** — `git log -p` shows the full diff per commit. Adding a path
restricts both which commits appear (only those that changed the file)
and the diff shown (only that file's part). `-3` counts commits after
that filter, so it is the 3 most recent commits that specifically
changed `src/tasks.js`.

</details>

---

**Q9.** Which of these flags is a *format* flag — it changes how each
commit is shown — rather than a *filter* flag that changes which commits
appear?

- A) `--author`
- B) `--since`
- C) `--grep`
- D) `--stat`

<details>
<summary>Answer</summary>

**D** — `--stat` (like `--oneline`, `-p`, and `--format`) changes what is
displayed for every commit that passes the filters. `--author`, `--since`,
and `--grep` are filters: they remove commits from the output entirely.

</details>

---

**Q10.** A commit rewrote a line containing `task.done`, but the total
number of occurrences of `done` in the file did not change. Which search
finds that commit?

- A) `git log -G "task\.done"` — it matches commits where an added or removed line matches
- B) `git log -S "done"` — it matches any commit that touches a line containing the string
- C) `git log --grep="done"` — it searches the changed code
- D) None — a rewritten line cannot be found by a log search

<details>
<summary>Answer</summary>

**A** — `-G` matches commits where any added or removed line matches the
regex, so a rewritten line is found. `-S` counts occurrences of the
string and skips commits where the count is unchanged; `--grep` searches
commit messages, not code. In the demo, the Fix commit rewrote
`if (t) t.done` as `if (task) task.done`: `-G "t\.done|task\.done"` lists
it, `-S "done"` does not.

</details>

---

**Q11.** You run `git log --oneline` in a repository with three branches
and see only some of the commits. Which flag shows commits from every
branch and tag?

- A) `--graph`
- B) `--decorate`
- C) `--all`
- D) `--stat`

<details>
<summary>Answer</summary>

**C** — Without `--all`, `git log` shows only the current branch's
ancestry. `--all` includes every branch and tag. `--graph` and
`--decorate` change how commits are drawn and labeled, not which ones
appear.

</details>

---

**Q12.** You run `git show 4979856 src/tasks.js` — a space, no colon.
What happens?

- A) It prints the file's raw content as of that commit
- B) It succeeds but prints the whole commit with its diff limited to `src/tasks.js` — not the file's content; `git show 4979856:src/tasks.js` prints the content
- C) It fails with a fatal error about the missing colon
- D) It checks out that version of the file

<details>
<summary>Answer</summary>

**B** — Without the colon, `src/tasks.js` is treated as a pathspec that
limits the commit's diff, so Git prints the commit metadata and a diff
(equivalent to `git show 4979856 -- src/tasks.js`). It does not error,
which is why it is easy to mistake for the file's content. The colon form
prints the content.

</details>

---

**Q13.** `git log --since="2024-01-14"` returns a different set of commits
when you run it in the morning than when you run it in the afternoon.
Why?

- A) Git caches the result of the first run
- B) `--since` compares the author date in the morning and the committer date later
- C) Relative dates such as "ago" are required for `--since` to be stable
- D) A date with no time of day borrows the current time of day, so commits made earlier on that date may fall outside the window — use an explicit time such as "2024-01-14 00:00"

<details>
<summary>Answer</summary>

**D** — With no time given, the date takes the current time of day, so
commits made earlier on Jan 14 than "now" fall outside `--since` (and
commits made later than "now" fall outside `--until`). An explicit time
gives the same window every run. Relative dates are not required; they
behave the same with or without "ago".

</details>

---

**Q14.** In the demo history the newest commit is `a11cbf9 Bump version to
0.2.0`. Which commit does `HEAD~2` name?

- A) `4abadee Add unit tests for TaskManager`
- B) `ae7226a Fix variable name collision in done()`
- C) `874d32e Add CLI entry point with add/list commands`
- D) `4979856 Initial project structure`

<details>
<summary>Answer</summary>

**A** — `HEAD~N` steps back N parents from `HEAD`: `HEAD` is `a11cbf9`,
`HEAD~1` is `ae7226a` (the Fix commit), and `HEAD~2` is `4abadee`. The
number counts parent links, not days, so it does not matter that Bob and
Alice alternate. `HEAD~6` is the root commit, `4979856`.

</details>

---

**Q15.** `HEAD` is a merge commit whose first parent is `Add c on main` and
whose second parent is `Add s on side`. Which spelling names `Add s on side`?

- A) `HEAD~1`
- B) `HEAD^1`
- C) `HEAD^2`
- D) `HEAD@{1}`

<details>
<summary>Answer</summary>

**C** — `^N` picks the Nth parent: `HEAD^2` is the second parent. `HEAD~1`
and `HEAD^1` both name the first parent, `Add c on main`. `HEAD@{1}` walks the
reflog, so it names where `HEAD` pointed one move ago, which is a
different question.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (15/15) | Import the Anki cards and move to Demo 08 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
````