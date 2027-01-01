# Quiz — Demo 19: Pull Requests: Full Workflow

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 20.

---

**Q1.** Is a pull request a Git object like a commit or a tag?

- A) No: it is a GitHub record that points at a branch
- B) Yes: a special kind of tag
- C) Yes: it is stored in `.git/objects/`
- D) Yes: a special kind of branch

<details>
<summary>Answer</summary>

**A** — Part 1. The branch and commits exist from the push.

</details>

---

**Q2.** Which command fetches pull request 7's branch into a local branch
`pr-7`?

- A) `git clone pull/7`
- B) `git pull origin pr-7`
- C) `git fetch origin pull/7/head:pr-7`
- D) `git checkout pull/7`

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 2.

</details>

---

**Q3.** Does a default clone hold `refs/pull/*` refs?

- A) Yes, every clone fetches them
- B) No: its fetch rule copies `refs/heads/*` only
- C) Only after `git pull`
- D) Only for the checked-out branch

<details>
<summary>Answer</summary>

**B** — Try it 1, Baseline and Task 1.

</details>

---

**Q4.** The server has `receive.hideRefs refs/pull`. What does a push to
`refs/pull/1/head` print?

- A) Nothing: it is accepted
- B) `(fetch first)`
- C) `(stale info)`
- D) `! [remote rejected] ... (deny updating a hidden ref)`

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 3.

</details>

---

**Q5.** With `receive.denyNonFastForwards true` on the server, which push
is refused?

- A) An ordinary push that adds a commit
- B) `git push --force` of an amended, already-pushed commit
- C) A first push of a new branch
- D) `git fetch`

<details>
<summary>Answer</summary>

**B** — Try it 2, Tasks 2 and 5: the force is refused, and the ordinary
push is accepted.

</details>

---

**Q6.** Why is `--force-with-lease` also refused in that situation?

- A) The rule is on the server, so it applies whichever flag the push carries
- B) The lease only works on tags
- C) The lease was stale
- D) Git forbids `--force-with-lease` on `main`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 3. The lease is a check in your clone.

</details>

---

**Q7.** What does `receive.denyDeletes true` do to
`git push origin --delete feature/x`?

- A) It deletes the branch and keeps a backup
- B) It asks for confirmation
- C) It deletes only the local copy
- D) The server refuses: `(deletion prohibited)`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 4.

</details>

---

**Q8.** In a `CODEOWNERS` file, `/src/web/ @web-team` is written first and
`* @platform-team` after it. Who owns a file under `/src/web/`?

- A) `@web-team`
- B) Both teams
- C) `@platform-team`: the last matching pattern takes the most precedence
- D) Neither

<details>
<summary>Answer</summary>

**C** — GitHub's "About code owners" (documentation-based).

</details>

---

**Q9.** `@alice` is on one `CODEOWNERS` line for `*.sql` and `@bob` on the
next line for the same pattern. Who is matched?

- A) Both
- B) Neither
- C) Whoever pushed last
- D) Only `@bob`, the last owner mentioned

<details>
<summary>Answer</summary>

**D** — owners for one pattern belong on the same line (GitHub's "About code
owners", documentation-based).

</details>

---

**Q10.** What does `gh pr ready 123 --undo` do?

- A) Converts pull request 123 back to a draft
- B) Closes pull request 123
- C) Merges pull request 123
- D) Deletes the branch

<details>
<summary>Answer</summary>

**A** — from `gh pr ready --help` (gh 2.89.0); not run against a repository.

</details>

---

**Q11.** Where does GitHub look for a `CODEOWNERS` file?

- A) Only the repository root
- B) Only `.github/`
- C) `.github/`, the root, then `docs/`; the first found is used
- D) Any folder, all files merged

<details>
<summary>Answer</summary>

**C** — GitHub's "About code owners" (documentation-based).

</details>

---

**Q12.** Does a `CODEOWNERS` file alone make owner approval a requirement
for merging?

- A) Yes, once the file exists
- B) No: it requests reviews; requiring owner approval is a separate setting
- C) Only for private repositories
- D) Only for squash merges

<details>
<summary>Answer</summary>

**B** — GitHub's "About code owners" (documentation-based).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 20 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
