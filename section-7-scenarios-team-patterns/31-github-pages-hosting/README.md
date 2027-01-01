# Demo 31 — GitHub Pages & Hosting

## Overview

The last demo of the series: take what a repository builds and put it on the web.

GitHub Pages serves a site from one of two places, and which one you pick
decides how you deploy, how a custom domain is stored, and how a "green" deploy
can still leave you with a 404.

This demo is mostly **documentation-based**. Nothing here was deployed: a
GitHub Pages site needs a GitHub repository, and this workspace has none. Each
claim about GitHub is quoted from a page I read this session, with the page and
the date of the stored copy, or it is marked unchecked. What I did replay, on
Git 2.56.1 (and 2.43.0 with the same output), is the Git half: a branch such as
`gh-pages` is an ordinary branch, and publishing to one means committing built
files to it (Try it 1, Break-Fix 1).

**What this demo covers:**

- The two publishing sources, "Deploy from a branch" and a GitHub Actions
  workflow (Part 1)
- A real report of a deploy action that succeeded while the site stayed
  "not deployed" (Part 1)
- The workflow that publishes through Actions: `upload-pages-artifact`,
  `deploy-pages`, and the permissions they need (Part 2)
- Publishing the build output, not the source, and the size limits (Part 3,
  Try it 1)
- Custom domains: the `CNAME` file under each source, and DNS records (Part 4)

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 29 complete | Workflow files, triggers, `permissions:` | You can say what `permissions:` changes for `GITHUB_TOKEN` |
| Demo 30a complete | `git worktree add`, one branch per worktree | You can say why a second worktree on the same branch is refused |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| A GitHub repository | Only to follow the Actions parts yourself; nothing here needs one to read | — |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Publishing source | A repository publishes from a branch and folder, or from a GitHub Actions workflow; the Pages settings do not link a particular workflow (Part 1) |
| A branch-based deploy action with the Actions source | One reported case: the action succeeded and updated `gh-pages`, the URL gave 404 and Pages showed "not deployed" (Part 1) |
| `gh-pages` | An ordinary branch with no history shared with `main`, holding only built files (Try it 1) |
| `upload-pages-artifact` and `deploy-pages` | Package a folder as an artifact, then deploy it; the deploy job needs `pages: write` and `id-token: write` (Part 2) |
| Build output, not source | The folder uploaded must be the site itself, with its `index.html` at the top (Part 3, Break-Fix 1) |
| Size limits | 1 GB supported, 10 minutes deployment timeout, an unofficial 10 GB ceiling (Part 3) |
| `CNAME` by source | Branch source: saving a custom domain commits a `CNAME` file. Actions workflow: none is created and any existing one is ignored (Part 4) |
| DNS records | Subdomain: a `CNAME` record to `<user>.github.io`; apex: `A`/`AAAA`, or `ALIAS`/`ANAME` (Part 4) |

---

## Directory Structure

```
31-github-pages-hosting/
├── README.md                              # this file
├── 31-github-pages-hosting-anki.csv       # Anki flashcard deck
├── 31-github-pages-hosting-quiz.md        # standalone quiz
└── src/
    ├── try-it/                            # created by the Try it unit
    └── break-fix/                         # created by the Break-Fix Scenario
```

```
# .gitignore entries for THIS demo's own repository (not to be confused
# with the repositories created inside src/ as lab content)
src/try-it/
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 30b.*

1. What two changes does `--autosquash` make to a `fixup!` commit in the todo
   list?
2. Does `rebase.autosquash true` affect a plain `git rebase` with no `-i`?
3. How does GitHub merge a pull request with "Squash and merge", according to
   its reference page?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** It moves the commit under its target and changes `pick` to `fixup` (or
`squash`) (Demo 30b, Try it 1).

**2.** No. The setting reaches `rebase -i`; from Git 2.44 an explicit
`--autosquash` also works without `-i` (Demo 30b, Try it 3).

**3.** By the fast-forward option, so no merge commit is added (Demo 30b,
Part 3).

</details>

---

## Part 1 — Two Publishing Sources

**Documentation-based.** Source: Configuring a publishing source for your
GitHub Pages site, GitHub Docs, stored copy retrieved 2026-11-15,
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

The page says you can "publish your site when changes are pushed to a specific
branch, or you can write a GitHub Actions workflow". For the branch method:
"The source branch can be any branch in your repository", and the folder is
either "the root of the repository (`/`)" or "a `/docs` folder on the source
branch". For the other, you open the repository's **Settings**, choose
**Pages**, and under "Build and deployment" select **GitHub Actions** as the
source. The page also says: "GitHub Pages does not associate a specific
workflow to the GitHub Pages settings."

Two consequences follow from those sentences, as reasoning and not as quotation:
a branch named `gh-pages` is a convention, not a requirement (the page allows
any branch); and the source setting, not the workflow file, decides what Pages
serves.

### A reported mismatch

Source: the discussion "Is this meant to be used in conjunction with "Deploy
from a branch"?" in the `JamesIves/github-pages-deploy-action` repository,
stored copy retrieved this session, started 2023-11-19, marked answered.

The asker used the "Github Actions" Pages source with a workflow that built
with npm and deployed `dist` using `JamesIves/github-pages-deploy-action@v4`.
Per the discussion, the action succeeded and updated the `gh-pages` branch, but
the URL returned 404 and Pages showed the site as not deployed. The reply
marked as the answer (2024-02-01) says the action "is supposed to be used with
the "Deploy from a branch" setting". The action's maintainer had written:
"All you need to do is move files to a specific branch designated in your repo
settings."

What this shows, in my words: a successful run of an action that commits to a
branch says nothing about whether Pages is set to serve that branch. When the
site is missing, read the Pages source setting before the workflow log.

**Unchecked:** that this is the most common cause of a green deploy with no site
(the original said so; one discussion cannot show it), and the action's own
README text on source settings, which I did not read.

---

## Part 2 — Publishing Through Actions

**Documentation-based.** Sources, stored copies retrieved this session:

- Using custom workflows with GitHub Pages, GitHub Docs (2026-10-30),
  https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
- `actions/upload-pages-artifact` README (2026-10-27),
  https://github.com/actions/upload-pages-artifact
- `actions/deploy-pages` README (2026-10-28),
  https://github.com/actions/deploy-pages

What they say, quoted:

- upload: "A composite action for packaging and uploading an artifact that can
  be deployed to GitHub Pages." Its `path` input is required with default
  `_site/`; `name` defaults to `github-pages`; `retention-days` defaults to `1`.
- deploy: "This action is used to deploy Actions artifacts to GitHub Pages."
- permissions, from the deploy README's example: `pages: write` ("to deploy to
  Pages") and `id-token: write` ("to verify the deployment originates from an
  appropriate source"). The docs page: "The job must have a minimum of
  `pages: write` and `id-token: write` permissions."
- why both: "The pages permission relates to the `GITHUB_TOKEN` by giving it the
  permissions to create pages deployments" and "The id-token permission is
  necessary to request the OIDC JWT token."
- environment: "The deployment should target the `github-pages` environment."
  (A different name is allowed but the README does not recommend it.) The deploy
  step's output is `page_url`, "The URL of the deployed Pages site".

A workflow in the shape those pages show:

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: ["main"]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist/
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

`path: dist/` is a placeholder for whatever folder your build writes. The
`@v3` and `@v4` tags are the ones the two READMEs' examples use; I did not
check which versions are current, and the `contents: read`/`actions/checkout`
lines are my addition, not quoted. This workflow was not run on GitHub.

No branch is written to in this flow: the build output travels as an artifact
and the deploy job publishes it (reasoning from the two READMEs; the Pages
settings must have **GitHub Actions** as the source, Part 1).

**Unchecked:** the job-level permissions placement above against a current
example, the branch-protection behaviour of the OIDC token (the deploy README
mentions a branch claim; I did not read the paragraph in full), and whether the
default `github-pages` environment needs creating by hand.

---

## Part 3 — Publish the Build Output, Not the Source

A site needs its `index.html` where Pages starts looking: the root of the
published folder. A repository holding `src/`, `package.json` and a build step
does not have that at its root. The thing you publish is the folder the build
writes, whatever your tool names it. I did not read any bundler's documentation
this session, so the usual folder names (`build/`, `dist/`) are unchecked here;
check your tool.

Limits, quoted from the `upload-pages-artifact` README: the artifact must be
"named `github-pages`", must "not contain any symbolic or hard links" and
"contain only files and directories". "The officially supported maximum size
limit is 1GB", and larger tarballs often exceed "the maximum deployment timeout
of 10 minutes". It also notes "an unofficial absolute maximum size limit of
10GB". The custom-workflows page, for the artifact: a gzip archive containing a
single tar file under 10GB with no symbolic or hard links (that is the fetch
summary's wording, not a verbatim quote).

The Git side of the same idea is the branch source: the branch holds only the
built files. Try it 1 builds one.

### Command introduction — `git worktree add --orphan`

```bash
NAME
  git worktree add --orphan -- a new worktree on a new branch with no commits
  and no history

SYNTAX
  git worktree add --orphan -b <new-branch> <path>

OPTIONS
  --orphan       The new branch starts empty, with no parent commit.
  -b <branch>    The name of the new branch.

WHY
  A deploy branch should hold the built site and nothing else, and it has no
  reason to share history with the source. Your main working directory
  stays on its own branch while you fill the other one.

PRECONDITION
  A repository with at least one commit. The branch name must not exist yet.

SCENARIOS
  Publishing to a `gh-pages` branch; keeping generated documentation apart
  from the code that produces it.

WHAT IT DOES
  Creates the directory, registers it as a worktree (Demo 30a) and checks
  out an empty branch there. The first commit you make on it has no parent.
```

I did not read the `git worktree` page's text for `--orphan` this session (Demo
30a read other parts of it); what the option does is shown by the replay, not
quoted. Git 2.42 or newer is needed; the series version, 2.56.1, has it
(replayed).

> **Try it 1 — a `gh-pages` branch that holds only the built files** · about 7
> minutes
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in `try-it/app` with
> a source folder and a `build/` folder; paste it again, even from inside
> `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main app
> cd app
> git config user.name tryit && git config user.email tryit@lab.local
> mkdir src build
> echo "console.log(1)" > src/main.js && echo "{}" > package.json
> echo "<h1>hello</h1>" > build/index.html
> git add -A && git commit -q -m "source and build output"
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git branch --format='%(refname:short)'
> # main
> git ls-files
> # build/index.html
> # package.json
> # src/main.js
> ```
>
> **Task 1 — an empty branch in a second folder**
>
> ```bash
> git worktree add -q --orphan -b gh-pages ../site
> git -C ../site branch --show-current
> # gh-pages
> git -C ../site ls-files | wc -l | tr -d ' '
> # 0
> ```
>
> *Shows:* `../site` is on a new branch, `gh-pages`, with nothing in it: not
> a copy of `main`.
>
> **Task 2 — publish the build output**
>
> ```bash
> cp -r build/. ../site/
> touch ../site/.nojekyll
> git -C ../site add -A
> git -C ../site commit -q -m "deploy build output"
> git ls-tree -r --name-only gh-pages
> # .nojekyll
> # index.html
> git ls-tree -r --name-only main
> # build/index.html
> # package.json
> # src/main.js
> ```
>
> *Shows:* the branch holds the site at its root: `index.html` is at the top,
> not under `build/`. `main` still holds the source. (The empty `.nojekyll`
> file is explained below.)
>
> **Task 3 — the two branches share no history**
>
> ```bash
> git merge-base main gh-pages || echo "no common ancestor"
> # no common ancestor
> git log --format=%s gh-pages
> # deploy build output
> ```
>
> *Shows:* `gh-pages` is an ordinary branch with a history of its own, which is
> all that "publishing from a branch" asks of it.
>
> **Task 4 — a second deploy is another commit**
>
> ```bash
> echo "<h1>hello again</h1>" > build/index.html
> cp -r build/. ../site/
> git -C ../site add -A
> git -C ../site commit -q -m "deploy build output (2)"
> git log --format=%s gh-pages
> # deploy build output (2)
> # deploy build output
> git diff --name-only
> # build/index.html
> ```
>
> *Shows:* each deploy is a commit on that branch. Nothing here changed `main`,
> so the edit to `build/index.html` there is still uncommitted.
>
> *End of Try it 1. Tasks run in order. To clean up:
> `cd ../../.. && rm -rf src/try-it`.*

About `.nojekyll`: the publishing-source page says CI workflows that publish to
the `gh-pages` branch "typically include a `.nojekyll` file", and a search-result
excerpt of an older GitHub help page says adding a `.nojekyll` file to the
root of the source branch "will bypass the Jekyll build process and deploy the
content directly". I did not read either page in full or test the effect on
Pages. **Unchecked:** exactly when the file is needed.

---

## Part 4 — Custom Domains

**Documentation-based.** Source: Managing a custom domain for your GitHub Pages
site, GitHub Docs, stored copy retrieved 2026-11-12,
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

On the `CNAME` file, the page says, for a branch source, that saving the domain
"will create a commit that adds a `CNAME` file directly to the root of your
source branch", and, for a custom workflow: "no `CNAME` file is created, and any
existing `CNAME` file is ignored and is not required."

So after moving from a branch to Actions, a `CNAME` file left behind does
nothing, and the domain is set in the Pages settings. (Reasoning from the two
sentences, not a quotation.)

On DNS, quoted: a subdomain's `CNAME` record "should always point to
`<user>.github.io` or `<organization>.github.io`, excluding the repository
name". For an apex domain you "add all of the `A` and `AAAA` records from the
table", or "add only the `ALIAS`/`ANAME` record" (the page's two options). The
page's tables of addresses are not copied here: take them from the page.

### A docs inconsistency, and what was confirmed

The original claimed two GitHub pages disagreed and that GitHub confirmed the
fix. What I read: issue `github/docs#36593`, "Contradictory information
regarding CNAME and GitHub Pages and Actions", opened 2025-03-03 and now
closed, with two linked pull requests. It quotes one page as saying "If you are
publishing from a custom GitHub Actions workflow, any CNAME file is ignored and
is not required" and another as "no CNAME file is created, so you need to create
one manually". A commenter, `subatoi`, replied on 2025-03-04: "the first article
is correct, and the second one needs to be updated". I did not establish that
person's role at GitHub, so the original's "GitHub staff member" is not
repeated.

What I could check on the current pages: the custom-domain page above carries
the corrected wording. **Unchecked:** the current text of the troubleshooting
page, where the other wording was; an excerpt of it that I saw covers only the
branch case.

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# A deploy branch (Try it 1; replayed)
# ─────────────────────────────────────────────────────
git worktree add -q --orphan -b gh-pages ../site   # empty branch + folder
cp -r build/. ../site/                             # the site at the root
git -C ../site add -A && git -C ../site commit -m "deploy"
git ls-tree -r --name-only gh-pages                # what the branch holds
git merge-base main gh-pages || echo "no common ancestor"
git worktree remove ../site                        # when you are done

# ─────────────────────────────────────────────────────
# Settings (not replayable; on GitHub)
# ─────────────────────────────────────────────────────
# Settings -> Pages -> Build and deployment -> Source:
#   "Deploy from a branch" (pick branch and / or /docs)
#   "GitHub Actions"       (no branch picker; a workflow deploys)
# Settings -> Pages -> Custom domain
```

---

## What You Learned

- ✅ Named the two Pages publishing sources and what each one needs (Part 1)
- ✅ Read a reported case of a deploy action that succeeded while the site
  stayed unpublished, and what the discussion's answer was (Part 1)
- ✅ Listed the permissions `deploy-pages` needs and, from the READMEs, why
  (Part 2)
- ✅ Built a deploy branch that holds only the built site and shares no history
  with `main` (Try it 1)
- ✅ Told the `CNAME` behaviour of the two sources apart, and the DNS records for
  a subdomain and an apex domain (Part 4)

---

## Key Takeaways

1. **The Pages source setting decides what is served.** The settings do not associate a workflow with Pages; a branch you commit to is served only if the source is that branch.
2. **A green run of a branch-publishing action does not show the site is live.** In the one reported case the branch updated and the site was "not deployed" because the source was "GitHub Actions".
3. **`gh-pages` is just a branch.** It holds the built files at its root and has its own history (Try it 1).
4. **Publish the folder the build writes, not the repository.** The site's `index.html` must be at the published root (Try it 1, Break-Fix 1).
5. **The deploy job needs `pages: write` and `id-token: write`.** `pages` lets the token create a deployment; `id-token` lets it request the OIDC token (deploy-pages README).
6. **Size limits.** 1 GB officially supported, a 10-minute deployment timeout, an unofficial 10 GB ceiling (upload-pages-artifact README).
7. **`CNAME` files and sources.** A branch source gets one committed for you; an Actions workflow gets none and ignores any that exists (custom-domain page, 2026-11-12).
8. **DNS records.** Subdomain: `CNAME` to `<user>.github.io`. Apex: `A`/`AAAA`, or `ALIAS`/`ANAME`.

---

## Quick Commands Reference

| Command or setting | Description |
|---|---|
| `git worktree add -q --orphan -b gh-pages ../site` | An empty branch in a new folder |
| `git ls-tree -r --name-only gh-pages` | The files a branch holds |
| `git merge-base main gh-pages` | Prints nothing (and fails) when no history is shared |
| Settings → Pages → Source | Branch and folder, or GitHub Actions |
| `permissions: pages: write` | Create a Pages deployment |
| `permissions: id-token: write` | Request the OIDC token |
| `actions/upload-pages-artifact` | Package a folder as the `github-pages` artifact |
| `actions/deploy-pages` | Deploy that artifact |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A branch-publishing action succeeds and updates the branch, but the site 404s and Pages says "not deployed" | One reported cause: the Pages source is "GitHub Actions" | Check Settings → Pages; set "Deploy from a branch" and pick that branch (Part 1) |
| The site shows a directory listing of source files, or no page | The branch holds the repository rather than the built site, so there is no `index.html` at its root | Publish the contents of the build folder (Break-Fix 1) |
| `deploy-pages` is refused for missing permissions | The deploy job lacks `pages: write` or `id-token: write` | Add both to that job (Part 2) |
| The custom domain stops working after moving to Actions | The domain was held in a `CNAME` file on the branch; the Actions source ignores that file | Set the domain in Settings → Pages (Part 4) |
| A large site fails to deploy | Past the supported size or the 10-minute timeout | Reduce the output; the README says 1 GB is the supported limit (Part 3) |

---

## Break-Fix Scenario

Scenario 1 is replayed on Git. Scenarios 2 and 3 are on GitHub, so you reason
from the quoted pages; their answers say what the pages state and nothing more.

The setup builds a repository like Try it 1's, with a source folder and a
build folder.

```bash
mkdir -p ~/git-mastery-labs/31-github-pages-hosting/src
cd ~/git-mastery-labs/31-github-pages-hosting/src
mkdir break-fix
cd break-fix
git init -q -b main app
cd app
git config user.name demoit
git config user.email demoit@lab.local
mkdir src build
echo "console.log(1)" > src/main.js
echo "{}" > package.json
echo "<h1>hello</h1>" > build/index.html
export GIT_AUTHOR_DATE="2024-12-01T09:00:00+0000"
export GIT_COMMITTER_DATE="2024-12-01T09:00:00+0000"
git add -A
git commit -q -m "source and build output"
git ls-files
# build/index.html
# package.json
# src/main.js
```

**Scenario 1 — the whole repository goes to the branch**

A teammate copies the source and the build folder into the deploy folder and
commits it:

```bash
git worktree add -q --orphan -b gh-pages ../site
cp -r src package.json build ../site/
git -C ../site add -A
git -C ../site commit -q -m "deploy"
git ls-tree -r --name-only gh-pages
```

Before you read on: will a visitor find a home page at the root of this branch?

**Scenario 2 — green run, no site** (documentation-based)

A team's workflow uses a branch-publishing action. Every run is green and
`gh-pages` has fresh commits, but the URL has returned 404 for weeks.

**Scenario 3 — custom domain gone after a move** (documentation-based)

A team moves from a `gh-pages` branch to the `upload-pages-artifact` and
`deploy-pages` workflow. Afterwards their custom domain no longer works, though
the old `CNAME` file is still in the repository.

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Scenario 1: no.**

```bash
git worktree add -q --orphan -b gh-pages ../site
cp -r src package.json build ../site/
git -C ../site add -A
git -C ../site commit -q -m "deploy"
git ls-tree -r --name-only gh-pages
# build/index.html
# package.json
# src/main.js
```

```bash
git ls-tree --name-only gh-pages | grep -c '^index.html$' || true
# 0
```

The branch has `build/index.html`, one level down. The root has no
`index.html` (the `grep -c` count is 0). Fix: replace the branch's contents with
the contents of the build folder.

```bash
git -C ../site rm -q -r src package.json build
cp -r build/. ../site/
git -C ../site add -A
git -C ../site commit -q -m "deploy build output only"
git ls-tree -r --name-only gh-pages
# index.html
```

Now `index.html` is at the root. What Pages shows for a branch with no root
`index.html` I did not read.

**Scenario 2: look at the Pages source.**

The reported case in Part 1 had exactly this shape: the source was "GitHub
Actions" while the action committed to a branch, and switching the source to
"Deploy from a branch" with `gh-pages` fixed it. I cannot tell from here that
it is your cause; it is the first setting to check.

**Scenario 3: set the domain in the Pages settings.**

The page says that with a custom workflow "no `CNAME` file is created, and any
existing `CNAME` file is ignored and is not required", so the leftover file
cannot be what supplies the domain. Enter the domain under Settings → Pages →
Custom domain. Whether anything else, such as DNS, changed in the move is not
something these pages tell you.

</details>

```bash
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
```

---

## Interview Prep

**Q1. A deploy action that commits to `gh-pages` succeeds on every run but the site is missing. Where do you look first?**
At the repository's Pages source setting. In the reported case (Part 1) the source was "GitHub Actions" while the action committed to a branch, and the site showed "not deployed". The run's success says only that the commit happened.

**Q2. What permissions does the `deploy-pages` job need, and what does each do?**
`pages: write`, which lets the `GITHUB_TOKEN` create Pages deployments, and `id-token: write`, which lets the job request the OIDC token (deploy-pages README, Part 2).

**Q3. Why publish the build folder and not the repository?**
The site needs an `index.html` at the published root and static files; a repository has source and tooling. In Try it 1 the `gh-pages` branch held `index.html` at its root, while `main` kept `build/index.html` one level down.

**Q4. After moving from a branch to Actions, must the `CNAME` file be kept up to date?**
No. The custom-domain page says that with a custom workflow no `CNAME` file is created and any existing one "is ignored and is not required"; the domain is set in the Pages settings (Part 4).

**Q5. How is a `gh-pages` branch different from any other branch?**
It is not. The publishing-source page allows "any branch"; `gh-pages` is the name external deploy tools commit to. In Try it 1 it was created empty, shared no history with `main`, and `git merge-base` found no common ancestor.

---

## What's Next

**This is the last demo of the series.** The Section 7 milestone (Demos 26–31)
is next: `00g-section-7-milestone.md`.

---

## References

| Topic | Resource |
|---|---|
| Configuring a publishing source (quoted in Part 1) | https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site |
| Using custom workflows with GitHub Pages (quoted in Part 2) | https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages |
| `actions/upload-pages-artifact` (quoted in Parts 2 and 3) | https://github.com/actions/upload-pages-artifact |
| `actions/deploy-pages` (quoted in Part 2) | https://github.com/actions/deploy-pages |
| Managing a custom domain (quoted in Part 4) | https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site |
| Troubleshooting custom domains (excerpt only) | https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages |
| The reported mismatch (Part 1) | https://github.com/JamesIves/github-pages-deploy-action/discussions/1476 |
| The docs issue on `CNAME` wording (Part 4) | https://github.com/github/docs/issues/36593 |
| `git worktree` | https://git-scm.com/docs/git-worktree |

The `git worktree` page is listed as a place to look. Its `--orphan` text was not
read this session.

---

## Appendix — Anki Cards

**31-github-pages-hosting-anki.csv:**

```
#deck:git-mastery-labs::Section 7 - Scenarios & Team Patterns::31-github-pages-hosting
#separator:Comma
#columns:Front,Back,Tags
"A branch-publishing deploy action succeeds and updates gh-pages but the site 404s and Pages says not deployed. What setting should you check first?","The Pages source. In the reported discussion it was set to GitHub Actions while the action committed to a branch; Deploy from a branch fixed it.","demo31 pages source-mismatch"
"Which permissions does the deploy-pages job need?","pages: write and id-token: write. pages lets the GITHUB_TOKEN create a Pages deployment; id-token lets the job request the OIDC token.","demo31 pages permissions"
"Is gh-pages a special branch name?","No. The publishing-source page allows any branch; gh-pages is the name external deploy tools commit to. It is an ordinary branch.","demo31 pages gh-pages"
"What does git worktree add --orphan -b gh-pages ../site create?","A new worktree on a new branch with no commits and no history, so its first commit has no parent and git merge-base with main finds no common ancestor.","demo31 worktree orphan"
"What must be at the root of the published folder or branch?","The site itself, with index.html at the top. Copy the contents of the build folder, not the folder or the repository.","demo31 pages build-output"
"What size limits does the upload-pages-artifact README give?","1 GB officially supported, a 10-minute deployment timeout that larger tarballs often exceed, and an unofficial maximum of 10 GB.","demo31 pages size-limits"
"How does a CNAME file behave under a branch source versus a custom GitHub Actions workflow?","Branch: saving the domain commits a CNAME file to the source branch root. Workflow: no CNAME file is created and any existing one is ignored and not required.","demo31 pages cname"
"Which DNS records point a subdomain and an apex domain at Pages?","Subdomain: a CNAME record to <user>.github.io (no repository name). Apex: A and AAAA records, or an ALIAS or ANAME record.","demo31 pages dns"
```

---

## Appendix — Quiz

**31-github-pages-hosting-quiz.md:**

````markdown
# Quiz — Demo 31: GitHub Pages & Hosting

> One correct answer per question unless stated otherwise.
> Target: 80% or above (7 of 8) before the Section 7 milestone.

---

**Q1.** A branch-publishing action succeeds and updates `gh-pages`, but the site 404s. What is the first setting to check?

- A) The repository's visibility
- B) The Pages source
- C) The workflow's `runs-on` value
- D) The branch's commit message

<details>
<summary>Answer</summary>

**B** — in the reported case the source was "GitHub Actions" (Part 1).

</details>

---

**Q2.** Which pair of permissions does the `deploy-pages` job need at minimum?

- A) `contents: write` and `pages: read`
- B) `pages: write` and `contents: write`
- C) `id-token: read` and `pages: read`
- D) `pages: write` and `id-token: write`

<details>
<summary>Answer</summary>

**D** — per the custom-workflows page and the deploy-pages README (Part 2).

</details>

---

**Q3.** What is special about the name `gh-pages`?

- A) Nothing: it is an ordinary branch that deploy tools commonly use
- B) Pages only serves a branch with that name
- C) Git protects it from deletion
- D) It must be created with `--orphan`

<details>
<summary>Answer</summary>

**A** — the page allows any branch (Part 1, Try it 1).

</details>

---

**Q4.** After `git worktree add -q --orphan -b gh-pages ../site`, what does `git ls-files` list inside `../site`?

- A) Everything on `main`
- B) Only the files in `build/`
- C) Nothing
- D) Only `package.json`

<details>
<summary>Answer</summary>

**C** — the branch starts empty (Try it 1, Task 1).

</details>

---

**Q5.** `git merge-base main gh-pages` finds no common ancestor. Why?

- A) The branches were deleted
- B) `gh-pages` was created without a parent commit, so it has its own history
- C) `main` is protected
- D) `merge-base` only works on tags

<details>
<summary>Answer</summary>

**B** — an orphan branch's first commit has no parent (Try it 1, Task 3).

</details>

---

**Q6.** A teammate commits `src/`, `package.json` and `build/` into `gh-pages`. What is wrong?

- A) Nothing, Pages looks inside `build/`
- B) The branch name is invalid
- C) There is no `index.html` at the branch root
- D) Branches cannot hold folders

<details>
<summary>Answer</summary>

**C** — `build/index.html` is one level down; publish the folder's contents (Break-Fix 1).

</details>

---

**Q7.** What does the custom-domain page say about `CNAME` files under a custom GitHub Actions workflow?

- A) A `CNAME` file must be created by hand
- B) A `CNAME` file is committed automatically
- C) The file is required and must be uppercase
- D) No file is created, and an existing one is ignored and not required

<details>
<summary>Answer</summary>

**D** — quoted in Part 4 (stored copy retrieved 2026-11-12).

</details>

---

**Q8.** Which DNS record points a subdomain at Pages?

- A) A `CNAME` record to `<user>.github.io`
- B) An `A` record to the repository name
- C) An `MX` record
- D) A `CNAME` record to `<user>.github.io/<repository>`

<details>
<summary>Answer</summary>

**A** — "excluding the repository name" (Part 4).

</details>

---

Score guide:

| Score | Action |
|---|---|
| 8/8 | Import the Anki cards and continue to the Section 7 milestone |
| 7 | Review the wrong answer, then proceed |
| 5–6 | Re-read the relevant section, retry those questions |
| Below 5 | Re-read this demo and redo Try it 1 before proceeding |
````