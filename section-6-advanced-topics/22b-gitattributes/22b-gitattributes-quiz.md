# Quiz — Demo 22b: .gitattributes Mastery

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 23a.

---

**Q1.** You add `text=auto` and commit. A tracked CRLF file did not change on
disk. What does `git ls-files --eol` show for it?

- A) `i/lf`, because the rule now applies
- B) `i/crlf`: a plain `git add -A` did not reprocess it
- C) `i/mixed`
- D) An error

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 1. `git add --renormalize .` repairs it.

</details>

---

**Q2.** Does a file staged for the first time need `--renormalize` for
`text=auto` to apply?

- A) Yes, always
- B) Only on Windows
- C) Only if it has a shebang line
- D) No: its first `git add` converts it

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2: `i/lf` with `w/crlf`.

</details>

---

**Q3.** Right after `git add --renormalize .` and a commit, what does
`git ls-files --eol` show for the file?

- A) `i/lf` and `w/crlf`
- B) `i/crlf` and `w/lf`
- C) `i/lf` and `w/lf`
- D) `i/crlf` and `w/crlf`

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 1: the index changed, the working file did not.

</details>

---

**Q4.** What decides the ending a `text=auto` file gets on checkout?

- A) Always LF
- B) Always CRLF
- C) The platform's native ending, which `core.eol` sets
- D) The ending it was committed with

<details>
<summary>Answer</summary>

**C** — Try it 2, Tasks 2 and 3: LF here, CRLF with `core.eol` set to `crlf`.

</details>

---

**Q5.** A file has `text eol=crlf`. What does a checkout write, on any
platform?

- A) LF
- B) CRLF
- C) Whatever the editor used
- D) The native ending

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 2.

</details>

---

**Q6.** With no attribute at all, what does `git diff` print for a file that
holds a NUL byte?

- A) A line diff
- B) An error
- C) Nothing
- D) `Binary files ... differ`

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 1.

</details>

---

**Q7.** What does `-diff` change for a file that looks like text?

- A) `git diff` prints `Binary files ... differ`
- B) Nothing
- C) The file is no longer tracked
- D) It is merged differently

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 2.

</details>

---

**Q8.** Both branches change different lines of a file that has `-merge`.
What happens on `git merge`?

- A) A clean merge
- B) Conflict markers in the file
- C) A conflict, and the working file is the current branch's version
- D) The merge is refused

<details>
<summary>Answer</summary>

**C** — Try it 5. There are no markers; `E-side` was missing from the file.

</details>

---

**Q9.** `*.md diff=shout` is committed, and nothing else is set. What does
`git diff` show for a changed `.md` file?

- A) An error
- B) An ordinary line diff
- C) A binary diff
- D) An upper-cased diff

<details>
<summary>Answer</summary>

**B** — Try it 6, Task 1. `diff.shout.textconv` is also needed.

</details>

---

**Q10.** You add `export-ignore` to the working `.gitattributes` and do not
commit it. Does `git archive HEAD` leave the file out?

- A) Yes
- B) No: it reads the committed file, unless `--worktree-attributes` is given
- C) Only for `.md` files
- D) Only on a tag

<details>
<summary>Answer</summary>

**B** — Try it 7, Task 2.

</details>

---

**Q11.** What does `git check-attr` print for a path no rule mentions?

- A) `unset`
- B) An error
- C) `unspecified`
- D) Nothing

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 3.

</details>

---

**Q12.** Which attribute set is the `binary` macro shorthand for?

- A) Sets `diff` and `merge`
- B) Unsets `diff`, `merge` and `text`
- C) Sets `text` and `eol`
- D) Unsets `export-ignore`

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 3.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 23a |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
