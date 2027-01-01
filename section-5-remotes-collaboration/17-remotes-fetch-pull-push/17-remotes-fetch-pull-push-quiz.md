# Quiz — Demo 17: Remotes, Fetch, Pull & Push

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 18.

---

**Q1.** What three things does `git clone` set up?

- A) A remote entry, remote-tracking refs, and a tracking relationship for the local branch
- B) A new commit, a new branch, and a new tag
- C) Only a copy of the working files
- D) A `.gitignore` file and nothing else

<details>
<summary>Answer</summary>

**A** — Try it 1 read each one in `.git/config`, `packed-refs` and
`git branch -vv`.

</details>

---

**Q2.** What does the last line of `git remote show origin` tell you that
`git remote -v` does not?

- A) Nothing: they show the same information
- B) The remote's IP address
- C) The total number of commits
- D) Whether a push would be accepted right now: "(up to date)" or "(local out of date)"

<details>
<summary>Answer</summary>

**D** — it contacts the server, so it changed to "(local out of date)"
after the teammate's push, before any fetch (Try it 2).

</details>

---

**Q3.** Is `origin/main` kept up to date with the server automatically?

- A) Yes, in real time
- B) No: it moves when you fetch, pull or push; a teammate's push does not move it
- C) Only once a day
- D) Only if a webhook is configured

<details>
<summary>Answer</summary>

**B** — it is your record as of your last fetch, pull or push; `git status`
showed nothing new after the teammate's push until a fetch ran (Try it 2).

</details>

---

**Q4.** Does a plain `git fetch` change your local branch?

- A) Yes, it fast-forwards automatically
- B) Only if there are no conflicts
- C) No: only remote-tracking refs and `FETCH_HEAD` change
- D) It deletes the local branch

<details>
<summary>Answer</summary>

**C** — `main` stayed on the old commit while `origin/main` moved (Try it 3).

</details>

---

**Q5.** Your branch and `origin/main` have each moved since your last
fetch, and you run a plain `git pull` with no pull settings. What happens?

- A) It stops with "Need to specify how to reconcile divergent branches" and changes nothing
- B) It rebases silently
- C) It merges silently
- D) It force-overwrites your branch

<details>
<summary>Answer</summary>

**A** — Git will not choose between merge and rebase for you; `git pull
--no-rebase --no-edit` chose a merge (Try it 4).

</details>

---

**Q6.** You have an uncommitted edit to `notes.txt`, and the commit you are
pulling also changes `notes.txt`. What does `git pull` do?

- A) Merges the two changes automatically
- B) Aborts with "Your local changes ... would be overwritten by merge" and changes nothing
- C) Deletes your edit
- D) Stashes your edit for you

<details>
<summary>Answer</summary>

**B** — commit the edit or `git restore` it first (Try it 4, Task 2). An
edit to a different file does not block a fast-forward (Task 1).

</details>

---

**Q7.** What decides whether a rejected push says `(fetch first)` or
`(non-fast-forward)`?

- A) Whether the branch is `main`
- B) How many commits you are pushing
- C) Whether the remote is bare
- D) Whether the server's tip commit is in your repository

<details>
<summary>Answer</summary>

**D** — absent gives "(fetch first)"; present but not contained in your
branch gives "(non-fast-forward)" (Try it 5 and 6).

</details>

---

**Q8.** A push is rejected with `(non-fast-forward)`. What can you conclude?

- A) Someone rewrote shared history
- B) The server is down
- C) Your branch does not contain the server's tip, which your repository has: you diverged, or you rewrote a commit that was already pushed
- D) You must force push

<details>
<summary>Answer</summary>

**C** — plain divergence after a fetch gives it too, with nothing rewritten
(Try it 6, Task 3); `git status -sb` and `git log --all --graph` show which.

</details>

---

**Q9.** Why is a shared GitHub or GitLab remote a bare repository?

- A) A bare repository has no working directory, so pushing to a checked-out branch cannot leave files out of step with it
- B) Bare repositories clone faster
- C) Bare repositories do not support branches
- D) It is a convention with no technical reason

<details>
<summary>Answer</summary>

**A** — a normal repository refused the push with `refusing to update
checked out branch`; `server.git` accepted the same commit (Try it 7).

</details>

---

**Q10.** After a teammate pushes, `git status` on your machine says "Your
branch is up to date with 'origin/main'." Why?

- A) The teammate's push failed
- B) You are on the wrong branch
- C) Git status only reads the remote on Mondays
- D) `git status` compares with `origin/main`, your last-fetched record, which has not been refreshed

<details>
<summary>Answer</summary>

**D** — fetch first, then `git status` reports behind 1 (Try it 2, Try it
3, Break-Fix Error 2).

</details>

---

**Q11.** In Break-Fix Command 4 the push was rejected and `git pull` then
stopped with a fatal message. What is the right fix?

- A) `git push --force`
- B) Delete the local branch and clone again
- C) `git pull --no-rebase --no-edit`, then `git push`
- D) Wait and run `git pull` again

<details>
<summary>Answer</summary>

**C** — the branches diverged and Git needs you to choose; forcing would
overwrite the teammate's commit.

</details>

---

**Q12.** What does `git push -u origin feat` do that `git push origin feat`
does not?

- A) It pushes faster
- B) It also records that `feat` tracks `origin/feat`, so plain `git push` and `git pull` work
- C) It force pushes
- D) It deletes `feat` locally

<details>
<summary>Answer</summary>

**B** — `git branch -vv` then shows `[origin/feat]` (Try it 5, Task 5).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 18 |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
