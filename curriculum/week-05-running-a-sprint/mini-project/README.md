# Mini-Project — Build and Run a GitHub Projects Sprint Board

> Set a Sprint Goal, build a real GitHub Projects board, and then *run it* for a simulated sprint — daily standups, card movement, a burndown you update each day, and a short review. The artifact isn't the board; it's the **evidence that you ran a sprint.**

**Estimated time:** ~4.5 hours, split Friday (build) and Saturday (run + review).

This is the week's capstone. Weeks 3 and 4 you planned; this week you *operate*. You'll compress a two-week sprint into a simulation you can complete in a weekend, but every mechanic is the real one: goal, board, columns, WIP limit, daily re-plan, burndown, review.

You may build this around your **own** small project or use the **notes app** backlog from Exercise 1. Either works.

---

## Deliverable

A directory in your portfolio `c32-week-05/mini-project/` containing:

1. `sprint-goal.md` — the Sprint Goal (one outcome sentence) + the committed items with estimates.
2. `board.md` — the URL of your live GitHub Projects board + a screenshot per simulated day (`day-1.png` … `day-5.png`).
3. `standup-log.md` — a short entry per simulated day: what moved, what's stuck, what you re-planned.
4. `burndown.md` — remaining points per day (a small table is fine) + one sentence reading the trend.
5. `review.md` — a short sprint review: did you meet the goal? what shipped? what you'd change.

---

## Requirements

- The board has **flow-shaped columns** (`Sprint Backlog → In Progress → In Review → Done`), not just Todo/Done.
- Every sprint item is a **real GitHub Issue** with acceptance criteria and an **Estimate**.
- An **Iteration** field groups the items into one sprint.
- **In Progress** has a **WIP limit**; you respect it during the run.
- The **Sprint Goal is pinned** and visible on the board.
- You run **at least 5 simulated days** of standups, moving cards realistically (including at least one item that gets stuck and one that you re-plan).
- You maintain a **burndown** — updated each simulated day.

---

## Milestones

### Milestone 1 — Set the goal + build the board (Friday, ~2h)

- Write the Sprint Goal (reuse Exercise 1 or your own). Commit `sprint-goal.md`.
- Build the board exactly as in Exercise 3: issues with acceptance criteria + estimates, four flow columns, an Iteration, a WIP limit on In Progress, pinned goal.
- Capture `day-0.png` (all items in Sprint Backlog). This is your starting state.

### Milestone 2 — Run the sprint (Saturday, ~2h)

Simulate 5 days. Each "day":

1. **Standup:** walk the board right-to-left. Write a `standup-log.md` entry — what moved, what's stuck, what you re-planned. Keep it to a few lines; a real standup is 15 minutes.
2. **Move cards** to reflect a plausible day of work. Rules to make it real:
   - Respect the WIP limit — don't have 6 things "in progress" for a solo simulation.
   - **Deliberately get one item stuck** for two days, then swarm/split it. Log how you noticed and what you did.
   - Move at least one item Sprint Backlog → In Progress → In Review → Done across the week.
3. **Update the burndown:** record remaining points in `burndown.md`. Screenshot the board (`day-N.png`).

### Milestone 3 — Review (Saturday, ~30m)

Write `review.md`:
- Did you meet the **Sprint Goal**? Yes/no and why.
- What reached **Done** (met the acceptance criteria)? What didn't, and what happens to it?
- Read your **burndown**: was it a smooth glide, a cliff at the end, a flat plateau? What does the shape say about how you worked?
- One process change you'd make next sprint.

---

## Acceptance criteria

- [ ] `sprint-goal.md` states a single, outcome-shaped goal + committed items with estimates.
- [ ] The live board has four flow columns, real issues with acceptance criteria + estimates, an Iteration, a WIP limit, and a pinned goal.
- [ ] `standup-log.md` has ≥5 daily entries that *re-plan*, not just report.
- [ ] At least one item visibly got stuck and was re-planned; at least one item flowed all the way to Done.
- [ ] `burndown.md` tracks remaining points per day with a one-line trend reading.
- [ ] `review.md` honestly assesses whether the goal was met and names one improvement.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Goal quality | 15% | Single outcome, testable, not an inventory |
| Board fidelity | 20% | Real issues, flow columns, iteration, WIP limit, pinned goal |
| Running discipline | 25% | Standup log re-plans daily; cards move realistically; WIP respected |
| Handling trouble | 15% | A stuck item is noticed and swarmed/split — not ignored |
| Burndown literacy | 15% | Burndown maintained and *read* correctly in the review |
| Review honesty | 10% | Straight answer on the goal + a real, specific improvement |

---

## Why this matters

Every internship, hackathon, and first engineering job assumes you can operate on a board like this — take a goal, break it into issues, move them through columns, and tell the truth about progress in a standup. This mini-project is the smallest complete version of that loop. You'll extend the same board in **Week 7 (GitHub Projects in Practice)** with automation and roadmaps, and you'll close the loop in **Week 6** with a real review and retrospective on a sprint you actually ran.

---

When done: push, then start [Week 6 — Review & Retrospective](../../week-06-review-and-retrospective/).
