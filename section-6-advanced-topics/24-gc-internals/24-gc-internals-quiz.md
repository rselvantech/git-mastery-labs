# Quiz — Demo 24: GC & Internals Maintenance

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 25a.

---

**Q1.** Ten commits give 30 loose objects. After `git gc`, what changed?

- A) The 30 objects are in one pack and none are loose
- B) Twenty of the objects were deleted
- C) The commit hashes changed
- D) The working directory was compressed

<details>
<summary>Answer</summary>

**A** — Try it 1: count 0, in-pack 30, packs 1.

</details>

---

**Q2.** You drop a commit with `reset --hard` and run a plain `git gc`. Is the commit still in the object database?

- A) No, `gc` deletes it at once
- B) Only if the repository is small
- C) Yes, because the reflog still names it
- D) Yes, because `ORIG_HEAD` names it

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 1.

</details>

---

**Q3.** The reflog is expired, and you run a plain `git gc`. The dropped commit is still there. Why?

- A) The expiry did not work
- B) It is unreachable but inside the grace period
- C) Plain `gc` never deletes commits
- D) The commit is a tag

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2: kept in a separate pack until it is old enough.

</details>

---

**Q4.** Which command deletes it at once?

- A) `git gc --auto`
- B) `git prune --dry-run`
- C) `git reflog`
- D) `git gc --prune=now`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 3.

</details>

---

**Q5.** `ORIG_HEAD` names the dropped commit. Does that keep it alive through `gc --prune=now`?

- A) Yes, any file under `.git` keeps it
- B) No; it was deleted although `ORIG_HEAD` named it
- C) Only for a day
- D) Only on a bare repository

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 3.

</details>

---

**Q6.** Right after `reset --hard`, `git prune --dry-run` lists nothing. Why?

- A) `--dry-run` never lists anything
- B) The commit was already packed
- C) The reflog still names the commit
- D) `prune` needs a branch name

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 1.

</details>

---

**Q7.** A dropped commit was packed by an earlier `gc`. What does `git prune` do to it?

- A) Deletes it
- B) Nothing: `prune` handles loose objects only
- C) Unpacks it
- D) Moves it to a branch

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 4.

</details>

---

**Q8.** What does `git gc --auto` do with 1503 loose objects at the default settings?

- A) Packs them
- B) Deletes the oldest 1000
- C) Asks you to confirm
- D) Nothing: it is below the default threshold of 6700

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 1. The default is documentation-based.

</details>

---

**Q9.** What does `gc.auto=0` do?

- A) Packs everything every time
- B) Turns the automatic check off
- C) Deletes the reflog
- D) Sets the grace period to zero

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 2.

</details>

---

**Q10.** `git config gc.pruneExpire` prints nothing and exits with 1. What does that mean?

- A) The grace period is zero
- B) `gc` will never prune
- C) It is not set; Git's default (2 weeks, documented) applies
- D) The command failed

<details>
<summary>Answer</summary>

**C** — Part 1.

</details>

---

**Q11.** You removed `big.bin` in a later commit and ran `gc --prune=now`. The repository is still big. Why?

- A) The earlier commit that added it still reaches the blob
- B) `--prune=now` only works on tags
- C) `gc` cannot delete files over 1 MB
- D) The reflog was empty

<details>
<summary>Answer</summary>

**A** — Break-Fix 2.

</details>

---

**Q12.** Which file do you pass to `git verify-pack`?

- A) The `.pack` file
- B) The `.rev` file
- C) The `.idx` file
- D) The `.mtimes` file

<details>
<summary>Answer</summary>

**C** — Try it 5.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 25a |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
