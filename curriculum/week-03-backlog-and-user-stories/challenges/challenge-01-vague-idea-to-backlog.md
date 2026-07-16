# Challenge 1 — Turn a Vague Product Idea into an Ordered Backlog

**Time:** ~75 minutes. **Difficulty:** Medium. **No single right answer.**

## The scenario

A founder corners you at a hackathon and says:

> "I want to build **StudySwap** — a site where students can trade tutoring. Like, I'm good at calculus and bad at essays, you're the opposite, we help each other. Can you sketch out what to build?"

That's it. One sentence, a pile of assumptions, no detail. Your job is to turn it into an **ordered backlog** a small team could start building from — the exact skill a Product Owner uses on day one.

## What to produce

A single `backlog.md` containing everything below.

### 1. Frame it (10 min)

Before any stories, write:

- **The core value in one sentence.** What's the *one thing* StudySwap must do for it to be worth existing? (If you can't name it, you can't order the backlog.)
- **2–4 personas.** Who uses this? (A tutor-seeker, a tutor-provider — probably the *same* person in both roles. An admin?)
- **The riskiest assumption.** What has to be true for this to work at all? (Matching supply and demand? Trust between strangers? Scheduling?) You'll use this to justify ordering risky work early.

### 2. Build the backlog (30 min)

Write **at least 12 items**. Mix the PBI types from Lecture 1:

- Mostly **user stories** in `As a … I want … so that …` form.
- At least one **epic** (a big theme you deliberately leave as one line).
- At least one **spike** (research to retire your riskiest assumption).
- At least one **enabler / technical** item, with its value named.

Each story must be **INVEST-shaped** — especially Small and Valuable. If an item is really an epic, either leave it as an epic line or split it.

### 3. Order it (15 min)

This is the heart of the challenge. Put your items in a **single ranked sequence**, top to bottom, **no ties**. Then, for your **top 6 items**, add a one-line justification for each position. Order by a blend of value, cost, risk, and dependency — and *say which factor drove each decision*. Example:

```
1. Spike: can we even match supply to demand with <50 users? (retires our #1 risk)  [risk]
2. As a student I want to create a profile listing subjects I can teach and want to learn...  [core value — nothing works without profiles]
3. ...
```

### 4. DEEP-check it (10 min)

Run your backlog through **DEEP** (Lecture 1) and write one line per letter:

- **D** — is the top detailed and the bottom vague? (It should be. Your epic proves the bottom is vague.)
- **E (emergent)** — note one item you'd expect to change or delete as you learn.
- **E (estimated)** — add a rough T-shirt size (S/M/L/XL) to your top 6.
- **P** — confirm there are no ties in your order.

### 5. Defend one hard call (10 min)

Pick the **one ordering decision you're least sure about** — two items where reasonable people would disagree about which goes first — and argue both sides in a short paragraph, then commit to one. This is what a PO does in every backlog review.

## Constraints

- No coding, no wireframes — this is a *backlog*, not a design.
- Minimum 12 items; at least one each of epic, spike, enabler.
- The order must be a strict sequence (no "these three are all #1").
- Every story's "so that" must survive the "so what?" test.

## Hints

<details>
<summary>Stuck on where to start ordering?</summary>

Ask: "What's the smallest thing that lets one real student help one other real student?" That thin thread — profile → find a match → arrange a swap → confirm it happened — is your **walking skeleton**, and it usually forms the top of the backlog. Everything else (ratings, notifications, dispute handling) enriches a thread that already works.
</details>

<details>
<summary>What belongs near the bottom?</summary>

Anything that only matters *after* the product has traction: ratings & reviews, gamification, admin dashboards, abuse reporting, mobile apps. Leave these as epic one-liners. Detailing them now is the "frozen spec" anti-pattern from Lecture 1.
</details>

## How success is judged

| Signal | What "great" looks like |
|--------|-------------------------|
| Value clarity | The one-sentence core value is crisp and the top of the backlog serves it directly |
| Story quality | Stories are INVEST-shaped with honest "so that" clauses |
| Ordering | A strict sequence; top-6 justifications cite value/cost/risk/dependency explicitly |
| Backlog health | Passes DEEP — sharp top, vague bottom, sizes on the top, no ties |
| Judgment | The "hard call" defense shows you can reason about trade-offs, not just list features |

## Submission

Commit `backlog.md` to your portfolio under `c32-week-03/challenge-01/`. Keep it — you may reuse this backlog (or StudySwap) for the mini-project.
