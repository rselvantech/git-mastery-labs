# Section 4 Milestone — Merging, Rebasing & Conflict Resolution Fluency Gate
## Merging, Rebasing & Conflict Resolution

> **This is not a demo. It is a gate.**
>
> Git 2.56.1 is the series version: run `git --version` before you start.
>
> Complete this after finishing Demo 16 and before starting Section 5.
> Close your notes. Work from memory. The goal is not to check whether
> you remember facts — it is to confirm you can use this knowledge under
> pressure, without looking anything up.
>
> Section 5 (remotes and collaboration) puts everything in this section
> under real pressure: pushing a rebased branch, resolving a conflict
> that only appears after a fetch, cherry-picking a hotfix across
> branches that live on different remotes. If merge types, conflict
> stages, the golden rule, or bisect's convergence logic are shaky here,
> every Section 5 concept will require re-explaining the foundation
> underneath it. Do not move forward until you pass this gate.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

---

**Block A — Merging Deep Dive (Demo 13)**

1. What single question does every `git merge` answer first, before
   deciding whether to fast-forward or create a merge commit?

2. `git merge --no-ff` is run in a situation where a fast-forward would
   otherwise happen. How many parents does the resulting commit have,
   and why would a team want this deliberately?

3. `git merge --squash` was just run. What is true immediately
   afterward — is anything committed? How many parents will the
   eventual commit have?

4. `git merge --ff-only` fails with "Not possible to fast-forward,
   aborting." Is this a bug? What condition triggers it?

5. What is Git's current default merge strategy, and what did it
   replace? Where would you actually see this name in real output?

---

**Block B — Conflict Resolution (Demo 14)**

6. What does the index hold for a conflicted path? Name all three
   stages and what each represents.

7. A delete/modify conflict occurs. Do markers appear in the file? Why
   or why not — contrast this with a content conflict.

8. Why does a rename plus an unrelated content edit usually merge
   automatically, while a rename/rename conflict does not?

9. During a rename/rename conflict, what does the working directory
   actually contain? Are there markers anywhere?

10. Why can't Git insert conflict markers into a binary file, and how
    is a binary conflict resolved instead?

---

**Block C — Rebasing (Demo 15)**

11. Does a rebased commit keep its original hash? What pattern from
    Demo 08 does this match exactly?

12. In an interactive rebase plan, what do `pick`, `squash`, `reword`,
    and `drop` each do?

13. A rebase produces a conflict mid-replay. Is this resolved
    differently from a merge conflict? What command finishes the
    operation once resolved (not `git commit`)?

14. Why is the golden rule of rebasing described as "the same risk as
    amend, at scale," rather than a separate, unrelated warning?

15. `git rebase --onto main feature-base feature-topic` — what happens
    specifically to `feature-base`'s own commit in the result?

16. Per Demo 15's Decision Guide, what single question decides rebase
    vs. merge before any other factor is even considered?

---

**Block D — Cherry-pick & Bisect (Demo 16)**

17. What underlying mechanism does `git cherry-pick` reuse from Demo
    15's rebase?

18. After cherry-picking a commit, what do the author and committer
    fields show, respectively?

19. What is the difference between `git cherry-pick A..B` and
    `git cherry-pick A^..B`? Is forgetting the caret guaranteed to fail
    silently, or can it produce something else?

20. Why does `git bisect` converge in roughly `log2(N)` steps instead of
    `N`? What assumption does this rely on that Git does NOT verify for you?

21. When is `git bisect run` NOT a good fit, even though a bug clearly
    exists somewhere in history?

22. Demo 16's Part 4 (Try it 6) bisects a real, documented regression in
    the public `sindresorhus/ky` repository instead of the 10-commit
    synthetic demo repo. Why does this matter beyond just being "more
    realistic" — what specifically changes at that scale? And what kind
    of commit did bisect report as the first bad one?

**Check your answers.** Reveal the answer key only after writing all 22.

<details>
<summary>Answer key — reveal after attempting all 22</summary>

**1.** Whether the target branch is already an ancestor of the branch
being merged in — the same ancestry test as `git merge-base
--is-ancestor` (Demo 10). Yes means a fast-forward is possible; no means
a real 3-way merge is required.

**2.** Two parents. A team wants this deliberately to preserve the fact
that a branch existed and was merged — a fast-forward leaves no trace at
all, the history reads as if the work had been committed directly on the
target branch the whole time.

**3.** Nothing is committed — `--squash` always stages the combined
changes and stops there, by design. The eventual commit (after a manual
`git commit`) has exactly ONE parent, structurally identical to an
ordinary commit, with no record a merge or separate branch was involved.

**4.** Not a bug — this is `--ff-only`'s entire purpose. It's triggered
when the branches have genuinely diverged, so a fast-forward isn't
possible; `--ff-only` refuses rather than silently creating a merge
commit.

**5.** `ort`, the default since Git 2.34 (it was added in 2.33) —
replacing the previously-default `recursive` strategy. Visible directly in real merge
output: "Merge made by the 'ort' strategy."

**6.** Up to three stages: stage 1 = the common ancestor's version,
stage 2 = `HEAD`'s version ("ours"), stage 3 = the merged-in branch's
version ("theirs") — instead of the normal single stage-0 entry.

**7.** No markers — one side has no content for that path at all (it
was deleted), so there's nothing to compare textually. A content
conflict has real content on both sides, so markers show both candidate
versions directly.

**8.** Rename detection (part of the `ort` strategy) can apply one
side's content edit into the other side's renamed file automatically
when only one side renamed it. A rename/rename conflict specifically
requires BOTH sides to rename the SAME file DIFFERENTLY — a genuine
naming disagreement Git can't resolve on its own.

**9.** Both proposed filenames exist simultaneously on disk — no
markers in either file, since the conflict is about naming, not
content. Three paths are unresolved: the two new names (`"AU"` and
`"UA"`) and the original name (`"DD"`, deleted by both sides). Resolution
is `git add` on the name you keep and `git rm` on the other new name and
on the original.

**10.** Markers are literal text inserted between lines of readable
content; binary data has no line concept, so inserting text would
corrupt it rather than produce something editable. Resolved wholesale
with `git checkout --ours` or `--theirs`, then `git add`.

**11.** No — every replayed commit gets a new hash, even with identical
content. This is the same "new object, new hash" pattern as Demo 08's
`amend` — a new commit object is created rather than an existing one
being edited in place.

**12.** `pick` keeps the commit as-is. `squash` combines it into the
commit directly above it in the plan. `reword` keeps the content but
stops to let you edit just the message. `drop` excludes it entirely
(same effect as deleting its line).

**13.** No — identical markers and stage 1/2/3 mechanics as any merge
conflict (Demo 14). Once resolved and `git add`ed, `git rebase
--continue` finishes that step (not `git commit`, since the rebase is
still mid-sequence, potentially with more commits left to replay). Your
editor may open on the commit message; saving it as it is carries on.

**14.** Because the underlying mechanism is identical: rebase gives
every replayed commit a new hash on a new parent chain, exactly what
amend does to a single commit. If anyone already has the original
commits, their history and yours diverge the same way an
amended-and-pushed commit diverged in Demo 08 — rebase just does this to
a whole range of commits in one operation instead of one commit.

**15.** It's excluded entirely — genuinely absent from the resulting
branch's history and working directory, not just left out of that
particular rebase operation. Only commits strictly AFTER `feature-base`
are replayed.

**16.** Has this branch already been shared with anyone else (pushed,
pulled by a teammate, etc.)? No means rebase is safe and gives cleaner
history. Yes means merge, full stop — this is the golden rule restated
as a decision rule, not a separate consideration.

**17.** The exact same replay mechanism — computing a commit's diff and
reapplying it as a brand new commit with a new hash. Rebase applies this
to every commit unique to a branch; cherry-pick applies it to exactly
one commit, chosen explicitly.

**18.** Author shows the ORIGINAL person's identity and original date,
preserved from the source commit. Committer shows whoever performs the
cherry-pick, at the time of the pick.

**19.** `A..B` (no caret) excludes commit A itself — only commits
reachable from B but not from A are included. `A^..B` (caret) starts
from A's parent, making the range inclusive of A. Forgetting the caret
is NOT guaranteed to fail silently — if a later commit's diff depends on
context from the excluded commit, it can produce a real conflict instead.

**20.** Because it's a binary search: "good" and "bad" partition history
into two contiguous regions, and each test eliminates roughly half of
the remaining candidates — the same principle as binary search on sorted
data. This relies on the bug never having been fixed and then
reintroduced later; Git does not verify that this contiguous-regions
assumption actually holds.

**21.** When the pass/fail test can't be reliably automated — bugs
requiring manual visual inspection, intermittent/flaky behavior that
doesn't reproduce consistently, or regressions needing human judgment
rather than a clear scriptable condition. `bisect run`'s value depends
entirely on the script's exit code being trustworthy; an unreliable test
produces a fast, confident, wrong answer instead of a slow, correct one.
(Exit code 125 is the one escape hatch: it tells Git "cannot test this
commit" and Git skips it.)

**22.** The synthetic demo's 10 commits make `log2(10) ≈ 3.3` steps a
modest, easy-to-shrug-off saving over checking all 10 by hand. Between
the two real `ky` release tags there are 50 commits: Git needed 6 tests
where checking by hand could take up to 50, and at 128 commits it would
still be only about 7. The mechanism is identical either way — only the
scale changes, and scale is exactly where bisect's advantage stops being
a curiosity and becomes the actual reason the tool exists. The first bad
commit was "Add `init` hook (#841)": the commit that introduced the
feature, and with it the bug. Bisect reports where the symptom first
appears; whether that is a mistake or just where the behaviour began is
for you to judge by reading the commit.

</details>

---

## Part 2 — Hands-On Practical

**Do this from memory. No notes. No demo READMEs open.**

You have 35 minutes.

---

### Task

Work in a temporary folder inside this document's folder, so nothing is
left behind. Open a terminal there and run:

```bash
mkdir practical-tmp && cd practical-tmp && git init -q -b main
```

Your global name and email (Demo 01) are used for the commits. Make one
initial commit. By the end you must have done all six items below:

1. A branch merged with `--no-ff`, producing a real two-parent merge
   commit, even though a fast-forward would have been possible
2. A separate branch merged with `--squash`, producing a single-parent
   commit with zero merge-tracking metadata
3. A genuine conflict — created deliberately, then resolved by hand using
   raw markers (not a GUI tool)
4. A 3-commit sequence, interactively rebased into exactly one clean
   commit (squash) with a corrected message (reword). Your editor opens
   for the plan and for the message; `core.editor` (Demo 01) decides which
   editor that is
5. A single commit cherry-picked from one branch onto another, with
   author preservation confirmed via `git cat-file`. Make the original
   commit with a different author (`--author`), or there is nothing to
   compare
6. A 6-commit history with a deliberately introduced bug, found via
   `git bisect` in fewer steps than the total commit count

### Commands you are expected to use (in some order)

```
git init
git add / git commit
git switch -c
git merge --no-ff
git merge --squash
git rebase -i
git cherry-pick
git cat-file -p
git bisect start / bad / good / reset
```

### Verification checklist

```bash
# 1. --no-ff produced a real merge commit
git cat-file -p <no-ff-merge-hash> | grep parent
# Expect: TWO parent lines

# 2. --squash produced a single-parent commit with no merge trace
git cat-file -p <squash-commit-hash> | grep parent
# Expect: exactly ONE parent line
git log --oneline
# Expect: the squashed branch's own commits are nowhere in this history

# 3. The conflict was genuinely resolved, not avoided
git log --oneline --graph
# Expect: a real merge commit exists where the conflict happened

# 4. Interactive rebase actually reduced 3 commits to 1
git log --oneline
# Expect: exactly one commit represents what were 3 separate commits
# before the rebase, with a corrected message

# 5. Cherry-pick preserved the original author
git cat-file -p <cherry-picked-hash> | grep -E "^(author|committer)"
# Expect: author shows the ORIGINAL identity/date; committer shows
# whoever performed the cherry-pick, at a later time

# 6. Bisect found the bug in fewer steps than total commits
# (run this BEFORE `git bisect reset`: reset clears the log)
git bisect log | grep -E "^git bisect (good|bad)"
# Expect: the first two lines mark the two ends (HEAD bad, the first
# commit good). Every line after those is one test you did: with 6
# commits that is 2 or 3 lines, never 5
```

> **Not included in this practical, deliberately:** Demo 15's Decision
> Guide is reasoning content, not new commands, and Demo 16's real-repo
> bisect (Try it 6) needs a network, Node.js and `tsc`, which a closed-book
> practical should not depend on. Both are tested in Cold Recall (Block C
> Q16, Block D Q22) instead.

### Clean up

When you have finished and passed (or stopped), remove the temporary
folder. Every Git command above is local to it, so no Git setting was
changed.

```bash
cd .. && rm -rf practical-tmp
```

```
# .gitignore entry for this document's folder
practical-tmp/
```

### If you get stuck

Note exactly where you got stuck and which command you could not recall.
If it was items 1–2, re-read Demo 13's `--no-ff` and `--squash` sections.
If item 3, re-read Demo 14's "Reading and resolving conflict markers". If
item 4, re-read Demo 15's interactive rebase section. If item 5, re-read
Demo 16's Try it 1 (author and committer). If item 6, re-read Demo 16's
Try it 4 (manual bisect). Do not look it up mid-practical: mark it,
finish what you can, then look it up after the timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> All questions cover Demos 13–16.

---

**Q1.** What question does every `git merge` answer first?

- A) How many files changed
- B) Whether the target branch is already an ancestor of the branch being merged in
- C) Whether the remote is reachable
- D) Whether the working directory is clean

<details>
<summary>Answer</summary>

**B** — the exact ancestry test from `git merge-base --is-ancestor`
(Demo 10).

</details>

---

**Q2.** `git merge --squash` was just run. What's true immediately
afterward?

- A) A two-parent commit exists
- B) Changes are staged, but nothing has been committed yet
- C) The merge failed
- D) The source branch was deleted

<details>
<summary>Answer</summary>

**B** — `--squash` always stops at staging; a separate `git commit` is
required to finalize it.

</details>

---

**Q3.** Why don't conflict markers appear during a delete/modify
conflict?

- A) Git forgot to insert them
- B) One side has no content for that path at all — there's nothing to compare textually
- C) Delete/modify conflicts don't actually exist
- D) Markers only appear in binary files

<details>
<summary>Answer</summary>

**B** — Demo 14 (Try it 7): a delete/modify conflict has only two
stages (1 and 2, or 1 and 3) and no markers, since one side has
genuinely nothing to show.

</details>

---

**Q4.** Why can't Git insert conflict markers into a binary file?

- A) Binary files can't be tracked by Git
- B) Markers are text inserted between lines — binary data has no line concept, so text insertion would corrupt it
- C) It's a deliberate limitation with no technical reason
- D) Only `.txt` files support markers

<details>
<summary>Answer</summary>

**B** — Demo 14: a binary conflict produced a "Cannot merge binary
files" warning, with the file left as unmarked, raw data.

</details>

---

**Q5.** Does a rebased commit keep its original hash?

- A) Yes, always
- B) No — every replayed commit gets a new hash, the same pattern as Demo 08's amend
- C) Only the first commit in the rebased range keeps its hash
- D) Only if `--preserve-hash` is passed

<details>
<summary>Answer</summary>

**B** — Demo 15 (Try it 1): identical content, completely different hash
before and after rebasing.

</details>

---

**Q6.** What are the three ways to exit a rebase (or cherry-pick)
conflict?

- A) `--fix`, `--resolve`, `--done`
- B) `--continue`, `--skip`, `--abort`
- C) Only `--abort` exists
- D) `--merge`, `--rebase`, `--reset`

<details>
<summary>Answer</summary>

**B** — identical triad for both `git rebase` and `git cherry-pick`,
since cherry-pick uses the same underlying replay mechanism.

</details>

---

**Q7.** After cherry-picking a commit, what does the committer field
show?

- A) The original author's identity
- B) Whoever performed the cherry-pick, at the current time
- C) It's left blank
- D) The name of the target branch

<details>
<summary>Answer</summary>

**B** — the author field preserves the original identity/date; the
committer field reflects whoever ran the cherry-pick, now.

</details>

---

**Q8.** Roughly how many test steps does `git bisect` need for the
10-commit history in Demo 16's Try it 4?

- A) 10
- B) 3
- C) 1
- D) 20

<details>
<summary>Answer</summary>

**B** — exactly 3 test steps, matching `log2(10) ≈ 3.3` — binary
search, not linear scan.

</details>

---

**Q9.** What is Git's current default merge strategy?

- A) recursive
- B) ort
- C) resolve
- D) octopus

<details>
<summary>Answer</summary>

**B** — `ort`, default since Git 2.34 (added in 2.33), replacing the
previously-default `recursive`.

</details>

---

**Q10.** `git rebase --onto main feature-base feature-topic` — what
happens to `feature-base`'s own commit?

- A) It's included in the result
- B) It's excluded entirely — genuinely absent from the resulting branch
- C) It becomes the new base for `main`
- D) It's merged in separately

<details>
<summary>Answer</summary>

**B** — Demo 15 (Try it 5): a file introduced only by that commit was
completely absent from the rebased branch's working directory.

</details>

---

**Q11.** Why is the golden rule of rebasing "the same risk as amend, at
scale"?

- A) They are unrelated risks that happen to share a warning
- B) Both give commits new hashes on the same/new parent chain — anyone who already has the originals ends up with a diverged history
- C) Rebase is always riskier than amend for unrelated reasons
- D) The golden rule only applies to amend, not rebase

<details>
<summary>Answer</summary>

**B** — the identical divergence mechanism, shown for `amend` in
Demo 08 and again for a rebased branch in Demo 15 (Try it 4, with a
bare shared repository and a second clone).

</details>

---

**Q12.** When is `git bisect run` NOT a good fit?

- A) Never — it always works
- B) When the pass/fail test can't be reliably automated
- C) When there are fewer than 5 commits
- D) When more than one branch exists

<details>
<summary>Answer</summary>

**B** — `bisect run`'s value depends entirely on a trustworthy exit
code; an unreliable test produces a fast, confident, wrong answer.

</details>

---

**Q13.** Per Demo 15's Decision Guide, a branch has already been pushed
and a teammate may have pulled it. What does this decide, regardless of
how appealing a linear history looks?

- A) Rebase is still fine as long as you force-push afterward
- B) Merge is required — rebasing shared commits is the golden-rule violation, not a style choice
- C) The branch must be deleted and recreated
- D) Interactive rebase is safe even though a plain rebase isn't

<details>
<summary>Answer</summary>

**B** — the one-question shortcut from Demo 15's Decision Guide: shared
branches require merge, full stop, the same divergence risk Demo 08
proved for `amend`.

</details>

---

**Q14.** Demo 16's Part 4 (Try it 6) bisects a real regression in `sindresorhus/ky`
instead of the 10-commit synthetic repo. What does this real-scale
example actually demonstrate that the synthetic one doesn't?

- A) That `git bisect` only works on real repositories
- B) That `log2(N)`'s savings over linear checking become genuinely necessary, not just a neat number, once N is realistically large
- C) That real repositories never have bugs
- D) That bisect requires a paid GitHub account

<details>
<summary>Answer</summary>

**B** — the mechanism is identical at any scale; what changes is
whether the saving is a curiosity (N=10) or the actual reason the tool
exists (50 commits between two real release tags, found in 6 tests).

</details>

---

Score guide — this is a milestone, not a demo:

| Score | Action |
|---|---|
| 13–14/14 | Proceed to Section 5 |
| 12/14 | Review the specific missed topic, re-attempt only that question, then proceed |
| Below 12/14 | Treat as a failed component — see Part 4 |

---

## Part 4 — Pass Criteria

### To proceed to Section 5

| Component | Requirement |
|---|---|
| Cold recall | 18 of 22 questions answered correctly without looking anything up |
| Hands-on practical | All 6 verification checks pass |
| Quiz | 12 of 14 questions correct |

**All three components must meet their threshold.** A perfect quiz score
does not compensate for failing the practical. The practical is the
primary signal.

### If you do not pass

| Failure area | Action |
|---|---|
| Specific cold recall questions | Re-read the indicated demo section. Re-attempt that block only — not the full recall. |
| Hands-on practical — specific command | Review that command's introduction block in the relevant demo. Run just that step in isolation. Then redo the full practical. |
| Hands-on practical — full flow | Re-read Demo 14's conflict-resolution walkthrough and Demo 15's interactive rebase section in full, then redo the practical the next day — not the same day. |
| Quiz below threshold | Review the Anki cards for the commands you missed. Re-attempt the quiz after 24 hours. |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt.

---

## Part 5 — What's in Section 5

Section 5 moves from working entirely within one local repository to
collaborating across multiple repositories — remotes, tracking
branches, `fetch` vs `pull`, and pushing.

> This table describes Section 5 as planned. Its demos have not been
> reviewed yet, so what each row says about them is unchecked.

| Area | Why it builds on Section 4 |
|---|---|
| `git fetch` vs `git pull` | `pull` is, under the hood, a `fetch` followed by either a merge or a rebase — the exact distinction Demo 13 vs Demo 15 already drew, now applied across repositories instead of branches |
| Push rejections | The non-fast-forward rejection shown in Demo 15's golden-rule test (Try it 4) is not a one-off — it's the everyday shape of what happens whenever local and remote history diverge, which becomes routine once real collaboration starts |
| Tracking branches | Reachability (Demo 10) extended across repositories — a remote-tracking branch is a local pointer to where a remote branch was, last time you checked |
| Cherry-picking across remotes | Demo 16's cherry-pick, now used for its most common real purpose: backporting a specific fix from one repository's branch to another |

None of the merge/rebase/conflict/cherry-pick/bisect model from Section
4 is re-taught in Section 5 — it's assumed and reused directly, now
just with a network and another person's clone genuinely involved
instead of a second local branch standing in for one.

---

*Section 4 milestone — Git Mastery Labs*
*Covers: Demos 13–16 — Merging, Rebasing & Conflict Resolution*