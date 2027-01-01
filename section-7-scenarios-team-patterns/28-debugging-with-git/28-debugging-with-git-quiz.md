# Quiz — Demo 28: Debugging with Git

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 29.

---

**Q1.** `git bisect run` names a commit that has nothing to do with the bug. The test script is tracked only at `HEAD`. What is the cause?

- A) The range had too many commits
- B) Older checkouts have no script, so the run fails there and reads as bad
- C) `bisect` cannot use a shell script
- D) `git bisect reset` was run first

<details>
<summary>Answer</summary>

**B** — Break-Fix 1. Run the script from a path outside the repository.

</details>

---

**Q2.** What does `git blame -w` change?

- A) Ignores whitespace when comparing a commit with its parent, so a whitespace-only commit is skipped
- B) Nothing; it only changes the output colour
- C) Limits the output to one line
- D) Searches other files

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 2.

</details>

---

**Q3.** What does a single `git blame -C` search?

- A) Any commit in history
- B) Only the file being blamed
- C) Other files changed in the same commit as the line
- D) Only the commit that created the file

<details>
<summary>Answer</summary>

**C** — Step 2. The second `-C` adds the commit that created the file; the third adds any commit.

</details>

---

**Q4.** `-C` finds a moved line. Which commit does blame name?

- A) The commit that did the move
- B) The commit that first wrote the line in the source file
- C) The newest commit in the repository
- D) A random commit in the file's history

<details>
<summary>Answer</summary>

**B** — Step 2: it named `add date-utils.js`, not the move commit.

</details>

---

**Q5.** A function is copied into `calc.js`, which already existed, from a file that was not changed in that commit. Which level of `-C` first finds the source?

- A) One
- B) Two
- C) None; `-C` cannot find copies
- D) Three

<details>
<summary>Answer</summary>

**D** — Step 4 and Try it 2, Task 3: one and two named the copying commit.

</details>

---

**Q6.** `-C -C -C` shows nothing for a short line that looks copied. What do you check first?

- A) Whether `.gitignore` lists the file
- B) Whether `core.autocrlf` is set
- C) Whether the repository is shallow
- D) The score from `--score-debug`: it must exceed the threshold, 40 by default

<details>
<summary>Answer</summary>

**D** — Step 5: 12 for `const ok = true;`, 93 for the long line.

</details>

---

**Q7.** Which statement about `-S` and `-G` is correct?

- A) `-S` takes a regex and `-G` does not
- B) `-S` names commits where the number of occurrences changed; `-G` names commits where a changed line matches
- C) They always return the same commits
- D) `-G` only searches binary files

<details>
<summary>Answer</summary>

**B** — Step 6: one commit for `-S`, three for `-G`.

</details>

---

**Q8.** Why did `-G` name the whitespace-only commit and `-S` not?

- A) `-G` ignores whitespace
- B) `-S` only searches the first commit
- C) `-G` is a bug
- D) The edit changed a line that matches, but left the number of occurrences unchanged

<details>
<summary>Answer</summary>

**D** — Step 6.

</details>

---

**Q9.** `git log -S"API_URL" -- calc.js` prints nothing, but the string is in `config/app.env`. What is the best explanation?

- A) The path filter excludes the file that holds the string
- B) `-S` cannot find a string that has been there since the start
- C) `-S` needs `-G` as well
- D) The repository is too small

<details>
<summary>Answer</summary>

**A** — Break-Fix 3. Dropping the path finds it.

</details>

---

**Q10.** You run `git bisect start HEAD HEAD~2` and then `bisect run`. `HEAD~2` was never tested and is already bad. What does bisect name?

- A) The commit that wrote the bug
- B) `HEAD~2` itself
- C) The first bad commit after `HEAD~2`
- D) Nothing; it refuses to run

<details>
<summary>Answer</summary>

**C** — Break-Fix 2. Test the good boundary by hand first.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 10/10 | Import the Anki cards and move to Demo 29 |
| 8–9 | Review the wrong answers, then proceed |
| 6–7 | Re-read the relevant sections, retry those questions |
| Below 6 | Re-read this demo and redo the walkthrough before proceeding |
