# Exercise 2 — Compute Lead Time, Cycle Time, and Throughput

**Goal:** Take a table of finished work items and compute all four flow metrics by hand in a spreadsheet — lead time, cycle time, throughput, and a Little's Law sanity check — plus percentiles instead of misleading averages.

**Estimated time:** ~2 hours.

## The sample data

Below are 12 completed items from a team's board. All dates are in 2026. Copy this into a spreadsheet (Google Sheets, LibreOffice Calc, or Excel — all free/available). Put `Requested`, `Started`, and `Delivered` in real date columns so subtraction works.

| Item | Requested | Started | Delivered |
|------|-----------|---------|-----------|
| A-01 | Apr 1 | Apr 2 | Apr 5 |
| A-02 | Apr 1 | Apr 3 | Apr 9 |
| A-03 | Apr 2 | Apr 4 | Apr 7 |
| A-04 | Apr 2 | Apr 8 | Apr 10 |
| A-05 | Apr 3 | Apr 5 | Apr 21 |
| A-06 | Apr 6 | Apr 9 | Apr 12 |
| A-07 | Apr 7 | Apr 10 | Apr 13 |
| A-08 | Apr 8 | Apr 12 | Apr 16 |
| A-09 | Apr 9 | Apr 15 | Apr 19 |
| A-10 | Apr 12 | Apr 16 | Apr 20 |
| A-11 | Apr 13 | Apr 18 | Apr 24 |
| A-12 | Apr 15 | Apr 19 | Apr 22 |

> Note A-05: requested Apr 3, delivered Apr 21. That's your tail item — watch what it does to the average vs. the percentile.

## Part A — Lead time and cycle time per item (30 min)

Add two columns:

- `Lead time = Delivered − Requested`
- `Cycle time = Delivered − Started`

(Use plain calendar-day subtraction. In a spreadsheet, subtracting two date cells gives days directly.)

Fill in all 12 rows. Then answer in a file `metrics.md`:

1. Which item has the **longest lead time**? The longest **cycle time**? Are they the same item?
2. For A-04, lead time is longer than its cycle time by a noticeable gap. What does that gap represent, and where would you look to fix it?

## Part B — Averages vs. percentiles (25 min)

Compute, for **cycle time**:

- the **average**: `=AVERAGE(cycle_range)`
- the **median (50th pct)**: `=PERCENTILE(cycle_range, 0.5)`
- the **85th percentile**: `=PERCENTILE(cycle_range, 0.85)`

In `metrics.md`:

1. Report all three numbers.
2. A-05 took far longer than the rest. Compare how much it moves the **average** versus the **median**. Which is more honest to quote to a stakeholder, and why?
3. Write the one-sentence service-level expectation you'd actually promise, using the 85th-percentile number ("We deliver X% of items within N days").

## Part C — Throughput (20 min)

Throughput is items **delivered** per time bucket. Bucket by **week**, using these week windows:

- Week 1: Apr 1–7
- Week 2: Apr 8–14
- Week 3: Apr 15–21
- Week 4: Apr 22–28

Count how many items were **delivered** in each week (use the `Delivered` date, not `Started`). A `COUNTIFS` on the delivered-date column against each week's start/end works well.

In `metrics.md`, report the four weekly throughput numbers and the **average weekly throughput** across the four weeks.

## Part D — Little's Law sanity check (25 min)

Little's Law: `Cycle Time ≈ WIP ÷ Throughput`.

1. Take your **average weekly throughput** from Part C (call it T, in items/week).
2. Estimate **average WIP**: for a rough estimate, pick a mid-month date (say Apr 12) and count items where `Started ≤ Apr 12 < Delivered`. That's your WIP snapshot.
3. Compute `WIP ÷ T`. That gives an expected cycle time **in weeks** — multiply by 7 for days.
4. Compare that predicted cycle time to your **measured average cycle time** from Part B (converted to weeks). In `metrics.md`, note whether they're in the same ballpark, and give one reason they might differ (hint: the data covers a short, not-perfectly-stable window, and A-05 is an outlier).

## Expected result

A spreadsheet with per-item lead/cycle times, percentile stats, weekly throughput, and a Little's Law estimate — plus `metrics.md` answering every prompt above in prose.

## Done when…

- [ ] All 12 items have correct lead time and cycle time values.
- [ ] Average, median, and 85th-percentile cycle times are computed and reported.
- [ ] You explained why the percentile is more honest than the average for A-05's data.
- [ ] Weekly throughput (all four weeks + average) is computed by delivery date.
- [ ] A Little's Law estimate is computed and compared to the measured cycle time, with one reason for any gap.

## Stretch

- Build a rough **cumulative flow diagram**: for each day Apr 1–24, count cumulative items that have reached `Requested`, `Started`, and `Delivered`, then make a stacked area chart. Describe its shape.
- Recompute cycle-time percentiles **excluding A-05**. How much does one outlier move the 85th percentile? What does that tell you about small samples?

## Submission

Commit the spreadsheet (export as `.csv` or `.xlsx`) and `metrics.md` to your portfolio under `c32-week-08/exercise-02/`.
