# Section 1 Milestone — Command Fluency Gate
## Git Foundations & Internals

> **This is not a demo. It is a gate.**
>
> Complete this after finishing Demo 05 and before starting Section 2.
> Close your notes. Work from memory. The goal is not to check whether
> you remember facts — it is to confirm you can use this knowledge under
> pressure, without looking anything up.
>
> Section 2 (everyday workflow: branching, merging, remotes, history
> inspection) builds directly on the Section 1 mental model. If the
> object model, staging area, and commit chain are shaky here, every
> Section 2 concept will require re-explaining the foundation underneath
> it. Do not move forward until you pass this gate.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

The answers to all of these are in the demos you have completed.
If you cannot answer a question, note which demo to re-read before
the practical.

---

**Block A — Object Model (Demos 01–03)**

1. Git stores exactly four object types. Name all four and state in
   one sentence what each one stores.

2. You have a file containing `hello\n` (6 bytes). Write the exact
   shell command that reproduces the SHA-1 hash Git would compute for
   this file as a blob — without using any git command.

3. A colleague says `git diff` between two commits computes a diff of
   the stored patch objects. What is actually happening?

4. You run `git gc`. A blob that was created three days ago by `git add`
   but never referenced by any commit is in `.git/objects/`. Will `git gc`
   delete it today? What two config values control this, and what are
   their defaults?

5. What is the difference between a loose object and a pack file? When
   does a loose object become part of a pack file?

---

**Block B — Staging Area & Index (Demo 04)**

6. Name the four fields the index stores per file that make `git status`
   fast on large repositories. Explain the two-step check `git status`
   performs and what each step does.

7. You run `git add src/utils/helpers.js`. Name the two things Git does
   internally — one to `.git/objects/`, one to `.git/index`. Does `git add`
   create any tree objects? Why or why not?

8. You stage `config.json`, then edit it without re-staging. `git status`
   shows it in both "Changes to be committed" and "Changes not staged."
   Explain exactly why both entries are correct.

9. What is the difference between `git diff` and `git diff --cached`?
   What does `git diff HEAD` require that the other two do not?

10. You run `git rm --cached config.json` and get an error about staged
    content differing from both the file and HEAD. What are the exact
    conditions that trigger this error? What are your two options to
    resolve it?

---

**Block C — Commits, HEAD, and Branch Refs (Demo 05)**

11. Name every field stored in a commit object. Which field is absent
    only in the root commit?

12. You run `git commit-tree <tree> -m "message"` and the command
    succeeds. Is the commit now part of your repository's history?
    What additional step is required, and what exact command performs it?

13. What does `.git/HEAD` contain in normal (attached) state? What does
    it contain in detached HEAD state? When does detached HEAD occur?

14. A branch in Git is described as "a file containing one commit hash."
    What is that hash? When is the file updated? Where on disk does it live?

15. You run `git rebase main` and your colleague's commit — which changed
    three lines in `app.js` — now has a completely different hash. The
    file changes are identical. Why did the hash change? Name every field
    of the commit object that changed during the rebase.

---

**Block D — Commands and Flags**

16. What does `git cat-file -p` do? What does `-t` do? What does `-s` do?

17. You want to list every object currently in `.git/objects/` along with
    its type and size. What is the exact command?

18. `git mktree` vs `git write-tree` — when would you use each? What is
    the required input for each?

19. `git update-ref` vs `git commit` — both update a branch ref. What is
    the key difference in what else they do?

20. You need to find the root tree hash of the current HEAD commit without
    reading the commit object manually. What is the exact command?

---

**Check your answers.** Reveal the answer key only after writing all 20.

<details>
<summary>Answer key — reveal after attempting all 20</summary>

**1.** blob (file contents — just the raw bytes, no filename), tree
(directory listing — names, modes, and hashes of its children), commit
(snapshot pointer — tree hash, parent hash, author, committer, timestamp,
message), annotated tag (named label — points to any object with a message
and tagger identity).

**2.**
```bash
printf "blob 6\0hello\n" | shasum
```
Git prepends `type SP length NUL` before hashing. "hello\n" is 6 bytes.
The length must be exact.

**3.** Git stores no patch objects. A diff is computed on demand by
comparing the tree objects two commits point to — specifically the blob
hashes for each path. Where hashes differ, Git decompresses both blobs and
computes the text diff in memory. Nothing is stored.

**4.** No — `git gc` will not delete it today. Two config values control
when unreachable objects are removed:
- `gc.pruneExpire` (default: 2 weeks) — minimum age before a loose
  unreachable object can be pruned.
- `gc.reflogExpireUnreachable` (default: 30 days) — minimum age for
  unreachable reflog entries.
At 3 days old, neither window has passed. Use `git gc --prune=now` to
remove all unreachable objects immediately regardless of age.

**5.** A loose object is a single zlib-compressed file stored at
`.git/objects/<first2>/<remaining38>` — one file per object. A pack file
combines many objects into one binary file with delta compression. Loose
objects become pack file entries when `git gc` runs, when you push/clone,
or when Git decides loose count is high enough to trigger auto-packing.

**6.** `ctime`, `mtime`, `sha1`, `name` (plus `dev`, `ino`, `mode`, `uid`,
`gid`, `size`, `flags`). Two-step check: (1) compare working directory
file's current `ctime`/`mtime` against stored values — if they match, trust
the stored hash and stop. (2) If timestamps differ, re-read the file, recompute
the SHA-1, compare against stored hash — if hash matches, content unchanged
(update stored timestamps); if hash differs, report modified.

**7.** `.git/objects/`: computes SHA-1 of (blob header + file content) and
writes a new compressed blob object. `.git/index/`: creates or updates an
entry for `src/utils/helpers.js` storing the blob hash, mtime, ctime, size,
and path. `git add` creates NO tree objects — trees are created only when
`git write-tree` runs (internally during `git commit`).

**8.** The index holds the version from the last `git add` (call it v1).
The working directory has a newer version (v2 — edited after staging). Git
tracks both independently. "Changes to be committed" = v1 in the index.
"Changes not staged" = the diff between the index (v1) and working
directory (v2). Both are correct simultaneously — neither overwrites the other.

**9.** `git diff` compares working directory against the index — shows what
has changed but not yet been staged. `git diff --cached` compares the index
against HEAD — shows what the next commit will contain. `git diff HEAD`
compares the working directory + index against HEAD — shows everything
changed since the last commit, staged or not. `git diff HEAD` requires at
least one commit to exist; `git diff` and `git diff --cached` work in a repo
with zero commits.

**10.** The error fires when three conditions are simultaneously true: the
index holds a version of the file, the working directory has a different
version (edited since last `git add`), and HEAD either does not exist or
has yet another different version. In this state, the staged version exists
nowhere else — removing the index entry would permanently discard it.
Options: (1) `git rm -f --cached config.json` — force remove, accepting
that the staged version is discarded. (2) `git add config.json` first to
sync the index with the working directory, then `git rm --cached config.json`
succeeds without force.

**11.** Every commit object field: `tree` (root tree hash), `parent`
(parent commit hash — one per parent), `author` (name, email, timestamp),
`committer` (name, email, timestamp), blank line, commit message. The
`parent` field is absent only in the root commit.

**12.** No. `git commit-tree` creates a commit object in `.git/objects/`
and returns its hash, but nothing points to it — no branch, no HEAD
resolution. The commit is unreachable from any ref. The additional step:
`git update-ref refs/heads/<branch> <commit-hash>` — writes the commit hash
into the branch file, making the commit reachable as the tip of that branch.

**13.** Normal (attached): `.git/HEAD` contains `ref: refs/heads/main` — a
symbolic reference to the current branch. Detached: `.git/HEAD` contains a
commit hash directly. Detached HEAD occurs when you `git checkout <hash>`,
`git checkout <tag>`, or `git checkout <remote-branch>` directly.

**14.** The hash of the latest commit on that branch. The file is
overwritten every time a new commit is made on that branch — by `git update-ref`
(plumbing) or by `git commit` internally (porcelain). It lives at
`.git/refs/heads/<branchname>`.

**15.** The hash changed because the commit object's fields changed:
`parent` changed (rebased onto a new base commit — different parent hash),
`committer` changed (the person running the rebase, at the time of the
rebase — different name/email/timestamp), `committer timestamp` changed
(current time). The `author`, `author timestamp`, `tree`, and `message`
fields are unchanged. Because SHA-1 is computed from all fields, any
single field change produces a completely different hash.

**16.** `git cat-file -p <hash>` pretty-prints the object's content in
human-readable form (format depends on object type). `-t` prints the object
type (blob, tree, commit, tag). `-s` prints the object size in bytes.

**17.**
```bash
git cat-file --batch-all-objects --batch-check
```
Lists every object in `.git/objects/` with its hash, type, and size.
Does not require specifying individual hashes.

**18.** `git mktree` — reads explicit tree entries from stdin in the format
`mode SP type SP hash TAB name`, one per line. Use when building a tree
object by hand, specifying exactly which blobs/subtrees to include.
`git write-tree` — reads the current `.git/index` and builds the complete
tree hierarchy from it automatically. Use when you want to convert the
current staged state into tree objects. `git write-tree` requires a
populated index; `git mktree` requires you to supply entries explicitly.

**19.** `git update-ref refs/heads/main <hash>` — only updates the branch
file. Nothing else changes: the index is untouched, the working directory
is untouched, no commit object is created, HEAD's target is unchanged.
`git commit` — creates a blob for any staged changes, calls `git write-tree`
to create tree objects, calls `git commit-tree` to create a commit object,
then calls `git update-ref` to update the branch. Five operations, not one.

**20.**
```bash
git rev-parse HEAD^{tree}
```
`HEAD^{tree}` dereferences HEAD (→ commit) then dereferences the commit
to its tree. Returns the root tree hash.

</details>

---

## Part 2 — Hands-On Practical

**Do this from memory. No notes. No demo READMEs open.**

You have 30 minutes. Build the following from a blank terminal using
only plumbing commands — no `git add`, no `git commit`.

---

### Task

Start with a completely empty directory. By the end, you must have:

- A Git repository with two commits on `main`
- Commit 1: a root commit containing two files at the repo root
  (`README.md` and `app.js`), each with any content you choose
- Commit 2: a child commit where `README.md` has been updated
  (any change), `app.js` is unchanged
- `git log --oneline` showing both commits in order
- `cat .git/refs/heads/main` showing the second commit's hash
- `git cat-file -p <commit2-hash>` showing a `parent` line pointing
  to the first commit

### Commands you are expected to use (in some order)

```
git init
git hash-object --stdin -w
git mktree
git write-tree
git commit-tree
git update-ref
git cat-file -p
git cat-file -t
git log --oneline
cat .git/HEAD
cat .git/refs/heads/main
git rev-parse HEAD
```

You may use shell variables (`BLOB=`, `TREE=`, `COMMIT=`) to store hashes.

### Verification checklist

When you believe you are done, run each of these and confirm the output:

```bash
# 1. Two commits in history
git log --oneline
# Expect: exactly 2 lines

# 2. Branch points to most recent commit
cat .git/refs/heads/main
# Copy this hash, then:
git cat-file -t <that-hash>
# Expect: commit

# 3. Second commit has a parent
git cat-file -p $(git rev-parse HEAD)
# Expect: a "parent" line present

# 4. Parent is the root commit (no parent of its own)
PARENT=$(git cat-file -p $(git rev-parse HEAD) | grep "^parent" | awk '{print $2}')
git cat-file -p $PARENT
# Expect: no "parent" line, tree line present, your first message

# 5. app.js blob is reused between commits (structural sharing)
TREE1=$(git cat-file -p $PARENT | grep "^tree" | awk '{print $2}')
TREE2=$(git cat-file -p $(git rev-parse HEAD) | grep "^tree" | awk '{print $2}')
APP1=$(git cat-file -p $TREE1 | grep "app.js" | awk '{print $3}')
APP2=$(git cat-file -p $TREE2 | grep "app.js" | awk '{print $3}')
echo "Commit 1 app.js blob: $APP1"
echo "Commit 2 app.js blob: $APP2"
[ "$APP1" = "$APP2" ] && echo "MATCH — structural sharing confirmed" || echo "MISMATCH"
# Expect: MATCH — app.js content unchanged, same blob hash reused
```

### If you get stuck

Note exactly where you got stuck and which command you could not recall.
That is the specific card or step to review. Do not look it up mid-practical —
mark it, finish what you can, then look it up after the timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> All questions cover commands or flags from Section 1 (Demos 01–05).

---

**Q1.** You run `git hash-object README.md`. The file is NOT written to
`.git/objects/`. What flag is missing?

- A) `--write`
- B) `-w`
- C) `--stdin`
- D) `-p`

<details>
<summary>Answer</summary>

**B** — `-w` tells `git hash-object` to write the object to the object
database. Without it, the hash is computed and printed but nothing is stored.
`--stdin` reads content from stdin instead of a file — unrelated to writing.

</details>

---

**Q2.** You want to create a tree object containing one file entry:
`app.js` with blob hash `abc123`. What exact command creates it?

- A) `git mktree "100644 blob abc123 app.js"`
- B) `printf "100644 blob abc123\tapp.js\n" | git mktree`
- C) `git write-tree abc123 app.js`
- D) `echo "100644 blob abc123 app.js" | git mktree`

<details>
<summary>Answer</summary>

**B** — `git mktree` requires a tab character between the hash and the
filename, not a space. `echo` produces a space; `printf` with `\t` produces
the correct tab. Option D uses a space and fails silently or with a parse
error. `git write-tree` takes no arguments — it reads the index.

</details>

---

**Q3.** What does `git cat-file --batch-all-objects --batch-check` output?

- A) The content of every object in `.git/objects/`
- B) One line per object: hash, type, and size in bytes
- C) Only the reachable objects from HEAD
- D) A summary count of objects by type

<details>
<summary>Answer</summary>

**B** — Each line shows `<hash> <type> <size>` for every object in the
object database, regardless of reachability. It does not print content
(`-p` does that). It does not filter by reachability — orphaned objects
appear too.

</details>

---

**Q4.** You run `git commit-tree $TREE -m "first"` without any `-p` flag.
What kind of commit does this produce?

- A) An error — `-p` is always required
- B) A root commit — no parent line in the object
- C) A commit that automatically inherits HEAD as its parent
- D) An orphaned commit that cannot be read with `git cat-file`

<details>
<summary>Answer</summary>

**B** — Omitting `-p` is exactly how you create the root commit. The
resulting commit object has no `parent` line. Every subsequent commit
must supply `-p <parent-hash>` explicitly — forgetting `-p` silently
creates a second, disconnected root commit rather than erroring.

</details>

---

**Q5.** Which of the following correctly moves the `main` branch to point
to commit hash `abc123`?

- A) `git update-ref main abc123`
- B) `git update-ref refs/heads/main abc123`
- C) `echo abc123 > .git/refs/heads/main`
- D) `git branch main abc123`

<details>
<summary>Answer</summary>

**B** — `git update-ref` requires the full ref path `refs/heads/main`.
Option A uses just `main` — Git refuses with "refusing to update ref with
bad name." Option C works mechanically but bypasses Git's lock-file safety
mechanism (concurrent writes could corrupt the ref). Option D creates a
new branch at that commit but requires the branch not to already exist,
and is porcelain.

</details>

---

**Q6.** You run `git ls-files -s`. What four columns does each line show?

- A) permissions, hash, filename, size
- B) mode, blob hash, stage number, path
- C) hash, type, size, path
- D) mode, hash, timestamp, path

<details>
<summary>Answer</summary>

**B** — `git ls-files -s` outputs `mode blob-hash stage-number path`. The
stage number is 0 for a normal tracked file; 1, 2, or 3 only appear during
an unresolved merge conflict (base, ours, theirs respectively). Option C
describes `git cat-file --batch-check` output, not `ls-files -s`.

</details>

---

**Q7.** `git diff` shows nothing. `git diff --cached` shows changes.
What is the state of the working directory and index?

- A) Nothing is staged; the working directory has changes
- B) Files are staged; the working directory matches the index exactly
- C) Both staging area and working directory are clean
- D) A merge conflict is in progress

<details>
<summary>Answer</summary>

**B** — `git diff` (no flags) compares working directory against the index.
No output means they match. `git diff --cached` compares the index against
HEAD and shows changes — meaning the index has staged content that differs
from the last commit. The working directory is clean relative to the index;
the index has staged content not yet committed.

</details>

---

**Q8.** What does `git rev-parse HEAD^{tree}` return?

- A) The parent commit of HEAD
- B) The root tree hash of the commit HEAD points to
- C) The first blob in HEAD's tree
- D) The SHA-1 of the HEAD ref file itself

<details>
<summary>Answer</summary>

**B** — `^{tree}` is a dereference suffix. `HEAD^{tree}` resolves HEAD
to its commit, then dereferences the commit to its `tree` field — returning
the root tree hash. `HEAD~1` or `HEAD^` would give the parent commit.

</details>

---

**Q9.** You stage a file, then edit it, then stage it again. How many
blob objects now exist in `.git/objects/` for that file?

- A) 1 — Git overwrites the original blob
- B) 2 — one per `git add`, the first now orphaned
- C) 2 — one for the index, one for HEAD
- D) 0 — blobs are only created at commit time

<details>
<summary>Answer</summary>

**B** — Each `git add` writes a new blob. The first blob is not deleted —
Git never deletes objects automatically. It becomes unreachable the moment
the index updates to point to the second blob. Both blobs exist in
`.git/objects/` until `git gc` removes the unreachable one after
`gc.pruneExpire` (default: 2 weeks) passes.

</details>

---

**Q10.** What is the difference between `git add .` and `git add -A`
when run from a subdirectory?

- A) They are identical regardless of current directory
- B) `git add .` stages only the current subdirectory and below;
     `git add -A` stages all changes across the entire repository
- C) `git add -A` also stages untracked files; `git add .` does not
- D) `git add .` is recursive; `git add -A` is not

<details>
<summary>Answer</summary>

**B** — `git add .` is scoped to the current directory and everything below
it. If you are in `src/`, files in the repo root or sibling directories are
not staged. `git add -A` always operates on the entire repository regardless
of where you run it. Both stage new, modified, and deleted files within
their respective scopes; both are recursive within that scope.

</details>

---

**Q11.** A commit object's SHA-1 hash is computed from which fields?
Select all that apply — then identify which answer lists them all correctly.

- A) tree hash, parent hash, message only
- B) tree hash, parent hash, author name/email/timestamp,
     committer name/email/timestamp, message
- C) tree hash, message, committer timestamp only
- D) blob hashes of every file in the tree, message, timestamp

<details>
<summary>Answer</summary>

**B** — Every field in the commit object is included in the hash: tree
hash, parent hash (if present), author identity + timestamp, committer
identity + timestamp, and message. Changing any single field — even the
committer timestamp by one second — produces a completely different hash.
This is why `git rebase` produces new commit hashes even when file content
is identical.

</details>

---

**Q12.** `git cat-file -p <hash>` on a tree object shows `040000 tree
abc123 src`. What does mode `040000` mean?

- A) A regular file with read-only permissions
- B) A directory — this entry points to another tree object
- C) A symbolic link
- D) An executable file

<details>
<summary>Answer</summary>

**B** — Mode `040000` in a Git tree entry means the entry is a directory,
and its hash (`abc123` here) points to another tree object representing
that directory's contents. Mode `100644` = regular non-executable file
(points to a blob). Mode `100755` = executable file (blob). Mode `120000`
= symbolic link (blob containing the link target path).

</details>

---

## Part 4 — Pass Criteria

### To proceed to Section 2

| Component | Requirement |
|---|---|
| Cold recall | 16 of 20 questions answered correctly without looking anything up |
| Hands-on practical | All 5 verification checks pass |
| Quiz | 10 of 12 questions correct |

**All three components must meet their threshold.** A perfect quiz score
does not compensate for failing the practical. The practical is the
primary signal.

### If you do not pass

| Failure area | Action |
|---|---|
| Specific cold recall questions | Re-read the indicated demo section. Re-attempt that block only — not the full recall. |
| Hands-on practical — specific command | Review that command's introduction block in the relevant demo. Run just that step in isolation. Then redo the full practical. |
| Hands-on practical — full flow | Re-read Demo 05 Part 2 (plumbing walkthrough) in full, then redo the practical the next day — not the same day. |
| Quiz below threshold | Review the Anki cards for the commands you missed. Re-attempt the quiz after 24 hours. |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt. The gap between sessions
is part of how memory consolidates.

---

## Part 5 — What's in Section 2

Section 2 is **Git Everyday Workflow** — the commands developers use in
every session, now grounded in the object model you understand from
Section 1.

| Demo | Topic | Why it builds on Section 1 |
|---|---|---|
| 06 | File Lifecycle & Basic Workflow | `git add` / `git commit` as the porcelain face of the plumbing you already know |
| 07 | Inspecting History — The Full Toolkit | `git log` in full depth — all flags, filters, and graph output |
| 08 | Detaching and Reattaching HEAD | Why detached HEAD happens, what it risks, and how to recover |
| 09 | Undoing Changes | `git restore`, `git reset`, `git revert` — when each is appropriate |
| 10 | The Reflog | How Git records every HEAD movement, and how to recover from anything |

The object model from Section 1 is not revisited in Section 2 — it is
assumed. `git reset --hard HEAD~1` makes no sense without knowing what
HEAD is, what `~1` means, and that commits are immutable objects pointing
to trees. You built that understanding in Demos 01–05.

---

*Section 1 milestone — Git Mastery Labs*
*Covers: Demos 01–05 — Git Foundations & Internals*