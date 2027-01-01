# Demo 12c — GitLens

> **Written against:** GitLens 18.3 (VS Code extension) on VS Code
> 1.130.0, July 2026. By 2026-10-28 GitLens was at **19.5** (released
> October 27, 2026, per GitKraken's release notes), so several details
> in this demo's first draft were stale. This pass re-checked command
> titles, shortcuts and defaults against GitLens's own source
> (`package.nls.json` and `package.json` in `gitkraken/vscode-gitlens`,
> main, 2026-10-28). On 2026-12-30 the latest release was **19.8**
> (December 15, 2026; 19.7 followed 19.6 on November 24). The 19.6 and
> 19.8 release notes were read in part (the 19.8 page only its first
> 100,000 of about 245,000 characters), but the source was not
> re-checked against either. Same text-first-with-placeholders approach as
> 12a/12b.
>
> **Version currency note:** GitLens ships fast: 19.0 (August 12, 2026)
> made the Commit Graph "the home of GitLens," 19.2 (September 15)
> retired the Home view it replaced, and 19.4 (October 15) changed which
> Commit Graph features need an account — public and local repositories
> no longer do; private repositories get a 3-day preview. Expect the
> sidebar to look different from Part 1's diagram. The mapping to Git
> concepts (blame, graph, stash) is what to take away, not the pixel
> layout.
>
> **Resolved since the first draft:** the older "GitLens: Toggle Commit
> Graph" command no longer exists in the current source — only "Show
> Commit Graph" (plus "Show Commit Graph in Editor" and "Show Commit
> Graph View"). Which release removed it is still not pinned down.

## Overview

GitLens does not replace anything from Demo 12b — it adds capability on
top of VS Code's native Source Control panel. Everything from 12b still
works exactly the same; GitLens layers blame annotations, a full commit
graph workbench, and AI-assisted features over it.

**Deliberate scoping note:** GitLens 18.x is large — Commit Graph,
Compose, Review, Resolve, Worktrees, Visual History, Treemaps, Launchpad,
an Agent Kanban board. Covering all of it would need its own multi-demo
series. This demo covers the core of what changes your daily workflow
— blame, the File Heatmap, the Commit Graph, Commit Composer, and
AI-assisted conflict resolution — and deliberately leaves the rest
unexplored rather than shallow-covering everything.

**Why GitLens earns its own demo despite being "just a plugin":**
installed tens of millions of times as a VS Code extension, genuinely
open source (unlike GitKraken Desktop, its sibling product), and its
feature depth now rivals or exceeds a standalone Git GUI client — the
same reasoning that justified splitting Demo 12 into three in the
first place.

**What this demo covers:**

- Inline blame annotations — understanding *why* code looks the way it
  does before you change it, not just what changed
- The File Heatmap — spotting recently-changed vs. stable code at a
  glance, without opening blame or history at all
- The Commit Graph — GitLens's own description: "your central
  development workbench," not just a prettier history view
- Commit Composer — organizing working changes into logical commits,
  with or without AI assistance
- AI-assisted conflict resolution — how it actually works (per-file,
  reviewable, not a blind auto-merge) — described accurately even though
  our scenario doesn't produce a real conflict to walk through
- The exact same real scenario from 12a/12b, now with GitLens's added
  context layered on top
- **Part 4 — the cross-tool comparison**: having now done the identical
  scenario in SourceTree, VS Code, and GitLens, a step-by-step experience
  table and a high-level feature comparison across all three

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demos 12a and 12b complete | This demo assumes you've done the same scenario twice already | You can compare SourceTree's and VS Code's staging UI from memory |
| VS Code installed | Same install as 12b | — |
| GitLens extension installed | Free, open source, install from the VS Code Extensions view | Search "GitLens" in Extensions, confirm publisher is GitKraken |
| (Optional) An AI provider connected | Only needed for the AI-assisted features — GitLens itself has no built-in AI; it connects to OpenAI, Gemini, Claude, Azure, Mistral, Ollama, or your own API key | Not required to follow this demo's core content |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Inline blame (Ctrl+Shift+G B / Cmd+Alt+G B) | File Blame annotates every line in the gutter; Current Line Blame (on by default) shows author, date, and commit message at the end of the active line — the "why" behind code, not just its current content |
| Status bar blame | The same information for the current line, always visible, no toggle needed |
| File Heatmap | Color-coded recency indicator in the gutter — visually distinguishes old, stable code from recently-changed code without opening blame or history |
| Commit Graph | GitLens's own description: a full development workbench — commits, branches, working changes, worktrees, upstream state, and coding-agent activity in one connected view, not just a prettier `git log --graph` |
| GitLens's own Stashes view | A dedicated sidebar list of stashes, alongside Branches, Remotes, Tags, Worktrees, Contributors — one click apart instead of separate panels |
| Commit Composer | Organizes working changes into logical commits — works with or without a connected AI provider |
| AI-assisted conflict resolution ("Resolve with AI") | Processes every conflicted file in parallel, proposes a reviewable diff with reasoning per file, leaves low-confidence resolutions marked "Needs Review" rather than silently applying everything |

---

## Directory Structure

```
12c-gitlens/
└── README.md    # this file — Anki deck and quiz are embedded below as appendices
```

> No scaffolded repo — reuses the same `sindresorhus/ky` clone from
> 12a/12b.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at 12b.*

1. Is VS Code's Discard Changes on a tracked file as permanent as the
   CLI's `git restore`?
2. What does "Undo Last Commit" in VS Code's Source Control panel keep,
   and which Demo 08 command is it equivalent to?
3. Does VS Code's Source Control panel require GitLens to function?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** For a tracked file, yes. Discard Changes asks for confirmation
first, then reverts the edit with no Trash step, and `git restore`
creates no recoverable Git object either. Only discarded *untracked*
files go to the Recycle Bin/Trash, by default.

**2.** It keeps the commit's changes in Staged Changes rather than
discarding them — equivalent to `git reset --soft HEAD~1` from Demo 08,
not a full discard and not the same as amend.

**3.** No — everything in 12b (staging, committing, branching,
stashing, the Source Control Graph) is native to a default VS Code
install. GitLens adds capability on top of that foundation.

</details>

---

## Part 1 — Orienting: What GitLens Adds, Not What It Replaces

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WHAT'S NATIVE (12b) vs. WHAT GITLENS ADDS (12c)                         │
│                                                                          │
│  Native VS Code:                    GitLens adds:                        │
│  ─────────────────                  ──────────────                       │
│  Changes / Staged Changes           Inline blame per line                │
│  + / – staging icons                 Status bar blame                    │
│  Stage Selected Ranges               File Heatmap (gutter recency)       │
│  Source Control Graph                Commit Graph (full workbench —      │
│  Git: Stash / Apply / Pop            worktrees, WIP, upstream state,     │
│  Status bar branch indicator         coding-agent activity, all in one)  │
│                                      Its own Stashes/Branches/Tags/      │
│                                       Worktrees/Contributors views       │
│                                      AI: Commit Composer, Resolve        │
│                                       Conflicts with AI (BYO provider)   │
└──────────────────────────────────────────────────────────────────────────┘
```

> **Note on this diagram's currency:** this reflects GitLens 18.3's
> sidebar organization. GitLens 19.0 made the Commit Graph the sidebar's
> lead view rather than one of several peer views — the concepts on the
> right are still accurate; their exact arrangement in the sidebar has
> likely shifted since. Confirm against your installed version.

`[SCREENSHOT PLACEHOLDER 1: VS Code with GitLens installed, showing the
GitLens icon in the Activity Bar alongside the native Source Control
icon — annotate that these are two separate entry points, native vs.
extension.]`

---

## Part 2 — Feature Walkthroughs

### Inline blame — understanding *why*, not just *what*

```
NAME
  File Blame — inline authorship annotations

WHY
  Demo 07 taught git log -S/-G for forensic searches from the terminal.
  Inline blame answers a narrower, more immediate version of the same
  question while you're already looking at a line of code: who wrote
  this, when, and what did they say about it — without leaving the file.

MENU PATH (checked against GitLens's source, 2026-10-28)
  Toggle:          Ctrl+Shift+G B (Win/Linux) / Cmd+Alt+G B (Mac), the
                    default "chorded" keymap. Alt+B works only if you
                    set gitlens.keymap to "alternate"
  Command Palette: "GitLens: Toggle File Blame"
  Always-on:       Current Line Blame (end of the line your cursor is
                    on) and status bar blame are on by default; no
                    toggle needed

WHAT IT DOES
  File Blame annotates every line of the file in the gutter. Current
  Line Blame shows commit, author, and date at the end of the active
  line (customizable and themable). Hovering shows a richer popup: full
  commit message, linked issues/PRs, and quick actions (compare,
  explore history, open on remote).
```

> **Black-box command:** `git blame <file>` is the CLI behind this
> feature: for each line of a file it prints the commit, author, and
> date that last changed it. The series does not teach it (Demo 07
> covers `git log` filters; `git blame` is parked as Backlog L-08 in
> Section 13.1), so this demo only names it.

`[SCREENSHOT PLACEHOLDER 2: A source file with inline blame annotations
visible at the end of several lines, showing author names and relative
dates.]`

> **Compare to Demo 07's `git log -S`:** blame answers "who touched
> this exact line and when" instantly, in place. `git log -S "text"`
> (Demo 07) is still the better tool for a different question — "which
> commit changed how many times this string appears anywhere in the
> file," across the whole history, not just the current line's origin.

---

### The File Heatmap — recency at a glance, no toggle needed

```
NAME
  File Heatmap

WHY
  Blame tells you who wrote a line and when, but you have to actually
  read the annotation. The Heatmap answers a faster, coarser version of
  the same underlying question — "is this code old and stable, or was
  it just touched?" — as an instant visual signal in the gutter, before
  you've read a single word.

MENU PATH (verified against GitKraken's own documentation)
  Toggle:          Command Palette → "GitLens: Toggle File Heatmap"
  Settings:        GitLens settings → Heatmap (colors, and whether the
                    toggle applies per file or to the whole window —
                    gitlens.heatmap.toggleMode, default per file)

WHAT IT DOES
  Colors the gutter next to each line on a heat scale — "hot" (recent)
  colors for recently-changed lines, fading toward "cold" (neutral) for
  lines that haven't changed in a long time. It's a summary signal, not
  a replacement for blame: the Heatmap tells you WHERE to look; inline
  blame and `git log -S` (Demo 07) tell you WHY once you're looking there.

WHEN THIS MATTERS
  Scanning an unfamiliar file before making a change: a wall of "cold"
  gutter color with one "hot" line immediately tells you where the
  recent, possibly-still-settling activity is — worth a second look
  before you build on top of it.
```

`[SCREENSHOT PLACEHOLDER 3: A source file with the Heatmap enabled,
showing a gradient of gutter colors from recently-changed ("hot") lines
to long-stable ("cold") lines within the same file.]`

---

### The Commit Graph — a workbench, not just a history view

```
NAME
  Commit Graph

WHY
  Demo 07 and Demo 10 both used `git log --graph --all` to see commit
  and branch relationships as text. GitLens's own description of this
  view is deliberate: "your central development workbench" — it's not
  positioned as a prettier log, but as a place where you act on what
  you see, not just observe it.

MENU PATH
  Command Palette → "GitLens: Show Commit Graph" (also "Show Commit
  Graph in Editor" and "Show Commit Graph View")

  Version-history note: an older "GitLens: Toggle Commit Graph" command
  existed in earlier releases and is gone from the current source. If
  you still see it on an old install, use it; on a current one use
  "Show Commit Graph". Since 19.4 the graph needs no account on public
  and local repositories; private repositories get a 3-day preview
  (GitKraken's 19.4 release notes) — check current terms.

WHAT IT DOES
  Shows commits, branches, working changes, worktrees, upstream state,
  and (per GitLens's own description) coding-agent activity together in
  one connected, interactive view — not a static picture, a workbench
  you click into.
```

`[SCREENSHOT PLACEHOLDER 4: The Commit Graph view open, showing ky's
real branch/commit topology with the practice branch visible alongside
main.]`

> **Compare to `git log --graph --all` (Demo 07, Demo 10):** the
> underlying reachability picture is identical — this is still the same
> "which commits are reachable from which refs" concept. The Commit
> Graph's real value-add is that it's clickable and actionable, not that
> it shows different information than the CLI does.

---

### Commit Composer — organizing working changes into logical commits

```
NAME
  Commit Composer

WHY
  Demo 06 teaches that one commit should represent one coherent change
  — but in practice, working changes often accumulate messily across a
  session before you sit down to commit. Commit Composer's job is
  turning that mess into properly-separated commits, matching the same
  discipline Demo 06 and 12a/12b's stash-the-unrelated-note step both
  already taught, just applied after the fact instead of prevented
  during editing.

MENU PATH (title checked against GitLens's source, 2026-10-28)
  Command Palette → "GitLens: Compose Commits..." (the command title in
  the current source; also offered from the Commit Graph and the Source
  Control view's menus). "Recompose Commits..." does the same for
  commits you already made

WHAT IT DOES
  Presents all current working changes and lets you group hunks/files
  into separate logical commits, reorder them, and write a message for
  each — either manually, or by asking a connected AI provider to
  propose a grouping and draft messages, which you then review and
  adjust before anything is actually committed.

WHAT IT DOES NOT DO
  It doesn't commit anything automatically without your review — same
  "reviewable proposal, not blind automation" pattern as AI-assisted
  conflict resolution below. Without an AI provider connected, Commit
  Composer still works as a manual grouping tool; the AI layer is
  optional, not a hard requirement for the feature to function.
```

`[SCREENSHOT PLACEHOLDER 4b: The Commit Composer view showing several
working changes grouped into two proposed commits, each with its own
draft message, awaiting review before committing.]`

> **Compare to 12a/12b's stash-the-unrelated-note step:** in the Part 3
> walkthrough, you prevented the mixing problem by stashing the
> exploratory comment before it could get committed. Commit Composer
> solves the same underlying problem — don't let unrelated changes end
> up in one commit — but retroactively, after several changes have
> already piled up, rather than by stashing as you go.

---

### AI-assisted conflict resolution — described accurately, not hands-on

Our practice scenario doesn't naturally produce a merge conflict, so
this is covered conceptually here, verified against GitKraken's own
description of the feature — full hands-on conflict resolution is
Demo 14's subject.

```
NAME
  Resolve Conflicts with AI

WHY
  Traditional conflict resolution is serial: open a file, read the
  markers, decide, repeat for every conflicted file. This feature
  processes every conflicted file in parallel instead.

ENTRY POINTS (verified against GitKraken's own release notes)
  Command Palette → "GitLens: Resolve Conflicts..." (its title in the
  current source; the feature is described by GitKraken as resolving
  conflicts with AI)
  — or — the Resolve action on the working-changes (WIP) details header
  — or — Commit Graph context menus / WIP row buttons
  — or — a per-file "Resolve Conflict with AI" action in sidebar views

WHAT IT ACTUALLY DOES (this matters — it is not a blind auto-merge)
  Proposes a resolution for every conflicted file simultaneously.
  Presents each as a reviewable diff, with an explanation of the AI's
  reasoning. You can refine the whole run with an additional prompt, or
  give feedback on a single file to re-resolve just that one. Files the
  system isn't confident about are marked "Needs Review" and remain
  conflicted until a human decides — nothing is silently applied without
  review.
```

`[SCREENSHOT PLACEHOLDER 5: The AI conflict resolution review panel, if
you have this available — showing a proposed resolution as a diff with
a reasoning explanation alongside it. If unavailable without an AI
provider connected, a placeholder description is fine here.]`

> **The design choice worth noticing:** per-file review with a "Needs
> Review" fallback, rather than one big "resolve everything" button, is
> a deliberate trust-building constraint — it keeps a human reviewing
> code instead of untangling every conflict marker by hand, without
> removing the human from the decision entirely. The same
> reviewable-proposal pattern shows up in Commit Composer's AI mode
> above — neither feature commits or resolves anything without you
> seeing and confirming it first.

---

### Detached HEAD and the reflog — what GitLens adds

```
NAME
  Checkout Commit... / Switch to Tag... and Incoming Activity

WHY
  Demos 10–11: look at a tag or commit without moving a branch, and see
  where HEAD has been.

MENU PATH (command titles read from GitLens 19.5 source, not driven)
  Check out:  Commit Graph or Commits view → right-click a commit →
              "Checkout Commit..."; right-click a tag → "Switch to
              Tag..." (the titles are the commands
              `gitlens.graph.switchToCommit` and
              `gitlens.graph.switchToTag`; the right-click placement is
              assumed from the command names)
  Reflog:     Repositories view → "Incoming Activity" (labeled
              "experimental"), built from the reflog. It is off by
              default: setting
              `gitlens.views.repositories.showIncomingActivity`

MAPS TO
  Checkout Commit...  = git switch --detach <commit> (Demo 11)
  Switch to Tag...    = git switch --detach <tag>
  Incoming Activity   = a view over git reflog (Demo 09)
```

> **Label:** checked against `gitkraken/vscode-gitlens` at 19.5.0 on
> 2026-10-29. "Experimental" and the off-by-default setting can change
> between releases. Confirm in your own copy.

---

## Part 3 — Walkthrough: The Same Real Change, with GitLens's Context Layered On

> **On verification for this Part specifically:** the repository facts
> below were checked by cloning `sindresorhus/ky` on 2026-10-28 (tag
> `v2.2.0`), and the Git behavior in the Observation blocks was replayed
> on Git 2.56.1 with the CLI equivalent of each step. The GUI clicks
> themselves were not driven — there is no GUI in the verification
> environment — so menu paths come from GitKraken's documentation and
> GitLens's source, as in Part 2. The new function is a short
> `instanceof` check modeled on the file's own guards; it was not
> compiled (no package-registry access in the verification environment),
> so run the project's own type-check if you want that confirmed.

**Same scenario as 12a/12b** (practice from tag `v2.2.0`): clone
`sindresorhus/ky`, branch from the tag, add the missing
`isSchemaValidationError` type guard, stage it by line, commit, stash
an unrelated TODO note, pop it, and review history. Staging and
committing use the same native VS Code mechanics as 12b (GitLens does
not replace those); what is different this time is the context
available while you work. 12a's Part 3 explains the repository facts.

### Step 1 — Clone and orient with blame and the Heatmap turned on

> **Already did 12a or 12b?** Reuse the `ky` clone and skim the clone
> step; the scenario is the same, on purpose.

Clone `ky` as in 12a/12b. Open `source/utils/type-guards.ts`. Toggle
File Blame (Ctrl+Shift+G B / Cmd+Alt+G B) and the File Heatmap before
making any change.

```
COMPARE: unlike 12a/12b, you can now see exactly who wrote each existing
guard and when (blame), and at a glance whether this file has been
recently active or long-stable (Heatmap) — real context Demo 07's
`git log -S` could also give you, just requiring a separate command
rather than being already visible in place.
```

`[SCREENSHOT PLACEHOLDER 6: type-guards.ts with blame annotations and
Heatmap gutter coloring both on, showing the existing
isHTTPError/isNetworkError/isTimeoutError guards with their real
authorship info and recency coloring visible.]`

### Step 2 — Create the practice branch, from the tag

Same as 12b: Command Palette → "Git: Create Branch From..." →
`practice/is-schema-validation-error` → choose `v2.2.0`.

### Step 3 — Add the guard, using blame to confirm the pattern

Add the same `isSchemaValidationError` guard as in 12a's Step 4 (an
import, and an `export function` after the last guard). Use the inline
blame on the neighboring guards to confirm you are matching the
existing pattern, not just guessing from the code alone.

### Step 4 — Export it, stage by line (native VS Code mechanics)

Add `isSchemaValidationError` to the export block in `source/index.ts`
with the TODO note directly beneath it, as in 12b's Step 5. Stage all
of `type-guards.ts`; in the diff view select only the export line,
right-click, Stage Selected Ranges. GitLens does not change this
mechanic; it is still native VS Code underneath.

> **Observation (CLI replay, Git 2.56.1):** both edits sit in one hunk,
> with no unchanged line between them. `git add -p source/index.ts`
> offers `[y,n,q,a,d,e,p,P,?]` — no `s`, as in Demo 06 — so on the CLI
> the route is `e` (hand-edit the hunk). Git 2.43.0 showed fewer keys.
> With `type-guards.ts` staged
> as a whole and only the export line staged in `index.ts`,
> `git status -s` reads `"M " source/utils/type-guards.ts` and
> `"MM" source/index.ts`.

### Step 5 — Commit

Same as 12b — message box, Ctrl+Enter/Cmd+Enter. (Optionally, open
Compose Commits instead if you want to see the grouping UI, even though
there is only one logical change to commit here.)

### Step 6 — Stash the leftover note (GitLens's own Stashes view)

```
Open GitLens's sidebar → Stashes → (or Command Palette → Git: Stash,
same command as 12b)
```

```
COMPARE: same underlying `git stash push` either way — GitLens's
Stashes view is a persistent list (like SourceTree's, 12a), rather than
needing the Command Palette each time. Same reasoning as 12a/12b for
the order: commit what is staged first, then stash what is left.
```

> **Observation (CLI replay, Git 2.56.1):** after the commit, the stash
> holds only the TODO line (`git show stash@{0} --stat` lists
> `source/index.ts | 1 +`) and the working tree is clean. Had you
> stashed *before* committing, `git stash push` would have taken the
> staged changes too: `git status -s` prints nothing, `git commit`
> reports `nothing to commit, working tree clean`, and a later
> `git stash pop` brings both edits back **unstaged**.

> **GitLens extra:** its source also defines "Stash Changes..." (pick
> files) and "Stash Unstaged Changes..." commands. Titles read from
> `package.nls.json`; their exact behavior was not replayed here.

### Step 7 — Pop the stash

Same command as 12b, or via GitLens's Stashes view directly. The TODO
line returns as an unstaged edit.

### Step 8 — Review in the Commit Graph

```
COMPARE: same reachability picture as every prior review step (Demo 10)
— now in the workbench view instead of the plain graph, with the
ability to click directly into any commit for its full context.
```

`[SCREENSHOT PLACEHOLDER 7: Commit Graph showing the new commit on the
practice branch, with blame and commit details visible for the changed
lines.]`

### Step 10 (optional) — Visit a detached HEAD and come back

Check out the tag `v2.2.0` from the Commit Graph, look around, make no
commit, and return to `practice/is-schema-validation-error`. Use the checkout
action described in the section "Detached HEAD and the reflog"; if GitLens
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

## Part 4 — Cross-Tool Comparison: The Same Workflow, Three Interfaces

Having now done the identical scenario in all three tools, this section
reflects on the actual differences — not a fourth walkthrough.

### Part 4a — Step-by-step experience comparison

| Step | SourceTree (12a) | VS Code (12b) | GitLens (12c) |
|---|---|---|---|
| Clone | Dialog-based, own window | Command Palette → paste URL | Same as VS Code — no GitLens-specific difference |
| Orient via history | Separate History tab | Source Control Graph, inline in the editor | Commit Graph — the same view, now positioned as an interactive workbench with click-through actions |
| Create branch | Repository menu dialog | Status bar click, one menu | Same as VS Code — GitLens adds a Branches sidebar view as an alternative entry point |
| Understand existing code before editing | No built-in equivalent — would need History + manual correlation | No built-in equivalent | Inline blame + File Heatmap, visible without leaving the file — the clearest differentiator of the three |
| Stage by line | Checkboxes in the diff margin | Select lines + right-click "Stage Selected Ranges" | Identical to VS Code — no GitLens-specific mechanic |
| Commit | Toolbar button + message field | Message box + checkmark/Ctrl+Enter | Same as VS Code, plus optional AI-assisted Commit Composer |
| Stash (after the commit) | Dedicated Stashes sidebar section | Command Palette only (no persistent panel without an extension) | Dedicated Stashes sidebar section, same persistent-list convenience as SourceTree |
| Review result | History view | Source Control Graph | Commit Graph, with blame and per-commit detail one click away |

**The clearest pattern:** SourceTree and GitLens both give stashes a
persistent, always-visible home; plain VS Code (without GitLens) makes
you reach for the Command Palette every time. Blame and the Heatmap
together are GitLens's most distinctive addition — nothing in 12a or
native 12b puts authorship or recency context inline while you're
editing.

### Part 4b — High-level feature and data comparison

| Dimension | SourceTree | VS Code (native) | GitLens |
|---|---|---|---|
| Open source | No (proprietary, free) | Yes | Yes (the extension; some features need a GitKraken account or plan — see the 19.4 note) |
| Platform support | Windows, macOS (no official Linux) | Windows, macOS, Linux | Same as VS Code (it's an extension) |
| Requires a separate app | Yes | No — built into the editor | No — extension inside VS Code |
| Stash model | Multi-entry, named, persistent panel | Multi-entry via Command Palette only | Multi-entry, named, persistent panel |
| Finest staging granularity | Line | Line ("Stage Selected Ranges") | Same as VS Code |
| Inline blame while editing | No | No | Yes |
| Recency-at-a-glance (heatmap) | No | No | Yes |
| Visual commit graph | Yes (History view) | Yes (Source Control Graph) | Yes (Commit Graph — described as a full workbench) |
| Native AI features | None found in this demo's sources | Copilot commit messages, Code Review | Commit Composer, AI conflict resolution (BYO provider) |
| Release cadence (context for how fast this table can go stale) | Not re-checked | Frequent: version 1.145.0 on `main` by late October 2026, fifteen minors after 1.130.0 in July | Eight minors (19.0 to 19.8) between August 12 and December 15, 2026 |
| Best-fit team profile | Already-Atlassian shops (Jira/Confluence/Bitbucket) | Almost anyone — closest to a default | Teams wanting deep in-editor context without leaving VS Code |

**No single "winner" — that's the actual takeaway.** Each tool's
strengths line up with a different real situation: SourceTree for teams
already inside the Atlassian ecosystem, plain VS Code as the safe
default nearly everyone already has, GitLens layered on for teams who
want blame/history context without ever leaving the editor. None of
this changes the underlying Git model from Demos 06–11 — it changes how
much friction stands between you and using it.

---

## What You Learned

- ✅ Distinguished what's native to VS Code (12b) from what GitLens adds
  on top, without conflating the two
- ✅ Used inline blame and the File Heatmap together to understand
  authorship and recency of unfamiliar code before editing it
- ✅ Confirmed the Commit Graph shows identical reachability information
  to `git log --graph --all`, just presented as an interactive workbench
- ✅ Used Commit Composer to understand how GitLens handles grouping
  working changes into logical commits, with or without AI assistance
- ✅ Described accurately (without a live conflict to walk through) how
  AI-assisted conflict resolution actually behaves — per-file, reviewable,
  with an explicit "Needs Review" fallback rather than a blind auto-merge
- ✅ Completed the identical `sindresorhus/ky` scenario a third time and
  confirmed, via Part 4's direct comparison, that all three tools in
  this arc (12a/12b/12c) produce the same underlying Git result
- ✅ Saw, in this demo's own header, claims about a fast-moving tool
  go stale (default shortcut, a removed command, a renamed composer)
  and why re-checking against the tool's own source or live changelog
  beats trusting any single earlier pass

---

## Key Takeaways

1. **GitLens adds capability on top of VS Code's native Source Control panel — it does not replace anything from Demo 12b.** Staging, committing, and basic stashing all work identically with or without GitLens installed; understanding what's native first (12b) makes clear what GitLens is actually contributing.

2. **Inline blame and the File Heatmap are GitLens's clearest, most distinctive additions across all three tools in this arc.** Neither SourceTree nor native VS Code puts authorship or recency context directly in the editor while you're working — GitLens does, verified via its default-enabled File Blame annotations, status bar blame, and gutter heatmap.

3. **The Commit Graph is positioned, by GitLens's own description, as a workbench, not just a prettier history view.** The underlying reachability information is identical to `git log --graph --all` (Demo 07, Demo 10) — the difference is that it's a place to act, not just observe.

4. **Commit Composer and AI-assisted conflict resolution share the same design principle: propose, don't auto-apply.** Both present reviewable output — grouped commits with draft messages, or per-file conflict resolutions — that you confirm before anything actually happens. Neither removes you from the decision.

5. **Stashing has a dedicated, persistent sidebar panel in both SourceTree (12a) and GitLens (12c), but not in plain VS Code (12b) without it.** This is a concrete, verified example of what "GitLens adds convenience, not new capability" actually looks like in practice — the underlying `git stash` operations are identical either way.

6. **GitLens ships fast enough that even a careful earlier pass goes stale: re-check shortcuts and command names against the tool itself.** This demo's first draft named Alt+B as the blame toggle (it is not the default — the default is a chord, and Alt+B needs `gitlens.keymap` set to `alternate`), a "Toggle Commit Graph" command (gone from the current source; use "Show Commit Graph"), and an "Open Commit Composer" command (its title is "Compose Commits..."). Treat any specific menu path or shortcut as something to confirm in your installed version's changelog or Keyboard Shortcuts page.

7. **None of the three tools change the underlying Git model from Demos 06–11 — they change friction, not correctness.** The same commit, the same branch, the same reachability picture exists regardless of which interface performed the operation. This is the throughline across all of Demo 12.

---

## GUI-to-CLI Command Reference

| GitLens action | Equivalent CLI command | Covered in |
|---|---|---|
| Toggle File Blame (Ctrl+Shift+G B / Cmd+Alt+G B) | `git blame <file>` (black box here; Backlog L-08) and, for a different question, `git log -S` | Demo 07 (`log -S` only) |
| Toggle File Heatmap | No direct CLI equivalent taught in this series — closest is scanning `git log --format=%ad` per line, which blame/heatmap replace visually | Demo 07 (concept only) |
| Show Commit Graph | `git log --graph --all` | Demo 07, Demo 10 |
| Stashes sidebar → Stash | `git stash push -m "<message>"` | Demo 09 |
| Stashes sidebar → Apply/Pop | `git stash apply` / `git stash pop` | Demo 09 |
| Commit Composer | `git commit` (with optional squash/reorganize before committing) | Demo 06 |
| Resolve Conflicts... (AI) | Manual conflict marker resolution, `git merge --continue` | Forward reference, Demo 14 |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Blame annotations don't appear | GitLens extension isn't installed, or annotations were toggled off | Confirm GitLens is installed (Extensions view, publisher: GitKraken); toggle with Ctrl+Shift+G B / Cmd+Alt+G B, or Command Palette → "GitLens: Toggle File Blame" |
| Heatmap gutter coloring doesn't appear | Heatmap toggled off, or the file has too little history for a meaningful gradient | Toggle via Command Palette → "GitLens: Toggle File Heatmap"; a brand-new file with one commit will show uniform coloring by design |
| Blame shows a stale commit after a pull/switch done outside VS Code | A known, documented GitLens behavior (per its own release notes) where blame can lag until the file is reopened | Reopen the file, or reload the VS Code window |
| "GitLens: Toggle Commit Graph" doesn't appear in the Command Palette | That older command is gone from the current source; "GitLens: Show Commit Graph" replaces it (the exact release could not be pinned down) | Use "GitLens: Show Commit Graph"; check your installed version's changelog if you need the exact release |
| AI features (Commit Composer, Resolve with AI) are greyed out or unavailable | No AI provider connected — GitLens has no built-in AI of its own | Connect a provider (OpenAI, Gemini, Claude, Azure, Mistral, Ollama, or your own API key) in GitLens settings, or use the non-AI manual mode for Commit Composer |
| Confused about whether a feature is native VS Code or GitLens-specific | Easy to lose track once both are installed together | Refer back to Part 1's comparison, or temporarily disable the GitLens extension to see what disappears |

---

## Break-Fix Scenario

Same GUI-diagnostic principle as 12a/12b — no terminal error text here;
diagnose from what GitLens's own panels and behavior show you.

### Scenario — "Blame says the wrong person wrote this, and the Heatmap looks wrong too"

**Setup (do this yourself, on a disposable practice repo — not `ky`):**

1. Make a commit on a branch, with blame/Heatmap visible on the changed file.
2. Outside of VS Code entirely — from a separate terminal — run a
   `git pull` or `git switch` that changes the same file's content
   (e.g., switch to a branch with a different version of the file, or
   pull a fetch that updates it).
3. Switch back to VS Code without closing or reopening the file tab,
   and look at the blame annotations and Heatmap coloring again.

**What you'll see:** blame and/or Heatmap may still show the *previous*
state — authorship or recency information that no longer matches what
`git log` would tell you from the terminal right now.

**Diagnose using only what GitLens's panel shows you** before reading on.

<details>
<summary>Reveal diagnosis and fix</summary>

**What's actually happening:** this is a documented GitLens behavior
(already noted in this demo's Troubleshooting table) — blame and
Heatmap annotations are computed against the file's state as VS Code
last knew it, and can lag when the underlying Git state changes from
outside the editor (a terminal command, another tool, a background
fetch) without the file being reopened. GitLens isn't wrong about what
it computed — it's stale, computed against information that's since
changed underneath it.

**The fix:** reopen the file, or reload the VS Code window (Command
Palette → "Developer: Reload Window"). This forces GitLens to
re-read the current Git state rather than trusting its last-known view.

**Why this belongs in a GUI-specific Break-Fix:** this is the GUI
analogue of a stale cache — there's no error dialog, just information
that looks completely normal and is simply wrong. The diagnostic skill
here is the same one Demo 07's forensic commands build for the CLI:
never trust a summary view over the actual current state without
confirming it, especially right after an out-of-band change.

</details>

---

## Interview Prep

**Q1. A teammate asks: "Do I need GitLens, or is VS Code's built-in Git support enough?" How would you answer based on this demo?**
It depends on what they actually do daily, not a blanket yes or no. Everything from Demo 12b — staging, committing, branching, basic stashing, a visual commit graph — is already native and free in VS Code with no extension. GitLens's real additions are inline blame and the File Heatmap (seeing authorship and recency context without leaving the file), a more actionable Commit Graph workbench, and AI-assisted features for commit organization and conflict resolution. Someone who rarely needs to understand *why* old code looks the way it does might genuinely not need it; someone who frequently investigates unfamiliar code or resolves conflicts across many files would get real, measurable value from it. It's additive, not a replacement decision.

**Q2. Why does GitLens's "Resolve Conflicts with AI" mark some files as "Needs Review" instead of just resolving everything automatically?**
Per GitKraken's own description of the feature, this is a deliberate trust-building design choice, not a technical limitation being papered over. Automatically applying every AI-proposed resolution without review would remove the developer from a decision that genuinely requires judgment — conflicts often encode a real disagreement about intent, not just competing text. By presenting every resolution as a reviewable diff with reasoning, and explicitly flagging low-confidence cases as still-conflicted, the feature keeps a human reviewing outcomes rather than either manually untangling every marker (the old way) or blindly trusting an automated merge (a much riskier way). Commit Composer's AI mode follows the identical pattern — propose, then let the human confirm. The goal, in GitKraken's own framing, is removing tedious work without removing judgment.

**Q3. Across all three tools you've now used (SourceTree, VS Code, GitLens), what's actually different, and what's actually the same?**
What's the same, always: the underlying Git model — every commit, branch, stash entry, and reachability relationship exists identically regardless of which tool created it, because all three are ultimately calling the same `git` operations underneath. What differs is friction and context: SourceTree and GitLens both give stashes a persistent visual home that plain VS Code doesn't; GitLens uniquely puts authorship and recency context inline while editing; SourceTree runs as a separate application while VS Code and GitLens live inside the editor already open all day. None of these differences change what a commit *is* — they change how much effort it takes to work with one.

**Q4. If you were choosing a Git GUI setup for a new team from scratch today, based on everything in Demos 12a–12c, what would you actually recommend, and why?**
VS Code's native Source Control panel as the baseline, given that about 71% of respondents to the Stack Overflow Developer Survey 2026 reported using it (about 76% in 2025) makes it the safest default that new hires are most likely to already know. Whether to add GitLens on top depends on the team's actual pain points — teams that frequently investigate unfamiliar code or juggle conflict-heavy branches would get real value from inline blame, the Heatmap, and AI-assisted resolution; a small team with simple, low-conflict workflows might not need the extra layer. SourceTree would only make sense if the team is already committed to the Atlassian ecosystem (Jira/Confluence/Bitbucket) — its value is ecosystem fit, not superior Git functionality, verified from the actual feature comparison in Part 4. The honest answer is "it depends on what you're already using and how much conflict-heavy work you do" — not a single universally correct choice.

**Q5. This demo's first draft got several GitLens details wrong or stale — the blame shortcut, a removed command, a renamed composer. Why does that matter beyond this one demo?**
Because it is a concrete case of a general risk with fast-shipping tools: a specific shortcut, command name, or "this is the default" claim can be wrong or go stale within weeks, and a prior verification pass does not protect you. GitLens went from 18.3 to 19.8 in about five months, with the Commit Graph becoming the home view (19.0), the Home view retired (19.2), and account rules changing (19.4). The practical lesson: for any fast-moving tool, confirm a menu path or shortcut against the tool's own source, Keyboard Shortcuts page, or changelog before relying on it, and say so when something could not be confirmed.

---

## What's Next

**Section 3 is complete.** The Section 3 milestone (Cold Recall, Hands-On
Practical, Command Quiz, Pass Criteria across Demos 10–12c) comes
before Section 4 begins; its starting material is the Demo 10–11
content moved out of the Section 2 milestone, which now covers Demos
06–09 only.

**Next: Section 4 — merging and conflict resolution, starting with
Demo 13.** Demo 12c's AI-assisted conflict resolution preview becomes
fully hands-on for the first time in Demo 14, alongside the CLI
mechanics.

---

## References

| Topic | Resource |
|---|---|
| GitLens core features (GitKraken help) | https://help.gitkraken.com/gitlens/gitlens-features/ |
| GitLens release notes (current) | https://help.gitkraken.com/gitlens/gitlens-release-notes-current/ — check this directly for your installed version before relying on any specific menu path or command name in this demo |
| GitLens 18.2 — AI-powered conflict resolution | https://www.gitkraken.com/blog/gitlens-18-2-ai-powered-merge-conflict-resolution-for-vs-code |
| GitLens on Open VSX (open source, install stats) | https://open-vsx.org/extension/eamodio/gitlens |
| GitLens release history (GitHub) | https://github.com/gitkraken/vscode-gitlens/releases |

---

## Appendix — Anki Cards

**12c-gitlens-anki.csv:**

```
#deck:git-mastery-labs::Section 3 - Branching & Navigation::12c-gitlens
#separator:Comma
#columns:Front,Back,Tags
"Does GitLens replace any of VS Code's native Source Control functionality from Demo 12b?","No — everything from 12b (staging, committing, branching, basic stashing) works identically with or without GitLens installed. GitLens adds capability on top: inline blame, the File Heatmap, a more actionable Commit Graph, Commit Composer, its own persistent Stashes/Branches/Tags/Worktrees views, and AI-assisted features. It's additive, not a replacement.","demo12c gitlens native-vs-extension"
"What is GitLens's most distinctive addition compared to both SourceTree (12a) and native VS Code (12b)?","Inline blame annotations and the File Heatmap together — showing author, date, commit message, and recency directly in the editor while you work. Neither SourceTree's History view nor VS Code's native Source Control panel puts this context in place like this; both require switching to a separate view to get similar information.","demo12c gitlens blame heatmap distinctive-feature"
"What does the File Heatmap show, and how is it different from inline blame?","The Heatmap colors the gutter on a heat scale — recently-changed lines are 'hot,' long-stable lines fade toward 'cold' — as an instant visual scan signal. It's coarser than blame: the Heatmap tells you WHERE to look for recent activity; inline blame and git log -S (Demo 07) tell you WHY once you're looking there.","demo12c gitlens heatmap blame comparison"
"What does Commit Composer do, and does it require a connected AI provider?","It organizes working changes into separate logical commits, letting you group hunks/files and write a message for each. It works manually without any AI provider connected; an AI provider is optional and, if connected, can propose a grouping and draft messages for you to review before anything is committed — it never commits automatically without review.","demo12c gitlens commit-composer ai-optional"
"How does GitLens's AI-assisted conflict resolution actually work, and why does it mark some files 'Needs Review' instead of resolving everything automatically?","It processes every conflicted file in parallel, proposing a resolution for each as a reviewable diff with an explanation of the AI's reasoning. Low-confidence resolutions are marked 'Needs Review' and remain conflicted until a human decides. This is a deliberate design choice, per GitKraken's own description, to keep a developer reviewing outcomes rather than either manually untangling every conflict or blindly trusting a fully automated merge — the same propose-then-confirm pattern Commit Composer uses.","demo12c gitlens ai-conflict-resolution needs-review"
"What does GitLens's Commit Graph show that git log --graph --all (Demo 07, Demo 10) doesn't?","The underlying reachability information is identical — same commits, same branch relationships. What's different is that the Commit Graph is described by GitLens itself as a workbench: an interactive, clickable view where you can act directly on commits, branches, working changes, worktrees, and upstream state, not just observe a static picture.","demo12c gitlens commit-graph workbench"
"Does GitLens have its own built-in AI, or does it depend on something else for AI features?","GitLens has no built-in AI of its own — AI features (Commit Composer's auto-composition, Resolve Conflicts with AI) require a connected AI provider: OpenAI, Google Gemini, Claude, Azure, Mistral, Ollama, or the user's own API key. Non-AI manual use of features like Commit Composer works without any provider connected.","demo12c gitlens ai-provider byo"
"Which two of the three tools covered in Demos 12a-12c give stashes a persistent, always-visible sidebar panel, and which one doesn't?","SourceTree (12a) and GitLens (12c) both have a dedicated Stashes sidebar section. Plain VS Code without GitLens (12b) only exposes stash operations through the Command Palette — no persistent panel. The underlying git stash operations are identical in all three; only the visibility/convenience differs.","demo12c gitlens stash comparison sourcetree vscode"
"Is GitLens open source? How does this compare to GitKraken Desktop, made by the same company?","Yes, GitLens is genuinely open source, unlike GitKraken Desktop (its sibling product from the same company), which is proprietary/freemium. This is a meaningful distinction worth knowing when evaluating GitKraken's product family — 'from the same company' does not mean 'the same licensing model.'","demo12c gitlens open-source gitkraken-desktop licensing"
"Across SourceTree, VS Code, and GitLens, what stays constant regardless of which tool performs a Git operation?","The underlying Git model — every commit, branch, stash entry, and reachability relationship is identical regardless of interface, because all three ultimately call the same git operations underneath. What differs between the tools is friction and available context (e.g., inline blame, the Heatmap), not what a commit or branch actually is.","demo12c gitlens cross-tool underlying-model"
"Is Alt+B the default shortcut for GitLens's blame toggle, and which command name opens the Commit Graph?","No. By default (the chorded keymap) the toggle is Ctrl+Shift+G B on Windows/Linux and Cmd+Alt+G B on Mac; Alt+B works only if gitlens.keymap is set to alternate. Open the graph with GitLens: Show Commit Graph — the older Toggle Commit Graph command is gone from the current source (checked 2026-10-28). Re-check shortcuts and command names against your installed version.","demo12c gitlens version-currency shortcuts commit-graph"
"In this demo's Break-Fix scenario, why can GitLens's blame and Heatmap show stale information after a Git change made outside VS Code?","GitLens computes blame and Heatmap annotations against the file's state as VS Code last knew it. If the underlying Git state changes from outside the editor (a terminal git pull or switch) without the file being reopened, the annotations can lag behind the real current state — not because GitLens is wrong, but because it's showing a cached view. Reopening the file or reloading the VS Code window forces a re-read.","demo12c gitlens break-fix stale-blame cache"
"Where does GitLens show a detached HEAD, and where is its reflog?","GitLens 19.5 offers Checkout Commit... and Switch to Tag... (read from source). Its reflog view is the experimental Incoming Activity node in the Repositories view, off by default via gitlens.views.repositories.showIncomingActivity.","demo12c detached-head reflog"
```

---

## Appendix — Quiz

**12c-gitlens-quiz.md:**

````markdown
# Quiz — Demo 12c: GitLens

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 3 milestone.

---

**Q1.** Does GitLens replace VS Code's native staging, committing, and
branching functionality from Demo 12b?

- A) No — everything from 12b works identically with or without GitLens; it adds capability on top
- B) Yes, GitLens is a full replacement for native Source Control
- C) GitLens replaces staging only
- D) GitLens replaces branching only

<details>
<summary>Answer</summary>

**A** — GitLens is additive. Native staging, committing, branching, and
basic stashing are unaffected by whether GitLens is installed.

</details>

---

**Q2.** What does the File Heatmap show, and how is it different from
inline blame?

- A) They show identical information in a different color
- B) The Heatmap only works on files with no commit history
- C) The Heatmap gives a coarse, at-a-glance recency signal in the gutter; blame gives specific author/date/message detail per line
- D) Blame is a GitLens feature; the Heatmap is native to VS Code

<details>
<summary>Answer</summary>

**C** — the Heatmap tells you WHERE to look (recent vs. stable code);
inline blame and `git log -S` (Demo 07) tell you WHY once you're
looking there.

</details>

---

**Q3.** Does Commit Composer require a connected AI provider to function?

- A) Yes, it is unusable without one
- B) Only the commit message field requires AI
- C) It requires a paid GitKraken subscription regardless of AI provider
- D) No — it works manually for grouping changes into commits; an AI provider is optional and only assists with proposing groupings and messages

<details>
<summary>Answer</summary>

**D** — Commit Composer's core grouping function works without any AI
provider connected. AI assistance is an optional layer on top, and even
then, nothing commits without your review.

</details>

---

**Q4.** How does GitLens's "Resolve Conflicts with AI" actually handle
low-confidence resolutions?

- A) It applies them anyway, silently
- B) It marks them "Needs Review" and leaves them conflicted until a human decides
- C) It deletes the conflicting file
- D) It refuses to process the entire conflict set if any file is low-confidence

<details>
<summary>Answer</summary>

**B** — verified from GitKraken's own release notes: every file gets a
reviewable diff with reasoning, and low-confidence resolutions
explicitly remain conflicted rather than being silently applied.

</details>

---

**Q5.** What does the Commit Graph show that `git log --graph --all`
doesn't?

- A) The same reachability information — the difference is that it's an interactive workbench you act on, not just observe
- B) Completely different, GitLens-exclusive commit data
- C) It only shows the current branch, unlike `--all`
- D) It requires a paid subscription to view any commits

<details>
<summary>Answer</summary>

**A** — the underlying reachability picture is identical to Demo 07/10's
CLI-based view; GitLens's own description positions the Commit Graph as
a workbench specifically because it's clickable and actionable.

</details>

---

**Q6.** Does GitLens include its own built-in AI model?

- A) Yes, fully self-contained
- B) Only for conflict resolution, not commit messages
- C) Only on the paid tier
- D) No — AI features require connecting an external provider (OpenAI, Gemini, Claude, Azure, Mistral, Ollama, or your own API key)

<details>
<summary>Answer</summary>

**D** — GitLens has no built-in AI of its own; all AI-assisted features
are BYO-provider. Non-AI manual features work without any provider
connected.

</details>

---

**Q7.** Which two of the three tools in this arc give stashes a
persistent, always-visible sidebar panel?

- A) SourceTree and VS Code (native)
- B) SourceTree and GitLens
- C) VS Code (native) and GitLens
- D) All three have identical stash UI

<details>
<summary>Answer</summary>

**B** — SourceTree (12a) and GitLens (12c) both have a dedicated
Stashes sidebar section. Native VS Code without GitLens (12b) only
exposes stash commands through the Command Palette.

</details>

---

**Q8.** Is GitLens open source, and how does this compare to GitKraken
Desktop from the same company?

- A) Neither is open source
- B) Both are open source
- C) GitLens is open source; GitKraken Desktop is proprietary/freemium
- D) GitKraken Desktop is open source; GitLens is proprietary

<details>
<summary>Answer</summary>

**C** — a meaningful distinction even within the same company's product
family; "made by the same vendor" doesn't imply the same license.

</details>

---

**Q9.** Which statement about GitLens's blame shortcut and Commit Graph
command is correct for a current install?

- A) By default blame toggles with a chord (Ctrl+Shift+G B, Cmd+Alt+G B), and the graph opens with "GitLens: Show Commit Graph"; "Toggle Commit Graph" is gone
- B) Alt+B is always the default blame toggle
- C) "GitLens: Toggle Commit Graph" is the only command that opens the graph
- D) GitLens has no keyboard shortcuts at all

<details>
<summary>Answer</summary>

**A** — checked against GitLens's source on 2026-10-28: the default
keymap is chorded, Alt+B needs `gitlens.keymap` set to `alternate`, and
only "Show Commit Graph" (and its editor/view variants) exists.
Re-check against your installed version.

</details>

---

**Q10.** Across all three tools covered in Demos 12a–12c, what stays
constant regardless of which one performs an operation?

- A) The keyboard shortcuts
- B) The visual layout
- C) Nothing — each tool produces genuinely different Git data
- D) The underlying Git model — commits, branches, and reachability are identical no matter which interface created them

<details>
<summary>Answer</summary>

**D** — all three tools ultimately call the same `git` operations
underneath. What differs is friction and available context, not what a
commit or branch actually is.

</details>

---

**Q11.** Where does GitLens 19.5 show reflog-backed activity?

- A) In the Commit Graph, always on
- B) In the Repositories view as the experimental "Incoming Activity" node, off by default
- C) In File Blame annotations
- D) Nowhere — GitLens has no reflog-based view

<details>
<summary>Answer</summary>

**B** — read from source; check your installed version, since experimental features change.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (11/11) | Import the Anki cards and move to the Section 3 milestone document |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo before proceeding |
````