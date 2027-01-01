# Quiz — Demo 15: Rebasing: How It Actually Works

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 16.

---

**Q1.** After `git rebase main`, does the replayed commit keep its
original hash?

- A) No — every replayed commit gets a new hash, even with identical content
- B) Yes, hashes are preserved during a rebase
- C) Only the first commit in the range keeps its hash
- D) Only if `--keep-hash` is passed

<details>
<summary>Answer</summary>

**A** — Try it 1: identical file content produced a completely
different hash before and after rebasing, the same pattern as `amend`
from Demo 08.

</details>

---

**Q2.** What does a fully rebased branch's history look like in
`git log --graph`, compared to a merged one?

- A) Identical — no visible difference
- B) Completely linear — no trace a branch ever diverged
- C) It shows a special "rebased" marker
- D) It always has more commits than a merge would

<details>
<summary>Answer</summary>

**B** — the same "no trace" property as a fast-forward merge (Demo 13);
a real merge commit, by contrast, explicitly records the divergence.

</details>

---

**Q3.** In an interactive rebase plan, what does changing a commit's
action to "drop" do?

- A) Marks it for a future rebase
- B) Reverts it with a new commit
- C) Excludes it entirely from the resulting history
- D) Squashes it into the very first commit only

<details>
<summary>Answer</summary>

**C** — Try it 3: the dropped commit is completely gone from the
resulting history, not just hidden.

</details>

---

**Q4.** A rebase produces a conflict mid-replay. How is it resolved?

- A) A completely different mechanism from merge conflicts
- B) `git rebase --fix` is required
- C) Rebase conflicts cannot be resolved; only `--abort` works
- D) The identical marker/staging mechanics as Demo 14 — edit, `git add`, then `git rebase --continue`

<details>
<summary>Answer</summary>

**D** — Try it 3: identical conflict markers and stage behavior;
only the follow-up command differs (`--continue` instead of `commit`).

</details>

---

**Q5.** Why is the golden rule of rebasing described as the same risk as
`amend`, just at scale?

- A) Both give commits new hashes on the same/new parent chain — anyone who already has the originals ends up with a diverged history
- B) They are unrelated risks that happen to share a warning
- C) Rebase is always more dangerous than amend, for unrelated reasons
- D) The golden rule only applies to rebase, not amend

<details>
<summary>Answer</summary>

**A** — the identical divergence mechanism, shown for `amend` in
Demo 08 and again in Try it 4 for a rebased branch with a real second clone.

</details>

---

**Q6.** What two real failure modes occur when a rebased, already-shared
history is pushed or pulled?

- A) Both fail with the exact same generic error
- B) Pull fails with a "divergent branches" message; push is rejected as non-fast-forward
- C) Neither fails — Git merges them automatically
- D) Only push fails; pull always succeeds silently

<details>
<summary>Answer</summary>

**B** — both shown in Try it 4: the push is rejected, and after a force
push the teammate's pull fails.

</details>

---

**Q7.** `git rebase --onto main feature-base feature-topic` — what
happens to `feature-base`'s own commit?

- A) It's included in the rebased result
- B) It becomes the new base for `main`
- C) It's excluded entirely — genuinely absent from the resulting branch
- D) It's merged in as a separate commit

<details>
<summary>Answer</summary>

**C** — Try it 5: a file introduced only by `feature-base`'s
commit was completely absent from `feature-topic`'s working directory
after the `--onto` rebase.

</details>

---

**Q8.** What are the three ways to exit a rebase conflict?

- A) `--fix`, `--resolve`, `--done`
- B) `--merge`, `--rebase`, `--reset`
- C) Only `--abort` exists for rebase
- D) `--continue`, `--skip`, `--abort`

<details>
<summary>Answer</summary>

**D** — `--continue` resumes after resolving, `--skip` drops the
current commit and moves on, `--abort` cancels entirely back to the
pre-rebase state.

</details>

---

**Q9.** Per Demo 15's Decision Guide, what is the single question that
decides rebase vs. merge before any other factor?

- A) Which command has fewer keystrokes
- B) Has this branch already been shared with anyone else?
- C) How many commits are on the branch
- D) Whether the branch has a merge conflict already

<details>
<summary>Answer</summary>

**B** — shared branches require merge, full stop (the golden rule);
unshared branches can safely use either, rebase giving the cleaner
history.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import the Anki cards and move to Demo 16 |
| 80–99% (8/9) | Review the wrong answers, then proceed |
| 60–79% (6–7/9) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/9) | Re-read this demo and redo the walkthrough before proceeding |
