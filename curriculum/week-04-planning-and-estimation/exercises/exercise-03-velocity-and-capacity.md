# Exercise 3 — Compute velocity and next-Sprint capacity

**Goal:** Turn raw Sprint data into a velocity, a forecast *range*, and a capacity-adjusted plan for the next Sprint. By the end, the arithmetic that connects points to dates is automatic.

**Estimated time:** ~45–60 minutes.

You are the Scrum Master for team **"Kestrel"**: 5 developers, two-week Sprints. Below is real (if invented) data. Do the math in `solution.md`, showing your work.

## The data

### Completed-work log (points that met the Definition of Done)

| Sprint | Committed (planned) | Completed (Done) | Notes |
|-------:|--------------------:|-----------------:|-------|
| 1 | 25 | 16 | New team; over-committed |
| 2 | 20 | 19 | — |
| 3 | 20 | 22 | Cleared a backlog of small stories |
| 4 | 22 | 20 | One 8-pt story slipped to 90%, scored 0 |
| 5 | 22 | 21 | — |

### Next Sprint (Sprint 6) availability

- 5 developers, 10 working days each in the Sprint.
- **Priya** is on PTO for 4 of the 10 days.
- **Marco** is on-call and effectively ~50% available for the whole Sprint.
- Everyone loses ~1 day to Scrum ceremonies (planning, standups, review, retro).
- The team's measured **focus factor** is **0.75**.

## Part A — Velocity

1. **Why is Sprint 1 an outlier?** Explain in one sentence, and decide whether to include it in your rolling average. (Hint: a brand-new team's first Sprint is usually noise.)
2. Compute the **rolling average velocity** over the **last 3 Sprints** (Sprints 3–5).
3. State the **observed range** (min and max) over those same three Sprints.
4. In Sprint 4, an 8-point story was "90% done." How many points did it contribute to velocity, and why?

## Part B — Forecast

The Product Owner has a refined epic worth **75 points** of estimated stories.

5. Using your average velocity, give the **expected** number of Sprints to finish it.
6. Using the low and high of your observed range, give a **forecast range** (in Sprints).
7. Write the one-sentence message you'd give a stakeholder — the honest version, not a single false-precision date.

## Part C — Capacity for Sprint 6

8. Compute Sprint 6 capacity with the **person-days method** (Lecture 3, §3.2): gross person-days → subtract ceremonies, Priya's PTO, and Marco's on-call → apply the focus factor. Show each subtraction.
9. Your person-days aren't points yet. Kestrel's history says a normal 5-dev Sprint delivers ~21 points from ~30 effective person-days — i.e. **~0.7 points per effective person-day**. Convert your Sprint-6 effective person-days into a **point capacity**.
10. Sanity-check against the *proportional* method: what fraction of a normal Sprint is Sprint 6, and does `avg_velocity × that_fraction` land near your answer to Q9? Note any gap.

## Expected result (check your arithmetic)

<details>
<summary>Reveal after attempting</summary>

**Part A**
1. Sprint 1: new team over-committed (25) and finished 16 — first-Sprint noise. **Exclude it** from the rolling average.
2. Rolling avg (S3–S5): (22 + 20 + 21) / 3 = **21 points**.
3. Observed range: **20 (low) to 22 (high)**.
4. **0 points.** Velocity counts only work that meets the Definition of Done; 90% done is not done.

**Part B**
5. 75 / 21 ≈ 3.57 → **~4 Sprints** (expected).
6. Optimistic 75 / 22 ≈ 3.4 → 4; pessimistic 75 / 20 = 3.75 → 4. Range is tight: **4 to ~4 Sprints** (round the pessimistic up to be safe → say **"about 4, possibly 5 if velocity dips"**).
7. e.g. *"Based on our recent pace, this epic is likely ~4 Sprints (about 8 weeks). We'll re-forecast each Sprint as real numbers come in."*

**Part C**
8. Person-days:
   - Gross: 5 × 10 = **50**
   - Ceremonies: −1 × 5 = **−5**
   - Priya PTO: **−4**
   - Marco on-call (~50% of 10 days): **−5**
   - Net = 50 − 14 = **36 person-days**
   - Focus factor 0.75: 36 × 0.75 = **27 effective person-days**
9. 27 × 0.7 ≈ **19 points** of capacity for Sprint 6.
10. Proportional: a normal Sprint's effective person-days ≈ 5×10 − 5(ceremonies) = 45, ×0.75 ≈ 34; Sprint 6 has 27, so ≈ **27/34 ≈ 0.79** of normal. 21 × 0.79 ≈ **17 points**. Both methods land in the **~17–19** band — pull ~**17–18**, leaving slack. The small gap is just rounding + which overheads each method double-counts; either is fine as a planning number.

</details>

## Done when…

- [ ] You excluded Sprint 1 with a stated reason and computed a rolling average over the last 3 Sprints.
- [ ] You reported velocity as a number **and** an observed range, not a single figure.
- [ ] You correctly scored the 90%-done story as **0**.
- [ ] Your forecast is expressed as a **range of Sprints** with a plain-language stakeholder message.
- [ ] You computed Sprint-6 capacity two ways and they land in the same ballpark (~17–19 pts).
- [ ] You'd pull **fewer** points than raw capacity, and you can say why (slack for surprises).

## Stretch

- Recompute the rolling average over the **last 5 Sprints including Sprint 1**. How much does the outlier drag it down? This is why teams drop early/anomalous Sprints.
- Plot the 5 completed values as a tiny sparkline or bar chart (any tool). Is velocity **stable enough** to forecast from? What would "not stable enough" look like?
- Marco's on-call ends and Priya returns. Recompute a "normal" Sprint's capacity and compare.

## Submission

Commit `solution.md` to your portfolio under `c32-week-04/exercise-03/`.
