# Section 2 Milestone — Everyday Workflow Fluency Gate
## Core Daily Workflow (Demos 06–09)

> **This is not a demo. It is a gate.**
>
> Git 2.56.1 is the series version: run `git --version` before you start.
>
> Complete this after finishing Demo 09 and before starting Section 3.
> Close your notes. Work from memory. The goal is not to check whether
> you remember facts — it is to confirm you can use this knowledge under
> pressure, without looking anything up.
>
> Section 3 (branches, HEAD and detached HEAD, refs, then the SourceTree,
> VS Code and GitLens demos) builds directly on this section. Every
> recovery move in Section 3 — finding a lost commit, undoing a reset,
> rescuing stashed work — is a use of the commands tested here. If
> `reset` vs `revert` vs `amend`, the stash mechanics, or the recovery
> windows are shaky, every Section 3 concept will need the foundation
> re-explained underneath it. Do not move forward until you pass.
>
> This gate covers **Demos 06–09**. The Cold Recall and the Quiz test
> different facts: the two together cover more than either alone.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

---

**Block A — File Lifecycle & Basic Workflow (Demo 06)**

1. Name all four file lifecycle states. Which one does `git status`
   never display, and why?

2. `git status -s` shows `MM src/app.js`. What does each column mean,
   and what does `git diff` vs `git diff --cached` each show in this
   exact state?

3. What is the precondition difference between `git restore --staged`
   and `git rm --cached`? Which one works in a repo with zero commits,
   and what does the other print?

4. What does `git show :app.js` read from, and how is that different
   from `git show HEAD:app.js`?

5. You are in `src/utils/` and run `git add .`. What gets staged? What
   would change if you ran `git add -A` instead, from the same
   directory?

---

**Block B — Inspecting History (Demo 07)**

6. What does the `-S` pickaxe flag search for, and how is that different
   from `-G`? Which one would you use to find the exact commit that
   changed the number of times a specific string appears?

7. `git log --grep="urgent" --grep="fix"` (no `--all-match`) vs. the
   same command WITH `--all-match` — what changes about which commits
   match?

8. What does `git shortlog` show that plain `git log` does not make
   convenient to see at a glance?

9. Name two `git log` flags, beyond `--oneline` and `--graph`, that
   would help you answer "who has committed to this file, and when"
   without reading full diffs.

10. What do `HEAD~1` and `HEAD~3` point to? Which Demo 08 command uses
    `HEAD~2` to turn two "wip" commits into one clean commit, and what
    state do the changes sit in right after it runs?

---

**Block C — Undoing Changes (Demo 08)**

11. Name the three `git reset` modes and state, for each, whether it
    touches (a) the branch pointer, (b) the index, (c) the working
    directory.

12. Why is `git revert` the only safe undo option on a commit that has
    already been pushed? What specifically goes wrong if you use `reset`
    or `amend` on a shared commit instead?

13. `git commit --amend` — does it edit the original commit object, or
    create a new one? What happens to the old commit afterward, how
    would you get it back if you amended by mistake, and does
    `ORIG_HEAD` help?

14. `git reset --hard` discarded a commit you needed. Name two places to
    find its hash. What is the actual time limit on recovery — name the
    setting and its default — and does `git gc --prune=now` change the
    answer?

15. You want to unstage one file without touching anything else in the
    working directory. Which command, and what's the wrong-tool mistake
    that accidentally destroys unrelated uncommitted work in a different
    file?

---

**Block D — Stashing, Cleaning & The Reflog (Demo 09)**

16. Does `git stash push` include untracked files by default? What flag
    changes this, and what's the exact symptom if you forget it?

17. What is the functional difference between `git stash pop` and `git
    stash apply`? Under what specific circumstance does `pop` behave
    exactly like `apply` (i.e., NOT remove the entry)?

18. You dropped a stash by mistake. Is it recoverable, and how? What is
    the one thing you should have paid attention to at drop time — and
    what is your fallback if you did not? Does it matter whether `git
    gc` has run?

19. `git clean -n` lists one file. `git clean -nd` lists that file plus
    two directories. Why? What additional flag is needed to also remove
    `.gitignore`d content, and what's the risk of using it carelessly?

20. A branch was deleted with `git branch -D` before being merged
    anywhere. Explain, step by step, why `git log --oneline --all` stops
    showing its unique commit while `git reflog` still does. Why does
    plain `git branch -d` refuse in the same situation?

---

**Check your answers.** Reveal the answer key only after writing all 20.

<details>
<summary>Answer key — reveal after attempting all 20</summary>

**1.** Untracked (Git has never seen it), staged (in the index, ready
for the next commit), modified (tracked, but working directory differs
from the index), unmodified (working directory = index = HEAD). `git
status` never displays unmodified files — an empty `git status` after a
commit means everything is unmodified, not that Git forgot about them.

**2.** `MM` = left column M (index differs from HEAD — a modification is
staged) + right column M (working directory differs from the index —
further edits made after staging). `git diff` shows only the
right-column portion (unstaged changes vs. the index). `git diff
--cached` shows only the left-column portion (staged changes vs. HEAD).

**3.** `git restore --staged <file>` needs HEAD to resolve, because it
restores the index entry to HEAD's version; in a repo with no commits it
fails with `fatal: could not resolve 'HEAD'`. `git rm --cached <file>` has
no HEAD dependency — it removes the index entry and works in a
zero-commit repo.

**4.** `git show :app.js` (leading colon, no ref) reads the file's
current STAGED version from the index. `git show HEAD:app.js` reads the
version from the last commit. Together with `cat app.js` (working
directory), these show all three areas at once.

**5.** `git add .` from `src/utils/` stages only changes in `src/utils/`
and its subdirectories — files elsewhere in the repo are untouched. `git
add -A` stages the entire repository regardless of the current
directory.

**6.** `-S "text"` (the pickaxe) finds commits where the number of
occurrences of that exact string changed — added or removed — not just
commits whose diff happens to mention it. `-G "regex"` finds commits
where an added or removed diff line matches the regex. `-S` is the one
for "which commit changed how many times this string appears."

**7.** Without `--all-match`, multiple `--grep` patterns are OR'd — a
commit matching EITHER is shown. `--all-match` changes this to AND — a
commit must match EVERY `--grep` pattern.

**8.** `git shortlog` summarizes history by author — grouping and
counting commits per person — which `git log` alone does not present in
an aggregated, at-a-glance form.

**9.** `--author="name"` (filter to one author) and `--since="date"` /
`--until="date"` (time range), usually with `--oneline`. `--stat` is
also a good answer: it shows which files changed, without full diffs.

**10.** `HEAD~N` is the commit N steps back from HEAD along the current
line of history (`HEAD~1` = the parent, `HEAD~3` = three back). `git
reset --soft HEAD~2` moves the branch pointer back two commits and
leaves their changes staged, so one `git commit -m "clean message"`
creates the single replacement commit. The two wip commits become
unreachable but are still recoverable via the reflog.

**11.** `--soft`: (a) yes, moves the pointer; (b) no; (c) no. `--mixed`
(default): (a) yes; (b) yes, resets to match the new HEAD; (c) no.
`--hard`: (a) yes; (b) yes; (c) yes, overwrites tracked files to match.
Each mode does everything the one above it does, plus one more layer.

**12.** `git revert` creates a NEW commit containing the inverse of the
target's changes — the original commit and its hash are never touched,
so nobody who already has that commit sees anything rewritten. `reset`
moves the branch pointer backward and `amend` replaces the commit with a
new hash — either way the branch no longer points to a commit others may
have already fetched, producing a genuine divergence the next time
anyone pushes or pulls.

**13.** It creates a new commit object with a new hash — commit hashes
derive from content, so nothing is edited in place. The old commit
becomes unreachable from any branch but is not deleted. Recover it from
`git reflog` (the entry just before `commit (amend):`, e.g. `HEAD@{1}`),
then `git reset --hard HEAD@{1}`. `ORIG_HEAD` does NOT help: amend does
not write it (reset, merge, rebase, pull and `stash push` do; revert,
switch and cherry-pick do not). HEAD's reflog keeps the old commit safe
even from `git gc --prune=now`, until that reflog entry expires.

**14.** `git reflog` (the `HEAD@{N}: commit:` entry from before the
reset) and `.git/ORIG_HEAD` (written by `reset`, holds the pre-reset
hash). Limit: the reflog entry for a commit no longer reachable expires
after `gc.reflogExpireUnreachable` (default 30 days). While that entry
exists, even `git gc --prune=now` keeps the commit. `gc.pruneExpire`
(default 2 weeks) governs only objects that NOTHING references.
Uncommitted, never-staged work discarded by `reset --hard` has no
recovery path at all — it was never a Git object.

**15.** `git restore --staged <file>` — scoped to the index, for exactly
one file. The wrong-tool mistake is `git reset --hard`: it resets the
ENTIRE working directory and index to HEAD, silently discarding any
other file's unstaged edits — no error, no warning.

**16.** No — untracked files are skipped by default. `-u` includes them
(`git stash push -u`). The symptom if forgotten: after stashing, `git
status` still shows the file as `??` — it was never shelved, even though
the working directory otherwise looks clean.

**17.** `pop` reapplies the stash AND removes the entry — but only if
the apply completes without conflict. `apply` reapplies and never
removes the entry. When a `pop` conflicts, it behaves like `apply`: Git
prints "The stash entry is kept in case you need it again," and a manual
`git stash drop` is needed afterward.

**18.** Yes. A stash is a commit; `drop` removes only the list entry.
Recover with `git stash apply <hash>` using the hash `git stash drop`
printed. Fallback if you did not note it: `git fsck --lost-found` lists
dangling commits — the stash is the one whose subject reads `On
<branch>: <message>` (check with `git log -1 --format=%s <hash>`), and
`git stash apply` accepts that hash. It does depend on gc: a plain `git
gc` keeps the dropped stash (unreferenced objects live `gc.pruneExpire`,
2 weeks), but `git gc --prune=now` deletes it for good — nothing else
references it (`fatal: '<hash>' is not a stash-like commit`).

**19.** Without `-d`, `git clean` skips untracked DIRECTORIES entirely;
only top-level untracked files are considered. `-d` includes untracked
directories and everything inside them. `-x` additionally removes
`.gitignore`d content — the risk is deleting things like a whole
`node_modules/` or build output that was ignored on purpose, so always
preview with `-nx` first. (`-fd` alone leaves ignored files such as
`build.log` alone.)

**20.** `git branch -D` removes only the branch's ref file — the one
path that let you reach that commit by walking parent pointers from a
ref. The commit object is untouched (`git cat-file -t <hash>` still says
`commit`). `git log --all` unions what is reachable from every EXISTING
ref, so the commit drops out. `git reflog` records every commit HEAD has
pointed to, independent of current refs, so the hash is still there —
and that reflog entry is also what protects the object from `gc
--prune=now`. Plain `git branch -d` refuses because it checks the branch
against HEAD (or its upstream) and finds it unmerged; `-D` skips that
check.

</details>

---

## Part 2 — Hands-On Practical

**Do this from memory. No notes. No demo READMEs open.**

You have 45 minutes.

---

### Task

Work in a temporary folder inside this document's folder, so nothing is
left behind. Open a terminal there and run:

```bash
mkdir practical-tmp && cd practical-tmp && git init -q -b main
```

Your global name and email (Demo 01) are used for the commits. Create
`a.js`, `b.js` and a `.gitignore` that lists `build.log`, then make one
initial commit.
By the end you must have done all eight stages below, in order. Use
`git checkout -b` or `git switch -c` for branches — either is fine.

1. **Selective staging.** Edit both files, stage both, then unstage only
   `b.js` using `git restore --staged`. Commit `a.js` alone, then discard
   the remaining `b.js` edit. Status ends clean.
2. **Squash with `reset --soft`.** Make two commits whose messages start
   with `wip:`, then replace them with ONE clean commit using
   `git reset --soft HEAD~2` (not any other method).
3. **Pickaxe.** Use `git log -S` to find the commit that introduced a
   specific string.
4. **Revert.** Commit a deliberate mistake, undo it with `git revert`
   (the mistake stays in history), and prove the tree matches the commit
   before the mistake.
5. **`reset --hard` and recover.** Commit a change, throw it away with
   `git reset --hard HEAD~1`, then bring it back using `ORIG_HEAD`.
6. **Stash drop and recovery.** Stash a change with `-m`, drop it, and
   restore it with `git stash apply <hash>` using only the hash `drop`
   printed. Then stash again, drop again WITHOUT noting the hash, and
   find it with `git fsck --lost-found`.
7. **Deleted-branch recovery.** Create a branch, give it one unique
   commit, return to `main`, delete the branch with `git branch -D`,
   show that `git log --oneline --all` no longer lists the commit, find
   it in `git reflog`, and recreate the branch at that hash.
8. **Clean.** Create an untracked file, an untracked directory with a
   file in it, and write to the ignored `build.log`. Preview with
   `git clean -nd`, remove with `git clean -fd`, and confirm the ignored
   file is still there.

### Commands you are expected to use (in some order)

```
git init -b main        (already run in the setup above)
git add / git commit
git restore --staged / git restore
git reset --soft / git reset --hard
git log -S
git revert
git stash push -m / git stash drop / git stash apply <hash>
git fsck --lost-found
git checkout -b (or git switch -c) / git branch -D
git log --oneline --all
git reflog
git branch <name> <hash>
git cat-file -t
git clean -nd / git clean -fd
```

### Verification checklist

```bash
# 1. Selective staging worked
git log --oneline -1            # Expect: your a.js commit
git status -s                   # Expect: empty (clean)

# 2. wip commits squashed into one clean commit
git log --oneline               # Expect: no "wip:" lines; one clean message

# 3. Pickaxe finds the introducing commit
git log -S"<your string>" --oneline   # Expect: exactly that commit

# 4. Revert left history intact and the tree matches the pre-mistake state
git log --oneline -3            # Expect: Revert "<mistake>" on top of it
git diff HEAD~2 --stat          # Expect: no output (same tree)

# 5. reset --hard undone via ORIG_HEAD
git reset --hard HEAD~1 && git reset --hard ORIG_HEAD
git log --oneline -1            # Expect: the commit you threw away is back

# 6. Dropped stash recovered
git stash list                  # Expect: empty after your apply
git fsck --lost-found           # Expect: "dangling commit" lines; the one
                                # whose `git log -1 --format=%s <hash>`
                                # reads "On main: <your message>" is it

# 7. Deleted branch: invisible to --all, visible in the reflog
git log --oneline --all | grep "<commit message>"; echo "exit $?"
                                # Expect: exit 1 (not found), before recovery
git reflog | grep "<commit message>"    # Expect: a commit: entry
git branch <name> <hash>; git cat-file -t <hash>
                                # Expect: commit  (the object never changed)

# 8. Clean removed untracked files, not ignored ones
git clean -nd                   # Expect: "Would remove" lines for both
git clean -fd; ls               # Expect: a.js b.js build.log only
```

**What a correct run shows** (Git 2.56.1; your hashes will differ): stage 1 shows `M  a.js` and
` M b.js` before the commit and a clean status after; stage 2 leaves
`Add retry limit` on top of `Update a.js` with no `wip:` lines; stage 3
returns the one commit; stage 4 prints `Revert "Break build"` and an
empty `git diff HEAD~2 --stat`; stage 5 returns to the `Experiment`
commit through `ORIG_HEAD`; stage 6 — `git stash drop` printed the hash
and `git stash apply <hash>` restored the change with the stash list
empty, and after a second drop `git fsck --lost-found` listed the stash
commit with subject `On main: idea2`; stage 7 — `git branch -D` printed
`Deleted branch feature/x (was a02b42b)`, the `--all` grep exited 1, the
reflog showed `HEAD@{1}: commit: Feature work`, and `git cat-file -t`
printed `commit`; stage 8 — `clean -nd` listed `scratch.txt` and
`tmp/`, and after `clean -fd` `ls` showed `a.js b.js build.log`.

### Clean up

When you have finished and passed (or stopped), remove the temporary
folder. It holds only the throwaway repository; every command above is
local to it, so no Git setting was changed.

```bash
cd .. && rm -rf practical-tmp
```

```
# .gitignore entry for this document's folder
practical-tmp/
```

### If you get stuck

Note exactly where you got stuck and which command you could not recall.
Stage 1 → Demo 06 (the three areas, `restore --staged`). Stage 3 → Demo
07 (`-S`). Stages 2, 4, 5 → Demo 08 (`reset --soft`, `revert`,
`ORIG_HEAD`). Stages 6, 7, 8 → Demo 09 (`stash drop`, reflog recovery,
`clean`). Do not look it up mid-practical — mark it, finish what you
can, then look it up after the timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> Every question below tests material distinct from Part 1's Cold
> Recall — none of these 16 restate a Cold Recall fact in
> multiple-choice form. Together, the two sections cover more ground
> than either would alone.

---

**Q1.** A diff hunk header reads `@@ -8,2 +8,6 @@`. What does this
indicate?

- A) 8 conflicts were resolved, 2 remain, 6 total
- B) In the old file, the hunk starts at line 8 spanning 2 lines; in the
  new file, it starts at line 8 spanning 6 lines — net 4 lines added
- C) Line 8 changed twice before settling on 6 characters
- D) The file has 8 hunks, 2 of which conflict

<details>
<summary>Answer</summary>

**B** — the format is `@@ -old_start,old_count +new_start,new_count @@`.
Both sides start at line 8; the old version spans 2 lines, the new 6, a
net gain of 4 lines.

</details>

---

**Q2.** You run `git restore newfile.txt`, where `newfile.txt` has never
been tracked. What happens?

- A) It silently does nothing
- B) It stages the file automatically first, then restores it
- C) It creates an empty file
- D) It fails with `error: pathspec 'newfile.txt' did not match any
  file(s) known to git` — there is nothing in the index or HEAD to
  restore from

<details>
<summary>Answer</summary>

**D** — `git restore` fails loudly on an untracked file. There is no index entry and no HEAD version to pull from, so
Git refuses with a pathspec error.

</details>

---

**Q3.** During `git add -p`, two edits sit on adjacent lines with no
unchanged line between them. Which choices does Git offer for that hunk?

- A) `[y,n,q,a,d,e,p,P,?]` — there is no `s` (split), because splitting
  needs unchanged context between the edits; use `e` to edit the hunk by
  hand
- B) `[y,n,q,a,d,s,e,p,P,?]` — `s` always works and splits every hunk
- C) Only `y` or `n` — the hunk must be taken whole or skipped
- D) `[y,n,q,a,d,f,?]` — `f` forces a split

<details>
<summary>Answer</summary>

**A** — with adjacent edits the prompt lists `y,n,q,a,d,e,p,P,?` and no
`s`. `s` appears only when unchanged context separates the changes (then
the list is `y,n,q,a,d,s,e,p,P,?`); otherwise `e` is the way to stage part
of the hunk. (Git 2.43.0 printed the same lists without `p,P`.)

</details>

---

**Q4.** `git log --since="1 week ago"` filters commits based on which
date field?

- A) Author date
- B) The file's last-modified timestamp on disk
- C) Committer date
- D) Whichever date is earlier

<details>
<summary>Answer</summary>

**C** — `--since` / `--until` filter by committer date, not author date.
This matters most for rebased or cherry-picked commits, where the two
can differ significantly.

</details>

---

**Q5.** `git show <hash> app.js` (space, not a colon) — what actually
happens?

- A) It errors: "ambiguous argument"
- B) It succeeds, but shows the commit's diff restricted to that path —
  not the file's raw content at that commit
- C) It shows the file's raw content, same as with a colon
- D) It opens `app.js` in the default editor

<details>
<summary>Answer</summary>

**B** — it does not error. Without the colon, the path is a
pathspec restricting the commit's diff — not the same as `git show
<hash>:app.js`, which prints the raw file at that commit.

</details>

---

**Q6.** What does `git log --oneline --diff-filter=A --name-only` show?

- A) Only the filenames of files that were deleted
- B) A total count of how many files were added across the repo
- C) Every file ever added, ungrouped, with no commit lines
- D) Commits that added at least one new file, each followed by the
  names of the files added in that commit

<details>
<summary>Answer</summary>

**D** — `--diff-filter=A` restricts output to commits that added at
least one file; `--name-only` lists the added filenames under each
matching commit.

</details>

---

**Q7.** `git reset` is run with no arguments at all. What does it do?

- A) Unstages everything currently staged; HEAD does not move
- B) Nothing happens without a target
- C) Discards all uncommitted changes, staged and unstaged
- D) Moves HEAD back one commit

<details>
<summary>Answer</summary>

**A** — bare `git reset` is `--mixed HEAD` — the target is HEAD itself,
so the branch pointer does not move. Only the index is reset to HEAD, so
everything staged becomes unstaged and your files are untouched.

</details>

---

**Q8.** `app.js` is tracked and has unstaged local modifications. You
run plain `git rm app.js` (no `--cached`, no `-f`). What happens?

- A) It succeeds silently, discarding the modifications
- B) It automatically stashes the modifications first
- C) Git refuses with `error: the following file has local
  modifications:` — `-f` is needed to force it, `--cached` to keep the
  file on disk
- D) It removes the file from the index only, leaving it on disk

<details>
<summary>Answer</summary>

**C** — plain `git rm` protects uncommitted
work: with unstaged modifications it refuses (with staged changes the
message is `…has changes staged in the index:`) rather than delete the
file and the edits together.

</details>

---

**Q9.** `git reset <commit>` (any mode) — what does it do to the branch,
mechanically?

- A) It creates a new branch and switches to it
- B) It moves the current branch's ref so it points at `<commit>`;
  nothing is deleted from `.git/objects/`
- C) It deletes all later commits from `.git/objects/` at once
- D) It only works if `<commit>` is a descendant of the current HEAD

<details>
<summary>Answer</summary>

**B** — reset rewrites the one small ref file the branch is. The
"removed" commits become unreachable but remain as objects until pruning
— which is why `ORIG_HEAD` and the reflog can bring them back.

</details>

---

**Q10.** `git cat-file -p stash@{0}` shows two `parent` lines instead of
one. What does the second parent represent?

- A) Two unrelated commits merged together
- B) A pointer to the previous stash entry in the list
- C) The base commit (HEAD at stash time) is the first parent; the
  second captures the index (staged) state at that moment
- D) A decoding error — stash entries have no parents

<details>
<summary>Answer</summary>

**C** — a stash entry has the base commit as first parent and
the staged/index state as second. That structure is what lets pop/apply
restore both staged and unstaged changes.

</details>

---

**Q11.** During a `git stash pop` conflict, the markers read "Updated
upstream" / "Stashed changes" instead of branch names. Why?

- A) A stash conflict has no second branch involved, so Git uses generic
  labels — the resolution process is otherwise the same as a merge
  conflict
- B) The stash was created on a different machine
- C) It indicates the stash is corrupted
- D) These labels only appear after `git pull`

<details>
<summary>Answer</summary>

**A** — a stash conflict is not between two branches, so Git
cannot name the sides after branches. Resolve it the usual way: edit,
`git add`, then drop the kept stash.

</details>

---

**Q12.** You `git stash drop` an entry, then run a plain `git gc`, then
`git gc --prune=now`. After each, can `git stash apply <printed-hash>`
still work?

- A) Yes after both — the reflog protects dropped stashes
- B) No after both — `drop` deletes the object immediately
- C) No after the plain `gc`, yes after `--prune=now`
- D) After the plain `gc`: yes (the object is unreferenced but younger
  than `gc.pruneExpire`, 2 weeks). After `--prune=now`: no — `fatal:
  '<hash>' is not a stash-like commit`

<details>
<summary>Answer</summary>

**D** — unlike a commit discarded by `reset`, a
dropped stash has no reflog entry holding it, so only the 2-week prune
window protects it, and `--prune=now` removes that window.

</details>

---

**Q13.** Which of these commands writes `ORIG_HEAD`?

- A) `git commit --amend`
- B) `git reset --hard HEAD~1`, `git merge`, `git rebase`, `git pull`
  and `git stash push`
- C) `git revert HEAD`
- D) `git switch main`

<details>
<summary>Answer</summary>

**B** — `ORIG_HEAD` is written by reset (all modes), merge, rebase, pull
and `stash push`. It is NOT written by amend, revert, switch or
cherry-pick — so after an amend, use the reflog, not `ORIG_HEAD`.

</details>

---

**Q14.** You run `git reset --hard HEAD~1`, discarding a committed
change, then `git gc --prune=now`. Is the discarded commit gone?

- A) Yes — `--prune=now` deletes every unreachable object
- B) No — it survives only because `gc.pruneExpire` is 2 weeks
- C) No — HEAD's reflog still references it, so it survives `gc
  --prune=now` until that reflog entry expires
  (`gc.reflogExpireUnreachable`, 30 days)
- D) Yes, but `ORIG_HEAD` still lets you read its contents

<details>
<summary>Answer</summary>

**C** — `cat-file -t` still prints `commit`
after `gc --prune=now`. Objects a reflog entry references are not
pruned, which is why a `reset` mistake is recoverable for weeks while a
dropped stash is not.

</details>

---

**Q15.** You are in `sub/` and run `git restore --staged .`. What is
unstaged? What does `git restore --staged :/` do from the same place?

- A) `.` unstages only changes under `sub/`; `:/` unstages the whole
  repository from the repository root
- B) `.` unstages the entire repository; `:/` is an error
- C) Both unstage only `sub/`
- D) Neither — `restore --staged` needs a filename

<details>
<summary>Answer</summary>

**A** — a pathspec is relative to the current
directory, so `.` means "here and below"; `:/` anchors the pathspec at
the repository root.

</details>

---

**Q16.** `build.log` is `.gitignore`d, and `scratch.txt` and `tmp/` are
untracked. After `git clean -fd`, what is left?

- A) Nothing — `-fd` removes every untracked and ignored file
- B) `scratch.txt` — `-d` only removes directories
- C) `tmp/` — directories are never removed by `clean`
- D) `build.log` — `-d` removes the untracked directory and file, but
  ignored files need `-x`

<details>
<summary>Answer</summary>

**D** — `clean -fd` removes untracked files and directories;
ignored content survives unless you add `-x`. Always preview with `-n`
first.

</details>

---

Score guide — this is a milestone, not a demo:

| Score | Action |
|---|---|
| 15–16/16 | Proceed to Section 3 |
| 13–14/16 | Review the specific missed topics, re-attempt only those, then proceed |
| Below 13/16 | Treat as a failed component — see Part 4 |

---

## Part 4 — Pass Criteria

### To proceed to Section 3

| Component | Requirement |
|---|---|
| Cold recall | 16 of 20 questions answered correctly without looking anything up |
| Hands-on practical | All 8 verification checks pass |
| Quiz | 13 of 16 questions correct |

**All three components must meet their threshold.** A perfect quiz score
does not compensate for failing the practical. The practical is the
primary signal.

### If you do not pass

| Failure area | Action |
|---|---|
| Block A (Demo 06) | Re-read Demo 06's lifecycle and staging sections. Re-attempt that block only |
| Block B (Demo 07) | Re-read Demo 07's `git log` filter and pickaxe sections. Re-attempt that block only |
| Block C (Demo 08) | Re-read Demo 08's reset, revert and amend sections and its `ORIG_HEAD` table. Re-attempt that block only |
| Block D (Demo 09) | Re-read Demo 09's stash, clean and reflog sections. Re-attempt that block only |
| Hands-on practical — specific stage | Review that command's introduction block in the demo named under "If you get stuck". Run just that stage in isolation. Then redo the full practical |
| Hands-on practical — full flow | Re-read Demo 08's undo sections and Demo 09's stash-recovery and reflog sections in full, then redo the practical the next day — not the same day |
| Quiz below threshold | Review the relevant demo's Anki cards for the topics you missed. Re-attempt the quiz after 24 hours |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt.

### After you pass — recovery reference

Checked on Git 2.56.1. Keep this table: it answers "can I get it
back?" for every destructive command in this section.

| You ran | What was discarded | Survives `gc --prune=now`? | Where to look |
|---|---|---|---|
| `reset --hard` | a committed change | Yes, while HEAD's reflog entry lasts (30 days, `gc.reflogExpireUnreachable`) | `git reflog`, `ORIG_HEAD` |
| `reset --hard` | uncommitted, never-staged edits | Never existed as an object | Nowhere |
| `commit --amend` | the old commit | Yes, same reflog protection | `git reflog` (`HEAD@{1}`); not `ORIG_HEAD` |
| `stash drop` | the stash commit | No. A plain `gc` keeps it (2 weeks, `gc.pruneExpire`); `--prune=now` deletes it | The hash `drop` printed, `git fsck --lost-found` |
| `branch -D` | the branch name | Yes, if HEAD's reflog recorded the commit | `git reflog` |
| `clean -f` / `-fd` | untracked files | Never in Git | Nowhere |

---

## Part 5 — What's in Section 3

Section 3 is **Branching & Navigation**. It is where the model behind
this section's commands is made explicit, then shown in three GUIs.
Nothing there re-teaches the commands tested here — it assumes them.

| Demo | Topic | How it builds on this gate |
|---|---|---|
| 10 | Branches: internals and reachability | Explains why the deleted-branch recovery in Demo 09 works: a branch is one ref file, and a commit with no ref reaching it is unreachable, not deleted |
| 11 | HEAD and detached HEAD | The same reflog and `ORIG_HEAD` mechanics, applied to commits made with no branch attached |
| 11b | Refs: names, storage and the ref commands | Generalises the branch file to every ref (tags, `HEAD`, `ORIG_HEAD`, `refs/stash`) and shows `packed-refs`, where a branch's value goes after `git gc` |
| 12a | SourceTree | Panels map onto commands from this gate: the Stashes panel = `git stash list`, the History view = `git log --graph` |
| 12b | VS Code Source Control | The same mapping, native to the editor most developers already use |
| 12c | GitLens | What a GitLens-class extension adds on top of native tooling, plus a three-way comparison across Demo 12 |

The Section 3 milestone owns reachability, `merge-base`, detached HEAD
and the ref commands. If Section 3 feels harder than it should, the gap
is usually in the recovery tools tested here.

---

*Section 2 milestone — Git Mastery Labs*
*Covers: Demos 06–09 — Core Daily Workflow*