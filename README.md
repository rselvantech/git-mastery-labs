# Git Mastery Labs

A hands-on course in Git and GitHub, from what a commit is made of to how a
team ships software with it. Each lab is a short, runnable demo you type
into a real terminal; each section ends with a gate you pass before moving on.

It covers the Git object model, the staging area, branching, merging,
rebasing, cherry-pick and bisect, stash and the reflog, recovering lost work,
remotes and pull requests, tags and GPG signing, hooks, worktrees, GitHub
Actions and GitHub Pages.

**Series version:** Git 2.56.1 &nbsp;·&nbsp; **Format:** 7 sections, 40 demos,
7 milestone gates &nbsp;·&nbsp; **Platform:** macOS, Linux or WSL2

---

## Contents

1. [What this is, and what to expect](#what-this-is-and-what-to-expect)
2. [Who it is for](#who-it-is-for)
3. [Quick start](#quick-start)
4. [Before you start](#before-you-start)
5. [How the course is organised](#how-the-course-is-organised)
6. [Syllabus](#syllabus)
7. [How to work through a demo](#how-to-work-through-a-demo)
8. [Milestone gates](#milestone-gates)
9. [Repository layout](#repository-layout)
10. [Known limits](#known-limits)
11. [Ground rules for accuracy](#ground-rules-for-accuracy)
12. [Contributing and reporting errors](#contributing-and-reporting-errors)
13. [License](#license)

---

## What this is, and what to expect

Most Git tutorials show you commands. This course makes you predict, run,
and explain what Git does.

- **You run everything.** Each demo has small exercises ("Try it" units)
  that build a throwaway repository, show the exact output you should get,
  and explain what it shows.
- **You learn the model, not just the menu.** Early demos open the `.git`
  folder and show objects, the index and refs. Later demos (rebase, recovery,
  bisect, rewriting history) make sense because of that groundwork.
- **You practise failing.** Every demo has a Break-Fix scenario: commands that
  go wrong the way they do in real work, which you diagnose before you read
  the answer.
- **You are tested.** Spaced-recall questions open each demo, a quiz and
  Anki deck close it, and a milestone gate ends each section.

What it does not try to be:

- A replacement for the official Git documentation. The demos point to it.
- A tour of every Git command. Each demo teaches what it covers and says so.
- A course in other platforms. GitHub is the hosting service used throughout.

Plan on working through one demo per sitting. Each exercise states its own
time, for example "about 6 minutes", and the demo as a whole takes longer;
the repository does not give a total because it depends on how much you stop
to experiment.

---

## Who it is for

| You are | Start at |
|---|---|
| New to Git | Section 1, Demo 01 |
| Comfortable with `add`, `commit`, `push` but unsure what happens underneath | Section 1, then Section 2 |
| A daily user who wants branching, rebasing and recovery to stop being scary | Section 3 or 4, after skimming Section 1's milestone |
| Setting up team workflows, CI, signing or release tooling | Sections 6 and 7 |

If you skip ahead, take that section's milestone first. If you cannot pass its
cold-recall questions, go back to the previous section.

---

## Quick start

1. **Get the repository.** Clone it, or download it as a ZIP from the
   repository page and unpack it. The demos are Markdown files: read them on
   GitHub or in any Markdown viewer next to a terminal.
2. **Check Git.** Run `git --version`. The course is written for 2.56.1;
   Demo 01 shows how to install it.
3. **Open Demo 01**, `section-1-git-foundations-internals/01-git-github-introduction/README.md`,
   and go in order. Each demo's Prerequisites table says what it assumes.
4. **Type the commands in a scratch folder.** Each demo tells you which one
   and how to remove it.
5. **Add the flashcards (optional).** Each demo has an `-anki.csv` file. In
   Anki choose File → Import and pick the file; its first lines name the
   deck (`git-mastery-labs::Section N - …::<demo>`). Anki reads those header
   lines from version 2.1.54 on (Anki manual, text-file import, read
   2027-01-01).
6. **Take the section milestone** before moving to the next section.

---

## Before you start

| Requirement | Detail |
|---|---|
| Git | **2.56.1**. Demo 01 covers installing it. Every output shown in the demos was produced on it; check yours with `git --version`. Where an older Git behaves differently, the demo says so in a sentence beside the block. |
| Terminal | macOS or Linux, or Windows with WSL2. Commands are POSIX shell. |
| Editor | Any. Demos avoid depending on one; Demos 12a–12c cover three GUI clients. |
| GitHub account | Needed for the parts of Sections 5–7 that use GitHub itself (pull requests, releases, Actions, Pages). Those parts say what needs an account. |
| Extra tools | Some demos need one more tool and say so in Prerequisites: GnuPG (Demo 21b), Node.js (Demo 25b). |

Nothing in the demos changes your global Git settings unless it says so first.
Exercises run in a scratch folder (`src/` inside each demo, or `practical-tmp/` for a
milestone practical) that the demo tells you how to remove. Git ignores both, so
they never show up in `git status` of this repository.

---

## How the course is organised

```
Section 1  Foundations          what Git stores and why
Section 2  Daily workflow       stage, commit, inspect, undo, stash
Section 3  Branches and HEAD    how branches work; three GUI clients
Section 4  Combining work       merge, conflicts, rebase, cherry-pick, bisect
Section 5  Remotes              fetch, pull, push, pull requests, rerere
Section 6  Advanced topics      tags, signing, ignore rules, rewriting, hooks
Section 7  Scenarios            team workflows, recovery, debugging, CI, hosting
```

Each section builds on the one before it. Section 1's model of objects, the
index and refs is used everywhere; Section 2's reflog and undo tools are what
make Sections 4 and 7 safe to practise.

---

## Syllabus

Each section is a folder (named under its heading) that holds its demo folders and its milestone file. Each demo folder holds a `README.md`.

### Section 1 — Git Foundations & Internals

Folder: `section-1-git-foundations-internals/`

| Demo | Folder | Topic |
|---|---|---|
| 01 | `01-git-github-introduction` | What Git and GitHub actually are; installing and configuring Git 2.56.1 |
| 02 | `02-git-internals-object-model` | The object model: blobs, trees, commits |
| 03 | `03-sha1-object-storage` | How objects are hashed and stored |
| 04 | `04-trees-staging-area` | Trees and the staging area (the index) |
| 05 | `05-commits-three-area-model` | Commits and the three-area model |

Milestone: `section-1-git-foundations-internals/Section-1-milestone.md`

### Section 2 — Core Daily Workflow

Folder: `section-2-core-daily-workflow/`

| Demo | Folder | Topic |
|---|---|---|
| 06 | `06-file-lifecycle-workflow` | File states and the basic add/commit workflow |
| 07 | `07-inspecting-history` | `log`, revision spellings, reading history |
| 08 | `08-undoing-changes` | Undoing changes in every common situation |
| 09 | `09-stashing-cleaning-reflog` | Stash, clean, and the reflog as a safety net |

Milestone: `section-2-core-daily-workflow/Section-2-milestone.md`

### Section 3 — Branching & Navigation

Folder: `section-3-branching-navigation/`

| Demo | Folder | Topic |
|---|---|---|
| 10 | `10-branches-internals` | How branches work, reachability |
| 11 | `11-head-detached` | `HEAD` and the detached state |
| 11b | `11b-refs-names-storage` | Refs: names, storage and the ref commands |
| 12a | `12a-sourcetree` | SourceTree as a GUI layer |
| 12b | `12b-vscode` | VS Code Source Control |
| 12c | `12c-gitlens` | GitLens |

Milestone: `section-3-branching-navigation/Section-3-milestone.md`

### Section 4 — Merging, Rebasing & Conflict Resolution

Folder: `section-4-merging-rebasing-conflicts/`

| Demo | Folder | Topic |
|---|---|---|
| 13 | `13-merging-deep-dive` | Every kind of merge |
| 14 | `14-conflict-resolution` | Real conflict scenarios |
| 15 | `15-rebasing` | How rebase works, interactive rebase |
| 16 | `16-cherry-pick-bisect` | `cherry-pick` and `bisect` |

Milestone: `section-4-merging-rebasing-conflicts/Section-4-milestone.md`

### Section 5 — Remotes & Collaboration

Folder: `section-5-remotes-collaboration/`

| Demo | Folder | Topic |
|---|---|---|
| 17 | `17-remotes-fetch-pull-push` | Remotes, fetch, pull and push |
| 18 | `18-pushing-remote-branch-mgmt` | Pushing and managing remote branches |
| 19 | `19-pull-requests` | The pull request workflow |
| 20 | `20-pull-conflicts-rerere` | Conflicts during a pull, and `rerere` |

Milestone: `section-5-remotes-collaboration/Section-5-milestone.md`

### Section 6 — Advanced Topics

Folder: `section-6-advanced-topics/`

| Demo | Folder | Topic |
|---|---|---|
| 21a | `21a-tags-semver` | Tags and semantic versioning |
| 21b | `21b-gpg-signing` | Signing tags and commits with GPG |
| 21c | `21c-github-releases` | GitHub Releases |
| 22a | `22a-gitignore` | `.gitignore` |
| 22b | `22b-gitattributes` | `.gitattributes` |
| 23a | `23a-rewriting-history` | `filter-branch`, `filter-repo`, deep amend |
| 23b | `23b-bfg-repo-cleaner` | BFG Repo-Cleaner |
| 24 | `24-gc-internals` | Garbage collection and maintenance |
| 25a | `25a-git-hooks` | Git hooks |
| 25b | `25b-husky-lint-staged-commitlint` | Husky, lint-staged and commitlint |

Milestone: `section-6-advanced-topics/Section-6-milestone.md`

### Section 7 — Scenarios & Team Patterns

Folder: `section-7-scenarios-team-patterns/`

| Demo | Folder | Topic |
|---|---|---|
| 26 | `26-branching-strategies` | Git Flow, GitHub Flow and trunk-based development |
| 27 | `27-recovering-lost-work` | `ORIG_HEAD`, the reflog and `fsck` |
| 28 | `28-debugging-with-git` | `blame`, the pickaxe and `bisect run` |
| 29 | `29-github-actions-ci` | A CI pipeline with GitHub Actions |
| 30a | `30a-worktree-sparse` | `worktree` and sparse checkout |
| 30b | `30b-autosquash-rerere` | Autosquash, `rerere` in a rebase, squashing at GitHub |
| 31 | `31-github-pages-hosting` | GitHub Pages and hosting |

Milestone: `section-7-scenarios-team-patterns/Section-7-milestone.md`

---

## How to work through a demo

Every demo has the same sections, so you always know where you are:

| Section | What you do with it |
|---|---|
| Overview and Prerequisites | Confirm you have the earlier demos and the right Git |
| Concepts Covered | Read once; it is the demo's contents list |
| Spaced Recall | Answer from memory first, then reveal; it revisits the previous demo |
| Command introductions | Seven fields per command: name, syntax, options, why, precondition, scenarios, what it does |
| Try it units | Paste the setup, check the baseline, run the tasks, compare with the `#` output lines |
| Walkthrough | A longer continuous lab with fixed dates, so hashes match yours |
| Break-Fix | Diagnose each broken command before opening the answer |
| Key Takeaways, Quick Commands, Troubleshooting | Reference to return to |
| Interview Prep | Questions a reviewer would ask on the topic |
| Anki and Quiz | A flashcard deck and a quiz; the quiz has a score guide |

Habits that make it work:

1. **Type the commands.** Pasting works, but typing builds recall.
2. **Compare your output with the `#` lines** before reading the explanation.
   A difference is the interesting part.
3. **Re-run a Try it** from its setup block as often as you like; each starts
   by clearing its own scratch folder.
4. **Clean up** with the line at the end of each unit when you are done.
5. **Use the Anki deck** across days, not in one sitting.

A note on hashes: the walkthroughs pin author and committer dates, so commit
hashes quoted in a demo match yours. Try it units avoid printing hashes.

---

## Milestone gates

A milestone is a gate, not a lesson. There is one per section, in three parts:

| Component | What it checks |
|---|---|
| Cold recall | Questions answered from memory, with no notes |
| Hands-on practical | A closed-book task in `practical-tmp/` (beside the milestone file) with a numbered checklist; all checks must pass |
| Command quiz | Multiple choice, with a score guide |

Each milestone states its own thresholds. All three components must be met;
a perfect quiz does not make up for a failed practical. If you do not pass,
the milestone tells you which demo and Try it to re-read, and to wait a day
before you retry.

---

## Repository layout

```
git-mastery-labs/
├── README.md                          this file
├── LICENSE                            MIT License
├── CONTRIBUTING.md                    how to report an error or suggest a change
├── .gitignore
├── .github/                           error-report issue form
└── section-N-<slug>/                  seven section folders
    ├── Section-N-milestone.md         the gate for that section
    └── NN[x]-<topic>/                 one folder per demo
        ├── README.md                  the demo, with its Anki deck and quiz as appendices
        ├── <demo>-anki.csv            Anki flashcards
        ├── <demo>-quiz.md             standalone quiz
        └── src/                       everything the demo creates: try-it/, the walkthrough
                                       repositories, break-fix/; created when you run
                                       it, ignored by Git, safe to delete
```

Demos 12a, 12b and 12c are the exception: each is a `README.md` alone, and
its flashcards and quiz are the appendices inside it.

A milestone's practical works in `practical-tmp/`, created beside the
milestone file. It is also ignored by Git and removed by the practical's
clean-up step.

---

## Known limits

- **Some demos are partly documentation-based.** Demos 19, 21c, 23b, 25b, 29
  and 31 cover GitHub, BFG, Husky and semantic-release features that cannot
  all be reproduced locally. Each says which parts were run and which are
  quoted from the vendor's own pages, with the date the page was read.
- **GUI demos (12a–12c)** describe SourceTree, VS Code and GitLens from their
  documentation; menus change between releases, so the demos teach the
  concepts and name the setting rather than depending on a screen.
- **Each demo lists what is unchecked.** A claim that was not verified is
  marked, not filled in from memory.
- **Platform behaviour changes.** GitHub's settings, action versions and
  documentation move faster than Git does. If a screen or setting differs
  from the demo, check the page it links.

---

## Ground rules for accuracy

These are the rules the content is held to, and the reason you can trust a
`#` output line:

- Git output shown in a demo was produced by running the command on Git 2.56.1.
- A claim about a platform or tool cites a page or a `--help` text you can
  open, or is labelled unverified.
- Survey figures and statistics name their source and year.
- Pointers to other demos point to demos that exist; a pointer to a demo not
  yet reviewed is labelled unchecked.

If you find an error, note the demo, the command and the output you got, and
the Git version from `git --version`. That is enough to reproduce it.

---

## Contributing and reporting errors

Open an issue with the **Error report** form; it asks for the demo, the
command, the two outputs and your Git version. Small fixes can go straight to
a pull request. `CONTRIBUTING.md` has the details and the rules the content
follows.

---

## License

MIT License. See `LICENSE`. You may use, copy, adapt and teach from these
labs; keep the copyright and licence notice with what you redistribute.