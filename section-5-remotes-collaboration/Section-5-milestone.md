# Section 5 Milestone — Remotes & Collaboration Fluency Gate
## Remotes & Collaboration (Demos 17–20)

> **This is not a demo. It is a gate.**
>
> Git 2.56.1 is the series version: run `git --version` before you start.
>
> Complete this after finishing Demo 20 and before starting Section 6.
> Close your notes. Work from memory. The goal is not to check whether
> you remember facts. It is to confirm you can use this knowledge under
> pressure, without looking anything up.
>
> Section 6 builds on a repository you can move between safely: tags that
> travel to a remote, history rewrites that other clones must survive, and
> hooks that run on a push. If remote-tracking branches, the two push
> rejections, what a force push removes, or how a pull is resolved are
> shaky here, each of those topics will have to re-teach the foundation
> underneath it. Do not move forward until you pass this gate.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

---

**Block A — Remotes, Fetch, Pull & Push (Demo 17)**

1. `git clone` sets up three things in the new repository. Name them.

2. `origin/main` is "your record of the server's `main`". When does it
   move, and when does it not?

3. What is the difference between `git fetch` and `git pull`? Does a plain
   `git fetch` change your own branches?

4. A push is rejected with `(fetch first)`, and after a fetch the same push
   is rejected with `(non-fast-forward)`. What separates the two messages?

5. Does `(non-fast-forward)` mean someone rewrote history? Give two
   different ways to get it.

6. Why is a shared remote a bare repository?

---

**Block B — Pushing & Remote Branch Management (Demo 18)**

7. A plain `git push --force` overwrites a teammate's commit on the
   server. What does the output tell you?

8. What does `--force-with-lease` compare, and what is the message when it
   refuses?

9. How can `--force-with-lease` still remove a teammate's commit?

10. What does `--force-if-includes` add?

11. After a force push removed a teammate's commit from the server, how
    can it be recovered? Does the server's repository help?

12. How does `git ls-remote --heads origin` differ from `git branch -r`?

13. A teammate deleted a branch on the server. What does your clone still
    show after a plain `git fetch`, and what removes it?

---

**Block C — Pull Requests (Demo 19)**

14. Is a pull request a Git object? What is the one place it appears in
    Git?

15. Write the command that fetches pull request 7 into a local branch
    `pr-7`. Why does a default clone not already have it?

16. A server has `receive.denyNonFastForwards true`. A developer runs
    `git push --force-with-lease`. What happens, and why does the lease
    not matter?

17. In a `CODEOWNERS` file, which matching line wins? Where do you put
    several owners for one pattern? (Demo 19 marks these as
    documentation-based.)

---

**Block D — Resolving Conflicts During Pull (Demo 20)**

18. A plain `git pull` on diverged branches ends with a `fatal:` line.
    What does it say, and what has already happened by then?

19. Name three ways to tell `git pull` what to do.

20. In a conflict from `git pull --rebase`, which marker is your own
    commit? How does that compare with `git pull --no-rebase`?

21. Why is the bottom marker of a `git pull --no-rebase` conflict a hash?

22. What does `git rerere` write into the file when a conflict recurs, and
    what is still left for you to do? What must be true before the first
    conflict?

**Check your answers.** Reveal the answer key only after writing all 22.

<details>
<summary>Answer key — reveal after attempting all 22</summary>

**1.** A `remote "origin"` entry (the url and the fetch rule), remote-tracking
refs under `refs/remotes/origin/`, and a tracking relationship from the
local `main` to `origin/main`.

**2.** It moves when your repository fetches, pulls or pushes. A teammate's
push does not move it.

**3.** `fetch` downloads and moves remote-tracking refs; `pull` is a fetch
followed by an integration (a fast-forward, a merge or a rebase). A plain
`git fetch` does not change your own branches.

**4.** `(fetch first)`: the server's tip commit is not in your repository.
`(non-fast-forward)`: it is there, but your branch does not contain it.

**5.** No. Plain divergence after a fetch gives it, and so does amending or
rebasing a commit that was already pushed.

**6.** It has no working directory, so a push cannot clash with a checked-out
branch (a non-bare repository refuses a push to its checked-out branch).

**7.** Only `+ <old>...<new> main -> main (forced update)`: no error and no
warning. The commit is no longer reachable from the branch.

**8.** The server's branch, asked at push time, against your
`origin/<branch>`. If they differ: `! [rejected] ... (stale info)`.

**9.** After a fetch, `origin/<branch>` matches the server, so the lease
passes and the push removes commits you fetched but never read.

**10.** It also refuses when your branch never contained the commit
`origin/<branch>` points at: `(remote ref updated since checkout)`.

**11.** From a clone that still has the commit: `git fetch`,
`git pull --no-rebase --no-edit`, `git push`. A bare server has no reflog.

**12.** `ls-remote` asks the server now; `git branch -r` shows your last
fetched record.

**13.** It still lists `origin/<branch>`. `git fetch --prune` or
`git remote prune origin` removes it.

**14.** No. It is a GitHub record pointing at a branch. In Git it appears as a
ref under `refs/pull/`.

**15.** `git fetch origin pull/7/head:pr-7`. A default clone's fetch rule copies
`refs/heads/*` only.

**16.** The push is refused as `(non-fast-forward)` with `remote: error:
denying non-fast-forward`. The rule is on the server and applies to every
push; the lease is a check in your own clone.

**17.** The last matching pattern takes the most precedence. Several owners for
one pattern go on one line (GitHub's "About code owners").

**18.** `fatal: Need to specify how to reconcile divergent branches.` The fetch
has already happened (`origin/main` moved); your branch has not.

**19.** `--no-rebase`, `--rebase` or `--ff-only` for one pull, or
`git config pull.rebase false|true` for the repository.

**20.** The bottom marker, with a hash and a subject; `HEAD` is the pulled work.
In a `--no-rebase` conflict `HEAD` is your own work.

**21.** `pull` merges the commit it fetched by its id. `git merge origin/main`
by hand labels it `origin/main`.

**22.** The recorded resolution's content (`Resolved '<file>' using previous
resolution.`). You still `git add` and finish with `git commit` or
`git rebase --continue`. `rerere.enabled` must be true before the first
conflict, in that repository.

</details>

---

## Part 2 — Hands-On Practical

**Do this from memory. No notes. No demo READMEs open.**

You have 40 minutes.

---

### Task

Work in a temporary folder inside this document's folder, so nothing is
left behind. Open a terminal there and run:

```bash
mkdir practical-tmp && cd practical-tmp
```

Your global name and email (Demo 01) are used for the commits. Create a
bare repository `server.git` and two clones `dev-a` and `dev-b` of it
(Cloning an empty repository prints a warning; that is expected). By the end you must
have done all six items below:

1. A push refused with `(fetch first)`, then resolved with a merge and a
   plain push, so the server's `main` has a two-parent commit on top
2. A conflict raised by `git pull --rebase`, resolved by hand and
   finished with `git rebase --continue`, then pushed
3. An amended commit that was already pushed, while a teammate pushed on
   top: a push refused with `(stale info)`, then, after a fetch, a push
   with `--force-with-lease --force-if-includes` refused with
   `(remote ref updated since checkout)`. Do not force it through
4. A branch pushed, deleted on the server from the other clone, and its
   stale `origin/<branch>` record removed in the first clone with a prune
5. A ref `refs/pull/1/head` made by hand on the server
   (`git update-ref`, run inside `server.git`) and fetched into a local
   branch `pr-1` of `dev-a` by number
6. In a separate repository with `rerere.enabled true`: a merge conflict
   resolved once, the merge undone, and the identical merge repeated so
   that rerere reuses the resolution

### Commands you are expected to use (in some order)

```
git init --bare / git clone
git add / git commit / git commit --amend
git fetch / git pull --no-rebase / git pull --rebase
git push / git push --force-with-lease --force-if-includes
git rebase --continue
git push origin --delete
git fetch --prune
git update-ref
git fetch origin pull/1/head:pr-1
git config rerere.enabled true / git merge / git reset --hard
```

### Verification checklist

```bash
# 1. The fetch-first rejection, then a merge
git push
# Expect (before you merge): ! [rejected] main -> main (fetch first)
git -C ../server.git log --oneline --graph | head -n 3
# Expect: a merge commit on top, with your commit and the teammate's under it

# 2. The rebase conflict and its finish
git status -sb
# Expect (mid-rebase): ## HEAD (no branch) and UU for the file
# Expect (after --continue and the push): ## main...origin/main

# 3. The two refusals
git push --force-with-lease
# Expect: ! [rejected] main -> main (stale info)
git push --force-with-lease --force-if-includes
# Expect (after a fetch): ! [rejected] main -> main (remote ref updated since checkout)

# 4. The stale record and its removal
git branch -r
# Expect: origin/<branch> is listed after the other clone deleted it
git fetch --prune
# Expect: - [deleted] (none) -> origin/<branch>

# 5. The pull request ref
git rev-parse pr-1 origin/main
# Expect: two identical hashes (the ref pointed at main's tip)

# 6. rerere reused the resolution
git merge <branch>
# Expect: Resolved '<file>' using previous resolution.
ls .git/rr-cache/*/ | grep -E '^(pre|post)image$'
# Expect: preimage and postimage
```

> **Not included in this practical, deliberately:** `CODEOWNERS`, branch
> protection and the `gh` tool (Demo 19) need a GitHub repository, which a
> closed-book practical should not depend on. They are tested in Cold
> Recall (Block C Q17) instead.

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
If it was item 1, re-read Demo 17's Try it 5 and 6 (the two rejections). If
item 2, re-read Demo 20's Try it 3. If item 3, re-read Demo 18's Try it 2.
If item 4, re-read Demo 18's Try it 4. If item 5, re-read Demo 19's Try it
1. If item 6, re-read Demo 20's Try it 4. Do not look it up mid-practical:
mark it, finish what you can, then look it up after the timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> All questions cover Demos 17–20.

---

**Q1.** What does `origin/main` record?

- A) The server's `main`, live
- B) Where the server's `main` was the last time your repository fetched, pulled or pushed
- C) Your own `main`
- D) The remote's default branch name

<details>
<summary>Answer</summary>

**B** — Demo 17: a teammate's push does not move it.

</details>

---

**Q2.** A push is rejected with `(fetch first)`. What does that mean?

- A) Your branch has no commits
- B) The server is read-only
- C) You need to create the remote first
- D) The server's tip commit is not in your repository yet

<details>
<summary>Answer</summary>

**D** — Demo 17. After a fetch, a push that is still refused says
`(non-fast-forward)`: the tip is there but your branch does not contain it.

</details>

---

**Q3.** What does a plain `git push --force` print when it overwrites a
teammate's commit on the server?

- A) Only the forced-update line: no error and no warning
- B) A warning listing the lost commit
- C) A prompt for confirmation
- D) `(stale info)`

<details>
<summary>Answer</summary>

**A** — Demo 18, Try it 1.

</details>

---

**Q4.** What does `--force-with-lease` compare?

- A) Your two newest commits
- B) The commit messages
- C) The server's branch against your `origin/<branch>`
- D) The file sizes

<details>
<summary>Answer</summary>

**C** — Demo 18. A mismatch gives `(stale info)`.

</details>

---

**Q5.** You fetch, then run `git push --force-with-lease` without reading
what arrived. The server has a commit your branch lacks. What happens?

- A) It is refused with `(stale info)`
- B) It is accepted, and the commit is removed from the server's branch
- C) It merges the commit for you
- D) It asks for confirmation

<details>
<summary>Answer</summary>

**B** — Demo 18, Try it 2: the fetch moved `origin/<branch>`, so the lease
matched. `--force-if-includes` refuses that state.

</details>

---

**Q6.** What does `git push origin --delete feature/y` do?

- A) Deletes only your local branch
- B) Deletes the branch on the server, and your `origin/feature/y` record stays
- C) Deletes the branch on the server and removes your own `origin/feature/y` record
- D) Archives the branch

<details>
<summary>Answer</summary>

**C** — Demo 18, Try it 3. Other clones keep their record until pruned.

</details>

---

**Q7.** Which command fetches pull request 7 into a local branch `pr-7`?

- A) `git fetch origin pull/7/head:pr-7`
- B) `git clone pull/7`
- C) `git pull origin pr-7`
- D) `git checkout pull/7`

<details>
<summary>Answer</summary>

**A** — Demo 19, Try it 1.

</details>

---

**Q8.** A server has `receive.denyNonFastForwards true`. What happens to
`git push --force`?

- A) It succeeds
- B) It needs `--force-with-lease` as well
- C) It succeeds only on `main`
- D) It is refused as `(non-fast-forward)`

<details>
<summary>Answer</summary>

**D** — Demo 19, Try it 2: `--force-with-lease` is refused too.

</details>

---

**Q9.** A plain `git pull` on diverged branches with no strategy chosen:

- A) Merges
- B) Fetches, then stops with `fatal: Need to specify how to reconcile divergent branches.`
- C) Rebases
- D) Fast-forwards

<details>
<summary>Answer</summary>

**B** — Demo 20, Try it 1.

</details>

---

**Q10.** In a conflict from `git pull --rebase`, which marker is your own
commit?

- A) The one labelled `HEAD`
- B) The top one
- C) The bottom one, with a hash and a subject
- D) Neither

<details>
<summary>Answer</summary>

**C** — Demo 20, Try it 3.

</details>

---

**Q11.** How do you finish after resolving a `git pull --rebase` conflict?

- A) `git commit`
- B) `git merge --continue`
- C) `git pull` again
- D) `git add` the file, then `git rebase --continue`

<details>
<summary>Answer</summary>

**D** — Demo 20, Try it 3.

</details>

---

**Q12.** An identical conflict recurs after `rerere` recorded a
resolution. What happens?

- A) The recorded content is written into the file, and you still `git add` and finish
- B) The merge finishes by itself
- C) Nothing
- D) Git discards your branch

<details>
<summary>Answer</summary>

**A** — Demo 20, Try it 4.

</details>

---

**Q13.** You turn on `rerere.enabled` after resolving a conflict, then
repeat it. What does Git print?

- A) `Resolved '<file>' using previous resolution.`
- B) An error
- C) `Recorded preimage for '<file>'`, because nothing was recorded earlier
- D) Nothing

<details>
<summary>Answer</summary>

**C** — Demo 20, Break-Fix Command 3.

</details>

---

**Q14.** Which list shows what a plain `git pull` can be told to do?

- A) `--squash`, `--abort`, `--theirs`
- B) `--no-rebase`, `--rebase`, `--ff-only`
- C) `--force`, `--delete`, `--prune`
- D) `--continue`, `--skip`, `--abort`

<details>
<summary>Answer</summary>

**B** — Demo 20, Part 2 command introduction.

</details>

---

Score guide — this is a milestone, not a demo:

| Score | Action |
|---|---|
| 13–14/14 | Proceed to Section 6 |
| 12/14 | Review the specific missed topic, re-attempt only that question, then proceed |
| Below 12/14 | Treat as a failed component — see Part 4 |

---

## Part 4 — Pass Criteria

### To proceed to Section 6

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
| Hands-on practical, full flow | Re-read Demo 17's Try it 5 and 6, Demo 18's Try it 2 and Demo 20's Try it 3 in full, then redo the practical the next day, not the same day. |
| Quiz below threshold | Review the Anki cards for the commands you missed. Re-attempt the quiz after 24 hours. |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt.

---

## Part 5 — What's in Section 6

Section 6 moves from collaborating on one history to managing and
protecting it: tags and versions, ignore and attributes files, rewriting
history, maintenance, and hooks.

> This table describes Section 6 as planned. Its demos have not been
> reviewed yet, so what each row says about them is unchecked.

| Area | Why it builds on Section 5 |
|---|---|
| Tags and versions | A tag is a name for a commit, and a normal push does not send tags: they need their own push (Demos 17 and 18; Demo 21a, Try it 5) |
| Rewriting history | The cost of rewriting commits other clones already have is Demo 18's force push and Demo 20's pull conflicts, at a larger scale |
| Maintenance | Unreachable objects, such as the commit a force push removed (Demo 18), are what maintenance cleans up |
| Hooks | A hook runs around commits and pushes, the operations Section 5 spent four demos on |

None of the remotes, push or pull model from Section 5 is re-taught in
Section 6: it is assumed and reused directly.

---

*Section 5 milestone — Git Mastery Labs*
*Covers: Demos 17–20 — Remotes & Collaboration*