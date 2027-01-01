# Quiz — Demo 27: Recovering Lost Work

> One correct answer per question unless stated otherwise.
> Target: 9 of 11 or better before moving to Demo 28.

---

**Q1.** Which commands write `ORIG_HEAD`?

- A) Only `reset`
- B) `reset`, `merge` and a rebase that replays commits
- C) Only `merge`
- D) Only `rebase`

<details>
<summary>Answer</summary>

**B** — Try it 1 and Steps 2–4.

</details>

---

**Q2.** What is the limit of `ORIG_HEAD` as a recovery tool?

- A) It expires after 24 hours
- B) It needs a network
- C) It holds one value, so the next reset, merge or rebase overwrites it
- D) It works only on `main`

<details>
<summary>Answer</summary>

**C** — Try it 2, Task 3.

</details>

---

**Q3.** Does `git log --all` show a force-deleted branch's commits?

- A) No: it walks existing refs, and the branch's ref is gone
- B) Only for annotated commits
- C) Only within 24 hours
- D) Yes, always

<details>
<summary>Answer</summary>

**A** — Step 6; the commits are still in the object database.

</details>

---

**Q4.** Why did `git reflog | grep to-delete` find the branch's commit in Step 7?

- A) The reflog stores branch names next to every commit hash
- B) `grep` reads the object database
- C) The branch was merged first
- D) `HEAD`'s reflog records each checkout with the branch name, and the commit was made while it was checked out

<details>
<summary>Answer</summary>

**D** — Three lines matched. A branch never checked out leaves no such line.

</details>

---

**Q5.** A dropped commit is still named by `HEAD`'s reflog. What does `git fsck --lost-found` do?

- A) Lists it as dangling, because it does not count reflog entries
- B) Lists nothing, as plain `git fsck` does
- C) Deletes it
- D) Recovers it into a new branch

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 1. Plain `fsck` counts reflogs and lists nothing.

</details>

---

**Q6.** You run `git reset --hard HEAD~1` and regret it at once. What is the fastest fix?

- A) `git fsck --lost-found`
- B) `git reflog expire`
- C) `git reset --hard ORIG_HEAD`
- D) There is none

<details>
<summary>Answer</summary>

**C** — `ORIG_HEAD` holds the discarded commit until another reset, merge or rebase overwrites it (Step 9).

</details>

---

**Q7.** What does `git fsck --lost-found` write for a dangling commit?

- A) A new branch
- B) A file under `.git/lost-found/commit/` named by the hash and containing it
- C) An entry in the reflog
- D) Nothing; it only prints

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2. Blob contents and tag hashes go under `other/`.

</details>

---

**Q8.** Until when can `fsck --lost-found` find a dropped commit?

- A) Only 24 hours
- B) Only while the reflog has an entry
- C) Always
- D) While the object exists: a plain `gc` keeps it for the grace period and `gc --prune=now` deletes it

<details>
<summary>Answer</summary>

**D** — Try it 2, Task 7, and Demo 24.

</details>

---

**Q9.** What is the order of the recovery tools, fastest and narrowest first?

- A) `fsck` → `reflog` → `ORIG_HEAD`
- B) `reflog` → `ORIG_HEAD` → `fsck`
- C) `ORIG_HEAD` → `reflog` → `fsck --lost-found`
- D) All three are equal

<details>
<summary>Answer</summary>

**C** — Part 4.

</details>

---

**Q10.** After `gc --prune=now`, which discarded thing is lost?

- A) A dropped stash
- B) A commit discarded by `reset --hard`
- C) An amended commit
- D) A force-deleted branch's commit made while it was checked out

<details>
<summary>Answer</summary>

**A** — Try it 3: the other three had a reflog entry in `HEAD`'s reflog.

</details>

---

**Q11.** What does a rebase onto a branch the current one already contains do to `ORIG_HEAD`?

- A) It sets it to the branch tip
- B) It leaves it as it was: nothing is replayed, so nothing is written
- C) It deletes it
- D) It sets it to the root commit

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 4. A merge that was already up to date does write it.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 11/11 | Import the Anki cards and move to Demo 28 |
| 9–10 | Review the wrong answers, then proceed |
| 7–8 | Re-read the relevant sections, retry those questions |
| Below 7 | Re-read this demo and redo the walkthrough before proceeding |
