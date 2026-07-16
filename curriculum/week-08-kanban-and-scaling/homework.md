# Week 8 — Homework

Six practice tasks, ~3 hours total. These reinforce the lectures and feed directly into the capstone. Do them in a file `c32-week-08/homework/answers.md` unless a task says otherwise.

---

## HW1 — Explain Kanban in three sentences (~15 min)

Write exactly three sentences that define Kanban for someone who knows Scrum: (1) what it is, (2) its load-bearing practice, (3) how it differs from Scrum. No jargon you can't defend. This is a warm-up for the capstone's opening paragraph.

---

## HW2 — WIP limits, felt not memorized (~30 min)

A single-column "In Progress" is worked by 4 developers. The team currently keeps ~11 items in progress at once and complains that "nothing ever gets done."

1. Propose a WIP limit and justify the number (use the `N` or `N+1` heuristic as a starting point, then argue up or down).
2. Explain, in two sentences, the mechanism by which lowering WIP from 11 to your number would make items *finish faster* even though the team isn't working more hours.
3. Name one signal that would tell you your limit is set **too low**.

---

## HW3 — Flow-metrics arithmetic (~40 min)

Given these five finished items (dates in 2026):

| Item | Requested | Started | Delivered |
|------|-----------|---------|-----------|
| 1 | May 1 | May 2 | May 4 |
| 2 | May 1 | May 3 | May 10 |
| 3 | May 2 | May 4 | May 6 |
| 4 | May 3 | May 7 | May 9 |
| 5 | May 4 | May 6 | May 8 |

1. Compute lead time and cycle time for each item.
2. Compute the **median** and **85th-percentile** cycle time.
3. If May 1–7 is "week 1," what was week 1's throughput (by delivery date)?
4. One sentence: why would you quote the 85th-percentile number, not the average, to a stakeholder?

---

## HW4 — Little's Law in reverse (~25 min)

A team delivers **6 items per week** and wants to hit an average cycle time of **1.5 weeks**.

1. Using `WIP = Throughput × Cycle Time`, what average WIP should they aim for?
2. They currently run at WIP = 18. What's their current cycle time, roughly?
3. In two sentences, what would you actually *do* to move from the current state to the target — and what does Little's Law say will happen if throughput can't be raised?

---

## HW5 — Read a CFD by its shape (~30 min)

For each described cumulative flow diagram, write one sentence naming what it tells you and one sentence on what you'd investigate:

1. All bands rise in parallel at a stable width.
2. The "In Progress" band widens steadily over three weeks while "In Review" stays a thin line.
3. The "Done" band's slope goes nearly flat for two weeks.
4. The top (arrivals) band steepens sharply while the bottom (departures) band holds its slope.

---

## HW6 — A process choice in one paragraph (~40 min)

Pick a team you know (a past project team, a club, a hackathon squad, a workplace team). Write **one paragraph** recommending Scrum, Kanban, or Scrumban for it. The paragraph must name (a) the team's dominant constraint, (b) your chosen framework, and (c) two concrete practices you'd set because of that constraint (a real WIP number, a real metric, or a real cadence decision). Keep this — it's a strong seed for your capstone.

---

## Submission

Commit `answers.md` (and any spreadsheet from HW3) to your portfolio under `c32-week-08/homework/`. If you're short on time, HW3, HW4, and HW6 are the highest-value three — they map straight onto the capstone.
