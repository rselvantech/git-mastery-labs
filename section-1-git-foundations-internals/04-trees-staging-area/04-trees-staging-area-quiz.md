# Quiz — Demo 04: Trees, Staging Area & Working Directory

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 05.

---

**Q1.** You have a committed tree with `README.md`, `.env.example`, and
`src/app.js` + `src/utils/helpers.js`. You edit only `src/app.js` and
build a new tree. Which objects get a brand-new hash?

- A) Every object in the tree — changing any file rebuilds everything
- B) Only the blob for app.js — every tree object is reused as-is
- C) Only a new blob for app.js, a new src/ tree, and a new root tree — README.md, .env.example, and the entire utils/ subtree are reused unchanged
- D) Only the root tree — Git always creates exactly one new object per commit

<details>
<summary>Answer</summary>

**C** — Structural sharing means only the objects on the changed path get
new hashes: a new `app.js` blob, a new `src/` tree (because one of its
entries changed), and a new root tree (because `src/`'s hash changed).
`README.md`, `.env.example`, and the entire `utils/` subtree are
byte-for-byte identical to before, so Git reuses those existing objects
by hash rather than recreating them. A tree's own hash depends on its
children's hashes, so a changed blob forces every tree above it to change.

</details>

---

**Q2.** On a repo with 50,000 tracked files where only 3 changed, why
does `git status` stay fast?

- A) Git only checks files modified in the last 24 hours
- B) Git compares each file's current stat data (timestamps, size and similar fields) against the index first — the expensive read-and-hash only runs on the handful of files whose stat data actually changed
- C) Git status only checks files in the current directory, not the whole repo
- D) Git maintains a separate cache file listing exactly which files changed

<details>
<summary>Answer</summary>

**B** — The cheap stat comparison runs for every tracked file, but it's
just comparing values already stored in the index — no file is opened.
Only when something doesn't match does Git fall through to actually
reading the file and computing a real SHA-1 to confirm whether content
genuinely changed.

</details>

---

**Q3.** In `git ls-files -s` output, what does the stage number column
normally show for an ordinary tracked file with no merge conflict?

- A) 0
- B) 1
- C) A random number assigned at staging time
- D) The file's permission mode

<details>
<summary>Answer</summary>

**A** — Stage 0 means "normal, no conflict." Stage numbers 1 (base), 2
(ours), and 3 (theirs) only appear in the index during an unresolved
merge conflict, when Git needs to track three competing versions of the
same path simultaneously.

</details>

---

**Q4.** In a repo with staged files but zero commits, what happens when
you run `git diff HEAD`?

- A) It shows the same output as `git diff --cached`
- B) It shows an empty diff, since there's nothing to compare against
- C) It automatically falls back to comparing against an empty tree
- D) It fails: `fatal: ambiguous argument 'HEAD': unknown revision...` — HEAD cannot resolve to anything yet

<details>
<summary>Answer</summary>

**D** — `git diff HEAD` needs to resolve HEAD to a commit before it can
compare anything against it. With zero commits, there is no commit for
HEAD to point to, so Git fails outright rather than falling back to any
default. `git diff` and `git diff --cached` both work fine with no
commits — only `git diff HEAD` (and other commit-relative forms) require
one to exist.

</details>

---

**Q5.** Why can `git rm --cached <file>` succeed in a brand new
repository that has zero commits?

- A) It only removes the file's entry from the index directly; it isn't restoring anything from HEAD, so HEAD doesn't need to exist
- B) It can't — it always requires at least one commit to exist
- C) Git silently creates an empty initial commit first
- D) `--cached` implies `--allow-empty`

<details>
<summary>Answer</summary>

**A** — `git rm --cached` removes an index entry — a pure subtraction
from `.git/index`. It refuses only when the index, working directory,
and HEAD all disagree simultaneously (or HEAD is absent and the working
directory has diverged) — which requires comparing against HEAD only in
that specific conflict case, not as a general precondition. In the
common case where the working directory still matches what's staged, no
HEAD comparison is needed at all.

</details>

---

**Q6.** What is the key difference between `git rm <file>` and `git rm
--cached <file>`?

- A) They are identical — `--cached` is a no-op flag
- B) `git rm --cached` deletes the file from disk but keeps it staged
- C) `git rm` only works after a commit exists; `git rm --cached` does not
- D) `git rm` deletes the file from both the index and the working directory; `git rm --cached` removes only the index entry, leaving the file on disk

<details>
<summary>Answer</summary>

**D** — Plain `git rm` is a full removal: index entry gone, file deleted
from disk. `--cached` scopes the removal to the index only — the file
remains exactly where it was on disk, just untracked going forward.

</details>

---

**Q7.** Does `.git/index` contain a separate entry for the `src/`
directory itself, alongside `src/app.js`?

- A) Yes — one entry per directory plus one per file
- B) No — the index stores only flat file paths; directories are implied by path separators, not stored as their own entries
- C) Yes, but only for directories containing more than one file
- D) No — directories are stored in `.git/refs/` instead

<details>
<summary>Answer</summary>

**B** — The index is a flat list of file paths. `src/utils/helpers.js` is
one entry; there is no separate `src/` or `src/utils/` entry anywhere in
the index. Directory tree objects only get built — from these flat path
prefixes — when `git write-tree` runs.

</details>

---

**Q8.** `git write-tree` is called twice on the same repo with no index
changes between calls. What does the second call return?

- A) An error — tree objects cannot be created twice
- B) A different hash — Git appends a version counter to avoid duplicates
- C) The same hash as the first call — same content always produces the same SHA-1
- D) An empty hash — the objects already exist and are not rewritten

<details>
<summary>Answer</summary>

**C** — Git is content-addressed. Same index content produces the same
tree content produces the same SHA-1 hash. `git write-tree` is idempotent.
The second call finds all the needed tree objects already in
`.git/objects/` and returns the identical root hash. This is the same
principle that let Steps 7 and 8 reach the identical tree hash two
different ways — via `mktree`+`read-tree` by hand, and via `write-tree`
from a populated index.

</details>

---

**Q9.** Which statement about `git read-tree` and `git write-tree` is
correct?

- A) `git read-tree` creates tree objects from the index; `git write-tree` loads a tree into the index
- B) `git read-tree` loads an existing tree's contents into the index; `git write-tree` creates tree objects from the index
- C) Both load trees into the index — `write-tree` also updates HEAD
- D) Both create tree objects from the working directory without touching the index

<details>
<summary>Answer</summary>

**B** — The two commands move content in opposite directions.
`git read-tree <tree>` fills the index from a tree that already exists and,
without `-u`, leaves the working directory alone. `git write-tree` builds
tree objects from whatever the index holds and prints the root hash; it
changes neither the index nor HEAD. Every `git commit` does the same work
as `write-tree`.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (9/9) | Import the Anki cards and move to Demo 05 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
