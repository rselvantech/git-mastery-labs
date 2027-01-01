# Quiz — Demo 21c: GitHub Releases

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 22a.

---

**Q1.** Fundamentally, what is a GitHub Release?

- A) A GitHub record with notes and files, built on a tag
- B) A new type of Git object
- C) A replacement for a tag
- D) A branch protection rule

<details>
<summary>Answer</summary>

**A** — Part 1: releases are based on tags, and the tag stays an ordinary
Git ref.

</details>

---

**Q2.** You run `gh release create newversion` and no tag named `newversion`
exists. What happens by default?

- A) The command fails
- B) It asks you to confirm
- C) It creates the tag from the latest state of the default branch
- D) It makes the release without a tag

<details>
<summary>Answer</summary>

**C** — from `gh release create --help`. `--verify-tag` makes it abort.

</details>

---

**Q3.** `--notes-from-tag` is used with a lightweight tag. What are the notes?

- A) Empty
- B) The commit's message
- C) The tag's name
- D) The command fails

<details>
<summary>Answer</summary>

**B** — the help text: "If the tag is not annotated, the commit message will
be used instead." Try it 1, Task 1 shows what Git holds for each kind.

</details>

---

**Q4.** With immutable releases on, you delete a published release's tag
while the release still exists. What happens?

- A) It succeeds and the release is deleted too
- B) It succeeds and corrupts the release
- C) It succeeds only with `--force`
- D) It is refused: the tag cannot be deleted while the release exists

<details>
<summary>Answer</summary>

**D** — GitHub's Immutable releases page; Try it 3, Task 2 shows the same
refusal from a stand-in server.

</details>

---

**Q5.** An immutable release and its tag are both deleted. Can the same tag
name be used again in that repository?

- A) No: the name cannot be reused, even after deleting and recreating the repository
- B) Yes, freely
- C) Only if an administrator approves it
- D) Only for lightweight tags

<details>
<summary>Answer</summary>

**A** — GitHub's page: "you cannot reuse the same tag name", even for a new
repository of the same name. Use a new version number.

</details>

---

**Q6.** With immutable releases on, which of these can still be edited after
publishing?

- A) Nothing
- B) The tag and the files
- C) The title, the notes, and the pre-release and latest flags
- D) Everything

<details>
<summary>Answer</summary>

**C** — the tag and the files are locked.

</details>

---

**Q7.** Immutable releases are switched on today. What happens to releases
published last month?

- A) They become immutable at once
- B) They are unaffected: it applies to future releases
- C) They are deleted
- D) Their tags are moved

<details>
<summary>Answer</summary>

**B** — "immutability will only apply to future releases."

</details>

---

**Q8.** What are the limits on files attached to one release?

- A) 100 files, 500 MB each
- B) Unlimited files, 100 MB each
- C) 10 files, no size limit
- D) 1000 files, each under 2 GiB, no limit on the total

<details>
<summary>Answer</summary>

**D** — GitHub's "About releases" page.

</details>

---

**Q9.** When can the files and the tag of a release still be changed even
though immutable releases are on?

- A) After publishing
- B) Never
- C) While it is a draft
- D) Only by an organization owner

<details>
<summary>Answer</summary>

**C** — `gh release create --help`: "Draft releases can be modified or
deleted, and the associated git tags can be modified or deleted as well."

</details>

---

**Q10.** A tag is published as a release's tag, then moved locally with
`git tag -f`, and pushed with plain `git push origin <tag>` to a server that
already has it. What does Git say?

- A) The push succeeds
- B) `[rejected] ... (already exists)`
- C) `[remote rejected] ... (pre-receive hook declined)` every time
- D) Nothing at all

<details>
<summary>Answer</summary>

**B** — Git itself refuses to overwrite a remote tag without `--force`
(Try it 3, Task 3). Only with `--force` does the push reach the server's
rules.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (10/10) | Import the Anki cards and move to Demo 22a |
| 80–99% (8–9/10) | Review the wrong answers, then proceed |
| 60–79% (6–7/10) | Re-read the relevant sections, retry those questions |
| Below 60% (0–5/10) | Re-read this demo and redo the Try it units before proceeding |
