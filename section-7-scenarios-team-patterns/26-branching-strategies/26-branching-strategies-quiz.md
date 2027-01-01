# Quiz — Demo 26: Branching Strategies

> One correct answer per question unless stated otherwise.
> Target: 10 of 12 or better before moving to Demo 27.

---

**Q1.** How many long-lived branches does Git Flow use?

- A) Two — `main` and `develop`
- B) One
- C) Three
- D) It varies per team, no standard

<details>
<summary>Answer</summary>

**A** — Steps 1–9: `feature/*` and `release/*` are temporary, branching off and merging back into `develop`.

</details>

---

**Q2.** Why is a Git Flow release branch merged into both `main` and `develop`?

- A) Only `main` needs the merge
- B) Git requires every branch to merge into `develop`
- C) Otherwise `develop` would lack the release's stabilization commit
- D) To create a conflict on purpose

<details>
<summary>Answer</summary>

**C** — Step 8; skipping it (Break-Fix 1, Try it 2) leaves `develop` without the bump and raises no error.

</details>

---

**Q3.** How many long-lived branches does GitHub Flow use?

- A) Two
- B) One — `main`
- C) Three
- D) It requires `develop` too

<details>
<summary>Answer</summary>

**B** — Steps 10–13: no `develop`, no `release/*`.

</details>

---

**Q4.** Which flag gave this demo's Trunk-Based repository a history with no merge commits?

- A) `--no-ff`
- B) `--squash`
- C) `--abort`
- D) `--ff-only`

<details>
<summary>Answer</summary>

**D** — Steps 14–18. It is the demo's choice: the Trunk-Based sources read do not require it.

</details>

---

**Q5.** You run `git commit -am "add flags"` right after creating a new, never-added file. What happens?

- A) It commits the file
- B) It creates the file if missing
- C) It fails with `nothing added to commit but untracked files present`, exit status 1
- D) It only works with `--force`

<details>
<summary>Answer</summary>

**C** — Try it 4 and Step 16: `-a` stages tracked files only; `git add` first.

</details>

---

**Q6.** How does the demo keep unfinished work from being used in the Trunk-Based repository?

- A) A flag file that defaults to off, merged to `main` right away
- B) A long-lived feature branch
- C) It does not allow unfinished work
- D) A `release/*` branch

<details>
<summary>Answer</summary>

**A** — Step 17 (Git side only; the application's flag logic was not shown).

</details>

---

**Q7.** What does Git Flow's own article say about supporting several released versions in parallel?

- A) It gives a step-by-step procedure
- B) It forbids it
- C) It requires one `main` branch for every released version
- D) It has no procedure for it; the 2020 note says the model may fit such teams

<details>
<summary>Answer</summary>

**D** — Part 1 (documentation-based). This demo builds no patch to an older release.

</details>

---

**Q8.** After `git merge --no-ff b` and `git branch -d b`, how do you still reach `b`'s last commit?

- A) You cannot
- B) `main^2`, the merge commit's second parent
- C) `main~2`
- D) `git switch b`

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 3.

</details>

---

**Q9.** What is the graph-level difference between this demo's GitHub Flow and Trunk-Based repositories?

- A) They are identical
- B) GitHub Flow never uses branches
- C) `--no-ff` gave a diamond per branch; `--ff-only` gave a straight line
- D) Trunk-Based always uses more branches

<details>
<summary>Answer</summary>

**C** — Step 13 against Step 18. GitHub's squash and rebase merges also fast-forward, so the shape follows the merge method.

</details>

---

**Q10.** What does the 2020 note on Git Flow's article suggest for a team doing continuous delivery?

- A) A much simpler workflow, like GitHub flow
- B) More `release/*` branches
- C) A second `develop` branch
- D) Longer-lived feature branches

<details>
<summary>Answer</summary>

**A** — Part 1 (documentation-based).

</details>

---

**Q11.** You run `git merge --ff-only late-fix` after `main` gained a commit `late-fix` lacks. What happens?

- A) A merge commit is made anyway
- B) It prints `fatal: Not possible to fast-forward, aborting.`, exits 128 and changes nothing
- C) It rebases `late-fix` automatically
- D) It discards the new commit on `main`

<details>
<summary>Answer</summary>

**B** — Try it 3 and Step 19; rebase `late-fix` onto `main` and retry (Step 20).

</details>

---

**Q12.** According to GitHub's page on merging pull requests, which pull requests use fast-forward merging instead of `--no-ff`?

- A) All of them
- B) Draft ones
- C) None
- D) Squashed or rebased ones

<details>
<summary>Answer</summary>

**D** — Part 1 (documentation-based; GitHub was not used in this demo).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 12/12 | Import the Anki cards and move to Demo 27 |
| 10–11 | Review the wrong answers, then proceed |
| 8–9 | Re-read the relevant sections, retry those questions |
| Below 8 | Re-read this demo and redo the walkthrough before proceeding |
