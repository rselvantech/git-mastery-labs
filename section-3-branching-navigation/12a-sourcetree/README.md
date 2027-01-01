# Demo 12a — SourceTree: A Professional GUI Layer Over Everything You've Built

> **Written against:** SourceTree for Windows 3.4.x and macOS 4.2.x.
> SourceTree ships **separate version-number lines for Windows and Mac**
> (a real, easy-to-miss quirk — don't be confused if a colleague's
> "About" screen shows a completely different number than yours). On
> 2026-12-30 the newest Windows build listed by a third-party changelog
> (Techspot) was **3.4.33** (31 October 2026), a security release:
> install it or newer. Atlassian's own notes page for 3.4.33 was not
> read, so check it for anything newer. Its
> release notes list fixes only, with no menu or layout change, so the
> menu paths below are expected to hold; they come from Atlassian's
> documentation and were not re-driven in the app. macOS builds are
> numbered separately and were not checked. UI layouts shift between
> releases — if something has moved, the *concept* underneath it hasn't.
>
> **Version currency note:** GUI tool versions age out within weeks.
> Before following the exact menu paths below, check
> `sourcetreeapp.com`'s release notes for your platform. The
> *mechanics* described here (branches, stashes, staging granularity)
> are stable; the number on your "About" screen will differ from any
> number written in a demo.
>
> **This demo uses text-first instructions with screenshot placeholders**
> rather than embedded images. Menu paths, button labels, and panel names
> age far better than screenshots do — you'll add your own current
> screenshots at each placeholder, which also means this demo stays
> accurate to whatever version you're actually running, not a frozen
> screenshot from today.

## Overview

Everything in this demo is a visual front-end for mechanisms you already
built from the ground up in Demos 05–11 — ref files, the index, stash
entries, reachability. Nothing here is a new Git concept. The point is
recognition: seeing the exact same ideas rendered as a UI, and knowing
precisely which CLI command each button is calling under the hood.

**Why SourceTree, specifically:** it's free, and worth being precise
about licensing here: SourceTree is **free but not open source** (an
Atlassian product, proprietary license). What makes it worth learning is
its real footprint — it has one of the largest actual enterprise user
bases of any dedicated Git GUI client, mostly because it ships as part
of the Atlassian ecosystem (Jira, Confluence, Bitbucket) that a huge
number of established engineering organizations already standardize on.
It also works perfectly well against GitHub and GitLab repositories, not
just Bitbucket, so nothing about this series' GitHub-centric conventions
breaks.

**The wider landscape, briefly:** SourceTree isn't the only Git GUI
client worth knowing exists. **GitKraken** is consistently rated the
most polished/full-featured option in independent reviews (proprietary,
freemium — free for open source/non-commercial use). **Tower** and
**Fork** are favored by some professionals for large-repo performance
and one-time-payment pricing instead of subscriptions. None of these are
job-market requirements by name — employers ask for "Git experience,"
not a specific GUI client — so this demo focuses on SourceTree in depth
rather than shallow-covering all of them.

**What this demo covers:**

- Orienting the SourceTree window against what you already know: the
  Branches panel, the History view, the Changes/staging area
- Branching and switching — mapped directly to `git branch`/`git switch` (Demo 10)
- Stashing — SourceTree supports a full, named, multi-entry stash list
  (closer to `git stash list` than you might expect), and, in recent
  Windows builds, stashing only selected files
- Staging by file, hunk, **or individual line** — a click where
  `git add -p` needs a hand-edited hunk (Demo 06)
- Interactive rebase via a point-and-click interface (a preview — full
  `git rebase -i` coverage is in Demo 15)
- Where SourceTree is a visual convenience, and where it's genuinely
  more limited than the CLI — an honest comparison, not a sales pitch

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demos 06–11 complete | Everything here maps onto file lifecycle, undo commands, stash, branches, and reachability | You can explain what `git stash` and `git branch` do without looking anything up |
| SourceTree installed | Free download, Windows (3.4.33 or newer) or macOS only — **no official Linux support** (unofficial community builds exist but aren't Atlassian-maintained) | Launch the app, confirm it opens to a repository list |
| An Atlassian account | Required to activate SourceTree, even for local-only repos with no Bitbucket involvement | You can sign in when prompted |
| Internet connection, for cloning | Part 3 clones the real, public `sindresorhus/ky` repository | You can reach github.com |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Branches sidebar | Visual list of every local/remote branch — same information as `git branch -v` (Demo 10), always visible instead of queried on demand |
| Checking out a branch | Double-click in the sidebar = `git switch <branch>` (Demo 10/11) |
| Stashes panel | A dedicated sidebar section listing every stash by name — much closer to `git stash list` (Demo 09) than a single-slot model |
| Selective stash | Windows release notes since 3.4.24 list support for stashing only selected or staged files — the GUI side of `git stash push -- <path>` (Demo 09); the menu path was not driven here |
| Staging by file/hunk/line | The Changes view lets you click individual **lines**, not just hunks — the CLI reaches the same result only by hand-editing the hunk with `e` (Demo 06) |
| History view | Visual commit graph — the same information `git log --graph --all` (Demo 07, Demo 10) renders as text |
| Interactive rebase panel | Point-and-click squash/edit/delete/reword/reorder — a preview of `git rebase -i`, covered in full in Demo 15 |

---

## Directory Structure

```
12a-sourcetree/
└── README.md    # this file — Anki deck and quiz are embedded below as appendices
```

```
# .gitignore entry for this demo
src/ky-practice/    # wherever you clone sindresorhus/ky locally for Part 3
```

> This demo has no scaffolded `src/` walkthrough repo of its own — Part
> 3 clones the real, public `sindresorhus/ky` repository directly for
> practice. Delete your local clone afterward if you don't want to keep it.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 11.*

1. What is the practical difference between `git checkout <hash>` and
   `git switch --detach <hash>`?
2. You commit while in detached HEAD, then switch to a branch without
   saving the work first. Does Git block the switch?
3. Does `git config advice.detachedHead false` suppress the warning
   printed when *leaving* detached HEAD with unsaved commits?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Both reach the identical detached-HEAD state. `checkout` infers
the intent from the argument and prints the long `You are in 'detached
HEAD' state` advisory every time it detaches; `switch --detach` states
the intent in the flag and prints only `HEAD is now at <hash>
<subject>`.

**2.** No — it's a warning, not a refusal. Git prints the exact commit
hash being left behind and the exact recovery command, then completes
the switch anyway.

**3.** No. The leaving warning — `you are leaving 1 commit behind` and
the abandoned commit's hash — still prints. The setting only removes
the advisory shown when *entering* detached HEAD and the "If you want
to keep it…" hint lines — verified live in Demo 11.

</details>

---

## Part 1 — Orienting the Window

```
┌─────────────────────────────────────────────────────────────────────────┐
│  SOURCETREE'S MAIN WINDOW, MAPPED TO WHAT YOU ALREADY KNOW              │
│                                                                         │
│  Left sidebar — BRANCHES section    →  git branch -v (Demo 10)          │
│  Left sidebar — STASHES section     →  git stash list (Demo 09)         │
│  Left sidebar — REMOTES section     →  git remote -v (Demo 17)          │
│  Top toolbar — Commit graph rows    →  git log --graph --all            │
│                                          (Demo 07, Demo 10)             │
│  "Working Copy" changes view        →  git status + git diff combined   │
│                                          (Demo 06)                      │
│  Double-clicking a branch name      →  git switch <branch> (Demo 10/11) │
└─────────────────────────────────────────────────────────────────────────┘
```

`[SCREENSHOT PLACEHOLDER 1: SourceTree main window, full view. Caption
should show: left sidebar with BRANCHES/STASHES/REMOTES sections
expanded, top toolbar with commit graph, and the file changes list
below it. Annotate which panel corresponds to which Demo 06–11 concept.]`

> **The commit graph is not a new concept.** Every row, every branching
> line, is exactly the reachability picture from Demo 10's `git log
> --all --graph` — just continuously rendered instead of queried once.

---

## Part 2 — Feature Walkthroughs

### Branching and switching

```
NAME
  Branches panel — create, switch, delete branches visually

WHY
  This is a live, always-visible version of git branch -v — no need to
  re-run a command to see current state; the sidebar updates automatically.

MENU PATH (verified against SourceTree docs)
  Create:  Repository menu → New Branch... (or the "Branch" toolbar button)
  Switch:  double-click any branch name in the BRANCHES sidebar section
  Delete:  right-click a branch → Delete...

MAPS TO
  Create + switch in one action = git switch -c <name> (Demo 10)
  Switch only                   = git switch <name> (Demo 10)
  Delete                        = git branch -d/-D (Demo 09) — SourceTree
                                    surfaces the same "not fully merged"
                                    warning as a dialog rather than
                                    terminal text
```

`[SCREENSHOT PLACEHOLDER 2: The New Branch dialog, showing the branch
name field and a dropdown for "based on" — annotate that the "based on"
field is choosing the starting commit, exactly like git switch -c
<name> <starting-point> from Demo 10.]`

---

### Stashing — closer to the CLI than you might expect

```
NAME
  Stash — shelve uncommitted changes, listed by name in a sidebar section

WHY
  Same use case as Demo 09: you need to switch context without
  committing half-finished work.

MENU PATH (verified against Atlassian's own support documentation)
  Stash:   toolbar "Stash" button → enter a description → OK
  List:    STASHES section in the left sidebar — every stash, by name,
           sorted by recency
  Apply:   right-click a stash entry → Apply Stash (leaves the entry —
           equivalent to git stash apply, Demo 09)
  Pop:     right-click a stash entry → Pop Stash (applies AND removes —
           equivalent to git stash pop, Demo 09)

WHAT'S GENUINELY DIFFERENT FROM GITHUB DESKTOP
  GitHub Desktop's stash is effectively single-slot per branch. SourceTree
  maintains a real named list, much closer to git stash list (Demo 09) —
  multiple stashes, independently named, independently applied.

WORTH KNOWING
  A stash takes staged AND unstaged tracked changes together (git
  stash push, Demo 09), and a plain pop brings edits to tracked files back
  unstaged (a brand-new file would stay staged; Demo 09).
  Part 3, Step 7 shows why the order of commit and stash matters.

STASHING ONLY SELECTED FILES — CHECK YOUR BUILD
  SourceTree for Windows 3.4.24 (19 July 2025) lists "Added support
  for stashing only selected or staged files" in its release notes, so
  the GUI can do what git stash push -- <path> (Demo 09) does on the
  CLI. Where in the Stash dialog or the file list it lives was not
  driven here: look in your own copy. On an older Windows build, or on
  macOS (its release notes were not checked), the CLI form is the
  dependable route.
```

`[SCREENSHOT PLACEHOLDER 3: The Stash dialog with a description field
and a "Keep staged changes" checkbox — annotate that "Keep staged
changes" maps to git stash push --keep-index, a flag not covered in
Demo 09's core content but worth knowing exists.]`

`[SCREENSHOT PLACEHOLDER 4: The STASHES sidebar section with 2-3 named
stash entries visible — annotate this next to a git stash list output
from Demo 09 for a direct side-by-side.]`

---

### Staging by file, hunk, or line — finer than `git add -p`

```
NAME
  Changes view — stage/discard at file, hunk, or individual LINE granularity

WHY
  Demo 06's git add -p works hunk by hunk, and offers s (split) only
  when unchanged lines separate the edits; otherwise you hand-edit the
  hunk with e. SourceTree lets you click individual lines instead.

MENU PATH
  Open a modified file in the Changes view's diff pane. Click the
  checkbox/margin next to individual lines (not just the hunk header)
  to stage exactly those lines. Right-click a hunk or line for a
  "Discard" option scoped to just that selection.

MAPS TO
  File-level staging  = git add <file> (Demo 06)
  Hunk-level staging  = git add -p (Demo 06) — SourceTree's hunk
                         checkboxes are a visual equivalent
  Line-level staging  = git add -p, then e (edit the hunk by hand),
                         the route Demo 06 shows when s is not offered.
                         The GUI turns that fiddly step into a click
```

`[SCREENSHOT PLACEHOLDER 5: A diff pane showing a modified file with
individual line checkboxes visible in the margin — annotate 2-3 lines
as "staged" (checked) and 2-3 as "not staged" (unchecked) within the
same hunk, to make the line-vs-hunk distinction visually obvious.]`

---

### Interactive rebase — a preview

```
NAME
  Interactive rebase panel — squash, edit, delete, reword, reorder commits

WHY
  Full coverage of git rebase and git rebase -i is in Demo 15
  (rewriting history is its own topic with its own real risks). This is
  a preview specifically because SourceTree's visual rebase panel is
  worth knowing exists once you reach that material.

MENU PATH (verified against Atlassian's own blog and support docs)
  Right-click a commit → "Rebase children of <hash> interactively"
  — or — Repository menu → Interactive Rebase...

WHAT IT DOES, AT A HIGH LEVEL
  Same underlying mechanism as git rebase -i: Git generates a
  git-rebase-todo file listing the commits to replay; SourceTree edits
  that file through a point-and-click UI (drag to reorder, checkboxes
  for squash/drop) instead of an editor. Like any rebase, this rewrites
  commit hashes — the same "don't do this on shared history without
  coordinating" caution from Demo 08's amend/reset content applies here
  too, at a larger scale.
```

`[SCREENSHOT PLACEHOLDER 6: The interactive rebase panel showing a list
of 3-4 commits with per-commit action dropdowns (pick/squash/edit/
reword/drop) — annotate this next to a git-rebase-todo file's raw text
for a direct visual-vs-text comparison, once rebase is formally covered.]`

---

### Detached HEAD and the reflog — what SourceTree shows

```
NAME
  Checking out a commit or tag, and finding the reflog

WHY
  Demos 10–11: looking at an old state moves only HEAD, and the reflog
  is the safety net when a commit is left behind.

MENU PATH (read, not driven — SourceTree was not run for this review)
  Check out:  right-click a commit in the History view, or a tag in the
              TAGS sidebar section, and choose its Checkout action
              (exact wording not confirmed)
  Shown as:   the checked-out commit is marked in bold in the History
              view; there is no branch name to double-click
              (Atlassian issue SRCTREEWIN-14748 describes the bold mark)
  Reflog:     no built-in reflog view found. A request for a "show
              dangling commits" option (SRCTREEWIN-1873) has sat at
              "Gathering Interest" since 2014; the workaround users
              report is running `git reflog` in a terminal

MAPS TO
  Check out a commit or tag = git switch --detach <commit|tag> (Demo 11)
  Recovering a lost commit  = git reflog + git branch <name> <hash>
                              (Demos 09 and 11), done in a terminal
```

> **Label:** these menu details come from Atlassian's issue tracker, not
> from running SourceTree. Confirm them in your own copy.

---

## Part 3 — Walkthrough: A Real Multi-File Change in `sindresorhus/ky`

> **On verification for this Part specifically:** the repository facts
> below were checked by cloning `sindresorhus/ky` on 2026-10-28 (tag
> `v2.2.0`), and the Git behavior in the Observation blocks was replayed
> on Git 2.56.1 with the CLI equivalent of each step. The GUI clicks
> themselves were not driven — there is no GUI in the verification
> environment — so menu paths come from Atlassian's documentation, as in
> Part 2. The new function is a short `instanceof` check modeled on the
> file's own guards; it was not compiled (no package-registry access in
> the verification environment), so run the project's own type-check if
> you want that confirmed.

**The practice scenario:** `ky` exports one type guard per error class
— `isKyError`, `isHTTPError`, `isNetworkError`, `isTimeoutError`,
`isForceRetryError`, `isResponseSizeError` — in
`source/utils/type-guards.ts`, re-exported from `source/index.ts`.
Verified at tag `v2.2.0`: `ky` also exports a `SchemaValidationError`
class but **no** `isSchemaValidationError` guard (the class's own docs
use `instanceof` instead). Adding that guard is a small, realistic
change that touches exactly two real files — enough for genuine
branch/stage/stash texture without being a large edit.

> **Practice from the tag, not from `main`.** `ky` keeps changing: a
> guard that is missing today may exist next month. Every step below
> starts from tag `v2.2.0`, so the scenario works the same however far
> `main` has moved.

> **This is local practice only.** Nothing here is intended to be pushed
> to the real `sindresorhus/ky` repository — you're using its real,
> professional code as a realistic sandbox, not preparing a contribution.

### Step 1 — Clone the real repository

```
MENU PATH: File menu → Clone / New... → paste:
           https://github.com/sindresorhus/ky.git
           → choose a local destination folder
```

`[SCREENSHOT PLACEHOLDER 7: The clone dialog with
"https://github.com/sindresorhus/ky.git" in the URL field and a local
destination path filled in.]`

> **If SourceTree asks whether to trust the repository:** 3.4.33's
> release notes mention a fix to the repository trust prompt. For a
> repository you cloned yourself, as here, choose to trust it. Not seen
> by the author.

### Step 2 — Orient yourself against the History view

Open the History tab. You're looking at `ky`'s real commit history —
a genuinely active, professionally maintained project.

```
COMPARE: this is the same information as `git log --oneline --graph`
(Demo 07). Click any commit to see its full diff in the bottom pane —
equivalent to `git show <hash>`.
```

`[SCREENSHOT PLACEHOLDER 8: History view showing ky's real commit
history, with a commit selected and its diff visible below.]`

### Step 3 — Create a branch for the practice change, from the tag

```
Repository menu → New Branch... → name it
"practice/is-schema-validation-error" → set the starting point to the
tag v2.2.0 (if your version's dialog has no tag picker, run
`git switch -c practice/is-schema-validation-error v2.2.0` once in a
terminal)
```

```
COMPARE: equivalent to
`git switch -c practice/is-schema-validation-error v2.2.0` — the
`<starting-point>` form from Demo 10.
```

### Step 4 — Open `source/utils/type-guards.ts` and add the new guard

Every existing guard is an `export function` with a doc comment. Add an
import next to the others, and the new guard after the last one:

```typescript
import {SchemaValidationError} from '../errors/SchemaValidationError.js';
```

```typescript
export function isSchemaValidationError(
	error: unknown,
): error is SchemaValidationError {
	return error instanceof SchemaValidationError;
}
```

> **Why plain `instanceof`?** The file's `isErrorType` helper also
> matches errors from another realm through the `isKyError` brand, but
> `SchemaValidationError` deliberately does not extend `KyError` (its
> own docs say `isKyError()` does not match it), so that branch could
> never apply. Confirm against the real file when you get there: read
> the neighboring guards rather than trusting this description.

### Step 5 — Export it from `source/index.ts`, stage only that line

Add `isSchemaValidationError` to the existing export block, and add a
one-line note directly beneath it — something you are NOT ready to
commit:

```typescript
export {
	isKyError,
	isHTTPError,
	isNetworkError,
	isTimeoutError,
	isResponseSizeError,
	isForceRetryError,
	isSchemaValidationError,
	// TODO: should this guard also match errors from another realm?
} from './utils/type-guards.js';
```

Stage all of `type-guards.ts`. Then open `source/index.ts` in the
Changes view and stage **only** the `isSchemaValidationError` line,
leaving the TODO comment unstaged.

```
COMPARE: this is the line-level staging from Part 2. The two edits are
adjacent, so `git add -p` (Demo 06) cannot split them with `s` — on the
CLI you would hand-edit the hunk with `e`.
```

> **Observation (CLI replay, Git 2.56.1):** both edits sit in one hunk,
> with no unchanged line between them. `git add -p source/index.ts`
> offers `[y,n,q,a,d,e,p,P,?]` — no `s`, as in Demo 06 — so on the CLI
> the route is `e` (hand-edit the hunk). Git 2.43.0 showed fewer keys.
> With `type-guards.ts` staged
> as a whole and only the export line staged in `index.ts`,
> `git status -s` reads `"M " source/utils/type-guards.ts` and
> `"MM" source/index.ts`.

`[SCREENSHOT PLACEHOLDER 9: The Changes view diff for source/index.ts,
showing the isSchemaValidationError line checked/staged and the TODO
comment line unchecked/unstaged, both within view.]`

### Step 6 — Commit the staged change

```
COMPARE: equivalent to
`git commit -m "Add isSchemaValidationError type guard"` (Demo 06).
```

**Expected:** the commit contains `type-guards.ts` and the export line.
The TODO comment is not in it: it stays in the working directory as an
unstaged change.

### Step 7 — Shelve the leftover note with a named stash

```
COMPARE: equivalent to `git stash push -m "exploratory note, not ready"`
(Demo 09).
```

> **Why stash at all, and why after the commit?** Staging by line
> already kept the note out of the commit. The stash does a different
> job: it clears the working directory so you can switch branches or
> pull without losing the note. Order matters, because a stash takes
> staged changes too.

> **Observation (CLI replay, Git 2.56.1):** after the commit, the stash
> holds only the TODO line (`git show stash@{0} --stat` lists
> `source/index.ts | 1 +`) and the working tree is clean. Had you
> stashed *before* committing, `git stash push` would have taken the
> staged changes too: `git status -s` prints nothing, `git commit`
> reports `nothing to commit, working tree clean`, and a later
> `git stash pop` brings both edits back **unstaged**.

`[SCREENSHOT PLACEHOLDER 10: The Stash dialog with a descriptive
message entered.]`

### Step 8 — Bring the stashed note back

Right-click the stash entry in the STASHES sidebar section, choose Pop
Stash.

```
COMPARE: equivalent to `git stash pop` (Demo 09).
```

**Expected:** the TODO line is back in `source/index.ts` as an
unstaged change, and the STASHES section is empty again.

### Step 9 — Review the result in the History view

Confirm the new commit appears on your practice branch, not on `main` —
and that `main` itself is completely untouched by any of this.

```
COMPARE: the same reachability picture from Demo 10 —
`git log --oneline main..practice/is-schema-validation-error` lists
exactly the new commit (verified on Git 2.56.1). It is reachable from
this branch and not from main until (and unless) it is merged. Since
this is local practice, it never needs to be.
```

`[SCREENSHOT PLACEHOLDER 11: History view showing the new commit on the
practice branch, with main visibly not including it.]`

### Step 10 (optional) — Visit a detached HEAD and come back

Check out the tag `v2.2.0` from the History view, look around, make no
commit, and return to `practice/is-schema-validation-error`. Use the checkout
action described in the section "Detached HEAD and the reflog"; if SourceTree
cannot do it, run `git switch --detach v2.2.0` and `git switch
practice/is-schema-validation-error` in a terminal.

**Expected:** while detached, the tool shows a commit or tag position
instead of a branch name; after returning, your practice commit and the
stash-free working tree are exactly as you left them.

**Verified live** — *starting state:* a clone of `ky` with the practice
branch `practice/is-schema-validation-error` checked out and a clean
working tree; CLI equivalent on Git 2.56.1, tag `v2.2.0`:

```bash
git switch --detach v2.2.0
# HEAD is now at 3541888 2.2.0
git status
# HEAD detached at v2.2.0
# nothing to commit, working tree clean
git switch practice/is-schema-validation-error
# Previous HEAD position was 3541888 2.2.0
# Switched to branch 'practice/is-schema-validation-error'
git reflog -2
# HEAD@{0}: checkout: moving from 3541888... to practice/is-sch...
# HEAD@{1}: checkout: moving from practice/is-sch... to v2.2.0
```

> **Observation:** looking at a tag moved only `HEAD`; the practice
> branch kept its commit the whole time. The reflog recorded both moves,
> which is why a commit made while detached can still be found after you
> leave (Demo 11).

---

## What You Learned

- ✅ Mapped every panel in SourceTree's main window (Branches, Stashes,
  History, Changes) to the exact CLI command from Demos 06–11 it
  visually represents
- ✅ Created, switched, and deleted branches through the GUI and
  confirmed each action's CLI equivalent from Demo 10
- ✅ Used SourceTree's named, multi-entry stash list and identified how
  it differs from GitHub Desktop's single-slot model
- ✅ Staged changes at the individual-line level — finer than `git add
  -p`'s hunks, where the CLI needs a hand-edited hunk (`e`, Demo 06)
- ✅ Learned that a GUI tool's gaps change between releases — selective
  stashing arrived in SourceTree for Windows 3.4.24 — and that the
  release notes, not memory, settle what your build can do
- ✅ Completed a full real-world sequence — clone, branch from a tag,
  edit, stage by line, commit, stash, pop, verify — against the live
  `sindresorhus/ky` repository, and saw why commit comes before stash

---

## Key Takeaways

1. **Nothing in this demo is a new Git concept — it's the same mechanisms from Demos 05–11, rendered visually.** The Branches sidebar is `git branch -v`; the History view is `git log --graph`; the Stashes panel is `git stash list`. Recognizing this mapping is the actual skill this demo builds, not memorizing menu paths.

2. **SourceTree's stash is a real, named, multi-entry list — closer to the CLI's model than some competing GUI clients.** This is worth confirming explicitly rather than assuming all Git GUIs handle stashing the same way; GitHub Desktop, for comparison, is effectively single-slot.

3. **SourceTree's Changes view can stage individual lines, not just hunks — finer-grained than `git add -p`'s hunk and split choices from Demo 06.** The CLI can reach the same result with `git add -p` and `e` (Demo 06), so this is a convenience, not a new capability: the GUI turns a fiddly hand-edit into a click.

4. **A GUI tool's limits move with its releases, so check the release notes before calling something impossible.** SourceTree for Windows has listed support for stashing only selected or staged files since 3.4.24, the GUI side of `git stash push -- <path>`; published sources still show no built-in reflog view, which is where the terminal's `git reflog` comes in. Knowing what your own build can and cannot do — not just what it advertises — is part of using it professionally.

5. **SourceTree uses separate version-number lines for Windows and Mac.** A colleague's "About" screen showing a very different version number from yours is not a sign anything is wrong — verified directly from Atlassian's own release notes, which publish Windows and Mac changelogs completely separately.

6. **The Interactive Rebase panel edits the same `git-rebase-todo` file a CLI `git rebase -i` would — it's a different interface onto identical underlying mechanics.** Since rebase rewrites commit hashes, the same shared-history caution from Demo 08 applies here at a larger scale, regardless of which interface performs it.

7. **In the walkthrough, order matters: commit what you staged, then stash what is left.** `git stash push` shelves staged and unstaged tracked changes together, so stashing first would also shelve the staged change and leave nothing to commit (verified on Git 2.56.1). Staging by line already keeps the note out of the commit; the stash only clears the working directory.

---

## GUI-to-CLI Command Reference

| SourceTree action | Equivalent CLI command | Covered in |
|---|---|---|
| Double-click a branch | `git switch <branch>` | Demo 10/11 |
| Repository → New Branch... | `git switch -c <branch>` | Demo 10 |
| Right-click branch → Delete | `git branch -d` / `-D` | Demo 09 |
| Stash button | `git stash push -m "<message>"` | Demo 09 |
| Apply Stash | `git stash apply` | Demo 09 |
| Pop Stash | `git stash pop` | Demo 09 |
| Line/hunk checkboxes in Changes view | `git add -p` (hunks; `e` to hand-edit down to single lines) | Demo 06 |
| Commit button | `git commit -m "<message>"` | Demo 06 |
| History view | `git log --graph --all` | Demo 07, Demo 10 |
| Clicking a commit in History | `git show <hash>` | Demo 07 |
| Interactive Rebase panel | `git rebase -i` | Demo 15 |
| Stash with selected or staged files only (Windows 3.4.24 and later; menu path not driven here) | `git stash push -- <path>` | Demo 09 |
| *(no built-in reflog view found)* | `git reflog` in a terminal | Demo 09, Demo 11 |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| SourceTree won't open without signing in | Atlassian account is required to activate the app, even for purely local repos | Sign in once with a free Atlassian account; no Bitbucket usage is required afterward |
| Can't find a way to stash only one file | The Windows release notes list this feature from 3.4.24; an older build, or macOS (not checked), may lack it | Update SourceTree, or use the CLI directly: `git stash push -- <path>` (Demo 09) |
| A colleague's SourceTree version number looks completely different from yours | Windows and Mac use separate version-number lines | Confirm you're comparing like-for-like (Windows-to-Windows or Mac-to-Mac), not cross-platform |
| Interactive rebase seems stuck after resolving a conflict | Same underlying mechanic as a CLI rebase conflict — the rebase isn't automatically continued | Use Actions → Continue Rebase after staging the resolution (see Atlassian's documentation; confirm the menu name in your version) |
| SourceTree feels slow on a large repository | GUI clients that render a full commit graph and status for every operation can lag on very large repositories | For very large repos, some professionals fall back to the CLI for routine operations and use the GUI selectively for history/diff review only |

---

## Break-Fix Scenario

Unlike the CLI demos, there's no single file to break here — the "bug"
is a GUI-driven sequence of actions that produces a confusing state.
Diagnose from what SourceTree's own panels show you, not from a
terminal error message. Don't reveal the answer until you've formed a
diagnosis.

### Scenario — "My staged changes came back unstaged after a stash"

**Setup (do this yourself, on a disposable practice repo — not `ky`):**

1. Make a small edit to a tracked file and **stage** it (do not commit).
2. Click the Stash toolbar button, enter a message, click OK. The
   working copy goes clean.
3. Open the STASHES sidebar section and Pop the entry back.
4. Look at the Changes view.

**What you'll see:** the edit is back, but it is listed as an unstaged
change — the staged state did not come back.

**Diagnose using only what's visible in the app** — the STASHES panel
and the Changes view — before reading on.

<details>
<summary>Reveal diagnosis and fix</summary>

**What's actually happening:** a stash saves staged and unstaged
changes together, and a plain `git stash pop` restores the *content*
but not the staged/unstaged split. Verified on Git 2.56.1: a file
staged before the stash shows `"M " file`; after a plain `git stash pop`
it shows `" M" file`; after `git stash pop --index` it shows `"M " file`
again. The Pop Stash button is assumed to run the plain form, which
matches what you see.

**The fix:** re-stage the file, or run `git stash pop --index` from a
terminal when the staged state matters. Better, avoid the situation:
commit what is staged first, then stash what is left (Part 3, Step 7).
A second trap is popping onto a different branch than the one you
stashed from, which can conflict — a conflicted pop keeps the stash
entry (Demo 09), so use Apply first if you are unsure.

**Why this belongs in a GUI-specific Break-Fix:** the CLI would show
the status letters change; the GUI just quietly moves the file between
two sections. Recognizing it requires knowing what `git stash pop`
does by default, not reading an error message.

</details>

---

## Interview Prep

**Q1. A hiring manager asks: "Do you know how to use a Git GUI client, or only the command line?" How would you answer honestly, based on what this demo covered?**
The honest answer is that GUI fluency and CLI fluency aren't separate skills — they're the same underlying Git model viewed through two interfaces. Everything SourceTree's Branches panel, Stashes list, and History view show is exactly what `git branch -v`, `git stash list`, and `git log --graph` already taught; a GUI client doesn't require learning new Git concepts, just a new way of triggering the same operations. The more useful framing for an interviewer is knowing *when* each interface is faster — reviewing a complex branch history is often faster visually, while scripting or precise, repeatable operations are faster and more reliable from the CLI.

**Q2. What's an example of something SourceTree's GUI can do that the `git add -p` workflow from Demo 06 cannot do as precisely?**
`git add -p` splits a diff into hunks and lets you accept or reject each hunk as a whole (or attempt to split further if context lines allow). SourceTree's Changes view goes one level finer — individual lines within a hunk can be staged or left unstaged directly via checkboxes in the diff margin, without needing the hunk to be pre-split into smaller pieces first. This matters for genuinely intermixed changes on adjacent lines: `git add -p` offers no `s` there, so the CLI route is the hand-edit option `e`, which the GUI replaces with a click.

**Q3. Name one thing the Git CLI shows you that SourceTree, as this demo found, does not, and explain why that matters professionally.**
The reflog. Published sources show no built-in reflog view in SourceTree (a request for a "show dangling commits" option has sat at "Gathering Interest" since 2014), so recovering a lost commit still means running `git reflog` in a terminal and then `git branch <name> <hash>`. This matters because professional Git usage isn't about picking one tool and forcing every task through it — it's recognizing when the GUI is the faster path (browsing history, reviewing a diff, staging by line) and when dropping to the CLI is the more direct, reliable tool, and re-checking the tool's release notes because such gaps close over time.

**Q4. Why would an organization standardize on SourceTree specifically, rather than GitHub Desktop or GitKraken?**
Most commonly, because they're already using other Atlassian products — Jira for project tracking, Confluence for documentation, Bitbucket for hosting. SourceTree integrates natively with that ecosystem, and organizations that have already standardized on Atlassian tooling get a Git client that fits without introducing a separate vendor relationship. It's less about SourceTree being objectively the most feature-rich GUI client (independent reviews often rate GitKraken higher on polish) and more about ecosystem fit — a very common, very real reason for enterprise tooling choices that has nothing to do with which tool is "best" in isolation.

---

## What's Next

**Next: Demo 12b — VS Code Source Control.**
You have now used a dedicated Git client; Demo 12b repeats the same
`ky` scenario inside the editor most developers already have open. It
covers the Source Control panel, "Stage Selected Ranges" for line-level
staging, stashing from the Command Palette, and a safety detail about
Discard Changes that differs from what you might assume.

Following that: **Demo 12c — GitLens**, the extension layer on top of
VS Code (inline blame, the Commit Graph, AI-assisted conflict
resolution), with a three-way comparison of all of Demo 12.

---

## References

| Topic | Resource |
|---|---|
| SourceTree official site and release notes | https://www.sourcetreeapp.com/ |
| Stashing in SourceTree (Atlassian support) | https://support.atlassian.com/sourcetree/kb/stash-a-file-with-sourcetree/ |
| Interactive rebase in SourceTree (Atlassian blog) | https://www.atlassian.com/blog/sourcetree/interactive-rebase-sourcetree |
| SourceTree Windows release notes | https://product-downloads.atlassian.com/software/sourcetree/windows/ga/ReleaseNotes_3.4.33.html — 3.4.33 (31 October 2026) was the newest build found on 2026-12-30 (via Techspot; Atlassian's page not read); check for a newer file |
| SourceTree Mac release notes | https://www.sourcetreeapp.com/download — verify current version from the app itself; Mac release notes are versioned separately from Windows |

---

## Appendix — Anki Cards

**12a-sourcetree-anki.csv:**

```
#deck:git-mastery-labs::Section 3 - Branching & Navigation::12a-sourcetree
#separator:Comma
#columns:Front,Back,Tags
"SourceTree's Branches sidebar, Stashes panel, and History view each correspond to which CLI commands from earlier demos?","Branches sidebar = git branch -v (Demo 10). Stashes panel = git stash list (Demo 09). History view = git log --graph --all (Demo 07, Demo 10). Nothing in SourceTree's main window represents a new Git concept — each panel is a continuously-updated visual version of a command you already ran on demand.","demo12a sourcetree orientation mapping"
"How does SourceTree's stash model compare to GitHub Desktop's?","SourceTree maintains a real, named, multi-entry stash list, listed under a dedicated Stashes sidebar section — much closer to git stash list's model (Demo 09) than GitHub Desktop, which is effectively single-slot per branch. This is a genuine functional difference between GUI clients, not just a UI preference.","demo12a sourcetree stash github-desktop comparison"
"What can SourceTree's Changes view do that git add -p (Demo 06) needs extra work to do?","SourceTree can stage or discard individual LINES within a diff hunk directly via checkboxes in the margin. git add -p works hunk by hunk and offers s (split) only when unchanged lines separate the edits; with adjacent edits you must hand-edit the hunk with e. The GUI makes the same result a click.","demo12a sourcetree staging add-p granularity"
"What does the Git CLI give you for recovering lost commits that SourceTree has no built-in view for, and what should you do before calling any GUI limitation real?","The reflog: published sources show no built-in reflog view in SourceTree, so you run git reflog in a terminal (Demos 09 and 11). Before calling a limitation real, check the release notes for your platform and build: SourceTree for Windows 3.4.24 added support for stashing only selected or staged files, the GUI side of git stash push -- <path>.","demo12a sourcetree limitation reflog release-notes"
"Why might a colleague's SourceTree 'About' screen show a completely different version number than yours, even if both are current?","SourceTree uses SEPARATE version-number lines for Windows and Mac — verified directly from Atlassian's own release notes, published as two entirely separate changelogs. A mismatch across platforms is expected, not a sign either version is out of date.","demo12a sourcetree versioning windows-mac"
"What does SourceTree's Interactive Rebase panel actually do under the hood, and how does this connect to the CLI?","It edits the same git-rebase-todo file a CLI git rebase -i would generate — Git creates the todo list of commits to replay, and SourceTree presents it as a point-and-click UI (drag to reorder, dropdowns for pick/squash/edit/reword/drop) instead of a text editor. Since rebase rewrites commit hashes regardless of interface, the same shared-history caution from Demo 08's amend/reset content applies here too.","demo12a sourcetree interactive-rebase rebase-todo"
"Is SourceTree open source?","No — it's free to use, but proprietary (an Atlassian product under their own license). This distinguishes it from tools like Git itself, GitHub Desktop, or GitLens, which are genuinely open source. Free-to-use and open-source are separate properties that don't always come together.","demo12a sourcetree licensing open-source"
"Why might an organization choose SourceTree specifically over GitHub Desktop or GitKraken?","Most commonly, ecosystem fit rather than raw feature comparison — organizations already using Jira, Confluence, and Bitbucket get a Git client that integrates natively without introducing a separate vendor. This is a very common real-world reason for enterprise tooling choices, independent of which client independent reviews rate as most polished.","demo12a sourcetree enterprise ecosystem-fit"
"In Part 3 you stage one line and leave a TODO comment unstaged in the same file. Why commit BEFORE stashing the comment?","git stash push stashes staged AND unstaged tracked changes together. Stashing first would also shelve the staged change, leave the working tree clean, and git commit would report 'nothing to commit' (verified on Git 2.56.1). Commit what is staged first, then stash only what is left. Staging by line already keeps the note out of the commit — the stash is for clearing the working directory, not for protecting the commit.","demo12a sourcetree walkthrough stash order"
"After completing Part 3's full sequence (branch from v2.2.0, stage by line, commit, stash, pop), is the new isSchemaValidationError commit reachable from ky's real main branch?","No. The commit exists only on the local practice branch (practice/is-schema-validation-error) — it is not reachable from ky's main and was never pushed anywhere. This is the same reachability picture from Demo 10: a commit can exist and be fully valid while being reachable from only one ref.","demo12a sourcetree walkthrough reachability practice-branch"
"You stage a modified file, stash it, then pop it with a plain git stash pop. Is the file still staged?","No. A plain pop restores the content but not the staged/unstaged split: verified on Git 2.56.1, the file shows as M in the left column before the stash and as M in the right column (unstaged) after the pop. git stash pop --index restores the staged state. Avoid the surprise by committing what is staged before you stash.","demo12a sourcetree break-fix stash-pop-index"
"Where does SourceTree show a detached HEAD, and where is its reflog?","SourceTree marks the checked-out commit in bold in the History view (read from Atlassian's issue tracker, not driven) and, as far as published sources show, has no built-in reflog view; you run git reflog in a terminal. Checking out a commit or tag is git switch --detach (Demo 11).","demo12a detached-head reflog"
```

---

## Appendix — Quiz

**12a-sourcetree-quiz.md:**

````markdown
# Quiz — Demo 12a: SourceTree

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 12b.

---

**Q1.** SourceTree's Branches sidebar corresponds to which CLI command?

- A) `git branch -v`
- B) `git log --graph`
- C) `git stash list`
- D) `git status`

<details>
<summary>Answer</summary>

**A** — the Branches sidebar is a continuously-visible version of
`git branch -v`'s output from Demo 10.

</details>

---

**Q2.** How does SourceTree's stash model compare to GitHub Desktop's?

- A) They are identical — both are single-slot
- B) SourceTree maintains a real, named, multi-entry list; GitHub Desktop is effectively single-slot
- C) GitHub Desktop supports multiple named stashes; SourceTree does not
- D) Neither tool supports stashing

<details>
<summary>Answer</summary>

**B** — verified against Atlassian's own documentation: stashes appear
in a dedicated, multi-entry Stashes sidebar section, closer to `git
stash list`'s model (Demo 09) than GitHub Desktop's single-slot approach.

</details>

---

**Q3.** What can SourceTree's Changes view do that plain `git add -p`
cannot do as precisely?

- A) Stage entire files only
- B) Commit without a message
- C) Stage individual lines within a hunk, not just whole hunks
- D) Nothing — they are equivalent

<details>
<summary>Answer</summary>

**C** — SourceTree's diff pane supports line-level staging via
checkboxes in the margin. `git add -p` (Demo 06) works per hunk and
offers `s` only when unchanged lines separate the edits; otherwise the
CLI needs `e` to hand-edit the hunk.

</details>

---

**Q4.** SourceTree for Windows 3.4.24 and later: what do its release notes
say about stashing?

- A) Stashing is not available in the GUI at all
- B) Stashes are single-slot, like GitHub Desktop's
- C) Stashing needs a terminal for `git stash pop`
- D) You can stash only selected or staged files, the GUI side of `git stash push -- <path>`

<details>
<summary>Answer</summary>

**D** — the 3.4.24 notes (19 July 2025) list "Added support for stashing
only selected or staged files". The menu path was not driven here, and
macOS release notes were not checked.

</details>

---

**Q5.** Why might two colleagues' SourceTree "About" screens show
completely different version numbers, even if both are fully up to date?

- A) SourceTree uses separate version-number lines for Windows and Mac
- B) One of them has a pirated copy
- C) SourceTree version numbers are randomized per install
- D) This should never happen — it indicates a bug

<details>
<summary>Answer</summary>

**A** — verified directly from Atlassian's own release notes, published
as two entirely separate Windows and Mac changelogs with independent
version numbering.

</details>

---

**Q6.** What does the Interactive Rebase panel actually manipulate under
the hood?

- A) A separate SourceTree-only data structure with no CLI equivalent
- B) The same `git-rebase-todo` file a CLI `git rebase -i` generates
- C) The `.git/config` file directly
- D) Nothing — it's a purely cosmetic preview with no real effect

<details>
<summary>Answer</summary>

**B** — same underlying mechanism as the CLI; SourceTree presents it
through a point-and-click UI instead of a text editor.

</details>

---

**Q7.** Is SourceTree open source?

- A) Yes, fully open source
- B) Only the Windows version is open source
- C) No — free to use, but proprietary
- D) It was open source but became proprietary in 2026

<details>
<summary>Answer</summary>

**C** — a genuine distinction from tools like GitHub Desktop or GitLens,
which are both free AND open source. Free-to-use and open-source are
separate properties.

</details>

---

**Q8.** What is the most common real-world reason an organization
standardizes on SourceTree over a higher-rated competitor like GitKraken?

- A) SourceTree is always technically superior
- B) GitKraken doesn't work with GitHub repositories
- C) SourceTree is the only free option available
- D) Ecosystem fit — existing investment in Jira/Confluence/Bitbucket, independent of feature comparisons

<details>
<summary>Answer</summary>

**D** — a very common, very real enterprise tooling pattern: fitting
into an already-adopted vendor ecosystem often outweighs raw feature
comparisons from independent reviews.

</details>

---

**Q9.** In Part 3 you staged one line, leaving a TODO comment
unstaged in the same file. Why is the stash done AFTER the commit, not
before?

- A) `git stash push` shelves staged changes too, so stashing first would leave nothing to commit
- B) SourceTree doesn't allow stashing before a commit exists
- C) A stash can only be created after at least two commits
- D) There is no difference — either order gives the same result

<details>
<summary>Answer</summary>

**A** — verified on Git 2.56.1: a stash takes staged and unstaged
tracked changes together, so stashing first leaves a clean tree and
`git commit` reports nothing to commit. Staging by line already kept
the note out of the commit.

</details>

---

**Q10.** After Part 3's full sequence completes, is the new commit
reachable from `ky`'s real `main` branch?

- A) Yes, because it was created inside a clone of `ky`
- B) No — it exists only on the local practice branch and was never merged or pushed
- C) Only after running `git gc`
- D) Only if SourceTree is connected to a Bitbucket account

<details>
<summary>Answer</summary>

**B** — same reachability model as Demo 10: the commit is fully valid
but reachable only from
`practice/is-schema-validation-error`, not from `main`.

</details>

---

**Q11.** You stage a modified file, stash it, then pop the stash with a
plain `git stash pop` (the Pop Stash button). Where does the file show
up in the Changes view?

- A) Staged, exactly as before the stash
- B) Nowhere — pop discards the stashed content
- C) As an unstaged change — pop restores the content, not the staged state
- D) Only after a conflict dialog, which is always raised

<details>
<summary>Answer</summary>

**C** — verified on Git 2.56.1: the file goes from `"M "` (staged) to `" M"`
(unstaged). `git stash pop --index` would restore the staged state.

</details>

---

**Q12.** You want SourceTree to show where HEAD has been, including after you leave a detached HEAD. What does this demo say you will need?

- A) A built-in Reflog window under the Repository menu
- B) A terminal running `git reflog`, since no built-in reflog view was found
- C) Nothing — the History view lists every commit HEAD ever pointed to
- D) The Stashes sidebar, which records all HEAD moves

<details>
<summary>Answer</summary>

**B** — published sources show no built-in reflog view; users run `git reflog` in a terminal (label: read, not driven).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 12b |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo before proceeding |
````