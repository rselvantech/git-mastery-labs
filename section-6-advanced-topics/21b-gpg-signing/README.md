# Demo 21b — GPG Signing for Tags & Commits

## Overview

Demo 21a signed a tag as one step in the tagging workflow: enough to show
the mechanic. This demo goes underneath it. It signs commits (not only
tags), reads the one-letter status that Git reports for every signature
(`%G?`), and covers the part most guides skip: a signature being
cryptographically *good* and a signer being *trusted* are two different
claims. Conflating them is the commonest misunderstanding about signed
commits.

Showing that honestly needs something most walkthroughs leave out: a
**second keyring that does not hold the signer's private key**, standing in
for a teammate's machine. Without it every signature you check comes back
`[ultimate]`, because GPG always trusts a key whose private half you hold,
whoever's name is on it. This demo builds that second keyring and shows
each status being produced, rather than stating the "untrusted" result.

> **Back to the object model:** a signed commit is still a commit object, and a signed tag is still a tag object. The commit fields are in Demo 05 (Part 1); objects and their types are in Demo 02 (Part 3).

**What this demo covers:**

- A GPG key made from a parameter file (a signing key plus an encryption
  subkey), and which key Git signs with
- Signing one commit with `-S`, and signing every commit with
  `commit.gpgsign`
- The status letters `G`, `U`, `B`, `N` and `E`, each produced here
- Validity against trust, using a second keyring that holds only the public
  key
- `git verify-commit`, and what its exit status does and does not tell a
  script
- What happens to a signature when a commit is amended, cherry-picked or
  rebased

The Try it blocks are optional, independent practice: each builds its own
throwaway repository in `src/try-it/`, with its own throwaway keyrings. The
walkthrough in Part 3 is the continuous lab.

---

## Prerequisites

| Requirement | Detail | Verify |
|---|---|---|
| Demo 21a complete | Tags, `git tag -s` and `git tag -v`, throwaway keyrings | You can say what a signed tag proves that an annotated tag does not |
| Git version | 2.56.1 (the version this series uses) | `git --version` |
| GnuPG 2.x | Makes and checks the signatures | `gpg --version` |
| Terminal | macOS/Linux or WSL2 | — |

> Every key in this demo lives in a throwaway keyring in a temporary folder
> (`GNUPGHOME`), as in Demo 21a, so your own keys are never touched. The
> walkthrough builds its own repository, `src/taskflow/`: Demo 21a's key
> was thrown away with its keyring, so there is nothing to reuse.

---

## Concepts Covered

| Concept | What you will understand after this demo |
|---|---|
| A key for signing | A parameter file makes a signing key plus an encryption subkey; `git commit -S` needs only the signing part (Try it 1) |
| Which key signs | `user.signingkey` (a key id, a fingerprint or an email), or when it is unset the key whose user id matches `user.email`; `--gpg-sign=<key>` for one commit; no match is a hard failure (Try it 2) |
| `commit.gpgsign` | Signs every commit without `-S`, until you turn it off (Try it 2) |
| `%G?` status letters | `G` good and trusted, `U` good with unknown trust, `B` bad, `N` no signature, `E` cannot be checked (no public key) (Try it 3) |
| Validity against trust | A good signature checked from a keyring that holds only the public key reads `[unknown]`; the same signature from the signer's own keyring reads `[ultimate]` (Try it 3) |
| `git verify-commit` | Exit status 0 for a good signature, including `[unknown]` trust, and 1 for bad, missing and uncheckable ones (Try it 1 and 3) |
| Rewriting a signed commit | Amend, cherry-pick and rebase make new commits: the old signature does not carry over, and `commit.gpgsign` re-signs them (Try it 4) |

---

## Directory Structure

```
21b-gpg-signing/
├── README.md                    # this file
├── 21b-gpg-signing-anki.csv     # Anki flashcard deck
├── 21b-gpg-signing-quiz.md      # standalone quiz
└── src/
    ├── try-it/                  # created by the Try it units
    ├── taskflow/                # the walkthrough's repository
    ├── keygen.txt               # the walkthrough's key parameter file
    └── break-fix/               # created by the Break-Fix Scenario
```

```
# .gitignore entries for this demo
src/try-it/
src/taskflow/
src/keygen.txt
src/*.asc
src/break-fix/
```

---

## Spaced Recall

*Answer from memory before reading anything below. No peeking at Demo 21a.*

1. What does `git cat-file -t` report for a lightweight tag and for an
   annotated tag?
2. Does a normal `git push` send tags to the remote?
3. What does `git tag -v` print for an annotated tag that was never signed?

<details>
<summary>Reveal answers — attempt from memory first</summary>

**1.** `commit` for a lightweight tag (a ref straight at the commit) and `tag`
for an annotated one (an object of its own).

**2.** No. `git push origin <tag>` sends one tag and `git push origin
--tags` sends all of them.

**3.** The tag's contents, then `error: no signature found`. The tag is valid;
there is nothing to check.

</details>

---

## Part 1 — A "Good" Signature Is Not the Same Claim as "Trusted"

A signed commit can look equally "good" whether or not you have any reason
to trust the person who signed it. GPG keeps two questions apart:

```
┌────────────────────────────────────────────────────────────────────────┐
│  TWO QUESTIONS, ONE STATUS LINE                                        │
│                                                                        │
│  Q1  Does the content match what was signed, unchanged, by that        │
│      specific private key?                                             │
│      -> VALIDITY   (checked every time)                                │
│                                                                        │
│  Q2  Does that key belong to the person it names?                      │
│      -> TRUST      (decided separately; never automatic for a key      │
│                     you do not hold)                                   │
│                                                                        │
│  "Good signature" answers Q1. The bracket after it, [ultimate] or      │
│  [unknown], answers Q2. Checking your own signature on the machine     │
│  that made the key can never honestly answer Q2, because GPG always    │
│  trusts a key whose secret half it holds.                              │
└────────────────────────────────────────────────────────────────────────┘
```

Git passes GPG's verdict on as one letter, `%G?`:

| Letter | Meaning | Produced in |
|---|---|---|
| `G` | Good signature, and the signer's key is trusted | Try it 1, 3 |
| `U` | Good signature, signer's trust unknown | Try it 3 |
| `B` | Bad signature: the content does not match | Try it 3 |
| `N` | No signature | Try it 1 |
| `E` | A signature exists but cannot be checked (no public key) | Try it 3 |

Git's documentation lists three more letters, `X`, `Y` and `R`, for a good
signature that has expired, a good signature made by an expired key, and a
good signature made by a revoked key. This demo does not produce them, so
that part is from the documentation only and unchecked here.

---

## Part 2 — Command Introductions

### Command introduction — `git commit -S` and `commit.gpgsign`

```
NAME
  git commit -S, commit.gpgsign — sign a commit with GPG, one commit at a
  time or every commit automatically

SYNTAX
  git commit -S [-m "<msg>"]
  git commit --gpg-sign[=<key>] [-m "<msg>"]   sign with a named key, once
  git config commit.gpgsign true               sign every commit
  git config user.signingkey <key>             which key signs

OPTIONS
  -S, --gpg-sign[=<key>]   signs this commit; with a key given, uses that
                           key for this commit only
  commit.gpgsign           true signs every commit in this repository until
                           you set it back to false
  user.signingkey          the key to use: a long key id, a fingerprint or
                           an email all work (Try it 2)

WHY
  A signature ties a commit to a private key, where the author name and
  email in it are text anyone can type. Automatic signing removes the risk
  of forgetting `-S` on a commit that needs it.

PRECONDITION
  # A secret key must exist and be found: by user.signingkey, or when it is
  #   unset by a user id that matches your user.email. `-S` does not make a
  #   key. With no match the commit fails with "No secret key" and
  #   "fatal: failed to write commit object", and nothing is committed
  #   (Try it 2).

SCENARIOS
  A repository where every commit must be signed. A one-off commit signed
  with a different key, without changing the repository's settings.

WHAT IT DOES
  Builds the commit, hands its content to gpg, and stores the signature in
  the commit object itself (a `gpgsig` header). With commit.gpgsign true
  this happens on every commit, amend, cherry-pick and rebase step.
```

> **Your key id and fingerprint differ from any shown here.** Every key is
> unique; only the shape of the output is reproducible. `[ultimate]` next to
> your own `uid` is expected, and is not the same as anyone else trusting
> the key (Try it 3).

Try it 1 makes a key from a parameter file and signs a commit:

> **Try it 1 — a key, one signed commit, and its status** · about 8 minutes
>
> The `<h1>` and `<h2>` in the output stand for hashes (yours differ). The
> setup uses a throwaway keyring in a temporary folder, so your own keys are
> not used or changed; the cleanup line at the end removes it. GnuPG's exact
> wording can differ between versions, so the tasks pick out one line each.
> Tested here with GnuPG 2.4.4 on Linux; macOS and WSL2 are unchecked.
>
> **Setup** — open a terminal in this demo's folder (the one that holds this
> README) and paste once. It builds a throwaway repository in a `try-it`
> folder under `src/`; paste it again, even from inside `try-it`, to start over.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)   # a throwaway keyring
> cat > keygen.txt <<'EOF'
> %no-protection
> Key-Type: EDDSA
> Key-Curve: ed25519
> Subkey-Type: ECDH
> Subkey-Curve: cv25519
> Name-Real: tryit
> Name-Email: tryit@lab.local
> Expire-Date: 0
> %commit
> EOF
> gpg --batch --generate-key keygen.txt > /dev/null 2>&1
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> gpg --list-secret-keys 2>/dev/null | grep -c '^sec'
> # 1
> git log --pretty='%h %G? %s'
> # <h1> N Initial commit
> ```
>
> **Task 1 — read the key**
>
> ```bash
> gpg --list-secret-keys --keyid-format=long 2>/dev/null | grep '^sec' | sed 's/.*\[/[/'
> # [SCA]
> gpg --list-secret-keys --keyid-format=long 2>/dev/null | grep -c '^ssb'
> # 1
> gpg --list-secret-keys --keyid-format=long 2>/dev/null | grep '^uid'
> # uid                 [ultimate] tryit <tryit@lab.local>
> ```
>
> *Shows:* the main key (`sec`) can sign (`S`), certify other keys (`C`) and
> authenticate (`A`). The `ssb` line is the encryption subkey the parameter
> file asked for, which signing does not use. (The `sec` line also holds a
> key id and a date that differ on every run, so the task prints only the
> bracket.)
>
> **Task 2 — sign one commit**
>
> ```bash
> echo v2 > app.js
> git commit -q -a -S -m 'A signed commit'
> git log --pretty='%h %G? %GS'
> # <h2> G tryit <tryit@lab.local>
> # <h1> N
> ```
>
> *Shows:* `%G?` is `G` for the signed commit and `N` for the commit made
> without `-S`, and `%GS` names the signer. No `user.signingkey` was set:
> Git used the key whose user id matches `user.email`.
>
> **Task 3 — read the signature in full**
>
> ```bash
> git log --show-signature -1 2>&1 | grep 'Good signature'
> # gpg: Good signature from "tryit <tryit@lab.local>" [ultimate]
> ```
>
> *Shows:* the verdict line. `git log --show-signature` also prints the
> time and the key used, which differ on every run.
>
> **Task 4 — `git verify-commit` and its exit status**
>
> ```bash
> git verify-commit HEAD > /dev/null 2>&1; echo $?
> # 0
> git verify-commit HEAD~1 > /dev/null 2>&1; echo $?
> # 1
> ```
>
> *Shows:* `verify-commit` checks the same signature as `log
> --show-signature` but gives a status a script can test: 0 for the signed
> commit, 1 for the unsigned one.
>
> ---
> *End of Try it 1. Tasks run in order. To clean up: `gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME"; unset GNUPGHOME; cd ../.. && rm -rf src/try-it`.*

Try it 2 is about which key signs, and about signing without remembering `-S`:

> **Try it 2 — which key signs, and automatic signing** · about 8 minutes
>
> The same throwaway setup, with two keys: `tryit` (matching your Git
> identity) and `other`.
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)   # a throwaway keyring
> gpg --batch --passphrase '' --quick-generate-key 'tryit <tryit@lab.local>' ed25519 sign never > /dev/null 2>&1
> gpg --batch --passphrase '' --quick-generate-key 'other <other@lab.local>' ed25519 sign never > /dev/null 2>&1
> OID=$(gpg --list-secret-keys --with-colons other@lab.local 2>/dev/null | awk -F: '/^sec/{print $5}')
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> gpg --list-secret-keys 2>/dev/null | grep -c '^sec'
> # 2
> echo "${#OID}"
> # 16
> ```
>
> **Task 1 — one commit, signed with another key**
>
> ```bash
> git commit -q --allow-empty --gpg-sign="$OID" -m 'signed by other, once'
> git log --pretty='%G? %GS' -1
> # G other <other@lab.local>
> git commit -q --allow-empty -S -m 'signed by the default key'
> git log --pretty='%G? %GS' -1
> # G tryit <tryit@lab.local>
> ```
>
> *Shows:* `--gpg-sign=<key>` names a key for one commit and changes nothing
> else; the next `-S` went back to the key matching `user.email`.
>
> **Task 2 — `user.signingkey` takes more than a key id**
>
> ```bash
> git config user.signingkey other@lab.local
> git commit -q --allow-empty -S -m 'by email'
> git log --pretty='%G? %GS' -1
> # G other <other@lab.local>
> git config user.signingkey "$OID"
> git commit -q --allow-empty -S -m 'by key id'
> git log --pretty='%G? %GS' -1
> # G other <other@lab.local>
> git config --unset user.signingkey
> ```
>
> *Shows:* an email and a long key id both pick the key. (A fingerprint and
> a short key id were replayed too and also work.)
>
> **Task 3 — no matching key**
>
> ```bash
> git config user.email nobody@nowhere.local
> git commit -q --allow-empty -S -m 'no key for this identity' 2>&1 | grep -E 'skipped|^fatal'
> # gpg: skipped "tryit <nobody@nowhere.local>": No secret key
> # fatal: failed to write commit object
> git log --oneline | wc -l
> # 5
> git config user.email tryit@lab.local
> ```
>
> *Shows:* with `user.signingkey` unset Git looks for a key matching
> `user.email`; finding none, it fails outright and creates nothing (still
> five commits). It does not pick another key. On a terminal you also see
> `[GNUPG:]` status lines before the `fatal:` line.
>
> **Task 4 — sign without `-S`**
>
> ```bash
> git config commit.gpgsign true
> git commit -q --allow-empty -m 'no -S flag'
> git log --pretty='%G? %GS' -1
> # G tryit <tryit@lab.local>
> git config commit.gpgsign false
> git commit -q --allow-empty -m 'setting off again'
> git log --pretty='%G?' -1
> # N
> ```
>
> *Shows:* with `commit.gpgsign true` an ordinary commit is signed; the
> setting stays until you turn it off, so a repository that has it on keeps
> signing, and one that has it off signs nothing.
>
> ---
> *End of Try it 2. Tasks run in order. To clean up: `gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME"; unset GNUPGHOME; cd ../.. && rm -rf src/try-it`.*

---

### Command introduction — `git verify-commit` and `GNUPGHOME`

```
NAME
  git verify-commit — check a commit's GPG signature; GNUPGHOME — choose
  which keyring gpg uses

SYNTAX
  git verify-commit <commit>
  GNUPGHOME=<folder> <command>        run one command against another keyring
  gpg --export <email> > <file>       write a public key to a file
  GNUPGHOME=<folder> gpg --import <file>
                                      add a public key to that keyring

OPTIONS
  GNUPGHOME   a folder holding a keyring. Put it in front of one command to
              use another keyring for that command only; the keyring in
              your shell is not changed

WHY
  `log --show-signature` is for a person reading history. `verify-commit`
  gives a script a status to test. `GNUPGHOME` lets one machine play two
  people: the signer, and a teammate who holds only the signer's public key.

PRECONDITION
  # The folder named by GNUPGHOME must exist and be private (mode 700);
  #   `mktemp -d` makes one that is.
  # verify-commit prints nothing and exits 1 for an unsigned commit.

SCENARIOS
  A CI job or a hook that refuses unsigned commits. Checking what a
  teammate would see before you push.

WHAT IT DOES
  `verify-commit` runs the same check as `log --show-signature` and exits 0
  when gpg accepts the signature, 1 otherwise. "Accepts" means the
  signature is good, not that its signer is trusted: a good signature from a
  key with unknown trust exits 0 as well (Try it 3).
```

> **Try it 3 — every status letter, from two keyrings** · about 12 minutes
>
> One signed commit, read from four keyrings' points of view: the signer's,
> an empty one, one holding only the public key, and one that also trusts
> it. `TM` is the folder of the second ("teammate") keyring. The
> `<h1>` in the output stands for a hash (yours differs).
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)   # the signer's keyring
> TM=$(mktemp -d /tmp/lab-gnupg.XXXXXX)                 # the teammate's, empty
> gpg --batch --passphrase '' --quick-generate-key 'tryit <tryit@lab.local>' ed25519 sign never > /dev/null 2>&1
> echo v1 > app.js && git add -A && git commit -q -S -m 'signed once'
> gpg --export tryit@lab.local > tryit-pub.asc
> FP=$(gpg --list-secret-keys --with-colons 2>/dev/null | awk -F: '/^fpr/{print $10; exit}')
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --pretty='%h %G? %s'
> # <h1> G signed once
> GNUPGHOME=$TM gpg --list-keys 2>/dev/null | wc -l
> # 0
> ```
>
> **Task 1 — the signer's own keyring: `G`, and `[ultimate]`**
>
> ```bash
> git log --show-signature -1 2>&1 | grep 'Good signature'
> # gpg: Good signature from "tryit <tryit@lab.local>" [ultimate]
> ```
>
> *Shows:* your own signature, checked where the secret key lives, can only
> read `[ultimate]`. It says nothing about whether anyone else would trust
> the key.
>
> **Task 2 — a keyring without the key: `E`**
>
> ```bash
> GNUPGHOME=$TM git log --pretty='%G? %GS' -1
> # E
> GNUPGHOME=$TM git log --show-signature -1 2>&1 | grep "Can't check"
> # gpg: Can't check signature: No public key
> GNUPGHOME=$TM git verify-commit HEAD > /dev/null 2>&1; echo $?
> # 1
> ```
>
> *Shows:* the signature is there but there is nothing to check it against,
> so `E`, no signer name, and exit status 1. This is not `N` (no
> signature) and not `U` (checked, trust unknown).
>
> **Task 3 — only the public key: `U`**
>
> ```bash
> GNUPGHOME=$TM gpg --import tryit-pub.asc > /dev/null 2>&1
> GNUPGHOME=$TM git log --pretty='%G? %GS' -1
> # U tryit <tryit@lab.local>
> GNUPGHOME=$TM git log --show-signature -1 2>&1 | grep 'Good signature'
> # gpg: Good signature from "tryit <tryit@lab.local>" [unknown]
> GNUPGHOME=$TM git verify-commit HEAD > /dev/null 2>&1; echo $?
> # 0
> ```
>
> *Shows:* the same commit, now read as a teammate would. The signature is
> good (the content is intact, that key made it) and the trust is unknown,
> because this keyring has no reason to link the key to a person. GPG also
> prints a warning that there is no indication the signature belongs to the
> owner; its wording differs between GnuPG versions. Note the last line:
> `verify-commit` exits 0 for `U`. A script that tests only the exit status
> accepts a good signature from any key at all.
>
> **Task 4 — decide to trust the key: `G`**
>
> ```bash
> echo "$FP:6:" | GNUPGHOME=$TM gpg --import-ownertrust > /dev/null 2>&1
> GNUPGHOME=$TM git log --pretty='%G? %GS' -1
> # G tryit <tryit@lab.local>
> GNUPGHOME=$TM git log --show-signature -1 2>&1 | grep 'Good signature'
> # gpg: Good signature from "tryit <tryit@lab.local>" [ultimate]
> ```
>
> *Shows:* the commit did not change: only this keyring's opinion of the
> key did. Level 6 is "ultimate", right for your own key. For a teammate's
> key you would normally check its fingerprint with them and certify it
> (`gpg --sign-key`), which gives a lower, more honest level; that route
> was not replayed here.
>
> **Task 5 — alter the commit: `B`, whatever the trust**
>
> ```bash
> NEW=$(git cat-file commit HEAD | sed 's/signed once/edited message/' | git hash-object -w -t commit --literally --stdin)
> GNUPGHOME=$TM git log --pretty='%G? %GS' -1 "$NEW"
> # B tryit <tryit@lab.local>
> GNUPGHOME=$TM git log --show-signature -1 "$NEW" 2>&1 | grep 'BAD signature'
> # gpg: BAD signature from "tryit <tryit@lab.local>" [ultimate]
> GNUPGHOME=$TM git verify-commit "$NEW" > /dev/null 2>&1; echo $?
> # 1
> ```
>
> *Shows:* a copy of the commit object with its message changed keeps the old
> signature, which was made over the old text, so gpg reports `BAD
> signature` from a key it fully trusts. Tamper detection and trust are
> independent checks. (`hash-object --literally` writes the changed object
> without Git checking it, which is how the test commit is made.)
>
> ---
> *End of Try it 3. Tasks run in order. To clean up: `gpgconf --kill gpg-agent; GNUPGHOME=$TM gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME" "$TM"; unset GNUPGHOME TM; cd ../.. && rm -rf src/try-it`.*

Try it 4 is what happens to a signature when the commit is rewritten:

> **Try it 4 — amend, cherry-pick and the signature** · about 8 minutes
>
> **Setup** — open a terminal in this demo's folder and paste once.
>
> ```bash
> # run in this demo's folder; safe to paste again, even from inside try-it
> unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE   # no pinned lab clock
> case $PWD in */src/try-it) cd ../.. ;; esac
> mkdir -p src && cd src
> rm -rf try-it && mkdir try-it && cd try-it && git init -q -b main
> git config user.name tryit && git config user.email tryit@lab.local
> export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)   # a throwaway keyring
> gpg --batch --passphrase '' --quick-generate-key 'tryit <tryit@lab.local>' ed25519 sign never > /dev/null 2>&1
> echo v1 > app.js && git add -A && git commit -q -m 'Initial commit'
> git switch -q -c side && echo s > s.txt && git add -A
> git commit -q -S -m 'side work, signed'
> git switch -q main && echo v2 > app.js
> git commit -q -a -S -m 'main work, signed'
> ```
>
> **Baseline check** — you should see exactly this before the tasks:
>
> ```bash
> git log --pretty='%G? %s' main side
> # G main work, signed
> # G side work, signed
> # N Initial commit
> ```
>
> **Task 1 — amend without `-S`**
>
> ```bash
> git commit -q --amend --no-edit
> git log --pretty='%G? %s' -1
> # N main work, signed
> ```
>
> *Shows:* an amend builds a new commit. The old signature was made over
> the old commit, so it is not carried over, and with no `-S` the new one is
> unsigned.
>
> **Task 2 — amend with `-S`**
>
> ```bash
> git commit -q --amend --no-edit -S
> git log --pretty='%G? %s' -1
> # G main work, signed
> ```
>
> *Shows:* signing again replaces the signature.
>
> **Task 3 — cherry-pick a signed commit**
>
> ```bash
> git cherry-pick side > /dev/null
> git log --pretty='%G? %s' -1
> # N side work, signed
> ```
>
> *Shows:* the original on `side` is still `G`, but the copy on `main` is a
> new commit and is unsigned.
>
> **Task 4 — with `commit.gpgsign`, the copy is signed**
>
> ```bash
> git reset -q --hard HEAD~1
> git config commit.gpgsign true
> git cherry-pick side > /dev/null
> git log --pretty='%G? %s' -1
> # G side work, signed
> ```
>
> *Shows:* with the setting on, cherry-pick signs the new commit. An amend
> and a rebase do the same (both were replayed): turning the setting on is
> how signed history survives a rewrite. Without it, each rewritten commit
> comes out `N`.
>
> ---
> *End of Try it 4. Tasks run in order. To clean up: `gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME"; unset GNUPGHOME; cd ../.. && rm -rf src/try-it`.*

---

## Part 3 — Walkthrough: Reading Every Signature Status

One continuous run in `src/`, as `demoit`. Two keyrings: the signer's (in
`GNUPGHOME`) and an empty one for a teammate (`TM`). Each step's block holds
commands only; the **Expected:** line says what to look for. Your hashes,
times and key ids will differ, so none are quoted.

### Step 1 — Make the repository and the signer's key

```bash
cd ~/git-mastery-labs/21b-gpg-signing/src
export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)
TM=$(mktemp -d /tmp/lab-gnupg.XXXXXX)
git init -q -b main taskflow
cd taskflow
git config user.name "demoit"
git config user.email "demoit@lab.local"
cat > ../keygen.txt <<'EOF'
%no-protection
Key-Type: EDDSA
Key-Curve: ed25519
Subkey-Type: ECDH
Subkey-Curve: cv25519
Name-Real: demoit
Name-Email: demoit@lab.local
Expire-Date: 0
%commit
EOF
gpg --batch --generate-key ../keygen.txt > /dev/null 2>&1
gpg --list-secret-keys --keyid-format=long 2>/dev/null
```

**Expected:** a path and a rule, then `sec   ed25519/<key id> <date> [SCA]`, a
fingerprint, `uid [ultimate] demoit <demoit@lab.local>` and an `ssb
cv25519/<key id> <date> [E]` subkey line.

### Step 2 — `N`: an unsigned commit

```bash
echo "v1" > app.js
git add -A
git commit -q -m "unsigned commit"
git log --pretty="%h %G? %GS"
```

**Expected:** one line: the hash and `N`, with no signer.

### Step 3 — `G`: sign one commit

```bash
git config user.signingkey "$(gpg --list-secret-keys --with-colons 2>/dev/null | awk -F: '/^sec/{print $5}')"
echo "v2" > app.js
git commit -q -a -S -m "A signed commit"
git log --pretty="%h %G? %GS"
git log --show-signature -1 2>&1 | grep "Good signature"
```

**Expected:** two lines, `G demoit <demoit@lab.local>` above `N`; then
`gpg: Good signature from "demoit <demoit@lab.local>" [ultimate]`.

### Step 4 — `git verify-commit`

```bash
git verify-commit HEAD
echo "exit code: $?"
git verify-commit HEAD~1
echo "exit code: $?"
```

**Expected:** gpg's three lines for the signed commit (when, which key, `Good
signature … [ultimate]`) and `exit code: 0`; then nothing from gpg and `exit
code: 1` for the unsigned one.

### Step 5 — `E`: a keyring that lacks the key

```bash
GNUPGHOME=$TM git log --pretty="%h %G? %GS" -1
GNUPGHOME=$TM git verify-commit HEAD
echo "exit code: $?"
```

**Expected:** `E` with no signer; `gpg: Can't check signature: No public key`
and `exit code: 1`.

### Step 6 — `U`: the public key, and no reason to trust it

```bash
gpg --export demoit@lab.local > ../demoit-pub.asc
GNUPGHOME=$TM gpg --import ../demoit-pub.asc
GNUPGHOME=$TM git log --pretty="%h %G? %GS" -1
GNUPGHOME=$TM git log --show-signature -1
GNUPGHOME=$TM git verify-commit HEAD
echo "exit code: $?"
```

**Expected:** the import reports the key as imported; `U demoit
<demoit@lab.local>`; `Good signature … [unknown]` followed by gpg's warning
that nothing says the signature belongs to the owner; and `exit code: 0`.

### Step 7 — `B`: a changed commit

```bash
NEW=$(git cat-file commit HEAD | sed 's/A signed commit/TAMPERED MESSAGE/' | git hash-object -w -t commit --literally --stdin)
GNUPGHOME=$TM git log --pretty="%h %G? %GS" -1 "$NEW"
GNUPGHOME=$TM git show --show-signature -s "$NEW"
```

**Expected:** `B demoit <demoit@lab.local>`, and `gpg: BAD signature from
"demoit <demoit@lab.local>" [unknown]`. The same key made a good signature a
moment ago: the content no longer matches what it signed.

### Step 8 — `G` from the teammate's side

```bash
FP=$(gpg --list-secret-keys --with-colons 2>/dev/null | awk -F: '/^fpr/{print $10; exit}')
echo "$FP:6:" | GNUPGHOME=$TM gpg --import-ownertrust
GNUPGHOME=$TM git log --pretty="%h %G? %GS" -1
```

**Expected:** `gpg: inserting ownertrust of 6`, then `G demoit
<demoit@lab.local>`. Nothing about the commit changed; the teammate's
keyring now trusts the key.

### Step 9 — Sign every commit

```bash
git config commit.gpgsign true
echo "v3" > app.js
git commit -q -a -m "Auto-signed via commit.gpgsign"
git log --pretty="%h %G? %GS" -1
```

**Expected:** `G demoit <demoit@lab.local>`, with no `-S` on the command.

### Step 10 — Amend, with and without the setting

```bash
git commit -q --amend --no-edit
git log --pretty="%h %G?" -1
git config commit.gpgsign false
git commit -q --amend --no-edit
git log --pretty="%h %G?" -1
```

**Expected:** `G` (the setting re-signed the amend), then `N` (it is off, and
an amend does not keep the old signature).

### Step 11 — Clean up the keyrings

```bash
gpgconf --kill gpg-agent
GNUPGHOME=$TM gpgconf --kill gpg-agent
rm -rf "$GNUPGHOME" "$TM"
unset GNUPGHOME TM
```

**Expected:** no output. The signed commits stay in the repository; with the
keys gone they now read `E` from this machine.

---

## Part 4 — Decision Guide: Reading and Using Signatures

| Situation | Command | Why this one |
|---|---|---|
| Sign one commit | `git commit -S -m "<msg>"` | Explicit, one commit (Try it 1) |
| Every commit must be signed | `git config commit.gpgsign true` | Nothing to remember; also re-signs amends, cherry-picks and rebases (Try it 4) |
| Sign once with another key | `git commit --gpg-sign=<key>` | The setting stays as it was (Try it 2) |
| `git commit -S` fails with `No secret key` | Set `user.signingkey`, or fix `user.email` | Git looks for a key by `user.signingkey`, then by `user.email` (Try it 2) |
| Read a signature as a person | `git log --show-signature` | Full gpg text next to the commit (Try it 1) |
| List statuses compactly | `git log --pretty="%h %G? %GS"` | One letter and the signer per commit (Try it 3) |
| A script needs pass or fail | `git verify-commit <commit>` | Exit 0 or 1, but 0 includes `[unknown]` trust (Try it 3) |
| A script must require a trusted signer | Test `git log -1 --pretty=%G? <commit>` for `G` | Distinguishes `G` from `U`, which the exit status does not (Try it 3) |
| A signature turned `N` after a rewrite | Re-sign with `--amend -S`, or turn on `commit.gpgsign` first | The old signature belonged to the old commit (Try it 4) |
| Check what a teammate would see | A second `GNUPGHOME` holding only your public key | The only honest test of `U` (Try it 3) |

---

## CLI Verification Toolkit

```bash
# ─────────────────────────────────────────────────────
# KEYS (use a throwaway GNUPGHOME while practising)
# ─────────────────────────────────────────────────────
export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)
gpg --batch --generate-key <parameter-file>        # key from a parameter file
gpg --list-secret-keys --keyid-format=long         # find the long key id
gpg --export <email> > key.asc                     # the public key only
GNUPGHOME=<folder> gpg --import key.asc            # into another keyring

# ─────────────────────────────────────────────────────
# SIGN
# ─────────────────────────────────────────────────────
git config user.signingkey <key>                   # id, fingerprint or email
git commit -S -m "<msg>"                           # one commit
git commit --gpg-sign=<key> -m "<msg>"             # one commit, named key
git config commit.gpgsign true                     # every commit
git config commit.gpgsign false                    # off again

# ─────────────────────────────────────────────────────
# READ
# ─────────────────────────────────────────────────────
git log --show-signature -1                        # gpg's full text
git log --pretty="%h %G? %GS"                      # status letter and signer
git verify-commit <commit>                         # exit 0 good, 1 otherwise
GNUPGHOME=<folder> git log --pretty="%h %G? %GS"   # as another keyring sees it
```

---

## What You Learned

- ✅ Made a signing key from a parameter file and signed a commit with `-S`
  (Try it 1)
- ✅ Chose the signing key four ways and saw what a missing key does
  (Try it 2)
- ✅ Signed every commit with `commit.gpgsign` (Try it 2)
- ✅ Produced `G`, `U`, `B`, `N` and `E` and read each (Try it 1 and 3)
- ✅ Used a second keyring to see a good signature with unknown trust, and
  changed the verdict by trusting the key (Try it 3)
- ✅ Saw that `git verify-commit` exits 0 for an `[unknown]` signer (Try it 3)
- ✅ Watched an amend and a cherry-pick drop a signature, and
  `commit.gpgsign` restore it (Try it 4)

---

## Key Takeaways

1. **A good signature and a trusted signer are different claims.** Try it 3: the same commit read `[ultimate]` in the signer's keyring and `[unknown]` in a keyring holding only the public key.

2. **You cannot show "unknown trust" from the keyring that holds the secret key.** Try it 3, Task 1: GPG trusts a key whose secret half it holds. Only a second keyring gives an honest `U`.

3. **The letters mean different things.** Try it 1 and 3: `N` no signature, `E` a signature with no public key to check it, `U` checked and unknown trust, `G` checked and trusted, `B` checked and wrong.

4. **`B` means the content changed after signing, not that the key is bad.** Try it 3, Task 5: the key that made a good signature gave `BAD signature` for an edited copy, even in a keyring that fully trusted it.

5. **`git verify-commit` exits 0 for a good signature from an unknown signer.** Try it 3, Task 3. A script that must require a trusted signer tests `%G?` for `G`.

6. **Git finds the signing key by `user.signingkey`, then by `user.email`, and fails if neither matches.** Try it 2: an email or a key id both work in `user.signingkey`, and no match leaves no commit behind.

7. **`commit.gpgsign true` signs every commit until it is turned off.** Try it 2, Task 4.

8. **Rewriting a commit discards its signature.** Try it 4: an amend and a cherry-pick came out `N` without the setting and `G` with it.

---

## Quick Commands Reference

| Command | Description |
|---|---|
| `gpg --batch --generate-key <file>` | Make a key from a parameter file |
| `gpg --list-secret-keys --keyid-format=long` | Show your keys with long key ids |
| `git config user.signingkey <key>` | Choose the signing key (id, fingerprint or email) |
| `git commit -S -m "<msg>"` | Sign one commit |
| `git commit --gpg-sign=<key>` | Sign one commit with a named key |
| `git config commit.gpgsign true` | Sign every commit |
| `git log --show-signature -1` | gpg's full verdict for a commit |
| `git log --pretty="%h %G? %GS"` | Status letter and signer per commit |
| `git verify-commit <commit>` | Exit 0 if gpg accepts the signature, else 1 |
| `gpg --export <email> > file.asc` | Write the public key to a file |
| `GNUPGHOME=<dir> gpg --import file.asc` | Add a public key to another keyring |
| `git cat-file commit HEAD`, `git hash-object -w -t commit --literally --stdin` | Read a commit and write an altered copy (to force `B`) |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `git commit -S` ends with `No secret key` and `fatal: failed to write commit object` | No key matches `user.signingkey`, or `user.email` when it is unset | `git config user.signingkey <key>` from `gpg --list-secret-keys --keyid-format=long`, or correct `user.email` |
| `Good signature … [unknown]` | The keyring has the public key and no trust for it | Expected for anyone else's key. Check the fingerprint with its owner and certify or trust the key, or treat it as authentic but unverified |
| A commit shows `B` | Its content changed after signing | Re-sign the rewritten commit; an old signature cannot be repaired |
| A commit shows `E` | This keyring has no public key for the signer | Import the signer's public key |
| A commit that was signed shows `N` after an amend, cherry-pick or rebase | The rewrite made a new commit and nothing signed it | Rewrite with `commit.gpgsign true`, or `--amend -S` |
| A commit is signed though you passed no `-S` | `commit.gpgsign true` is still on | `git config commit.gpgsign false` |
| `verify-commit` passed in CI but the signer is unknown | Exit 0 includes `[unknown]` trust | Test `%G?` for `G` |

---

## Break-Fix Scenario

```bash
mkdir -p ~/git-mastery-labs/21b-gpg-signing/src/break-fix
cd ~/git-mastery-labs/21b-gpg-signing/src/break-fix
export GNUPGHOME=$(mktemp -d /tmp/lab-gnupg.XXXXXX)
TM=$(mktemp -d /tmp/lab-gnupg.XXXXXX)
git init -q -b main
git config user.name "demoit"
git config user.email "demoit@lab.local"
gpg --batch --passphrase '' --quick-generate-key "demoit <demoit@lab.local>" ed25519 sign never > /dev/null 2>&1
gpg --export demoit@lab.local > pub.asc
GNUPGHOME=$TM gpg --import pub.asc > /dev/null 2>&1
echo "v1" > app.js
git add -A
git commit -q -S -m "a commit that will be amended"
```

Now run each broken command, diagnose the error or unexpected output from the
output alone, and fix it. No looking anything up.

```bash
# Command 1 — sign a commit as an identity no key matches
git config user.email "nobody@nowhere.local"
echo "z" > app.js
git commit -a -S -m "signing attempt with no matching key"
git config user.email "demoit@lab.local"

# Command 2 — read [unknown] as "the signature failed"
GNUPGHOME=$TM git log --show-signature -1

# Command 3 — amend a signed commit without re-signing it
git log --pretty="%h %G? %GS" -1
git commit -q --amend -m "amended message, forgot -S"
git log --pretty="%h %G? %GS" -1

# Command 4 — let a script decide that a signed commit is acceptable
git commit -q --amend --no-edit -S
GNUPGHOME=$TM git verify-commit HEAD > /dev/null 2>&1; echo "exit: $?"
```

<details>
<summary>Reveal answers — attempt diagnosis first</summary>

**Error 1 — no secret key resolves**

```
gpg: skipped "demoit <nobody@nowhere.local>": No secret key
gpg: signing failed: No secret key

fatal: failed to write commit object
```

(with `[GNUPG:]` status lines before them). With `user.signingkey` unset, Git
looks for a secret key matching `user.email`. `nobody@nowhere.local` matches
none, and Git fails outright; it does not pick another key. Nothing was
committed.

Fix: `git config user.signingkey <key>`, or put `user.email` back to an
address that matches a key you hold (the last line of Command 1 does that).

---

**Error 2 — reading `[unknown]` as a failed signature**

```
gpg: Good signature from "demoit <demoit@lab.local>" [unknown]
```

followed by a warning that nothing shows the signature belongs to the owner.
The signature is good; the teammate's keyring just has no trust for the key.
A failure reads `BAD signature`, and `E` reads `Can't check signature: No
public key`.

Fix: read the first word after `gpg:`. `Good signature … [unknown]` and
`BAD signature … [unknown]` end with the same bracket and mean opposite
things.

---

**Error 3 — amending drops the signature**

```
<h1> G demoit <demoit@lab.local>     # before the amend
<h2> N                               # after
```

The amend built a new commit. The old signature was made over the old
commit's content and does not carry over, and with no `-S` and no
`commit.gpgsign` nothing signed the new one. It is `N` (unsigned), not "still
signed but stale".

Fix: `git commit --amend -S`, or turn on `commit.gpgsign` when signed history
is a requirement. (The output depends on `commit.gpgsign` being off, as in
this Break-Fix's setup.)

---

**Error 4 — trusting the exit status**

```
exit: 0
```

`git verify-commit` exits 0 for a good signature even when the keyring has
no trust for its key (this is `U`). A CI job that only tests the status
accepts a good signature from any key.

Fix: test the letter, for example `[ "$(git log -1 --pretty=%G? HEAD)" = G ]`
run with the keyring the job should trust, so that `U` and `E` fail.

</details>

---

## Interview Prep

**Q1. A signed commit shows `[unknown]` trust. Should that block a merge?**
Not by itself. It means the signature is good (the content is intact and that key made it) but the verifier has not decided to trust the key (Try it 3, Task 3). That is normal for a first-time contributor's key. Whether to require trust is a policy: for example, maintainers certify the keys of known contributors. `[unknown]` says "authentic, identity unverified", not "forged".

**Q2. What is the difference between `git verify-commit` and `git log --show-signature`?**
The same check with a different interface. `log --show-signature` prints gpg's text beside the history for a person. `verify-commit` gives an exit status for a script (Try it 1, Task 4). Mind what the status means: 0 includes a good signature from an unknown signer (Try it 3, Task 3), so a script that must require a trusted signer should test `%G?` for `G`.

**Q3. A commit that was signed shows `N` after a rebase. Is that a bug?**
No. A rebase, an amend and a cherry-pick build new commits, and a signature is made over one commit's content, so it cannot move to the copy (Try it 4). With `commit.gpgsign true` the new commits are signed as they are made; without it they are `N`.

**Q4. If trust is separate, why does a good signature from an unknown key matter?**
It still shows that the content is unchanged since signing, and that whoever holds that key made it, the same one every time. That detects tampering (Try it 3, Task 5) and lets you build trust in a persistent identity, even before anyone formally trusts the key.

**Q5. Why can you not demonstrate "unknown trust" on the machine that made the key?**
GPG trusts a key whose secret half it holds, so the same signature read `[ultimate]` there and `[unknown]` in a keyring that had imported only the public key (Try it 3, Tasks 1 and 3). A real trust check needs a second party; a second `GNUPGHOME` stands in for one.

---

## What's Next

**Next: Demo 21c — GitHub Releases.** It is expected to cover making a
release from a tag, release notes and attached files. Demo 21c has not been
reviewed yet, so this description is unchecked.

After it, Section 6 is expected to continue with Demo 22a (`.gitignore`),
Demo 22b (`.gitattributes`), Demo 23a (rewriting history), Demo 23b (BFG Repo
Cleaner), Demo 24 (garbage collection and internals maintenance), Demo 25a
(Git hooks) and Demo 25b (Husky, lint-staged and commitlint). None of these
has been reviewed, so this list is unchecked.

---

## References

| Topic | Resource |
|---|---|
| Signing Your Work (Pro Git) | https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work |
| git-commit documentation (`-S`, `commit.gpgsign`) | https://git-scm.com/docs/git-commit |
| git-verify-commit documentation | https://git-scm.com/docs/git-verify-commit |
| git-log pretty formats (`%G?`, `%GS`) | https://git-scm.com/docs/pretty-formats |
| GnuPG trust model | https://www.gnupg.org/gph/en/manual/x334.html |

---

## Appendix — Anki Cards

**21b-gpg-signing-anki.csv:**

```
#deck:git-mastery-labs::Section 6 - Advanced Topics::21b-gpg-signing
#separator:Comma
#columns:Front,Back,Tags
"What does %G? report for a good signature from a key the verifier has not decided to trust?","U: good signature, unknown trust. git log --show-signature prints 'Good signature ... [unknown]' and a gpg warning that nothing shows the signature belongs to the owner.","demo21b gpg signature-status unknown-trust"
"Is a 'Good signature' the same claim as 'this signer is trusted'?","No. Good means the content is intact and that key made the signature. Trust, whether the key belongs to who it names, is decided separately, so a good signature can still read [unknown].","demo21b gpg validity-vs-trust"
"Why can you not show 'unknown trust' from the keyring that made the key?","GPG trusts any key whose secret half it holds, so the signature reads [ultimate] there. It reads [unknown] only in a separate keyring that imported just the public key.","demo21b gpg trust-model own-keyring"
"What makes a commit's status become B?","The commit's content changed after signing, for example an edited copy of the commit object. gpg reports BAD signature even from a key the verifier fully trusts.","demo21b gpg bad-signature tamper"
"What does %G? E mean, and how does it differ from N and U?","E: a signature exists but cannot be checked because the keyring has no public key for the signer. N: no signature. U: checked, signer's trust unknown.","demo21b gpg signature-status e-code"
"What does git verify-commit exit with for a good signature from a key with unknown trust?","0. The exit status says gpg accepted the signature, not that the signer is trusted. Test %G? for G to require trust.","demo21b gpg verify-commit exit-status"
"What does %G? print for an unsigned commit, and what does git verify-commit exit with?","N, and exit status 1 with no output.","demo21b gpg unsigned verify-commit"
"After amending a signed commit without -S, what is its status, and what setting changes that?","N. The old signature was made over the old commit and does not carry over. With commit.gpgsign true the amend is signed again.","demo21b gpg amend resign"
"Does a cherry-pick keep the original commit's signature?","No. The copy is a new commit and comes out N unless commit.gpgsign is true (or you sign it). The original stays G.","demo21b gpg cherry-pick signature"
"What does commit.gpgsign true do, and for how long?","It signs every commit without -S, until you set it back to false.","demo21b gpg commit-gpgsign"
"What can user.signingkey hold?","A long key id, a fingerprint, a short key id or an email address: anything gpg accepts as a key specification.","demo21b gpg user-signingkey"
"With user.signingkey unset, how does Git choose a key, and what happens if none matches?","It looks for a secret key whose user id matches user.email. With no match the commit fails with 'No secret key' and 'fatal: failed to write commit object', and nothing is committed.","demo21b gpg signingkey-fallback"
"How do you sign one commit with a different key without changing any setting?","git commit --gpg-sign=<key> (or -S<key>).","demo21b gpg gpg-sign-key"
"How do you check a signature as a teammate would see it, on your own machine?","Export your public key, import it into a second keyring (a different GNUPGHOME) that has no secret key, and run git log --show-signature with GNUPGHOME pointing at it.","demo21b gpg second-keyring gnupghome"
```

---

## Appendix — Quiz

**21b-gpg-signing-quiz.md:**

````markdown
# Quiz — Demo 21b: GPG Signing for Tags & Commits

> One correct answer per question unless stated otherwise.
> Target: 80% or above before moving to Demo 21c.

---

**Q1.** What does the `%G?` letter `U` mean?

- A) Good signature, but the signer's trust is unknown
- B) The signature could not be checked
- C) Bad signature
- D) Unsigned commit

<details>
<summary>Answer</summary>

**A** — Try it 3, Task 3.

</details>

---

**Q2.** Why can you not produce `[unknown]` by checking a signature in the
keyring that made the key?

- A) It needs a keyserver
- B) `git log --show-signature` ignores trust
- C) GPG trusts any key whose secret half it holds, so it reads `[ultimate]`
- D) You can: `[unknown]` and `[ultimate]` are only labels

<details>
<summary>Answer</summary>

**C** — Try it 3, Tasks 1 and 3.

</details>

---

**Q3.** What turns a valid signature into `B`?

- A) Time passing
- B) The signed content changing after signing
- C) A drop in the signer's trust level
- D) A key that has expired

<details>
<summary>Answer</summary>

**B** — Try it 3, Task 5.

</details>

---

**Q4.** What does `E` mean, and how does it differ from `N`?

- A) They mean the same
- B) `E` is an expired key; `N` is no key at all
- C) `E` applies only to tags
- D) `E` is a signature that cannot be checked for lack of a public key; `N` is no signature

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 2.

</details>

---

**Q5.** `commit.gpgsign` was set to `true` earlier. You run `git commit --amend
--no-edit` with no `-S`. What happens?

- A) Git asks you to choose
- B) The amend fails
- C) The commit is unsigned whatever the setting
- D) The amended commit is signed, because the setting is still on

<details>
<summary>Answer</summary>

**D** — Try it 4 (with the setting on, rewrites are signed) and Walkthrough,
Step 10.

</details>

---

**Q6.** `user.signingkey` is unset and no secret key matches `user.email`. What
does `git commit -S` do?

- A) Commits unsigned without saying so
- B) Fails with `No secret key` and creates no commit
- C) Picks another key you hold
- D) Asks for a passphrase

<details>
<summary>Answer</summary>

**B** — Try it 2, Task 3.

</details>

---

**Q7.** A CI job runs `git verify-commit HEAD` and treats exit status 0 as
"acceptable". What does it let through?

- A) Only commits signed by a key the CI keyring trusts
- B) Only commits made today
- C) Nothing: it exits 0 for every commit
- D) Any good signature, including one from a key with unknown trust

<details>
<summary>Answer</summary>

**D** — Try it 3, Task 3. To require trust, test `%G?` for `G`.

</details>

---

**Q8.** Which values can `git config user.signingkey` hold?

- A) A key id, a fingerprint or an email
- B) Only the long key id
- C) Only the email
- D) The passphrase

<details>
<summary>Answer</summary>

**A** — Try it 2, Task 2.

</details>

---

**Q9.** To test honestly for `[unknown]`, what must the verifying keyring
hold?

- A) The signer's public key and not the secret key
- B) The signer's secret key
- C) No keys at all
- D) A trust database entry for the signer

<details>
<summary>Answer</summary>

**A** — Try it 3, Tasks 2 and 3: with no key at all the result is `E`, and
with the secret key it is `[ultimate]`.

</details>

---

**Q10.** A signed commit on `side` is cherry-picked onto `main` with
`commit.gpgsign` off. What is the copy's status?

- A) `G`, the signature moves with it
- B) `B`
- C) `E`
- D) `N`

<details>
<summary>Answer</summary>

**D** — Try it 4, Task 3.

</details>

---

**Q11.** `git log --show-signature` prints `Good signature from "X" [unknown]`
and a warning. What is the right reading?

- A) The signature failed
- B) The commit was altered
- C) The signature is good and the key is not yet trusted
- D) The signature is missing

<details>
<summary>Answer</summary>

**C** — Break-Fix, Command 2. A failure reads `BAD signature`.

</details>

---

**Q12.** A key you trust fully is used to check an edited copy of a signed
commit. What does `%G?` show?

- A) `G`
- B) `U`
- C) `B`
- D) `N`

<details>
<summary>Answer</summary>

**C** — Try it 3, Task 5: trust and tamper detection are independent.

</details>

---

Score guide:

| Score | Action |
|---|---|
| 100% (12/12) | Import the Anki cards and move to Demo 21c |
| 80–99% (10–11/12) | Review the wrong answers, then proceed |
| 60–79% (8–9/12) | Re-read the relevant sections, retry those questions |
| Below 60% (0–7/12) | Re-read this demo and redo the Try it units before proceeding |
````