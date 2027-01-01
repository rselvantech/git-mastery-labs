# Quiz — Demo 18: Pushing & Remote Branch Management

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 19.

---

**Q1.** A plain `git push --force` overwrites a teammate's already-pushed
commit on the server's branch. What does the output say?

- A) Only the forced-update line: no error and no warning
- B) A warning that a commit was lost
- C) A request to confirm
- D) A backup is made automatically

<details>
<summary>Answer</summary>

**A** — Try it 1: `+ <h3>...<h4> main -> main (forced update)` and nothing
else.

</details>

---

**Q2.** What does `--force-with-lease` compare?

- A) The number of commits being pushed
- B) The size of the diff
- C) The server's branch against your `origin/<branch>`, asked at push time
- D) The commit messages

<details>
<summary>Answer</summary>

**C** — if they differ, "(stale info)" and nothing changes (Try it 2).

</details>

---

**Q3.** You run `git fetch`, then `git push --force-with-lease` without
reading what the fetch brought in. The server has a commit your branch does
not contain. What happens?

- A) It is accepted and the commit is removed from the server's branch
- B) It is refused with "(stale info)"
- C) It merges the commit for you
- D) It asks for confirmation

<details>
<summary>Answer</summary>

**A** — the fetch moved `origin/<branch>`, so the lease matched (Try it 2,
Task 3).

</details>

---

**Q4.** Which push refuses in the situation of Q3?

- A) `git push -f`
- B) `git push --force`
- C) `git push --force-with-lease` alone
- D) `git push --force-with-lease --force-if-includes`

<details>
<summary>Answer</summary>

**D** — "(remote ref updated since checkout)": your branch never contained
the fetched commit (Try it 2, Task 2).

</details>

---

**Q5.** After a force push removed a teammate's commit from the server,
how can it be recovered?

- A) The server restores it with `git reflog`
- B) It cannot be recovered by anyone
- C) From a clone that still has it: fetch, merge, push
- D) By running `git fetch --prune`

<details>
<summary>Answer</summary>

**C** — a bare server keeps no reflog; the teammate's clone still had the
commit (Try it 1, Task 5).

</details>

---

**Q6.** What does `git ls-remote --heads origin` do that `git branch -r`
does not?

- A) It asks the server for its branches now, instead of reading your last-fetched record
- B) It lists tags too
- C) It deletes stale branches
- D) It fetches new commits

<details>
<summary>Answer</summary>

**A** — Try it 3 and 4.

</details>

---

**Q7.** What happens if you run `git push origin --delete feature/y` when
the branch is already gone from the server?

- A) Silent success
- B) A crash
- C) It creates the branch
- D) `error: unable to delete 'feature/y': remote ref does not exist`

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 3.

</details>

---

**Q8.** Why is `git push origin --delete main` refused by the server in
this demo?

- A) Branches called `main` cannot be deleted by anyone
- B) The branch is the server's current branch (the one its `HEAD` points at)
- C) You are not logged in
- D) It needs `--force`

<details>
<summary>Answer</summary>

**B** — "deletion of the current branch prohibited" (Try it 3, Task 4).

</details>

---

**Q9.** A teammate deleted `feature/y` on the server. Your
`git branch -r` still lists `origin/feature/y` even after a plain
`git fetch`. Why?

- A) The deletion failed
- B) A plain fetch does not remove remote-tracking records; prune does
- C) You are on the wrong branch
- D) The server has not finished

<details>
<summary>Answer</summary>

**B** — Try it 4, Tasks 2 and 3.

</details>

---

**Q10.** What removes `origin/feature/y` without fetching?

- A) `git fetch`
- B) `git branch -d feature/y`
- C) `git remote prune origin`
- D) `git push origin feature/y`

<details>
<summary>Answer</summary>

**C** — it prints `Pruning origin` and `* [pruned] origin/feature/y` (Try it
4, Task 4).

</details>

---

**Q11.** In Break-Fix Command 1, a push was rejected with "(fetch first)"
and `git push --force` was run next. What was the mistake?

- A) None: force is the standard fix
- B) The force deleted the commit the server had and `dev-a` lacked
- C) `--force` is spelled `-f`
- D) `dev-a` should have deleted its branch

<details>
<summary>Answer</summary>

**B** — fetch and read what arrived first; recovery needs a clone that
still has the commit.

</details>

---

**Q12.** `git push origin :feature/y` does what?

- A) Pushes `feature/y` twice
- B) Fetches `feature/y`
- C) Renames `feature/y`
- D) The same as `git push origin --delete feature/y`

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 5.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 19 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
