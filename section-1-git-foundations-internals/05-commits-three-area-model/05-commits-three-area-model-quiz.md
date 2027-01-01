# Quiz — Demo 05: Commits & The Three-Area Model

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 06.

---

**Q1.** What does `git update-ref refs/heads/main <new-hash> <old-hash>`
do that `git update-ref refs/heads/main <new-hash>` alone does not?

- A) Nothing — the old-hash argument is silently ignored
- B) It creates a backup of the old commit before updating
- C) It performs a conditional update — the write only succeeds if the branch's current value still matches old-hash, failing atomically otherwise
- D) It requires old-hash to be different from new-hash

<details>
<summary>Answer</summary>

**C** — The third argument makes the update conditional: Git only writes
the new value if the ref's current value matches what you claimed it was.
This prevents races in scripts — if something else moved the branch
between when you read it and when you tried to update it, the update
fails atomically instead of silently overwriting someone else's change.

</details>

---

**Q2.** You run `git commit-tree $TREE2 -m "Add feature"` but forget the
`-p $PARENT` flag. What happens?

- A) It succeeds silently and creates a new root commit, disconnected from your existing chain — no error, just the wrong result
- B) Git refuses with an error — `-p` is mandatory for any commit after the first
- C) Git automatically infers the parent from HEAD
- D) The commit is created but marked "orphaned" in `git log` output

<details>
<summary>Answer</summary>

**A** — `git commit-tree` doesn't require a parent — omitting `-p` is
exactly how you create a *root* commit intentionally. If you meant to
create a child commit and forgot `-p`, Git has no way to know that; it
just creates another valid root commit with no connection to your
existing chain. There's no error and no "orphaned" label — you only find
out by checking `git cat-file -p` for a missing `parent` line.

</details>

---

**Q3.** Besides `git rebase`, name another operation where author and
committer legitimately differ.

- A) `git status` — it always sets committer to the current user
- B) `git log` — it recalculates committer on every view
- C) `git diff` — comparing commits temporarily swaps author and committer
- D) `git cherry-pick` — author stays as the original developer, committer becomes whoever ran the cherry-pick

<details>
<summary>Answer</summary>

**D** — Cherry-pick replays an existing commit onto a new position,
exactly like rebase in this respect: the original author is preserved,
but the person doing the cherry-pick becomes the committer. `git am`
(applying an emailed patch) and amending a commit are two other
operations with the same pattern.

</details>

---

**Q4.** What does `git rev-parse HEAD^{tree}` return?

- A) The commit hash of HEAD's parent
- B) The SHA-1 hash of the root tree that HEAD's commit points to
- C) A list of every tree object in history
- D) An error — `^{tree}` is not valid syntax

<details>
<summary>Answer</summary>

**B** — The `^{type}` suffix dereferences an object to a different type.
`HEAD^{tree}` follows HEAD to its commit, then dereferences that commit
to the tree it points to, returning that tree's hash directly — useful
for scripts that need the tree hash without parsing `cat-file -p` output.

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
(commit object), update branch ref. Blobs are already there. This is the
most common misconception about when Git stores file contents:
`git add` = save content; `git commit` = record the snapshot.

</details>

---

**Q6.** What does `git commit -a` do differently from a plain `git commit`?

- A) It automatically stages all already-tracked modified files before committing, but does NOT stage new untracked files
- B) It commits without requiring a message
- C) It amends the previous commit instead of creating a new one
- D) It commits directly to a remote branch

<details>
<summary>Answer</summary>

**A** — `-a` folds a `git add` step for already-tracked files into the
commit itself — convenient for quick commits of modifications to files
Git already knows about. It specifically does not pick up brand-new
untracked files; those still need an explicit `git add` first.

</details>

---

**Q7.** Mechanically, what actually happens on disk when a branch
"moves forward" to a new commit?

- A) A new branch object is created and the old one is deleted
- B) Git rewrites the entire reflog to reflect the new position
- C) A new directory is created under `.git/refs/heads/<branch>/`
- D) The single file at `.git/refs/heads/<branch>` is overwritten with the new commit hash — nothing more complex than that

<details>
<summary>Answer</summary>

**D** — A branch is just a text file containing one commit hash. "Moving
forward" is a single file overwrite — `git commit`'s fourth internal
step. There's no complex data structure being rebuilt, which is exactly
why branches are cheap to create and switch between in Git.

</details>

---

**Q8.** What does `git cat-file -p` show for a commit object?

- A) The full contents of every file in that snapshot
- B) Only the tree, parent, author, committer, and message — file contents live in blobs and directory structure in trees
- C) A diff of what changed since the parent commit
- D) The name of the branch the commit was made on

<details>
<summary>Answer</summary>

**B** — A commit is a pointer to a tree plus metadata: the `tree` hash,
`parent` hash (absent on the root commit), `author`, `committer`, and the
message. File contents are stored in blob objects and directory structure
in tree objects; diffs are computed on demand; branches point to commits,
never the other way around.

</details>

---

**Q9.** What does `git log` actually read to show the history?

- A) A history file at `.git/log-history`
- B) The reflog, listing every command you have run
- C) HEAD's commit, then each commit's parent pointer, back to the root commit
- D) A list of every branch and the commits stored inside it

<details>
<summary>Answer</summary>

**C** — There is no separate history file. History is the parent chain
embedded in the commit objects themselves. `git log` reads HEAD, follows
the ref to the latest commit, then follows each `parent` field backward
until it reaches the root commit, which has none.

</details>

---

**Q10.** Immediately after a successful porcelain `git commit`, which statement is true?

- A) The index is empty until the next `git add`
- B) `git rev-parse HEAD^{tree}` and `git write-tree` print the same hash, and `git status` reports a clean working tree
- C) The working directory has been reset to the previous commit's files
- D) The index still holds the committed changes under `Changes to be committed`

<details>
<summary>Answer</summary>

**B** — The commit moved `HEAD` to match the index, so both describe the
same tree, and the files on disk already matched the index. Nothing is
left to stage or commit, so `git status` is clean.

</details>

---

**Q11.** Which statement about refs is correct?

- A) A ref is a copy of the commit it names, kept under `.git/refs/`
- B) Only branches are refs; `HEAD` and tags are a different kind of object
- C) A ref is stored inside the commit it names, so moving a branch rewrites that commit
- D) A ref is a name that maps to a hash or to another name, stored as one small file per name (`HEAD` holds `ref: refs/heads/<branch>`)

<details>
<summary>Answer</summary>

**D** — branches, tags, `HEAD` and `refs/stash` are all refs. A loose ref is
a small file under `.git/refs/` holding 40 hex characters; `HEAD` is a
symbolic ref holding the name of a branch. Moving a branch overwrites its
file, and no commit object changes.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (11/11) | Import the Anki cards and move to Demo 06 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
