# Challenge 2 — Resolve a big estimation disagreement

**Time:** ~60 minutes. **Difficulty:** Medium.

## Scenario

You're the **Scrum Master**. During planning poker on one story, two developers reveal wildly different cards and neither will budge. The room is getting tense. Your job is **not** to pick the "right" number — it's to facilitate the two humans to a shared understanding, and to know when the honest answer is "we can't estimate this yet."

## The story on the table

> **"Add two-factor authentication (2FA) to login."**
> Acceptance criteria: a user can enable 2FA in settings; on next login they're prompted for a 6-digit code from an authenticator app (TOTP); recovery codes are generated; a user can disable 2FA with their password.

## The two positions

Both developers are competent and sincere. Read them charitably — each is seeing something real.

**Devon voted 2:**
> "This is basically a solved problem. There's a well-maintained TOTP library; it's `pip install` and forty lines. Generate a secret, show a QR code, verify the code on login. I've done it before. It's a 2, maybe a 3."

**Alex voted 13:**
> "It's *authentication*. If we get this wrong, people get locked out of their accounts or, worse, we create a security hole. Recovery codes alone are a whole flow — generate, hash, store, let people regenerate, handle the 'I lost my phone AND my codes' case. Plus settings UI, plus the login prompt, plus tests we actually trust. That's a 13, and I'd argue it should be split."

## Your task

Facilitate this to a resolution and write it up in `resolution.md`. You must:

1. **Diagnose the root of the gap.** Devon and Alex aren't really disagreeing about the *library* — they're scoping the story differently. Name precisely what each is including and excluding. (Hint: it's mostly about the **edge cases and the Definition of Done**, not the happy path.)
2. **Ask the questions that collapse the gap.** Write the 3–5 clarifying questions you'd put to the *Product Owner* and the *team* that would move Devon and Alex toward each other. (e.g., "Is account recovery in scope for *this* story or a separate one?")
3. **Propose a resolution.** Choose one and justify it:
   - A single agreed number after scope is clarified, **or**
   - A **split** into 2–4 smaller stories (this is very likely the right call), **or**
   - A **spike** if a genuine unknown remains.
4. **Show the split (if you split).** Write the resulting stories with a point estimate each, and show that the pieces are individually clear and small (≤ 5).
5. **Write the facilitation move.** In 3–4 sentences, describe *how you'd run the conversation* so neither developer "loses" — the anti-pattern here is the Scrum Master or the senior voice just declaring a number.

## Constraints

- You may **not** simply average 2 and 13 to "get a 7." Averaging divergent votes is the exact anti-pattern from Lecture 2.
- You may **not** resolve it by authority ("Alex is senior, so 13"). The estimate belongs to the team, and the disagreement contains information.
- The Sprint Goal is *"users can protect their account with 2FA."* Any split must keep at least one shippable slice that serves that goal.

## Hints

<details>
<summary>The usual shape of the resolution</summary>

Both are right about *their* scope. Devon is right that the happy-path TOTP verify is small. Alex is right that the *full* feature — recovery codes, edge cases, trustworthy tests — is large. The fix is almost always to **split**: e.g., (1) enable TOTP + verify on login [3], (2) generate + store recovery codes [3], (3) disable 2FA + regenerate codes [2], (4) "lost phone" account-recovery flow [5, or its own epic — possibly out of scope for now]. Suddenly the "2 vs 13" was really "which of these four stories are we even talking about?"

</details>

## How success is judged

| Criterion | What "strong" looks like |
|-----------|--------------------------|
| Root-cause diagnosis | You identify that the gap is **scope/DoD**, not skill or the happy path |
| Facilitation | Your process lets both devs contribute; nobody is overruled by rank or averaged away |
| Resolution quality | A split (most likely) into small, individually-clear stories, or a justified single number/spike |
| Goal protection | The resolution still ships something that serves the Sprint Goal |
| Reusability | Your approach would work on the *next* 2-vs-13 blow-up, not just this one |

## Submission

Commit `resolution.md` to your portfolio under `c32-week-04/challenge-02/`.
