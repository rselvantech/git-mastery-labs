# Demo 01 — What is Git & GitHub

## Overview

Before writing a single Git command you need to answer two questions clearly:
**what problem does Git solve** and **what is GitHub adding on top of Git?**
Skip this and every subsequent error message fights two learning curves
simultaneously — "what does this command mean?" and "am I even using the
right tool?"

**How to use the labs.** Parts 6–10 are hands-on on your own machine.
Parts 6, 8 and 9 change your machine (install Git, set your global
configuration); each says so where it happens. The **Try it** blocks in
Parts 7–10 are optional, independent practice: each runs in a throwaway
repository inside a `try-it` folder under `src/`, and only writes to that repository's
own config, so your global configuration is never changed by them.

The pasted blocks contain `#` comment lines. Bash accepts them. In zsh (the
macOS default) an interactive `#` is not a comment until you run `setopt
interactive_comments` once; without it, a pasted comment line prints a
"command not found" error and a trailing comment is passed to its command as
arguments.

**What this demo covers:**

- The exact problem Git was built to solve — and why manual versioning fails
- What Git is, how it stores data, and why it needs no internet
- What a content-addressed object database is — the core mental model
- Key terms: repository, local repo, remote repo, and related concepts
- What GitHub adds on top of Git — and every major alternative
- Terminal recommendation for Windows — Git Bash vs WSL2
- Installing Git: full steps for Debian / Ubuntu (three paths) and
  Fedora / RHEL, pointers for macOS and Windows
- Creating your first repository: working directory vs `.git/`, and how
  Git finds a repository
- Configuring Git identity, and the system / global / local scopes with
  their precedence and case-sensitivity rules
- Essential settings: `init.defaultBranch`, `core.editor`, `core.pager`,
  `core.autocrlf`
- GitHub email: primary vs secondary, connected addresses, commit linking
  and privacy
- Verifying a complete, working Git setup
- Spaced recall practice (3 questions from memory — no peeking)

> **Checkpoint note:** This demo has two halves. Parts 1–4 are concepts —
> what Git and GitHub are and how Git stores data. Parts 5–10 are
> hands-on — terminal, install, first repository, configuration, and the
> GitHub email. A checkpoint after
> Part 4 marks a natural place to stop and resume.

> **Roadmap:** this series starts with how Git stores data, so Demos
> 02–05 build a repository by hand with low-level commands before you use
> the everyday ones. `git add` is taught in Demo 04 and `git commit` in
> Demo 05; Demo 03 uses each once, only to produce something to inspect.
> The daily workflow starts in Demo 06, and every earlier demo is what
> makes its commands make sense.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| OS | macOS, Linux, or Windows | — |
| Terminal | See Terminal section below before proceeding | — |
| Admin rights | Needed to install Git | — |
| Git version | 2.56.1 or newer is the minimum for the whole series — this demo installs Git in Part 6 | `git --version` (after Part 6) |
| No prior Git knowledge | This demo starts from zero | — |

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| Version Control | Why tracking file history matters in every project |
| Git | What it is, how it stores data, why it needs no internet |
| Content-addressed storage | How Git identifies every object by its content hash |
| Repository terms | local repo, remote repo, bare repo, working tree, index |
| GitHub | What it adds on top of Git |
| Git vs GitHub | Why they are completely separate things |
| SHA-1 | The hashing system that powers Git's object storage |
| First repository | Working directory vs `.git/`; how Git finds a repository |
| git config | How Git knows who you are on every commit |
| Config scopes | system / global / local — precedence, real-world use, case rules |
| Essential settings | `init.defaultBranch`, `core.editor`, `core.pager`, `core.autocrlf` |
| GitHub email | Why the commit email decides whether GitHub links a commit to you |

---

## Directory Structure

```
01-git-github-introduction/
├── README.md                             # this file
├── 01-git-github-introduction-anki.csv   # Anki flashcard deck
├── 01-git-github-introduction-quiz.md    # standalone quiz
└── src/
    ├── break-fix-gitconfig               # temporary: Break-Fix throwaway config only
    ├── build-tmp/                        # temporary: Part 6 path c source build only
    └── try-it/                           # Try-it lab (created when run)
```

```
# .gitignore entries for this demo
src/break-fix-gitconfig
src/build-tmp/
src/try-it/
```

Everything the labs create goes under `src/`. The throwaway config file exists only
while you run the Break-Fix and is deleted at the end of its steps.
`src/try-it/` is recreated by each Try it and removed by its clean-up line.
The Ubuntu source build (Part 6, path c) uses `src/build-tmp/`, and its last
step deletes it. The demo has no scripts or config files of its own.

---

## Spaced Recall

*This is Demo 01 — no previous demo. Come back and answer these three
questions from memory before starting Demo 02. Write them down. No peeking.*

1. What is the difference between Git and GitHub — one sentence each.
2. Name the four object types Git stores internally.
3. You run `git commit` and get an error about missing identity.
   What two config values are required and what is the exact command
   to set each one?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** Git is a distributed version control system that runs locally on your machine and tracks the full history of your files with no internet required. GitHub is a cloud-based hosting service for Git repositories that adds collaboration features like pull requests, branch protection, and CI/CD pipelines.

**2.** blob (file contents), tree (directory listing), commit (project snapshot), annotated tag (named release pointer).

**3.** `user.name` and `user.email`. Commands:
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

</details>

---

## Part 1 — The Problem Git Solves

### Manual versioning — the failure everyone hits

Before Git, developers saved versions of their work like this:

```
project/
├── report.docx
├── report_v1.docx
├── report_v2_FINAL.docx
├── report_v2_FINAL_reviewed.docx
└── report_ACTUALLY_FINAL_USE_THIS.docx
```

This breaks in four specific ways:

```
1. STORAGE WASTE
   Every copy duplicates the full file even if only one line changed.

2. NO CONTEXT
   You cannot see what changed between v1 and v2, or why.
   The filename tells you nothing.

3. NO COLLABORATION
   Two people editing the same file → manual merging.
   "Who changed what and when?" becomes impossible to answer.

4. NO SAFETY NET
   Delete the wrong version → gone permanently.
   No way back to a known working state.
```

### What Git replaced

Before Git, teams used centralized version control systems like SVN
and CVS. The critical difference:

```
CENTRALIZED (SVN / CVS)                 DISTRIBUTED (Git)
──────────────────────────────────────  ──────────────────────────────────────
One central server holds all history.   Every developer holds the full history
Developers check out files to work.     on their own machine.

If the server goes down:                If the server goes down:
  → nobody can commit                     → everyone keeps working
  → nobody can access history             → full history available locally

Speed: every action hits the network    Speed: most actions are local disk
```

---

## Part 2 — What is Git?

### The definition

Git is a **distributed version control system (DVCS)**.

Plain English:

```
VERSION CONTROL  →  Git tracks every change to every file in a folder.
                    You can see the full history at any time.
                    You can travel back to any previous state.

DISTRIBUTED      →  Every developer has a complete copy of the entire
                    history on their local machine.
                    No server or internet required to commit or browse
                    history.
```

### How Git stores data — the mental model

Git is not a file-diff tool. It is a **content-addressed object database** —
a key-value store where every object is identified by the SHA-1 hash of its
contents.

```
KEY   = SHA-1 hash (40 hexadecimal characters)
        Generated from the contents of the object
        Same content always → same hash
        Different content → different hash

VALUE = Compressed contents of the object

Example:
  Key:   22f46444d223ec55b7677c6dd212b155fe2a7661
  Value: (zlib-compressed) "Hello, git\n"  (the text plus a trailing newline)
```

Every file version, every directory listing, every commit — stored as an
object in this database inside the `.git` folder. No external server needed.

### The four object types

```
┌────────────────────────────────────────────────────────────────┐
│  GIT OBJECT TYPES                                              │
│                                                                │
│  BLOB          →  A file (any file, any content type)          │
│  TREE          →  A directory listing (contains blobs/trees)   │
│  COMMIT        →  A snapshot of the project + metadata         │
│  ANNOTATED TAG →  A named, permanent pointer to a commit       │
│                   (used for releases and versioning)           │
└────────────────────────────────────────────────────────────────┘
```

Demos 02–05 build blobs, trees, and commits by hand; annotated tags
follow in Demo 21a. Demo 02 (Part 3)
explains why Git stores objects instead of files and shows the structure of
each type.

### Content-addressed object database

This is the most important mental model in Git. Everything else follows
from it.

A **content-addressed store** means objects are identified and located by
their content — not by a filename or a location. Git computes a SHA-1
hash of an object's contents and uses that hash as both the identifier and
the storage key.

```
Traditional file storage:           Content-addressed storage (Git):
────────────────────────────        ────────────────────────────────────
Location determines identity.       Content determines identity.
"The file is at /src/app.js"        "The file with hash 8ab686..."
Move it → same content,             Move or rename it → same hash,
  different path, different name      same identity, no duplication

Consequence:                        Consequence:
  Two files with same content         Two files with same content
  are stored twice                    share ONE stored object — automatic
                                      deduplication, zero extra cost
```

Practical implications you will see throughout this series:

```
→ git add skips files whose size and timestamps still match the index
  entry (Demo 04), and an identical object that already exists is never
  written a second time
→ Renaming a file costs nothing in Git — the blob hash does not change
→ History is tamper-evident — changing any object changes its hash,
  which breaks the chain of references pointing to it
→ git reflog and recovery work because objects persist until a gc prunes
  them (two weeks for an unreferenced object, Demo 03)
```

Git's objects are stored as files in `.git/objects/`, named by their hash.
Four types exist: blob (file), tree (directory), commit (snapshot),
annotated tag (named release pointer). Introduced structurally in Demo 02;
blobs and trees are built by hand there, commits in Demo 05, and annotated
tags in Demo 21a.

### What Git does NOT need

```
✗ Internet connection  — everything works locally
✗ A server             — your laptop is the server
✗ GitHub               — Git was created in 2005; GitHub, built on top
                          of Git, did not launch until 2008
✗ Any external service — Git is entirely self-contained
```

### A brief history

Linus Torvalds created Git in **April 2005** after the Linux kernel
project lost access to BitKeeper. He wrote the first working version
in about ten days, by his own account. Design goals: speed, data
integrity, distributed non-linear workflows. It is now the dominant
version control system.

---

## Part 3 — Key Repository Terms

These terms appear constantly. Understand them now before they appear
mid-demo without explanation.

```
┌─────────────────────────────────────────────────────────────────────┐
│  REPOSITORY (repo)                                                  │
│  The database where Git stores all versions of all files.           │
│  Physically: the hidden .git/ folder inside your project.           │
│  "Initialize a repo" = run git init, which creates .git/            │
│                                                                     │
│  LOCAL REPOSITORY                                                   │
│  The repo on your own machine.                                      │
│  You commit to it, branch in it, view history from it —             │
│  all without any network connection.                                │
│                                                                     │
│  REMOTE REPOSITORY                                                  │
│  A copy of the repo hosted somewhere else — GitHub, GitLab,         │
│  a colleague's machine, a server.                                   │
│  You push your local commits to it. Others pull from it.            │
│  "origin" is the conventional name for your primary remote.         │
│                                                                     │
│  WORKING TREE (working directory)                                   │
│  The actual files you see and edit on disk — outside .git/          │
│  Git tracks changes between the working tree and the repository.    │
│                                                                     │
│  INDEX (staging area)                                               │
│  A list, kept in .git/index, of what goes into the next commit.     │
│  It sits between the working tree and the repository. Demo 02       │
│  (Part 4) explains the three areas; Demo 04 teaches the index.      │
│                                                                     │
│  CLONE                                                              │
│  A full copy of a remote repository, downloaded to your machine.    │
│  Includes the entire history of every branch (kept as remote-       │
│  tracking branches, plus one local branch) and all objects.         │
│  git clone creates both the local repo and the working tree.        │
│                                                                     │
│  BARE REPOSITORY                                                    │
│  A repo with no working tree — just the .git/ contents.             │
│  Used on servers (hosting servers typically store bare repos).      │
│  You never edit files directly in a bare repo.                      │
│  Created with: git init --bare                                      │
└─────────────────────────────────────────────────────────────────────┘
```

Relationship between them:

```
Your machine (local)              github.com (remote)
─────────────────────             ───────────────────
working tree                      bare repository
    │  ▲                               │  ▲
    ▼  │                               ▼  │
local repository  ── push ──►  remote repository
                  ◄── pull ──
```

---

## Part 4 — What is GitHub?

GitHub is a **cloud-based hosting service for Git repositories**.
It is not Git. It uses Git.

```
┌──────────────────────────────────────────────────────────────────┐
│  WHAT GITHUB ADDS ON TOP OF GIT                                  │
│                                                                  │
│  Remote storage    →  Your repo in the cloud, accessible         │
│                       from any machine, acts as backup           │
│                                                                  │
│  Collaboration     →  Multiple developers push and pull          │
│                       to the same remote repository              │
│                                                                  │
│  Pull Requests     →  Propose, discuss, review, and approve      │
│                       changes before merging to main             │
│                                                                  │
│  GitHub Actions    →  CI/CD pipelines triggered by push/PR       │
│                                                                  │
│  Branch protection →  Require reviews and passing tests          │
│                       before a branch can be merged              │
│                                                                  │
│  Secret scanning   →  Alert if credentials are accidentally      │
│  + Dependabot         committed or dependencies have CVEs        │
└──────────────────────────────────────────────────────────────────┘
```

### GitHub alternatives

| Platform | Common use case |
|---|---|
| **GitHub** (Microsoft) | Open source + enterprise — most widely used |
| **GitLab** | Strong built-in CI/CD, self-hosted option |
| **Bitbucket** (Atlassian) | Jira-integrated shops |
| **Azure DevOps** (Microsoft) | Enterprise Microsoft/Azure environments |
| **Gitea** | Lightweight, fully open source self-hosted |

This series uses GitHub. All Git concepts apply identically on every platform.

### Git vs GitHub — full comparison

```
┌──────────────────────┬─────────────────────────┬───────────────────────────┐
│ Feature              │ Git                     │ GitHub                    │
├──────────────────────┼─────────────────────────┼───────────────────────────┤
│ What it is           │ VCS software            │ Cloud hosting service     │
│ Created              │ Linus Torvalds, 2005    │ Founded 2008, owned by MS │
│ Where it lives       │ Your local machine      │ github.com                │
│ Internet required?   │ No                      │ Yes (for remote ops)      │
│ Free?                │ Yes, always             │ Free tier + paid plans    │
│ Open source?         │ Yes — GPL-2.0           │ No — proprietary          │
│ Pull Requests?       │ No                      │ Yes                       │
│ CI/CD pipelines?     │ No                      │ Yes — GitHub Actions      │
│ Works without GitHub?│ Yes — completely        │ N/A — needs Git first     │
└──────────────────────┴─────────────────────────┴───────────────────────────┘

KEY INSIGHT:
  Git is the engine. GitHub is the garage.
  You can drive without the garage.
  The garage makes it much easier to park, share, and service the car.
```

> **Checkpoint:** Parts 1–4 cover the concepts — you can stop here and
> resume at Part 5 without losing anything. Parts 5–10 are hands-on:
> terminal, install, first repository, configuration, and the GitHub email.

---

## Part 5 — Terminal Setup (Windows)

> Skip this section if you are on macOS or Linux.

### Git Bash vs WSL2 — professional comparison

| Dimension | Git Bash | WSL2 |
|---|---|---|
| What it is | Minimal bash port bundled with Git for Windows | Full Linux kernel running inside Windows |
| Installation | Bundled with Git installer — zero extra steps | Requires one-time WSL2 setup |
| Linux tooling | Partial — core utils only, some missing | Complete — full `apt` ecosystem |
| Performance | Slower on I/O-heavy operations | Near-native Linux speed |
| Docker integration | Separate Docker Desktop install needed | Native Docker Engine inside WSL2 |
| VS Code integration | Works — opens Windows-side files | VS Code Remote-WSL — best experience |
| kubectl, helm, aws cli | Installable but can behave differently | Install natively — behaves exactly as Linux docs describe |
| File storage | Windows filesystem (C:\) | Linux filesystem (`/home/`) — faster Git operations |
| Recommended for | Occasional Git-only tasks | DevOps, Kubernetes, Terraform, Docker — any serious tooling |

### Recommendation

**Use WSL2.** For DevOps work — Git, Docker, Kubernetes, Terraform,
AWS CLI — WSL2 is the right choice. Every tool behaves exactly as the
Linux documentation describes. No translation layer, no path quirks,
no missing utilities.

The recommended setup is repos in the WSL2 Ubuntu filesystem, with
VS Code connected through Remote-WSL.

```bash
# Recommended setup:
# Repos live at:     /home/yourname/  (WSL2 Ubuntu filesystem)
# VS Code connects:  Remote-WSL extension → "Open Folder in WSL"
# Terminal:          WSL2 Ubuntu terminal (or Windows Terminal → Ubuntu tab)
```

> **Windows Terminal** (free, from Microsoft Store) is the recommended
> terminal app on Windows. It runs WSL2, PowerShell, and CMD in tabs.
> Much better experience than the default Ubuntu window.

---

## Part 6 — Installing Git

**Minimum version for this series: Git 2.56.1.** The outputs in this
series come from Git 2.56.1; an older Git can word some
messages differently, and where a later demo depends on a version it says
so at that spot. A newer Git is fine. Git ships a new release every few
months, so check https://git-scm.com/downloads for the current one.

This part gives full, step-by-step installs for the two Linux families
(Debian / Ubuntu, including WSL2, and Fedora / RHEL), and short pointers
for macOS and Windows. Every install path ends the same way: run
`git --version` and compare the result with 2.56.1.

Which section do you need?

```
Where are you working?
  │
  ├─ Ubuntu / Debian, or WSL2 on Windows (recommended on Windows) ─► below
  ├─ Fedora / RHEL ─────────────────────────────────────────────► below
  ├─ macOS ─────────────────────────────────────────────────────► pointer
  └─ Windows with Git Bash only (no WSL2) ──────────────────────► pointer
```

### Linux — Debian / Ubuntu (including WSL2)

Three ways to get Git here. They are listed in order of effort, and you
stop at the first one that gives you **2.56.1 or newer**:

```
 a) apt-cache policy git
      Candidate >= 2.56.1 ? ── yes ─► sudo apt install git ─► done
      │ no
      ▼
 b) add the PPA, then apt-cache policy git
      Candidate >= 2.56.1 ? ── yes ─► sudo apt install git ─► done
      │ no
      ▼
    remove the PPA again
      │
      ▼
 c) build 2.56.1 from source (always works) ──────────────► done
```

On 30 December 2026 the numbers were as below (read from Launchpad's
package pages for Ubuntu and for the git-core PPA; see References). They go
out of date, so run the commands in each path rather than trusting this
table:

| Ubuntu release | `apt install git` (path a) | git-core PPA (path b) |
|---|---|---|
| 24.04 LTS | 2.43.0 | 2.56.1 |
| 26.04 LTS | 2.53.0 | 2.56.1 |

On both releases path a is too old and path b reaches 2.56.1, so expect to
finish at path b. Path c is the fallback for a machine where the PPA does
not offer 2.56.1: an Ubuntu release the PPA does not build for, or the
days after a new Git release before the PPA catches up. You still check a
first because that is how you learn it on any machine, including one that
is newer than this table.

#### Path a — the distribution package

- **What it is:** the `git` package in Ubuntu's own repository. `apt`
  installs it and updates it together with the system.
- **Version you get:** the version Ubuntu froze when the release shipped,
  plus security fixes — not the newest Git.
- **Limits:** often below 2.56.1. Ubuntu 24.04 ships 2.43.0, which words
  several messages differently from the outputs in this series.

**Steps — check before you install:**

```bash
sudo apt update
apt-cache policy git
# Look at the "Candidate:" line: that is the version apt would install.
```

If `Candidate:` is 2.56.1 or newer:

```bash
sudo apt install -y git
```

**Check the version:**

```bash
git --version
# git version 2.56.1  (or newer)
```

**Next:** 2.56.1 or newer — done, go to Part 7. Anything lower — do not
install it; go to path b.

#### Path b — the git-core PPA

- **What it is:** a **Personal Package Archive** is an `apt` repository
  that a project hosts on Launchpad, Ubuntu's hosting site. The Git
  maintainers publish newer Git builds in `ppa:git-core/ppa`. Adding it
  gives `apt` a second source to read, and it also imports the archive's
  signing key so `apt` can check the packages. Because that key is trusted
  for this archive, add a PPA only from a source you trust.
- **Version you get:** whatever the PPA has built for your Ubuntu release —
  usually newer than path a, but not always the very latest Git.
- **Limits:** the PPA is built after each upstream release, so right after
  a new Git release it can still offer the previous one. When both sources
  offer the package, `apt` picks the higher version. Adding a PPA also
  changes your `apt` sources — files under `/etc/apt/` that are outside
  this repository — so you undo it if it does not help.

> `[UNVERIFIED]` The commands below were not replayed on a clean machine:
> the environment this demo was checked in cannot reach Launchpad. The
> versions in the table were read from Launchpad's pages on 30 December 2026.

**Steps — add it, then check before you install:**

```bash
sudo add-apt-repository -y ppa:git-core/ppa
sudo apt update
apt-cache policy git
# "Candidate:" now shows the best version from either source.
```

If `Candidate:` is 2.56.1 or newer:

```bash
sudo apt install -y git
```

If it is lower, take the PPA back out before moving on:

```bash
sudo add-apt-repository -y --remove ppa:git-core/ppa
sudo apt update
```

**Check the version:**

```bash
git --version
# git version 2.56.1  (or newer)
```

**Next:** 2.56.1 or newer — done, go to Part 7. Otherwise remove the PPA
as shown above and go to path c.

#### Path c — build from source

- **What it is:** you download the official source tarball for the exact
  version, compile it, and install it under `/usr/local`. It is the
  fallback that always works.
- **Version you get:** exactly the one you download — here 2.56.1.
- **Limits:** it takes a few minutes, needs build packages, and `apt` does
  not manage it: updating it later means repeating the build. It sits next
  to any `apt` copy, which stays untouched. The build runs in a temporary
  folder, `src/build-tmp/`, inside this demo's `src/` folder (run the steps
  from this demo's folder). `make` stops almost at once when the path of the
  source folder contains spaces, so step 2 checks for that first.
  Step 1 downloads about 88 MB and uses about 262 MB of disk on a fresh
  Ubuntu 24.04.

> **Why `NO_RUST=YesPlease`:** since Git 2.55.0 the build includes optional
> Rust parts by default (the 2.55.0 release notes: "Rust support is enabled by
> default (but still allows opting out)"), and building them needs Cargo,
> which the step 1 packages do not install. Without `NO_RUST=YesPlease` the
> build stops with `cargo: not found`. If you see that, check that both
> `make` lines carry it.

**Steps:**

```bash
# 1. Build tools and libraries (curl and xz-utils fetch and unpack the source)
#    (warnings from other apt sources, such as a missing signing key, come
#     from those sources and do not stop this install)
sudo apt update
sudo apt install -y build-essential gettext libcurl4-openssl-dev \
  libssl-dev libexpat1-dev zlib1g-dev curl xz-utils

# 2. Download and unpack the 2.56.1 source into src/build-tmp, inside this
#    demo's folder (run from the demo folder). make cannot build in a path
#    with spaces, so the first line stops here if yours has any; in that
#    case use  BUILD=$(mktemp -d)  in place of the BUILD= line below.
case $PWD in *" "*) echo "path has spaces: use BUILD=\$(mktemp -d)" ;; esac
BUILD=$PWD/src/build-tmp
mkdir -p "$BUILD" && cd "$BUILD"
curl -LO \
  https://mirrors.edge.kernel.org/pub/software/scm/git/git-2.56.1.tar.xz
tar -xf git-2.56.1.tar.xz && cd git-2.56.1

# 3. Build and install under /usr/local
#    (NO_TCLTK skips gitk and git-gui; NO_RUST skips the optional Rust
#     parts, which need cargo)
make prefix=/usr/local NO_TCLTK=YesPlease NO_RUST=YesPlease all -j"$(nproc)"
sudo make prefix=/usr/local NO_TCLTK=YesPlease NO_RUST=YesPlease install

# 4. Clean up: the tarball and the source tree are no longer needed
#    (cd out first, because you cannot delete the folder you are standing in)
cd ~ && rm -rf "$BUILD"
```

**Check the version:**

```bash
hash -r
git --version
# git version 2.56.1
which -a git
# /usr/local/bin/git must come first; the apt copy follows (it can appear
# twice, as /usr/bin/git and /bin/git)
```

If `git --version` still prints the old version, your shell found the `apt`
copy first: make sure `/usr/local/bin` comes before `/usr/bin` in your
`PATH`.

The build leaves two things outside this folder, both on purpose: Git
itself, under `/usr/local`, and the build packages from step 1, which `apt`
keeps. No Git setting is changed. To remove this Git later, delete what the
install put there — the Git programs and folders under `/usr/local`, the
shell completion and the translation files — and then make the shell forget
the old path with `hash -r`:

```bash
sudo rm -f /usr/local/bin/git /usr/local/bin/git-cvsserver \
  /usr/local/bin/git-receive-pack /usr/local/bin/git-shell \
  /usr/local/bin/git-upload-archive /usr/local/bin/git-upload-pack \
  /usr/local/bin/scalar
sudo rm -rf /usr/local/libexec/git-core /usr/local/share/git-core \
  /usr/local/share/gitweb /usr/local/share/perl5/Git \
  /usr/local/share/perl5/Git.pm /usr/local/share/perl5/FromCPAN
sudo rm -f /usr/local/share/bash-completion/completions/git
sudo find /usr/local/share/locale -name git.mo -delete
hash -r
find /usr/local -type f
# (prints nothing once everything the install added is gone; empty
#  folders may remain)
```

**Next:** go to Part 7.

### Linux — Fedora / RHEL

Fedora and RHEL have one `git` package in the distribution repository, so
there is no PPA step: you check the version, then install it or build from
source.

- **What it is:** the `git` package from the distribution, installed with
  `dnf`.
- **Version you get:** Fedora tracks upstream closely — Fedora 43 carried
  2.56.1 when this demo was written (November 2026). RHEL freezes a version
  for the life of the release; RHEL 10's was older (a 2.46.x build in the
  sample looked at), so expect to need the source build there.
  `[UNVERIFIED]`
- **Limits:** the version depends on your release; always check it.

**Steps — check before you install:**

```bash
dnf info git
# Look at the "Version" line of the available package.
```

If it is 2.56.1 or newer:

```bash
sudo dnf install -y git
```

If it is lower, build from source: follow Path c in the Debian / Ubuntu
section, replacing the `apt` line in step 1 with the `dnf` packages that
provide the same tools:

```bash
sudo dnf install -y gcc make gettext libcurl-devel openssl-devel \
  expat-devel zlib-devel perl tar xz
```

**Check the version:**

```bash
git --version
# git version 2.56.1  (or newer)
```

**Next:** go to Part 7.

### macOS

No steps here: the official instructions are at
https://git-scm.com/download/mac. Homebrew (`brew install git`) carried
2.56.1 when this demo was written (November 2026); the Git that Apple's
developer tools provide is usually older. `[UNVERIFIED]` Whatever route you use, finish with `git --version` and
compare it with 2.56.1.

### Windows (Git Bash only — if not using WSL2)

No steps here: download the installer from https://git-scm.com/download/win
and open Git Bash from the Start menu. Git for Windows 2.56.1
(`v2.56.1.windows.1`) was released on 10 November 2026 (checked on
6 December 2026), so the installer gives you the series version; finish
with `git --version` to confirm. WSL2 with the Ubuntu steps above remains
the recommended route (see Part 5).

> **Do not rely on a plain `apt install git` for this series.** On Ubuntu
> 24.04 it installs 2.43.0. Always run `apt-cache policy git` first.

---

## Part 7 — Your First Repository

You have Git installed. Before you configure it, make one repository so
that the configuration steps in Parts 8–10 have something real to act on.
In Part 3 you met the terms **working directory** and **repository**; here
you create both.

```
 mkdir try-it          an ordinary, empty folder
     │
     ▼
 cd try-it
     │
     ▼
 git init              creates .git/ inside it
     │
     ▼
 ┌──────────────────────────────────────────────────────┐
 │ try-it/          (the working directory: your files) │
 │   └── .git/      (the repository: Git's database)    │
 └──────────────────────────────────────────────────────┘
     │
     ▼
 create a file         notes.txt appears in the working directory only
     │
     ▼
 git status            "No commits yet" + notes.txt listed as untracked
```

`git init` is introduced in full in Demo 02 (Part 5, Command
Introductions), and the `.git/` folder gets a file-by-file tour in Demo 02
(Part 2, "The .git Folder"). `git status` is introduced in Demo 03 and
taken further in Demo 06. Here you use each once, to look at what they
produce.

### What you must know about a first repository

1. **The working directory is not the repository.** The folder you edit
   files in is the working directory; the repository is the hidden `.git/`
   folder inside it (the box in Part 3). Delete `.git/` and the folder is
   an ordinary folder again — the history is gone with it. Between the two
   sits the index, a list of what goes into the next commit (Part 3); Demo
   02 (Part 4) explains how the three areas fit together.
2. **Most Git commands work only inside a repository, and Git finds it by
   walking up.** When you run a command, Git looks for `.git/` in the
   current folder, then in the parent, then its parent, upward until it
   finds one or reaches the top of the file system (by default it does not
   cross into another file system). The first one it finds is the
   repository for that command. This is why `git status` works from a
   subfolder. A few commands need no repository: `git --version`,
   `git init`, and `git config --global`.
3. **Outside any repository you get this error:**
   `fatal: not a git repository (or any of the parent directories): .git`.
   It means "no `.git/` here or above", usually that you are in the wrong
   folder. It is not a broken installation.
4. **Do not run `git init` in your home folder.** Every project below it
   would then belong to one giant repository, and `git status` would list
   everything. **Do not run it inside another repository either:** a
   repository inside a repository (a nested one) confuses both, because
   Git's walk up stops at the inner `.git/`.
5. **The first branch needs a name.** `git init -b main` names it
   explicitly. A plain `git init` uses the `init.defaultBranch` setting —
   and if that is unset, Git 2.56.1 starts the branch as `master` and
   prints a hint:

   ```
   hint: Using 'master' as the name for the initial branch. ...
   hint: call:
   hint:     git config --global init.defaultBranch <name>
   ```

   Setting it once is a global setting — Part 9 sets it.
6. **A commit needs an identity.** Git writes your name and email into
   every commit, so the first `git commit` fails until they are set. That
   is the reason for Part 8, which comes next.

> **Try it 1 — your first repository** · about 4 minutes
>
> A new folder named `try-it`, inside this demo's `src/` folder. Nothing is
> installed and no Git setting is changed. Where the output shows
> `/home/you/src/try-it`, yours shows the real path. Long output lines are
> wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It removes an earlier `try-it` so you can repeat the
> lab from the start.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> rm -rf src/try-it
> ```
>
> **Task 1 — a folder is not a repository yet**
>
> ```bash
> mkdir -p src/try-it && cd src/try-it
> ls -A
> # (prints nothing: the folder is empty)
> env GIT_CEILING_DIRECTORIES="$PWD/.." git status
> # fatal: not a git repository (or any of the parent directories): .git
> ```
>
> *Shows:* a new folder has no `.git/`, so Git refuses to work.
> `GIT_CEILING_DIRECTORIES` tells Git not to look in the folders above
> `try-it`. Without it, a repository around your labs folder (for example a
> clone of this course) would be found by the walk up and reported instead
> of the error: that walk up is exactly what Task 4 shows.
>
> **Task 2 — `git init` creates the repository**
>
> ```bash
> git init -b main
> # Initialized empty Git repository in /home/you/src/try-it/.git/
> ls -A
> # .git
> cat .git/HEAD
> # ref: refs/heads/main
> git status
> # On branch main
> #
> # No commits yet
> #
> # nothing to commit (create/copy files and use "git add" to track)
> ```
>
> *Shows:* the only change is the new `.git/` folder. `.git/HEAD` names the
> first branch, `main`, because of `-b main`. `git status` now works and says
> there are no commits yet.
>
> **Task 3 — a new file is in the working directory only**
>
> ```bash
> echo "hello" > notes.txt
> git status
> # On branch main
> #
> # No commits yet
> #
> # Untracked files:
> #   (use "git add <file>..." to include in what will be committed)
> #         notes.txt
> #
> # nothing added to commit but untracked files present (use "git add" to
> # track)
> ```
>
> *Shows:* Git sees the file but is not tracking it: "untracked" means it is
> in the working directory and in no commit. Demo 04 explains how `git add`
> makes a file tracked.
>
> **Task 4 — Git finds the repository from a subfolder**
>
> ```bash
> mkdir sub && cd sub
> ls -A
> # (prints nothing: there is no .git here)
> git status | head -n 1
> # On branch main
> cd ..
> ```
>
> *Shows:* the folder `sub` has no `.git/`, yet Git works: it walked up one
> level and found the repository in `try-it`.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** a folder becomes a repository only when `.git/` exists,
> and `git init` makes nothing else. From any subfolder Git walks up and
> uses the first `.git/` it finds, so the repository is a property of the
> folder tree, not of the folder you are standing in.

---

## Part 8 — Configuring Git: Identity and Scopes

This part has four steps, in this order: **why** Git needs your identity
and **where** configuration lives (theory), the `git config` **command**
and setting your identity, **precedence** between the places configuration
can live, and a **case-sensitivity** gotcha.

### Why Git needs your identity

Every commit records who made it. Your name and email are stored inside
the commit object itself — permanently, as part of the data the commit's
hash is computed from (Demo 05 builds a commit by hand). Git has nowhere
else to get them from, so a first commit without an identity fails:

```
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'root@vm.(none)')
```

The last line shows the machine's own guess (here `root@vm.(none)`), so it
differs on your machine. Some machines can build a usable-looking guess
from your username and hostname, and then Git commits with a warning
instead of stopping — an address like that links to no one (Part 10).
Either way: set your identity on purpose, once.

### The three configuration scopes

Git reads settings from three files. Which file a setting is written to
decides **how far it reaches**:

```
┌────────┬───────────────────────────┬─────────────────────────────────┐
│ Scope  │ File location             │ Applies to                      │
├────────┼───────────────────────────┼─────────────────────────────────┤
│ system │ /etc/gitconfig            │ All users on this machine       │
│ global │ ~/.gitconfig              │ All repos for your user         │
│ local  │ .git/config (inside repo) │ This repository only            │
└────────┴───────────────────────────┴─────────────────────────────────┘
```

```
   widest reach                                              narrowest reach
        │                                                          │
        ▼                                                          ▼
 ┌─────────────┐        ┌─────────────┐        ┌─────────────────────────┐
 │   system    │        │   global    │        │          local          │
 │ every user  │  ───►  │ your user,  │  ───►  │ one repository,         │
 │ on the box  │        │ all repos   │        │ its own .git/config     │
 └─────────────┘        └─────────────┘        └─────────────────────────┘
```

Two location notes. On a Linux machine where Git came from `apt` or `dnf`,
the system file is `/etc/gitconfig`; a Git built from source with
`prefix=/usr/local` (Part 6, path c) reads `/usr/local/etc/gitconfig`
instead. If that file does not exist, `git config --list --system` says
`fatal: unable to read config file '/usr/local/etc/gitconfig': No such file or
directory`; that only means nobody has written a system setting. And if `~/.gitconfig` does not exist but `~/.config/git/config`
does, Git writes global settings to that second file. You do not need to
remember either: `git config --list --show-origin` (below) names the file
every value comes from.

### Command introduction — `git config`

```
NAME
  git config — read and write Git configuration values

SYNTAX
  git config <key>                     print the effective value of a key
  git config --global <key> <value>    set a key for your user (all repos)
  git config --local <key> <value>     set a key for the current repo only
  git config --system <key> <value>    set a key for every user on the machine
  git config --list                    print every active key=value pair
  git config --list --show-origin      also show each value's source file
  git config --global --unset <key>    remove a key from your global config

OPTIONS
  --global        write to ~/.gitconfig (your user, all repos)
  --local         write to .git/config (this repo only); the default when
                  writing, but only valid inside a repository
  --system        write to /etc/gitconfig (all users; usually needs sudo)
  --list          print all active values; add a scope flag to list only
                  that file
  --show-origin   print the source file next to each value
  --unset         remove a key from the chosen scope's file

WHY
  Git stamps every commit with your name and email, and reads behavior
  settings — default branch, editor, pager, line endings — from configuration. Set each
  value once, at the right scope, and every later demo just works.

PRECONDITION
  # Requires: a repository for --local. Outside one, Git fails with
  #   "fatal: --local can only be used inside a git repository" (or
  #   "fatal: not in a git directory" for a write with no scope flag).
  # --system needs permission to write /etc/gitconfig.

SCENARIOS
  Real life: writing your name on your desk plate once, instead of on
  every page you sign.
  Set your identity once with --global. Override the email for a single
  client repo with --local. Find out where a value is coming from with
  --list --show-origin. Enforce a machine-wide policy (for example
  a line-ending setting on a shared build server) with --system.

WHAT IT DOES
  Reads or edits plain-text config files; the scope flag chooses which
  file. Reading with no scope flag returns the effective value — local
  overrides global, global overrides system (precedence is explained
  below). Writing inside a repository with no scope flag writes to
  .git/config. Never touches objects or history.
```

### Set your global identity

Name and email go in the **global** scope: set once, used by every
repository you create or clone. Use the email you will connect to GitHub
(Part 10 explains which one).

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Read them back:

```bash
git config user.name
# Your Name
git config user.email
# your@email.com
```

The settings in Part 9 (default branch, editor) are also global and are set
there. To undo any of them: `git config --global --unset <key>`.

### Precedence — which value wins

When the same key is set in more than one scope, Git uses the most specific
one. Read the ladder from the top:

```
 ┌────────────────────────────────────────────────────┐
 │ 1. local   .git/config      checked first  → WINS  │
 ├────────────────────────────────────────────────────┤
 │ 2. global  ~/.gitconfig                            │
 ├────────────────────────────────────────────────────┤
 │ 3. system  /etc/gitconfig   checked last   → loses │
 └────────────────────────────────────────────────────┘
 A key that is set nowhere has no value (some keys have a built-in default).
```

What each scope is for in real life:

```
SYSTEM — set by a company IT/ops team on managed machines
  git config --system core.autocrlf false
  → Enforced for all users on a shared build server.
  (core.autocrlf is explained in Part 9; here it is only an example of a
  machine-wide policy.) You rarely touch this as a developer.

GLOBAL — your personal identity and preferences
  git config --global user.name "Your Name"
  git config --global user.email "your@email.com"
  git config --global core.editor "code --wait"
  → Set once. Applies to every repo you ever create or clone.

LOCAL — per-project overrides
  git config --local user.email "work@company.com"
  → Override your personal email just for one client project.
  → Common when you contribute to open source using a personal email
    but use a company email at work. Same machine, different repos,
    different identities.
```

A concrete example:

```bash
# Illustration only: you do not need to run this
# ~/.gitconfig (global):
#   user.email = personal@gmail.com

# Inside ~/work-project/.git/config (local):
#   user.email = you@company.com

cd ~/work-project
git config user.email
# → you@company.com   (local overrides global)

cd ~/personal-project
git config user.email
# → personal@gmail.com  (no local override, global applies)
```

When a value is not what you expect, ask Git where it came from:

```bash
git config --list --show-origin
# file:/home/you/.gitconfig     user.name=Your Name
# file:/home/you/.gitconfig     user.email=your@email.com
# file:.git/config              user.email=you@company.com
```

When a key appears twice, the later line in that list wins — which is why
the local file's value is the one you get.

### Case-sensitivity gotcha

Not every part of a configuration name is case-sensitive. A name has up to
three parts: `section.subsection.variable` — for example
`branch.main.remote` has section `branch`, subsection `main`, variable
`remote`. The rules:

| Part | Case-sensitive? | Example |
|---|---|---|
| Section name | No | `user.name` and `USER.name` are the same key |
| Variable name | No | `user.email` and `user.Email` are the same key |
| Subsection name (the middle part) | **Yes** | `branch.main.remote` and `branch.Main.remote` are two different keys |
| Value | Mostly yes | `init.defaultBranch Production` is not `production` |
| Command-line flag | Yes | `--global` works, `--Global` is an error |

Two more things follow from this. `git config --list` prints section and
variable names in lowercase, whatever you typed (the file keeps your
capitals). And a typo in a subsection name does not fail — it quietly
creates a second, unrelated key. The Break-Fix at the end of this demo runs
into the first three rows, and Try it 2 shows each one safely.

> **Try it 2 — `git config`: local beats global, and case rules** · about 4 minutes
>
> A new, empty repository, and its own `.git/config`. Everything you write
> goes there with `--local`; your global configuration is only read, never
> changed. It assumes you set your global name and email in Part 8.
> Where a value is your own (your email, your home folder), the output below
> uses `you@example.com` and `/home/you`.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git config --global user.email
> # you@example.com
> git config --local user.email; echo $?
> # 1
> ```
>
> **Task 1 — a local value overrides the global one**
>
> ```bash
> git config user.email
> # you@example.com
> git config --local user.email work@example.com
> git config user.email
> # work@example.com
> git config --list --show-origin | grep user.email
> # file:/home/you/.gitconfig   user.email=you@example.com
> # file:.git/config   user.email=work@example.com
> ```
>
> *Shows:* with no scope flag, Git prints the effective value: the most
> specific scope that sets the key. `--show-origin` lists both values and the
> file each comes from (`grep` keeps only the `user.email` lines); your path
> to `.gitconfig` will differ.
>
> **Task 2 — remove the local value**
>
> ```bash
> git config --local --unset user.email
> git config user.email
> # you@example.com
> ```
>
> *Shows:* once the local value is gone, the global one shows through again.
>
> **Task 3 — the typos from the Break-Fix, safely**
>
> ```bash
> git config --Global user.name "Test User" 2>&1 | head -n 1
> # error: unknown option `Global'
> git config --local user.Email test@example.com
> git config --local --list | grep -i email
> # user.email=test@example.com
> grep -i email .git/config
> #     Email = test@example.com
> ```
>
> *Shows:* an unknown flag is refused and changes nothing. A capital in a key
> name is accepted: the list prints the key in lowercase, while the file
> keeps the case you typed. This changes only the throwaway repository.
>
> **Task 4 — a subsection name is case-sensitive**
>
> ```bash
> git config --local branch.Main.remote origin
> git config --get branch.main.remote; echo $?
> # 1
> git config --get branch.Main.remote
> # origin
> ```
>
> *Shows:* `branch.Main.remote` and `branch.main.remote` are different keys:
> the lowercase one has no value (exit status 1), the capitalized one does.
> A typo in the middle part is not an error, it is a second key.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** one key can hold different values in different scopes,
> and Git reports the most specific one; the other values are still there,
> and `--show-origin` finds them. Section and variable names forgive
> capitals, but subsection names and values do not, so a typo there makes a
> second key and no error.

---

## Part 9 — Essential Settings

Identity (Part 8) is the first thing Git needs. Four more settings are worth
knowing before your first real project; you set three of them now and leave
the fourth at its default. For each one: what it is, the command, and what
happens if you skip it.

### 1. `init.defaultBranch` — the name of the first branch

When you run `git init`, Git creates the first branch. This setting is the
name it gets. Without the setting, Git 2.56.1 names it `master` and prints
the hint from Part 7. Set it to `main`, which is also GitHub's default:

```bash
git config --global init.defaultBranch main
```

It only affects repositories you create **afterwards**. `git init -b <name>`
overrides it for one repository.

### 2. `core.editor` — the editor Git opens for messages

When you run `git commit` without `-m`, Git opens a text editor so you can
type the commit message. This setting chooses that editor:

```bash
git config --global core.editor "nano"          # in the terminal, easiest
git config --global core.editor "code --wait"   # VS Code
```

`--wait` matters for editors that open in their own window, such as VS
Code. It makes Git wait until you close the file. Without it, Git carries on
at once, finds the message empty and stops with `Aborting commit due to
empty commit message.` Terminal editors such as `nano` and `vim` wait on
their own.

If you set nothing, you may land in `vi` by surprise. To leave it without
saving, press `Esc`, type `:q!` and press Enter.

### 3. `core.autocrlf` — line endings

Every line of a text file ends with an invisible marker. Windows uses two
characters (CR and LF, written **CRLF**); Linux and macOS use one (**LF**).
When a Windows machine and a Linux machine share a project, the same file
can arrive with different endings, and Git then shows every line as changed.

`core.autocrlf` fixes that: it makes Git store **LF** in the repository
whatever your machine uses.

- **Linux, macOS, WSL2:** set it to `input`.
- **Windows with Git Bash:** set it to `true`.
- `false` is Git's default: Git changes nothing.

| Value | On `git add` (working tree → repository) | On checkout (repository → working tree) | Typical use |
|---|---|---|---|
| `true` | CRLF → LF | LF → CRLF | Windows with Git Bash |
| `input` | CRLF → LF | no change | Linux, macOS, WSL2 |
| `false` | no conversion | no conversion | Git's default; you manage endings yourself |

The goal of `true` and `input` is the same: the repository always stores
LF. Under WSL2 your files live in a Linux file system, so `input` is the
usual choice; `true` is for working in Windows itself. The Git for Windows
installer asks about this and may already have set it for you at the
system scope — a global value, set below, then overrides it 

To see the effect, `git ls-files --eol` shows two columns for each added
file: `i/` is the ending Git **stored**, and `w/` is the ending of the file
**in your folder**. Try it 3 shows it.

### 4. `core.pager` — how long output is shown

When output is longer than one screen (for example `git log` or `git diff`)
and Git is printing to a terminal, it shows it through a **pager** so you
can scroll. The default pager is `less`: arrow keys scroll, `q` quits. If a
Git command seems "stuck" showing text, you are most likely inside the
pager: press `q`.

You can leave this setting alone. Two ways to switch the pager off:

```bash
git --no-pager log                    # for one command only (before the subcommand)
git config --global core.pager ""     # for good: an empty value means no pager
```

To go back to the default, remove the setting:

```bash
git config --global --unset core.pager
```

**Which pager does Git pick?** The first of these that is set wins:

```
 1. GIT_PAGER      environment variable        ← checked first
 2. core.pager     Git configuration
 3. PAGER          environment variable
 4. less           built-in default            ← used if nothing above is set
```

`git var GIT_PAGER` prints the pager Git will use. Two ways to turn paging
off:

```bash
# For one command: --no-pager goes BEFORE the subcommand
git --no-pager log

# For good: an empty value means "no pager"
git config --global core.pager ""
# `git config --global --list` then shows:  core.pager=
```

An empty `core.pager` is often set on purpose — to avoid the pager in
scripts or when piping Git's output to another command. With the empty
value, `git var GIT_PAGER` prints `cat`: Git passes the output straight
through. 

### Set the essentials

```bash
git config --global init.defaultBranch main
git config --global core.editor "nano"          # or "code --wait"
git config --global core.autocrlf input         # Linux, macOS, WSL2
# Windows with Git Bash:
#   git config --global core.autocrlf true
```

These are written to `~/.gitconfig` and are meant to stay: every later demo
relies on them. `core.pager` is not in the list: the default suits most people.

> **Try it 3 — editor, pager and line endings** · about 3 minutes
>
> A new, empty repository. Everything is written to its own `.git/config`
> with `--local`, so your global configuration is not changed. Task 2 runs
> `git add`, which stages a file and is taught in Demo 04; it is used here
> only so that `git ls-files --eol` has something to show. `git ls-files`
> is introduced in Demo 02; its `--eol` option is not taught there. Long
> output lines are wrapped.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> ```
>
> **Task 1 — set the editor and the pager, read them back**
>
> ```bash
> git config --local core.editor nano
> git config core.editor
> # nano
> git config --local core.pager cat
> git config core.pager
> # cat
> ```
>
> *Shows:* a setting is a name and a value. You write it once and read it
> back with the same name. Both are stored in this repository's
> `.git/config` only.
>
> **Task 2 — `core.autocrlf` on a file with CRLF line endings**
>
> ```bash
> printf 'one\r\ntwo\r\n' > a.txt; cp a.txt b.txt; cp a.txt c.txt
> git config --local core.autocrlf true;  git add a.txt
> git config --local core.autocrlf input; git add b.txt
> # warning: in the working copy of 'b.txt', CRLF will be replaced by LF the
> # next time Git touches it
> git config --local core.autocrlf false; git add c.txt
> git ls-files --eol
> # i/lf    w/crlf  attr/                 a.txt
> # i/lf    w/crlf  attr/                 b.txt
> # i/crlf  w/crlf  attr/                 c.txt
> ```
>
> *Shows:* all three files are CRLF in your folder (`w/crlf`). With `true`
> and `input` Git stored LF (`i/lf`); with `false` it stored the CRLF as it
> was (`i/crlf`). The warning only says that, with `input`, Git may rewrite
> that file's endings the next time it touches it.
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** a Git setting is a name and a value that you write with
> `git config` and read back the same way. `core.autocrlf` changes what Git
> stores (`i/`) without changing the file you edit (`w/`).

---

## Part 10 — GitHub Email: Primary, Secondary and Commit Linking

Everything in this part is about one idea: **GitHub knows your commits only
through the email address in them.** Git itself does not care which address
you use; GitHub does, because it uses the address to decide whose commit it
is.

> **Documentation-based.** GitHub cannot be run from a lab, so this part
> describes what GitHub's own pages say. It was checked against three GitHub
> Docs pages, read on 6 December 2026: *Troubleshooting missing
> contributions*, *Blocking command line pushes that expose your personal
> email address* and the *Email addresses reference* (all linked under
> References). A statement those pages do not make is marked *not checked*.
> The Git commands in the Try it unit at the end are run for real.

### What "linking" means

Every commit carries an author email (Part 8). When a commit reaches GitHub,
GitHub compares that email with the emails **connected to GitHub accounts**:

```
 commit author email
         │
         ▼
 matches an email connected to a GitHub account?
    │                                   │
   yes                                  no
    │                                   │
    ▼                                   ▼
 commit is LINKED to that account    commit shows only the name text
  · avatar and profile link           · no avatar, no profile link
  · can count on the contribution     · does not count on anyone's
    graph                               contribution graph
```

Your GitHub account can have several emails, and each one is either
**primary** or **secondary**:

| | Primary email | Secondary email |
|---|---|---|
| How many | exactly one *(not checked)* | as many as you add |
| Used for | GitHub's own messages to you (notifications, password reset), by default *(not checked)* | extra addresses, e.g. a work address, an old address |
| Links commits? | **yes** | **yes** — if it is connected to the account |

So the primary/secondary distinction is not what links commits. What counts
is whether the address is **connected to your account**. Add it under
**Settings → Emails**. An address that older commits carry can be connected
later, and GitHub then links those commits; the missing-contributions page
describes the steps. *Not checked:* the pages read do not say whether
linking also depends on verifying the address, so verify every address you
rely on.

### What goes wrong, and what you see

- **Commits show no avatar and no profile link.** The email in the commit
  is not connected to your account — a typo, an old address, or a
  placeholder. Settings → Emails is the first place to look; changing the
  commit is not the fix. To see which address a commit really carries, add
  `.patch` to the end of the commit's URL on GitHub: the `From:` line shows
  it.
- **A generic address cannot link.** An address such as
  `jane@computer.local` (the kind Git may guess from your username and
  hostname, Part 8) belongs to no account, so no one can ever connect it.
- **Contributions are missing from your graph.** Even a correctly linked
  commit counts on the contribution graph only under GitHub's rules: it was
  made in the repository's default branch (or `gh-pages`), the repository is
  a standalone repository and not a fork, and it can take up to 24 hours to
  show. GitHub's documentation has the current list.

### Keeping your address private

A commit's author email is public to anyone who can read the repository,
and it stays in the history. GitHub offers a private alternative: a
**noreply address** of the form `ID+username@users.noreply.github.com`.
Copy yours from **Settings → Emails** — the ID is a number GitHub assigns
— and use it as your `user.email`. Commits made with it link to your
account without publishing your real address.

That form belongs to accounts created after 18 July 2017. An older account
may have a `username@users.noreply.github.com` address instead (the Email
addresses reference lists both forms). Changing your GitHub username stops
commits made with the older form from linking to you.

Two switches on that page change how this behaves:

- **Keep my email addresses private** — GitHub uses your noreply address
  for commits you make in the browser (web-based operations).
- **Block command line pushes that expose my email** — GitHub rejects a
  push when the latest commit's author email is one you keep private. The
  rejection carries the error code GH007 *(not checked: the pages read do
  not show the code)*; the cure is to set `user.email` to your noreply
  address (or an address you have made public), then make the commit
  again. Check GitHub's documentation for the exact message.

### Old commits keep their old email

The email is stored inside each commit (Part 8). Changing `user.email`
later only affects commits you make **after** the change; commits that
already exist keep the old address, and so do their links on GitHub. Choose
the address before your first commit, not after. If you remove an address
from your account, commits made with it stop counting toward your
contribution graph; adding the same address again restores them.

### Setting it

```bash
# Use an address that is connected to your GitHub account,
# or your noreply address from Settings → Emails.
git config --global user.email "your@email.com"

# One project that must use a different address (e.g. work), inside it:
git config --local user.email "you@company.com"
# Add that address to GitHub as well, so its commits link too.
```

> **Try it 4 — the email lives in the commit** · about 3 minutes
>
> A new, empty repository. The identity is set only for this repository, as
> in the other Try-it labs, and the commits are empty (`--allow-empty`), so
> there is nothing to add first. Nothing here needs GitHub. `git commit`
> records a commit and is taught in Demo 05; `git log` shows the history and
> is introduced there (Demo 07 teaches it in full): both are used here only
> to show the email stored in a commit. In Task 3,
> `12345+tryit@users.noreply.github.com` is a made-up example of a noreply
> address; yours shows your own ID and username.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config --local user.name tryit
> git config --local user.email tryit@lab.local
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> cat .git/HEAD
> # ref: refs/heads/main
> git log --oneline --all
> # (prints nothing: there is no commit yet)
> ls .git/refs/heads
> # (prints nothing: the branch file appears with the first commit)
> ```
>
> **Task 1 — the email is recorded in the commit**
>
> ```bash
> git commit -q --allow-empty -m "first"
> git log --format='%an <%ae>  %s'
> # tryit <tryit@lab.local>  first
> ```
>
> *Shows:* `%an` is the author name and `%ae` the author email: the address
> GitHub would try to match. `tryit@lab.local` belongs to no GitHub
> account, so it could never link.
>
> **Task 2 — changing the setting does not change old commits**
>
> ```bash
> git config --local user.email tryit@example.org
> git commit -q --allow-empty -m "second"
> git log --format='%an <%ae>  %s'
> # tryit <tryit@example.org>  second
> # tryit <tryit@lab.local>  first
> ```
>
> *Shows:* the new commit has the new address, and the old commit still has
> the old one. Nothing rewrote history.
>
> **Task 3 — a noreply address in the same place**
>
> ```bash
> git config --local user.email 12345+tryit@users.noreply.github.com
> git commit -q --allow-empty -m "third"
> git log -n 1 --format='%an <%ae>  %s'
> # tryit <12345+tryit@users.noreply.github.com>  third
> ```
>
> *Shows:* a noreply address is just a value for `user.email`; what makes
> it special is that GitHub recognizes it as yours.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `cd ../.. && rm -rf src/try-it`.*

> **Observation:** the email is copied into each commit at the moment you
> commit. The setting only decides what the next commit will carry, so the
> address must be right before you commit, not after.

---

## CLI Verification Toolkit

Run these after Part 10 to confirm the whole setup. Each check gives the
command, the result you must see, and where to look if it fails
(**Troubleshooting** is the table later in this demo).

```bash
# ─────────────────────────────────────────────────────
# CHECK 1: Git version
# ─────────────────────────────────────────────────────
git --version
# Expected: git version 2.56.1 (or newer)
# If this fails: Troubleshooting rows "git: command not found" and
#   "git --version reports older than 2.56.1"

# ─────────────────────────────────────────────────────
# CHECK 2: Identity is configured
# ─────────────────────────────────────────────────────
git config --global user.name
git config --global user.email
# Expected: your name, then your email — neither empty
# If this fails: Troubleshooting rows "git config user.name returns
#   nothing" and "Author identity unknown"

# ─────────────────────────────────────────────────────
# CHECK 3: Essential settings are set
# ─────────────────────────────────────────────────────
git config --global init.defaultBranch
git config --global core.editor
git config --global core.autocrlf
# Expected: main, then your editor (e.g. code --wait), then input or true
# If this fails: Troubleshooting row "git config --list shows no
#   entries" — run the commands in Part 9 again

# ─────────────────────────────────────────────────────
# CHECK 4: Full global config
# ─────────────────────────────────────────────────────
git config --global --list
# Expected: user.name, user.email, init.defaultbranch, core.editor and
#   core.autocrlf (Git prints keys in lowercase). Shows only keys that YOU
#   have set globally; empty output means nothing is configured yet.
# If this fails: Troubleshooting row "git config --list shows no entries"

# ─────────────────────────────────────────────────────
# CHECK 5: Where each value comes from
# ─────────────────────────────────────────────────────
git config --list --show-origin
# Expected: every value with a file: prefix naming its source file.
# Illustrative output inside a cloned repo (paths and values will differ):
#
# file:/home/you/.gitconfig    user.name=yourname
# file:/home/you/.gitconfig    user.email=you@email.com
# file:/home/you/.gitconfig    init.defaultbranch=main
# file:.git/config             core.repositoryformatversion=0
# file:.git/config             remote.origin.url=https://github.com/...
# file:.git/config             branch.main.remote=origin
#
# Reading this output:
#   ~/.gitconfig entries     = your global settings
#   .git/config entries      = settings specific to this repo
#   /etc/gitconfig entries   = system-wide (rarely seen)
# If this fails: Troubleshooting row "git config --list shows no entries"

# ─────────────────────────────────────────────────────
# CHECK 6: A repository exists and Git can find it
# ─────────────────────────────────────────────────────
# Run inside any repository, e.g. the try-it folder from Part 7:
git status
# Expected: "On branch main" (a new repository adds "No commits yet")
# If this fails: Troubleshooting row "fatal: not a git repository"
```

---

## What You Learned

- ✅ Distinguished Git (a local, fully offline-capable VCS) from GitHub
  (a cloud hosting layer built on top of it) — and why treating them as
  one thing makes it harder to tell which errors come from which
- ✅ Understood Git's content-addressed object database as the core
  mental model underlying deduplication, tamper-evident history, and
  fast lookups — the concept every later demo, starting with Demo 02,
  builds on directly
- ✅ Learned the four Git object types (blob, tree, commit, annotated
  tag) at a conceptual level, ahead of building them by hand — blobs
  and trees in Demo 02, commits in Demo 05, and annotated tags in
  Demo 21a
- ✅ Installed Git 2.56.1 or newer by checking each source before installing
  (distribution package, PPA, source build on Ubuntu; `dnf` on Fedora /
  RHEL) and confirmed the concrete WSL2 vs. Git Bash tradeoff for Windows
- ✅ Created a first repository, told the working directory from the
  repository, and saw how Git finds `.git/` by walking up the folders
- ✅ Learned why Git needs an identity, practiced the three config scopes
  (system/global/local) and their precedence order, including the
  personal-vs-work email override, and the case-sensitivity rules
- ✅ Set the essentials — `core.editor`, `init.defaultBranch`,
  `core.autocrlf` — and learned what each one does
- ✅ Understood how GitHub links a commit to an account by its email, and
  why old commits keep the email they were made with
- ✅ Verified a fully working setup end-to-end using the CLI
  Verification Toolkit checks, before touching a real project

---

## Key Takeaways

1. **Git and GitHub are separate tools with different purposes.** Git is a local VCS that works with no internet — it was created in 2005 and GitHub did not exist until 2008. Treating them as the same thing leads to confusion about which errors come from Git and which come from GitHub.

2. **Git is a content-addressed object database, not a file-diff tool.** Every object is identified by the SHA-1 hash of its contents — same content always produces the same hash, and the same object is never stored twice. This gives Git automatic deduplication, tamper-evident history, and fast lookups.

3. **Config scope precedence is local > global > system — most specific always wins.** Use global for your identity and defaults; use local to override per repository (e.g. a work email for one project). Forgetting this causes commits to appear under the wrong identity on GitHub.

4. **`core.editor "code --wait"` — the `--wait` flag is not optional.** Without it, Git continues immediately after launching VS Code, reads a message file with nothing written in it, and aborts with `Aborting commit due to empty commit message.` — no commit is created. Every GUI-editor integration needs a blocking flag equivalent to `--wait`; terminal editors such as nano and vim block on their own.

5. **GitHub links commits by email — any email connected to your account works, primary or secondary.** If your commit author email is not connected to your GitHub account, the commits are not linked to you. Add it under GitHub Settings → Emails. Commits already made keep the email they were made with; changing `user.email` only affects new ones.

6. **A repository is the `.git/` folder; Git finds it by walking up from the current folder.** Outside one you get `fatal: not a git repository`. Never run `git init` in your home folder or inside another repository.

7. **Set three things on day one.** `init.defaultBranch main` so new repositories start on `main`; `core.editor` to an editor you can use (a GUI editor needs a wait flag such as `--wait`); and `core.autocrlf` to `input` (Linux, macOS, WSL2) or `true` (Windows Git Bash), so the repository always stores LF. `core.pager` can stay at its default; if output seems stuck, press `q`.

8. **In a configuration name only the subsection and the value are case-sensitive.** `user.Email` and `USER.name` are the same keys as `user.email` and `user.name` (the list prints them in lowercase), but `branch.Main.remote` is a different key from `branch.main.remote`, and a typo there creates a second key without an error. Flags are case-sensitive too: `--Global` is refused.

9. **Check before you install: `apt-cache policy git` shows the version `apt` would install.** The Ubuntu 24.04 package is 2.43.0, below this series' 2.56.1; the git-core PPA offered 2.56.1 when checked, and a source build is the fallback. Follow the decision flow in Part 6 — distribution package, then PPA (remove it again if it does not help), then a source build — and confirm the result with `git --version`.

10. **A noreply address keeps your real email out of the history, and GitHub can block pushes that would expose it.** Use `ID+username@users.noreply.github.com` as `user.email`. With "Block command line pushes that expose my email" on, a push whose latest commit carries a private email is rejected (the code GH007 is not checked against GitHub's pages); the fix is to set the noreply address and commit again.

11. **Pasted `#` lines are comments in bash but not in an interactive zsh.** In zsh (the macOS default) a pasted comment line prints `command not found: #` and a trailing comment is passed to its command as arguments (`unset: #: invalid parameter name`) until you run `setopt interactive_comments` once. The message comes from the shell, not from Git.

---

## Quick Commands Reference

Git commands only — syntax lookup. For checking a finished setup, use the
CLI Verification Toolkit above.

| Part | Command | Description |
|---|---|---|
| 6 | `git --version` | Print the installed Git version |
| 7 | `git init -b main` | Create a repository in the current folder, first branch `main` |
| 7 | `git init` | Same, using `init.defaultBranch` (or `master` if unset) |
| 7 | `git status` | Show the branch and what is changed or untracked |
| 8 | `git config --global user.name "Name"` | Set the global author name |
| 8 | `git config --global user.email "email"` | Set the global author email |
| 8 | `git config --local user.email "email"` | Override the email for one repo |
| 8 | `git config --system <key> <value>` | Set a key for every user on the machine |
| 8 | `git config user.email` | Print the effective value of a key (all scopes merged) |
| 8 | `git config --get <key>` | Print a key's value; exit status 1 when it is not set |
| 8 | `git config --global user.name` | Print the global author name |
| 8 | `git config --list` | List every active setting from all scopes |
| 8 | `git config --global --list` | List all global settings |
| 8 | `git config --local --list` | List only this repository's settings |
| 8 | `git config --list --show-origin` | Show all settings with their source file |
| 8 | `git config --global --unset <key>` | Remove a global config key |
| 8 | `git config --local --unset <key>` | Remove a key from this repository's config |
| 9 | `git config --global core.editor "code --wait"` | Set the commit editor (GUI editors need a wait flag) |
| 9 | `git config --global core.editor "nano"` | Use nano as the commit editor |
| 9 | `git config --global core.editor "vim"` | Use vim as the commit editor |
| 9 | `git config --global core.pager ""` | Disable output paging |
| 9 | `git config --global --unset core.pager` | Go back to the default pager |
| 9 | `git --no-pager <command>` | Run one command without the pager |
| 9 | `git config --global init.defaultBranch main` | Name the first branch of new repositories |
| 9 | `git config --global core.autocrlf input` | Convert CRLF to LF on add (Linux, macOS, WSL2) |
| 9 | `git config --global core.autocrlf true` | Convert both ways (Windows with Git Bash) |
| 9 | `git add <file>` | Stage a file (black box here; taught in Demo 04) |
| 9 | `git ls-files --eol` | Show line endings in the index (`i/`) and working file (`w/`) |
| 10 | `git commit --allow-empty -m "message"` | Record a commit with no file changes (black box here; taught in Demo 05) |
| 10 | `git log --oneline --all` | One line per commit on every branch (introduced in Demo 05) |
| 10 | `git log --format='%an <%ae>'` | Show each commit's author name and email |
| 10 | `git log -n 1 --format='%an <%ae>  %s'` | The same for the newest commit, with its subject |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `zsh: command not found: #`, or `unset: #: invalid parameter name` (a comment passed to its command as an argument) after pasting a block | zsh (the macOS default) treats an interactive `#` as a comment only after `setopt interactive_comments`; the message comes from the shell, not from Git | Run `setopt interactive_comments` once, then paste again, or skip the `#` lines |
| `git: command not found` | Git not installed or not in PATH | Follow install steps for your OS |
| `git --version` reports older than 2.56.1 | Below the series minimum (the outputs here come from 2.56.1) | Upgrade — see Part 6 |
| `fatal: not a git repository (or any of the parent directories): .git` | No `.git/` in this folder or any folder above it | `cd` into your repository, or create one with `git init` (Part 7) |
| `git --version` still shows the old version after the source build | The shell found the `apt` copy first | `hash -r`, then `which -a git`; put `/usr/local/bin` before `/usr/bin` in `PATH` (Part 6, path c) |
| `make` stops at once with errors that name `GIT-VERSION-GEN` or `GIT-VERSION-FILE`, or says a path "cannot open" a part of your folder name | The source folder's path contains spaces (for example a parent folder named `My Labs`) | Build in a folder without spaces: in Part 6, path c, step 2, use `BUILD=$(mktemp -d)` instead of the `src/build-tmp` line |
| `make` stops with a message about `cargo` or Rust during the source build | The optional Rust part is being built and no Rust toolchain is installed | Add `NO_RUST=YesPlease` to both `make` lines (Part 6, path c) |
| `git config user.name` returns nothing | Identity not configured | Run `git config --global user.name "Name"` (Part 8) |
| `git commit` stops with `Author identity unknown` and `*** Please tell me who you are.` | `user.name` and `user.email` are not set, and Git could not work them out from your username and hostname (some machines succeed and commit with a warning instead) | `git config --global user.name "Your Name"` and `git config --global user.email "your@email.com"`, then run the commit again |
| `git commit` opens wrong editor | core.editor not set or wrong path | `git config --global core.editor "code --wait"` |
| `git commit` prints `Aborting commit due to empty commit message.` and creates no commit | The editor returned before you wrote a message (a GUI editor configured without `--wait`), or you saved the file empty | `git config --global core.editor "code --wait"`, then commit again and write a message before closing the tab |
| Commits show no avatar or profile link on GitHub | The commit's author email is not connected to your GitHub account | Add it under Settings → Emails, or set `user.email` to an address that is connected (Part 10); commits already made keep the old email |
| A push is rejected, with the code GH007 (the code is not checked against GitHub's pages) | "Block command line pushes that expose my email" is on and the latest commit uses an email you keep private | Set `user.email` to your noreply address, commit again (Part 10) |
| `warning: ... CRLF will be replaced by LF the next time Git touches it` | `core.autocrlf` is `input` and a file has CRLF endings | Expected: Git is converting. Check the setting for your OS (Part 9) |
| `git config --list` shows no entries | Global config file missing or empty | Run the `git config --global` commands from Parts 8 and 9 |

---

## Break-Fix Scenario

> **Your real Git config is not touched.** `--global` normally writes to
> `~/.gitconfig`. Here you point the variable `GIT_CONFIG_GLOBAL` at a
> throwaway file, so every `--global` command in this scenario reads and
> writes that file instead. The variable lasts only in the terminal window
> where you set it.

Run this from this demo's folder (the one that holds this README):

```bash
mkdir -p src
export GIT_CONFIG_GLOBAL="$PWD/src/break-fix-gitconfig"
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list --show-origin
```

The last command shows both lines coming from `src/break-fix-gitconfig`,
not from your own config file.

Now run the broken sequence:

```bash
git config --Global user.name "TestUser"
git config --global user.Email "test@example.com"
git config --global init.defaultBranch Production
```

Without looking at the answers:
1. Which command(s) failed and with what error?
2. What is wrong with each?
3. What does this mean for the throwaway file — was it changed or not?

**After diagnosing — look at the file, then clean up:**

```bash
cat src/break-fix-gitconfig
unset GIT_CONFIG_GLOBAL
rm src/break-fix-gitconfig
git config --global --list
```

The `cat` shows what the three commands left in the throwaway file. After
`unset`, `--global` means your own config again, and the last command shows
it exactly as it was before you started. If you close the terminal before
cleaning up, the variable is gone with it; delete the file by hand.

<details>
<summary>Reveal answers — try the questions first</summary>

**Error 1 — `--Global` (capital G)**

Git flags are case-sensitive. `--Global` is not a recognized option.
Git returns ``error: unknown option `Global'`` followed by the usage
text for `git config`. The command fails entirely — `user.name` is NOT
changed. The command exits with status 129. (On Git 2.56.1 that usage text lists
the newer `git config list`, `get` and `set` subcommands; Git 2.43.0 printed
the older flat usage.)

Fix: use the lowercase flag — `git config --global user.name "Your Actual Name"`

---

**Error 2 — `user.Email` (capital E)**

Not a bug — variable names are case-insensitive in Git (Part 8), so this works:
Git matches the existing `user.email` key and replaces its value. No
error is produced, and your email IS changed. The file keeps the case you
typed (`Email = …` in `~/.gitconfig`), while `git config --list` prints
the key in lowercase. It is still non-standard style — always use
lowercase keys.

Fix: `git config --global user.email "your.actual@email.com"` (sets your
real value, and rewrites the line in the file back to `email =`)

---

**Error 3 — `init.defaultBranch Production` (capital P)**

Branch names are case-sensitive. `Production` and `production` are
different branch names. No error — Git accepts it. But any new repo
you initialize will have its default branch named `Production`, which
will not match GitHub's `main` and will cause a naming mismatch
on first push.

Fix: `git config --global init.defaultBranch main`

---

**Net result on the throwaway file:**
- `user.name` — unchanged, still `Your Name` (Error 1 failed)
- `user.email` — changed to `test@example.com` (Error 2 worked)
- `init.defaultBranch` — changed to `Production` (Error 3 worked with wrong value)

Your own config was never involved. Run against the real `~/.gitconfig`,
the same two silent changes would have stayed there until someone noticed,
which is why the scenario redirects `--global` first.

</details>

---

## Interview Prep

**Q1. A colleague says their commits show as "unknown user" on GitHub even though `git config --global user.name` and `user.email` are set. What is the most likely cause and how do you fix it?**
The email in `git config` is probably not connected to their GitHub account. GitHub links commits by comparing the commit author email against the emails connected to the account — primary or secondary. The fix is to add the local git email under Settings → Emails, or to change `user.email` to one already on the account; commits already made keep the old email. Running `git config --global user.email` reveals the current value; running `git config --list --show-origin` shows which config file it comes from — useful when a local scope override is silently winning.

**Q2. You have a personal email set globally and a work email needed for one project. How do you configure this without breaking commits in your personal repos?**
Set the work email with local scope inside that project only: `git config --local user.email "you@company.com"`. This writes to `.git/config` inside the repo and overrides the global value for that repo only. All other repos continue using the global personal email. Verify with `git config user.email` from inside the project — it should show the work email — and from outside — it should show the personal email.

**Q3. A developer sets `core.editor "code"` without `--wait` and runs `git commit`. What happens and why?**
Git launches VS Code and immediately continues without waiting for the editor to close. It reads the temporary commit message file (`COMMIT_EDITMSG`) before the developer has written anything — it holds only Git's `#` comment template — and aborts with `Aborting commit due to empty commit message.` No commit is created. (Non-default `commit.cleanup` modes such as `verbatim` would instead keep the template text as the message, but the default aborts.) Fix: `git config --global core.editor "code --wait"`. The `--wait` flag tells VS Code to hold the terminal process open until the tab is closed, signaling to Git that the message is ready.

**Q4. Someone asks you to explain Git's config scope precedence in a production context — where does this actually matter?**
In a shared build server or CI environment, a system-level config (`/etc/gitconfig`) may enforce policies like `core.autocrlf false` or a specific credential helper. A developer's global config overrides these for their user. A local repo config overrides the global. The precedence — local wins over global wins over system — means project-specific settings are always portable and cannot be overridden by machine-level config. For example, a company's CI runner might have system-level identity config that the pipeline's local repo config overrides for the deployment identity.

---

## What's Next

**Next: Demo 02 — Git Internals: The Object Model.**
Demo 01 gave you the mental model and a first repository; Demo 02 opens the
hood. You see why hashing matters, tour every file in `.git/`, learn why
Git stores objects instead of files and how a blob, tree, commit and tag
are built, and meet the three areas Git works with (working directory,
index, repository). Using plumbing commands — the low-level building
blocks behind everyday Git — you revisit `git init`, create blob objects
with `git hash-object`, read any object back with `git cat-file`, build a
tree with `git mktree`, and move files between the repository, the staging
area, and the working directory with `git read-tree` and
`git checkout-index`. Along the way you see why `git hash-object` and
`shasum` disagree on identical input, and how these plumbing steps map
onto what `git add` and `git commit` do.

Following that: **Demo 03 — SHA-1 & Object Storage Deep Dive**, then
**Demo 04 — Trees, Staging Area & Working Directory** and **Demo 05 —
Commits & The Three-Area Model**, which complete the object model before
the daily workflow begins in Demo 06.

---

## References

| Topic | Resource |
|---|---|
| Official Git documentation | https://git-scm.com/doc |
| Pro Git book (free) | https://git-scm.com/book/en/v2 |
| git-config docs | https://git-scm.com/docs/git-config |
| GitHub documentation | https://docs.github.com |
| Missing contributions on GitHub | https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions |
| Blocking pushes that expose your email | https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address |
| Email addresses reference (noreply forms) | https://docs.github.com/en/account-and-profile/reference/email-addresses-reference |
| Git history — Linus Torvalds talk | https://www.youtube.com/watch?v=4XpnKHJAok8 |
| WSL2 setup guide | https://learn.microsoft.com/en-us/windows/wsl/install |
| git-core PPA, published versions (read 30 December 2026) | https://launchpad.net/~git-core/+archive/ubuntu/ppa |
| Ubuntu 26.04 `git` package (2.53.0, read 30 December 2026) | https://packages.ubuntu.com/resolute/git |
| Ubuntu 24.04 `git` source package (2.43.0, read 30 December 2026) | https://launchpad.net/ubuntu/noble/+source/git |

---

## Appendix — Anki Cards

**01-git-github-introduction-anki.csv:**

```
#deck:git-mastery-labs::Section 1 - Git Foundations & Internals::01-git-github-introduction
#separator:Comma
#columns:Front,Back,Tags
"You are on a flight with no internet. You need to commit 3 changes and read 50 commits of history. Can Git do this — and why?","Yes — completely. Git stores every commit, every file version, and all history inside .git/ on your local machine. Internet is only required to push to or pull from a remote like GitHub. Both operations are fully local.","demo01 fundamentals offline distributed"
"A colleague says they pushed code to Git. What is imprecise about this statement?","You push to a remote repository (GitHub / GitLab / origin) — not to Git itself. Git is the version control tool running locally. The correct statement: pushed to GitHub (or pushed to origin).","demo01 fundamentals git-vs-github"
"Git uses content-addressed storage. You have 10 files with identical contents. How many objects will Git store for those 10 files?","One. Git computes a SHA-1 hash of each object's contents. Same content → same hash → same storage key → one stored object. This is called deduplication and is automatic. (git add is covered in Demo 04 — this card tests the storage concept only.)","demo01 internals content-addressed deduplication"
"What does content-addressed storage mean in Git?","Objects are identified by what they contain, not where they are stored. Git computes SHA-1 hash of each object's contents and uses that hash as the storage key. Move or rename it — the hash and stored object do not change.","demo01 internals content-addressed"
"Name the three Git config scopes in order from lowest to highest precedence.","system (lowest) < global < local (highest). Local always wins. global overrides system. Most specific scope takes priority.","demo01 config scopes precedence"
"You use personal@gmail.com globally but need work@corp.com for one project. What is the exact command to set the override?","cd into the project, then: git config --local user.email work@corp.com — this writes to .git/config inside the repo and overrides the global value only for that repository.","demo01 config local override"
"git commit opens VS Code but aborts with 'Aborting commit due to empty commit message' before you finish writing. What is wrong and what is the fix?","core.editor is set to 'code' without --wait. Without --wait, Git continues immediately rather than waiting for you to close the file, reads the message file before you have written anything (only Git's # comment template is there), and aborts the commit. Fix: git config --global core.editor 'code --wait'","demo01 config editor core.editor"
"What is core.editor and when does Git open it during a git commit?","core.editor is the text editor Git opens when you run git commit without the -m flag. Git writes a temporary file (COMMIT_EDITMSG), opens it in the editor, waits for you to save and close, then reads the message. Other uses (rebase, merge) are covered in later demos.","demo01 config core.editor usage"
"Your commits show no avatar or profile link on GitHub. user.name and user.email are set locally. What is the most likely cause?","The email in git config is not connected to your GitHub account. GitHub links a commit by matching its author email against the emails connected to the account — primary or secondary. Add the email under Settings → Emails. Commits already made keep the old email.","demo01 config github email"
"What command shows every active Git config value AND the file each value comes from?","git config --list --show-origin — prints source file path alongside each key=value pair. Essential for debugging when the same key appears in multiple scopes.","demo01 config commands"
"You run git status in a new folder and get 'fatal: not a git repository (or any of the parent directories): .git'. What does it mean?","There is no .git/ folder in the current folder or any folder above it, so you are not inside a repository (usually the wrong folder). Git finds a repository by looking in the current folder, then each parent. Fix: cd into a repository, or run git init.","demo01 repository git-init discovery"
"In git config, which parts of branch.main.remote are case-sensitive?","Only the subsection (main). Section (branch) and variable (remote) names are case-insensitive, so branch.Main.remote is a different key from branch.main.remote, while BRANCH.main.REMOTE is the same key.","demo01 config case-sensitivity"
"What does core.autocrlf input do?","On git add, Git converts CRLF line endings to LF so the repository stores LF; on checkout it changes nothing. It is the usual setting on Linux, macOS and WSL2. (true converts both ways, for Windows; false does no conversion.)","demo01 config core.autocrlf line-endings"
"You change user.email today. What happens to commits you already made?","Nothing: the author email is stored inside each commit, so existing commits keep the old email (and their GitHub links). Only commits made after the change use the new one.","demo01 config github email history"
"What is a Personal Package Archive (PPA) on Ubuntu, and how do you undo adding one?","An apt repository hosted on Launchpad, added with add-apt-repository, which also imports its signing key and can override the distribution package. Undo it with: sudo add-apt-repository --remove ppa:<name>, then sudo apt update.","demo01 install ppa ubuntu"
"What is the difference between a local repository, a remote repository, and a bare repository?","Local repo: the .git/ folder on your machine — you commit and branch here. Remote repo: a copy hosted elsewhere (GitHub) — you push to and pull from it. Bare repo: a repo with no working tree — just the .git/ contents — used on servers; you never edit files directly in it.","demo01 fundamentals repo-types"
"What does core.pager do, and what does an empty value (core.pager=) mean?","core.pager sets the program Git uses to page long output (default: less; q quits). An empty value disables paging, so output flows straight to the terminal. Set with: git config --global core.pager ''. For one command only: git --no-pager <command>.","demo01 config core.pager"
"You run git config --Global user.name 'TestUser' by mistake. What happens to your config?","Nothing is changed. Git flags are case-sensitive, so --Global is not recognized: Git prints error: unknown option `Global' followed by the git config usage text and stops. Use the lowercase --global.","demo01 config break-fix case-sensitivity"
"You run git config --global user.Email 'test@example.com' with a capital E. Does it fail?","No — config key names are case-insensitive: Git matches the existing user.email key and replaces its value, so the value IS changed. The file keeps the case you typed (Email) while git config --list prints it in lowercase. It works, but always type keys in lowercase to stay consistent.","demo01 config break-fix case-insensitive-keys"
"You set init.defaultBranch to Production (capital P) and Git accepts it without complaint. Why is that still a problem?","Branch names are case-sensitive and Git does not check this value against anything, so every new repository you create starts on a branch named Production instead of main. That mismatches GitHub's default and causes a naming mismatch on first push. Fix: git config --global init.defaultBranch main","demo01 config break-fix default-branch"
"apt-cache policy git shows Candidate 2.43.0 on Ubuntu 24.04. What do you do for this series?","Do not install it: it is below 2.56.1. Add ppa:git-core/ppa, run apt update and apt-cache policy git again; if Candidate is still below 2.56.1, remove the PPA and build 2.56.1 from the source tarball under /usr/local, then check with git --version and which -a git.","demo01 install apt ppa source-build"
"A push to GitHub is rejected with error GH007. What is the cause and the fix?","'Block command line pushes that expose my email' is on and the latest commit's author email is an address you keep private. Set user.email to your noreply address (ID+username@users.noreply.github.com) or a public address, then make the commit again. Commits already made keep their old email. (The code name GH007 itself was not checked against GitHub's pages.)","demo01 config github email privacy"
"You paste a block that contains # lines into zsh and see ""command not found: #"" (or ""unset: #: invalid parameter name""). Is Git broken, and what is the fix?","No — the message comes from zsh, not Git. In an interactive zsh (the macOS default) a # is not a comment until you run setopt interactive_comments once; bash accepts # lines. Run that command, or skip the # lines; otherwise a trailing comment is passed to its command as arguments.","demo01 shell zsh comments"
```

---

## Appendix — Quiz

**01-git-github-introduction-quiz.md:**

````markdown
# Quiz — Demo 01: What is Git & GitHub

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 02.

---

**Q1.** You're doing serious DevOps work on Windows — Git, Docker,
Kubernetes, Terraform. Which terminal setup is recommended and why?

- A) Git Bash — it's bundled with Git, zero extra setup
- B) PowerShell — native Windows tooling integrates best with Git
- C) WSL2 — every tool behaves exactly as Linux documentation describes
- D) CMD — the most stable, long-supported Windows shell

<details>
<summary>Answer</summary>

**C** — WSL2 is recommended for any serious DevOps tooling. It runs a full
Linux kernel with the complete `apt` ecosystem, so `kubectl`, `helm`, and
`aws cli` behave exactly as their Linux documentation describes — no
translation layer, no path quirks. Git Bash is fine for occasional
Git-only tasks but only bundles partial Linux tooling.

</details>

---

**Q2.** Why did Linus Torvalds create Git in 2005?

- A) The Linux kernel project lost access to BitKeeper, its previous VCS
- B) To replace SVN as a personal side project
- C) GitHub commissioned a new open-source VCS
- D) A SHA-1 collision compromised the previous version control tool

<details>
<summary>Answer</summary>

**A** — The Linux kernel project lost access to BitKeeper (its
proprietary VCS at the time), and Torvalds wrote the first working
version of Git in about 10 days, by his own account.

</details>

---

**Q3.** Which statement about licensing is correct?

- A) Both Git and GitHub are fully open source
- B) GitHub is open source; Git requires a paid license
- C) Neither Git nor GitHub is open source
- D) Git is open source (GPL-2.0); GitHub is proprietary

<details>
<summary>Answer</summary>

**D** — Git is released under GPL-2.0 and is free and open source. GitHub
is a proprietary, closed-source cloud service built on top of Git — you
can use Git completely without ever touching GitHub.

</details>

---

**Q4.** A company's shared build server has `core.autocrlf false` set at
the **system** config scope. A developer's personal **global** config sets
a different value, and no local repo override exists. Which value applies
when they commit on that server?

- A) The system value always wins — most restrictive scope
- B) The developer's global value — global overrides system
- C) Git throws a conflict error and refuses to commit
- D) Whichever value was set most recently, regardless of scope

<details>
<summary>Answer</summary>

**B** — Precedence is local > global > system. With no local override
present, the developer's global config wins over the system-wide config.
System scope is the least specific and always loses to global or local
when either is set.

</details>

---

**Q5.** Which of these does Git require for purely local operations —
`git init`, `git add`, `git commit`, `git log`?

- A) A GitHub account
- B) An internet connection
- C) A central server
- D) None of the above

<details>
<summary>Answer</summary>

**D** — None of these are required for local operations. Git stores the
entire repository — objects and history — inside `.git/` on your machine.
Internet, a server, and a GitHub account only become necessary for
`push`, `pull`, `fetch`, and `clone` — operations that talk to a remote.

</details>

---

**Q6.** You rename `notes.txt` to `todo.txt` without changing a single
byte of its contents. What happens to the stored object for that content?

- A) Nothing — objects are identified by their contents, so the hash is unchanged and nothing new is stored
- B) Git stores a second copy under the new name
- C) Git recomputes the hash from the new filename and writes a new object
- D) Git deletes the old object and creates a fresh one with a new hash

<details>
<summary>Answer</summary>

**A** — In a content-addressed store, identity comes from what an object
contains, not from a name or a location. Renaming a file leaves its
contents — and therefore its hash — exactly the same, so the existing
object is reused and renaming costs nothing.

</details>

---

**Q7.** A developer sets `git config --global core.editor "code"` (no
`--wait`) and runs `git commit`. What happens?

- A) Git waits for VS Code to close, then commits normally
- B) Git creates the commit with an empty message
- C) Git aborts with "Aborting commit due to empty commit message." — it read the message file before anything was written
- D) Git falls back to nano automatically

<details>
<summary>Answer</summary>

**C** — Without `--wait`, the `code` command returns immediately, so Git
reads the temporary message file (`COMMIT_EDITMSG`) before the developer
has typed anything. Only Git's `#` comment template is in it, so the
message is empty and Git aborts the commit — no commit is created.

</details>

---

**Q8.** Your pushed commits show no avatar or profile link on GitHub, even
though `user.name` and `user.email` are set. What is the most likely cause?

- A) `user.name` does not match your GitHub username
- B) GitHub only links commits made with the primary email
- C) `core.editor` is not set
- D) The commit author email is not connected to your GitHub account (primary and secondary emails both count, if connected)

<details>
<summary>Answer</summary>

**D** — GitHub links a commit to your account by comparing the commit's
author email against the emails connected to the account, primary or
secondary. If none match, the commit is not linked to you. The fix is to
add the email under Settings → Emails.

</details>

---

**Q9.** You run `git status` in a subfolder of a repository and Git works,
although the subfolder has no `.git/` of its own. Why?

- A) Git looked in the current folder, then in each parent, and found the repository above
- B) Git copied `.git/` into the subfolder
- C) Git always uses the repository in your home folder
- D) `git status` does not need a repository

<details>
<summary>Answer</summary>

**A** — Git looks for `.git/` in the current folder, then in each parent
folder up the tree, and uses the first one it finds. Outside any
repository it stops with `fatal: not a git repository`.

</details>

---

**Q10.** A file with CRLF line endings is added with `core.autocrlf` set to
`input`. What does the repository store?

- A) CRLF, unchanged
- B) LF — CRLF is converted on add
- C) Nothing — the add is refused
- D) CRLF on Windows and LF elsewhere

<details>
<summary>Answer</summary>

**B** — With `input` (and with `true`) Git converts CRLF to LF when adding,
so the repository stores LF. `git ls-files --eol` shows it as `i/lf`.

</details>

---

**Q11.** You change `user.email` after making ten commits. What email do
those ten commits have?

- A) The new email — Git rewrites them
- B) The old email — it is stored inside each commit
- C) Both, shown side by side
- D) None — the email is only in `.gitconfig`

<details>
<summary>Answer</summary>

**B** — The author email is part of each commit. Changing configuration
affects only commits made afterwards; old commits keep their email, and
so do their links on GitHub.

</details>

---

**Q12.** In the configuration key `branch.main.remote`, which part is case-sensitive?

- A) Only the middle part, `main` (the subsection)
- B) All three parts
- C) Only `branch`
- D) None of them

<details>
<summary>Answer</summary>

**A** — Section (`branch`) and variable (`remote`) names ignore case, but a
subsection name does not: `branch.Main.remote` is a different key from
`branch.main.remote`, and a typo there creates a second key without an
error.

</details>

---

**Q13.** On Ubuntu 24.04, `apt-cache policy git` shows `Candidate: 2.43.0`. What is the right step for this series?

- A) Install it — any Git is fine
- B) Do not install it: add the git-core PPA and check again, and if the candidate is still below 2.56.1, remove the PPA and build 2.56.1 from source
- C) Run `git --version` first, since `apt` never installs old versions
- D) Edit `/etc/gitconfig` to set the minimum version

<details>
<summary>Answer</summary>

**B** — 2.43.0 is below the series minimum. The decision flow in Part 6 checks
the distribution package, then the PPA (removing it again if it does not
help), and finally builds from source, which always gives the exact
version. `/etc/gitconfig` does not control which Git is installed.

</details>

---

**Q14.** A push is rejected with error GH007. What is the most likely cause?

- A) The access token has expired
- B) The repository is private
- C) "Block command line pushes that expose my email" is on, and the latest commit uses an email you keep private
- D) The branch name contains a capital letter

<details>
<summary>Answer</summary>

**C** — GitHub rejects the push when the latest commit's author email is one
you keep private. Set `user.email` to your noreply address
(`ID+username@users.noreply.github.com`) and make the commit again. (The
code name GH007 itself is not shown on the GitHub pages this demo was
checked against.)

</details>

---

**Q15.** You paste a block that contains `#` comment lines into zsh on a Mac and see `zsh: command not found: #`. What is the right response?

- A) Reinstall Git — the comment line is a Git error
- B) Set `git config --global core.commentChar '#'`
- C) Delete every blank line from the block before pasting
- D) Run `setopt interactive_comments` once (or skip the `#` lines): the message comes from the shell, not from Git

<details>
<summary>Answer</summary>

**D** — bash accepts `#` comments in an interactive session, but zsh treats an
interactive `#` as a comment only after `setopt interactive_comments`. Without
it a comment line is run as a command (`command not found: #`) and a trailing
comment is passed to its command as arguments. Git is not involved.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (15/15) | Import the Anki cards and move to Demo 02 |
| 80–99% | Review the wrong answers, then proceed |
| 60–79% | Re-read the relevant sections, retry those questions |
| Below 60% | Re-read this demo before proceeding |
````