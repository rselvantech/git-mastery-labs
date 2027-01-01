# Quiz — Demo 22a: .gitignore Mastery

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 22b.

---

**Q1.** You write `vendor/` and then `!vendor/pkg/file.txt`. Is the file
un-ignored?

- A) No: Git does not look inside an excluded directory
- B) Yes, a negation always wins
- C) Only if the negation comes first
- D) Only with `git add -f`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 2.

</details>

---

**Q2.** You change `vendor/` to `vendor/*` and keep `!vendor/pkg/file.txt`.
What is the result?

- A) The file is un-ignored
- B) Git reports a syntax error
- C) Only `vendor/pkg` is un-ignored
- D) The file is still ignored, by `vendor/*`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 3. `vendor/*` matches the directory `vendor/pkg`.
Re-include that directory with `!vendor/pkg/`.

</details>

---

**Q3.** What is the difference in depth between `config/` and `/config/`?

- A) None
- B) `/config/` matches at any depth
- C) `config/` matches at any depth; `/config/` only at the top
- D) Both match only at the top

<details>
<summary>Answer</summary>

**C** — Try it 3, Tasks 1 and 2.

</details>

---

**Q4.** A file is in `.gitignore` and still shows ` M` in `git status`. What
is the likely cause?

- A) A bug in Git
- B) The file is already tracked
- C) The pattern has a trailing slash
- D) `.gitignore` must be committed first

<details>
<summary>Answer</summary>

**B** — Try it 4. Untrack it with `git rm --cached`.

</details>

---

**Q5.** `git check-ignore app.js` prints nothing and exits 1, though
`app.js` is named in `.gitignore`. Why?

- A) The pattern is misspelt
- B) `-v` was not given
- C) The file is tracked, so patterns are not applied unless `--no-index` is given
- D) `.gitignore` has not been staged

<details>
<summary>Answer</summary>

**C** — Try it 4, Task 2.

</details>

---

**Q6.** Which is the correct order of ignore sources, highest first?

- A) Global file, `.git/info/exclude`, `.gitignore`
- B) `.git/info/exclude`, `.gitignore`, global file
- C) All equal
- D) `.gitignore` (nested, then parent), `.git/info/exclude`, global file

<details>
<summary>Answer</summary>

**D** — Try it 5, each neighbouring pair.

</details>

---

**Q7.** For a file that a `!` pattern re-includes, what do plain
`git check-ignore` and `git check-ignore -v` exit with?

- A) 0 and 0
- B) 1 and 1
- C) 1 and 0
- D) 0 and 1

<details>
<summary>Answer</summary>

**C** — Try it 6, Task 1: `-v` exits 0 because it found a matching pattern,
the negation.

</details>

---

**Q8.** What does `git check-ignore -v -q x.bak` do?

- A) Prints the pattern quietly
- B) Prints nothing and exits 0
- C) Exits 1
- D) Stops with `cannot have both --quiet and --verbose` and status 128

<details>
<summary>Answer</summary>

**D** — Try it 6, Task 3.

</details>

---

**Q9.** Does `git rm --cached <file>` delete the file from disk?

- A) Yes
- B) No: it removes it from the index only
- C) Only if the file is ignored
- D) Only with `-f`

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 3.

</details>

---

**Q10.** `build/` is the pattern and `build` is a regular file. Is it ignored?

- A) Yes
- B) Only if tracked
- C) Only at the top level
- D) No: a trailing slash matches directories only

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 3.

</details>

---

**Q11.** Which command lists tracked files that match an ignore pattern?

- A) `git ls-files -i -c --exclude-standard`
- B) `git status --ignored`
- C) `git check-ignore -v .`
- D) `git clean -n`

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 2.

</details>

---

**Q12.** `git add logs/debug.log` is refused because the path is ignored. After
`git add -f logs/debug.log` and a commit, what does `.gitignore` do to that
file?

- A) Ignores it again at the next status
- B) Nothing: it is tracked, so patterns no longer apply to it
- C) Deletes it
- D) Marks it `!!`

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 4 and Try it 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 22b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
