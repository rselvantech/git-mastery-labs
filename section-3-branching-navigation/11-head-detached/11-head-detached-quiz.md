# Quiz — Demo 11: HEAD & Detached HEAD State

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 11b.

---

**Q1.** While in detached HEAD, you run `git commit -am "message"`. Does
this include a brand-new untracked file you also created?

- A) No — `-a` only stages already-tracked modified files; new untracked files still need an explicit `git add`
- B) Only if the file is smaller than the largest tracked file
- C) `-a` cannot be used while detached at all
- D) Yes — `-a` stages everything, tracked or not

<details>
<summary>Answer</summary>

**A** — after `git commit -am` while detached, a
separately created untracked file still showed as `"??"` in `git status`
afterward — `-a` never picks up new, never-before-tracked files,
regardless of whether HEAD is attached or detached.

</details>

---

**Q2.** Besides a raw commit hash, what else can `git switch --detach`
target?

- A) Only commit hashes — tags and remote branches require `checkout`
- B) Tags and remote branches too — any of these puts you in detached HEAD the same way
- C) Nothing else — detach only works on the initial commit
- D) Only the current branch's own history

<details>
<summary>Answer</summary>

**B** — `git switch --detach` accepts anything that resolves to a
commit: a raw hash, a tag, or a remote-tracking branch. All three land
you in the identical detached HEAD state.

</details>

---

**Q3.** You run `git switch -` twice in a row. What happens the second
time?

- A) It walks two positions back in history
- B) It fails — `switch -` only works once per session
- C) It detaches HEAD
- D) It toggles back to wherever you were before the first `switch -`, effectively undoing it

<details>
<summary>Answer</summary>

**D** — `switch -` only remembers a single immediately-
previous position, not a stack of history. Calling it a second time
toggles back to where you were before the first call, rather than
continuing to walk further back.

</details>

---

**Q4.** Git's detached-HEAD advisory text (printed by `git checkout
<hash>`) names two specific commands as ways out of the state. What are
they?

- A) `git merge` and `git rebase`
- B) `git reset --hard` and `git clean`
- C) `git switch -c <name>` (to keep commits) and `git switch -` (to undo the detach)
- D) `git stash` and `git stash pop`

<details>
<summary>Answer</summary>

**C** — the advisory text names exactly these two escape hatches:
`switch -c <new-branch-name>` if you want to keep any commits made while
detached, and `switch -` to simply undo the detach and return to where
you were.

</details>

---

**Q5.** According to this demo (and Git's own advisory text), is
detached HEAD itself a risky state to be in?

- A) No — it's a fully supported way to look at history; the only actual risk is committing there and leaving without saving to a branch first
- B) Yes — any commit made there is immediately lost
- C) It depends on which Git version is installed
- D) Yes — it should be avoided whenever possible

<details>
<summary>Answer</summary>

**A** — Git's own advisory text states this directly: you can look
around and make experimental commits safely. The one specific risk named
is leaving unsaved commits behind when switching away — and even that is
a warning with a recovery path, not silent data loss.

</details>

---

**Q6.** What exact content does `.git/HEAD` contain while attached to a
branch named `main`?

- A) The 40-character hash of the latest commit on `main`
- B) Just the word `main`
- C) The literal text `ref: refs/heads/main`
- D) An empty file — attached state means HEAD has no content

<details>
<summary>Answer</summary>

**C** — `.git/HEAD`
while attached always contains the symbolic reference string
`ref: refs/heads/main`, never a raw hash. Only detached HEAD contains a
raw hash directly.

</details>

---

**Q7.** You made a detached-HEAD commit that turned out to be worthless
and you don't want it. What's the simplest way to discard it?

- A) `git branch -D` targeting the commit hash
- B) `git reset --hard` is required first
- C) It cannot be discarded — once committed, it's permanent
- D) Just `git switch` to a branch — the warning appears, but if you don't act on it, the commit naturally becomes unreachable and is eventually cleaned up

<details>
<summary>Answer</summary>

**D** — no special delete command is needed. Switching to a branch
without saving the detached commit leaves it unreachable from any ref;
it stays recoverable (via the printed hash or the reflog, which keeps it
30 days by default) and requires no action at all if you genuinely don't
want it — `git gc` can reclaim it once the reflog entry expires.

</details>

---

**Q8.** Why is it useful that `git status` prints "HEAD detached at
93a3581" rather than just "detached HEAD"?

- A) It isn't useful — the hash is redundant information
- B) It gives you the exact short hash immediately, without needing a separate command to look it up before recovering or referencing that position
- C) The hash shown is randomly generated each time for security
- D) It's required for `git commit` to function while detached

<details>
<summary>Answer</summary>

**B** — having the exact hash on hand in the status output means you can
immediately reference or recover that position (e.g. `git branch
<name> 93a3581`) without a separate lookup step.

</details>

---

**Q9.** You set `git config advice.detachedHead false`, then commit while
detached and switch away without saving. What happens?

- A) Nothing is printed at all — both the entering and leaving messages are silenced by this one setting
- B) The switch is blocked entirely, since the advisory can no longer warn you
- C) The commit is deleted immediately instead of becoming unreachable
- D) The leaving-behind warning still prints and names the abandoned commit — `advice.detachedHead` only controls the entering advisory, a separate message

<details>
<summary>Answer</summary>

**D** — with `advice.detachedHead` set to `false`, `git
switch main` after a detached commit still printed "Warning: you are
leaving 1 commit behind..." and the commit's hash; only the "how to keep
it" hint lines were dropped. The two messages are controlled
independently, and the leaving warning is not suppressed by this
setting.

</details>

---

**Q10.** You're in detached HEAD with an uncommitted edit to a tracked
file, and you try to `git switch main`, which would overwrite that file.
What happens?

- A) The edit is silently discarded and the switch proceeds
- B) The switch is refused with an error naming the file, asking you to commit or stash first
- C) Git automatically stashes the edit and proceeds
- D) The switch proceeds, but the edit is merged into `main` automatically

<details>
<summary>Answer</summary>

**B** — `error: Your local changes to the following files
would be overwritten by checkout: ... Please commit your changes or
stash them before you switch branches.` This protection is the same
whether HEAD is attached or detached — uncommitted tracked changes are
never silently discarded by a switch.

</details>

---

**Q11.** You are detached at an old commit and have a new, untracked file
`notes.txt`. The commit you want to switch to **tracks** a file named
`notes.txt`. What happens on `git switch main`?

- A) The untracked file is silently overwritten
- B) The switch is refused: "The following untracked working tree files would be overwritten by checkout"
- C) Git stashes your file and proceeds
- D) The switch proceeds and the file is deleted

<details>
<summary>Answer</summary>

**B** — Git never overwrites an untracked file silently. Move or remove
your file, then switch. Untracked files that the target commit does *not*
track simply stay in place.

</details>

---

**Q12.** You ran `git switch --detach <hash>` and then `git switch main`.
Which command takes you back to that detached commit?

- A) `git switch -`
- B) `git switch --detach -`
- C) `git checkout main`
- D) `git reset --hard -`

<details>
<summary>Answer</summary>

**B** — plain `git switch -` only returns to a previous *branch* and
refuses a commit (`a branch is expected, got commit`); `--detach -` goes
back to the previous position, detached or not.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 11b |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
