# Lecture 3 — Velocity, capacity, and running Sprint Planning

> **Duration:** ~2 hours. **Outcome:** You can compute velocity from finished Sprints, forecast with a rolling *range* instead of a single number, adjust for a specific Sprint's capacity, and run a Sprint Planning session that produces a Sprint Goal, a selected Sprint Backlog, and the math that justifies it — while keeping *forecast* and *commitment* firmly separate.

Points measure size. Time is money. This lecture is the bridge: how a team turns "we sized 40 points of work" into "we'll likely finish it in 3–4 Sprints," and how it decides what to pull into the *next* Sprint without over- or under-committing.

## 1. Velocity: the team's measured throughput

**Velocity** is the number of story points a team **completes** — meets the Definition of Done — in a Sprint. Two words carry all the weight:

- **Completes:** not started, not "90% done," not in review. Done. A half-finished 8-point story contributes **0** to velocity, not 4. Partial credit is the single most common way teams corrupt their own data.
- **Their:** velocity belongs to one team on one cadence. It is a *measurement*, not a target, not a KPI, and never a cross-team comparison.

You don't set velocity; you **observe** it. After each Sprint, sum the points of the stories that met the Definition of Done. That's the Sprint's velocity.

```text
Sprint 1: completed 18 pts   (a 5 slipped and scored 0)
Sprint 2: completed 22 pts
Sprint 3: completed 20 pts
Sprint 4: completed 21 pts
```

## 2. Forecasting: a range, not a number

Because velocity varies Sprint to Sprint, forecasting with a single number is the point-value illusion from Lecture 1 all over again. Forecast with a **rolling average** and a **range**.

Take the last 3–5 Sprints and use the **average**, plus a low/high band from the actual min and max:

```text
Last 4 Sprints:   18, 22, 20, 21
Average:          (18+22+20+21) / 4 = 20.25  →  ~20 pts
Range observed:   18 (low)  …  22 (high)
```

Now forecasting an epic. Suppose a feature is **80 points** of refined, estimated stories:

```text
Optimistic (high velocity 22):  80 / 22 = 3.6  → 4 Sprints
Expected  (avg velocity 20):    80 / 20 = 4.0  → 4 Sprints
Pessimistic (low velocity 18):  80 / 18 = 4.4  → 5 Sprints
```

You tell the stakeholder: **"4 to 5 Sprints"**, not "4 Sprints." That range *is* the honesty. It communicates the uncertainty the point estimate was designed to preserve.

| Concept | Definition | Common mistake |
|---------|------------|----------------|
| Velocity | Points completed (Done) per Sprint | Counting partially-done work |
| Rolling average | Mean of the last 3–5 Sprints | Using a single lucky Sprint |
| Forecast range | Backlog ÷ [low, avg, high] velocity | Reporting one date as certain |
| Yesterday's Weather | "Assume next Sprint ≈ recent average" | Assuming steady improvement |

**"Yesterday's Weather"** (from Extreme Programming) is the simplest useful heuristic: the best predictor of next Sprint's velocity is the *recent average*, not the best you ever did and not the amount you wish you could do.

### 2.1 Why you don't use velocity for the first few Sprints

A new team has no velocity history, so early forecasts are guesses. Expect 2–3 Sprints of noise before the rolling average stabilizes. Don't promise dates off Sprint 1's number. Also: **don't compare velocity across teams, and don't set velocity as a target** — the instant velocity becomes a goal, people inflate estimates to "go faster," and the number stops meaning anything (Goodhart's Law in miniature).

## 3. Capacity: this specific, imperfect Sprint

Velocity is your *typical* output. **Capacity** is how much this *particular* Sprint can actually hold, given who's around. A normal Sprint ≈ your average velocity. But real Sprints have holidays, PTO, on-call rotations, a conference, a new hire ramping up. Capacity adjusts the forecast for reality.

You can reason about capacity two ways. Most teams do a light version of both.

### 3.1 The proportional method (fast)

If the team is at, say, **80% of normal availability** this Sprint (someone's out two of ten days), scale the average velocity:

```text
Average velocity:        20 pts
Availability this Sprint: 80%
Capacity estimate:        20 × 0.80 = 16 pts
```

Pull ~16 points, not 20.

### 3.2 The person-days method (explicit)

Sometimes you want the arithmetic laid out — useful for a first Sprint with no velocity yet. Count available person-days, subtract known overhead:

```text
Team: 4 developers, 2-week Sprint = 10 working days each
Gross person-days:        4 × 10          = 40 person-days

Subtract:
  Ceremonies (planning, standups, review, retro) ≈ 1 day/person  = -4
  Alice on PTO 3 days                                            = -3
  Bob on-call (assume ~50% available for 5 days)                 = -2.5
Net available person-days:                            40 - 9.5   = 30.5

Focus factor (interruptions, context-switching): assume ~0.75
Effective person-days:                 30.5 × 0.75  ≈ 23 person-days
```

The **focus factor** (roughly 0.6–0.8 for most teams) accounts for the fact that nobody does eight pure hours of feature work per day. If you have historical data, use *your* measured factor instead of guessing.

> Capacity is a *sanity check on the forecast*, not a second estimation system. Don't drown Sprint Planning in a spreadsheet. A quick "are we roughly a normal Sprint, or a light one?" is usually enough once velocity is stable.

```mermaid
flowchart LR
  A["Velocity average of recent Sprints"] --> B["Capacity adjusted for this Sprint availability"]
  B --> C["Sprint Backlog selection stop near capacity"]
```
*How measured velocity narrows down to what one specific Sprint can hold.*

## 4. Forecast vs. commitment — the distinction that saves teams

This is the most important idea in the lecture, and the one most often botched.

- **Forecast:** what the data *predicts* the team can complete. Derived from velocity and capacity. It is a *probability statement*: "we'll likely finish ~18–22 points."
- **Commitment:** what the team *agrees to pursue* — expressed as the **Sprint Goal**, not as a line-item guarantee of every story.

The 2011 revision of the Scrum Guide deliberately **replaced "commit" with "forecast"** for the Sprint Backlog, precisely because teams were treating the selected stories as an iron promise and then cutting corners (or hiding bad news) to hit an arbitrary number. Modern Scrum: the team **commits to the Sprint Goal** — the *outcome* — and **forecasts** the set of backlog items it believes will achieve it. If a story turns out bigger than thought, the team renegotiates *scope* with the Product Owner while protecting the *Goal*.

| | Forecast | Commitment |
|---|----------|-----------|
| What it is | Predicted throughput (points) | The Sprint Goal (outcome) |
| Based on | Velocity + capacity | Team agreement on value |
| If reality differs | Expected; adjust next time | Renegotiate scope, protect the Goal |
| Read as a promise? | **No** | Yes — to *pursue the goal*, not to ship every ticket |

Confusing these two is how "Agile" turns into "waterfall with standups": a fixed scope, a fixed date, and a team punished for the variance everyone knew existed.

## 5. Running Sprint Planning end to end

Sprint Planning is the Scrum event that starts the Sprint. Timebox: **up to 8 hours for a one-month Sprint** (usually ~2 hours for a two-week Sprint). It answers three questions — the structure comes straight from the Scrum Guide.

### Topic 1 — *Why* is this Sprint valuable? → the Sprint Goal

The Product Owner proposes how the product could increase in value. The team crafts a single, concise **Sprint Goal**: one sentence naming the outcome, not a list of tickets.

- ✅ "A returning user can reset their own password without contacting support."
- ❌ "Do stories #41, #42, #43, and start #44." (That's a task list, not a goal.)

The Goal gives the Sprint coherence and is the thing you protect when scope wobbles.

### Topic 2 — *What* can be Done this Sprint? → select the Sprint Backlog

The Developers — and only the Developers — decide how many top-of-backlog items to pull in. This is where the week's math lands:

```text
Average velocity:            20 pts
This Sprint's capacity:      ~16 pts (someone's on PTO — Section 3.1)

Select from the top of the refined, prioritized backlog until you
reach ~16 points, and stop:

  #41  Password-reset request form      5
  #42  Reset-token email + expiry       5
  #43  New-password page + validation   3
  #44  Rate-limit reset requests        2
  --------------------------------------
  Total selected                       15 pts   ✓ fits under 16
  (#45 "audit-log the reset" = 5 → does NOT fit; leave it)
```

Only pull items that are **ready** (clear acceptance criteria, sized, no blocking unknowns) and that **serve the Sprint Goal**. A story unrelated to the Goal is a candidate to leave out even if it "fits."

### Topic 3 — *How* will the work get done? → the plan

The Developers break the selected stories into the tasks needed to meet the Definition of Done. This produces the **Sprint Backlog** = Sprint Goal + selected items + the plan to deliver them. Task-level breakdown is the team's own business; it doesn't need points.

```mermaid
flowchart TD
  A["Topic 1 PO proposes value, team crafts the Sprint Goal"] --> B["Topic 2 Developers select the Sprint Backlog using velocity and capacity"]
  B --> C["Topic 3 Developers plan the tasks to reach Definition of Done"]
```
*The three questions Sprint Planning answers, in order.*

### A note on the Definition of Done

Everything above assumes a shared **Definition of Done** — the checklist a story must satisfy to count as complete (tests pass, reviewed, merged, deployed to staging, docs updated…). Without it, "done" is subjective and velocity is meaningless. We built it in Week 2; Sprint Planning *relies* on it.

## 6. A full worked example

```text
Team "Peregrine": 4 devs, 2-week Sprints.
Velocity history:      19, 23, 21, 22   → avg ≈ 21, range 19–23
This Sprint: Dev out 4 of 10 days → ~90% availability
Capacity:              21 × 0.90 ≈ 19 pts

Sprint Goal:
  "A user can sign in with Google in addition to email/password."

Selected (top of backlog, all ready, all serve the Goal):
  Configure Google OAuth app + secrets      3
  'Sign in with Google' button + redirect   5
  Handle OAuth callback + create session     5
  Link Google identity to existing account   3
  ------------------------------------------
  Total                                     16 pts   ✓ under 19, room for surprises

Left out (doesn't fit or doesn't serve the Goal):
  Sign in with GitHub    8   (next Sprint)
  Profile-page redesign  5   (unrelated to Goal)

Forecast to stakeholders:
  "We're targeting Google sign-in this Sprint (2 weeks). GitHub
   sign-in is the likely next Sprint. Both providers: ~2–3 Sprints."
```

Notice: the team pulled 16 against a capacity of 19, leaving slack for the inevitable surprise. **Filling capacity to 100% is a rookie move** — there's no room for the bug, the interruption, or the underestimate, and you blow the Goal.

## 7. Check yourself

- A team finishes an 8-point story to 90%. How many points does it add to velocity? Why?
- You have velocities 15, 19, 17, 18. Give a forecast *range* for a 70-point epic.
- What's the difference between velocity and capacity? Give a concrete case where they diverge.
- The Scrum Guide swapped "commit" for "forecast." What real-world failure was that change fixing?
- In Sprint Planning, who decides how many items enter the Sprint Backlog — and who does *not*?
- Your capacity is 20 points. Why might selecting exactly 20 be a mistake?

Nail all six and you're ready to estimate a real backlog and build a Sprint Plan — that's the exercises, challenges, and mini-project.

## Further reading

- **Scrum Guide 2020 — the Sprint Planning event:** <https://scrumguides.org/scrum-guide.html#sprint-planning>
- **Mountain Goat Software — "Velocity" (Mike Cohn):** <https://www.mountaingoatsoftware.com/agile/scrum/scrum-tools/velocity>
- **Atlassian Agile Coach — "Sprint Planning":** <https://www.atlassian.com/agile/scrum/sprint-planning>
