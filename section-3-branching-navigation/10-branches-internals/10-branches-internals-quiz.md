# Quiz — Demo 10: Branches — How They Work Internally

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 11.

---

**Q1.** What does `git branch -m <old> <new>` actually do, mechanically?

- A) Creates a new branch and deletes the old one, losing the reflog
- B) Only updates the display name; the underlying file keeps the old name
- C) Renames the ref file itself, including moving its associated reflog to the new name
- D) Requires the branch to be checked out first

<details>
<summary>Answer</summary>

**C** — `git reflog show <new-name>` after a rename shows
both the original "Created from ..." entry and a new "Branch: renamed
..." entry — the reflog moved along with the ref file. The old name is
no longer resolvable at all afterward.

</details>

---

**Q2.** You run `git branch feature-x` (no `-c`, no `switch`). What
happens to your current position?

- A) You're switched to `feature-x` automatically
- B) You enter detached HEAD
- C) Git asks you to confirm before switching
- D) Nothing — you remain on whatever branch you were on; the new branch is created but not checked out

<details>
<summary>Answer</summary>

**D** — after `git branch feature/priority`,
`git branch` still showed `*` next to `main`. Creating a branch this way
only writes the ref file — it never touches `HEAD`.

</details>

---

**Q3.** What does `git log feature-x --oneline` show, compared to
`git log --all --oneline`?

- A) Identical output always
- B) `git log <ref>` requires `--oneline`; `--all` does not
- C) `git log <ref>` only works on the current branch, never another one
- D) Only commits reachable from `feature-x`'s tip, vs. the union of everything reachable from every existing ref

<details>
<summary>Answer</summary>

**D** — `git log <ref>` scopes the traversal to that one ref's reachable
set. `--all` unions the reachable sets of every existing branch and tag.
The two only look identical when there's no divergence anywhere in the
repo yet.

</details>

---

**Q4.** What does `git switch --orphan <name>` create?

- A) A detached HEAD with no branch name at all
- B) A branch that starts with zero parent history — no shared ancestor with any existing branch
- C) A branch that automatically merges with main
- D) A temporary branch deleted after the next commit

<details>
<summary>Answer</summary>

**B** — `merge-base` between an orphan branch and `main`
returned no common ancestor (exit 1, no output) — confirming the orphan
branch's first commit shares no history with anything else in the repo.

</details>

---

**Q5.** `git merge-base --is-ancestor A B` — what do exit codes 0 and 1
specifically mean?

- A) 0 = error occurred; 1 = success
- B) 0 = branches are identical; 1 = branches have diverged
- C) 0 = A is reachable from B (true); 1 = A is not reachable from B (false)
- D) Exit codes are irrelevant — only the printed hash matters

<details>
<summary>Answer</summary>

**C** — in both directions: checking the shared ancestor as
an ancestor of `main` returned exit 0 (true); checking `main`'s tip as
an ancestor of the shared ancestor (the wrong direction) returned exit 1
(false). No output is printed either way — only the exit code carries
the answer.

</details>

---

**Q6.** Two branches both point at the same commit. What is true of
their ref files under `.git/refs/heads/`?

- A) They are two separate files with byte-identical content — the same hash, duplicated
- B) Only one actually stores the hash; the other references it indirectly
- C) Git merges them into a single file automatically
- D) They share one physical file via a symlink

<details>
<summary>Answer</summary>

**A** — `cat`-ing both branches' ref files shows the
exact same 40-character hash in each. They're independent files that
happen to contain identical content, not a shared reference.

</details>

---

**Q7.** `git branch --contains <commit>` returns an empty list. What
does this tell you?

- A) The commit is currently unreachable from every existing branch
- B) The command only works on the current branch
- C) The commit was never actually committed
- D) The commit doesn't exist

<details>
<summary>Answer</summary>

**A** — an empty `--contains` result means no existing branch's
walk-back-through-parents arrives at that commit — it's unreachable from
all of them right now, though the object itself may still exist
perfectly intact in `.git/objects/` (e.g. after the branch that reached
it was deleted).

</details>

---

**Q8.** Commit X was made a year ago; commit Y was made yesterday, as a
child of X. Both are on the same branch. Is X's reachability from that
branch's tip dependent on when it was made?

- A) Yes — older commits become unreachable after some time automatically
- B) No — reachability depends only on whether a path of parent pointers exists from the tip to that commit, regardless of dates
- C) No — but only if `git gc` has never run
- D) Yes — commits older than 30 days require the reflog to reach

<details>
<summary>Answer</summary>

**B** — reachability is purely a graph-walk question: can you get from
the tip to X by following parent pointers? Timestamps play no role at
all. A commit from years ago is exactly as "reachable" as one from five
minutes ago, provided the parent chain connects them.

</details>

---

**Q9.** You're on `feature-x`, and `git branch --merged` doesn't list
`main`, even though you believe `main` has no unique work. What is the
most likely explanation?

- A) `--merged` is broken and needs `git gc` to refresh
- B) `--merged` is relative to the CURRENT branch (HEAD); if `main` has even one commit not reachable from `feature-x`'s tip, it won't be listed
- C) `main` can never appear in another branch's `--merged` list
- D) `--merged` only works when run from `main` itself

<details>
<summary>Answer</summary>

**B** — `--merged`/`--no-merged` are always relative to HEAD, not to a
fixed idea of "main." A script or habit that trusts `--merged` from
whatever branch happens to be checked out can give a misleading answer
if `main` has moved since the comparison branch diverged.

</details>

---

**Q10.** Deleting a branch with `git branch -D` changes which of the
following?

- A) The ref graph only — which refs exist, and therefore what is reachable; the objects themselves are untouched
- B) The commit objects the branch pointed to, which are deleted from `.git/objects/`
- C) The reflog entries for every other branch in the repository
- D) Nothing changes until the next `git gc` run

<details>
<summary>Answer</summary>

**A** — `git cat-file -t` on a commit from a just-deleted
branch still returns `commit`. Deleting a branch removes exactly one
ref file — one path to reach those commits — and nothing else.

</details>

---

**Q11.** `main` and `feature` hold identical content for `config.txt`
but different content for `app.js`. You are on `main` with an uncommitted
edit. Which statement is correct?

- A) `git switch feature` always refuses while any uncommitted edit exists
- B) An uncommitted edit to `config.txt` comes along to `feature`; an uncommitted edit to `app.js` makes the switch refuse
- C) Git silently discards uncommitted edits to files that differ between the branches
- D) Both edits come along, and Git merges them into `feature`'s `app.js`

<details>
<summary>Answer</summary>

**B** — Git only refuses when carrying the
edit would overwrite different content on the target branch. Nothing is
ever discarded silently; the repair is a commit or a stash.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (11/11) | Import the Anki cards and move to Demo 11 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
