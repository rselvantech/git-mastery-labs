# Quiz — Demo 23b: BFG Repo-Cleaner

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 24.

---

**Q1.** What does BFG's `--delete-files` match on?

- A) A full path from the top of the repository
- B) A name or glob, never a path
- C) The file's contents
- D) The file's size

<details>
<summary>Answer</summary>

**B** — Part 1 (documentation-based: BFG's option check rejects a `/`).

</details>

---

**Q2.** In Try it 2, which command removed both `config.js` files?

- A) `git filter-repo --path config.js --invert-paths`
- B) `git filter-repo --use-base-name --path config.js --invert-paths`
- C) `git filter-repo --path vendor/legacy/config.js --invert-paths`
- D) `git rm config.js`

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 2.

</details>

---

**Q3.** By default, what does BFG do with a secret that is in the latest commit?

- A) Removes it with the rest
- B) Leaves it: the blobs in the latest commit are protected
- C) Stops with an error
- D) Moves it to a new branch

<details>
<summary>Answer</summary>

**B** — Part 1 (usage page and source; not run here).

</details>

---

**Q4.** What did `git filter-repo --strip-blobs-bigger-than 1K` do to a big
file in the latest commit (Try it 3)?

- A) Kept it
- B) Moved it to LFS
- C) Asked first
- D) Removed it

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2: `filter-repo` has no protection.

</details>

---

**Q5.** Does BFG's source check that the repository is a mirror clone?

- A) Yes, and refuses otherwise
- B) Yes, but only a warning
- C) No: the usage page recommends it
- D) Only for repositories over 1 GB

<details>
<summary>Answer</summary>

**C** — Part 1.

</details>

---

**Q6.** What did a plain `git push` from the mirror in Try it 1 do?

- A) Pushed `main` only
- B) Was refused
- C) Pushed only new refs
- D) Forced `main` and deleted `feature` on the server

<details>
<summary>Answer</summary>

**D** — Try it 1, Task 2.

</details>

---

**Q7.** After the refs moved in a mirror, `git cat-file -e` still found the
secret. What held it?

- A) The reflog
- B) The tag `v1`
- C) The working folder
- D) The index

<details>
<summary>Answer</summary>

**B** — Try it 5, Task 1. A bare mirror had no reflog.

</details>

---

**Q8.** After a forced push of cleaned history, is the old blob gone from the
server?

- A) Yes, immediately
- B) Only for tags
- C) No: the server's objects stay until its own cleanup
- D) Only with `--aggressive`

<details>
<summary>Answer</summary>

**C** — Part 3, Step 6.

</details>

---

**Q9.** What is the default replacement text for `--replace-text`?

- A) Nothing
- B) `REDACTED`
- C) `XXXX`
- D) `***REMOVED***`

<details>
<summary>Answer</summary>

**D** — Try it 4 (BFG's page names the same default).

</details>

---

**Q10.** What does a BFG size strip leave in place of a blob (per its source)?

- A) A `<name>.REMOVED.git-id` file
- B) An empty file with the same name
- C) A symbolic link
- D) Nothing

<details>
<summary>Answer</summary>

**A** — Part 1 (documentation-based).

</details>

---

**Q11.** Which Java does BFG's usage page ask for?

- A) Java 6
- B) Java 8 only
- C) Java 11 or later
- D) Any version

<details>
<summary>Answer</summary>

**C** — Prerequisites.

</details>

---

**Q12.** Why was BFG not run in this review?

- A) It does not work on Linux
- B) The jar could not be downloaded from Maven Central in the container
- C) It requires a licence
- D) It needs Python

<details>
<summary>Answer</summary>

**B** — hence the documentation-based labels and the stand-ins.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 24 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
