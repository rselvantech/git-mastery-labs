# Quiz — Demo 14: Conflict Resolution: Real Scenarios

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 15.

---

**Q1.** During a genuine content conflict, what does `git ls-files -s`
show for the conflicted path?

- A) One entry, stage 0
- B) No entries at all
- C) Three entries — stages 1, 2, and 3
- D) An entry per line changed

<details>
<summary>Answer</summary>

**C** — stage 1 (common ancestor), stage 2 (ours), stage 3 (theirs) —
shown in Try it 1.

</details>

---

**Q2.** A delete/modify conflict occurs. Does the conflicted file
contain markers like `<<<<<<< HEAD`?

- A) No — one side has no content at all, so there's nothing to mark textually
- B) Yes, always
- C) Only if the file is large
- D) Only in binary files

<details>
<summary>Answer</summary>

**A** — Try it 7: a delete/modify conflict has only stages 1 and 2,
with no markers, since one side genuinely has no version of the file to
compare against.

</details>

---

**Q3.** An add/add conflict occurs — a file was created independently,
with different content, on both branches. What stages appear, and do
markers show up in the file?

- A) Stages 1, 2, and 3, with markers
- B) Stages 2 and 3 only, with no markers at all
- C) No stages appear — Git refuses the merge entirely
- D) Stages 2 and 3 only (no stage 1), but markers still appear since real content exists on both sides

<details>
<summary>Answer</summary>

**D** — Try it 7: no stage 1 exists because the file was never in
the common ancestor, but markers appear anyway since both sides have
real, comparable content — unlike a delete/modify conflict, where one
side has nothing to show.

</details>

---

**Q4.** Why does a rename plus an unrelated content edit usually merge
automatically, without conflicting?

- A) Git ignores renames entirely
- B) Rename detection can apply the content edit into the renamed file automatically when only one side renamed it
- C) It always conflicts — there's no automatic case
- D) Only `--no-ff` merges handle renames

<details>
<summary>Answer</summary>

**B** — Try it 7: a plain rename-plus-edit merged with zero
conflict. Rename/rename conflicts specifically require BOTH sides to
rename the SAME file DIFFERENTLY.

</details>

---

**Q5.** During a rename/rename conflict, what appears in the working
directory?

- A) One file, with markers showing both proposed names
- B) Neither file exists until resolved
- C) Both proposed filenames exist simultaneously on disk, no markers in either
- D) The original filename only

<details>
<summary>Answer</summary>

**C** — Try it 7: both `helpers.js` and `math-utils.js` existed at
once; the conflict is about naming, not content, so no markers appear.

</details>

---

**Q6.** Why can't a binary file conflict use markers?

- A) Markers are text inserted between lines — binary data has no line concept, so inserting text would corrupt it
- B) Git doesn't support binary files at all
- C) Binary conflicts don't actually exist
- D) Only `.png` files are affected

<details>
<summary>Answer</summary>

**A** — Try it 4: merging two binary versions prints
`warning: Cannot merge binary files`, leaving the file as unmarked, raw
data.

</details>

---

**Q7.** How is a binary file conflict resolved, given markers are
impossible?

- A) It cannot be resolved
- B) Editing the raw bytes directly is required
- C) `git merge --abort` is the only option
- D) `git checkout --ours` or `--theirs`, then `git add`

<details>
<summary>Answer</summary>

**D** — Try it 4: `checkout --ours`/`--theirs` picks one complete
version wholesale; `git add` is still required afterward to mark it resolved.

</details>

---

**Q8.** What does `git merge --abort` actually restore?

- A) Only the working directory
- B) The working directory, index, and merge-tracking files together, atomically, to the exact pre-merge state
- C) Only `.git/MERGE_HEAD`
- D) Nothing — it just prints a message

<details>
<summary>Answer</summary>

**B** — a full, atomic restoration, which is why it's safer than
manually deleting merge-related files individually.

</details>

---

**Q9.** If the tool launched by `git mergetool` reports success on exit,
what does Git do automatically?

- A) Commits the merge immediately with no message
- B) Nothing — you must still run `git add` yourself
- C) Stages the resolved file automatically, typically after saving a `.orig` backup
- D) Deletes the `.orig` backup automatically

<details>
<summary>Answer</summary>

**C** — Try it 6: a successful exit from the configured tool causes Git
to stage the file as resolved on your behalf, usually leaving a `.orig`
backup unless `mergetool.keepBackup` says otherwise.

</details>

---

**Q10.** What is a real, documented limitation of VS Code's "Accept
Current Change" / "Accept Incoming Change" buttons?

- A) They apply per conflict block, not per individual line
- B) They don't work on `.js` files
- C) They require a paid VS Code license
- D) They only work with GitLens installed

<details>
<summary>Answer</summary>

**A** — per VS Code's documentation, a block with several intermixed
changes is all-or-nothing for these buttons; finer control requires
editing the result by hand.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (10/10) | Import Anki cards, move to Demo 15 |
| 80–99% (8–9/10) | Review the wrong answers, then proceed |
| 60–79% (6–7/10) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/10) | Re-read this demo and redo the walkthrough before proceeding |
