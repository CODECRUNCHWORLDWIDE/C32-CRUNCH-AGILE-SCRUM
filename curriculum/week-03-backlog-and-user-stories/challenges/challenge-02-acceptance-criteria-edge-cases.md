# Challenge 2 — Write Acceptance Criteria That Cover the Tricky Edges

**Time:** ~75 minutes. **Difficulty:** Medium-hard. **No single right answer.**

## The premise

Happy-path acceptance criteria are easy and useless — real software breaks at the edges. This challenge gives you three stories that *look* simple. Each hides edge cases that would cause a production incident if missed. Your job is to write acceptance criteria — mostly **Given/When/Then** — that a skeptical QA engineer couldn't poke a hole in.

## The three stories

```
Story 1 — Password reset
  As a member I want to reset my password via an email link,
  so that I can get back in when I forget it.

Story 2 — Apply a discount code at checkout
  As a shopper I want to enter a discount code,
  so that I pay less.

Story 3 — Book a time slot for a campus room
  As a student I want to book a 1-hour room slot,
  so that I have a guaranteed place to study.
```

## What to produce

A `acceptance-criteria.md` with all three stories covered. For **each** story:

### 1. Happy path (required)

One Given/When/Then scenario for the case where everything goes right. This is the warm-up.

### 2. Edge cases (the real work)

Use the **edge checklist** from Lecture 3 to hunt for cases that break the story. Write a Given/When/Then scenario for **at least 5 edges per story**. Draw from:

| Category | Example question per story |
|----------|----------------------------|
| Empty / zero | Reset with no account for that email? Code applied to a $0 cart? Book with no slot selected? |
| Boundary | Reset link used at exactly its expiry moment? Code that discounts *more* than the total? Book the last remaining slot? |
| Invalid | Malformed email? A code with the right format but that doesn't exist? Book a slot in the past? |
| Duplicate / conflict | Two reset requests in a row — is the old link still valid? Apply two codes? Two people book the same slot at the same instant? |
| Permission | Reset someone *else's* password? Use a members-only code as a guest? Book more than your allowed max? |
| Failure / offline | Email service down? Payment provider times out after the code applied? Network drops mid-booking? |

You do **not** have to cover every cell — you have to find the ones that *matter* for each story and make an explicit decision. A password-reset story **must** handle link expiry and link reuse; it can push "reset via SMS" out of scope with one line.

### 3. Explicit out-of-scope (required)

For each story, list **at least 2 things you deliberately declared out of scope**, one line each. (Lecture 3: an out-of-scope decision written down beats ten silent assumptions.)

### 4. The security lens (required for Story 1)

Password reset is a security-sensitive flow. Add scenarios (or notes) covering:

- The reset link is **single-use** and **time-limited** (say the limit).
- Requesting a reset for an email that *isn't* registered should **not** reveal whether the account exists (same response either way) — an anti-enumeration requirement.
- Old sessions/links are invalidated once the password changes.

Write these as Given/When/Then where you can.

## Constraints

- Given/When/Then for behavioral scenarios; rule-based bullets are OK for flat constraints, but at least 3 scenarios per story must be full G/W/T.
- Every **Then** must be *observable* — something you could see or measure, not an internal detail. "Then the token is deleted from the DB" is weaker than "Then reusing the link shows 'This link has expired'."
- Use concrete values ("$90", "2:00–3:00pm", "15 minutes"), not "the correct amount."

## Hints

<details>
<summary>How do I know when I've found enough edges?</summary>

Imagine demoing the happy path to the founder, and a bored security engineer in the back keeps saying "…but what if?" Every "what if" that would make you say "oh — good point" is a missing scenario. Stop when the remaining "what ifs" are things you can *consciously* declare out of scope.
</details>

<details>
<summary>Discount codes are sneakier than they look</summary>

Consider: expired code, unknown code, code valid but minimum-spend not met, code that exceeds the order total (does the customer get money back? total floors at $0?), stacking two codes, a code that's already been used by this user, a code applied then an item removed so the cart no longer qualifies. That's seven edges from one "simple" story.
</details>

## How success is judged

| Signal | What "great" looks like |
|--------|-------------------------|
| Edge coverage | ≥5 real edges per story, drawn from multiple categories — not five variations of one |
| Given/When/Then quality | Concrete values; observable Thens; a clear single action in each When |
| Security thinking | Story 1 handles expiry, single-use, and account-enumeration |
| Scope honesty | Each story has ≥2 explicit out-of-scope decisions |
| Judgment | The edges chosen are the ones that would actually cause incidents, not busywork |

## Submission

Commit `acceptance-criteria.md` to your portfolio under `c32-week-03/challenge-02/`.
