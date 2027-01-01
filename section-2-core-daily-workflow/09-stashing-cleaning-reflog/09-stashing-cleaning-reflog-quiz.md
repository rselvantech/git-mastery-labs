# Quiz — Demo 09: Stashing, Cleaning & The Reflog

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 2 milestone.

---

**Q1.** `git cat-file -p stash@{0}` shows two `parent` lines, unlike a
normal commit's one. What does the second parent represent?

- A) The base commit (what HEAD was) and a second parent capturing the index state at stash time
- B) A pointer to the previous stash entry in the list
- C) The stash entry always has two independent, unrelated commits merged together
- D) The stash entry has no parents at all — this is a decoding error

<details>
<summary>Answer</summary>

**A** — a stash entry has a base parent (HEAD at stash
time) and a second parent that is a commit of the index (the staged state: a
full snapshot with only the staged edits applied). The stash commit itself holds the working-directory state of all
tracked files, staged and unstaged. The extra parent is what lets
`git stash pop --index` restore the staging. A third parent is added when
`-u` includes untracked files.

</details>

---

**Q2.** During a `git stash pop` conflict, the conflict markers read
"Updated upstream" / "Stashed changes" instead of branch names. Why?

- A) This indicates the stash was created on a different machine
- B) It's an error indicating the stash is corrupted
- C) These labels only appear when `git pull` triggered the conflict
- D) Stash conflicts use different labels than a normal merge conflict, since there's no second branch involved — but the resolution process is otherwise identical

<details>
<summary>Answer</summary>

**D** — a stash conflict isn't between two branches, so
Git can't label the sides with branch names — "Updated upstream" and
"Stashed changes" are the generic labels used instead. Resolution is the
same as any conflict: edit to the correct content, `git add`, then
finish the operation.

</details>

---

**Q3.** `git branch -d feature-x` (lowercase) is run on a branch with
commits not merged anywhere else. What happens?

- A) It force-deletes anyway, same as `-D`
- B) It refuses with an error and suggests using `-D` if you're sure
- C) It silently stashes the unmerged commits first
- D) It only deletes the branch's local tracking reference, not the branch itself

<details>
<summary>Answer</summary>

**B** — `error: the branch 'feature-x' is not fully merged`, followed by a
`hint:` line saying to run `git branch -D feature-x`. Lowercase `-d` is the safety-checked form; `-D` is the
explicit override.

</details>

---

**Q4.** After two `git stash push` calls without popping in between,
which entry does a bare `git stash pop` (no argument) operate on?

- A) The oldest entry, `stash@{1}`
- B) Both entries at once
- C) The most recent entry, `stash@{0}`
- D) It requires you to specify one — bare `pop` fails

<details>
<summary>Answer</summary>

**C** — `stash@{0}` always refers to the most recently created entry. A
bare `pop` or `apply` with no argument always targets it — not
necessarily the one you're currently thinking about if more than one
stash exists. Check `git stash list` first when in doubt.

</details>

---

**Q5.** A commit discarded by `git reset --hard` and a stash entry
removed by `git stash drop` both leave the underlying object briefly
recoverable. What is the key difference in how durable that recovery is?

- A) A `reset`-discarded commit stays referenced by HEAD's own reflog and survives even `git gc --prune=now`; a dropped stash's reflog entry is removed at the same time, so nothing references it and `git gc --prune=now` deletes it
- B) There is no difference — both are governed by `gc.pruneExpire` alone
- C) A dropped stash is always safer, since Git prints its hash
- D) Neither survives any `git gc` run, prune or not

<details>
<summary>Answer</summary>

**A** — `git gc --prune=now` right after a stash drop
deleted the object, while a plain `git gc` kept it for the default two
weeks. The same `--prune=now` test on a `reset`-discarded commit left it
recoverable, because HEAD's reflog still referenced it.

</details>

---

**Q6.** In `git stash list` output like `stash@{0}: On main: WIP: adding
done() method`, what does `{0}` indicate?

- A) The stash's commit hash, abbreviated
- B) The number of files it contains
- C) A timestamp offset in hours
- D) Its position in the stash list — 0 is always the most recent entry

<details>
<summary>Answer</summary>

**D** — `stash@{N}` is a position index into the stash list, not a hash
or a time value. `{0}` is always the most recently pushed entry; higher
numbers are progressively older.

</details>

---

**Q7.** After `git stash push` creates the stash commit, what does it do
to the working directory and index?

- A) Leaves them untouched — the stash is purely additive
- B) Resets both to match HEAD exactly, as if `git reset --hard HEAD` had run — except the discarded state is fully preserved in the stash entry
- C) Only resets the index, leaving working directory changes in place
- D) Deletes all untracked files in the process

<details>
<summary>Answer</summary>

**B** — after capturing the current state as a stash commit, `git stash
push` clears the working directory and index back to HEAD, the same
visible effect as `reset --hard HEAD` — the crucial difference being
that the discarded state is fully preserved and retrievable via the
stash entry, not just gone.

</details>

---

**Q8.** A branch is deleted with `git branch -D`. Which command shows its
last commit, and which does not?

- A) Both `git log --oneline --all` and `git reflog` show it
- B) Neither shows it — the commit is gone as soon as the branch is deleted
- C) `git reflog` shows it (as a past HEAD position); `git log --oneline --all` does not (nothing currently references it)
- D) `git log --oneline --all` shows it; `git reflog` does not

<details>
<summary>Answer</summary>

**C** — `--all` only follows refs that exist right now, and the branch's
ref is gone. The reflog is a chronological record of where HEAD has
pointed, independent of current refs, so the commit is still listed
there — the basis for recovering it with `git branch <name> <hash>`.

</details>

---

**Q9.** `git clean -n` (no `-d`) is run in a directory with one untracked
file and one untracked directory. What does it report?

- A) Both the file and the directory
- B) Only the directory
- C) Neither, until `-f` is also given
- D) Only the file — the directory is skipped entirely without `-d`

<details>
<summary>Answer</summary>

**D** — without `-d`, `git clean` (and its `-n` preview)
considers untracked files only; a directory that holds nothing tracked,
and everything inside it, is skipped completely until `-d` is added.
With `-d` it appears as one entry such as `dist/`.

</details>

---

**Q10.** Why does `git clean` require an explicit `-f` (or `-n`/`-i`)
before it will remove anything, when `git reset --hard` runs immediately
with no such flag?

- A) Untracked files removed by `git clean` have no reflog or other Git-side recovery path at all, unlike content `reset --hard` discards; the flag forces a deliberate choice
- B) `clean.requireForce` is a historical accident with no real justification
- C) `git clean` is slower, so the flag prevents accidental long-running jobs
- D) `git reset --hard` also requires a flag; the demo is describing an old Git version

<details>
<summary>Answer</summary>

**A** — a `reset`-discarded commit is still a Git object referenced by
HEAD's reflog for a while. Untracked files were never written as Git
objects, so removing them is unrecoverable through Git. `clean.requireForce`
exists specifically because this command has zero built-in safety net.

</details>

---

**Q11.** You stash twice without popping in between (`stash@{0}` is the
newer, `stash@{1}` the older), then run `git stash pop` once. What ends
up applied to the working directory?

- A) Only `stash@{1}`, the older one
- B) Both stashes, merged together
- C) Only `stash@{0}`, the newer one — the older stash remains in the list
- D) Nothing — `pop` requires an explicit `stash@{N}` when more than one exists

<details>
<summary>Answer</summary>

**C** — a bare `pop` always targets `stash@{0}`. After it runs, that
entry is removed (assuming a clean apply) and what was `stash@{1}`
becomes the new `stash@{0}`. Checking `git stash list` first avoids
popping the wrong one by habit.

</details>

---

**Q12.** `git stash push -u` is used instead of plain `git stash push`.
What changes about the resulting stash commit's structure?

- A) Nothing changes — `-u` only affects what is later restored on pop
- B) The stash gets a third parent, holding the untracked files that were included
- C) The stash's message is automatically annotated with "untracked"
- D) Untracked files are stored outside the commit object, in a separate index file

<details>
<summary>Answer</summary>

**B** — as `git cat-file -p` shows, a plain stash has two
parents (base commit, index state); with `-u`, a third parent is added
holding the untracked files. All of it is still one ordinary commit
object under `refs/stash`.

</details>

---

**Q13.** A stash entry is dropped and the hash Git printed was not
saved. No `git gc` has run since. Which command can still find it?

- A) `git stash list`, which keeps dropped entries until `gc` runs
- B) `git reflog`, exactly as for a `reset`-discarded commit
- C) `git fsck --lost-found`, which lists the unreachable stash commit as a dangling commit
- D) None — once dropped, the printed hash is the only way back

<details>
<summary>Answer</summary>

**C** — the dropped stash is unreachable but not yet
pruned, and `git fsck --lost-found` printed it as `dangling commit
<hash>`. `git stash list` and `git reflog` no longer mention it. Once
`gc` prunes the object (two weeks by default, at once with `--prune=now`)
nothing can find it.

</details>

---

**Q14.** A stash holds an edit to a tracked file (staged) and a brand-new
file you added with `git add`. What does a plain `git stash pop` leave?

- A) The edit unstaged, the new file still staged
- B) Both unstaged
- C) Both staged
- D) Neither — a plain `pop` refuses when the index has changes

<details>
<summary>Answer</summary>

**A** — a plain `pop` unstages edits and
deletions of tracked files (`"M "` becomes `" M"`), but a new file can only
come back by being added again, so it stays staged (`"A "`). `--index`
would also restore the staged edit.

</details>

---

**Q15.** `git reflog show feat` and `git reflog` (no argument) print
different lists. Why?

- A) `git reflog` shows every branch's reflog merged together
- B) `git reflog` shows `HEAD`'s reflog; `feat` has its own file under
  `.git/logs/refs/heads/`
- C) They are the same list; `feat` is only a filter on `HEAD`'s
- D) `feat` has no reflog because it is not the current branch

<details>
<summary>Answer</summary>

**B** — each ref has its own reflog: `HEAD` in `.git/logs/HEAD`, each
branch in `.git/logs/refs/heads/<name>`, the stash in
`.git/logs/refs/stash`. `git reflog` with no argument shows `HEAD`'s.
Switching branches writes to `HEAD`'s reflog, not to the branches'.

</details>

---

**Q16.** After `git stash push -u`, what does `git ls-tree -r --name-only
'stash@{0}^3'` list?

- A) Every file in the repository
- B) Only the files that were staged
- C) Only the untracked files that `-u` included
- D) Nothing — a stash has only two parents

<details>
<summary>Answer</summary>

**C** — `-u` adds a third parent whose tree holds only the untracked files
(described as `untracked files on <branch>`). `^1` is the commit the stash
was made on and `^2` is the index commit. Without `-u` there is no `^3`.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (16/16) | Import the Anki cards and move to the Section 2 milestone document |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
