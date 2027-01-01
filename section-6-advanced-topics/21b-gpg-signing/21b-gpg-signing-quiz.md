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
