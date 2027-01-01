# Quiz — Demo 06: File Lifecycle & Basic Workflow

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 07.

---

**Q1.** A diff hunk header reads `@@ -11,3 +11,8 @@`. What does this tell you?

- A) Lines 11-3 were removed, lines 11-8 were added
- B) The file has 11 hunks total, with 3 conflicts and 8 clean merges
- C) In the old file, the hunk starts at line 11 spanning 3 lines; in the new file, it starts at line 11 spanning 8 lines — net 5 lines added
- D) Line 11 changed 3 times before settling on its final 8-character value

<details>
<summary>Answer</summary>

**C** — The format is `@@ -old_start,old_count +new_start,new_count @@`.
`-11,3` means the old version's hunk starts at line 11 and spans 3 lines;
`+11,8` means the new version's hunk also starts at line 11 but spans 8
lines. The difference (8 − 3 = 5) is the net number of lines added by
this hunk.

</details>

---

**Q2.** What is the difference between `git show HEAD:src/app.js` and
`git show :src/app.js`?

- A) `HEAD:file` shows the last committed version; `:file` (no ref) shows the current staged version from the index
- B) They are identical — both show the last committed version
- C) `:file` only works if the file was just added; `HEAD:file` works for any tracked file
- D) `HEAD:file` reads from disk; `:file` reads from the last commit

<details>
<summary>Answer</summary>

**A** — `HEAD:<file>` dereferences HEAD to a commit, then reads the file
from that commit's tree. `:<file>` (leading colon, no ref before it) is
special syntax meaning "read from the index" — the current staged
version, which may differ from both HEAD and the working directory.

</details>

---

**Q3.** Without `--staged`/`--cached`, what does `git diff` compare the
index against, and what does `git restore <file>` copy content from?

- A) Both use the working directory as their reference point
- B) `git diff` uses HEAD; `git restore` uses the working directory
- C) There's no consistent pattern between the two commands
- D) Both use the index (staging area) as their reference point — diff shows what differs from it, restore copies from it

<details>
<summary>Answer</summary>

**D** — Without `--staged`, the index is the consistent reference point
for both commands: `git diff` shows how the working directory differs
from the index, and `git restore <file>` overwrites the working
directory with the index's version. Adding `--staged`/`--cached` shifts
the reference point to HEAD instead, for both commands' equivalents.

</details>

---

**Q4.** Why would a script use `git status --porcelain` instead of
`git status -s`?

- A) `--porcelain` is faster to execute
- B) `--porcelain` output format is guaranteed stable across Git versions, making it safe for scripts to parse; `-s` has no such guarantee
- C) `--porcelain` shows more detail than `-s`
- D) They are exactly the same flag, just different names

<details>
<summary>Answer</summary>

**B** — `--porcelain` exists specifically as a stable, machine-readable
contract for scripts — its format won't change between Git versions the
way the human-facing `-s`/`--short` output theoretically could. For
interactive one-off use, `-s` is fine; for anything parsed by a script,
`--porcelain` is the safer choice.

</details>

---

**Q5.** During `git add -p`, Git shows one hunk that contains two
separate changes with an unchanged line between them. What can you do?

- A) Type `s` — Git splits the hunk wherever unchanged lines separate the changes
- B) Nothing — the hunk must be staged or skipped as a whole
- C) Type `e` to abort the entire add -p session
- D) Re-run `git add -p` with a `--force-split` flag

<details>
<summary>Answer</summary>

**A** — `s` splits the current hunk into smaller pieces at the unchanged
lines between changes, and Git offers it only when such a boundary
exists. If the changes are truly adjacent, with no unchanged line
between them, the prompt shows `[y,n,q,a,d,e,p,P,?]` with no `s`, and `e`
(edit the hunk by hand) is the only way to separate them. `e` does not
abort the session; `q` does.

</details>

---

**Q6.** A new file exists in your working directory but `git status`
doesn't list it as untracked. What's the most likely cause, assuming the
file genuinely hasn't been staged or committed?

- A) Git only shows the first 10 untracked files by default
- B) `git status` has a bug and needs `git gc` to refresh
- C) The file (or its path) matches a pattern in `.gitignore`
- D) Untracked files only appear after `git add`

<details>
<summary>Answer</summary>

**C** — `.gitignore` patterns suppress matching paths from the untracked
files list entirely — Git still "sees" them if you look explicitly
(`git status --ignored`), but the normal `git status` output hides them
by design, since ignored files are usually build artifacts or local
config that shouldn't clutter status output.

</details>

---

**Q7.** Which of these correctly describes what `git restore --staged
<file>` touches?

- A) The working directory only
- B) Both the index and the working directory
- C) Only the commit history — it creates a new commit undoing the file
- D) The index only — copying HEAD's version into it; the working directory is untouched

<details>
<summary>Answer</summary>

**D** — `git restore --staged` writes HEAD's version of the file into
the index (or removes the index entry, if the file was never in HEAD).
It never touches the working directory or creates any new commit — the
file on disk is exactly as it was before the command ran.

</details>

---

**Q8.** What does `git restore --source=HEAD <file>` do differently from
plain `git restore <file>`?

- A) Nothing — they're aliases
- B) Plain `git restore <file>` restores from the index by default; `--source=HEAD` explicitly restores from the last commit instead, bypassing whatever is currently staged
- C) `--source=HEAD` requires a merge in progress
- D) `--source=HEAD` restores the working directory AND unstages in one step

<details>
<summary>Answer</summary>

**B** — Plain `git restore <file>` defaults to using the index as its
source. `--source=HEAD` overrides that default and pulls from the last
commit instead — the two only actually differ in outcome when the file
has staged changes that haven't been committed yet.

</details>

---

**Q9.** `git status -s` prints `MM src/tasks.js`. What does it mean?

- A) A modification is staged, and the file was edited again afterward — the index differs from HEAD and the working directory differs from the index
- B) The file has a merge conflict on both sides
- C) The file was modified in two different commits
- D) The file was modified twice in the working directory and nothing is staged

<details>
<summary>Answer</summary>

**A** — The left column compares the index against HEAD; the right column
compares the working directory against the index. Two Ms means both
differ: there is a staged change and a further unstaged change on top.
`git diff --cached` shows the staged part; `git diff` shows the unstaged
part.

</details>

---

**Q10.** You run `git restore --staged notes.txt` in a brand-new
repository that has no commits yet. What happens?

- A) It unstages the file normally
- B) It silently deletes the file from disk
- C) It fails with `fatal: could not resolve 'HEAD'` — use `git rm --cached notes.txt` when there are no commits
- D) It creates an initial empty commit first

<details>
<summary>Answer</summary>

**C** — `git restore --staged` restores the index from HEAD, and with no
commits there is no HEAD to resolve. `git rm --cached` has no HEAD
dependency, so it is the tool for unstaging before the first commit.

</details>

---

**Q11.** Which commit subject line follows the conventions taught in
this demo?

- A) `fixed stuff.`
- B) `Fix null pointer in TaskManager.done() when ID not found`
- C) `Updated the task manager code and also changed several other things in the storage layer.`
- D) `WIP`

<details>
<summary>Answer</summary>

**B** — A good subject is imperative ("Fix"), under 72 characters, has no
trailing period, and says what the commit does. It should complete the
sentence "If applied, this commit will ___." The others are vague, past
tense, too long, or tell a future reader nothing.

</details>

---

**Q12.** You run `git add .` from inside `src/utils/` after editing files
in both `src/` and `src/utils/`. What gets staged?

- A) Everything in the repository
- B) Nothing — `git add .` only works from the repository root
- C) Only the files in `src/`
- D) Only the changes under `src/utils/` — `git add .` is scoped to the current directory; `git add -A` would stage the whole repository

<details>
<summary>Answer</summary>

**D** — `git add .` stages changes from the current directory downward.
The edit in `src/` is left unstaged. Use `git add -A`, or run from the
repository root, to stage everything.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 07 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
