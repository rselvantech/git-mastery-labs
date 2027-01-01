# Quiz — Demo 21a: Git Tags & Semantic Versioning

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 21b.

---

**Q1.** What does `git cat-file -t` report for a lightweight tag and for an
annotated tag?

- A) Lightweight: `commit`. Annotated: `tag`
- B) Both report `tag`
- C) Both report `commit`
- D) Lightweight: `tag`. Annotated: `commit`

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 1.

</details>

---

**Q2.** After tagging a release and running a normal `git push`, does the tag
reach the remote?

- A) Yes, always
- B) Only annotated tags are sent
- C) No: tags need an explicit push
- D) Only if the tag is on `HEAD`

<details>
<summary>Answer</summary>

**C** — Try it 5, Task 1.

</details>

---

**Q3.** `git tag -n` is run on a repository with one lightweight tag and one
annotated tag. Where does each tag's message come from?

- A) Both come from the tag's own message field
- B) Lightweight: the commit's message. Annotated: its own message
- C) Both come from the commit's message
- D) Lightweight tags cannot be listed with `-n`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q4.** Tags `v1.0.0`, `v1.0.1` and `v2.0.0` exist. What does
`git tag -l "v1.*"` print?

- A) All three
- B) Only `v1.0.0`
- C) `v1.0.0` and `v1.0.1`
- D) Nothing: `-l` needs an exact name

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 1: the pattern is a glob.

</details>

---

**Q5.** Tags `v1.2.0` and `v1.10.0` exist. How does `git tag` order them, and
what lists them as versions?

- A) `v1.2.0` first; no option is needed
- B) `v1.10.0` first; `--sort=version:refname` puts `v1.2.0` first
- C) `v1.10.0` first; `-n` puts `v1.2.0` first
- D) Git refuses to list them together

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 3.

</details>

---

**Q6.** In SemVer, what justifies a **MAJOR** bump?

- A) A change that breaks existing use of the software
- B) A backward-compatible bug fix
- C) A backward-compatible new feature
- D) Any commit, as long as it is tagged

<details>
<summary>Answer</summary>

**A** — Part 1. This is the boundary that package managers rely on.

</details>

---

**Q7.** Can you create an annotated tag on a commit that is not `HEAD`?

- A) No: tags can only be made on `HEAD`
- B) Only lightweight tags can
- C) Only after checking that commit out
- D) Yes: pass a commit reference after the message

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 1: `git tag -a v0.9.0 -m "retroactive tag" HEAD~1`.

</details>

---

**Q8.** Only a lightweight tag `v1.0.0` exists. What does a plain
`git describe` do?

- A) Prints `v1.0.0`
- B) Prints `v1.0.0-0-g` and a hash
- C) Stops with "No annotated tags can describe" and suggests `--tags`
- D) Stops with "No names found"

<details>
<summary>Answer</summary>

**C** — Try it 4, Task 2. "No names found" is what it says when there are no
tags at all (Task 1).

</details>

---

**Q9.** `git tag -d v1.0.0` succeeds in your repository. The same tag was
already pushed. What is true?

- A) It is deleted on the remote as well
- B) It stays on the remote until `git push origin --delete v1.0.0`
- C) It is deleted on the remote at your next `git push`
- D) The deletion is refused

<details>
<summary>Answer</summary>

**B** — Try it 5, Task 4.

</details>

---

**Q10.** What does `git tag -v` print for a valid annotated tag that was never
signed?

- A) `Good signature`
- B) Nothing, and it succeeds
- C) `fatal: not a valid tag`
- D) The tag's contents, then `error: no signature found`

<details>
<summary>Answer</summary>

**D** — Try it 6, Task 5.

</details>

---

**Q11.** Where does the GPG signature of a tag made with `git tag -s` live?

- A) Inside the tag object, after the message
- B) In a separate `.sig` file in the repository
- C) In Git's config file
- D) On the remote, added at push time

<details>
<summary>Answer</summary>

**A** — Try it 6, Task 3. It is also why a changed copy of the object reports
`BAD signature` (Task 6).

</details>

---

**Q12.** A branch and a tag share one name. `git switch <name>` and then
`git log -1 <name>` are run. What happens?

- A) Git refuses both with a fatal error
- B) Both use the branch
- C) Both use the tag
- D) Each prints an ambiguity warning; `switch` uses the branch and `log` uses the tag

<details>
<summary>Answer</summary>

**D** — Break-Fix, Command 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 21b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
