# Challenge 1 — Model a quarter-long roadmap

**Time:** ~90 minutes. **Difficulty:** Medium.

## Scenario

Your product owner is presenting to stakeholders next week and needs *one screen* that shows the plan for the next quarter — roughly six two-week sprints. Not a spreadsheet of issues; a **roadmap** a non-engineer can read in thirty seconds and answer: what ships when, what's at risk, and what depends on what. You have the `crunchpay` project from the exercises. Build the roadmap.

## Your task

Model a **full quarter** (6 sprints, ~13 weeks) of work in the Projects roadmap layout, organized so the shape of the plan is legible at a glance.

## Constraints

- Use the **roadmap layout**, zoomed to **quarter**, driven by dates (an iteration field, or `Start` + `Target` date fields — your call).
- At least **4 epics/themes** (e.g., "Password reset", "Invoices v2", "Mobile polish", "Infra hardening"), each with 2–4 child items.
- At least **15 items** total spread across the six sprints — not all crammed into sprint 1.
- Group the roadmap into **swimlanes** by something meaningful (area, epic, or team).
- Show **sprint/milestone markers** on the timeline so sprint boundaries are visible.
- At least one item must visibly **span two sprints** (a bar longer than one iteration) to show a multi-sprint effort.
- Model at least one **dependency** — item B can't start until item A ships — and make it visible (via ordering, a note, or a "blocked-by" convention you define).

## Hints

<details>
<summary>Getting dates onto items</summary>

The roadmap needs date info per item. Two ways: assign each item to a **Sprint** iteration (bar spans the sprint dates), or add a `Start date` and `Target date` field pair and set both. Iterations are less typing; explicit date fields give you bars that span multiple sprints more naturally. You can even use both — iteration for the sprint, target date for the hard deadline.
</details>

<details>
<summary>Making it readable</summary>

- Group by epic (a single-select `Epic` field or an `area/*` label) so each theme is its own lane.
- Keep titles short — the bar shows the title; "Password reset flow" reads; "As a user I want to be able to reset my password via email" does not.
- Color helps: if you group by a single-select, GitHub colors the bars by option.
- Use the **quarter** zoom, not month, so all six sprints fit on one screen.
</details>

<details>
<summary>Showing a dependency</summary>

Projects has no native "depends on" arrow. Conventions that work: put the blocking item earlier in the same lane and add a `blocked` label to the dependent one until the blocker ships; or add a text field `Blocked by` referencing the issue number; or write it in the item body (`Blocked by #40`). Document whichever convention you pick.
</details>

## How success is judged

There's no single correct roadmap. A strong submission:

- **Reads in 30 seconds.** A stakeholder can point at "what ships in sprint 3" without help.
- **Is honestly phased.** Work is spread across the quarter, not fake-parallelized into sprint 1.
- **Shows structure.** Swimlanes group related work; markers show sprint edges; at least one multi-sprint bar and one dependency are visible.
- **Is defensible.** Your write-up explains *why* the order is what it is — what's sequenced by dependency, what by priority, what by capacity.

| Criterion | What "great" looks like |
|-----------|-------------------------|
| Legibility | A non-engineer reads the plan unaided |
| Phasing | 15+ items sensibly spread over 6 sprints |
| Structure | Swimlanes + markers + a multi-sprint bar + a dependency |
| Defensibility | Write-up justifies the sequencing |

## Deliverable

- A screenshot (or share link) of the roadmap zoomed to quarter.
- `ROADMAP.md`: the four+ epics, the sequencing logic, and how you modeled the dependency and the multi-sprint item.

## Why this matters

A roadmap is the artifact that connects sprint-level work (Weeks 5–6) to the quarter-level story stakeholders care about. Being able to produce one from the same board your team works in — no separate slide deck that goes stale the next day — is a superpower. In Week 8 you'll layer flow metrics on top of it.
