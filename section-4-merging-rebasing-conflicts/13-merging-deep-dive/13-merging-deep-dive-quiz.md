# Quiz — Demo 13: Merging Deep Dive — All Merge Types

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 14.

---

**Q1.** What question does `git merge` answer first, before deciding
whether to fast-forward or create a merge commit?

- A) Which branch has more commits
- B) Whether the target branch is already an ancestor of the branch being merged in
- C) Whether the working directory is clean
- D) Whether the remote is reachable

<details>
<summary>Answer</summary>

**B** — the exact ancestry test from `git merge-base --is-ancestor`
(Demo 10). This determines whether a fast-forward is even possible.

</details>

---

**Q2.** A fast-forward merge just happened. How many parents does the
resulting `HEAD` commit have?

- A) One
- B) Zero
- C) Two
- D) It varies

<details>
<summary>Answer</summary>

**A** — no new commit is created at all; the branch pointer simply
moves to the existing commit, which has whatever parent count it
already had (one, in the normal case).

</details>

---

**Q3.** What does `--no-ff` change about a merge that would otherwise
fast-forward?

- A) Nothing — it's a no-op in that case
- B) It refuses to merge at all
- C) It forces a real merge commit with two parents, even though a fast-forward was possible
- D) It squashes the changes instead

<details>
<summary>Answer</summary>

**C** — Try it 3 shows the resulting commit has two parent lines, unlike
the single-parent result a plain fast-forward would have produced. That second
parent is also why `git revert` on this merge needs `-m` (Try it 3, Task 4).

</details>

---

**Q4.** `git merge --squash <branch>` was just run. What is true
immediately afterward?

- A) A new commit exists with two parents
- B) Changes are staged, but no commit has been made yet
- C) The merge failed silently
- D) The source branch was deleted

<details>
<summary>Answer</summary>

**B** — `--squash` always stops at staging, by design. A separate
`git commit` is required to finalize it.

</details>

---

**Q5.** After finishing a squash merge with a follow-up commit, how many
parents does that commit have?

- A) Two — one for each branch
- B) Zero
- C) It depends on how many commits were on the squashed branch
- D) One — structurally identical to an ordinary commit

<details>
<summary>Answer</summary>

**D** — shown by `git cat-file -p HEAD | grep parent` in Try it 5: exactly one
parent line, with no record that a merge or separate branch was involved.

</details>

---

**Q6.** `git merge --ff-only <branch>` fails with "Not possible to
fast-forward, aborting." What does this indicate?

- A) The branches have genuinely diverged, and this is the correct, intended refusal
- B) A bug in Git
- C) The branch doesn't exist
- D) There are uncommitted changes

<details>
<summary>Answer</summary>

**A** — this is `--ff-only`'s entire purpose: refuse rather than
silently create a merge commit when a real fast-forward isn't possible.

</details>

---

**Q7.** Two branches each modified a different function in the same
file since diverging. What happens on a default `git merge`?

- A) A conflict, requiring manual resolution
- B) The merge is refused
- C) A real 3-way merge succeeds automatically, combining both changes
- D) Only one branch's change survives

<details>
<summary>Answer</summary>

**C** — Try it 4: since the changes don't touch the same lines,
Git combines both automatically into a two-parent merge commit with no
conflict.

</details>

---

**Q8.** What is Git's current default merge strategy, visible in real
merge output as "Merge made by the '___' strategy"?

- A) recursive
- B) resolve
- C) octopus
- D) ort

<details>
<summary>Answer</summary>

**D** — `ort`, the default since Git 2.34 (2021; added in 2.33), replacing the
previously-default `recursive` strategy.

</details>

---

**Q9.** `git merge feature/ff` just fast-forwarded `main`. On `main`, what
does `git branch --merged` list?

- A) Only `main`
- B) Nothing
- C) Both `feature/ff` and `main`
- D) Only `feature/ff`

<details>
<summary>Answer</summary>

**C** — `--merged` lists every branch whose tip is already an ancestor of
the current branch, and after a fast-forward that includes `feature/ff`
(Try it 2, Task 3). `--no-merged` would print nothing.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import Anki cards, move to Demo 14 |
| 80–99% (8/9) | Review the wrong answers, then proceed |
| 60–79% (6–7/9) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/9) | Re-read this demo and redo the walkthrough before proceeding |
