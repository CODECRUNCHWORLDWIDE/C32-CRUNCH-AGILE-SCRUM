# Exercise 3 — Lay Out a Sprint's Event Timeline

**Goal:** Schedule all five Scrum events across a real two-week Sprint calendar, with correct time-boxes and correct order, and say what each event inspects and adapts. By the end you can plan a Sprint's cadence from a blank calendar.

**Estimated time:** 40 minutes. **Do after:** Lecture 3.

## The setup

Your team runs **two-week Sprints**. The Sprint starts **Monday, June 1** and ends **Friday, June 12** (working days only — no weekends). The team works Mon–Fri.

Your job: place every event on this calendar with a start time and a length, obeying the time-box maximums from Lecture 3.

```text
Week 1:  Mon Jun 1   Tue Jun 2   Wed Jun 3   Thu Jun 4   Fri Jun 5
Week 2:  Mon Jun 8   Tue Jun 9   Wed Jun 10  Thu Jun 11  Fri Jun 12
```

## Your task

In a scratch file `timeline.md`, build a schedule table like this and fill it in for the whole Sprint:

| Event | Day(s) | Start | Length | Inspects | Adapts |
|-------|--------|-------|--------|----------|--------|
| Sprint Planning | ? | ? | ? | ? | ? |
| Daily Scrum | ? | ? | ? | ? | ? |
| … | | | | | |

Constraints to honour:

1. **Sprint Planning** goes first, on the first day. Max 4h for a two-week Sprint.
2. **Daily Scrum** happens *every working day*, 15 minutes, same time and place. Count how many there are across the Sprint.
3. **Sprint Review** near the end, max 2h, with stakeholders.
4. **Sprint Retrospective** *after* the Review, max 1.5h, team only.
5. The **Sprint** itself is the container — note its fixed length.
6. There is **no gap** before the next Sprint: say when Sprint N+1's Planning begins.

## Steps

1. Place Planning Monday Jun 1 morning. Pick a concrete start (e.g., 09:30) and length within the box.
2. Pick a single daily Daily-Scrum time (e.g., 09:45) and assert it repeats every working day. How many Daily Scrums total? (Count the days — but decide whether the Planning day and the Review/Retro day also have one.)
3. Place the Review and Retro on the last day, Review before Retro, both within their boxes, not overlapping.
4. Fill the "Inspects / Adapts" columns from Lecture 3's table.
5. State the Sprint's fixed length and when the next Sprint's Planning starts.

## Expected result

A complete, non-overlapping calendar where Planning opens the Sprint, a 15-minute Daily Scrum repeats each working day, and the Review-then-Retro close it — all inside the time-boxes.

<details>
<summary>Answer key — one valid schedule</summary>

| Event | Day(s) | Start | Length | Inspects | Adapts |
|-------|--------|-------|--------|----------|--------|
| **The Sprint** | Mon Jun 1 → Fri Jun 12 | — | 2 weeks (fixed) | — | — |
| **Sprint Planning** | Mon Jun 1 | 09:30 | up to 4h (say 2.5h) | Product Backlog | Creates the Sprint Backlog (Goal + items + plan) |
| **Daily Scrum** | Every working day, Jun 1–12 | 09:45 | 15 min | Progress to the Sprint Goal | The day's plan (Sprint Backlog) |
| **Sprint Review** | Fri Jun 12 | 13:00 | up to 2h (say 1.5h) | The Increment (with stakeholders) | The Product Backlog / direction |
| **Sprint Retrospective** | Fri Jun 12 | 15:00 | up to 1.5h (say 1h) | How the team worked | The team's process |

**Daily Scrum count:** 10 working days (Jun 1, 2, 3, 4, 5, 8, 9, 10, 11, 12) → **10 Daily Scrums**. It's fine to hold one even on Planning day and Review day; teams vary, but the default is every working day. (Some teams skip the one on the first day since Planning just set the plan — either is defensible; state your choice.)

**No gap:** the next Sprint's Planning begins the *next working day* after Jun 12 — **Monday Jun 15** — because Sprints run back-to-back with no break.

**Common mistakes:** Review *after* Retro (wrong order — you retro on the process *after* inspecting the product); stretching Planning past 4h; forgetting weekends aren't working days; putting a gap week between Sprints.

</details>

## Done when…

- [ ] All five events placed with a start time and a length inside their time-boxes.
- [ ] Daily Scrum shown as recurring every working day, 15 min, and you counted them.
- [ ] Review is scheduled *before* Retro, both on the last day, not overlapping.
- [ ] The "Inspects / Adapts" columns are filled correctly for each event.
- [ ] You stated the Sprint's fixed length and when the next Sprint's Planning starts.

## Stretch

- Redraw the schedule for a **one-week** Sprint. Halve the time-boxes and note how much less room there is — this is why very short Sprints demand tight facilitation.
- Add a lightweight **Product Backlog refinement** slot mid-Sprint (it's not one of the five events). Where would you put it and why?
