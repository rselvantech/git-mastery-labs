# Quiz — Demo 30a: Git Worktree & Sparse-Checkout

> One correct answer per question unless stated otherwise.
> Target: 80% or above (8 of 10) before moving to Demo 30b.

---

**Q1.** A second worktree's `.git` is:

- A) A full copy of the repository's `.git` folder
- B) A file that points into the main repository's `.git`
- C) A symbolic link to the working files
- D) Missing

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 2.

</details>

---

**Q2.** `hotfix` is checked out in one worktree. What does `git switch hotfix` do in another?

- A) Takes it over silently
- B) Creates a conflict
- C) Detaches `HEAD`
- D) Refuses and names the worktree that holds it

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 3.

</details>

---

**Q3.** Which command makes a new branch and its worktree together?

- A) `git worktree add -b <new> <path>`
- B) `git worktree add <path> <new>`
- C) `git worktree new <path>`
- D) `git branch <new> --worktree <path>`

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 4.

</details>

---

**Q4.** `git worktree remove` is run on a worktree with a modified tracked file. What happens?

- A) The change is stashed and the worktree removed
- B) The worktree is removed and the change is lost
- C) The branch is deleted too
- D) It refuses unless `--force` is given

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 1.

</details>

---

**Q5.** After a clean `git worktree remove`, what is true of its branch?

- A) It is deleted
- B) It is still there, with its commits
- C) It is renamed
- D) It is merged into `main`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q6.** You `rm -rf` a worktree folder, and `git switch <its-branch>` says the branch is in use. What clears it?

- A) `git worktree prune`
- B) `git gc`
- C) `git reset --hard`
- D) Nothing; the branch is lost

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 4.

</details>

---

**Q7.** After `git sparse-checkout set frontend`, what does `git ls-files` show?

- A) Only the `frontend` files
- B) Nothing
- C) Every tracked file, including those not on disk
- D) The files on disk plus a warning

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 2.

</details>

---

**Q8.** What is the difference between `sparse-checkout set` and `add`?

- A) None
- B) `add` replaces and `set` extends
- C) `set` makes the list exactly what is given; `add` extends the current list
- D) `set` works only once

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 3.

</details>

---

**Q9.** Why does the demo use `set` and not `init --cone`?

- A) `init` does not exist
- B) `set` is faster
- C) `init` removes history
- D) The page calls `init` deprecated, and `set` alone turns cone mode on

<details>
<summary>Answer</summary>

**D** — Part 2 and Try it 3, Task 1.

</details>

---

**Q10.** `git sparse-checkout set fronted` (a typo) leaves only top-level files. What explains the missing error?

- A) Git does not check that the directory exists
- B) The command failed silently and changed nothing
- C) `fronted` is a reserved name
- D) Cone mode only works with two directories

<details>
<summary>Answer</summary>

**A** — Try it 3, Task 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 10/10 | Import the Anki cards and move to Demo 30b |
| 8–9 | Review the wrong answers, then proceed |
| 6–7 | Re-read the relevant sections, retry those questions |
| Below 6 | Re-read this demo and redo the Try it units before proceeding |
