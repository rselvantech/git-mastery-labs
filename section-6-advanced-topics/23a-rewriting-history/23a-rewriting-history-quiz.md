# Quiz — Demo 23a: Rewriting History

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 23b.

---

**Q1.** After `git filter-branch` removes a file, `git log --all` still shows
the commit. Why?

- A) The filter did not run
- B) `refs/original/` still points at the old history
- C) `git log --all` ignores rewritten commits
- D) The file was renamed

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 2.

</details>

---

**Q2.** You deleted the `refs/original/` refs, and `git log --all` is clean.
What does `git cat-file -e <blob>` say?

- A) The object is present: the reflog still holds it
- B) The object is gone
- C) It is an error
- D) It depends on the branch

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 1.

</details>

---

**Q3.** Which sequence removes the old content from the repository?

- A) `git push --force`
- B) `git gc --prune=now` alone
- C) Delete the backup refs, expire the reflog, then `git gc --prune=now`
- D) Run `filter-branch` again

<details>
<summary>Answer</summary>

**C** — Try it 2: `gc` alone left it because of the reflog.

</details>

---

**Q4.** `git filter-repo` aborts with "does not look like a fresh clone". What
do you do?

- A) Run it on a fresh clone
- B) Reinstall Git
- C) Delete `.git`
- D) Nothing; it cannot be run on a repository

<details>
<summary>Answer</summary>

**A** — Try it 3. `--force` is for a repository you can replace.

</details>

---

**Q5.** After a plain `git filter-repo` run, what has happened to `origin`?

- A) It points at the rewritten history
- B) It is unchanged
- C) It is renamed `upstream`
- D) It is removed

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2. A push needs `git remote add origin` first.

</details>

---

**Q6.** What does `--sensitive-data-removal` do that a plain run does not?

- A) It rotates the credential
- B) It fetches all refs from `origin` first and prints follow-up steps
- C) It deletes the remote repository
- D) It skips the fresh-clone check

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 2.

</details>

---

**Q7.** A secret was pushed. What does GitHub's page say to do first?

- A) Rewrite history with `filter-branch`
- B) Delete the repository
- C) Revoke or rotate the secret
- D) Ask the team to re-clone

<details>
<summary>Answer</summary>

**C** — Part 1 (documentation, not run here).

</details>

---

**Q8.** In a rule file for `--replace-text`, which line replaces literal text?

- A) `sk_live_abc123xyz -> REMOVED`
- B) `literal:sk_live_abc123xyz==>REMOVED`
- C) `replace sk_live_abc123xyz REMOVED`
- D) `s/sk_live_abc123xyz/REMOVED/`

<details>
<summary>Answer</summary>

**B** — Try it 4, Task 1.

</details>

---

**Q9.** Which command stops an interactive rebase at the first commit, with
the `edit` action chosen by a script?

- A) `git rebase --continue`
- B) `git commit --amend`
- C) `git rebase -i <commit>`
- D) `GIT_SEQUENCE_EDITOR="sed -i.bak '1s/^pick/edit/'" git rebase -i --root`

<details>
<summary>Answer</summary>

**D** — Try it 5, Task 1.

</details>

---

**Q10.** After amending the first of four commits, which later commit
conflicts?

- A) All of them
- B) None
- C) Only those that change the amended lines
- D) Only the last one

<details>
<summary>Answer</summary>

**C** — Try it 5, Task 3: `Bump version` replayed cleanly, `Set mode` did not.

</details>

---

**Q11.** After the amend, which hashes changed?

- A) Only the amended commit
- B) Every commit from the amended one on
- C) None
- D) Only commits that conflicted

<details>
<summary>Answer</summary>

**B** — Try it 5, Task 5: all four were new.

</details>

---

**Q12.** After a deep amend, where is the old history still reachable?

- A) Nowhere
- B) Only on the remote
- C) In `refs/original/`
- D) In the reflog and `ORIG_HEAD`, and any branch you made

<details>
<summary>Answer</summary>

**D** — Try it 5, Task 5.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 23b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
