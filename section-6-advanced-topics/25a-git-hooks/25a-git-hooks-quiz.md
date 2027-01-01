# Quiz — Demo 25a: Git Hooks Fundamentals

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 25b.

---

**Q1.** What decides whether a hook stops the command it is attached to?

- A) Its file name alone
- B) Whether it prints anything
- C) A setting per hook in `.git/config`
- D) Its exit status: non-zero aborts, zero allows

<details>
<summary>Answer</summary>

**D** — Try it 1: exit 1 left the log unchanged.

</details>

---

**Q2.** A hook file exists but has no executable bit. What happens on `git commit`?

- A) The commit is blocked as a precaution
- B) Git runs it through a default shell
- C) Git skips it and prints a hint that it was ignored
- D) Git deletes the file

<details>
<summary>Answer</summary>

**C** — Try it 1, Task 1.

</details>

---

**Q3.** What is `$1` in a `commit-msg` hook?

- A) The commit message text
- B) The name of the file that holds the message
- C) The commit hash
- D) The branch name

<details>
<summary>Answer</summary>

**B** — Try it 2: `.git/COMMIT_EDITMSG`.

</details>

---

**Q4.** A staged change breaks both a `pre-commit` rule and a `commit-msg` rule. You run `git commit` with no flags. What do you see?

- A) Both hooks' messages
- B) Only the `pre-commit` message, because it aborted first
- C) Only the `commit-msg` message
- D) Nothing; the commit succeeds

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 1.

</details>

---

**Q5.** What does `git commit --no-verify` skip?

- A) Only `pre-commit`
- B) Only `commit-msg`
- C) Every hook, permanently
- D) Both `pre-commit` and `commit-msg`, for that commit

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2 and 3.

</details>

---

**Q6.** You run `git push -n` hoping to skip a `pre-push` hook. What happens?

- A) It is a dry run and the hook still runs
- B) The hook is skipped
- C) The push is forced
- D) Git asks for confirmation

<details>
<summary>Answer</summary>

**A** — Try it 4, Task 2.

</details>

---

**Q7.** What is on a `pre-push` hook's standard input?

- A) Nothing
- B) The commit messages being pushed
- C) One line per ref: local ref, local object name, remote ref, remote object name
- D) The remote's URL

<details>
<summary>Answer</summary>

**C** — Part 1 (githooks page); Try it 4, Task 1.

</details>

---

**Q8.** Why can a `pre-push` hook that uses `@{u}` miss the first push of a branch?

- A) `pre-push` does not run on a first push
- B) `-u` is implied
- C) The branch has no upstream yet, so `git log @{u}..` fails and the check finds nothing
- D) First pushes are always forced

<details>
<summary>Answer</summary>

**C** — Try it 5, Task 1 and 3.

</details>

---

**Q9.** For a branch that is new on the remote, what is the remote object name on the hook's standard input?

- A) The local object name
- B) Empty
- C) The previous commit
- D) All zeroes

<details>
<summary>Answer</summary>

**D** — Part 1; Try it 4, Task 1 printed `(new)`.

</details>

---

**Q10.** Your `pre-commit` hook greps all of `git diff --cached` for "TODO". Why is that a problem?

- A) It is too slow
- B) It also matches removed lines, so it blocks the commit that removes the TODO
- C) `grep` cannot read diffs
- D) It ignores added lines

<details>
<summary>Answer</summary>

**B** — Try it 1, Task 3.

</details>

---

**Q11.** A fresh `git clone` of a repository whose owner has three hooks installed in `.git/hooks` contains:

- A) All three hooks
- B) Only `pre-commit`
- C) The hooks, but not executable
- D) Only the `.sample` hooks

<details>
<summary>Answer</summary>

**D** — Try it 6, Task 1.

</details>

---

**Q12.** What does `git config core.hooksPath .githooks` do?

- A) Copies the hooks into `.git/hooks`
- B) Makes Git look for hooks in `.githooks` (and no longer in `.git/hooks`)
- C) Makes hooks run on the server
- D) Disables all hooks

<details>
<summary>Answer</summary>

**B** — Try it 6, Task 2 and 3.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 25b |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the walkthrough before proceeding |
