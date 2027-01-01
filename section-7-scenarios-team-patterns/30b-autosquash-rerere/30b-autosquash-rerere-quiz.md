# Quiz — Demo 30b: Autosquash, rerere in a Rebase & Squashing at GitHub

> One correct answer per question unless stated otherwise.
> Target: 80% or above (8 of 10) before the Section 7 milestone.

---

**Q1.** What does `--autosquash` do to a `fixup!` commit in the todo list?

- A) Deletes it and applies its changes to the last commit
- B) Moves it under its target and changes `pick` to `fixup`
- C) Moves it to the end and keeps `pick`
- D) Changes `pick` to `fixup` but leaves it in place

<details>
<summary>Answer</summary>

**B** — both changes happen at rebase time (Try it 1).

</details>

---

**Q2.** Which message does the result keep after a `fixup`?

- A) Both messages, combined
- B) The fix commit's message
- C) A new message from the editor
- D) The target commit's message only

<details>
<summary>Answer</summary>

**D** — `fixup` drops the fix commit's message (Try it 2, Step 3).

</details>

---

**Q3.** With `rebase.autosquash true`, what does a plain `git rebase --root` (no `-i`) do to a `fixup!` commit?

- A) Leaves it where it is
- B) Folds it into its target
- C) Moves it but keeps `pick`
- D) Stops with an error

<details>
<summary>Answer</summary>

**A** — the setting reaches `rebase -i` only (Try it 3, Task 3).

</details>

---

**Q4.** Which statement about `git rebase --autosquash` without `-i` is correct?

- A) It never works
- B) It works only with `rebase.autosquash true`
- C) It works from Git 2.44; on 2.43.0 the `fixup!` commit stays
- D) It works only with the apply backend

<details>
<summary>Answer</summary>

**C** — per the 2.44 release notes, and replayed on both versions (Step 5).

</details>

---

**Q5.** What happens with `git config rebase.autosquash always`?

- A) It autosquashes every rebase
- B) It is treated as `true`
- C) It is ignored silently
- D) The next rebase stops with a fatal error about a bad boolean value

<details>
<summary>Answer</summary>

**D** — the setting takes only true or false (Try it 3, Task 4).

</details>

---

**Q6.** `git commit --fixup HEAD` is run when the bug is in `HEAD~1`. Where does the fix end up after autosquash?

- A) In the commit holding the bug
- B) In the tip commit, which `HEAD` named
- C) In a new commit
- D) Nowhere; autosquash refuses

<details>
<summary>Answer</summary>

**B** — the label names the commit you pointed at (Break-Fix 1).

</details>

---

**Q7.** A hand-written commit with subject `fixup! feat: add logn` is rebased with `--autosquash`. Its action is:

- A) `fixup`, under `feat: add login`
- B) `drop`
- C) `pick`, left at the end
- D) `squash`

<details>
<summary>Answer</summary>

**C** — no earlier subject matches the text after `fixup! ` (Break-Fix 2).

</details>

---

**Q8.** `rerere` has just reapplied a resolution during a rebase. What does `git rerere status` print?

- A) Nothing, while `git status` still shows the path unmerged
- B) The path, until `git add` runs
- C) The path, with the word `resolved`
- D) An error

<details>
<summary>Answer</summary>

**A** — `rerere` is done; the index is not (Try it 4, Task 4).

</details>

---

**Q9.** You resolved a conflict, then ran `git config rerere.enabled true`, then met the same conflict again. What happens?

- A) The first resolution is reapplied
- B) Git asks which resolution to use
- C) The rebase fails with a fatal error
- D) The conflict stops the rebase again, with no earlier resolution to reuse

<details>
<summary>Answer</summary>

**D** — nothing was recorded the first time (Break-Fix 3).

</details>

---

**Q10.** Per GitHub's pull-request-merges page, how are pull requests with squashed commits merged?

- A) Using the fast-forward option
- B) Using `--no-ff`
- C) With a merge commit that has two parents
- D) By rebasing each commit

<details>
<summary>Answer</summary>

**A** — quoted in Part 3; stored copy retrieved 2026-12-15.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 10/10 | Import the Anki cards and continue to Demo 31 |
| 8–9 | Review the wrong answer(s), then proceed |
| 6–7 | Re-read the relevant section, retry those questions |
| Below 6 | Re-read this demo and redo the walkthrough before proceeding |
