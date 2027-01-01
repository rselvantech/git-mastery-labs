# Quiz — Demo 07: Inspecting History — The Full Toolkit

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 08.

---

**Q1.** `git log --since="1 week ago"` filters commits based on which
date field?

- A) The author date
- B) The committer date
- C) Whichever date is earlier
- D) The file's last-modified timestamp on disk

<details>
<summary>Answer</summary>

**B** — `--since`/`--until` filter by committer date, not author date.
This matters most for rebased or cherry-picked commits, where the two
dates can differ significantly — the original work might be weeks old
(author date) even though the commit was just replayed today (committer
date).

</details>

---

**Q2.** In `git log --format`, what's the difference between `%h` and `%H`?

- A) `%h` is the author hash; `%H` is the committer hash
- B) They're identical — case doesn't matter in format strings
- C) `%h` shows the hash in hex; `%H` shows it in binary
- D) `%h` is the abbreviated commit hash; `%H` is the full 40-character hash

<details>
<summary>Answer</summary>

**D** — Lowercase `%h` gives the short, abbreviated hash (the same one
`--oneline` uses). Uppercase `%H` gives the complete 40-character SHA-1.
Case matters throughout `git log`'s format placeholders — `%an`/`%ae` vs.
`%cn`/`%ce` similarly distinguish author from committer fields.

</details>

---

**Q3.** `git log --grep="Bugfix"` finds nothing, even though a commit
message contains "bugfix" (lowercase). What's happening?

- A) `--grep` is case-sensitive by default — add `-i` for case-insensitive matching
- B) `--grep` only searches the first line of the commit message
- C) `--grep` requires the exact phrase, not a substring
- D) Commit messages are stored in a case-normalized format

<details>
<summary>Answer</summary>

**A** — `--grep` performs a case-sensitive substring match by default:
`--grep="ADD"` finds nothing against commits saying "Add"
unless `-i` is added. This is a common source of "no results" confusion.

</details>

---

**Q4.** What does `git show --stat <hash>` output, compared to plain
`git show <hash>`?

- A) Identical output — `--stat` has no effect on `git show`
- B) Only the commit message, no file information at all
- C) Commit metadata and a summary of files changed/lines added/removed, without the full diff
- D) The full diff plus a duplicate stat block

<details>
<summary>Answer</summary>

**C** — `--stat` gives you the commit's metadata (author, date, message)
plus a per-file summary of changes, without the actual line-by-line diff
content. Useful for a quick "what did this commit touch, and how much"
check without reading the full diff.

</details>

---

**Q5.** What does `git log -S "done" -- src/tasks.js` search, compared to
`git log -S "done"` alone?

- A) The pickaxe search is restricted to commits that changed the string's count specifically within `src/tasks.js`, ignoring changes to that string elsewhere
- B) Identical results — the file path is ignored
- C) It searches for the string "done" only in filenames, not file content
- D) It requires the file to currently contain the word "done"

<details>
<summary>Answer</summary>

**A** — Appending `-- <path>` after a pickaxe search scopes the result to
commits where the count of the string changed within that specific file.
If "done" appeared or disappeared in some other file, that commit won't
show up when the search is scoped this way.

</details>

---

**Q6.** Where does `git log` actually get the history it displays from?

- A) A dedicated `.git/history` file, updated on every commit
- B) The reflog at `.git/logs/HEAD`
- C) A cached index rebuilt on each `git log` call
- D) The parent pointers stored inside each commit object, traversed from HEAD backward

<details>
<summary>Answer</summary>

**D** — There is no history file. Every commit object stores a pointer
to its parent(s); `git log` starts at HEAD and follows those pointers
backward, one commit at a time, until it reaches a root commit with no
parent. The flags you pass affect what's displayed and which commits are
included — not where the underlying data comes from.

</details>

---

**Q7.** What does `git log --oneline --diff-filter=A --name-only` show?

- A) Only the filenames of files that were deleted
- B) A count of how many files were added in total
- C) Commits that added at least one new file, each followed by the names of the newly added files
- D) Every file ever added, regardless of which commit added it, with no commit grouping

<details>
<summary>Answer</summary>

**C** — `--diff-filter=A` restricts to commits that added at least one new
file; `--name-only` then lists the filenames involved in each matching
commit, grouped under that commit's line. Useful for auditing exactly
which files entered the repo and in which commit.

</details>

---

**Q8.** What does `git log -p -3 src/tasks.js` output?

- A) The 3 most recently modified files in the repository
- B) The 3 most recent commits that changed `src/tasks.js`, each showing only its `src/tasks.js` diff
- C) The last 3 commits in the repository, each with the full diff of every file they touched
- D) An error — `-p` and a filename cannot be combined

<details>
<summary>Answer</summary>

**B** — `git log -p` shows the full diff per commit. Adding a path
restricts both which commits appear (only those that changed the file)
and the diff shown (only that file's part). `-3` counts commits after
that filter, so it is the 3 most recent commits that specifically
changed `src/tasks.js`.

</details>

---

**Q9.** Which of these flags is a *format* flag — it changes how each
commit is shown — rather than a *filter* flag that changes which commits
appear?

- A) `--author`
- B) `--since`
- C) `--grep`
- D) `--stat`

<details>
<summary>Answer</summary>

**D** — `--stat` (like `--oneline`, `-p`, and `--format`) changes what is
displayed for every commit that passes the filters. `--author`, `--since`,
and `--grep` are filters: they remove commits from the output entirely.

</details>

---

**Q10.** A commit rewrote a line containing `task.done`, but the total
number of occurrences of `done` in the file did not change. Which search
finds that commit?

- A) `git log -G "task\.done"` — it matches commits where an added or removed line matches
- B) `git log -S "done"` — it matches any commit that touches a line containing the string
- C) `git log --grep="done"` — it searches the changed code
- D) None — a rewritten line cannot be found by a log search

<details>
<summary>Answer</summary>

**A** — `-G` matches commits where any added or removed line matches the
regex, so a rewritten line is found. `-S` counts occurrences of the
string and skips commits where the count is unchanged; `--grep` searches
commit messages, not code. In the demo, the Fix commit rewrote
`if (t) t.done` as `if (task) task.done`: `-G "t\.done|task\.done"` lists
it, `-S "done"` does not.

</details>

---

**Q11.** You run `git log --oneline` in a repository with three branches
and see only some of the commits. Which flag shows commits from every
branch and tag?

- A) `--graph`
- B) `--decorate`
- C) `--all`
- D) `--stat`

<details>
<summary>Answer</summary>

**C** — Without `--all`, `git log` shows only the current branch's
ancestry. `--all` includes every branch and tag. `--graph` and
`--decorate` change how commits are drawn and labeled, not which ones
appear.

</details>

---

**Q12.** You run `git show 4979856 src/tasks.js` — a space, no colon.
What happens?

- A) It prints the file's raw content as of that commit
- B) It succeeds but prints the whole commit with its diff limited to `src/tasks.js` — not the file's content; `git show 4979856:src/tasks.js` prints the content
- C) It fails with a fatal error about the missing colon
- D) It checks out that version of the file

<details>
<summary>Answer</summary>

**B** — Without the colon, `src/tasks.js` is treated as a pathspec that
limits the commit's diff, so Git prints the commit metadata and a diff
(equivalent to `git show 4979856 -- src/tasks.js`). It does not error,
which is why it is easy to mistake for the file's content. The colon form
prints the content.

</details>

---

**Q13.** `git log --since="2024-01-14"` returns a different set of commits
when you run it in the morning than when you run it in the afternoon.
Why?

- A) Git caches the result of the first run
- B) `--since` compares the author date in the morning and the committer date later
- C) Relative dates such as "ago" are required for `--since` to be stable
- D) A date with no time of day borrows the current time of day, so commits made earlier on that date may fall outside the window — use an explicit time such as "2024-01-14 00:00"

<details>
<summary>Answer</summary>

**D** — With no time given, the date takes the current time of day, so
commits made earlier on Jan 14 than "now" fall outside `--since` (and
commits made later than "now" fall outside `--until`). An explicit time
gives the same window every run. Relative dates are not required; they
behave the same with or without "ago".

</details>

---

**Q14.** In the demo history the newest commit is `a11cbf9 Bump version to
0.2.0`. Which commit does `HEAD~2` name?

- A) `4abadee Add unit tests for TaskManager`
- B) `ae7226a Fix variable name collision in done()`
- C) `874d32e Add CLI entry point with add/list commands`
- D) `4979856 Initial project structure`

<details>
<summary>Answer</summary>

**A** — `HEAD~N` steps back N parents from `HEAD`: `HEAD` is `a11cbf9`,
`HEAD~1` is `ae7226a` (the Fix commit), and `HEAD~2` is `4abadee`. The
number counts parent links, not days, so it does not matter that Bob and
Alice alternate. `HEAD~6` is the root commit, `4979856`.

</details>

---

**Q15.** `HEAD` is a merge commit whose first parent is `Add c on main` and
whose second parent is `Add s on side`. Which spelling names `Add s on side`?

- A) `HEAD~1`
- B) `HEAD^1`
- C) `HEAD^2`
- D) `HEAD@{1}`

<details>
<summary>Answer</summary>

**C** — `^N` picks the Nth parent: `HEAD^2` is the second parent. `HEAD~1`
and `HEAD^1` both name the first parent, `Add c on main`. `HEAD@{1}` walks the
reflog, so it names where `HEAD` pointed one move ago, which is a
different question.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (15/15) | Import the Anki cards and move to Demo 08 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
