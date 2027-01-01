# Quiz — Demo 31: GitHub Pages & Hosting

> One correct answer per question unless stated otherwise.
> Target: 80% or above (7 of 8) before the Section 7 milestone.

---

**Q1.** A branch-publishing action succeeds and updates `gh-pages`, but the site 404s. What is the first setting to check?

- A) The repository's visibility
- B) The Pages source
- C) The workflow's `runs-on` value
- D) The branch's commit message

<details>
<summary>Answer</summary>

**B** — in the reported case the source was "GitHub Actions" (Part 1).

</details>

---

**Q2.** Which pair of permissions does the `deploy-pages` job need at minimum?

- A) `contents: write` and `pages: read`
- B) `pages: write` and `contents: write`
- C) `id-token: read` and `pages: read`
- D) `pages: write` and `id-token: write`

<details>
<summary>Answer</summary>

**D** — per the custom-workflows page and the deploy-pages README (Part 2).

</details>

---

**Q3.** What is special about the name `gh-pages`?

- A) Nothing: it is an ordinary branch that deploy tools commonly use
- B) Pages only serves a branch with that name
- C) Git protects it from deletion
- D) It must be created with `--orphan`

<details>
<summary>Answer</summary>

**A** — the page allows any branch (Part 1, Try it 1).

</details>

---

**Q4.** After `git worktree add -q --orphan -b gh-pages ../site`, what does `git ls-files` list inside `../site`?

- A) Everything on `main`
- B) Only the files in `build/`
- C) Nothing
- D) Only `package.json`

<details>
<summary>Answer</summary>

**C** — the branch starts empty (Try it 1, Task 1).

</details>

---

**Q5.** `git merge-base main gh-pages` finds no common ancestor. Why?

- A) The branches were deleted
- B) `gh-pages` was created without a parent commit, so it has its own history
- C) `main` is protected
- D) `merge-base` only works on tags

<details>
<summary>Answer</summary>

**B** — an orphan branch's first commit has no parent (Try it 1, Task 3).

</details>

---

**Q6.** A teammate commits `src/`, `package.json` and `build/` into `gh-pages`. What is wrong?

- A) Nothing, Pages looks inside `build/`
- B) The branch name is invalid
- C) There is no `index.html` at the branch root
- D) Branches cannot hold folders

<details>
<summary>Answer</summary>

**C** — `build/index.html` is one level down; publish the folder's contents (Break-Fix 1).

</details>

---

**Q7.** What does the custom-domain page say about `CNAME` files under a custom GitHub Actions workflow?

- A) A `CNAME` file must be created by hand
- B) A `CNAME` file is committed automatically
- C) The file is required and must be uppercase
- D) No file is created, and an existing one is ignored and not required

<details>
<summary>Answer</summary>

**D** — quoted in Part 4 (stored copy retrieved 2026-11-12).

</details>

---

**Q8.** Which DNS record points a subdomain at Pages?

- A) A `CNAME` record to `<user>.github.io`
- B) An `A` record to the repository name
- C) An `MX` record
- D) A `CNAME` record to `<user>.github.io/<repository>`

<details>
<summary>Answer</summary>

**A** — "excluding the repository name" (Part 4).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 8/8 | Import the Anki cards and continue to the Section 7 milestone |
| 7 | Review the wrong answer, then proceed |
| 5–6 | Re-read the relevant section, retry those questions |
| Below 5 | Re-read this demo and redo Try it 1 before proceeding |
