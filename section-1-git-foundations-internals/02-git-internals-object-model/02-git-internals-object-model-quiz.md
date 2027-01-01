# Quiz — Demo 02: Git Internals: The Object Model

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 03.

---

**Q1.** What does an annotated tag object store that a lightweight tag
does not?

- A) The commit hash — only annotated tags reference a commit at all
- B) A tagger, a message, and its own object identity — a lightweight tag is just a ref file pointing directly to the commit
- C) The tree hash of the tagged commit
- D) A list of every file changed since the previous tag

<details>
<summary>Answer</summary>

**B** — An annotated tag is a full Git object: it has a `tagger`, a
message, and its own SHA-1 identity, and it points at the commit via an
`object` field. A lightweight tag has none of that — it's just a file in
`refs/tags/` containing the commit's hash directly.

</details>

---

**Q2.** Immediately after `git init`, what does `.git/HEAD` contain?

- A) The SHA-1 hash of the initial commit
- B) An empty file — HEAD is populated only after the first commit
- C) `ref: refs/heads/main` — a pointer to a branch that does not exist yet
- D) The repository's UUID

<details>
<summary>Answer</summary>

**C** — `.git/HEAD` contains a symbolic reference to a branch
(`ref: refs/heads/main`) from the moment `git init` runs, even though
that branch has no commits yet and `refs/heads/main` doesn't exist as a
file until the first commit is made. HEAD only holds a literal SHA-1
hash directly in detached HEAD state — not in the normal case.

</details>

---

**Q3.** What triggers Git to combine loose objects into a pack file?

- A) `git gc`, and when `git clone` downloads a repository — never as a side effect of creating a loose object itself
- B) Every `git add` automatically packs new objects
- C) Loose objects are packed immediately when created via `git hash-object -w`
- D) Pack files are created only once a repository exceeds 1GB

<details>
<summary>Answer</summary>

**A** — Objects always start as loose objects. Packing happens via
`git gc` (manual or automatic) and when `git clone` downloads a
repository — never as an immediate side effect of `git hash-object -w`
or `git add`, and never gated on a fixed size threshold like 1GB. Small
pushes and fetches leave their objects loose.

</details>

---

**Q4.** What is the practical difference between a "plumbing" and a
"porcelain" Git command?

- A) Plumbing commands are deprecated; porcelain commands replace them
- B) Porcelain commands only work on Linux; plumbing commands are cross-platform
- C) There is no real difference — the terms are interchangeable
- D) Plumbing commands are low-level, script-oriented, raw-output building blocks; porcelain commands are the polished, human-facing commands that do the same work in fewer steps

<details>
<summary>Answer</summary>

**D** — `git hash-object`, `git cat-file`, `git mktree`, and similar are
plumbing: low-level, designed for scripts, raw output. `git add`,
`git commit`, `git push` are porcelain: designed for humans, and doing
internally the same kind of work as the plumbing commands you used
throughout this demo's walkthrough.

</details>

---

**Q5.** When does `.git/index` first get created in a fresh repository?

- A) Immediately when `git init` runs
- B) After the first staging operation — `git add`, or a plumbing equivalent like `git read-tree` — not at `git init`
- C) Only after the first `git commit`
- D) It exists before `git init`, as part of the global Git installation

<details>
<summary>Answer</summary>

**B** — Right after `git init`, `.git/index` does not exist yet — this
was confirmed directly in Step 2 of this demo's walkthrough
(`ls .git/index` reports that it does not exist). It's created the
first time something is staged, whether via `git add` or a plumbing
command like `git read-tree`.

</details>

---

**Q6.** What happens if you delete the `.git/` folder of a project?

- A) All history and stored objects in that folder are lost (a remote or a backup may still hold a copy); the working files remain but are no longer tracked
- B) Nothing — Git rebuilds `.git/` from the working files on the next command
- C) Only the staging area is lost; the commits are kept elsewhere
- D) Git restores `.git/` from a backup in your home directory

<details>
<summary>Answer</summary>

**A** — `.git/` is the repository: every object, every ref, and the
index live inside it. The working directory and staging area can be
rebuilt from the objects in `.git/objects/`, but the objects cannot be
rebuilt from the working files — so deleting `.git/` destroys the
history in that folder; only a copy elsewhere (a remote or a backup) can
bring it back.

</details>

---

**Q7.** `echo "Hello, git" | git hash-object --stdin` and
`echo "Hello, git" | shasum` print different hashes. Why?

- A) `shasum` uses SHA-256 by default
- B) Git adds a random salt to every hash
- C) Git hashes an object header (`blob 11\0`) followed by the content, while `shasum` hashes only the content
- D) Git hashes the filename as well as the content

<details>
<summary>Answer</summary>

**C** — Git computes SHA-1 over `type SP length NUL content`. Reproduce
it by hand with `printf "blob 11\0Hello, git\n" | shasum`, which matches
`git hash-object` exactly. The header is the only difference between the
two inputs.

</details>

---

**Q8.** You add two files with different names but byte-identical
contents. How many blob objects does Git store for them?

- A) Two — one per filename
- B) Two — one per file plus one shared index blob
- C) Zero — blobs are only created when you commit
- D) One — both tree entries point to the same blob hash

<details>
<summary>Answer</summary>

**D** — Blobs are named by their content hash and hold no filename, so
identical content produces one blob. The tree holds two entries — two
filenames — that point to the same blob hash. The second file costs zero
extra storage.

</details>

---

**Q9.** You run `git read-tree <tree-hash>` but no files appear in your
working directory. What is happening?

- A) The command failed silently — check the hash
- B) `git read-tree` only loads the tree into the staging area; `git checkout-index -a` writes the files to disk
- C) The files are hidden inside `.git/objects/` until you commit
- D) `git read-tree` needs the `-w` flag to write files

<details>
<summary>Answer</summary>

**B** — `git read-tree` updates `.git/index` and stops. Writing the
staged files to the working directory is a separate step, done by
`git checkout-index -a`. This two-step sequence mirrors the two halves
of what `git checkout <branch>` does in one command.

</details>

---

**Q10.** On a normal `git commit` on your own machine, how do the author
and committer fields compare — and when do they differ?

- A) They are identical; they differ after operations such as rebase, cherry-pick, or applying a patch with `git am`, where the committer is whoever ran the operation
- B) The author is always the repository owner and the committer is always the person who pushed
- C) They are always different — the author is set at `git add` time and the committer at `git commit` time
- D) They are identical forever — Git has no way for them to differ

<details>
<summary>Answer</summary>

**A** — Author is who wrote the change; committer is who created this
commit object. On your own machine they are the same person. Rebase,
cherry-pick, and `git am` create new commit objects that keep the
original author but record whoever ran the operation as committer.

</details>

---

**Q11.** You run `git init -b main` in a new, empty folder. Which statement describes the repository right after the command?

- A) `.git/refs/heads/main` exists and holds the hash of an empty first commit
- B) `.git/index` exists but is empty
- C) `.git/objects/` already contains the empty tree object
- D) `.git/HEAD` contains `ref: refs/heads/main`, but the branch does not exist yet and there are no objects and no index

<details>
<summary>Answer</summary>

**D** — `git init` creates an empty skeleton. `HEAD` names the branch,
but `.git/refs/heads` is empty, `find .git/objects -type f` prints
nothing, and the index does not exist until the first staging operation.

</details>

---

**Q12.** You run `git init -b other` inside a folder that already holds a repository whose `HEAD` points to `main` and which contains objects. What happens?

- A) Git deletes the repository and creates a new one whose first branch is `other`
- B) Git changes `HEAD` to `ref: refs/heads/other` and keeps the objects
- C) Git prints `Reinitialized existing Git repository in …`, ignores the branch name with a warning, and leaves the objects and `HEAD` alone
- D) Git refuses with a fatal error because a repository already exists

<details>
<summary>Answer</summary>

**C** — Re-running `git init` is safe. It reports that it reinitialized
the repository, warns `re-init: ignored --initial-branch=other`, and
keeps everything that is already there.

</details>

---

**Q13.** Which description matches how one entry of a tree object is **stored** (not how `git cat-file -p` prints it)?

- A) The word `blob`, 40 hex digits, a TAB and the name, as text
- B) A name, a TAB and the file's contents
- C) The mode, a space, the name, a null byte and the object's hash as 20 raw bytes
- D) The file's path from the repository root followed by its permissions

<details>
<summary>Answer</summary>

**C** — A stored entry has no type word and no hex text: it is the mode, a
space, the name, a null byte and 20 raw hash bytes. `cat-file -p` and
`git mktree` use the text form (type word, 40 hex digits, TAB, name),
which is why a space instead of a TAB breaks `mktree`.

</details>

---

**Q14.** After `git read-tree <tree>` and then `git checkout-index -a` in an empty repository, which statement is true?

- A) `read-tree` wrote the files to disk and `checkout-index` filled the index
- B) Both commands changed only the repository
- C) `read-tree` changed the working directory and `checkout-index` changed the index
- D) `read-tree` changed only the index, and `checkout-index` then changed only the working directory

<details>
<summary>Answer</summary>

**D** — `read-tree` copies the tree's entries into the index and leaves the
working directory empty; `checkout-index -a` then writes the staged files
to disk and leaves the index and the repository as they were.

</details>

---

**Q15.** You run `git init` and list `.git/`. You later find `COMMIT_EDITMSG` and a `logs/` folder there. What explains them?

- A) `git init` creates them, but `ls` hides them until the first commit
- B) Git adds them after the first commit: they are not part of a fresh repository's seven entries
- C) They are copied from the global Git configuration
- D) They mean the repository is corrupt

<details>
<summary>Answer</summary>

**B** — A fresh `.git/` holds only `HEAD`, `config`, `description`, `hooks`,
`info`, `objects` and `refs`. `COMMIT_EDITMSG` and `logs/` appear after the
first commit; other entries (`index`, `ORIG_HEAD`, `packed-refs` and more)
appear when the matching command runs.

</details>

---

**Q16.** A project has one `README.md` and one directory `src` containing `app.js`. After it is committed, which objects represent it?

- A) Three blobs: one each for `README.md`, `src` and `app.js`
- B) Two blobs (`README.md`, `app.js`), two trees (root and `src`) and one commit
- C) One commit holding both files and the directory
- D) Two trees and no blobs, because file contents are stored in the trees

<details>
<summary>Answer</summary>

**B** — File contents are blobs (two). Each directory is a tree: the root tree
lists `README.md` and `src`, the `src` tree lists `app.js`. The commit
points at the root tree. Names and modes live in the trees.

</details>

---

**Q17.** In `git mktree` input, which entry describes a subdirectory named `list`?

- A) `040000 tree <hash>`, then a TAB, then `list`
- B) `100644 blob <hash>`, then a TAB, then `list/`
- C) `100755 tree <hash>`, then a space, then `list`
- D) `160000 blob <hash>`, then a TAB, then `list`

<details>
<summary>Answer</summary>

**A** — A directory is a tree entry: mode `040000`, type `tree`, the hash of
the subdirectory's tree, a TAB and the name. The files inside belong to that
subdirectory's own tree, not to the root tree.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (17/17) | Import the Anki cards and move to Demo 03 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
