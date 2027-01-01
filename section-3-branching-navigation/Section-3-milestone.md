# Section 3 Milestone — Branching & Navigation Fluency Gate
## Branches, HEAD and the Three GUI Clients (Demos 10–12c)

> **This is not a demo. It is a gate.**
>
> Git 2.56.1 is the series version: run `git --version` before you start.
>
> Complete this after finishing Demo 12c and before starting Section 4.
> Close your notes. Work from memory. The goal is not to check whether
> you remember facts — it is to confirm you can use this knowledge under
> pressure, without looking anything up.
>
> Section 4 (merging, conflict resolution, rebasing) builds directly on
> this section. A merge combines two lines of history, so "reachable",
> "merge-base" and "which branch am I on" must already be automatic. A
> conflict is the same divergence made visible, and every recovery move
> in Section 4 (undoing a merge, finding a commit a rebase left behind)
> uses the reflog and detached-HEAD ideas tested here. If branches as
> pointers, HEAD, or switching with uncommitted work are shaky, every
> Section 4 concept will need that foundation re-explained underneath
> it. Do not move forward until you pass.
>
> This gate covers **Demos 10–12c**, plus an optional block on Demo 11b.
> Nothing here asks where a menu item is: GUI menus change within weeks,
> the concepts do not.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

---

**Block A — Branches and Reachability (Demo 10)**

1. What is a Git branch, mechanically? What exactly happens on disk
   when you run `git branch <name>` — and what does NOT happen?

2. What does it mean for a commit to be "reachable" from a ref? Is this
   a property stored on the commit itself?

3. What does `git merge-base <ref1> <ref2>` return? What happens if the
   two refs share no common ancestor at all — is that an error?

4. `git branch --merged` and `git branch --no-merged` — relative to
   what are these computed? Does the same command give the same answer
   run from two different branches?

5. A branch was force-deleted with `git branch -D` before being merged.
   From Demo 10's perspective, what happened to its commit objects and
   to the ref graph?

---

**Block B — HEAD and Detached HEAD (Demo 11)**

6. While attached to a branch, you make a commit. Which file changes:
   `.git/HEAD`, or the branch's own ref file? Explain why.

7. While in detached HEAD, you make a commit. Which file changes this
   time, and why is it different from Q6?

8. What is the actual difference between `git checkout <hash>` and `git
   switch --detach <hash>`? Do they reach different states?

9. You commit while detached, then run `git switch main` without saving
   the work to a branch first. Does Git block the switch? What exactly
   does it print, and is the commit actually lost?

10. What is the safer pattern for keeping detached-HEAD commits, and why
    does it produce no warning at all compared to the after-the-fact
    recovery pattern?

---

**Block C — Switching Safely and Detached HEAD (Demos 10, 11, 12a–12c)**

11. You have an uncommitted edit and run `git switch other`. When does
    the edit come along, and when is the switch refused? Is anything
    ever lost?

12. In the shared `sindresorhus/ky` walkthrough you stage the export
    line, leave an adjacent TODO note unstaged, and later stash the
    note. Why must the commit come before the stash?

13. You pop a stash that held a staged change with a plain `git stash
    pop` (the Pop Stash button in all three tools). Is the change still
    staged? What restores that state?

14. All three tools can check out a tag or commit. What Git state does
    that put you in, where do you look to find a commit you left behind
    there, and which of the three clients has a built-in view for it?

---

**Block D — SourceTree and VS Code (Demos 12a, 12b)**

15. Is SourceTree open source? Is VS Code? What is the practical
    difference between "free to use" and "open source", and which tool
    in this pair is free but not open source?

16. How does SourceTree's stash model compare to VS Code's native stash
    handling, in terms of visibility and convenience, not underlying
    capability?

17. What can both SourceTree's Changes view and VS Code's diff editor do
    that plain `git add -p` (Demo 06) cannot do as precisely?

18. A teammate says VS Code's "Discard Changes" is a safe undo that goes
    to the Trash. For a modified tracked file, what is actually true?
    How does it compare with `git restore`?

19. What does VS Code's "Undo Last Commit" actually do, and which
    specific Demo 08 command is it equivalent to? Name one command it is
    NOT equivalent to, and why the distinction matters.

---

**Block E — GitLens and the Cross-Tool Comparison (Demo 12c)**

20. Does GitLens replace any native VS Code Source Control functionality
    from Demo 12b? What are its two most distinctive additions across
    the three GUI tools in this section?

21. What does the File Heatmap show, and how is it different in purpose
    from inline blame? Which question does each answer?

22. What does Commit Composer actually do, and does it require a
    connected AI provider to function at all?

23. How does GitLens's AI-assisted conflict resolution work?
    Specifically: is every proposed resolution applied automatically?

24. Is GitLens open source? Is GitKraken Desktop (made by the same
    company)? Why does this distinction matter when evaluating a
    vendor's product family?

25. Across SourceTree, VS Code and GitLens, what stays constant
    regardless of which tool performs an operation, and what actually
    differs? Name one thing the Git CLI shows that SourceTree has no
    built-in view for, and one thing true of two of the three tools but
    not all three.

**Block F — Ref commands (Demo 11b, optional; not counted in the pass mark)**

26. You are on `main`. What does `git symbolic-ref -q HEAD` print, and
    what happens to its output and exit status once HEAD is detached?
    What does the same command do without `-q`?

27. You run `git pack-refs --all`. What happens to the files under
    `.git/refs/heads/` and `.git/refs/tags/`? Does `git rev-parse
    feature` still work, and where is the value now? What happens to a
    branch you create afterwards?

28. `git show-ref` and `git for-each-ref` both list refs. Which one can
    print each ref's object type, and with which option?

**Check your answers.** Reveal the answer key only after writing all 25
(and 26–28 if you did Block F).

<details>
<summary>Answer key — reveal after attempting all 25</summary>

**1.** A branch is a small file — about 41 bytes — under
`.git/refs/heads/` holding a single commit hash. `git branch <name>`
writes ONE new file containing the current HEAD's hash. What does NOT
happen: nothing is copied or duplicated; HEAD does not move; the current
branch does not change.

**2.** A commit is reachable from a ref if you can start at that ref
and walk backward through parent pointers to it. It is NOT a label
stored on the commit — one commit can be reachable from many refs at
once (anything before a divergence point), or from none.

**3.** The most recent commit reachable from BOTH refs — their common
ancestor, where they diverged. If the histories share no ancestor (e.g.
two orphan branches) it prints nothing and exits 1 — a valid outcome,
not an error.

**4.** Both are computed relative to the CURRENT branch (`HEAD`), not a
fixed reference like `main`. Run from two different branches the same
command can give different answers (for example, with `main` and `feature`
diverged, `git branch --no-merged` lists `feature` from `main`, and `main`
from `feature`).

**5.** Deleting the branch removed only its ref file. The commit, tree
and blob objects are untouched (`git cat-file -t` still says `commit`).
No remaining ref's walk arrives at the commit, so it disappears from
`git log --all` though nothing was destroyed. HEAD's reflog keeps
referencing it, so it also survives `gc --prune=now` until the reflog
entry expires (30 days for unreachable entries).

**6.** The branch's own ref file changes; `.git/HEAD` still says `ref:
refs/heads/<branch>`. HEAD only has to name WHICH branch you are on; the
branch file tracks the current commit.

**7.** `.git/HEAD` itself changes to the new commit hash (it holds a raw
40-character hash). There is no branch in play to absorb the
change, so HEAD must hold the commit directly.

**8.** Both reach the identical detached-HEAD state. The difference is
the message: `git checkout <hash>` prints the long `You are in 'detached
HEAD' state` advisory every time it detaches (until
`advice.detachedHead` is false), while `git switch --detach <hash>`
states the intent in the flag and prints only `HEAD is now at <hash>
<subject>`.

**9.** No — it is a warning, not a refusal. Git prints `Warning: you
are leaving 1 commit behind, not connected to any of your branches:`
(wrapped over two lines on Git 2.56.1), the abandoned commit, and a
`git branch <new-branch-name> <hash>` suggestion, then completes the
switch. The commit is not lost: it is a real object recoverable by that
hash or `git reflog`, and HEAD's reflog keeps it through
`gc --prune=now` for about 30 days.

**10.** Create a branch (`git switch -c <name>`) WHILE STILL DETACHED,
before switching away. It prints just `Switched to a new branch
'<name>'` — no warning — because nothing is ever left unreachable. The
after-the-fact pattern also works but depends on reading and acting on
the warning.

**11.** The edit travels with you when the target branch has the same
content for the files you changed, because nothing needs overwriting. If
the target branch has different content for a file you edited, Git
refuses (`Your local changes ... would be overwritten by checkout`) and
nothing is lost; commit or stash first (Demo 10). `git switch --merge`
carries the edit and merges it into the new branch; if that conflicts,
Git 2.56.1 also saves your edit as a stash entry (`autostash while
switching to ...`), which Git 2.43.0 does not.

**12.** `git stash push` shelves staged AND unstaged tracked changes
together. Stashing first would take the staged export line too, leaving
nothing to commit. Commit the staged line, then stash the leftover note.

**13.** No: a plain pop restores the content as an unstaged change
(`M ` becomes ` M`). `git stash pop --index` restores the staged state
too (Demo 09).

**14.** Detached HEAD (`git switch --detach` underneath). Look in `git
reflog`: it records `checkout: moving from ... to ...` and any commit
made while detached. VS Code's built-in Git support has no reflog view.
GitLens has an experimental, off-by-default "Incoming Activity" view.
For SourceTree no built-in view was found. Those details were read from
source or published notes, not driven, so a terminal `git reflog` is the
dependable answer.

**15.** SourceTree: free but NOT open source (Atlassian, proprietary
license). VS Code: open source. "Free to use" only means no cost; "open
source" means the source code itself is publicly licensed and available.
SourceTree is the free-but-not-open-source one of the pair.

**16.** SourceTree has a dedicated, persistent, always-visible Stashes
sidebar section listing every stash by name. VS Code's native stash
support (without GitLens) is reached through the Command Palette, with
no persistent panel. Underlying capability (multi-entry, named stashes)
is the same in both; visibility and convenience differ.

**17.** Both can stage or discard individual LINES within a diff hunk
directly (SourceTree via line checkboxes, VS Code via "Stage Selected
Ranges" after selecting lines) without needing the hunk pre-split. `git
add -p` works at the hunk level and can only split further when
unchanged lines separate the edits; with adjacent edits (as in the `ky`
scenario) it offers no `s`. Both GUI tools' line-level granularity is
strictly finer.

**18.** Discard Changes on a tracked file is permanent: VS Code shows a
confirmation dialog and the edit does not go to the Trash (only
untracked files do; checked in VS Code's source). It is closer to `git
restore` than to undo: neither leaves a Git object for the discarded
edit, so it is gone from Git's perspective. The dialog is the only
safety net.

**19.** It removes the last commit from branch history but keeps all
its changes in Staged Changes, ready to re-commit: equivalent to `git
reset --soft HEAD~1` (Demo 08). It is NOT equivalent to `git commit
--amend`, since amend replaces the commit in place (new hash, same
position) rather than un-committing it back to staged content.

**20.** No: everything from Demo 12b (staging, committing, branching,
basic stashing, the Source Control Graph) works with or without GitLens
installed; it is purely additive. Its two most distinctive additions in
this section's comparison are inline blame (authorship shown in the
editor) and the File Heatmap (recency at a glance); neither SourceTree's
History view nor native VS Code provides either in place.

**21.** The Heatmap colors the gutter on a heat scale: recently changed
lines "hot", long-stable lines fading toward "cold". It answers "WHERE
should I look?" Inline blame (and `git log -S`, Demo 07) answers "WHY
does this line look the way it does?" once you are already looking
there. The Heatmap is coarse and fast; blame is specific and detailed.

**22.** Commit Composer organizes working changes into separate logical
commits, grouping hunks or files and drafting a message for each. It
works manually without any AI provider. An AI provider is optional: if
connected, it can propose a grouping and draft messages, but nothing
commits without your review either way.

**23.** It processes every conflicted file in PARALLEL and proposes a
resolution for each as a reviewable diff with an explanation of the
AI's reasoning. No, not every resolution is applied automatically:
low-confidence resolutions are marked "Needs Review" and stay conflicted
until a human decides. This is the same propose-then-confirm pattern
Commit Composer's AI mode uses.

**24.** GitLens: open source. GitKraken Desktop (same company):
proprietary/freemium, NOT open source. "Made by the same vendor" does
not imply the same licensing model: evaluating a product family means
checking each product's actual license.

**25.** Constant: the underlying Git model. Every commit, branch, stash
entry and reachability relationship is identical regardless of which
tool performed the operation, because all three call the same `git`
operations. What differs: friction and available context, such as
whether stashes get a persistent panel, whether blame and the Heatmap
are visible inline, and how many clicks stand between you and an
action. SourceTree has no built-in reflog view (published sources; read, not
driven), so recovering a lost commit means `git reflog` in a terminal.
Shared but not universal: SourceTree and GitLens both give stashes a
persistent sidebar panel; plain VS Code does not. (Any other correctly
reasoned example from Part 4 of Demo 12c is also acceptable.)

**26.** On `main` it prints `refs/heads/main` and exits 0. Detached, `-q`
makes it print nothing and exit 1, a silent test for "am I on a branch?".
Without `-q` it prints `fatal: ref HEAD is not a symbolic ref` and exits
128. (Replayed on 2.56.1.)

**27.** The loose files are removed (the `heads` and `tags` folders end
up empty) and every ref moves into `.git/packed-refs`, one line each
under a header line. `git rev-parse feature` still resolves, because Git
reads the loose file first and `packed-refs` second. `.git/HEAD` is not
touched. A branch created afterwards is a loose file again. (Replayed on
2.56.1.)

**28.** `git for-each-ref`, with `--format`: for example
`git for-each-ref --format='%(refname) %(objecttype)'` prints
`refs/heads/main commit`. `git show-ref` prints only the hash and the
ref name. (Replayed on 2.56.1.)

</details>

---

## Part 2 — Hands-On Practical

**Do this from memory. No notes. No demo READMEs open.**

You have 60 minutes: about 40 for the terminal stages, 20 for the GUI
checklist.

---

### Task

Work in a temporary folder inside this document's folder, so nothing is
left behind. Open a terminal there and run:

```bash
mkdir practical-tmp && cd practical-tmp && git init -q -b main
```

Your global name and email (Demo 01) are used for the commits. Create
`a.txt`, `b.txt` and `c.txt`, and make one initial commit. By the end you must
have done all eight terminal stages below, in order, and then the GUI
checklist. Use `git switch -c` or `git checkout -b` for branches.

1. **Diverge.** Create `feature`, change only `a.txt`, commit. Return to
   `main`, change only `b.txt`, commit.
2. **Divergence point.** Find the commit where the branches split with
   `git merge-base main feature` (do not read the log).
3. **Relative to HEAD.** Run `git branch --no-merged` from `main`, then
   from `feature`. Explain why the answers differ.
4. **Carried or refused.** On `main`, edit `c.txt` (a file both branches
   share) and `git switch feature`: the edit should come along. Return,
   undo it, then edit `a.txt` and try again: the switch should be
   refused. Fix it with a stash, then bring the work back.
5. **Detach and save.** Detach at the divergence commit with `git switch
   --detach <hash>`, confirm `cat .git/HEAD` shows a raw hash, commit,
   and save the work with `git switch -c rescue` BEFORE switching away.
6. **Staged state through a stash.** Stage a change to `b.txt`, `git
   stash`, then a plain `git stash pop`; note the state. Repeat with
   `git stash pop --index`.
7. **Leave work behind, then recover it.** Detach again, commit, then
   `git switch main` WITHOUT saving. Read the warning, find the commit in
   `git reflog`, and recover it with `git branch recovered <hash>`.
8. **Reachability check.** Show that `git branch --contains <hash>` lists
   `recovered` for the commit from stage 7 and lists no other branch.

### Commands you are expected to use (in some order)

```
git init -b main        (already run in the setup above)
git add / git commit
git switch -c / git switch / git switch --detach
git merge-base
git branch --merged / --no-merged / --contains
git stash / git stash pop / git stash pop --index
git reflog
git branch <name> <hash>
cat .git/HEAD
```

### Verification checklist

```bash
# 2. merge-base prints exactly the shared commit
git merge-base main feature     # Expect: the initial commit's hash

# 3. --no-merged is relative to HEAD
git switch main && git branch --no-merged       # Expect: feature
git switch feature && git branch --no-merged    # Expect: main

# 4. Carried or refused
git status --short              # Expect after 1st switch: " M c.txt"
git switch feature              # Expect (a.txt edited): "error: Your local
                                # changes ... would be overwritten by
                                # checkout", exit 1, still on main

# 5. Detach, then save before leaving
cat .git/HEAD                   # Expect: a raw 40-character hash
git switch -c rescue            # Expect: only "Switched to a new branch
                                # 'rescue'" (no warning)

# 6. Staged state through a stash
git status --short              # Expect after plain pop:  " M b.txt"
                                # Expect after pop --index: "M  b.txt"

# 7. Left behind, then recovered
git switch main                 # Expect: "Warning: you are leaving 1
                                # commit behind, not connected to" (the
                                # line wraps), then your commit's hash
git reflog | head -3            # Expect: a "commit: <your message>" entry
git log --oneline -1 recovered  # Expect: the abandoned commit

# 8. Only the new branch reaches it
git branch --contains <hash>    # Expect: recovered
```

**What a correct run shows** (Git 2.56.1; your hashes will differ):
`merge-base` returned the
initial commit; `--no-merged` listed `feature` from `main` and `main`
from `feature`; the `c.txt` edit came along (`M	c.txt`, then ` M c.txt`)
while the `a.txt` edit stopped the switch with the "would be
overwritten" error and left the working tree on `main` with ` M a.txt`;
after `git switch --detach`, `cat .git/HEAD` printed a 40-character
hash and `git switch -c rescue` printed only `Switched to a new branch
'rescue'`; a plain pop left ` M b.txt` and `pop --index` left `M  b.txt`;
leaving a detached commit printed `Warning: you are leaving 1 commit
behind, not connected to any of your branches:`, the reflog showed
`commit: abandoned`, and `git branch recovered <hash>` made it
reachable again.

### GUI checklist

This part is a self-verification checklist: perform each action in a
real GUI tool (SourceTree, VS Code or GitLens; using two is recommended)
and confirm the state with your own eyes. Work on a second throwaway
repository, `practical-tmp/gui-lab` (create it with `git init -b main` and
one commit; `git tag v0` gives you a tag to check out), not one you care
about. Being unable to find the menu path
without looking it up is a failed check: note it and move on.

- [ ] **Branch:** create a new branch with the GUI (not the CLI) and
      switch to it. Confirm it appears in the branch list.
- [ ] **Two edits in one file:** make one change you intend to commit
      and one you do not (an exploratory note on the next line).
- [ ] **Stage by line:** stage ONLY the intended change, using
      line-level staging (checkboxes or "Stage Selected Ranges"), and
      confirm the Staged/Changes split shows just that line.
- [ ] **Commit first:** commit the staged change and confirm it appears
      in the history view on your new branch and NOT on the branch you
      started from.
- [ ] **Then stash:** stash the leftover note with a message, and
      confirm it appears in a stash list.
- [ ] **Pop the stash:** bring the note back and confirm the stash is
      gone and the note is an unstaged change.
- [ ] **Detach and return:** check out a tag or older commit in the
      GUI, confirm the tool shows you are not on a branch, make no
      commit, and return to your branch.
- [ ] **(If using GitLens) Toggle blame or the Heatmap** on the edited
      file and identify old versus recently touched lines without any
      CLI command.

### Clean up

When you have finished and passed (or stopped), remove the temporary
folder. It holds only the two throwaway repositories; every Git command
above is local to them, so no Git setting was changed.

```bash
cd .. && rm -rf practical-tmp
```

```
# .gitignore entry for this document's folder
practical-tmp/
```

The GUI tools remember repositories you opened. Remove `gui-lab` from
each tool's recent or bookmark list too, so it does not point at a folder
that no longer exists.

### If you get stuck

Note exactly where you got stuck and which command or menu you could
not recall. Stages 1, 2, 3, 8 → Demo 10 (`merge-base`, `--no-merged`,
`--contains`). Stage 4 → Demo 10 ("Common question") and Demo 11. Stages
5, 7 → Demo 11 (detached HEAD, the leaving warning, reflog recovery).
Stage 6 → Demo 09 (`stash pop --index`). GUI checklist → the Part 2
walkthrough of Demo 12a, 12b or 12c for your tool. Do not look it up
mid-practical: mark it, finish what you can, then look it up after the
timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> Some questions revisit a Cold Recall topic from a different angle;
> together, the two sections cover more ground than either would alone.

---

**Q1.** What does `git branch <name>` actually do to the repository?

- A) Copies all tracked files into a new directory
- B) Writes one new file under `.git/refs/heads/` containing the current
  HEAD's commit hash
- C) Creates a new commit representing the branch point
- D) Switches the working directory to a new state

<details>
<summary>Answer</summary>

**B** — a branch is one small ref file; nothing is copied and HEAD does
not move (Demo 10).

</details>

---

**Q2.** `git branch --contains <hash>` is run for a commit that sits
before any branch divergence. What does it list?

- A) Every branch whose history includes that commit, potentially
  several
- B) Only the branch you're currently on
- C) Nothing: `--contains` only works on tip commits
- D) Only branches that have never been merged

<details>
<summary>Answer</summary>

**A** — a commit before any divergence is reachable from every branch
descending from it.

</details>

---

**Q3.** `git switch --detach <hash>` is run, then a commit is made. What
does `cat .git/HEAD` show?

- A) `ref: refs/heads/main`
- B) An empty file
- C) The raw 40-character hash of the new commit
- D) `ref: refs/heads/detached`

<details>
<summary>Answer</summary>

**C** — with no branch in play, `.git/HEAD` holds a commit hash
directly.

</details>

---

**Q4.** After committing in detached HEAD and switching away without
saving to a branch, is the abandoned commit protected from `git gc
--prune=now`?

- A) No: detached commits are deleted immediately on switch
- B) It is kept forever regardless of GC settings
- C) It is converted into a stash entry automatically
- D) Yes: HEAD's reflog references it, so it survives `--prune=now`
  until that reflog entry expires (`gc.reflogExpireUnreachable`, 30
  days); after that `gc.pruneExpire` (2 weeks) applies as for any
  unreferenced object

<details>
<summary>Answer</summary>

**D** — after `git switch main` and `git gc
--prune=now`, `git cat-file -t` on the abandoned commit still prints
`commit`.

</details>

---

**Q5.** `main` and `feature` hold identical content for `config.txt` but
different content for `app.js`. You are on `main` with an uncommitted
edit. Which statement is correct?

- A) `git switch feature` always refuses while any uncommitted edit
  exists
- B) A `config.txt` edit comes along; an `app.js` edit makes the switch
  refuse
- C) Git silently discards edits to files that differ between the
  branches
- D) Both edits come along and Git merges them into `feature`'s `app.js`

<details>
<summary>Answer</summary>

**B** — Git refuses only when carrying the edit would overwrite
different content. Nothing is discarded silently (Demo 10).

</details>

---

**Q6.** You stage a modified file, stash it, and run a plain `git stash
pop`. Where is the file?

- A) Staged, exactly as before
- B) Gone, because pop discards the staged content
- C) Modified but unstaged; `--index` would have kept it staged
- D) Only restored if the stash is applied twice

<details>
<summary>Answer</summary>

**C** — `M ` becomes ` M`. All three GUI Pop
Stash buttons behave like the plain pop.

</details>

---

**Q7.** In VS Code you click Discard Changes on a modified, tracked file
and confirm the dialog. What is true?

- A) The old version goes to the Trash and can be restored from there
- B) The edit is gone for good, like `git restore`; only untracked files
  go to the Trash
- C) The edit is stashed automatically
- D) Git records it in the reflog

<details>
<summary>Answer</summary>

**B** — tracked edits are not recoverable (checked in VS Code's source).
The reflog records ref movements, not working-tree edits.

</details>

---

**Q8.** Which statement about the three GUI clients and detached HEAD is
best supported by what Demos 12a–12c checked?

- A) All three have a built-in reflog window
- B) Detached HEAD cannot be reached from a GUI
- C) GitLens's reflog view is on by default and stable
- D) Each can check out a tag or commit, and `git reflog` in a terminal
  works whichever client you use

<details>
<summary>Answer</summary>

**D** — the GUI details were read from source or notes, not driven;
GitLens's view is experimental and off by default, so the terminal is
the dependable route.

</details>

---

**Q9.** Is SourceTree open source?

- A) Yes, fully
- B) No: free to use, but proprietary
- C) Only on Windows
- D) It was open source but became proprietary in 2026

<details>
<summary>Answer</summary>

**B** — an Atlassian product; free and proprietary are independent
properties.

</details>

---

**Q10.** What is VS Code's native way to stage only specific lines
within a file?

- A) Select the lines in the diff editor, right-click, choose "Stage
  Selected Ranges"
- B) It's not possible without GitLens
- C) Manually edit `.git/index`
- D) Use `git add -i` from the integrated terminal only

<details>
<summary>Answer</summary>

**A** — native and built in, matching SourceTree's line-checkbox
granularity from 12a.

</details>

---

**Q11.** What does the File Heatmap show, and how is it different from
inline blame?

- A) They show identical information in a different color
- B) The Heatmap gives a coarse, at-a-glance recency signal in the
  gutter; blame gives specific author, date and message detail per line
- C) The Heatmap only works on files with no commit history
- D) Blame is a GitLens feature; the Heatmap is native to VS Code

<details>
<summary>Answer</summary>

**B** — the Heatmap tells you WHERE to look; blame and `git log -S`
(Demo 07) tell you WHY once you are looking there.

</details>

---

**Q12.** Does Commit Composer require a connected AI provider to
function?

- A) Yes, it is unusable without one
- B) Only the commit message field requires AI
- C) No: it works manually for grouping changes into commits; an AI
  provider is optional and only assists with proposing groupings and
  messages
- D) It requires a paid subscription regardless of AI provider

<details>
<summary>Answer</summary>

**C** — the core grouping function works with no AI provider; AI is an
optional layer, and even then nothing commits without review.

</details>

---

**Q13.** How does GitLens's "Resolve Conflicts with AI" handle
low-confidence resolutions?

- A) It marks them "Needs Review" and leaves them conflicted until a
  human decides
- B) It applies them anyway, silently
- C) It deletes the conflicting file
- D) It refuses to process the entire conflict set if any file is
  low-confidence

<details>
<summary>Answer</summary>

**A** — every file gets a reviewable diff with reasoning; low-confidence
resolutions explicitly remain conflicted.

</details>

---

**Q14.** Which two of SourceTree, VS Code (native) and GitLens give
stashes a persistent, always-visible sidebar panel?

- A) SourceTree and VS Code (native)
- B) VS Code (native) and GitLens
- C) SourceTree and GitLens
- D) All three, identically

<details>
<summary>Answer</summary>

**C** — plain VS Code without GitLens exposes stash only through the
Command Palette, with no persistent panel.

</details>

---

**Q15.** In the shared `ky` walkthrough you stage the export line and
leave an adjacent TODO note unstaged. What is the right order, and why?

- A) Stash the note first, then commit, because a commit cannot include
  unstaged lines
- B) Commit and stash in any order; the result is the same
- C) Stash everything, then commit from the stash
- D) Commit the staged line first, then stash the leftover note: a stash
  shelves staged and unstaged changes together, so stashing first would
  also take the staged line

<details>
<summary>Answer</summary>

**D** — it is also why the unrelated note stays
out of the commit (one commit, one coherent change).

</details>

---

**Q16.** Across SourceTree, VS Code and GitLens, what is actually
constant regardless of which tool performs an operation?

- A) The number of clicks required
- B) The visual layout
- C) The underlying Git model: the same commit, branch or stash exists
  identically no matter which tool created it
- D) Nothing is constant between the three tools

<details>
<summary>Answer</summary>

**C** — all three call the same `git` operations underneath; what
differs is friction and available context.

</details>

---

Score guide — this is a milestone, not a demo:

| Score | Action |
|---|---|
| 15–16/16 | Proceed to Section 4 |
| 13–14/16 | Review the specific missed topics, re-attempt only those, then proceed |
| Below 13/16 | Treat as a failed component — see Part 4 |

---

## Part 4 — Pass Criteria

### To proceed to Section 4

| Component | Requirement |
|---|---|
| Cold recall | 20 of 25 questions answered correctly without looking anything up |
| Hands-on practical | All 8 terminal stages pass their checks, and all 8 GUI checklist items are completed without looking anything up mid-task |
| Quiz | 13 of 16 questions correct |

**All three components must meet their threshold.** A perfect quiz score
does not compensate for failing the practical. The practical is the
primary signal; for the GUI checklist that matters most, because "I
recognize the right answer on a quiz" and "I can find the menu without
hunting for it" are different skills.

### If you do not pass

| Failure area | Action |
|---|---|
| Block A (Demo 10) | Re-read Demo 10's branch, reachability and `merge-base` sections. Re-attempt that block only |
| Block B (Demo 11) | Re-read Demo 11's HEAD, detached-HEAD and recovery sections. Re-attempt that block only |
| Block C (switching, GUIs) | Re-read Demo 10's "Common question", Demo 09's `pop --index` note, and the "Detached HEAD and the reflog" block in the demo for your tool. Re-attempt that block only |
| Block D (Demos 12a, 12b) | Re-read the specific demo's Part 2 (Feature Walkthroughs). Re-attempt that block only |
| Block E (Demo 12c) | Re-read Demo 12c's Part 2 (especially the Heatmap and Commit Composer sections) or Part 4 (cross-tool comparison). Re-attempt that block only |
| Block F (Demo 11b, optional) | Re-read Demo 11b's ref commands (`symbolic-ref`, `pack-refs`, `for-each-ref`). Re-attempt that block only |
| Hands-on practical — specific stage | Review the demo named under "If you get stuck". Run just that stage in isolation, then redo the full practical |
| Hands-on practical — full flow | Re-read Demo 10's switching section and Demo 11's detached-HEAD recovery in full, then redo the practical the next day — not the same day |
| Quiz below threshold | Review the relevant demo's Anki cards for the topics you missed. Re-attempt the quiz after 24 hours |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt.

### After you pass — recovery reference

Checked on Git 2.56.1 unless marked. Keep this table: it answers "can I
get it back?" for the moves in this section.

| You did | What was lost or left behind | Survives `gc --prune=now`? | Where to look |
|---|---|---|---|
| `git branch -D` | the branch name | Yes, while HEAD's reflog entry lasts (30 days, `gc.reflogExpireUnreachable`) | `git reflog`, then `git branch <name> <hash>` |
| Commit while detached, then switch away | the commit, now on no branch | Yes, same reflog protection | The hash in Git's warning, `git reflog` |
| `git switch` refused (uncommitted edit) | Nothing: the switch did not happen | Not applicable | Commit or stash, then switch |
| Plain `git stash pop` | The staged state only; content is back | Not applicable | Re-stage; use `--index` next time |
| VS Code Discard Changes on a tracked file | the edit | Never was an object | Nowhere (checked in VS Code's source) |
| VS Code Discard Changes on an untracked file | the file | Not in Git | The Trash (checked in VS Code's source) |

---

## Part 5 — What's in Section 4

Section 4 is **Merging, Rebasing & Conflict Resolution**: two branches' divergent
histories are deliberately brought back together, then rewritten, picked
apart and searched. Nothing there re-teaches the model tested here. It
assumes it.

| Demo | Topic | How it builds on this gate |
|---|---|---|
| 13 | Merging in depth | A merge commit is a commit with two parents; reachability and `merge-base` (Demo 10) are what make "which changes are being combined" well defined. It also shows a real `git branch --merged` after a real merge, the case Demo 10 only approximated |
| 14 | Conflict resolution | Conflict markers appear where two divergent histories touched the same lines, the divergence `git merge-base` already made precise. Demo 14 also shows VS Code's conflict resolution UI, the client from Demo 12b |
| 15 | Rebasing | Forward-referenced from Demo 12a's Interactive Rebase panel; rebasing creates new commit hashes the way `amend` does (Demo 08), and the old ones are found through the reflog (Demos 09 and 11) |
| 16 | Cherry-pick and bisect | Cherry-pick copies a commit by hash, and finding that hash leans on `git reflog` and `git log` from this gate. Bisect walks history with the reachability model from Demo 10 |

The Section 2 gate covers the everyday commands and the recovery tools.
If Section 4 feels harder than it should, the gap is usually in the
switching, HEAD and recovery ideas tested here. What this gate hands to
Section 4 beyond the model is GUI fluency: a merge conflict looks and
behaves identically whether you resolve it with raw markers or in VS
Code's merge editor (Demo 14 shows both): the same "same Git model,
different friction" throughline as Demos 12a–12c.

---

*Section 3 milestone — Git Mastery Labs*
*Covers: Demos 10–12c — Branching & Navigation*
*Prerequisite: Section 2 milestone passed (Demos 06–09)*