# Demo 29 — GitHub Actions CI Pipeline

## Overview

Demo 25b's hooks run on your own machine, and `--no-verify` skips them (Demo
25a). A **GitHub Actions** workflow runs on GitHub's machines instead, so no
contributor's local setup decides whether it runs. This demo shows what such a
workflow looks like for the two jobs the course has been heading towards:
running tests and lint on every push and pull request, and
`semantic-release`, which turns the commit types of Demo 25b into a version
number, a tag and a GitHub Release (Demos 21a and 21c).

This demo has two kinds of material, and each is labelled.

- **Replayed on Git 2.56.1** (and 2.43.0, same output). Two Try it units
  reproduce the Git side on your own machine: what a depth-1 checkout leaves
  out, and what "the commits since the last tag" means.
- **Documentation-based.** Workflows run on GitHub, and `semantic-release` is
  an npm package; neither could be run here (no GitHub Actions, and the npm
  registry was not reachable from the replay machine). Those sections are
  marked **Documentation-based** and name the page and the date it was read.
  None of the YAML below was run. Where a page did not say something, the
  text says so and marks it **unchecked**.

**What this demo covers:**

- `on: push` and `on: pull_request`, branch filters, and the rule that `paths`
  and `paths-ignore` cannot share an event (Part 1)
- A test-and-lint job, and what makes it a gate rather than a convenience
  (Part 2)
- What a shallow checkout leaves out, and why a release job fetches full
  history (Try it 1)
- `semantic-release`'s default commit rules and the plugins around them
  (Part 3, Try it 2)
- `GITHUB_TOKEN` permissions for a job that writes (Part 4)

The Try it blocks are optional, independent practice: each builds its own
throwaway repositories in `src/try-it/`.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 25b complete | `commitlint` and the type list of `@commitlint/config-conventional` | You can name five of its types |
| Demo 25a complete | `--no-verify` skips local hooks | You can say which hooks it skips |
| Demo 21a complete | Annotated and lightweight tags, `git describe` | You can say what `git describe` ignores by default |
| Demo 21c complete | A GitHub Release sits on a tag | You can say what an annotated tag adds to a release |
| Demo 19 complete | Branch protection and rulesets on GitHub | You can say what a required status check is |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| A GitHub repository | Only to use the YAML for real; nothing here needs one | — |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| `on: push` / `on: pull_request` | Triggers with a `branches` filter; patterns are matched in order and a later `!` pattern excludes (Part 1) |
| `paths` and `paths-ignore` | GitHub's page says you cannot use both for the same event; use one, or `paths` with `!` patterns (Part 1) |
| CI as a gate | A job runs wherever GitHub runs it; it blocks a merge only when a required status check is configured (Part 2, Demo 19) |
| A skipped workflow and required checks | A workflow skipped by a path or branch filter leaves its checks "Pending" (Part 2) |
| Shallow checkouts | A depth-1 clone has one commit and none of the older tags; the `semantic-release` recipe checks out with `fetch-depth: 0` (Try it 1, Part 3) |
| Default release rules | Documented: breaking change → major, `feat` → minor, `fix` and `perf` → patch; a commit matching no rule gets no release (Part 3, Try it 2) |
| Default plugins | The npm plugin is among them and needs npm authentication, so a GitHub-only release lists its plugins explicitly (Part 3) |
| `GITHUB_TOKEN` | New repositories can start read-only; a job that writes asks for `contents: write` (Part 4) |

---

## Directory Structure

```
29-github-actions-ci/
├── README.md                         # this file
├── 29-github-actions-ci-anki.csv     # Anki flashcard deck
├── 29-github-actions-ci-quiz.md      # standalone quiz
└── src/
    └── try-it/                       # created by the Try it units
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/try-it/ as lab content)
src/try-it/
```

This demo has no walkthrough and no Break-Fix repository: there is no workflow
to run on your machine. `src/` holds only the Try it folder, and the two Try it
units are its replayed part.

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 28.*

1. `git bisect run` names a commit that has nothing to do with the bug. Name two
   causes the Break-Fix of Demo 28 showed.
2. Which `-C` level finds a line copied into a file that already existed, from a
   file not changed in that commit?
3. What is the difference between `git log -S` and `git log -G`?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** A test script tracked only at `HEAD` is missing from older checkouts, so
the run fails there and reads as bad; and a "good" commit that was never tested
and is already bad moves the answer one commit on (Demo 28, Break-Fix 1 and 2).

**2.** The third (`-C -C -C`), which searches any commit (Demo 28, Step 4).

**3.** `-S` counts occurrences of a string and names commits where the count
changed; `-G` names commits where a changed line matches a regex, including
edits that kept the match (Demo 28, Step 6).

</details>

---

## Part 1 — Triggers: `push`, `pull_request` and path filters

**Documentation-based.** Source: GitHub's "Workflow syntax for GitHub Actions"
page, https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
(read as a stored copy retrieved 2026-10-07, and through search results on
2026-12-23). Quotations are from that page; where only a summary was available
the text says "summary".

```yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
```

`push` with `branches: [main]` runs on pushes to `main`. `pull_request` with
`branches: [main]` runs for pull requests that target `main`.

```yaml
on:
  pull_request:
    branches:
      - 'releases/**'
      - '!releases/**-alpha'
```

This pair is the page's own example. In summary, the workflow runs for pull
requests targeting `releases/10` and `releases/beta/mona` and not for
`releases/10-alpha`, because the negative pattern comes after the positive one.
Order matters: the page says "A matching negative pattern (prefixed with `!`)
after a positive match will exclude the path", for path patterns, and gives the
same rule for refs.

**`paths` and `paths-ignore`.** The page says: "You cannot use both the `paths`
and `paths-ignore` filters for the same event in a workflow." Two ways out are
in the page: use one filter alone, or use `paths` with `!` patterns. It also
says (verbatim fragment) "use the `paths` filter prefixed with the `!`
character", and: "If you define a path with the `!` character, you must also
define at least one path without the `!` character."

```yaml
# Not allowed: both filters on one event
on:
  push:
    paths:
      - 'src/**'
    paths-ignore:
      - 'docs/**'
```

```yaml
# Allowed: one filter, with a ! pattern for the exclusion
on:
  push:
    paths:
      - 'src/**'
      - '!src/generated/**'
```

> The exact error text GitHub prints for the invalid file is **unchecked**:
> an earlier version of this demo quoted a message and a merged pull request in
> a third-party repository as proof. Neither could be confirmed from a page
> read for this review, so both are dropped.

---

## Part 2 — A test-and-lint job, and what makes it a gate

**Documentation-based** for the filter behaviour; the job itself is an
**illustration**: `npm run lint` and `npm test` exist only if your
`package.json` defines those scripts. Not run.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "lts/*"
      - run: npm ci
      - run: npm run lint
      - run: npm test
```

`actions/checkout@v4` and `actions/setup-node@v4` are the versions the
`semantic-release` recipe uses (Part 3). Newer major versions exist (v6 appears
in third-party Dependabot pull requests found in search results); which one to
pin is **unchecked** here: check the actions' own pages.

This job reads files and runs commands, so it needs no write permission.

**Why this is a stronger check than Demo 25b's hooks, and what it needs.** A
hook is a script in your clone, and `--no-verify` skips it (Demo 25a). A job
runs on GitHub's runner whatever a contributor's machine did. Running is not
the same as blocking: a pull request is blocked from merging only when the job
is a **required status check** in branch protection or a ruleset (Demo 19,
Part 3). Without that setting the job only reports.

**Skipped workflows and required checks.** The page says: "If a workflow is
skipped due to branch filtering, path filtering, or a commit message, then
checks associated with that workflow will remain in a "Pending" state." So a
workflow that is also a required check should not carry a path or branch filter
that can skip it, or a pull request that touches only other paths waits for a
check that never runs. (The same page, in an older Enterprise Server edition,
says: "You should not use path or branch filtering to skip workflow runs if
the workflow is required.")

> **This demo's CI does not check commit messages.** Demo 25b's `commitlint`
> checks them on your machine. Nothing in Part 2 repeats that on GitHub. Part 3
> shows what happens to a message that follows no convention: it matches no
> rule and counts for no release.

---

## Part 3 — `semantic-release`

**Documentation-based.** Sources, all read as stored copies:

- the `semantic-release` GitHub Actions recipe (retrieved 2026-11-17),
  https://semantic-release.gitbook.io/semantic-release/recipes/ci-configurations/github-actions,
  read from the package's docs file `docs/recipes/ci-configurations/github-actions.md`
  (version 25.0.3);
- the `@semantic-release/commit-analyzer` README (retrieved 2026-10-29),
  https://github.com/semantic-release/commit-analyzer;
- the `@semantic-release/npm` README (read 2026-12-23),
  https://github.com/semantic-release/npm.

**The default release rules.** The commit-analyzer README says:

- "Commits with a breaking change will be associated with a `major` release."
- "Commits with `type` 'feat' will be associated with a `minor` release."
- "Commits with `type` 'fix' will be associated with a `patch` release."
- "Commits with `type` 'perf' will be associated with a `patch` release."
- "If a commit doesn't match any rules in `releaseRules` or in default release
  rules then no release type will be associated with the commit."
- "Commits with `type` 'style' will not be associated with a release type."
  The same is said for `test` and `chore`.

So `docs:` and `refactor:` match no default rule, and a message with no type at
all matches none either. A rule can be added with `releaseRules` (the README
shows one for `docs` with the scope `README`); that is not covered here.

Not read for this demo, and therefore **unchecked**: how `semantic-release`
finds the last release, what it does when it finds none, and whether the tag it
creates is annotated or lightweight. Demo 21c showed why that last point
matters to a Release's notes.

**The workflow.** The recipe's minimal workflow, which is what this one is
adapted from (the recipe's npm-provenance lines and `npm audit signatures`
step are left out, since this is a GitHub-only release):

```yaml
name: Release

on:
  push:
    branches:
      - main

permissions:
  contents: read # for checkout

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write        # to be able to publish a GitHub release
      issues: write          # to be able to comment on released issues
      pull-requests: write   # to be able to comment on released pull requests
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: "lts/*"
      - run: npm clean-install
      - run: npx semantic-release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

`npm clean-install` needs `semantic-release` in your `package.json` and a
lockfile. The comments on the three permissions are the recipe's own.

**`fetch-depth: 0`.** The recipe sets it; the page does not explain it. Try it 1
shows the Git side: a clone with `--depth 1` holds one commit and none of the
older tags. A release job that has to read the commits since the last release
needs more than that. That `actions/checkout` fetches one commit by default is
**unchecked** here (its page was not read), and so is what `semantic-release`
does without full history.

**Plugins.** The `@semantic-release/npm` README says that its `verifyConditions`
step will "Verify the presence of the `NPM_TOKEN` environment variable, or an
`.npmrc` file", and that "Token authentication is required and can be set via
environment variables." Its `npmPublish` option is "`false` if the
`package.json` private property is `true`, `true` otherwise." The workflow
above sets no `NPM_TOKEN`. A project that only wants a GitHub Release names its
plugins itself, as a `semantic-release` FAQ shows, leaving the npm plugin out:

```json
{
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/github"
  ]
}
```

(`.releaserc.json`, or the `release` key in `package.json`.) That the four
plugins `commit-analyzer`, `release-notes-generator`, `npm` and `github` are
the defaults is taken from the plugin READMEs ("The plugins are used by default
by `semantic-release`", for npm); the full default list was not read on one
page. The `@semantic-release/git` plugin, which commits files such as
`package.json` back to the repository, is not default and not used here. The
recipe warns that it needs `persist-credentials: false` on the checkout and a
custom token, which this demo does not cover.

> **Try it 1 — what a depth-1 checkout leaves out** · about 5 minutes
>
> This is the Git behaviour of `git clone --depth 1`. It is a counterpart to
> a shallow Actions checkout, not a replay of `actions/checkout`.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway server and history in a
> `try-it` folder under `src/`; paste it again, even from inside `try-it`, to start
> over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main origin
> cd origin
> git config user.name tryit && git config user.email tryit@lab.local
> git commit -q --allow-empty -m "feat: first"
> git tag -a v1.0.0 -m "release 1.0.0"
> git commit -q --allow-empty -m "fix: second"
> git commit -q --allow-empty -m "chore: third"
> git commit -q --allow-empty -m "feat: fourth"
> cd ..
> git clone -q --depth 1 "file://$PWD/origin" shallow
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git -C origin log --format=%s
> # feat: fourth
> # chore: third
> # fix: second
> # feat: first
> git -C origin tag
> # v1.0.0
> ```
>
> **Task 1 — what the shallow clone holds**
>
> ```bash
> cd shallow
> git rev-list --count HEAD
> # 1
> git log --format=%s
> # feat: fourth
> git tag | wc -l | tr -d ' '
> # 0
> git describe --tags 2>&1
> # fatal: No names found, cannot describe anything.
> ```
>
> *Shows:* one commit, no tags, and `git describe` has nothing to work from.
> The tag `v1.0.0` exists in `origin` but points at a commit the clone did not
> take.
>
> **Task 2 — fetch the rest**
>
> ```bash
> git fetch -q --unshallow
> git rev-list --count HEAD
> # 4
> git describe --tags --abbrev=0
> # v1.0.0
> ```
>
> *Shows:* with the history fetched, the tag comes with it and `git describe`
> finds it. Asking for full history is what `fetch-depth: 0` is for.
>
> *End of Try it 1. Tasks run in order. To clean up: `cd ../../.. && rm -rf src/try-it`.*

> **Try it 2 — "the commits since the last release", and the default rules** ·
> about 6 minutes
>
> The `bump` function below is **not** `semantic-release`. It is six lines that
> apply the table's `feat` / `fix` / `perf` rows to the subjects Git lists, so
> you can see which commits count. It does not model breaking changes or
> scopes.
>
> **Setup** — paste once, from this demo's folder (or again, even from inside
> `try-it`, to start over).
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> bump() { awk -F'[:(]' '$1=="feat"{m=2} ($1=="fix"||$1=="perf")&&m<1{m=1}
>   END{print (m==2?"minor":(m==1?"patch":"none"))}'; }
> git commit -q --allow-empty -m "chore: setup"
> git tag -a v1.2.0 -m "release 1.2.0"
> git commit -q --allow-empty -m "docs: readme"
> git commit -q --allow-empty -m "fix: login timeout"
> git commit -q --allow-empty -m "chore: bump deps"
> git commit -q --allow-empty -m "feat: export to csv"
> git commit -q --allow-empty -m "tidy up"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git describe --tags --abbrev=0
> # v1.2.0
> git log --format=%s v1.2.0..HEAD
> # tidy up
> # feat: export to csv
> # chore: bump deps
> # fix: login timeout
> # docs: readme
> ```
>
> **Task 1 — everything since the tag**
>
> ```bash
> git log --format=%s v1.2.0..HEAD | bump
> # minor
> ```
>
> *Shows:* five commits since `v1.2.0`; the highest rule that matches is `feat`,
> so the table's answer is a minor bump (1.2.0 → 1.3.0).
>
> **Task 2 — a patch range**
>
> ```bash
> git log --format=%s v1.2.0..HEAD~2 | bump
> # patch
> ```
>
> *Shows:* stopping at `chore: bump deps`, before `feat: export to csv`, leaves
> `docs`, `fix` and `chore`. Only `fix` matches a rule, so the answer is a patch bump (1.2.0 →
> 1.2.1).
>
> **Task 3 — commits that match no rule**
>
> ```bash
> git log --format=%s v1.2.0..HEAD~4
> # docs: readme
> git log --format=%s v1.2.0..HEAD~4 | bump
> # none
> git log --format=%s -1 | bump
> # none
> ```
>
> *Shows:* a range made only of `docs: readme` gives no release, and neither
> does `tidy up`, a message with no type at all. Both match no default rule.
>
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

---

## Part 4 — `GITHUB_TOKEN` permissions

**Documentation-based.** Source: GitHub's changelog entry of 2023-02-02,
https://github.blog/changelog/2023-02-02-github-actions-updating-the-default-github_token-permissions-to-read-only/
(seen in a search result 2026-12-23). It says: "Previously, GitHub Actions gets
a GITHUB_TOKEN with both read/write permissions by default whenever Actions is
enabled on a repository." and "This change will not impact any existing
enterprises, organizations or repositories." For new ones: new enterprises and
organizations not owned by an enterprise have a read-only token; "Repositories
owned by organization: New repositories will inherit permissions from parent
organization", and repositories owned by a personal account start read-only.

So the rule is not "everything created after a date": a new repository inside an
older organization inherits that organization's setting, which can still be
read/write. The setting lives in the repository's or organization's Actions
settings ("Workflow permissions"), and a workflow's own `permissions:` block
narrows or widens the token for that workflow or job.

The recipe's permissions comments (Part 3) are the reason a release job lists
`contents: write` and, for commenting, `issues` and `pull-requests`. What exact
error a missing `contents: write` produces from `semantic-release` was not
read and is **unchecked**.

---

## Part 5 — Decision Guide: Which Gate for Which Job?

| You want to | Use | Why |
|---|---|---|
| Catch a bad commit message while typing | Demo 25b's `commitlint` hook | Fast; skipped by `--no-verify` |
| Run tests and lint where no contributor can skip them | A workflow job on `push` and `pull_request` | Runs on GitHub's runner (Part 2) |
| Make a pull request wait for that job | Mark the job a required status check | A job alone only reports (Demo 19) |
| Skip a workflow for some paths | One of `paths`, `paths-ignore` or `paths` with `!` | Both filters on one event is not allowed (Part 1) |
| Keep a required check from sticking at "Pending" | Do not filter the workflow out by path or branch | A skipped workflow's checks stay Pending (Part 2) |
| Version, tag and release from commit types | `semantic-release` on pushes to `main` | Default rules map `feat`, `fix`, `perf` (Part 3) |
| Release to GitHub only | List the plugins, leave the npm plugin out | The npm plugin wants npm authentication (Part 3) |
| Let a release job write | `permissions: contents: write` on that job | New repositories can start read-only (Part 4) |

---

## CLI Verification Toolkit

Git commands you can run on your machine for the parts of this demo that are
plain Git:

```bash
git clone --depth 1 <url>            # one commit, older tags not taken
git fetch --unshallow                # fetch the rest of the history
git rev-list --count HEAD            # how many commits this checkout has
git describe --tags --abbrev=0       # nearest tag, lightweight ones too
git log --format=%s <tag>..HEAD      # the subjects since that tag
```

The workflow files live in `.github/workflows/` and are checked by GitHub when
you push them; nothing here validates them offline.

---

## What You Learned

- ✅ Read, from GitHub's page, that `paths` and `paths-ignore` cannot share an
  event, and the two ways out (Part 1)
- ✅ Separated a job that runs on GitHub from a job that blocks a merge: the
  second needs a required status check (Part 2)
- ✅ Saw what a depth-1 clone leaves out, and what `--unshallow` brings back
  (Try it 1)
- ✅ Read the default release rules from the commit-analyzer's own README, and
  saw which commits match no rule (Part 3, Try it 2)
- ✅ Saw why a GitHub-only release names its plugins (Part 3)
- ✅ Read how the `GITHUB_TOKEN` default changed and that it can be inherited
  (Part 4)

---

## Key Takeaways

1. **`paths` and `paths-ignore` cannot be used together on one event.** GitHub's workflow-syntax page says so and offers `paths` with `!` patterns for include-and-exclude (Part 1).
2. **A workflow job is not a gate until it is a required check.** It runs wherever GitHub runs it, which no local `--no-verify` can skip, but only a required status check stops a merge (Part 2, Demo 19).
3. **A skipped workflow leaves its checks "Pending".** Path or branch filtering on a required workflow can block pull requests that never trigger it (Part 2).
4. **A depth-1 checkout has one commit and none of the older tags.** `git describe` finds nothing in it; `--unshallow` fixes that, and the recipe's `fetch-depth: 0` is the Actions counterpart (Try it 1).
5. **The default rules are `feat` → minor, `fix` and `perf` → patch, breaking change → major, and nothing else.** `chore`, `style` and `test` are named as "not associated with a release type", and a commit that matches no rule gets none (Part 3, Try it 2).
6. **The npm plugin is in the default list and wants authentication.** A GitHub-only release names its plugins and leaves it out (Part 3).
7. **`GITHUB_TOKEN` defaults depend on where a repository lives.** New repositories in an organization inherit its setting; a job that writes asks for `contents: write` (Part 4).

---

## Quick Commands Reference

| Item | What it does |
|---|---|
| `on: push: branches: [...]` | Run on pushes to those branches |
| `on: pull_request: branches: [...]` | Run for pull requests targeting those branches |
| `paths:` with `!` patterns | Include and exclude paths on one event |
| `paths-ignore:` | Exclude paths; not together with `paths` |
| `fetch-depth: 0` | Fetch all history and tags in `actions/checkout` |
| `permissions: contents: write` | Let the job write to the repository, including releases |
| `npx semantic-release` | Run the release; needs `GITHUB_TOKEN` in `env` |
| `git clone --depth 1` / `git fetch --unshallow` | Take one commit / take the rest |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| GitHub rejects a workflow file | Both `paths` and `paths-ignore` on one event, among other syntax errors | Use one filter, or `paths` with `!` patterns (Part 1) |
| A pull request waits on a required check that never starts | The workflow was skipped by a path or branch filter, so its checks stay "Pending" | Do not filter a required workflow out (Part 2) |
| `git describe` finds no tag in a CI checkout | The checkout is shallow | Full history: `fetch-depth: 0`, or `git fetch --unshallow` (Try it 1) |
| A `chore:` or `docs:` merge makes no release | They match no default rule | Expected; add a `releaseRules` entry if you want one (Part 3) |
| A release job reports a permission problem | The token is read-only and the job has no `permissions:` for writing | `contents: write` on the job, and check the repository's Workflow permissions (Part 4) |
| The release job fails on npm authentication | The default plugin list includes the npm plugin, which wants `NPM_TOKEN` | List the plugins and leave npm out for a GitHub-only release (Part 3) |

---

## Break-Fix Scenario

These are diagnostic: no workflow runs here. Reason from the pages quoted in
the parts above, or from the Try it units.

**Scenario 1** — A workflow has `paths: ['src/**']` and `paths-ignore:
['docs/**']` under `push`. What is wrong, and what are two ways to fix it?

**Scenario 2** — A release workflow checks out with the default settings and
runs `git describe --tags --abbrev=0` as a debug step. It prints `fatal: No
names found, cannot describe anything.` Yet the repository has a tag
`v1.0.0` from months ago. Why, and what changes?

**Scenario 3** — A team merges several `chore:` and `docs:` commits to `main` in
a week. The release workflow succeeds each time and no release appears. Is
anything broken?

**Scenario 4** — A workflow `ci.yml` is a required check and has `paths:
['src/**']`. A pull request changes only `README.md` and cannot be merged.
Why?

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Scenario 1 — both filters on one event**

GitHub's page says you cannot use both for the same event. The file is invalid.
Fix 1: keep one filter (`paths-ignore: ['docs/**']`, or `paths: ['src/**']`).
Fix 2: use `paths` with a `!` pattern for the exclusion, which needs at least
one path without `!`:

```yaml
on:
  push:
    paths:
      - 'src/**'
      - '!src/generated/**'
```

Whether other workflow files in the repository keep running was not read on
the page, so the demo does not claim either way.

---

**Scenario 2 — a shallow checkout**

The checkout took one commit, and a tag on an older commit did not come with it
(Try it 1, Task 1). `git describe` has nothing to name. Fetch full history: with
`actions/checkout`, `fetch-depth: 0`, as the `semantic-release` recipe does;
with Git directly, `git fetch --unshallow`. That the default for
`actions/checkout` is depth 1 is **unchecked**; the symptom is what Try it 1
reproduces.

---

**Scenario 3 — no release for `chore` and `docs`**

Nothing is broken. The README says commits of type `chore` "will not be
associated with a release type", and a commit that matches no rule gets none
(Part 3). Try it 2, Task 3: a range of only `docs: readme` gives `none`. To
release on `docs`, add a rule in `releaseRules`.

---

**Scenario 4 — a required check that is skipped**

The path filter skipped the workflow, and the page says checks of a skipped
workflow "will remain in a 'Pending' state", so the required check never
reports. Fix: remove the path filter from a workflow that is a required check,
or make the filtering happen inside the job (for example with a step that
decides what to run) so that the job still reports.

</details>

---

## Interview Prep

**Q1. Why is a CI job a stronger check than a Husky hook, and what does it still need?**
A hook runs in the contributor's clone and `--no-verify` skips it (Demo 25a). A job runs on GitHub's runner. To block a merge it must be a required status check in branch protection or a ruleset (Demo 19); otherwise it only reports.

**Q2. A required check stays "Pending" forever on one pull request. First suspect?**
A path or branch filter that skipped the workflow. The workflow-syntax page says a skipped workflow's checks remain "Pending", so a required check never reports (Part 2).

**Q3. Which commit types does `semantic-release` release for by default?**
Breaking changes (major), `feat` (minor), `fix` and `perf` (patch). `chore`, `style` and `test` are named as having no release type, and any commit matching no rule gets none (Part 3, Try it 2). `releaseRules` adds more.

**Q4. A release job's `git describe` finds no tag. What is the likely cause?**
A shallow checkout: depth 1 holds one commit and none of the older tags (Try it 1). The recipe uses `fetch-depth: 0`.

**Q5. Does a project that only wants GitHub Releases need the npm plugin?**
No. It is in the default list and wants `NPM_TOKEN` or an `.npmrc` for its `verifyConditions` step, so such a project lists its plugins without it (Part 3).

---

## What's Next

**Next: Demo 30a — Git Worktrees and Sparse Checkout.**

Section 7 continues with two ways to work with a large or busy repository from
one clone: several working trees (`git worktree`) and a partial one (`git
sparse-checkout`). Demo 30b (autosquash and `rerere`) follows it; its contents are unchecked until
it is reviewed.

---

## References

| Topic | Resource |
|---|---|
| Workflow syntax for GitHub Actions (stored copy retrieved 2026-10-07) | https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax |
| `semantic-release`: GitHub Actions recipe (version 25.0.3 docs, retrieved 2026-11-17) | https://semantic-release.gitbook.io/semantic-release/recipes/ci-configurations/github-actions |
| `@semantic-release/commit-analyzer` (retrieved 2026-10-29) | https://github.com/semantic-release/commit-analyzer |
| `@semantic-release/npm` (read 2026-12-23) | https://github.com/semantic-release/npm |
| GITHUB_TOKEN default permissions change, 2023-02-02 | https://github.blog/changelog/2023-02-02-github-actions-updating-the-default-github_token-permissions-to-read-only/ |
| git-clone (`--depth`) and git-fetch (`--unshallow`) | https://git-scm.com/docs/git-clone |

---

## Appendix — Anki Cards

**29-github-actions-ci-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::29-github-actions-ci
#separator:Comma
#columns:Front,Back,Tags
"Can one workflow event have both paths and paths-ignore?","No: GitHub's workflow-syntax page says you cannot use both for the same event. Use one, or paths with ! patterns (which needs at least one path without !). (Part 1)","demo29 actions paths-filters"
"Does a CI job block a merge by itself?","No. It runs on GitHub's runner whatever a contributor did, but only a required status check in branch protection or a ruleset blocks the merge. (Part 2, Demo 19)","demo29 actions required-check"
"A workflow is skipped by a path or branch filter. What happens to its checks?","They remain Pending, so a pull request that requires them cannot merge. (Part 2)","demo29 actions pending-check"
"What does git clone --depth 1 leave out, and what fetches it?","All but one commit, and the tags on older commits, so git describe finds nothing. git fetch --unshallow brings the rest. (Try it 1)","demo29 git shallow-clone"
"Which commit types does semantic-release's default analyzer release for?","Breaking change: major. feat: minor. fix and perf: patch. A commit matching no rule, such as docs or chore, gets no release type. (Part 3)","demo29 semantic-release default-rules"
"Why does a GitHub-only semantic-release config list its plugins?","The npm plugin is in the default list and its verifyConditions step wants NPM_TOKEN or an .npmrc, so a project without npm leaves it out. (Part 3)","demo29 semantic-release plugins"
"What does the semantic-release recipe set on actions/checkout, and what do the pages not say about it?","fetch-depth: 0. The recipe does not explain it; Try it 1 shows the Git side (a depth-1 clone has no older tags). (Part 3)","demo29 actions fetch-depth"
"Is the GITHUB_TOKEN default read-only for every repository created after 2 February 2023?","No. New enterprises, organizations without an enterprise and personal-account repositories start read-only; a new repository in an organization inherits the organization's setting; existing ones were not changed. (Part 4)","demo29 actions github-token"
```

---

## Appendix — Quiz

**29-github-actions-ci-quiz.md:**

````markdown
# Quiz — Demo 29: GitHub Actions CI Pipeline

> One correct answer per question unless stated otherwise.
> Target: 80% or above (7 of 8) before moving to Demo 30a.

---

**Q1.** A workflow sets both `paths` and `paths-ignore` under `push`. What does GitHub's page say?

- A) You cannot use both for the same event
- B) They combine, with `paths-ignore` winning
- C) It works only for `pull_request`
- D) `paths-ignore` is ignored

<details>
<summary>Answer</summary>

**A** — Part 1. One filter, or `paths` with `!` patterns.

</details>

---

**Q2.** A test job runs on every pull request. What makes it block a merge?

- A) Nothing; every job blocks
- B) Marking it a required status check
- C) Running it on `ubuntu-latest`
- D) Adding `--no-verify`

<details>
<summary>Answer</summary>

**B** — Part 2 and Demo 19.

</details>

---

**Q3.** By the default rules, which commit makes a minor release?

- A) `fix: login timeout`
- B) `chore: bump deps`
- C) `feat: export to csv`
- D) `docs: readme`

<details>
<summary>Answer</summary>

**C** — Part 3, Try it 2, Task 1. `fix` is patch; `chore` and `docs` match no rule.

</details>

---

**Q4.** Which statement about the `GITHUB_TOKEN` default is correct?

- A) Every repository has been read-only since 2 February 2023
- B) Every repository is still read/write
- C) The default can only be changed by GitHub staff
- D) Existing repositories were not changed, and a new repository in an organization inherits the organization's setting

<details>
<summary>Answer</summary>

**D** — Part 4.

</details>

---

**Q5.** `git clone --depth 1` of a repository with an older tag, then `git describe --tags`. What prints?

- A) `fatal: No names found, cannot describe anything.`
- B) The tag name
- C) The commit count
- D) Nothing, with exit status 0

<details>
<summary>Answer</summary>

**A** — Try it 1, Task 1.

</details>

---

**Q6.** Why does a GitHub-only `semantic-release` config list its plugins?

- A) `@semantic-release/github` is not a default
- B) The npm plugin is in the default list and wants npm authentication
- C) Plugins can only be listed, never defaulted
- D) `commit-analyzer` needs a token

<details>
<summary>Answer</summary>

**B** — Part 3.

</details>

---

**Q7.** `chore:` and `docs:` commits are merged and no release appears. What is the explanation?

- A) The workflow is broken
- B) The token is read-only
- C) They match no default rule, so no release type applies
- D) `semantic-release` ignores `main`

<details>
<summary>Answer</summary>

**C** — Part 3, Break-Fix 3.

</details>

---

**Q8.** A required check stays "Pending" on a pull request that touches only `README.md`. The workflow has `paths: ['src/**']`. Why?

- A) GitHub Actions is down
- B) `README.md` is a protected file
- C) Required checks need two reviewers
- D) The workflow was skipped by path filtering, and a skipped workflow's checks stay Pending

<details>
<summary>Answer</summary>

**D** — Part 2, Break-Fix 4.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 8/8 | Import the Anki cards and move to Demo 30a |
| 7 | Review the wrong answer, then proceed |
| 5–6 | Re-read the relevant sections, retry those questions |
| Below 5 | Re-read this demo and redo the Try it units before proceeding |
````