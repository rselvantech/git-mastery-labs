# Quiz — Demo 11b: Refs — Names, Storage and the Ref Commands

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 12a.

---

**Q1.** Where does Git store a lightweight tag named `v1`?

- A) `.git/tags/v1`, a file holding the tag message
- B) `.git/refs/tags/v1`, a file holding the commit hash
- C) Inside `.git/HEAD`
- D) Only in `.git/packed-refs`, never as a file

<details>
<summary>Answer</summary>

**B** — A tag is a ref under `refs/tags/`, stored like a branch: one file holding a hash. After packing it can live in `.git/packed-refs` instead, but that is a later change, not the only place.

</details>

---

**Q2.** What does `git show-ref -d` print in addition to the plain list?

- A) The reflog of every ref
- B) The files under `.git/refs/` that were packed
- C) One `^{}` line per annotated tag, giving the commit the tag points at
- D) One line per remote

<details>
<summary>Answer</summary>

**C** — An annotated tag's own hash is the hash of a tag object; `-d` adds the commit behind it. Lightweight tags already hold the commit hash, so they get no extra line.

</details>

---

**Q3.** You make two commits on `main`. What happens to `.git/refs/heads/main` and to the reflog of `main`?

- A) The file gains a line each time; the reflog stays the same
- B) Both files gain a line each time
- C) Neither changes until `git gc` runs
- D) The file is overwritten each time and holds one hash; the reflog gains a line each time

<details>
<summary>Answer</summary>

**D** — A ref holds only its current value, so an update overwrites it. The reflog is the separate record of earlier values and gains a line per update.

</details>

---

**Q4.** You want a list showing each ref's short name and the type of object it holds, and nothing else. Which command?

- A) `git for-each-ref --format='%(refname:short) %(objecttype)'`
- B) `git show-ref`
- C) `git symbolic-ref HEAD`
- D) `git pack-refs --all`

<details>
<summary>Answer</summary>

**A** — `for-each-ref` takes a `--format` of your choice; `show-ref` has a fixed layout.

</details>

---

**Q5.** A branch and a tag are both named `same`. Which statement is true?

- A) Git refuses to create the second one
- B) `git switch same` chooses the tag
- C) `git rev-parse same` warns about ambiguity and resolves the tag; `git switch same` chooses the branch
- D) `git rev-parse same` fails with status 128

<details>
<summary>Answer</summary>

**C** — They live in different folders (`refs/heads/` and `refs/tags/`), so nothing blocks the second. A bare name is resolved in a fixed order, tags before branches, while `git switch` looks only at branches. The full names are never ambiguous.

</details>

---

**Q6.** `git gc` ran, and `cat .git/refs/heads/main` now prints "No such
file". You then make a new commit on `main`. What does the repository
look like afterwards?

- A) The branch is lost and must be recreated
- B) `.git/refs/heads/main` exists again and overrides the `main` line in
  `.git/packed-refs`
- C) Git rewrites `.git/packed-refs` immediately on every commit
- D) Commits are refused until `git gc --refs` is run

<details>
<summary>Answer</summary>

**B** — packing moved the value into `.git/packed-refs`, which is why the
branch kept working. A later update writes a loose ref file, and the loose
file takes precedence. `packed-refs` is rewritten only by packing, for
example the next `git gc`.

</details>

---

**Q7.** The branch `feature/priority` exists. What happens when you run
`git branch feature`?

- A) It is created; the two names are unrelated
- B) It is refused: a branch named `feature` would have to be a file at the path of the folder that `feature/priority` already needs
- C) It is created, and `feature/priority` is renamed automatically
- D) Git asks whether to replace `feature/priority`

<details>
<summary>Answer</summary>

**B** — Git stops with `cannot lock ref
'refs/heads/feature': 'refs/heads/feature/priority' exists; cannot
create 'refs/heads/feature'`. A ref name is a path, and a path cannot be
both a file and a folder.

</details>

---

**Q8.** `HEAD` is detached. What does `git symbolic-ref HEAD` do?

- A) Prints the hash `HEAD` holds
- B) Prints the last branch you were on
- C) Fails with `fatal: ref HEAD is not a symbolic ref` and exit status 128
- D) Prints nothing and succeeds

<details>
<summary>Answer</summary>

**C** — a detached `HEAD` holds a bare hash, not
`ref: refs/heads/<branch>`, so there is no ref to print. With `-q` the
command prints nothing and exits with 1.

</details>

---

**Q9.** What does plain `git pack-refs`, with no options, pack?

- A) Every branch tip and every tag
- B) Only `HEAD`
- C) Nothing; it needs `--all`
- D) Tags only; branch tips stay loose until `--all`

<details>
<summary>Answer</summary>

**D** — plain `git pack-refs` packs tags; `--all` adds branch tips. A packed ref that is updated later is written as a loose file again, and the loose file wins.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import the Anki cards and move to Demo 12a |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
