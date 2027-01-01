# Quiz — Demo 08: Undoing Changes: Every Scenario

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 09.

---

**Q1.** You run `git reset` with no arguments at all (no target commit).
What does this do?

- A) Nothing — a target commit is required
- B) Discards all uncommitted changes, staged and unstaged
- C) Unstages everything currently staged; HEAD does not move
- D) Moves HEAD back one commit and discards its changes

<details>
<summary>Answer</summary>

**C** — Bare `git reset` is equivalent to `--mixed HEAD` — the target is
HEAD itself, so the branch pointer doesn't move anywhere. Only the index
is reset to match HEAD, which in practice means: whatever was staged
becomes unstaged. The working directory is untouched.

</details>

---

**Q2.** You run plain `git rm <file>` (no `--cached`) on a tracked file that
has unstaged local modifications. What happens?

- A) Git refuses: "error: the following file has local modifications" — `--cached` or `-f` is required to force it
- B) It succeeds silently, discarding the unstaged changes
- C) It removes the file from the index only, keeping it on disk
- D) It automatically stashes the local modifications first

<details>
<summary>Answer</summary>

**A** — Plain `git rm` protects against silently discarding uncommitted
work: if the file has local modifications not yet staged, it refuses
outright rather than deleting them along with the file. `--cached`
(index only, keeps the file) or `-f` (force full deletion) are required
to proceed.

</details>

---

**Q3.** What does `git reset <commit>` actually do to the branch pointer,
mechanically?

- A) It creates a new branch and switches to it
- B) It deletes all commits after `<commit>` from `.git/objects/`
- C) It only works if `<commit>` is an earlier commit on the current branch
- D) It moves the current branch's ref to point at `<commit>` — any commit, the same mechanism as `git update-ref` — and nothing is deleted from `.git/objects/`

<details>
<summary>Answer</summary>

**D** — `git reset` moves the current branch's ref file to point at a
different commit — the exact mechanism you used directly with
`git update-ref` in Demo 05. The target can be any commit, including one
you just reset away from (`git reset --soft ORIG_HEAD` moves forward
again). Nothing is deleted from `.git/objects/`; commits "removed" from
the branch's history just become unreachable.

</details>

---

**Q4.** After `git commit --amend`, where do you find the commit HEAD
pointed to just before the amend?

- A) In `.git/ORIG_HEAD`, which every history-rewriting command updates
- B) In the reflog — `git reflog` lists it as `HEAD@{1}`, below the `commit (amend)` entry; `ORIG_HEAD` is not updated by an amend
- C) In `.git/refs/heads/backup`
- D) Nowhere — amend discards the old commit immediately

<details>
<summary>Answer</summary>

**B** — `git reset` writes `.git/ORIG_HEAD`, but `git commit --amend`
does not: after an amend it still holds whatever the last reset left
there. The pre-amend commit is still in `.git/objects/` and is listed in
the reflog just below the `commit (amend)` entry.

</details>

---

**Q5.** You run `git revert` on a commit whose change was already undone
by an earlier revert. What happens?

- A) Git creates an empty commit anyway, as a record
- B) Git refuses with an error and requires `--force`
- C) It leaves a revert in progress that you must `--abort`
- D) No commit is created — the inverse diff is empty; Git prints "nothing to commit, working tree clean" and exits 1

<details>
<summary>Answer</summary>

**D** — If the content the revert would restore is already the current
state, the computed inverse diff has nothing to apply, so no new commit
is created and nothing is left in progress. This isn't an error to fix —
it's confirmation that the desired state already exists.

</details>

---

**Q6.** Can `git commit --amend` be used to fix only a commit's message,
with nothing newly staged?

- A) Yes — `git commit --amend -m "new message"` replaces just the message; the tree stays identical to the original commit, but the commit gets a new hash
- B) No — `--amend` always requires staged changes to fold in
- C) No — message-only changes require `git commit --reword`
- D) Yes, but only if `--no-edit` is also passed

<details>
<summary>Answer</summary>

**A** — `--amend` works with or without staged changes. With nothing
newly staged, it produces a new commit object with the exact same tree
as before (same files, same content) but a new message and a new hash.
`--no-edit` keeps the old message, so it is the opposite of what a
message fix needs. `--reword` is not a Git flag — it is a verb in
`git rebase -i`'s todo list.

</details>

---

**Q7.** After `git reset --soft HEAD~2`, why does `git status` show the
combined changes of both undone commits as staged, even though nothing
was explicitly re-added?

- A) `git reset --soft` runs `git add -A` internally
- B) Git recreates the index from the commit messages
- C) The index's content never changed — only what it's compared against (the new, earlier HEAD) changed, so the difference now shows up as staged
- D) `--soft` triggers an automatic recommit

<details>
<summary>Answer</summary>

**C** — `--soft` never touches the index at all. What changes is HEAD —
it moves back to an earlier commit. Since `git status` compares the
(unchanged) index against the (now earlier) HEAD, the difference between
them — which is exactly the combined content of the commits you moved
past — appears as staged changes, without any `git add` having run.

</details>

---

**Q8.** You run `git reset --hard HEAD~1` in a directory that also
contains an untracked file, `notes.txt`. What happens to `notes.txt`?

- A) It is deleted, because `--hard` cleans the working directory
- B) Nothing — `--hard` overwrites only tracked files; untracked files stay (`git clean` removes them, Demo 09)
- C) It is staged automatically
- D) Git refuses to run until you delete it

<details>
<summary>Answer</summary>

**B** — `git reset --hard` rewrites the files Git already tracks so they
match the target commit. An untracked file is not in the index or in any
commit, so reset has nothing to compare it against and leaves it alone.
Removing untracked files is `git clean`, a separate command.

</details>

---

**Q9.** Which command is safe to use on a commit that has already been
pushed to a shared branch, and why?

- A) `git reset --hard HEAD~1` — collaborators re-fetch automatically
- B) `git commit --amend` — it edits the commit in place, so the hash is unchanged
- C) `git reset --soft HEAD~1` — it never touches the working directory
- D) `git revert` — it adds a new commit that undoes the change and rewrites nothing others already have

<details>
<summary>Answer</summary>

**D** — `git revert` adds to history instead of rewriting it, so nobody
who already has the original commit ends up with a diverged branch.
`reset` and `amend` both change what the branch points to for an existing
commit; in Step 9 the amended `main` forked away from the `teammate`
branch.

</details>

---

**Q10.** What does `git commit --amend` do to the commit being amended?

- A) Creates a brand new commit object (new hash) with the same parent; the old commit becomes unreachable from the branch but stays in the reflog
- B) Edits the commit object in place, keeping its hash
- C) Deletes the old commit from `.git/objects/` immediately
- D) Creates a second commit on top that contains the correction

<details>
<summary>Answer</summary>

**A** — Commits are immutable: their hash is derived from their content.
Amend builds a new commit from the parent, the current index, and the new
or kept message, and moves the branch to it. The old object stays in
`.git/objects/` and in the reflog until the reflog entry expires.

</details>

---

**Q11.** You edit a tracked file, never stage or commit the edit, and then
run `git reset --hard HEAD`. Can Git recover the edit?

- A) Yes — `git reflog` shows the discarded edit
- B) Yes — `.git/ORIG_HEAD` points to it
- C) No — an edit that was never staged or committed was never written as a Git object, so no reflog entry or `ORIG_HEAD` can bring it back
- D) Yes, for two weeks, until `git gc` runs

<details>
<summary>Answer</summary>

**C** — The reflog and `ORIG_HEAD` recover commits, which are objects Git
already wrote. An unstaged edit exists only in the working directory, so
`reset --hard` (like `git restore`) overwrites it with no Git-side way
back.

</details>

---

**Q12.** Why was `git checkout` split into `git switch` and `git restore`
in Git 2.23?

- A) `git checkout` was removed, and these two replace it
- B) `git checkout` did unrelated jobs under one name — switching branches and discarding file edits — so a mistyped argument could do the wrong one; each new command does one job, and `checkout` still works
- C) `git checkout` was too slow on large repositories
- D) The new commands add features `git checkout` cannot have, such as stashing

<details>
<summary>Answer</summary>

**B** — An argument that is not a branch name is read as a file, so a
mistyped branch that matches a filename silently discards that file's
edits ("Updated 1 path from the index"). The split gives each job its own
command; the old command was not removed.

</details>

---

**Q13.** A commit exists only on your laptop — nobody else has ever seen
it — and you want it gone from history entirely. Which command is
appropriate, and what is the deciding question?

- A) `git reset --hard HEAD~1` — safe because the commit has not been shared; if it had been, `git revert` would be the safe choice
- B) `git revert HEAD` — it is the only command that ever removes a commit
- C) `git commit --amend` — it deletes the previous commit
- D) None — commits can never be removed from a branch

<details>
<summary>Answer</summary>

**A** — The deciding question is "has this been shared?" On purely local
history `reset` is safe. Once a commit is shared, only `revert` avoids
rewriting history others already have. `revert` does not remove a commit
at all — it adds one — and `amend` replaces the latest commit rather than
deleting it.

</details>

---

**Q14.** Which of these commands writes `.git/ORIG_HEAD`?

- A) `git commit --amend`
- B) `git revert`
- C) `git merge` — even when it only fast-forwards
- D) `git switch`

<details>
<summary>Answer</summary>

**C** — On Git 2.56.1: `reset`, `merge` (including a
fast-forward), `rebase`, `pull` and `stash push` write `ORIG_HEAD`;
`commit --amend`, `revert`, `switch` and `cherry-pick` do not. After an
amend the old commit is only in the reflog.

</details>

---

**Q15.** You are in the subdirectory `src/` and run
`git restore --staged .`. What gets unstaged?

- A) Everything in the repository
- B) Nothing — a commit must be named
- C) Only the files you edited most recently
- D) Only `src/` and below — `git restore --staged :/` or a bare `git reset` covers the whole repository

<details>
<summary>Answer</summary>

**D** — `.` means the current directory and everything under it. A bare
`git reset` unstages the whole repository from any directory, and
`git restore --staged :/` does the same. A bare `git restore --staged`
with no path fails with `fatal: you must specify path(s) to restore`.

</details>

---

**Q16.** `git rm notes.txt` fails with `fatal: pathspec 'notes.txt' did not
match any files`. What is the most likely cause?

- A) The file has unstaged edits and needs `-f`
- B) `notes.txt` is untracked — `git rm` only works on paths in the index
- C) `git rm` can only delete files that are staged
- D) The file is too large for `git rm`

<details>
<summary>Answer</summary>

**B** — `git rm` removes paths from the index, so a file Git has never
tracked is not a valid target (with or without `--cached`). A tracked
file with unstaged edits fails with a different message — "the following
file has local modifications". Delete an untracked file with plain `rm`.

</details>

---

**Q17.** A teammate already has your newest commit, and you spot a typo in
its message. What is the safest choice?

- A) Leave it or add a follow-up commit; amending would fork your branch from your teammate's copy
- B) `git commit --amend` — it only changes the message, so nothing else is affected
- C) `git reset --hard HEAD~1`, then commit again
- D) `git reset --soft HEAD~1`, then commit again

<details>
<summary>Answer</summary>

**A** — An amend (or any reset) gives the commit a new hash, so your
branch and your teammate's copy no longer share it: in the comparison the
amended `main` forked away from `teammate`. A message typo is rarely
worth that; if the content were wrong, `git revert` would be the safe
tool.

</details>

---

**Q18.** Your branch has five commits, "Add a" to "Add e". You run
`git reset --soft HEAD~3` and then realise it was a mistake. Which command
puts `main`, the index and the files back exactly as they were?

- A) `git revert HEAD`
- B) `git reset --hard ORIG_HEAD`
- C) `git commit --amend`
- D) `git reflog` — it restores the commits itself

<details>
<summary>Answer</summary>

**B** — `reset` saved the old tip in `ORIG_HEAD` before moving. The three
commits were never changed or deleted, so moving `main` back to `ORIG_HEAD`
makes them reachable again; `--hard` also resets the index and the files.
`ORIG_HEAD` now holds the commit you left, so the same command would undo
that move too. `git reflog` only lists positions; it restores nothing.

</details>

---

**Q19.** You want to undo the third-newest commit ("Add c") and keep the
two commits made after it. What does `git revert HEAD~2` do?

- A) Deletes "Add c" from the history
- B) Adds one new commit on top that removes what "Add c" added; the other commits stay
- C) Moves `main` back to "Add c"
- D) Fails, because only the newest commit can be reverted

<details>
<summary>Answer</summary>

**B** — `revert` can name any commit. It adds one new commit on top that
applies the inverse of that commit's change; nothing already in the history
is rewritten. If a later commit changed the same lines, the revert stops on
a conflict instead (Demo 14).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (19/19) | Import the Anki cards and move to Demo 09 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
