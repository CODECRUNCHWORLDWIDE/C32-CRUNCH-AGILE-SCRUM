# Week 4 — Homework

Six problems, ~4 hours total. Commit each to your portfolio under `c32-week-04/homework/`. These reinforce the lectures and feed directly into the mini-project.

---

## Problem 1 — The hours-vs-points memo (30 min)

Your manager emails: *"Why can't the team just estimate in hours like everyone else? I need dates."* Write a **≤ 250-word reply** in `memo.md` that:

- Names **two** structural reasons hour estimates fail (from Lecture 1).
- Explains that you *will* provide dates — via velocity-based forecasting — without estimating in hours.
- Stays respectful and non-preachy. You're persuading a busy person, not lecturing them.

**Acceptance:** a reply under 250 words that a real manager would find reasonable, not dogmatic.

---

## Problem 2 — Build a reference set (30 min)

From any project you've worked on (or the Week-3 backlog), choose **three completed stories** to serve as reference stories at three sizes. In `references.md`:

- State each story, its point value (2 / 5 / 13 or similar), and 1–2 sentences on why it anchors that size well.
- Note one story you **rejected** as a reference and why (too big? too unusual? poorly understood?).

**Acceptance:** three anchors at distinct sizes, each justified, plus one rejected candidate.

---

## Problem 3 — Re-point under new information (30 min)

Take this story, originally pointed **3**:

> "Add a CSV export of a report." *(Assumed: we have the data in memory; just format and stream it.)*

For each new fact below, state the **new estimate** and one sentence of why, in `repoint.md`:

1. The report data isn't in memory; it requires a new, slow database query.
2. Legal requires the export to be **encrypted** and access-logged.
3. It turns out we already have a generic CSV-export helper used elsewhere.
4. The report can be **millions of rows**, so it must stream and paginate.

**Acceptance:** four re-estimates showing that **uncertainty and complexity**, not just effort, move the number.

---

## Problem 4 — Velocity forecasting drill (45 min)

A team's last six Sprints completed: **14, 22, 19, 21, 20, 23** points. In `forecast.md`:

1. Which value (if any) looks anomalous, and would you keep it? Justify.
2. Compute the rolling average over the last **3** and last **5** Sprints. Do they differ meaningfully?
3. A backlog is **120 points**. Give a forecast **range** (in Sprints) using your low/avg/high velocities.
4. Write the one-sentence forecast you'd give a stakeholder.

**Acceptance:** correct arithmetic, a forecast expressed as a range, and a plain-language stakeholder message.

---

## Problem 5 — Capacity for a messy week (45 min)

Compute the capacity, in `capacity.md`, for this Sprint using the person-days method (Lecture 3, §3.2):

```text
Team:          4 developers, 2-week Sprint (10 days each)
- Two developers attend a 2-day conference.
- One developer starts Wednesday of week 1 (available 6 of 10 days).
- A public holiday closes the office for 1 day (everyone).
- Ceremonies: ~1 day/person.
- Focus factor: 0.75.
- Conversion: ~0.7 points per effective person-day.
```

Show every subtraction, then convert to a **point capacity**. State how many points you'd actually *pull* and why it's below capacity.

**Acceptance:** shown arithmetic, a point capacity, and a pulled number below it with a one-line reason.

---

## Problem 6 — Reflection (30 min)

`reflection.md`, 300–400 words:

1. Before this week, how did you estimate work? Honestly.
2. Which idea landed hardest — that points aren't hours, that the *disagreement* is the value, or that forecast ≠ commitment? Why that one?
3. Where do you predict you'll *backslide* — sneaking hours back in, over-committing capacity, treating a forecast as a promise? Name your most likely failure mode.
4. What's one habit you'll carry into Week 5's live Sprint?

**Acceptance:** 300–400 words, specific and honest — "estimation is hard" is not a reflection.

---

## Time budget

| Problem | Time |
|--------:|----:|
| 1 | 30 min |
| 2 | 30 min |
| 3 | 30 min |
| 4 | 45 min |
| 5 | 45 min |
| 6 | 30 min |
| **Total** | **~3.5 h** |

After homework, ship the [mini-project](./mini-project/README.md) and take the [quiz](./quiz.md).
