# Section 7 Milestone — Scenarios & Team Patterns Fluency Gate
## Scenarios & Team Patterns (Demos 26–31)

> **This is not a demo. It is a gate.**
>
> Git 2.56.1 is the series version: run `git --version` before you start.
>
> Complete this after finishing Demo 31. Close your notes. Work from
> memory. The goal is not to check whether you remember facts. It is to
> confirm you can use this knowledge under pressure, without looking
> anything up.
>
> Section 7 is the last section in the series, so there is no next
> section to depend on this gate. What it checks is that you can use the
> section's tools together: choose a branching strategy and know what each
> one leaves behind, recover work that looks lost, find the change that
> broke something, automate a check, keep a worktree or a branch tidy, and
> publish a build. If the recovery or bisect steps are shaky, a real
> incident will teach them to you the hard way. Do not call the series done
> until you pass this gate.

---

## Part 1 — Cold Recall

**Write your answers on paper or in a scratch file before reading
anything. No peeking. No tab-switching. Write first, check after.**

---

**Block A — Branching Strategies (Demo 26)**

1. A feature branch is merged with `--no-ff` and then deleted with
   `git branch -d`. Can you still reach its last commit, and how?

2. In Git Flow, you finish a release on `main` and forget to merge it back
   into `develop`. Does `git branch -d release/…` complain? What shows the
   problem?

3. What do you see when `git merge --ff-only` is run on two branches that
   have diverged, and what lets it succeed?

4. You create a brand-new file and run `git commit -a -m "add it"`. What
   happens, and what must come first?

---

**Block B — Recovering Lost Work (Demo 27)**

5. Name three operations that write `ORIG_HEAD`. What does a later
   `git reset --hard HEAD` do to it?

6. A branch was deleted with `git branch -D` and `git log --all` shows
   nothing. Where is its last commit, and how do you get the branch back?

7. A commit was dropped with `reset --hard` and the reflog still holds it.
   Does `git fsck --lost-found` list it? Which command does, and when?

---

**Block C — Debugging (Demo 28)**

8. What does `git blame -w` change? How do the three levels of `-C`
   differ in where they look?

9. On one history, `git log -S` named one commit and `-G` named three.
   What does each one match?

10. Name two ways `git bisect run` can silently name the wrong commit.

---

**Block D — GitHub Actions and CI (Demo 29)**

11. Can one event define both `paths` and `paths-ignore`? What does
    GitHub's page offer for including and excluding together?

12. Why is a workflow job not yet a gate on a merge? What happens to the
    checks of a required workflow that was skipped by a filter?

13. What does a depth-1 checkout leave out, and what is the Actions-side
    fix? Which commit types raise the version, and which raise nothing, under
    the default release rules?

---

**Block E — Worktrees and Sparse Checkout (Demo 30a)**

14. Does `git worktree add` copy the repository? What is in the new folder's
    `.git`?

15. A branch is checked out in one worktree. What does `git worktree add`
    for the same branch do? What happens to the branch when a clean worktree
    is removed, and what when it holds untracked files?

16. `git sparse-checkout set frontend` runs with no `init` first. What mode
    results, what stays tracked, and how does `add` differ from `set`?

---

**Block F — Autosquash, `rerere` and Squashing (Demo 30b)**

17. What two changes does `--autosquash` make to a `fixup!` commit in the
    todo list? What happens to the messages with `fixup` and with `squash`?

18. Does `rebase.autosquash true` affect a plain `git rebase`? What did
    Git 2.44 add? What does the setting do with the value `always`?

19. After `rerere` reapplies a resolution, what do `rerere status` and
    `git status` show? What if `rerere` was switched on after the first
    resolution?

20. How does GitHub's "Squash and merge" merge a pull request, per its
    reference page?

---

**Block G — GitHub Pages (Demo 31)**

21. What are the two Pages publishing sources? In the one reported case,
    what was the mismatch behind an action that succeeded while the site was
    not deployed?

22. Which two permissions does the Actions deploy job need? What goes in
    the published folder, and is `gh-pages` a special name?

23. How is a `CNAME` file treated under each source, and which DNS record
    points a subdomain, and an apex domain, at Pages?

---

<details>
<summary>Reveal answers — attempt every one from memory first</summary>

**Block A**

**1.** Yes. The merge commit keeps it: `main^2` names the branch's last
commit after the branch is gone. (Demo 26, Try it 1)

**2.** No. `git branch -d` succeeded, because with no upstream set it only
checks the branch you are on. `git log develop..main` lists the commits
`develop` lacks. (Demo 26, Try it 2)

**3.** `fatal: Not possible to fast-forward, aborting.` and exit status 128,
with nothing changed. Rebasing the branch onto `main` lets the
fast-forward succeed. (Demo 26, Try it 3)

**4.** Nothing is committed: `nothing added to commit but untracked files
present`, exit status 1. `-a` stages only files Git already tracks; a new
file needs `git add` first. (Demo 26, Try it 4)

**Block B**

**5.** `reset`, `merge` and a rebase that replays a commit (a merge that was
already up to date writes it; a rebase with nothing to replay does not). A
later `git reset --hard HEAD` overwrites it, so it no longer holds the
discarded commit. (Demo 27, Try it 1 and Try it 2)

**6.** In `HEAD`'s reflog. The hash comes from `git reflog` or from
`branch -D`'s own output; `git branch <name> <hash>` recreates the branch.
(Demo 27, Steps 5–8)

**7.** Not while the reflog holds it: `--lost-found` does not count reflogs.
Plain `git fsck` lists it only after `git reflog expire`. After a plain `gc`
it is still found; after `gc --prune=now` it is gone. (Demo 27, Try it 2)

**Block C**

**8.** `-w` skips whitespace-only changes. One `-C` looks at files changed in
the same commit, two also look at the commit that created the file, three at
any commit. A successful `-C` reports where the line was first written.
(Demo 28, Try it 1 and Try it 2)

**9.** `-S` counts a string: it matches commits where the number of
occurrences changes. `-G` matches commits whose changed lines match a
pattern. (Demo 28, Step 6)

**10.** The script is missing at older checkouts (tracked only late), which
reads as bad; or the good boundary was never tested and is already bad.
(Demo 28, Break-Fix 1 and 2)

**Block D**

**11.** No: they cannot be used together on one event. GitHub's page offers
`paths` with `!` patterns. (Demo 29, Part 1)

**12.** It runs where GitHub runs it, which `--no-verify` cannot skip, but
only a required status check stops a merge. A required workflow skipped by a
path or branch filter leaves its checks "Pending", which can block pull
requests. (Demo 29, Part 2)

**13.** One commit and none of the older tags; `git describe` finds nothing,
`--unshallow` fixes it locally and `fetch-depth: 0` is the Actions
counterpart. `feat` raises minor, `fix` and `perf` patch, a breaking change
major; `chore`, `style` and `test` raise nothing. (Demo 29, Try it 1 and
Try it 2)

**Block E**

**14.** No. The new folder's `.git` is a small file pointing back at the
main repository, and the object database is shared. (Demo 30a, Try it 1)

**15.** It refuses: `fatal: 'hotfix' is already used by worktree at '<path>'`,
exit status 128, and `switch` refuses the same way. A clean `remove` leaves
the branch. With modified or untracked files `remove` stops with `contains
modified or untracked files, use --force to delete it`. (Demo 30a, Try it 1
and Try it 2)

**16.** Cone mode switches on by itself. Every file stays tracked and in
the index; only the working directory changes. `set` replaces the list of
directories, `add` extends it. (Demo 30a, Try it 3)

**Block F**

**17.** It moves the commit under the one whose subject it names, and
changes `pick` to `fixup` or `squash`. `fixup` keeps only the target's
message; `squash` keeps both, combined in an editor. (Demo 30b, Try it 1
and Try it 2)

**18.** No: the setting reaches `rebase -i`. From Git 2.44 an explicit
`--autosquash` works without `-i`; on 2.43.0 it does not. `always` stops the
rebase with `fatal: bad boolean config value 'always' for
'rebase.autosquash'`; the setting takes only true or false. (Demo 30b,
Try it 3 and Step 5)

**19.** `rerere status` prints nothing; `git status` still shows `UU` until
`git add`. If `rerere` was switched on after the first resolution, the same
conflict stops the rebase again with `Recorded preimage` and no `Resolved`
line, because nothing was recorded the first time. (Demo 30b, Try it 4 and
Break-Fix 3)

**20.** By the fast-forward option: no merge commit is added. (Demo 30b,
Part 3; documentation-based)

**Block G**

**21.** Deploy from a branch, and a GitHub Actions workflow. In the reported
case the source was "GitHub Actions" while the action committed to a branch;
the branch updated and Pages showed "not deployed". (Demo 31, Part 1;
documentation-based)

**22.** `pages: write` and `id-token: write`. The site itself, with its
`index.html` at the root of the published folder or branch. No: any branch
is allowed; `gh-pages` is the name deploy tools commonly use. (Demo 31,
Part 2, Try it 1 and Break-Fix 1)

**23.** Branch source: saving the domain commits a `CNAME` file to the
branch root. Workflow: none is created and any existing one is ignored and
not required. Subdomain: a `CNAME` record to `<user>.github.io`. Apex: `A`
and `AAAA` records, or `ALIAS`/`ANAME`. (Demo 31, Part 4; documentation-based)

</details>

---

## Part 2 — Hands-On Practical

**Do this from memory. No notes. No demo READMEs open.**

You have 60 minutes.

---

### Task

Work in a temporary folder inside this document's folder, so nothing is
left behind. Open a terminal there and run:

```bash
mkdir practical-tmp && cd practical-tmp
export GIT_EDITOR=true
```

Your global name and email (Demo 01) are used for the commits. Create a
repository `app` and, by the end, do all seven items below. Items 1 to 6
use `app`; item 7 uses a second repository `rr`.

1. A feature branch merged into `main` with `--no-ff` and deleted, its last
   commit still reachable, and a `commit -a` that does not pick up a new file
2. A commit undone with `reset --hard` and restored with `ORIG_HEAD`, and a
   branch deleted with `-D` and brought back from the reflog
3. A bisect run with a test script kept outside the repository, naming the
   commit that broke a file
4. A second worktree on a new branch, a refused second worktree for that
   branch, and the first worktree removed with the branch still there
5. A sparse checkout of one directory with the other still tracked
6. A `fixup!` commit folded into its target with `--autosquash`
7. A rebase conflict resolved once with `rerere` on, then the same
   conflict reapplied on a second branch

### Commands you are expected to use (in some order)

```
git init -b main / git switch -c / git merge --no-ff / git branch -d
git rev-parse / git commit -a / git add -A
git reset --hard / git reset --hard ORIG_HEAD / git branch -D / git reflog
git bisect start / git bisect run / git bisect reset
git worktree add -b / git worktree remove / git branch --list
git sparse-checkout set / git sparse-checkout disable / git ls-files
git commit --fixup / git rebase -i --autosquash
git config rerere.enabled true / git rerere status
```

### Verification checklist

```bash
# 1. The deleted branch, and the missed file
git log -1 --format=%s main^2
# Expect: add login          (your feature commit's subject)
git commit -q -a -m "add notes" >/dev/null; echo $?
# Expect: 1                  (with only a new, untracked notes.txt)

# 2. Undo, and a branch back from the reflog
git reset -q --hard HEAD~1; git reset -q --hard ORIG_HEAD
git log -1 --format=%s
# Expect: v2                 (the commit you undid)
git log --all --format=%s | grep -c "scratch work"
# Expect: 0                  (right after branch -D)
git branch -q scratch HEAD@{1}; git log -1 --format=%s scratch
# Expect: scratch work

# 3. Bisect, with the script outside the repository
git bisect run ../check.sh >/dev/null
git log -1 --format=%s refs/bisect/bad
# Expect: break calc         (run this BEFORE `git bisect reset`)

# 4. The worktrees
git worktree add ../again hotfix 2>&1 | grep fatal | sed 's/ at .*//'
# Expect: fatal: 'hotfix' is already used by worktree
git worktree remove ../hotfix-wt; git branch --list hotfix | sed 's/^ *//'
# Expect: hotfix

# 5. Sparse checkout
ls -d backend 2>/dev/null || echo "backend absent"
# Expect: backend absent
git ls-files backend
# Expect: backend/b.js
git config core.sparseCheckoutCone
# Expect: true

# 6. Autosquash
git log --format=%s -3
# Expect: unrelated, then feat: add target, then the commit before it
#         (no fixup! line), and target.js holds the fixed text

# 7. rerere (in rr, on the second branch)
git rebase main topic2 2>&1 | grep -E '^(CONFLICT|Resolved)'
# Expect: CONFLICT (content): Merge conflict in app.js
#         Resolved 'app.js' using previous resolution.
echo "[$(git rerere status)]"; git status --short
# Expect: []  then  UU app.js
```

> **Two notes for a clean run.** In item 3, the script must exit 0 when
> `calc.txt` reads `good` and non-zero otherwise, and it must live in
> `practical-tmp/`, not in the repository (`../check.sh` from `app`). In
> item 2, run the reflog check right after `git branch -D`: it is the
> `HEAD@{1}` entry that still names the scratch commit. In item 7, switch
> `rerere` on before the first rebase and give `topic2` the same commit as
> `topic1` before `main` moves.

> **Not included in this practical, deliberately:** GitHub Actions and
> `semantic-release` (Demo 29) and GitHub Pages (Demo 31) need a GitHub
> repository, and GitHub's squash merge (Demo 30b) happens on GitHub. A
> closed-book practical should not depend on them. They are tested in Cold
> Recall (Blocks D, F and G) and in the quiz.

### Clean up

When you have finished and passed (or stopped), remove the temporary
folder and unset the editor. Every Git command above is local to it, so no
Git setting was changed outside the repositories you created.

```bash
cd .. && rm -rf practical-tmp && unset GIT_EDITOR
```

```
# .gitignore entry for this document's folder
practical-tmp/
```

### If you get stuck

Note exactly where you got stuck and which command you could not recall.
If it was item 1, re-read Demo 26's Try it 1 and Try it 4. If item 2,
re-read Demo 27's Try it 1 and Steps 5–8. If item 3, re-read Demo 28's Try
it 3. If item 4, re-read Demo 30a's Try it 1 and Try it 2. If item 5,
re-read Demo 30a's Try it 3. If item 6, re-read Demo 30b's Try it 1. If
item 7, re-read Demo 30b's Try it 4. Do not look it up mid-practical: mark
it, finish what you can, then look it up after the timer.

---

## Part 3 — Command and Parameter Quiz

> Attempt cold. One correct answer per question.
> All questions cover Demos 26–31.

---

**Q1.** A feature branch was merged with `--no-ff` and then deleted with
`git branch -d`. What does `git rev-parse main^2` name?

- A) The feature branch's last commit
- B) The commit before the merge on `main`
- C) Nothing; the branch is gone
- D) The merge commit itself

<details>
<summary>Answer</summary>

**A** — Demo 26, Try it 1: the merge commit's second parent keeps it reachable.

</details>

---

**Q2.** `git merge --ff-only` is run on two branches that have diverged.
What happens?

- A) It creates a merge commit
- B) It stops with `fatal: Not possible to fast-forward, aborting.` and exit status 128
- C) It rebases automatically
- D) It fast-forwards the shorter branch

<details>
<summary>Answer</summary>

**B** — Demo 26, Try it 3: nothing changes; rebase, then fast-forward.

</details>

---

**Q3.** The only change is a brand-new untracked file. What does `git commit -a -m "add it"` do?

- A) Commits it
- B) Commits an empty commit
- C) Reports `nothing added to commit but untracked files present`, exit status 1
- D) Asks which files to add

<details>
<summary>Answer</summary>

**C** — Demo 26, Try it 4: `-a` stages tracked files only.

</details>

---

**Q4.** Which of these writes `ORIG_HEAD`?

- A) `git switch`
- B) `git commit`
- C) `git stash`
- D) `git reset --hard`

<details>
<summary>Answer</summary>

**D** — and a merge, and a rebase that replays a commit (Demo 27, Try it 1).

</details>

---

**Q5.** After `git gc --prune=now`, which of these can no longer be recovered
from a reflog?

- A) A commit dropped with `reset --hard`
- B) A dropped stash
- C) A branch deleted with `-D`
- D) An amended commit's old version

<details>
<summary>Answer</summary>

**B** — Demo 27, Try it 3: the other three left a reflog entry.

</details>

---

**Q6.** What does `git blame -w` do?

- A) Ignores whitespace-only changes when finding the commit
- B) Searches every file for the line
- C) Widens the output
- D) Blames only the working tree

<details>
<summary>Answer</summary>

**A** — Demo 28, Try it 1.

</details>

---

**Q7.** `git bisect run` names a commit that has nothing to do with the bug,
and the test script is tracked only from the latest commit. Why?

- A) The script is run twice per commit
- B) Bisect only tests every other commit
- C) The script is missing at older checkouts, so it fails there
- D) The script must be executable by root

<details>
<summary>Answer</summary>

**C** — Demo 28, Break-Fix 1: keep the script outside the repository.

</details>

---

**Q8.** A workflow event defines both `paths` and `paths-ignore`. What
happens?

- A) They combine
- B) `paths-ignore` wins
- C) `paths` is silently dropped
- D) It is not allowed; use `paths` with `!` patterns

<details>
<summary>Answer</summary>

**D** — Demo 29, Part 1 (documentation-based).

</details>

---

**Q9.** `git worktree add ../again hotfix` is run while `hotfix` is checked
out in another worktree. What happens?

- A) A second copy of `hotfix` is checked out
- B) `fatal: 'hotfix' is already used by worktree at '<path>'`
- C) `hotfix` is moved to the new folder
- D) Both worktrees share the working files

<details>
<summary>Answer</summary>

**B** — Demo 30a, Try it 1.

</details>

---

**Q10.** After `git sparse-checkout set frontend`, what does
`git ls-files backend` print?

- A) Nothing
- B) An error
- C) The tracked files under `backend/`
- D) Only the directory name

<details>
<summary>Answer</summary>

**C** — Demo 30a, Try it 3: sparse checkout changes the working directory, not what is tracked.

</details>

---

**Q11.** What does `--autosquash` do to a `fixup!` commit in the todo list?

- A) Moves it under its target and changes `pick` to `fixup`
- B) Drops it
- C) Moves it to the end
- D) Changes the action only; it stays in place

<details>
<summary>Answer</summary>

**A** — Demo 30b, Try it 1.

</details>

---

**Q12.** `git config rebase.autosquash always` is set and `git rebase --root`
is run. What happens?

- A) It autosquashes every rebase
- B) It is treated as `true`
- C) It is ignored
- D) The rebase stops with `fatal: bad boolean config value 'always'`

<details>
<summary>Answer</summary>

**D** — Demo 30b, Try it 3: the setting takes only true or false.

</details>

---

**Q13.** `rerere` has just reapplied a resolution during a rebase. What do
`rerere status` and `git status --short` show?

- A) The path in both
- B) Nothing, then `UU <path>`
- C) `UU <path>`, then nothing
- D) Nothing in either

<details>
<summary>Answer</summary>

**B** — Demo 30b, Try it 4: `rerere` is done; `git add` is still yours to run.

</details>

---

**Q14.** Which permissions does the Actions `deploy-pages` job need at
minimum?

- A) `contents: write` and `pages: read`
- B) `id-token: read` and `pages: read`
- C) `pages: write` and `id-token: write`
- D) `contents: write` and `pages: write`

<details>
<summary>Answer</summary>

**C** — Demo 31, Part 2 (documentation-based).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 14/14 | Series material complete |
| 12–13/14 | Review the missed topic's demo, then proceed |
| 9–11/14 | Re-read the relevant demos, retry those questions |
| Below 9/14 | Redo the Hands-On Practical and re-read the section |

---

## Part 4 — Pass Criteria

### To finish Section 7

| Component | Requirement |
|---|---|
| Cold recall | 19 of 23 questions answered correctly without looking anything up |
| Hands-on practical | All 7 verification checks pass |
| Quiz | 12 of 14 questions correct |

**All three components must meet their threshold.** A perfect quiz score
does not compensate for failing the practical. The practical is the
primary signal.

You should also be able to say, without looking anything up, which parts of
this section need something outside Git (GitHub for Actions, Pages and the
squash merge; npm for `semantic-release`) and which are Git alone (branching
strategies, `ORIG_HEAD`, `fsck`, `blame`, `bisect`, `worktree`,
`sparse-checkout`, `--autosquash`, `rerere`).

### If you do not pass

| Failure area | Action |
|---|---|
| Specific cold recall questions | Re-read the indicated demo section. Re-attempt that block only, not the full recall. |
| Hands-on practical, specific command | Review that command's introduction block in the relevant demo. Run just that step in isolation. Then redo the full practical. |
| Hands-on practical, full flow | Re-read Demo 27's Try it 1 and Try it 2, Demo 28's Try it 3, Demo 30a's Try it 1 to Try it 3 and Demo 30b's Try it 1 and Try it 4 in full, then redo the practical the next day, not the same day. |
| Quiz below threshold | Review the Anki cards for the commands you missed. Re-attempt the quiz after 24 hours. |

Do not grind. If you fail a component, re-read the specific content,
wait at least one sleep cycle, and re-attempt.

---

## Part 5 — After Section 7

Section 7 is the last section in the plan, so there is no next section to
describe. Two things are worth keeping in view.

| Area | What to remember |
|---|---|
| Documentation-based demos | Demos 29 and 31, and Part 3 of Demo 30b, quote GitHub's and the tools' own pages with the dates the copies were read. Nothing in them was run on GitHub, so each demo lists what is unchecked; read that list before relying on a detail |
| Review status | The Section 2–7 demos have been rebuilt and replayed on Git 2.56.1 and are awaiting lab review. The Section 1 demos are reviewed separately and are not covered by this gate |

---

*Section 7 milestone — Git Mastery Labs*
*Covers: Demos 26–31 — Scenarios & Team Patterns*