# Challenge 1 — Rescue an Off-Track Sprint

**Time:** ~60 minutes. **Difficulty:** Medium. **No single right answer** — you're judged on diagnosis and concrete moves.

## Scenario

You're the Scrum Master of a four-person team. It's the **morning of day 5 of a 10-day sprint** — the exact midpoint. Here is what you're looking at.

**Sprint Goal:** *So that a returning shopper can check out with a saved card, this sprint we deliver saved-card purchase end to end.*

**Committed:** 20 story points across 6 issues.

**Burndown at day 5:**

```
points
 20 |*  .  .  .                    ← ideal line (dotted) heads to 0 by day 10
    |          .  .
 15 |●━━━━━━━━━━━━━●              ← actual (solid): flat since day 2
    |                 .  .
 10 |                    .  .
    |                       .  .
  5 |                          .  .
  0 +-----------------------------  day
     1  2  3  4  5  6  7  8  9  10
```

Remaining work has barely moved since day 2. You're at ~15 points remaining when the ideal line says you should be near 10.

**The board right now:**

| Done (2 pts) | In Review (3 pts) | In Progress (12 pts) | Sprint Backlog (3 pts) |
|---|---|---|---|
| Saved-card UI (2) | Charge a saved card (3) — PR open 2 days, unreviewed | Failed-charge handling (5) — 1 dev, since day 2 | Confirmation email (3) |
| | | Cart refactor (5) — 1 dev, "not part of the goal but I started it" | |
| | | Analytics (2) — barely started | |

**What you've heard at standups:** everyone's "busy," nobody's "blocked," and the same two items have been "in progress" for three days.

## Your task

Write `rescue-plan.md` covering:

1. **Diagnosis.** What is actually wrong? Name at least three problems visible in the data above. (Look at *WIP*, at *what's serving the goal*, at *the aging PR*, at the *flat burndown's meaning*.)
2. **The mid-sprint decision.** You have roughly three levers when a sprint is off-track at the halfway point. For each, say whether you'd pull it and why:
   - **Reduce scope** — drop or defer items so the *goal* is still met with less around it.
   - **Re-plan the work** — swarm, re-assign, unblock, cut WIP; same goal, better execution.
   - **Renegotiate the goal** — if even a trimmed goal won't fit, talk to the PO about a smaller goal (last resort).
3. **The concrete moves for today.** Exactly what changes on the board and in the next standup. Be specific: which cards move, who works on what, what gets a WIP limit, what gets parked or dropped.
4. **What you will NOT do.** Name at least two tempting-but-wrong moves and why you're rejecting them (e.g. "add people mid-sprint," "work the weekend," "silently drop the goal without telling the PO," "just push it all to next sprint on day 5").

## Constraints

- You **cannot** add people to the team mid-sprint (Brooks's Law — new people slow a late project down).
- You **cannot** extend the sprint length. The timebox is fixed.
- You **must** keep the PO informed of any change to the *goal* or its scope — that decision isn't yours alone.

## Hints

<details>
<summary>Where to look first</summary>

The board is screaming **WIP problem**: 12 of 20 points are all "in progress" at once with a 4-person team, and nothing's finishing. The flat burndown is the symptom of "everything started, nothing done" (Lecture 2). The cart refactor **doesn't serve the goal** — that's misdirected capacity (Lecture 1). The unreviewed PR is a *free* 3 points sitting one review away from Done.

</details>

<details>
<summary>A defensible plan shape</summary>

Stop starting, start finishing. Get the aging PR reviewed *today* (3 pts → Done, cheap win). Pause the cart refactor — it doesn't serve the goal — and have that dev swarm the stuck failed-charge item. Defer analytics (Secondary, doesn't touch the goal). That leaves the team focused on: charge (nearly done), failed-charge (swarmed), confirmation email (goal-critical, still unstarted — assign it). The *goal* is still reachable with a trimmed set; you tell the PO you're deferring analytics and the refactor. You do **not** add people or extend the sprint.

</details>

## How success is judged

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Diagnosis | 30% | Names the WIP sprawl, the off-goal work, the aging PR, and reads the flat burndown correctly |
| Right levers | 30% | Prioritises re-planning + scope trim over heroics; keeps the goal central |
| Concrete moves | 25% | Specific card moves, assignments, WIP limit — runnable at the next standup |
| Judgment | 15% | Rejects Brooks's-Law staffing, weekend crunch, and silent goal-drops; loops in the PO |

## Submission

Commit `rescue-plan.md` to your portfolio under `c32-week-05/challenge-01/`.
