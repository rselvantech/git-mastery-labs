# Quiz — Demo 05: Commits & The Three-Area Model

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 06.

---

**Q1.** You run `git cat-file -p` on a commit hash and look for the file
contents of `README.md`. Where are they?

- A) In the commit object, under the `blob` field
- B) In the tree object the commit points to, then the blob that tree points to
- C) In `.git/COMMIT_EDITMSG`
- D) In the commit object, after the message body

<details>
<summary>Answer</summary>

**B** — A commit points to a root tree. The root tree has entries for each
file and subdirectory. Each file entry points to a blob. The blob contains
the file contents. The commit itself stores none of this — only the root
tree hash.

Trap: A is wrong — commits have no blob field.
D is wrong — the commit body is the message text only.

</details>

---

**Q2.** You run `git commit-tree $TREE -m "first"` and then immediately
run `git log`. Git returns `fatal: your current branch 'main' does not
have any commits`. What is the correct explanation?

- A) The tree hash was wrong and the commit was not created
- B) The commit was created but no branch ref points to it — git log has nothing to traverse from HEAD
- C) git commit-tree requires a -p flag even for the first commit
- D) git log only works after at least two commits exist

<details>
<summary>Answer</summary>

**B** — `git commit-tree` creates a commit object in `.git/objects/` and
returns its hash, but it never updates any ref. `git log` starts from HEAD,
follows the ref in `.git/HEAD` to the branch file, and reads the commit hash
there. If the branch file does not exist, there is nothing to traverse.

Fix: `git update-ref refs/heads/main <commit-hash>` then `git log` works.

Trap: C is wrong — the root commit is created without `-p` intentionally.
D is wrong — `git log` works from the very first commit once the ref is set.

</details>

---

**Q3.** After a `git rebase`, a commit shows:
`author Alice Developer` and `committer Demo User`.
A colleague says this is data corruption. What is the accurate explanation?

- A) The rebase failed partway through and should be aborted
- B) Author records who wrote the change; committer records who created this commit object — they legitimately differ after rebase
- C) The author field was manually edited after the original commit
- D) This only happens when rebasing across different Git versions

<details>
<summary>Answer</summary>

**B** — Author and committer are distinct fields. Author is preserved
unchanged through rebase — it records who wrote the original change.
Committer is set to the person running the rebase with the current timestamp.
This is intentional: rebase rewrites commits (new hashes) while preserving
original authorship attribution.

Trap: A is wrong — this is expected post-rebase output, not an error state.

</details>

---

**Q4.** What does `.git/HEAD` contain when you are on the `main` branch
with no detached HEAD?

- A) The hash of the latest commit on main
- B) The string `ref: refs/heads/main`
- C) The name of the current branch only: `main`
- D) The hash of the root commit

<details>
<summary>Answer</summary>

**B** — In normal (attached) state, `.git/HEAD` contains a symbolic ref:
`ref: refs/heads/main`. This is a pointer to the branch file, not the commit
hash directly. Git resolves it by reading `.git/refs/heads/main` to get the
actual commit hash. The indirection is what makes "switching branches" work
by changing one line in `.git/HEAD`.

Trap: A describes what the branch file contains, not HEAD itself.
C is close but incomplete — the full `ref: refs/heads/` prefix is required.

</details>

---

**Q5.** You `git add` a file, then run `git commit -m "message"`.
Which of these does `git commit` NOT do?

- A) Create tree objects from the current index
- B) Write the commit object to `.git/objects/`
- C) Create blob objects for the staged files
- D) Update the branch ref file with the new commit hash

<details>
<summary>Answer</summary>

**C** — Blob objects are created at `git add` time, not at `git commit`
time. By the time `git commit` runs, all blobs already exist in
`.git/objects/`. What `git commit` does: write-tree (trees), commit-tree
(commit object), update branch ref. Blobs are already there.

Trap: This is the most common misconception about when Git stores file
contents — many engineers believe commit = save to Git. In fact,
`git add` = save content; `git commit` = record the snapshot.

</details>

---

**Q6.** You run `git commit --amend --no-edit` to fix a typo in a staged
file. Your colleague checks the commit log and says the hash changed.
You did not change the message — why did the hash change?

- A) `--no-edit` does not work and always creates a new message
- B) The committer timestamp updated — any field change produces a new hash
- C) The parent pointer changed because amend creates a new branch
- D) Amend only works without `--no-edit` if the tree is unchanged

<details>
<summary>Answer</summary>

**B** — A commit's SHA-1 hash is computed from all fields: tree hash,
parent hash, author, committer, timestamps, and message. `--amend` always
sets the committer timestamp to the current time. Even with `--no-edit`,
the new timestamp produces a different hash. This is why amend rewrites
history — the commit is a genuinely new object.

Trap: A is wrong — `--no-edit` works correctly; it just cannot prevent the
timestamp update.

</details>

---

**Q7.** What does `git log` use as its data source to display history?

- A) A hidden `.git/history` file updated on every commit
- B) The parent pointers embedded in commit objects, traversed from HEAD
- C) The `.git/index` file which records all past states
- D) The reflog at `.git/logs/HEAD`

<details>
<summary>Answer</summary>

**B** — There is no history file. `git log` reads the commit object at HEAD,
finds the `parent` field, reads that commit, finds its `parent` field, and
continues until it reaches the root commit with no parent. History in Git is
the parent chain — `git log` is a traversal tool, not a log reader.

Trap: D describes the reflog, which records ref movements — not the same
as commit history. The reflog is covered in Demo 10.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 7/7 | Import Anki CSV and move to Demo 06 |
| 6/7 | Review the wrong answer, then proceed |
| 5/7 | Re-read the relevant README section, retry quiz |
| Below 5/7 | Re-read Demo 05 and redo the walkthrough before proceeding |
