# Week 4 — Planning & Estimation

> **Goal:** By the end of this week you can size a backlog in **story points** against a reference story, run a **planning-poker** round that surfaces disagreement instead of hiding it, and use **velocity** and **capacity** to turn "how much can we do?" into an honest Sprint forecast — and you'll know exactly why estimating in hours quietly wrecks teams.

Week 3 taught you to write a healthy backlog of INVEST stories with acceptance criteria. A backlog full of well-formed stories is useless if nobody can answer the two questions every stakeholder eventually asks: *"How big is that?"* and *"When will it be done?"* This week is about answering both without lying.

The uncomfortable truth is that humans are terrible at estimating time and pretty good at estimating *relative size*. Agile estimation leans into that: instead of guessing hours, we compare stories to each other, express size in abstract points, and let the team's real throughput — velocity — do the forecasting. It feels strange the first time. By Friday it will feel obvious.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** why hour-based estimates are systematically over-optimistic, what "the flaw of averages" and the planning fallacy do to a schedule, and why relative estimation dodges both.
- **Define** a story point, choose an estimation scale (Fibonacci or t-shirt sizes), and anchor it to a **reference story** the whole team agrees on.
- **Facilitate** a planning-poker round: reveal simultaneously, discuss the outliers, re-vote, and know when to stop.
- **Calibrate** a team's scale so a 5 means the same thing on Tuesday as it did last month, and re-baseline when it drifts.
- **Compute** velocity from completed Sprints, use a rolling average as a forecast range, and separate **forecast** (what data predicts) from **commitment** (what the team agrees to).
- **Calculate** Sprint capacity from real availability (people, days, time-off, meetings) and select a Sprint Backlog that fits.
- **Run** a first Sprint Planning session end to end: a Sprint Goal, a set of selected items, and the capacity math that justifies the selection.

## Standards this week meets

| Bar | What this week is measured against |
| --- | --- |
| University | `ISM 4930` — Estimate work relatively and produce an iteration forecast from measured velocity and team capacity. |
| Industry | Give a stakeholder a delivery forecast you can defend with the team's own throughput data, and hold the line between a forecast and a commitment when they are read as the same thing. |
| Beyond the bar | A scripted estimation blow-up — one developer says 2, the other says 13 — that the learner has to mediate to a number both would sign, using the disagreement rather than the average as the output — `challenges/challenge-02-resolve-an-estimation-disagreement.md` |

## Prerequisites

- **Week 1–3 of C32** complete. You need a backlog of INVEST user stories with acceptance criteria — you'll estimate it this week.
- A free GitHub account. We use GitHub Issues and a Projects board as the "backlog"; a number field on the board holds points.
- No math beyond arithmetic and averages. No paid tools — a spreadsheet or a Markdown table is enough.

## Topics covered

- Why hours lie: the planning fallacy, over-optimism, and estimates read as commitments
- Relative sizing: comparison beats prediction
- Story points as a blend of effort + complexity + uncertainty (not "hours in disguise")
- Estimation scales: Fibonacci, modified Fibonacci, t-shirt sizes, and why the gaps grow
- Reference stories and anchoring a scale
- Planning poker: the mechanics, the psychology, and the anti-patterns
- Handling the outlier vote — the point of the whole exercise
- Velocity: definition, rolling averages, and forecasting as a *range*
- Capacity vs. velocity, and why a holiday week isn't a normal week
- Forecast vs. commitment, and the Sprint Goal that holds them together
- When *not* to estimate: #NoEstimates, spikes, and flow-based alternatives (a preview of Week 8)

## Weekly schedule

The schedule below adds up to approximately **24 hours**. Treat it as a target, not a contract — appropriately.

| Day       | Focus                                        | Lectures | Exercises | Challenges | Quiz/Read | Homework | Mini-Project | Daily Total |
|-----------|----------------------------------------------|---------:|----------:|-----------:|----------:|---------:|-------------:|------------:|
| Monday    | Why hours fail; the case for points          |    2h    |    1h     |     0h     |    0.5h   |   1h     |     0h       |    4.5h     |
| Tuesday   | Planning poker + calibrating a scale         |    2h    |    1.5h   |     0h     |    0.5h   |   1h     |     0h       |    5h       |
| Wednesday | Velocity, capacity, Sprint Planning          |    2h    |    1.5h   |     1h     |    0.5h   |   1h     |     0h       |    6h       |
| Thursday  | Challenges: defend and reconcile estimates   |    0h    |    0h     |     2h     |    0h     |   1h     |     1h       |    4h       |
| Friday    | Mini-project: estimate + first Sprint Plan   |    0h    |    0h     |     0h     |    0.5h   |   0h     |     3h       |    3.5h     |
| Saturday  | Quiz + reflection                            |    0h    |    0h     |     0h     |    1h     |   0h     |     0h       |    1h       |
| **Total** |                                              | **6h**   | **4h**    | **3h**     | **3.5h**  | **4h**   | **4h**       | **24h**     |

## How to navigate this week

Work the pieces in this order — each one feeds the next.

| # | File | What's inside | Time |
|---|------|---------------|------|
| 1 | [lecture-notes/01-relative-estimation-and-story-points.md](./lecture-notes/01-relative-estimation-and-story-points.md) | Why hours lie; what a story point actually measures | ~2h |
| 2 | [lecture-notes/02-planning-poker-and-calibration.md](./lecture-notes/02-planning-poker-and-calibration.md) | Planning poker, reference stories, Fibonacci vs. t-shirts | ~2h |
| 3 | [lecture-notes/03-velocity-capacity-and-sprint-planning.md](./lecture-notes/03-velocity-capacity-and-sprint-planning.md) | Velocity, capacity, forecast vs. commitment | ~2h |
| 4 | [exercises/exercise-01-point-a-backlog.md](./exercises/exercise-01-point-a-backlog.md) | Point a small backlog against a reference story | ~1h |
| 5 | [exercises/exercise-02-planning-poker-round.md](./exercises/exercise-02-planning-poker-round.md) | Run a solo-simulated poker round with rationale | ~1h |
| 6 | [exercises/exercise-03-velocity-and-capacity.md](./exercises/exercise-03-velocity-and-capacity.md) | Compute velocity and next-Sprint capacity from data | ~1h |
| 7 | [challenges/challenge-01-estimate-an-unfamiliar-backlog.md](./challenges/challenge-01-estimate-an-unfamiliar-backlog.md) | Estimate a backlog in a domain you don't know, and defend it | ~1h |
| 8 | [challenges/challenge-02-resolve-an-estimation-disagreement.md](./challenges/challenge-02-resolve-an-estimation-disagreement.md) | Mediate a 2-vs-13 blow-up between two "devs" | ~1h |
| 9 | [mini-project/README.md](./mini-project/README.md) | Estimate a backlog → produce a first Sprint Plan | ~4h |
| — | [homework.md](./homework.md) | Six practice problems reinforcing the week | ~4h |
| — | [quiz.md](./quiz.md) | 13 self-check questions + answer key | ~1h |
| — | [resources.md](./resources.md) | Curated official + high-quality external reading | — |

## By the end of this week you can…

- Say, in plain language, why "it'll take about three days" is a worse answer than "it's a 5, like the login story."
- Anchor a team on a reference story and point a fresh backlog in under an hour.
- Run planning poker and use the disagreement — not the average — as the valuable output.
- Turn a few Sprints of completed points into a forecast range you'd actually stake a date on.
- Do the capacity arithmetic for a real (imperfect) week with holidays and meetings.
- Write a one-line Sprint Goal and select a Sprint Backlog that the math supports.

## Up next

[Week 5 — Running a Sprint](../week-05-running-a-sprint/) — you have a plan; now you'll build the GitHub Projects board and actually run the Sprint against it.

---

*If you find errors, please open an issue or PR. Part of [C32 · Crunch Agile & Scrum](../../README.md) · GPL-3.0.*
