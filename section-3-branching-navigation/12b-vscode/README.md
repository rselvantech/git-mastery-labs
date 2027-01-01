# Demo 12b — VS Code Source Control

> **Written against:** Visual Studio Code 1.130.0 (July 2026). VS Code's
> own repository was at version 1.145.0 on 2026-10-29 — fifteen minor
> versions later — so expect your install to be well past 1.130.0.
> Command Palette titles below were checked on that date against the
> Git extension's source (`extensions/git/package.nls.json` in
> `microsoft/vscode`). On 2026-12-30 the latest stable release was
> 1.151 (published 2026-12-15, followed by a 1.151.1 security update);
> the titles were not re-checked against it. Like 12a, this uses text-first instructions with screenshot
> placeholders — you'll add your own current screenshots at each one.
>
> **Version currency note:** VS Code ships often, so the version you
> install will very likely be past 1.130.0. The Command Palette
> entries, panel names, and mechanics described below have been stable
> across many releases — but if a menu path doesn't match what you
> see, check `code.visualstudio.com/updates` for the current release
> notes before assuming the instructions are wrong.

## Overview

Unlike SourceTree, this isn't a separate application — it's Git support
built directly into the editor a large majority of developers already
use daily (about 71% of respondents to the Stack Overflow Developer
Survey 2026, as reported by Visual Studio Magazine; about 76% in the
2025 survey). That single fact is why
this demo matters more than its position as "12b" might suggest: for
most people, this — not a dedicated GUI client — is the Git interface
they'll actually use most.

Everything here maps onto the same mechanisms from Demos 05–11, same as
12a. The difference worth paying attention to isn't the underlying Git
model — it's *friction*: how many clicks, how much context-switching,
how discoverable each action is compared to a dedicated client. That
comparison is what Part 4 of Demo 12c will formalize once you've done
the identical scenario in all three tools.

**What this demo covers:**

- The Source Control panel — Changes vs. Staged Changes, mapped to the
  same two-step model Demo 06 already taught
- Line-level staging via "Stage Selected Ranges" — VS Code's native
  equivalent to SourceTree's line checkboxes
- Stashing via the Command Palette — `Git: Stash`, `Apply`, `Pop`, `Drop`
- Branch creation and switching from the status bar
- Discard Changes — a confirmation dialog the CLI's `git restore`
  lacks, and a Recycle Bin/Trash safety net that covers only
  *untracked* files, not ordinary edits
- The exact same real, multi-file scenario from 12a — cloning
  `sindresorhus/ky` and adding the missing `isSchemaValidationError`
  guard — now done inside VS Code instead of SourceTree

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demos 06–11 complete | Everything here maps onto file lifecycle, undo commands, stash, branches, and reachability | You can explain what `git stash` and `git branch` do without looking anything up |
| Demo 12a complete | This demo reuses 12a's exact scenario — doing it a second time is the point | You've already cloned and practiced on `ky` once |
| VS Code installed | Free, genuinely open source, all platforms including Linux | Launch it, confirm it opens |
| Git installed and on PATH | VS Code's Source Control panel requires a real Git installation underneath it — it is not a Git implementation of its own | `git --version` works in a terminal |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Source Control panel (Ctrl+Shift+G / Cmd+Shift+G) | Changes and Staged Changes sections — the exact same two-step stage/commit model from Demo 06, natively in the editor |
| Stage Selected Ranges | Select lines in the diff view, right-click, stage just those — VS Code's native line-level staging, comparable to SourceTree's line checkboxes |
| Discard Changes | Right-click a file → Discard Changes — asks for confirmation, then reverts a tracked file for good, as permanent as `git restore` (Demo 06, Demo 08); only *untracked* files go to the Recycle Bin/Trash |
| Command Palette stash commands | `Git: Stash`, `Git: Stash Staged`, `Git: Apply Stash...`, `Git: Pop Stash...`, `Git: Apply/Pop Latest Stash`, `Git: Drop Stash...` — direct 1:1 naming with the CLI verbs from Demo 09 |
| Undo Last Commit | More Actions (`...`) → Commit → Undo Last Commit — keeps the changes staged, comparable to `git reset --soft HEAD~1` (Demo 08) |
| Status bar branch indicator | Bottom-left of the window — click to switch, create, or delete branches |
| Source Control Graph | Visual commit history and branch relationships — the same picture as `git log --graph --all` (Demo 07, Demo 10) |

---

## Directory Structure

```
12b-vscode/
└── README.md    # this file — Anki deck and quiz are embedded below as appendices
```

> No scaffolded repo — this demo reuses the same real `sindresorhus/ky`
> clone from Demo 12a (or a fresh clone, if you want a clean start).

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at 12a.*

1. Does SourceTree's stash model support multiple named entries, or is
   it single-slot?
2. What can SourceTree's Changes view do that plain `git add -p` cannot
   do as precisely?
3. Is SourceTree open source?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Multiple, named entries — a dedicated Stashes sidebar section,
much closer to `git stash list`'s model than a single-slot approach.

**2.** Stage individual lines within a hunk, not just whole hunks — a
finer granularity than `git add -p`'s hunk-level splitting.

**3.** No — free to use, but proprietary (an Atlassian product).

</details>

---

## Part 1 — Orienting the Window

```
┌─────────────────────────────────────────────────────────────────────────┐
│  VS CODE'S SOURCE CONTROL, MAPPED TO WHAT YOU ALREADY KNOW              │
│                                                                         │
│  Source Control panel — Changes section    → git status (unstaged)      │
│                                                (Demo 06)                │
│  Source Control panel — Staged Changes     → git status (staged)        │
│                                                (Demo 06)                │
│  Status bar branch indicator (bottom-left) → git branch -v (Demo 10)    │
│  Source Control Graph                      → git log --graph --all      │
│                                                (Demo 07, Demo 10)       │
│  Diff editor                               → git diff / git diff        │
│                                                --cached (Demo 06)       │
└─────────────────────────────────────────────────────────────────────────┘
```

`[SCREENSHOT PLACEHOLDER 1: VS Code with the Source Control panel open
(Ctrl+Shift+G), showing Changes and Staged Changes sections, and the
status bar branch indicator visible at the bottom-left. Annotate each
region against the table above.]`

> **This is built in — no extension required.** Unlike GitLens (Demo
> 12c), everything in this demo works in a completely default VS Code
> install. That distinction matters: GitLens adds capability on top of
> this, it doesn't replace it.

---

## Part 2 — Feature Walkthroughs

### Staging — file-level and line-level

```
NAME
  Source Control panel — stage changes before committing

WHY
  Identical two-step model to Demo 06: Changes (unstaged) → Staged
  Changes (ready to commit) → committed. VS Code just gives it a
  permanent visual home instead of querying it on demand.

MENU PATH (verified against Microsoft's own documentation)
  Open panel:     Ctrl+Shift+G (Win/Linux) / Cmd+Shift+G (Mac)
  Stage a file:   click the + icon next to it in Changes
  Stage all:      + icon at the Changes section header
  Unstage:        – icon next to a file in Staged Changes
  Stage by line:  open the file's diff view, select the changed lines,
                  right-click → "Stage Selected Ranges"

MAPS TO
  File-level staging = git add <file> (Demo 06)
  Line-level staging  = finer than git add -p's hunk granularity
                          (Demo 06) — same capability SourceTree has,
                          different menu path ("Stage Selected Ranges"
                          vs. line checkboxes)
```

`[SCREENSHOT PLACEHOLDER 2: The diff editor with several lines selected
in the added-lines gutter, and the right-click context menu open
showing "Stage Selected Ranges" highlighted.]`

---

### Discard Changes — a confirmation, not a safety net

```
NAME
  Discard Changes — revert a file's working directory changes

WHY
  Same use case as git restore (Demo 06). The visible difference is a
  confirmation dialog ("Are you sure you want to discard changes in
  '<file>'?"; the multi-file version adds "This is IRREVERSIBLE!") —
  git restore asks nothing.

MENU PATH
  Right-click a file in Changes → Discard Changes
  — or — hover the file, click the discard icon (curved left arrow)

WHAT IS DIFFERENT FROM THE CLI — AND WHAT IS NOT
  Tracked files: after you confirm, the edit is reverted for good. The
  Git extension's source has no Recycle Bin or Trash step for them, so
  this is as permanent as git restore (Demo 06, Demo 08).
  Untracked files: moved to the Recycle Bin (Windows) or Trash
  (macOS/Linux) by default; the dialog says so. The setting is
  git.discardUntrackedChangesToTrash, and it does not apply in remote
  sessions or Linux snap installs.
```

> **Source check (2026-10-29).** This is read from `commands.ts` in the
> Git extension (`microsoft/vscode`, main): the Recycle Bin/Trash
> applies only to untracked files, while discarded changes to tracked
> files are permanent.

`[SCREENSHOT PLACEHOLDER 3: Right-click context menu on a changed file
showing "Discard Changes" highlighted, and the confirmation dialog that
follows it.]`

---

### Undo Last Commit

```
NAME
  Commit > Undo Last Commit

WHY
  Same use case as part of Demo 08's undo toolkit — fixing a commit you
  just made.

MENU PATH
  Source Control panel → More Actions (...) menu → Commit → Undo Last
  Commit

WHAT IT DOES
  Removes the last commit from branch history but keeps all its changes
  in Staged Changes — comparable to git reset --soft HEAD~1 (Demo 08),
  not a full discard.
```

`[SCREENSHOT PLACEHOLDER 4: The More Actions (...) menu open, showing
Commit > Undo Last Commit.]`

---

### Stashing via the Command Palette

```
NAME
  Git: Stash / Apply Stash / Pop Stash / Drop Stash

WHY
  Same use case as Demo 09 — shelve uncommitted work.

MENU PATH (verified against Microsoft's own documentation)
  Open Command Palette: Ctrl+Shift+P (Win/Linux) / Cmd+Shift+P (Mac)
  Stash:                type "Git: Stash", enter a message
                         ("Git: Stash Staged" shelves only staged
                         changes; "Git: Stash (Include Untracked)" adds
                         untracked files)
  Apply (keep listed):  "Git: Apply Stash..." (choose from list) or
                         "Git: Apply Latest Stash" (most recent, no list)
  Pop (remove listed):  "Git: Pop Stash..." (choose from list) or
                         "Git: Pop Latest Stash" (most recent, no list)
  Drop:                 "Git: Drop Stash..." or "Git: Drop All Stashes..."

MAPS TO — nearly 1:1 command naming with Demo 09
  Git: Stash        = git stash push -m "<message>"
  Git: Apply Stash   = git stash apply
  Git: Pop Stash     = git stash pop
  Git: Drop Stash    = git stash drop

WORTH KNOWING
  Pop and Apply run a plain git stash pop / apply: none of the
  palette commands passes --index (read from the extension's source),
  so staged changes come back UNSTAGED. See the Break-Fix.
  Verified from Microsoft's docs: "Dropping a stash is difficult to
  undo. Verify that you no longer need the changes before you delete
  it" — the same one-way-door warning this series has given for
  git stash drop since Demo 09, now shown directly in VS Code's own UI.
```

`[SCREENSHOT PLACEHOLDER 5: The Command Palette open with "Git: Stash"
typed, showing the command in the filtered list.]`

---

### Branch creation and switching

```
NAME
  Status bar branch indicator

WHY
  Same use case as Demo 10 — create, switch, delete branches.

MENU PATH (verified against Microsoft's own documentation)
  Click the branch name in the bottom-left status bar → menu offering
  Create Branch, Checkout Branch, Delete Branch, and others
  — or — Command Palette → "Git: Create Branch" (from HEAD) or
  "Git: Create Branch From..." (you choose the starting ref — tags
  are listed with branches)

MAPS TO
  Create + switch = git switch -c <name> (Demo 10)
  Create From...  = git switch -c <name> <starting-point> (Demo 10)
  Switch only      = git switch <name> (Demo 10)
```

`[SCREENSHOT PLACEHOLDER 6: The status bar branch indicator (bottom-left
of the VS Code window) with its dropdown menu open, showing Create
Branch and Checkout Branch options.]`

---

### Detached HEAD and the reflog — what VS Code shows

```
NAME
  Git: Checkout to (Detached)...

WHY
  Demos 10–11: look at a tag or commit without moving any branch.

MENU PATH (command titles read from the Git extension source, not driven)
  Check out:  Command Palette → "Git: Checkout to (Detached)..." → pick
              a branch, tag or commit
              (the Source Control Graph also offers "Checkout
              (Detached)" as a command)
  Reflog:     the built-in Git extension has no reflog command or view
              (no command in its manifest mentions it); run
              `git reflog` in the integrated terminal, or use GitLens
              (Demo 12c)

MAPS TO
  Git: Checkout to (Detached)... = git switch --detach <ref> (Demo 11)
  Git: Checkout to...            = git switch <branch> (Demo 10)
  Reflog                         = git reflog (Demo 09), terminal only
```

> **Label:** command titles checked against `microsoft/vscode`
> `extensions/git/package.nls.json` on 2026-10-29; what the status bar
> displays while detached was not checked. Confirm in your own copy.

---

## Part 3 — Walkthrough: The Same Real Change, in VS Code

> **On verification for this Part specifically:** the repository facts
> below were checked by cloning `sindresorhus/ky` on 2026-10-28 (tag
> `v2.2.0`), and the Git behavior in the Observation blocks was replayed
> on Git 2.56.1 with the CLI equivalent of each step. The GUI clicks
> themselves were not driven — there is no GUI in the verification
> environment — so menu paths come from the VS Code docs and the Git
> extension's source, as in Part 2. The new function is a short
> `instanceof` check modeled on the file's own guards; it was not
> compiled (no package-registry access in the verification environment),
> so run the project's own type-check if you want that confirmed.

**Same scenario as 12a** (practice from tag `v2.2.0`): clone
`sindresorhus/ky`, branch from the tag, add a missing
`isSchemaValidationError` type guard (following the pattern in
`source/utils/type-guards.ts`, exported from `source/index.ts`), stage
it by line, commit, stash an unrelated TODO note, pop it, and review
history — now inside VS Code. 12a's Part 3 explains the repository
facts and the missing-guard gap.

### Step 1 — Clone the real repository

> **Already did 12a?** If your `ky` clone from 12a still exists, open it
> and skim Steps 1–2; the scenario from Step 3 onward is the same, on
> purpose.


```
Command Palette (Ctrl+Shift+P) → "Git: Clone" → paste:
https://github.com/sindresorhus/ky.git → choose a folder → Open
```

`[SCREENSHOT PLACEHOLDER 7: The Command Palette showing "Git: Clone"
selected, with a URL input box.]`

### Step 2 — Orient yourself against the Source Control Graph

```
COMPARE: the same information as `git log --oneline --graph` (Demo 07),
now inside the editor rather than a separate History tab.
```

`[SCREENSHOT PLACEHOLDER 8: The Source Control Graph view showing ky's
real commit history.]`

### Step 3 — Create a branch for the practice change, from the tag

```
Command Palette → "Git: Create Branch From..." →
"practice/is-schema-validation-error" → choose v2.2.0
```

```
COMPARE: equivalent to
`git switch -c practice/is-schema-validation-error v2.2.0` (Demo 10).
```

### Step 4 — Open `source/utils/type-guards.ts`, add the guard

Same change as 12a's Step 4 — an import next to the others, and the
new guard after the last one:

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

> Confirm this against the file's actual content and existing guard
> pattern when you get there, same caveat as 12a.

### Step 5 — Export it from `source/index.ts`, stage only that line

Add `isSchemaValidationError` to the export block, with the TODO note
directly beneath it, as in 12a:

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

Stage all of `type-guards.ts` with its `+` icon. Open the diff editor
for `source/index.ts`, select only the `isSchemaValidationError` line,
right-click → **Stage Selected Ranges**. Leave the TODO comment
unstaged.

```
COMPARE: same line-level staging capability as SourceTree's line
checkboxes (12a) — different menu path, same underlying result.
```

> **Observation (CLI replay, Git 2.56.1):** both edits sit in one hunk,
> with no unchanged line between them. `git add -p source/index.ts`
> offers `[y,n,q,a,d,e,p,P,?]` — no `s`, as in Demo 06 — so on the CLI
> the route is `e` (hand-edit the hunk). Git 2.43.0 showed fewer keys.
> With `type-guards.ts` staged
> as a whole and only the export line staged in `index.ts`,
> `git status -s` reads `"M " source/utils/type-guards.ts` and
> `"MM" source/index.ts`.

> **Source check:** "Stage Selected Ranges" stages only the changed
> lines your selection touches (`intersectDiffWithRange` in the Git
> extension's `staging.ts`), so two adjacent edits can be separated
> without `e`.

`[SCREENSHOT PLACEHOLDER 9: The diff editor for source/index.ts with the
isSchemaValidationError line selected and the "Stage Selected Ranges"
context menu option visible, while the TODO comment line remains
unselected/unstaged.]`

### Step 6 — Commit the staged change

```
Type the commit message in the Source Control panel's input box →
Ctrl+Enter (Win/Linux) / Cmd+Enter (Mac), or click the checkmark
```

**Expected:** the commit holds `type-guards.ts` and the export line; the
TODO comment stays in Changes as an unstaged edit.

### Step 7 — Shelve the leftover note

```
Command Palette → "Git: Stash" → enter a message like
"exploratory note, not ready"
```

> **Why stash at all, and why after the commit?** Staging by line
> already kept the note out of the commit. The stash clears the working
> directory so you can switch branches or pull without losing the
> note. Order matters, because `Git: Stash` takes staged changes too.

> **Observation (CLI replay, Git 2.56.1):** after the commit, the stash
> holds only the TODO line (`git show stash@{0} --stat` lists
> `source/index.ts | 1 +`) and the working tree is clean. Had you
> stashed *before* committing, `git stash push` would have taken the
> staged changes too: `git status -s` prints nothing, `git commit`
> reports `nothing to commit, working tree clean`, and a later
> `git stash pop` brings both edits back **unstaged**.

### Step 8 — Bring the stashed note back

```
Command Palette → "Git: Pop Latest Stash"
```

**Expected:** the TODO line is back in `source/index.ts` as an
unstaged edit, and the stash list is empty.

### Step 9 — Review the result in the Source Control Graph

```
COMPARE: same reachability picture from Demo 10 —
`git log --oneline main..practice/is-schema-validation-error` lists
exactly the new commit (verified on Git 2.56.1); it is not on ky's
main until (and unless) merged.
```

`[SCREENSHOT PLACEHOLDER 10: The Source Control Graph showing the new
commit on the practice branch, with main visibly separate.]`

### Step 10 (optional) — Visit a detached HEAD and come back

Check out the tag `v2.2.0` from the Command Palette, look around, make no
commit, and return to `practice/is-schema-validation-error`. Use the checkout
action described in the section "Detached HEAD and the reflog"; if VS Code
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

- ✅ Used VS Code's native Source Control panel (no extension) to stage,
  commit, discard, and undo changes, mapping each action to its exact
  Demo 06/08 CLI equivalent
- ✅ Confirmed VS Code's Source Control panel is a UI layer over a real
  local Git installation, not a separate Git implementation
- ✅ Staged individual lines via "Stage Selected Ranges" and confirmed
  it matches SourceTree's line-checkbox granularity from 12a, just
  through a different interaction pattern
- ✅ Identified what Discard Changes does and does not add over
  `git restore`: a confirmation dialog, and a Recycle Bin/Trash net for
  untracked files only — tracked edits are discarded for good
- ✅ Used all four Command Palette stash verbs and confirmed their
  near-1:1 naming with the `git stash` verbs from Demo 09
- ✅ Repeated the exact `sindresorhus/ky` scenario from 12a inside VS
  Code, confirming the underlying Git result (a commit reachable only
  from the practice branch) is identical regardless of interface, and
  that commit comes before stash

---

## Key Takeaways

1. **This is native, built-in functionality — no extension required.** Everything in this demo works in a completely default VS Code install. This distinction matters specifically because GitLens (Demo 12c) adds capability on top of this foundation rather than replacing it — understanding what's native first makes clear what GitLens actually contributes.

2. **The Changes / Staged Changes split is the exact same two-step model from Demo 06, just permanently visible instead of queried on demand.** Nothing conceptually new — the same staged-vs-unstaged distinction, rendered as two always-visible panel sections.

3. **"Discard Changes" adds a confirmation dialog the CLI lacks, but for tracked files it is exactly as permanent as `git restore`.** Read from the Git extension's source (`microsoft/vscode`, 2026-10-29): tracked edits are reverted after the dialog with no Trash step; only untracked files go to the Recycle Bin/Trash (setting `git.discardUntrackedChangesToTrash`, default on). Do not count on the Trash to recover a discarded edit.

4. **VS Code's stash commands use nearly 1:1 naming with the CLI verbs from Demo 09** — `Git: Stash`, `Apply Stash`, `Pop Stash`, `Drop Stash` — a rare case where the GUI's own vocabulary was clearly designed to mirror the CLI directly rather than invent new terminology.

5. **`Undo Last Commit` keeps the commit's changes staged rather than discarding them** — comparable to `git reset --soft HEAD~1` (Demo 08), not a full discard. Knowing which Demo 08 command a GUI button actually corresponds to prevents assuming it's more (or less) destructive than it is.

6. **VS Code's line-level staging ("Stage Selected Ranges") matches SourceTree's line-checkbox capability from 12a — same underlying granularity, different interaction pattern.** Both exceed `git add -p`'s hunk-level splitting; neither is unique to one tool.

7. **In the walkthrough, order matters: commit what you staged, then stash what is left.** `Git: Stash` runs `git stash push`, which shelves staged and unstaged tracked changes together, so stashing first would also shelve the staged change and leave nothing to commit (verified on Git 2.56.1). Pop and Apply run the plain forms, so staged changes come back unstaged.

---

## GUI-to-CLI Command Reference

| VS Code action | Equivalent CLI command | Covered in |
|---|---|---|
| Status bar branch → Create Branch | `git switch -c <branch>` | Demo 10 |
| Status bar branch → Checkout Branch | `git switch <branch>` | Demo 10 |
| Status bar branch → Delete Branch | `git branch -d` / `-D` | Demo 09 |
| `+` icon in Changes | `git add <file>` | Demo 06 |
| Select lines → "Stage Selected Ranges" | `git add -p` (finer-grained) | Demo 06 |
| `–` icon in Staged Changes | `git restore --staged <file>` | Demo 06 |
| Right-click → Discard Changes | `git restore <file>` (with a confirmation dialog; permanent for tracked files, Trash only for untracked) | Demo 06 |
| Checkmark / Ctrl+Enter | `git commit -m "<message>"` | Demo 06 |
| More Actions → Commit → Undo Last Commit | `git reset --soft HEAD~1` | Demo 08 |
| `Git: Stash` | `git stash push -m "<message>"` | Demo 09 |
| `Git: Apply Stash...` | `git stash apply` | Demo 09 |
| `Git: Pop Stash...` | `git stash pop` (plain: staged state not restored) | Demo 09 |
| `Git: Drop Stash...` | `git stash drop` | Demo 09 |
| Source Control Graph | `git log --graph --all` | Demo 07, Demo 10 |
| `Git: Create Branch From...` | `git switch -c <branch> <starting-point>` | Demo 10 |
| `Git: Clone` | `git clone <url>` | Demo 17 |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Source Control panel shows "No changes" despite edited files | Folder isn't recognized as a Git repo, or files are gitignored | Confirm `git status` in a terminal shows the repo correctly; check `.gitignore` |
| Discarded a change and want it back | For tracked files Discard Changes has no Trash step — the edit is gone from Git's view. Only discarded *untracked* files go to the Recycle Bin/Trash | Untracked file: check the Recycle Bin/Trash. Tracked edit: look outside Git (Demo 06 mentions VS Code's Timeline) — and next time commit or stash first |
| Can't find "Stage Selected Ranges" in the right-click menu | The lines weren't actually selected in the diff view before right-clicking | Select the specific changed lines in the diff editor first, then right-click |
| Stash commands don't appear in Command Palette | Underlying Git installation isn't found, or the folder isn't a Git repo | Confirm `git --version` works in a terminal from the same folder |
| Dropped a stash by mistake | Verified from Microsoft's own docs: "Dropping a stash is difficult to undo" | Same limitation as the CLI (Demo 09) — check the hash if you noted it, or accept the loss going forward and note the stash message next time |

---

## Break-Fix Scenario

Same principle as 12a: diagnose from what VS Code itself shows you —
the Source Control panel, a notification toast, or the diff view — not
from a terminal error message.

### Scenario — "My staged changes came back unstaged after Git: Stash"

**Setup (do this yourself, on a disposable practice repo — not `ky`):**

1. Edit a tracked file and stage it with the `+` icon (do not commit).
2. Command Palette → "Git: Stash", enter a message. Changes goes empty.
3. Command Palette → "Git: Pop Latest Stash".
4. Look at the Source Control panel.

**What you'll see:** the edit is back, but under Changes (unstaged), not
Staged Changes.

**Diagnose using only the Source Control panel** before reading on.

<details>
<summary>Reveal diagnosis and fix</summary>

**What's actually happening:** a stash saves staged and unstaged
changes together, and a plain `git stash pop` restores the *content*
but not the staged/unstaged split. Verified on Git 2.56.1: `"M " file`
before the stash, `" M" file` after a plain pop, and `"M " file` again after
`git stash pop --index`. VS Code's Pop and Apply commands call the
plain forms — none passes `--index` (read from the Git extension's
source, 2026-10-29) — which matches what you see.

**The fix:** re-stage the file with `+`, or run `git stash pop --index`
in the integrated terminal when the staged state matters. Better,
avoid it: commit what is staged first, then stash what is left (Part 3,
Step 7), or use `Git: Stash Staged` when you want only the staged part
shelved.

**Why this belongs in a GUI-specific Break-Fix:** there is no error —
the file just moves between two panel sections. Catching it requires
knowing what `git stash pop` does by default.

</details>

---

## Interview Prep

**Q1. Why might "I know VS Code's Source Control panel" be a more practically valuable claim on a resume than "I know GitHub Desktop" or "I know SourceTree"?**
Because of sheer reach — about 71% of respondents to the Stack Overflow Developer Survey 2026 reported using VS Code (about 76% in 2025), a much larger share than any single dedicated Git GUI client would be expected to hold. Knowing VS Code's native Git support means the skill transfers to almost any team, since the editor itself is close to a de facto standard, whereas a dedicated GUI client is a team-specific or personal preference layered on top. It's also the one of the three tools in this arc where "I know it" is closest to "I already have it open all day," rather than a separate tool someone has to remember to launch.

**Q2. A developer says "VS Code's Discard Changes is just a GUI version of `git restore`." Is that accurate?**
For tracked files, essentially yes — the same permanent result. The differences are small: Discard Changes asks for confirmation first (`git restore` asks nothing), and discarded *untracked* files are moved to the Recycle Bin or Trash by default (setting `git.discardUntrackedChangesToTrash`) rather than deleted outright. Neither difference helps with a discarded edit to a tracked file: there is no Trash step, and no Git object holds the discarded content (Demo 06, Demo 08). The practical rule is the same as on the CLI — commit or stash before discarding anything you might want back.

**Q3. What does "Undo Last Commit" actually do, and which Demo 08 command is it equivalent to?**
It removes the most recent commit from the branch's history but keeps all of that commit's changes in Staged Changes, ready to be re-committed or adjusted. That's the same behavior as `git reset --soft HEAD~1` from Demo 08 — not a full discard (`--hard`), and not `git commit --amend` either, since amend replaces the commit in place rather than un-committing it back to staged. Recognizing which specific Demo 08 command a GUI action maps to matters because "Undo Last Commit" sounds generic, but its actual destructiveness is precisely defined by which of the five undo commands it's really performing.

**Q4. Why does VS Code's stash vocabulary ("Git: Stash", "Apply Stash", "Pop Stash", "Drop Stash") matter as a design choice, compared to a GUI that invents its own terminology?**
It keeps the mental model transferable in both directions. Someone who learned `git stash`/`apply`/`pop`/`drop` on the CLI first (as this series teaches) can predict exactly what each Command Palette entry does without re-learning new vocabulary; someone who learns it in VS Code first has already learned the real CLI verbs, almost by accident, and won't be confused reading a colleague's terminal history later. A GUI that invents its own terminology for the same operations creates an unnecessary translation step in both directions — this is a small but genuinely useful design decision.

---

## What's Next

**Next: Demo 12c — GitLens.**
You have now run the same `ky` scenario in a dedicated client and in
the editor's native Git support. Demo 12c adds the GitLens extension on
top of this native panel — inline blame, the File Heatmap, the Commit
Graph as a workbench, and AI-assisted conflict resolution — and ends
with the promised three-way comparison of the same workflow across all
three tools.

---

## References

| Topic | Resource |
|---|---|
| Source Control overview (VS Code docs) | https://code.visualstudio.com/docs/sourcecontrol/overview |
| Staging and committing changes | https://code.visualstudio.com/docs/sourcecontrol/staging-commits |
| Git branches and worktrees in VS Code | https://code.visualstudio.com/docs/sourcecontrol/branches-worktrees |
| Quickstart: use source control in VS Code | https://code.visualstudio.com/docs/sourcecontrol/quickstart |
| VS Code release notes (check current version) | https://code.visualstudio.com/updates |
| Stack Overflow Developer Survey 2026 results (VS Code about 71%), as reported by Visual Studio Magazine | https://visualstudiomagazine.com/articles/2026/10/06/stack-overflow-2026-survey-vs-code-leads-visual-studio-takes-third.aspx |
| Stack Overflow Developer Survey 2025 — Integrated Development Environment (VS Code about 76%) | https://survey.stackoverflow.co/2025/technology |

---

## Appendix — Anki Cards

**12b-vscode-anki.csv:**

```
#deck:git-mastery-labs::Section 3 - Branching & Navigation::12b-vscode
#separator:Comma
#columns:Front,Back,Tags
"Is VS Code's Source Control panel a separate Git implementation, or does it require a real Git installation underneath it?","It requires a real Git installation on the system's PATH — VS Code's Source Control panel is a UI layer over the actual git binary, not a reimplementation of Git. This is why 'git --version' working in a terminal is a genuine prerequisite for the panel to function at all.","demo12b vscode git-dependency"
"How does VS Code's Discard Changes compare in safety to the CLI's git restore?","For a tracked file both are permanent: git restore overwrites the file with no Git object for the discarded content, and Discard Changes does the same after a confirmation dialog — the Git extension's source has no Trash step for tracked edits. Only discarded UNTRACKED files go to the Recycle Bin (Windows) or Trash (macOS/Linux), by default (setting git.discardUntrackedChangesToTrash). Do not count on the Trash to recover an edit.","demo12b vscode discard-changes restore safety"
"What does 'Undo Last Commit' in VS Code's Source Control panel actually do, and which Demo 08 command is it equivalent to?","It removes the most recent commit from branch history but keeps all of that commit's changes in Staged Changes, ready to re-commit. This is equivalent to git reset --soft HEAD~1 (Demo 08) — not a full discard, and not the same as amend, which replaces the commit in place rather than un-committing it.","demo12b vscode undo-last-commit reset-soft"
"What is VS Code's native equivalent to SourceTree's line-level staging checkboxes?","Select the changed lines in the diff editor, right-click, and choose 'Stage Selected Ranges.' Same underlying capability as SourceTree's line checkboxes (12a) — a different interaction pattern (select-then-right-click vs. checkbox-per-line) reaching the identical result, finer-grained than git add -p's hunk-level splitting.","demo12b vscode stage-selected-ranges line-staging"
"Name VS Code's four core stash-related Command Palette entries and their CLI equivalents.","Git: Stash = git stash push -m. Git: Apply Stash... = git stash apply. Git: Pop Stash... = git stash pop. Git: Drop Stash... = git stash drop. VS Code's stash vocabulary maps nearly 1:1 to the CLI verbs from Demo 09, unlike many GUI clients that invent their own terminology for the same operations.","demo12b vscode stash command-palette naming"
"Why might knowing VS Code's Source Control panel be more practically valuable on a resume than knowing a specific dedicated Git GUI client like GitHub Desktop or SourceTree?","VS Code was used by about 71% of respondents to the Stack Overflow Developer Survey 2026 (about 76% in 2025), a far larger share than any single dedicated GUI client. The skill transfers to nearly any team by default, since the editor itself is close to a de facto standard, whereas a dedicated client is a team- or person-specific preference layered on top.","demo12b vscode market-share resume-value"
"Does VS Code's Source Control panel require an extension like GitLens to function?","No — everything in this demo (staging, committing, branching, stashing, the Source Control Graph) is native, built into VS Code by default with no extension installed. GitLens (Demo 12c) adds capability on top of this foundation; it does not replace or enable functionality that wasn't already there.","demo12b vscode gitlens native-vs-extension"
"In Part 3 you stage one line and leave a TODO comment unstaged in the same file. Why commit BEFORE running Git: Stash?","Git: Stash runs git stash push, which stashes staged AND unstaged tracked changes together. Stashing first would also shelve the staged change, leave the working tree clean, and the commit would report 'nothing to commit' (verified on Git 2.56.1). Commit what is staged first, then stash what is left. Staging by line already keeps the note out of the commit — the stash only clears the working tree.","demo12b vscode walkthrough stash order"
"After completing Part 3 in VS Code, is the resulting commit any different, at the Git object level, from the one produced in SourceTree (12a)?","No — same commit content, same reachability (visible only from the practice branch, not from ky's main). The interface differs; the underlying git object graph produced is identical, which is the entire point of repeating the same scenario across tools.","demo12b vscode walkthrough reachability cross-tool"
"You stage a file in VS Code, run Git: Stash, then Git: Pop Latest Stash. Where does the file appear, and why?","Under Changes (unstaged), not Staged Changes. A plain git stash pop restores the content but not the staged state, and VS Code's Pop and Apply commands call the plain forms (none passes --index). Verified on Git 2.56.1: staged before, unstaged after, staged again with git stash pop --index. Re-stage, or commit before stashing.","demo12b vscode break-fix stash-pop-index"
"Where does VS Code show a detached HEAD, and where is its reflog?","The Command Palette entry is Git: Checkout to (Detached)... (title read from the Git extension source), equivalent to git switch --detach. The built-in Git extension has no reflog view, so you run git reflog in the terminal, or use GitLens.","demo12b detached-head reflog"
```

---

## Appendix — Quiz

**12b-vscode-quiz.md:**

````markdown
# Quiz — Demo 12b: VS Code Source Control

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 12c.

---

**Q1.** Does VS Code's Source Control panel work without Git installed
on the system?

- A) Yes, VS Code has its own built-in Git implementation
- B) No — it requires a real Git installation on PATH; the panel is a UI layer over the actual `git` binary
- C) Only on Windows
- D) Only if GitLens is also installed

<details>
<summary>Answer</summary>

**B** — VS Code's Source Control panel is not a reimplementation of
Git; it depends on a genuine local Git installation underneath it.

</details>

---

**Q2.** How does VS Code's "Discard Changes" compare in safety to the
CLI's `git restore`?

- A) Discard Changes always moves the content to the Recycle Bin/Trash
- B) `git restore` is safer because it asks for confirmation
- C) For tracked files both are permanent, but Discard Changes asks for confirmation first; only untracked files go to the Recycle Bin/Trash
- D) Discard Changes only works on staged files

<details>
<summary>Answer</summary>

**C** — read from the Git extension's source: tracked edits are
reverted after a confirmation dialog with no Trash step; untracked
files are moved to the Recycle Bin/Trash by default
(`git.discardUntrackedChangesToTrash`).

</details>

---

**Q3.** What does "Undo Last Commit" actually do?

- A) Permanently deletes the last commit and its changes
- B) Reverts the commit by creating a new commit
- C) Renames the last commit
- D) Removes the last commit from history but keeps its changes in Staged Changes

<details>
<summary>Answer</summary>

**D** — equivalent to `git reset --soft HEAD~1` from Demo 08, not a full
discard and not the same as amend.

</details>

---

**Q4.** What is VS Code's native way to stage only specific lines within
a file, rather than the whole file?

- A) Select the lines in the diff editor, right-click, choose "Stage Selected Ranges"
- B) It's not possible without GitLens
- C) Manually edit the `.git/index` file
- D) Use `git add -i` from VS Code's integrated terminal only

<details>
<summary>Answer</summary>

**A** — a native, built-in capability, verified from Microsoft's
documentation, matching SourceTree's line-checkbox granularity from 12a.

</details>

---

**Q5.** Which Command Palette entry is equivalent to `git stash pop`?

- A) `Git: Stash`
- B) `Git: Pop Stash...`
- C) `Git: Apply Stash...`
- D) `Git: Drop Stash...`

<details>
<summary>Answer</summary>

**B** — `Pop Stash` applies AND removes the stash, matching `git stash
pop`'s behavior exactly; `Apply Stash` (C) applies without removing,
matching `git stash apply`.

</details>

---

**Q6.** Does VS Code's Source Control panel require the GitLens
extension to function?

- A) Yes, GitLens is required for any Git functionality
- B) Only branch switching requires GitLens
- C) No — everything in this demo is native to a default VS Code install
- D) Only stashing requires GitLens

<details>
<summary>Answer</summary>

**C** — staging, committing, branching, stashing, and the Source
Control Graph are all built in by default. GitLens adds capability on
top of this foundation, covered in Demo 12c.

</details>

---

**Q7.** Why does VS Code's stash terminology (`Git: Stash`, `Apply
Stash`, `Pop Stash`, `Drop Stash`) matter as a design choice?

- A) It doesn't matter, all GUIs use the same terms by law
- B) It's required by the Git protocol specification
- C) These are VS Code-invented terms with no CLI equivalent
- D) It maps nearly 1:1 to the actual CLI verbs, keeping the mental model transferable between the GUI and the terminal

<details>
<summary>Answer</summary>

**D** — someone who learns the CLI verbs first (as this series teaches)
can predict exactly what each Command Palette entry does, and vice
versa — no separate vocabulary to translate between.

</details>

---

**Q8.** Roughly what share of developers report using VS Code, per the
survey data cited in this demo?

- A) About 71%
- B) About 25%
- C) About 50%
- D) About 95%

<details>
<summary>Answer</summary>

**A** — about 71% of respondents to the Stack Overflow Developer Survey
2026, as reported by Visual Studio Magazine (the 2025 survey showed about
76%). Survey figures move from year to year, so state the year.

</details>

---

**Q9.** In Part 3 you staged one line, leaving a TODO comment unstaged
in the same file. Why run `Git: Stash` AFTER the commit, not before?

- A) `Git: Stash` shelves staged changes too, so stashing first would leave nothing to commit
- B) VS Code does not allow stashing before a commit exists
- C) A stash can only be created after at least two commits
- D) There is no difference — either order gives the same result

<details>
<summary>Answer</summary>

**A** — verified on Git 2.56.1: `git stash push` takes staged and
unstaged tracked changes together, so stashing first leaves a clean
tree and `git commit` reports nothing to commit.

</details>

---

**Q10.** After completing Part 3 in VS Code, how does the resulting
Git commit compare to the one produced doing the identical scenario in
SourceTree (12a)?

- A) It's a completely different commit because a different tool made it
- B) Identical at the object level — same content, same reachability from only the practice branch
- C) VS Code commits are always larger in size
- D) SourceTree's version would be reachable from `main`; VS Code's would not

<details>
<summary>Answer</summary>

**B** — the interface differs; the Git object graph produced is
identical either way, which is the whole point of repeating the same
scenario across tools in this arc.

</details>

---

**Q11.** You stage a file, run `Git: Stash`, then `Git: Pop Latest
Stash`. Where does the file show up in the Source Control panel?

- A) Under Staged Changes, as before the stash
- B) It is missing — pop discards the content
- C) Under Changes (unstaged) — pop restores the content, not the staged state
- D) Only after a merge conflict, which is always raised

<details>
<summary>Answer</summary>

**C** — VS Code's Pop and Apply commands run the plain `git stash pop`
/ `apply`; none passes `--index`. Verified on Git 2.56.1: staged before,
unstaged after, staged again only with `git stash pop --index`.

</details>

---

**Q12.** Which VS Code command is the equivalent of `git switch --detach <ref>`?

- A) Git: Checkout to...
- B) Git: Checkout to (Detached)...
- C) Git: Create Branch From...
- D) Git: Stash

<details>
<summary>Answer</summary>

**B** — the title is read from the Git extension manifest. The plain "Checkout to..." switches to a branch.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 12c |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo before proceeding |
````