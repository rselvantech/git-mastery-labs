# Quiz — Demo 03: SHA-1 & Object Storage Deep Dive

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 04.

---

**Q1.** What did the 2017 SHAttered attack actually demonstrate about SHA-1,
and what did Git do in response?

- A) It proved SHA-1 is completely broken and unsafe for any use
- B) It only affected PDF files, not any other file type Git could store
- C) It demonstrated a real, crafted collision using ~9.2×10^18 computations; Git 2.13+ added detection for that specific attack pattern
- D) It had no practical impact and Git made no changes as a result

<details>
<summary>Answer</summary>

**C** — SHAttered was a real, demonstrated collision (two different PDFs
producing the same SHA-1 hash), requiring massive but bounded computation
(~9.2×10^18 SHA-1 computations) and deliberately crafted inputs — not a
random collision. In direct response, Git 2.13+ shipped hardened SHA-1
collision detection that recognizes the specific construction used by
that attack and rejects it.

</details>

---

**Q2.** Why are tree object hashes harder to reproduce manually than blob
hashes, even though both use the same four-field structure?

- A) Tree hashes use SHA-256, not SHA-1, unlike blobs
- B) Inside a tree object, each entry's SHA-1 is stored as 20 raw binary bytes, not the 40-character hex string you see in `cat-file -p` output
- C) Tree objects are not actually hashed — they are looked up by filename
- D) Tree hashes include a random salt value that changes on every read

<details>
<summary>Answer</summary>

**B** — A tree object's on-disk format stores each child's hash as 20 raw
binary bytes, not as the 40-char hex string `git cat-file -p` displays for
readability. To manually reproduce a tree hash from scratch you'd need to
pack each hex hash back into its 20-byte binary form first — unlike a
blob, where you can build the exact input with `printf` and pipe straight
to `shasum`.

</details>

---

**Q3.** After running `git gc`, `git count-objects -vH` shows
`count: 0` and `in-pack: 47`. What is the correct interpretation?

- A) All 47 objects moved from loose files into a pack file — repo is healthy
- B) All 47 objects were deleted — the repo is empty
- C) 47 objects are corrupted — run git fsck to repair
- D) git gc failed — objects should still be in loose form

<details>
<summary>Answer</summary>

**A** — `count: 0` means no loose objects remain.
`in-pack: 47` means all 47 objects are in pack files.
This is the expected healthy outcome of a successful `git gc`.

</details>

---

**Q4.** What does `git fsck --lost-found` do that plain `git fsck
--unreachable` does not?

- A) It deletes all unreachable objects immediately
- B) It repairs corrupted objects automatically
- C) It runs `git gc` as a side effect
- D) It writes dangling objects (commits, blobs, trees) out to files under `.git/lost-found/`, so you can recover content without already knowing its hash

<details>
<summary>Answer</summary>

**D** — `--unreachable` only lists dangling objects by hash in its output.
`--lost-found` goes further and writes the actual dangling objects to
`.git/lost-found/`: commits to `commit/`, other objects such as blobs and
trees to `other/`, named by hash — useful when you need to recover content
but don't already have the hash to pass to `git cat-file -p`.

</details>

---

**Q5.** You run `git add secret.txt` then immediately `git rm --cached secret.txt`
without committing. You then run `git gc --prune=now`.
Is the blob for secret.txt recoverable after gc?

- A) Yes — git rm --cached keeps the blob in .git/objects/ indefinitely
- B) No — git gc --prune=now removes all unreachable objects immediately
- C) Yes — the blob is still referenced by the staging area
- D) No — git rm --cached deletes the blob from .git/objects/

<details>
<summary>Answer</summary>

**B** — `git add` creates the blob and stages it. `git rm --cached` removes
the staging area entry but leaves the blob in .git/objects/ as an unreachable
object. `git gc --prune=now` removes ALL unreachable objects immediately,
regardless of age. The blob is gone after this command.

</details>

---

**Q6.** You want to reproduce the hash of a blob containing `Hello, git\n`
using only `printf` and `shasum`. What must you hash?

- A) The string `blob 11\0Hello, git\n` — the header (type, space, size, null byte) followed by the content
- B) Only `Hello, git\n` — the content is all Git hashes
- C) The filename followed by the content
- D) `Hello, git` without the newline, with a size of 10

<details>
<summary>Answer</summary>

**A** — Git hashes `type SP length NUL content`. For this blob that is
`printf "blob 11\0Hello, git\n" | shasum`, which prints exactly the hash
Git stored. The size must match the content's exact byte count,
including the trailing newline.

</details>

---

**Q7.** Opening a Git object file in Python with `open(path, 'r')` and
passing it to `zlib.decompress()` fails. Why?

- A) Git object files are encrypted
- B) `zlib.decompress()` cannot read data from files
- C) Text mode tries to decode the compressed bytes as UTF-8 and fails before zlib ever runs — the file must be opened with `'rb'`
- D) The object has not been garbage collected yet

<details>
<summary>Answer</summary>

**C** — Object files are zlib-compressed binary, which is not valid
UTF-8 text. Opening in text mode fails with a `UnicodeDecodeError` at the
read step, so `zlib.decompress()` is never called. Binary mode (`'rb'`) is
required.

</details>

---

**Q8.** You run `git reset --hard HEAD~1` and then `git gc --prune=now`.
Is the commit you discarded gone?

- A) Yes — `--prune=now` deletes every object no branch reaches
- B) Yes, but only after `gc.pruneExpire` has passed
- C) No — `git reset --hard` moves it into `.git/lost-found/`
- D) No — the reflog entry still references it, so `git gc` keeps it

<details>
<summary>Answer</summary>

**D** — A commit that a reflog entry still points to is referenced, so
`git gc` does not prune it, even with `--prune=now`. The two settings are
separate: `gc.pruneExpire` covers objects that nothing references, and
`gc.reflogExpireUnreachable` (30 days) controls how long reflog entries
keep such commits. A blob that nothing references is deleted by the same
command.

</details>

---

**Q9.** In `git verify-pack -v` output, one object's line has seven
columns instead of five. What does that tell you?

- A) The object is corrupted
- B) The object is an annotated tag
- C) The object is unreachable and lives in the cruft pack
- D) The object is stored as a delta — the extra columns are its chain depth and its base object's hash

<details>
<summary>Answer</summary>

**D** — A full object has five columns: hash, type, size, size in pack,
offset. A deltified object adds the delta depth and the base object's
hash. Its size column is the size of the delta itself, not of the object
it rebuilds: in this demo a 12-byte delta rebuilt a 2,592-byte blob.

</details>

---

**Q10.** In a repository with no commits yet, you run `git add .` and then `git status`. Where do the new files appear, and with what label?

- A) Under `Untracked files`, with no label
- B) Under `Changes to be committed`, labeled `new file:`
- C) Under `Changes not staged for commit`, labeled `modified:`
- D) Under `Changes to be committed`, labeled `modified:`

<details>
<summary>Answer</summary>

**B** — `Changes to be committed` compares the index with `HEAD`. With no
commit yet `HEAD` is empty, so every staged file counts as a `new file`.
`Untracked files` would list them only before `git add .`.

</details>

---

**Q11.** You store two blobs with `git hash-object -w` that nothing references: one just now, one whose object file is 21 days old. You run a plain `git gc`. What happens?

- A) Both are kept, because a plain `git gc` never deletes anything
- B) Both are deleted, because nothing references them
- C) The fresh blob is kept and the 21-day-old blob is deleted, because `gc.pruneExpire` defaults to 2 weeks
- D) The fresh blob is deleted and the 21-day-old blob is kept

<details>
<summary>Answer</summary>

**C** — `gc.pruneExpire` (default 2 weeks) is the minimum age before an
unreferenced object is pruned. The fresh blob is younger and stays; the
21-day-old blob is older and goes. `git gc --prune=now` would delete both.

</details>

---

**Q12.** You run `git stash drop` and it prints a hash you did not save. No `git gc` has run since. Which statement is correct?

- A) `git fsck --lost-found` lists the stash commit as `dangling commit <hash>`, and `git stash apply <hash>` restores it until `gc` prunes it
- B) `git reflog` still lists it, exactly as for a commit discarded by `git reset --hard`
- C) `git stash list` keeps showing it until the next `git gc`
- D) Dropping deletes the commit object at once, so nothing can bring it back

<details>
<summary>Answer</summary>

**A** — A stash is an ordinary commit. Dropping it removes the stash
list entry and its reflog entry, but not the object, so it is unreferenced
and `git fsck` prints it as `dangling commit`. `git stash apply <hash>`
accepts that hash until `gc` prunes the object (two weeks by default, at
once with `--prune=now`).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 04 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo and redo the walkthrough before proceeding |
