# Quiz — Demo 20: Resolving Conflicts During Pull

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 5 milestone.

---

**Q1.** `git pull` is run on diverged branches with no strategy chosen.
What happens?

- A) It merges automatically
- B) It fetches, then stops with "Need to specify how to reconcile divergent branches"
- C) It rebases automatically
- D) It fast-forwards

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 1.

</details>

---

**Q2.** Which command integrates nothing unless your branch can simply move
forward?

- A) `git pull --no-rebase`
- B) `git pull --rebase`
- C) `git pull --no-edit`
- D) `git pull --ff-only`

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2.

</details>

---

**Q3.** After `git pull --rebase` of one local commit onto a teammate's
commit, what is true of your commit?

- A) It has a new hash: the rebase rewrote it
- B) It keeps its hash and gains a merge commit
- C) It is deleted
- D) It moves to the server's `origin/main` unchanged

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 3 (`<h2>` became `<h4>`).

</details>

---

**Q4.** In a conflict from `git pull --no-rebase`, what does the bottom
marker show?

- A) `origin/main`
- B) `FETCH_HEAD`
- C) The hash of the fetched commit, because `pull` merges it by id
- D) The name of your own branch

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 2.

</details>

---

**Q5.** The same conflict started with `git merge origin/main` after a
fetch. What does the bottom marker show?

- A) The hash of the fetched commit
- B) `HEAD`
- C) `FETCH_HEAD`
- D) `origin/main`

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 3.

</details>

---

**Q6.** In a conflict from `git pull --rebase`, which marker is your own
commit?

- A) The one labelled `HEAD`
- B) The bottom one, with a hash and a subject
- C) Neither: both are the teammate's
- D) Whichever is listed first in the file

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 2.

</details>

---

**Q7.** How do you finish after resolving a `git pull --rebase` conflict?

- A) `git add` the file, then `git rebase --continue`
- B) `git commit`
- C) `git merge --continue`
- D) `git pull` again

<details>
<summary>Answer</summary>

**A** — Try it 3, Task 3.

</details>

---

**Q8.** An identical conflict recurs after `rerere` recorded a resolution.
What happens?

- A) The merge finishes by itself
- B) Nothing; `rerere` works once
- C) The recorded content is written into the file, and you still `git add` and finish
- D) Git deletes the file

<details>
<summary>Answer</summary>

**C** — Try it 4, Tasks 3 and 4.

</details>

---

**Q9.** You turn on `rerere.enabled` after resolving a conflict, then
repeat the identical conflict. What does Git print?

- A) `Resolved 'app.js' using previous resolution.`
- B) `Recorded preimage for 'app.js'`: nothing was recorded earlier
- C) An error about `rerere`
- D) Nothing

<details>
<summary>Answer</summary>

**B** — Break-Fix, Command 3.

</details>

---

**Q10.** During an unresolved conflict, what does `git rerere diff` show?

- A) The list of all recorded resolutions
- B) The difference between two branches
- C) The staged changes
- D) The recorded conflict against the file's current content

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 2.

</details>

---

**Q11.** What is the scope of `git config rerere.enabled true`?

- A) This repository only, unless `--global` is added
- B) Every repository on the machine
- C) Only the current branch
- D) Only the current conflict

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 1 and the command introduction.

</details>

---

**Q12.** What does `git config pull.rebase false` change in a repository?

- A) A plain `git pull` is refused
- B) A plain `git pull` rebases
- C) A plain `git pull` merges, with no flag needed
- D) `git pull` only fetches

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to the Section 5 milestone |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
