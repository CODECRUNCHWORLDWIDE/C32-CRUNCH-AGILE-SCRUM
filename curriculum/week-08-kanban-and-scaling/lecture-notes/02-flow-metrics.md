# Lecture 2 — Flow Metrics: Lead Time, Cycle Time, Throughput, WIP

> **Duration:** ~2 hours. **Outcome:** You can define lead time, cycle time, throughput, and WIP precisely, compute all four from a table of start/finish dates, state Little's Law and what it does and doesn't promise, and read a cumulative flow diagram well enough to diagnose a bottleneck from its shape.

## 1. Why measure flow at all

In Scrum you measured **velocity** — story points completed per sprint. Velocity is useful *inside one team over time*, but it has a well-known weakness: points are a subjective, team-local currency. You cannot compare Team A's 40 points to Team B's 40 points, and a team that wants to look faster can simply inflate its estimates. Velocity measures *estimated effort delivered*, not *time to deliver*.

Flow metrics measure something more honest and more customer-facing: **how long does it actually take for work to get through our system, and how much comes out the other end?** They're computed from timestamps, not opinions, so they resist gaming and travel across teams. This lecture covers the four you need. Everything here works whether you run Scrum or Kanban — flow metrics are not Kanban-exclusive, they're just where Kanban puts its attention.

## 2. The four metrics

Set up a shared mental model first. Picture every work item as a physical object entering a pipe on the left and leaving on the right. Two clocks matter and one counter matters.

| Metric | Definition | Unit | The question it answers |
|--------|------------|------|-------------------------|
| **Lead time** | Time from when an item is **requested** (enters the backlog) to when it is **delivered**. | days | "If I ask for something today, when will I get it?" (customer's question) |
| **Cycle time** | Time from when the team **starts work** on an item to when it is **delivered**. | days | "Once we pick it up, how long until it's done?" (team's question) |
| **Throughput** | Number of items **finished** per unit of time (per day, week, or sprint). | items / time | "How much are we actually shipping?" |
| **WIP** | Number of items **started but not yet finished** at a given moment. | items | "How much are we juggling right now?" |

### Lead time vs. cycle time — the distinction everyone fumbles

They differ only in the *start* clock:

- **Lead time** starts when the customer *asks* — the moment the item lands in the backlog.
- **Cycle time** starts when the team *begins working* — the moment it's pulled into "In Progress."

The gap between them is **queue time**: how long the request sat in the backlog before anyone touched it. If your lead time is 30 days but your cycle time is 3 days, your team is fast but your backlog is a 27-day waiting room — the fix is prioritization and intake, not making developers type faster. If lead time and cycle time are nearly equal, work starts almost the moment it's requested, and any slowness is in the doing.

```mermaid
flowchart LR
  A["Item requested"] -->|"Queue time"| B["Work started"]
  B -->|"Cycle time"| C["Item delivered"]
  A -.->|"Lead time"| C
```
*Lead time covers the whole wait; cycle time only starts once the team picks the item up.*

```
   requested            started                     delivered
      │                    │                            │
      ▼                    ▼                            ▼
      ├────────────────────┼────────────────────────────┤
      │◄─── queue time ───►│◄──────  cycle time  ──────►│
      │◄──────────────────  lead time  ──────────────────►│
```

Getting this right on a résumé, in an interview, or in a proposal is a fast credibility signal. Most people use "lead time" and "cycle time" interchangeably; you won't.

> **A note on definitions.** Some authorities (and some tools) draw the "requested" and "started" lines in slightly different places, and a few flip the two terms entirely. What matters is not the label but that you (a) are explicit about which two events you're measuring between, and (b) use the same definition consistently. State your definition, then compute.

## 3. Computing them from raw data

Say you track, for each finished item, the date it was requested, the date work started, and the date it was delivered:

| Item | Requested | Started | Delivered | Lead time | Cycle time |
|------|-----------|---------|-----------|----------:|-----------:|
| #101 | Mar 1 | Mar 3 | Mar 6 | 5 | 3 |
| #102 | Mar 1 | Mar 4 | Mar 9 | 8 | 5 |
| #103 | Mar 2 | Mar 5 | Mar 7 | 5 | 2 |
| #104 | Mar 3 | Mar 8 | Mar 12 | 9 | 4 |

- **Lead time** for #101 = `Mar 6 − Mar 1` = **5 days**. (Simple calendar subtraction; teams sometimes count only working days — pick one and be consistent.)
- **Cycle time** for #101 = `Mar 6 − Mar 3` = **3 days**.
- **Throughput** for this week = **4 items** delivered. If the week is Mar 1–7, then #104 (delivered Mar 12) falls in the *next* week — throughput is bucketed by the *delivery* date, so this week's throughput would be 3, not 4. Bucketing carefully is where beginners slip.
- **WIP** on, say, Mar 5 = items with `Started ≤ Mar 5 < Delivered` = #102 (started Mar 4, still open) and #103 (started Mar 5) → **2 items** in progress that day. #101 already delivered Mar 6? No — on Mar 5 #101 is still open too (delivered Mar 6), so WIP on Mar 5 is #101, #102, #103 = **3**.

### Averages lie; use percentiles

Do **not** report "average cycle time = 3.5 days" as a promise. Cycle-time distributions are almost always right-skewed — most items are fast, a few are catastrophically slow, and the average hides the tail. Report **percentiles** instead:

- **50th percentile (median):** "half our items finish in ≤ 4 days."
- **85th percentile:** "85% of our items finish in ≤ 9 days." This is the number you give a stakeholder as a service-level expectation, because it's a promise you keep 85% of the time.
- **95th percentile:** the near-worst case, useful for spotting how bad the tail gets.

"We deliver 85% of requests within 9 days" is an honest, defensible commitment. "Our average is 3.5 days" is a number that will make you a liar the first time a gnarly item takes three weeks.

## 4. Little's Law

Little's Law is the one equation in this course. For a system in a stable state (roughly: as much work leaves as arrives, over the window you're looking at):

```
Average WIP = Average Throughput × Average Cycle Time
```

Or, rearranged to the form you'll use most:

```
Average Cycle Time = Average WIP ÷ Average Throughput
```

Read that second form out loud. **Cycle time is WIP divided by throughput.** This is *why* limiting WIP works. If your throughput is roughly fixed by team capacity (it usually is, short-term), then cutting WIP in half cuts cycle time in half. You deliver each item twice as fast not by working harder but by *starting less at once*.

### A worked example

A team finishes about **5 items per week** (throughput). They currently have **20 items in progress** (WIP). Then:

```
Cycle time ≈ WIP / Throughput = 20 / 5 = 4 weeks
```

Every item takes about a month, on average, to get through. Now they impose a WIP limit and drive WIP down to **10**:

```
Cycle time ≈ 10 / 5 = 2 weeks
```

Same team, same throughput, half the cycle time — purely from limiting how much is open at once. That is the entire business case for WIP limits, in three lines of arithmetic.

### What Little's Law does NOT promise

Be honest about its assumptions, because people oversell it:

- It's an **average over a stable period**, not a guarantee for any single item.
- "Stable" matters: if arrivals wildly exceed departures (WIP is exploding), the law doesn't give you a meaningful cycle time.
- It assumes items that enter eventually leave (nothing is abandoned mid-flight, or you account for it).
- It says nothing about *why* throughput is what it is — it won't fix a broken deployment pipeline.

It's a lens, not a magic wand. But it's a lens that makes the value of WIP limits undeniable, which is exactly why this lecture spends time on it.

## 5. The cumulative flow diagram (CFD)

The CFD is the single most information-dense chart in flow-based process work. It plots, for each day, the **cumulative count of items in each workflow state**, as stacked bands over time.

```
count
  ▲
  │                                          ┌──── Backlog (arrivals)
  │                                    ┌──────┘
  │                              ┌─────┘   ┌── In Progress
  │                        ┌─────┘   ┌─────┘
  │                  ┌─────┘   ┌─────┘  ┌── Done (departures)
  │            ┌─────┘   ┌─────┘  ┌─────┘
  │      ┌─────┘   ┌─────┘  ┌─────┘
  └──────┴─────────┴────────┴──────────────► time
```

You read it by looking at **band width** and **band slope**:

| What you look at | What it tells you |
|------------------|-------------------|
| **Vertical width of a band** at a point in time | The **WIP** in that state right now. A widening band = work piling up in that stage. |
| **Vertical gap between the top line and bottom line** | Total **lead time** in flight (approximate, read horizontally). |
| **Horizontal distance** between the "arrived" curve and the "departed" curve | Approximate **lead time** for work at that level. |
| **Slope of the top band** (arrivals) | The rate work is **entering** the system. |
| **Slope of the bottom band** (departures / Done) | **Throughput** — the rate work is **leaving**. |

### Diagnosing from the shape

- **Healthy CFD:** bands are roughly **parallel** and of **stable width**. Arrivals and departures rise at similar slopes; WIP stays bounded. This is what "good flow" looks like.
- **A widening band** for one stage: a **bottleneck**. Work is arriving into that stage faster than it leaves. If "In Progress" balloons while "Review" is a thin line, review is starving — or dev is over-starting.
- **A flattening "Done" band** (its slope goes near-horizontal): throughput has **stalled** — the team stopped finishing things. Time to investigate.
- **A steepening "Backlog/arrivals" band** while departures hold steady: demand is outrunning capacity; the backlog and lead time will grow without bound. Either add capacity or cut intake.

The CFD turns "the team feels slow lately" into "the In-Progress band has been widening for three weeks and the Done slope flattened on the 12th." That's the difference between a hunch and a diagnosis.

## 6. Where the data comes from (free tools)

You do not need a paid analytics product for any of this.

- **GitHub Projects Insights** (Projects v2) can chart items by status over time and gives you basic cumulative views for free.
- For full control, **export your board to CSV** and compute in a spreadsheet — a `Delivered − Started` column for cycle time, a `Delivered − Requested` column for lead time, a `COUNTIF` by delivery-week for throughput, and a pivot for the CFD. You'll do exactly this in Exercise 2.
- Spreadsheet percentile functions: `PERCENTILE(range, 0.85)` gives your 85th-percentile cycle time in Google Sheets, LibreOffice Calc, and Excel alike.

## 7. Check yourself

- In one sentence each, define lead time, cycle time, throughput, and WIP.
- Your lead time is 21 days and your cycle time is 4 days. What is broken, and where would you look first?
- Why report the 85th-percentile cycle time instead of the average?
- State Little's Law in the "cycle time =" form. A team ships 8 items/week with 24 in progress — what's their approximate cycle time, and what happens if they cap WIP at 12?
- On a CFD, what does a *widening* band for one stage mean? What does a *flattening* Done line mean?
- Name one thing Little's Law does **not** promise.

If you can answer all six, move to Lecture 3.

## Further reading

- **"When Will It Be Done?" and "Actionable Agile Metrics for Predictability" — Daniel Vacanti** (the standard references on flow metrics): overview at <https://actionableagile.com/>
- **The Kanban Guide — flow metrics section:** <https://kanban.university/kanban-guide/>
- **Atlassian — "Understand your team's velocity" and flow:** <https://www.atlassian.com/agile/project-management/metrics>
- **GitHub Docs — Projects insights and charts:** <https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project>
