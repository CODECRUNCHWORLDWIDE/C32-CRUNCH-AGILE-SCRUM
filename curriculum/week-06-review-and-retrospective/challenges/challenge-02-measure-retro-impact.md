# Challenge 2 — Measure whether retro action items actually improved the team

**Time:** ~1.5 hours. **Difficulty:** Medium-Hard. **No single right answer.**

## The scenario

Your team has been running retros for a while. They *feel* useful — people leave saying "good session." But leadership asks a fair, uncomfortable question:

> "You spend an hour every sprint on retrospectives, plus the follow-up work. What have they actually *changed*? Prove the team is better off."

You realize you can't answer. You have a pile of `retro-notes.md` files and some closed action-item issues, but no evidence that any of it moved a needle. "It feels better" is not proof, and you know it.

## Your task

Design and (as far as you can) **run** a lightweight measurement scheme that shows whether your retro action items are actually improving the team. Produce a short **measurement report** (`retro-impact.md`) that a skeptical stakeholder would find honest and convincing.

## Constraints

- **Lightweight.** Measurement can't cost more than the improvement it measures. No heavyweight surveys or tooling that itself needs a retro to justify.
- **Honest.** You must be willing to conclude "these actions did *not* help." A scheme that can only ever say "yes it helped" is propaganda, not measurement.
- **Attributable-ish.** Correlation isn't proof; acknowledge confounders. But tie each metric to a *specific* action item where you can.
- Use free tools only — GitHub Projects insights, `gh`, a spreadsheet.

## Hints

- Re-read Lecture 3 §7. You have three families of signal to draw from:
  - **Action-tied metrics** — pick the "Done when" measure you wrote for each action item and track it before/after. (The coverage gate → "P1 bugs found after freeze.")
  - **Flow metrics** (previewed here, full in Week 8) — cycle time, throughput, carry-over rate. Good for actions meant to speed delivery.
  - **A retro health check** — a 1–5 "how useful was this retro?" trended over sprints, plus "did the same complaint recur?"
- The single cheapest, sharpest signal: **does the same problem keep coming back?** A complaint that appears in three consecutive retros is direct evidence the actions aren't working.
- Think **baseline**: you can't show improvement without a "before." What can you reconstruct from existing issues, board history, or old retro notes?
- Beware **vanity metrics** (e.g., "number of action items created" — creating more is not improving more). Prefer outcome metrics over activity metrics.
- Consider a simple **before/after table** per action, plus one trend line (retro health or recurring-complaint count) over the last 4–6 sprints.

## Deliverable

`retro-impact.md` containing:

1. **What you're measuring and why** — the 2–4 signals you chose, each justified.
2. **Baseline** — the "before" numbers (reconstructed from history where possible), and how you got them.
3. **Per-action results** — a table linking each recent action item to its outcome metric, before vs. after.
4. **A trend** — recurring-complaint count *or* retro-health score over several sprints (a small table or ASCII chart is fine).
5. **Honest verdict** — for each action: helped / no effect / made worse / can't tell — with your reasoning and named confounders.
6. **What you'd change** — how this measurement would alter how you run retros next.

## How success is judged

| Criterion | Weak | Strong |
|-----------|------|--------|
| Metric choice | Vanity metrics (# of actions) | Outcome metrics tied to specific actions |
| Baseline | None | A real before-picture, honestly sourced |
| Attribution honesty | "Retros made us 40% better!" | Names confounders; distinguishes correlation from cause |
| Willingness to fail | Only positive findings | At least one "this didn't work / can't tell" |
| Actionability | Just numbers | Concludes with what to do differently |
| Cost | Elaborate | Genuinely lightweight — runs in <30 min/sprint |

## Why this matters

The teams that get to *keep* their retros (when a cost-cutting manager comes asking) are the ones that can show impact. More importantly, measurement closes the loop: it tells you which of your improvement experiments worked so you can do more of what helps and stop what doesn't. Retrospectives are themselves an experiment — this challenge is about running that experiment like an engineer.

## Submission

Commit `retro-impact.md` (and any supporting spreadsheet/CSV) to your portfolio under `c32-week-06/challenge-02/`.
