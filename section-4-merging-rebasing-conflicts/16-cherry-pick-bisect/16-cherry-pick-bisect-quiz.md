# Quiz — Demo 16: Cherry-pick & Bisect

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to the Section 4 milestone.

---

**Q1.** What underlying mechanism does `git cherry-pick` reuse from
Demo 15's rebase?

- A) Nothing — they are unrelated
- B) Cherry-pick is a Demo 15 feature, not a separate command
- C) The same replay mechanism — computing a commit's diff and reapplying it as a new commit
- D) The same conflict-avoidance algorithm

<details>
<summary>Answer</summary>

**C** — Try it 1: a cherry-picked commit gets a new hash, exactly
like every replayed commit in a rebase, just scoped to one commit
instead of a whole branch.

</details>

---

**Q2.** After cherry-picking a commit, what does the resulting commit's
author field show?

- A) The original author's identity and original date, preserved from the source commit
- B) The person who performed the cherry-pick, at the current time
- C) It's left blank
- D) A combination of both identities

<details>
<summary>Answer</summary>

**A** — Try it 1 uses two different people: the author lines showed
the original person and timestamp; the committer lines showed whoever ran
the cherry-pick, and when.

</details>

---

**Q3.** What is the difference between `git cherry-pick A..B` and
`git cherry-pick A^..B`?

- A) No difference
- B) `A^..B` only works on merge commits
- C) `A..B` is invalid syntax
- D) `A..B` excludes commit A itself; `A^..B` includes it

<details>
<summary>Answer</summary>

**D** — the caret shifts the range to start from A's parent, making A
itself part of the range. Excluding A can surface as a real conflict
(Try it 2) if a later commit's diff depended on A's
context, rather than always failing silently.

</details>

---

**Q4.** What are the three ways to exit a cherry-pick conflict?

- A) `--fix`, `--resolve`, `--done`
- B) `--continue`, `--skip`, `--abort`
- C) Only `--abort` exists
- D) `--merge`, `--rebase`, `--reset`

<details>
<summary>Answer</summary>

**B** — identical triad to `git rebase` from Demo 15, since cherry-pick
uses the same underlying mechanism. `git revert` stops and resumes with the
same three words (Try it 3, Tasks 5–6).

</details>

---

**Q5.** Roughly how many test steps did `git bisect` take to find a bug
in the 10-commit history of Try it 4?

- A) 10
- B) 1
- C) 3
- D) 5

<details>
<summary>Answer</summary>

**C** — exactly 3 real test steps, closely matching `log2(10) ≈ 3.3` —
binary search, not linear scan.

</details>

---

**Q6.** What does an exit code of 1 mean when a script is used with
`git bisect run <script>`?

- A) The current commit is "bad" — the same as answering `git bisect bad` manually
- B) The script crashed and bisect should be restarted
- C) The current commit is "good"
- D) Bisect ignores exit codes entirely

<details>
<summary>Answer</summary>

**A** — exit 0 means good and 1 to 127 means bad (except 125, which
means "cannot test this commit, skip it"), driving the automated search
exactly like manual answers would.

</details>

---

**Q7.** What assumption does `git bisect` rely on that it does NOT
verify for you?

- A) That every commit has a unique author
- B) That the repository has fewer than 100 commits
- C) That all commits are signed
- D) That "good" and "bad" commits form two contiguous regions in history

<details>
<summary>Answer</summary>

**D** — if the bug was introduced, fixed, then reintroduced later,
this contiguous-regions assumption breaks and bisect's logic can
converge on a misleading result.

</details>

---

**Q8.** When is `git bisect run` NOT a good fit?

- A) Never — it always works regardless of the bug
- B) When the pass/fail test can't be reliably automated — e.g. requires manual visual inspection or is flaky
- C) When there are fewer than 5 commits
- D) When the repository has more than one branch

<details>
<summary>Answer</summary>

**B** — `bisect run`'s value depends entirely on the script's exit code
being a trustworthy signal; an unreliable test produces a fast, wrong
answer instead of a slow, correct one.

</details>

---

**Q9.** In Try it 6, why is `v1.14.3` a valid "good" boundary for the
real `ky` regression, rather than a later tag?

- A) It's the most recent tag overall
- B) It's chosen arbitrarily — any tag would work
- C) It's the last version 1 release: it comes from before the `init` hook that carried the bug existed
- D) It's the tag where the fix actually landed

<details>
<summary>Answer</summary>

**C** — the bug arrived with the `init` hook, during `v2.0.0`'s
development; `v1.14.3`, the final `v1.x` release, predates the hook, so
the script reports it good. The fix landed later, in `v2.0.2`.

</details>

---

**Q10.** Why does a real project's history make a more convincing case
for `git bisect`'s value than the 10-commit synthetic demo in Try it 4?

- A) `log2(N)` savings are modest at N=10 but become the actual point once N is in the dozens or hundreds, which is realistic for a real release cycle
- B) Real projects always have more bugs
- C) `git bisect` doesn't work correctly on small repositories
- D) Real repositories don't require a `good` commit to be specified

<details>
<summary>Answer</summary>

**A** — the mechanism is identical either way; only the scale changes,
and scale is exactly where bisect's advantage over linear checking
stops being a curiosity and becomes genuinely necessary.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (10/10) | Import the Anki cards and move to the Section 4 milestone document |
| 80–99% (8–9/10) | Review the wrong answers, then proceed |
| 60–79% (6–7/10) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/10) | Re-read this demo and redo the walkthrough before proceeding |
