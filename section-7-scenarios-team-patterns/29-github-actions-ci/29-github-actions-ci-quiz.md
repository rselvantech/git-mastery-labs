# Quiz — Demo 29: GitHub Actions CI Pipeline

> One correct answer per question unless stated otherwise.
> Target: 80% or above (7 of 8) before moving to Demo 30a.

---

**Q1.** A workflow sets both `paths` and `paths-ignore` under `push`. What does GitHub's page say?

- A) You cannot use both for the same event
- B) They combine, with `paths-ignore` winning
- C) It works only for `pull_request`
- D) `paths-ignore` is ignored

<details>
<summary>Answer</summary>

**A** — Part 1. One filter, or `paths` with `!` patterns.

</details>

---

**Q2.** A test job runs on every pull request. What makes it block a merge?

- A) Nothing; every job blocks
- B) Marking it a required status check
- C) Running it on `ubuntu-latest`
- D) Adding `--no-verify`

<details>
<summary>Answer</summary>

**B** — Part 2 and Demo 19.

</details>

---

**Q3.** By the default rules, which commit makes a minor release?

- A) `fix: login timeout`
- B) `chore: bump deps`
- C) `feat: export to csv`
- D) `docs: readme`

<details>
<summary>Answer</summary>

**C** — Part 3, Try it 2, Task 1. `fix` is patch; `chore` and `docs` match no rule.

</details>

---

**Q4.** Which statement about the `GITHUB_TOKEN` default is correct?

- A) Every repository has been read-only since 2 February 2023
- B) Every repository is still read/write
- C) The default can only be changed by GitHub staff
- D) Existing repositories were not changed, and a new repository in an organization inherits the organization's setting

<details>
<summary>Answer</summary>

**D** — Part 4.

</details>

---

**Q5.** `git clone --depth 1` of a repository with an older tag, then `git describe --tags`. What prints?

- A) `fatal: No names found, cannot describe anything.`
- B) The tag name
- C) The commit count
- D) Nothing, with exit status 0

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 1.

</details>

---

**Q6.** Why does a GitHub-only `semantic-release` config list its plugins?

- A) `@semantic-release/github` is not a default
- B) The npm plugin is in the default list and wants npm authentication
- C) Plugins can only be listed, never defaulted
- D) `commit-analyzer` needs a token

<details>
<summary>Answer</summary>

**B** — Part 3.

</details>

---

**Q7.** `chore:` and `docs:` commits are merged and no release appears. What is the explanation?

- A) The workflow is broken
- B) The token is read-only
- C) They match no default rule, so no release type applies
- D) `semantic-release` ignores `main`

<details>
<summary>Answer</summary>

**C** — Part 3, Break-Fix 3.

</details>

---

**Q8.** A required check stays "Pending" on a pull request that touches only `README.md`. The workflow has `paths: ['src/**']`. Why?

- A) GitHub Actions is down
- B) `README.md` is a protected file
- C) Required checks need two reviewers
- D) The workflow was skipped by path filtering, and a skipped workflow's checks stay Pending

<details>
<summary>Answer</summary>

**D** — Part 2, Break-Fix 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 8/8 | Import the Anki cards and move to Demo 30a |
| 7 | Review the wrong answer, then proceed |
| 5–6 | Re-read the relevant sections, retry those questions |
| Below 5 | Re-read this demo and redo the Try it units before proceeding |
