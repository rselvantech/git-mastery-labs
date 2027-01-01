# Section 6 Milestone — Advanced Topics Fluency Gate
## Advanced Topics (Demos 21a–25b)

> **This is not a demo. It is a gate.**
>
> Git 2.56.1 is the series version: run `git --version` before you start.
>
> Complete this after finishing Demo 25b and before starting Section 7.
> Close your notes. Work from memory. The goal is not to check whether
> you remember facts. It is to confirm you can use this knowledge under
> pressure, without looking anything up.
>
> Section 7 relies on you being able to reason about what Git keeps and
> what it throws away: which names point at a commit, why an old commit
> is still reachable after a rewrite, and what a hook or an attribute
> changes before a commit is made. If tags, the reflog's hold on an
> object, the backup ref a rewrite leaves, or the exit status of a hook
> are shaky here, each Section 7 demo will have to re-teach them. Do not
> move forward until you pass this gate.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

---

**Block A — Tags, Signing and Releases (Demos 21a, 21b, 21c)**

1. What does `git cat-file -t` print for a lightweight tag and for an
   annotated tag? What happens if you run `git tag -a` with no `-m` and
   close the editor empty?

2. A branch has just been pushed. Does the server have your tags? How do
   you send one tag, all tags, and how do you remove one from the server?

3. `git describe` is run with only a lightweight tag in the repository.
   What happens, and what changes it?

4. Name the five `%G?` letters this section used and say what each one
   means.

5. `B` is printed for a commit made with a key you trust. What does that
   tell you about the commit, not the key? And does `git verify-commit`
   exit non-zero for a good signature from an unknown signer?

6. How does Git choose the key to sign with? What happens to the
   signature when you amend or cherry-pick a signed commit?

7. What is a GitHub Release built on? What does `gh release create` do
   when the tag does not exist, and which flag makes it abort instead?

8. What do immutable releases lock, and from which moment? What stays
   editable?

---

**Block B — `.gitignore` and `.gitattributes` (Demos 22a, 22b)**

9. `vendor/` followed by `!vendor/pkg/file.txt` still ignores the file.
   Why? Write the pattern pair that does re-include the directory
   `vendor/pkg/`.

10. A file is already tracked and you add it to `.gitignore`. What
    happens, why does `git check-ignore` print nothing for it, and what
    repairs it?

11. You add `*.txt text=auto` to `.gitattributes` after CRLF text files
    were committed. Is anything converted? Which two commands show and
    fix it, and does the file on disk change?

12. What does `-merge` do to two edits that would merge cleanly? What
    does `-diff` change, and what is `binary` a macro for?

13. Two attribute features that need one more thing before they do
    anything: `diff=<name>` and `export-ignore` in `git archive`. What is
    the extra thing in each case?

---

**Block C — Rewriting History and BFG (Demos 23a, 23b)**

14. After `git filter-branch` finishes, `git log --all` still finds the
    old commit. Where does it come from? Name the three places that hold
    the old content and the step for each.

15. `git filter-repo` refuses to run in a repository with a long reflog.
    What does it want, why, what does `--force` cost, and what happens to
    `origin`?

16. A password was committed and pushed. What comes before any rewrite,
    and where can the data remain even after a successful rewrite?

17. BFG: does it match a name or a path? What does it protect by default,
    and which option turns that off? After the forced push, is the
    blob gone from the server?

---

**Block D — Garbage Collection (Demo 24)**

18. A commit was dropped with `reset --hard`. A plain `git gc` leaves it.
    Name the two things protecting it and the two commands, in order,
    that delete it. Does `ORIG_HEAD` protect it?

19. What does `git prune` handle that `gc --prune=now` also does, and what
    can it not do? What does `gc --auto` do below its threshold, what is
    the default, and how do you turn it off?

---

**Block E — Hooks and Husky (Demos 25a, 25b)**

20. What decides whether a hook stops a commit? What does Git do with a
    hook that is not executable? What does `commit-msg` receive as `$1`?

21. What does `--no-verify` skip on a commit, and what does it not? What
    is `git push -n`? Why does a `pre-push` hook that reads `@{u}` check
    nothing on a branch's first push?

22. Husky: which setting does it write and to which path? What wires a
    fresh clone? What does `HUSKY=0` do?

---

<details>
<summary>Reveal answers — attempt every one from memory first</summary>

**Block A**

**1.** `commit` for a lightweight tag (it is only a name), `tag` for an
annotated tag (an object of its own). An annotated tag with no message
aborts: `fatal: no tag message?`. (Demo 21a, Try it 1)

**2.** No. A normal push sends no tags. `git push origin <tag>` sends one,
`git push --tags` sends all, and `git push origin --delete <tag>` removes
it on the server; `git tag -d` removes only the local one. (Demo 21a,
Try it 5)

**3.** It ignores lightweight tags and stops with `No annotated tags can
describe`; `--tags` includes them. With an annotated tag it prints the tag
name, then `<tag>-<n>-g<hash>` once commits follow it. (Demo 21a, Try it 4)

**4.** `N` no signature; `E` a signature that cannot be checked, because
the public key is missing; `U` checked and good, signer's trust unknown;
`G` checked, good and trusted; `B` checked and bad. (Demo 21b, Try it 1
and 3)

**5.** That the content changed after it was signed, not that the key is
bad: an edited copy of a signed object gives `B` even in a keyring that
trusts the key. `git verify-commit` exits 0 for a good signature from an
unknown signer, so a script that must require trust tests `%G?` for `G`.
(Demo 21b, Try it 3)

**6.** `user.signingkey` first, then `user.email`; with neither matching
the commit fails and nothing is left behind. An amend or cherry-pick
discards the signature, so the result is `N` unless `commit.gpgsign` is
true. (Demo 21b, Try it 2 and 4)

**7.** An existing tag: a release is metadata around it, and the tag stays
an ordinary ref. With a missing tag, `gh release create` makes it from the
default branch without asking, per its help text; `--verify-tag` aborts,
and `--target` chooses another branch or commit. (Demo 21c, Parts 1 and 2;
documentation-based, not run)

**8.** The tag and the release files, only after the release is published
and only for releases published after the setting is on. Drafts stay
editable; title, notes, pre-release and latest stay editable after
publishing. (Demo 21c, Part 3; documentation-based)

**Block B**

**9.** Git does not look inside a directory it has excluded, so the
negation is never reached. `vendor/*` then `!vendor/pkg/` works; `vendor/*`
with `!vendor/pkg/file.txt` does not, because `vendor/pkg` is itself
matched. (Demo 22a, Try it 2)

**10.** Nothing: `.gitignore` does not apply to a tracked file, so changes
still show as `M`. `check-ignore` prints nothing and exits 1 until
`--no-index` is added. `git rm --cached <file>` untracks it, and
`git ls-files -i -c --exclude-standard` finds such files. (Demo 22a,
Try it 4)

**11.** No: a rule added later does not reprocess an unchanged tracked
file, and `git ls-files --eol` still shows `i/crlf`.
`git add --renormalize .` stages the conversion (`i/lf`). The file on
disk stays CRLF until it is checked out again. A new file is converted by
its first `git add`. (Demo 22b, Try it 1 and 2)

**12.** `-merge` turns a clean merge into a conflict with no markers (the
file keeps only the current branch's lines). `-diff` stops the text diff.
`binary` is a macro for `-diff -merge -text`. (Demo 22b, Try it 4 and 5)

**13.** `diff=<name>` does nothing until `diff.<name>.textconv` is set.
`git archive` reads the committed `.gitattributes`, so an uncommitted
`export-ignore` line needs `--worktree-attributes`.
(Demo 22b, Try it 6 and 7)

**Block C**

**14.** From `refs/original/refs/heads/<branch>`, the backup ref
`filter-branch` writes. Three holders: that backup ref (delete it with
`git update-ref -d`), the reflog (`git reflog expire --expire=now --all`),
and the object itself (`git gc --prune=now`). `git log` clean does not
mean removed: check `git cat-file -e <blob>`. (Demo 23a, Try it 1 and 2)

**15.** A disposable copy, normally a fresh clone: its README says refs
written into the repository are no easy way to recover. `--force` skips
the check and the rewrite is then irreversible. It removes `origin` and
cleans up afterwards; with `--sensitive-data-removal` it keeps `origin`,
fetches every ref first and prints follow-up steps. (Demo 23a, Try it 3
and 4)

**16.** Revoke or rotate the credential first. Forks, pull requests and
cached views can still hold the data after a rewrite (GitHub's page;
documentation, not run). (Demo 23a, Part 1)

**17.** A name (or glob), not a path: its source rejects a `/`, and a name
removes the nested file too. It protects the blobs in the latest commit
(commit the removal first, or pass `--no-blob-protection`); `filter-repo`
does the opposite. No: after the forced push the server still has the
blob until its own cleanup runs. BFG itself was not run in the demo;
Git-level stand-ins were. (Demo 23b, Parts 1 and 3)

**Block D**

**18.** The reflog, then the grace period (two weeks, documented); a plain
`gc` after the reflog is expired still keeps it, in a cruft pack.
`git reflog expire --expire=now --all`, then `git gc --prune=now`.
`ORIG_HEAD` does not protect it. (Demo 24, Try it 2)

**19.** `git prune` removes unreachable loose objects only, so a packed
one survives it; `gc --prune=now` handles both. Below `gc.auto` (6700,
documented) `gc --auto` does nothing; `gc.auto=0` disables it. (Demo 24,
Try it 3 and 4)

**Block E**

**20.** The exit status: zero goes on, non-zero aborts before the commit
is made. A non-executable hook prints a hint and the command goes ahead
without it. `$1` is the name of the message file, `.git/COMMIT_EDITMSG`:
read the file. (Demo 25a, Try it 1 and 2)

**21.** `--no-verify` skips `pre-commit` and `commit-msg` (and
`pre-merge-commit`, `pre-push`) but not `prepare-commit-msg`. On a push,
`-n` is `--dry-run`, and the hook still runs. On a first push the branch
has no upstream, so `@{u}` has nothing to compare against; read the
standard input and use `--not --remotes`. (Demo 25a, Try it 3 to 5;
Demo 25b, Try it 4)

**22.** It sets `core.hooksPath` to `.husky/_`, where generated stubs
(which ignore themselves) call your scripts in `.husky/`. `clone` copies
the files, not the setting, so the `prepare` script runs by `npm install`
wires it. `HUSKY=0` skips both the setup and the hooks. (Demo 25b, Try it
1 to 3; Husky 9.1.7 run from a source checkout)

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
mkdir practical-tmp && cd practical-tmp
```

Your global name and email (Demo 01) are used for the commits. Create a
bare repository `server.git` and a working repository `app` with
`server.git` as `origin`. By the end you must have done all six items
below:

1. An annotated tag and a lightweight tag on the first commit, their
   object types shown, then the branch pushed (the server has no tags),
   one tag pushed, and that tag deleted from the server
2. A file `vendor/pkg/f.txt` that stays ignored under `vendor/` plus a
   negation, then a pattern pair that makes it visible
3. A CRLF text file committed before any attribute rule, a rule
   `*.txt text=auto` added afterwards, and the stored copy converted to
   LF with a renormalizing add
4. A committed `secret.txt` removed from all history with
   `git filter-branch`, shown to be still present through the backup ref,
   and then truly gone (the object itself no longer in the repository)
5. A commit dropped with `reset --hard` that survives a plain `gc`, and
   is then deleted with the two-step cleanup
6. A `pre-commit` hook that blocks a commit adding a line with `TODO`,
   and a commit that gets past it with the one flag that skips it

### Commands you are expected to use (in some order)

```
git init --bare / git init -b main
git tag -a -m / git tag / git cat-file -t
git push / git push origin <tag> / git push origin --delete <tag>
git check-ignore -v
git -c core.autocrlf=false add
git ls-files --eol / git add --renormalize .
FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch --index-filter
git for-each-ref / git update-ref -d
git reset --hard / git gc / git gc --prune=now
git reflog expire --expire=now --all
git cat-file -e
git commit --no-verify
```

### Verification checklist

```bash
# 1. Types, and what the server holds
git cat-file -t v1.0.0
# Expect: tag      (and: commit for the lightweight tag)
git -C ../server.git tag -l
# Expect: nothing after the branch push; v1.0.0 after the tag push;
#         nothing again after the delete

# 2. The trap, then the repair
git check-ignore -v vendor/pkg/f.txt
# Expect (with vendor/ and the negation): .gitignore:1:vendor/   vendor/pkg/f.txt
git check-ignore vendor/pkg/f.txt; echo $?
# Expect (with vendor/* and !vendor/pkg/): no output, and 1

# 3. The stored copy
git ls-files --eol win.txt
# Expect (before the renormalize): i/crlf   w/crlf
# Expect (after it):               i/lf     w/crlf
git show HEAD:win.txt | od -c
# Expect (after the commit): a \n b \n, no \r

# 4. The backup ref, then nothing
git for-each-ref refs/original
# Expect (right after filter-branch): one line, refs/original/refs/heads/main
git cat-file -e <blob-hash> && echo present || echo gone
# Expect: present (before the cleanup), gone (after all three steps)

# 5. Survives, then does not
git cat-file -t <lost-hash>
# Expect (after a plain gc): commit
# Expect (after reflog expire and a plain gc): still commit
# Expect (after gc --prune=now): fatal: git cat-file: could not get object info

# 6. The hook
git commit -m blocked; echo $?
# Expect: TODO found (your hook's message), then 1, and the commit count unchanged
git commit --no-verify -m bypass; echo $?
# Expect: 0, and the commit count one higher
```

> **Two notes for a clean run.** In item 3, the first `git add` of the CRLF
> file must not convert it, so run that one commit with
> `git -c core.autocrlf=false` in case your own setting is `true`. In item
> 4, record the blob's hash (`git rev-parse HEAD:secret.txt`) before you
> run `filter-branch`; afterwards the name no longer finds it.

> **Not included in this practical, deliberately:** GPG signing (Demo
> 21b) needs a key and a keyring, GitHub Releases (Demo 21c) need a
> GitHub repository, `git filter-repo` and BFG (Demos 23a, 23b) are
> separate tools, and Husky (Demo 25b) needs Node.js and the package
> registry. A closed-book practical should not depend on them. They are
> tested in Cold Recall (Block A, Block C and Block E) and in the quiz.

### Clean up

When you have finished and passed (or stopped), remove the temporary
folder. Every Git command above is local to it, so no Git setting was
changed outside the repositories you created.

```bash
cd .. && rm -rf practical-tmp
```

```
# .gitignore entry for this document's folder
practical-tmp/
```

### If you get stuck

Note exactly where you got stuck and which command you could not recall.
If it was item 1, re-read Demo 21a's Try it 1 and 5. If item 2, re-read
Demo 22a's Try it 2. If item 3, re-read Demo 22b's Try it 1 and 2. If
item 4, re-read Demo 23a's Try it 1 and 2. If item 5, re-read Demo 24's
Try it 2. If item 6, re-read Demo 25a's Try it 1 and 3. Do not look it up
mid-practical: mark it, finish what you can, then look it up after the
timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> All questions cover Demos 21a–25b.

---

**Q1.** `git describe` is run in a repository whose only tag is a
lightweight one. What happens?

- A) It prints the tag name
- B) It stops with `No annotated tags can describe`
- C) It prints the commit hash
- D) It creates an annotated tag

<details>
<summary>Answer</summary>

**B** — Demo 21a, Try it 4: `--tags` includes lightweight tags.

</details>

---

**Q2.** You tag a commit and run a plain `git push`. What reaches the
server?

- A) The branch and the tag
- B) The tag only
- C) Annotated tags only
- D) The branch only

<details>
<summary>Answer</summary>

**D** — Demo 21a, Try it 5: tags need `git push origin <tag>` or `--tags`.

</details>

---

**Q3.** What does `%G?` print as `U`?

- A) The signature was checked and is good, and the signer's trust is unknown
- B) The signature is bad
- C) The commit is unsigned
- D) The public key is missing

<details>
<summary>Answer</summary>

**A** — Demo 21b, Try it 3. Unsigned is `N`, missing key is `E`, bad is `B`.

</details>

---

**Q4.** A signed commit is edited and the signature is checked again, in
a keyring that trusts the key. What is printed?

- A) `G`
- B) `U`
- C) `B`, because the content changed after signing
- D) `N`

<details>
<summary>Answer</summary>

**C** — Demo 21b, Try it 3, Task 5. The key was fine; the content was not
what was signed.

</details>

---

**Q5.** `gh release create v2.0.0` is run and `v2.0.0` does not exist.
What happens, according to its help text?

- A) It fails because the tag is missing
- B) It creates the tag from the default branch without asking; `--verify-tag` aborts instead
- C) It asks which commit to use
- D) It creates a release with no tag

<details>
<summary>Answer</summary>

**B** — Demo 21c, Part 2. Documentation-based; not run.

</details>

---

**Q6.** The rules are `vendor/` then `!vendor/pkg/file.txt`. Why is the
file still ignored?

- A) The negation must come first
- B) Negation works only on extensions
- C) The path needs a leading slash
- D) Git does not look inside a directory it has excluded

<details>
<summary>Answer</summary>

**D** — Demo 22a, Try it 2. `vendor/*` with `!vendor/pkg/` re-includes the
directory.

</details>

---

**Q7.** A tracked file is added to `.gitignore`. What happens to it?

- A) It stays tracked and its changes still show, until `git rm --cached`
- B) It is untracked at the next commit
- C) It is deleted from disk
- D) It is hidden from `git status` but still committed

<details>
<summary>Answer</summary>

**A** — Demo 22a, Try it 4. `git check-ignore` stays silent about it.

</details>

---

**Q8.** After `git reset --hard` drops a commit and `git reflog expire
--expire=now --all`, what does a plain `git gc` do to it?

- A) Deletes it
- B) Deletes it after a second `gc`
- C) Keeps it in a cruft pack until the two-week grace period passes
- D) Moves it to a branch

<details>
<summary>Answer</summary>

**C** — Demo 24, Try it 2. `gc --prune=now` deletes it; `ORIG_HEAD` does not
keep it.

</details>

---

**Q9.** `*.txt text=auto` is added after `win.txt` (CRLF) was committed.
Which command stages the conversion?

- A) `git add .gitattributes`
- B) `git add --renormalize .`
- C) `git checkout win.txt`
- D) `git gc`

<details>
<summary>Answer</summary>

**B** — Demo 22b, Try it 2. The rule does not reprocess an unchanged
tracked file by itself.

</details>

---

**Q10.** Two edits to `c.cfg` would merge cleanly, but `c.cfg -merge` is
set. What happens?

- A) A clean merge, as usual
- B) The merge aborts before it starts
- C) A conflict with markers in both directions
- D) A conflict with no markers, keeping the current branch's lines

<details>
<summary>Answer</summary>

**D** — Demo 22b, Try it 5.

</details>

---

**Q11.** What does `git commit --no-verify` skip?

- A) `pre-commit` and `commit-msg`, but not `prepare-commit-msg`
- B) Every hook
- C) Only `pre-commit`
- D) `post-commit`

<details>
<summary>Answer</summary>

**A** — Demo 25a, Try it 3; Demo 25b, Try it 4.

</details>

---

**Q12.** After `git filter-branch` removes `secret.txt`, which step is
still needed before the blob is gone?

- A) `git gc` alone
- B) `git push --force`
- C) Delete the backup ref, expire the reflog, then `git gc --prune=now`
- D) `git prune` alone

<details>
<summary>Answer</summary>

**C** — Demo 23a, Try it 2: a plain `gc` was not enough, and neither was
deleting the backup ref alone.

</details>

---

**Q13.** What does BFG protect by default?

- A) Every tag
- B) Nothing
- C) Files over 100M
- D) The blobs in your latest commit; `--no-blob-protection` turns it off

<details>
<summary>Answer</summary>

**D** — Demo 23b, Part 1. BFG itself was not run in the demo.

</details>

---

**Q14.** How does a fresh clone get Husky's hooks?

- A) `npm install` runs the `prepare` script, which sets `core.hooksPath` to `.husky/_`
- B) `git clone` copies the setting
- C) The files in `.husky/` run on their own
- D) `git config` is read from `package.json`

<details>
<summary>Answer</summary>

**A** — Demo 25b, Try it 3. `npm install --ignore-scripts` leaves the path
unset.

</details>

---

Score guide — this is a milestone, not a demo:

| Score | Action |
|---|---|
| 13–14/14 | Proceed to Section 7 |
| 12/14 | Review the specific missed topic, re-attempt only that question, then proceed |
| Below 12/14 | Treat as a failed component — see Part 4 |

---

## Part 4 — Pass Criteria

### To proceed to Section 7

| Component | Requirement |
|---|---|
| Cold recall | 18 of 22 questions answered correctly without looking anything up |
| Hands-on practical | All 6 verification checks pass |
| Quiz | 12 of 14 questions correct |

**All three components must meet their threshold.** A perfect quiz score
does not compensate for failing the practical. The practical is the
primary signal.

### If you do not pass

| Failure area | Action |
|---|---|
| Specific cold recall questions | Re-read the indicated demo section. Re-attempt that block only, not the full recall. |
| Hands-on practical, specific command | Review that command's introduction block in the relevant demo. Run just that step in isolation. Then redo the full practical. |
| Hands-on practical, full flow | Re-read Demo 22a's Try it 2, Demo 23a's Try it 1 and 2, and Demo 24's Try it 2 in full, then redo the practical the next day, not the same day. |
| Quiz below threshold | Review the Anki cards for the commands you missed. Re-attempt the quiz after 24 hours. |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt.

---

## Part 5 — What's in Section 7

Section 7 moves from managing history to finding things in it and
recovering from mistakes: the reflog as a recovery tool, and working out
who changed a line and when.

> This table describes Section 7 as planned. Its demos have not been
> reviewed yet, so what each row says about them is unchecked.

| Area | Why it builds on Section 6 |
|---|---|
| Recovery | What the reflog and the grace period keep, and for how long, is Demo 24; a dropped commit is recoverable until the two-step cleanup runs |
| Finding who changed a line | Rewritten history changes every hash after the edit (Demo 23a, Try it 5), which is what a blame or search has to cope with |
| Larger workflows | Tags, ignore rules and hooks are the shared conventions a team workflow relies on (Demos 21a, 22a, 25a) |

None of the tag, ignore, attribute, rewrite, gc or hook material from
Section 6 is re-taught in Section 7: it is assumed and reused directly.

---

*Section 6 milestone — Git Mastery Labs*
*Covers: Demos 21a–25b — Advanced Topics*