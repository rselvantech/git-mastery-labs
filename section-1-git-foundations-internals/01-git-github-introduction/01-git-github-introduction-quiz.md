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
