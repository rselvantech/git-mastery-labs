# Quiz — Demo 25b: Husky, lint-staged & commitlint

> One correct answer per question unless stated otherwise.
> Target: 80% or above before the Section 6 milestone.

---

**Q1.** What does `husky init` set `core.hooksPath` to?

- A) `.git/hooks`
- B) `.husky`
- C) `.husky/_`
- D) `node_modules/.bin`

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 2.

</details>

---

**Q2.** Why is `.husky/_` not committed?

- A) Git never tracks folders that start with `_`
- B) It contains a `.gitignore` with `*`
- C) It is listed in `.git/info/exclude`
- D) `npm` deletes it before every commit

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 3.

</details>

---

**Q3.** A `.husky/pre-commit` file has no executable bit. What happens at commit?

- A) It is ignored with a hint
- B) It runs, because the stub runs it with `sh`
- C) The commit is blocked
- D) Husky sets the bit on the first run

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 1.

</details>

---

**Q4.** What does `git commit -n` do with a failing Husky `pre-commit`?

- A) Runs it as a dry run
- B) Runs it and ignores the result
- C) Skips it
- D) Asks for confirmation

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 3 (`-n` is `--no-verify` on commit).

</details>

---

**Q5.** A teammate cloned and ran `npm install --ignore-scripts`. What is `core.hooksPath`?

- A) `.husky/_`
- B) `.husky`
- C) Empty and unset
- D) `.git/hooks`

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 2.

</details>

---

**Q6.** Which script in `package.json` applies Husky's setting after `npm install`?

- A) `postinstall`
- B) `husky`
- C) `test`
- D) `prepare`

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2; Try it 3, Task 3.

</details>

---

**Q7.** What does `HUSKY=0` do?

- A) Skips Husky's setup and Husky's hooks
- B) Only skips the setup
- C) Only skips hooks at commit time
- D) Deletes `.husky`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 3; Try it 3, Task 4.

</details>

---

**Q8.** Which hook does `--no-verify` not skip?

- A) `pre-commit`
- B) `commit-msg`
- C) `pre-merge-commit`
- D) `prepare-commit-msg`

<details>
<summary>Answer</summary>

**D** — Try it 4; githooks page.

</details>

---

**Q9.** Which Git hook is commitlint wired to?

- A) `commit-msg`
- B) `pre-commit`
- C) `pre-push`
- D) `post-commit`

<details>
<summary>Answer</summary>

**A** — Part 1 (documentation-based).

</details>

---

**Q10.** What appears after the failing hook script's own output?

- A) Nothing
- B) `husky - <hook> script failed (code N)`
- C) A stack trace
- D) `git: hook rejected the commit`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q11.** After `husky init`, an executable script in `.git/hooks/pre-commit` ...

- A) runs before the Husky hook
- B) runs after the Husky hook
- C) no longer runs
- D) is moved to `.husky`

<details>
<summary>Answer</summary>

**C** — Break-Fix 1.

</details>

---

**Q12.** Is lint-staged itself a Git hook?

- A) Yes, it installs `pre-commit`
- B) Yes, it replaces Husky
- C) No, it runs only on `git push`
- D) No, you call it from a hook such as `.husky/pre-commit`

<details>
<summary>Answer</summary>

**D** — Part 1 (documentation-based).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to the Section 6 milestone |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
