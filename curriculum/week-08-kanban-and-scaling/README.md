# Week 8 — Kanban & Scaling (Capstone)

> *Scrum is not the goal. A team that ships steadily, learns fast, and can explain its own process is the goal. This week you learn the other major way to get there — Kanban — how to measure flow honestly, how to choose between them, and how the industry pretends to "scale Agile." Then you defend a full process of your own.*

Welcome to the final week of **C32 · Crunch Agile & Scrum**. For seven weeks you have run Scrum: roles, backlog, estimation, sprints, reviews, retrospectives, a real GitHub Projects board. Week 8 widens the lens. Scrum is one framework, not the framework. Kanban is the other one worth knowing cold, and the two share more DNA than the internet's tribal arguments suggest.

By Sunday you will be able to look at a real team, read its flow, and make a defensible call: Scrum, Kanban, or a hybrid — and you'll be able to say *why* without hand-waving. You'll also be able to sit in a room where someone proposes "let's adopt SAFe" and respond with something better than a shrug or a sneer.

This is the **capstone week**. The mini-project is the capstone of the whole course: you choose and defend a complete process for a specific team.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** what Kanban is — visualize work, limit work-in-progress (WIP), manage flow, make policies explicit — and how it differs from Scrum (no fixed-length sprints, no prescribed roles, continuous flow instead of timeboxes).
- **Define and compute** the four core flow metrics: lead time, cycle time, throughput, and WIP — and read a cumulative flow diagram (CFD).
- **Apply Little's Law** to reason about why limiting WIP shortens cycle time.
- **Choose** between Scrum, Kanban, and a hybrid ("Scrumban") for a described team, and justify the choice against that team's actual constraints.
- **Assess** the honest trade-offs of the major scaling frameworks — SAFe, LeSS, Scrum@Scale — without the marketing and without the reflexive contempt.
- **Write** a professional process proposal that a real team lead would accept.

## Standards this week meets

| Bar | What this week is measured against |
| --- | --- |
| University | `CS 2340` — Compare software process models and justify the one chosen for a given project's constraints. |
| Industry | Write the process proposal a new team lead is expected to produce in their first weeks: framework, board, work-in-progress limits, metrics and cadence, with the alternatives ruled out by name rather than ignored. |
| Beyond the bar | Flow is measured instead of asserted — lead time, cycle time, throughput and work-in-progress computed from raw start and finish dates, sanity-checked against Little's Law, and read off a cumulative flow diagram — `exercises/exercise-02-compute-flow-metrics.md` |

## Prerequisites

- **C32 Weeks 1–7** complete. You have run at least one sprint on a GitHub Projects board, written INVEST stories, estimated with points, and facilitated a retro. This week assumes all of that.
- A free **GitHub account** with a Project (Projects v2) you can experiment on.
- A spreadsheet tool for the metrics exercise — Google Sheets, LibreOffice Calc, or Excel. All free options work.

## Topics covered

- The three practices at the heart of Kanban: visualize, limit WIP, manage flow — and the three that make a mature system (make policies explicit, feedback loops, improve collaboratively).
- Push vs. pull systems, and why "starting" work is easy but "finishing" work is what matters.
- Lead time vs. cycle time — the difference is customer-facing vs. team-facing, and it trips up almost everyone.
- Throughput as the honest velocity, and why it's more stable than story points across teams.
- The cumulative flow diagram: reading band width (WIP) and band slope (arrival/departure rates) at a glance.
- Little's Law (`WIP = Throughput × Cycle Time`) and what it does and does not promise.
- A decision framework for Scrum vs. Kanban vs. Scrumban.
- Scaling honestly: what SAFe, LeSS, and Scrum@Scale actually propose, where each fits, and the failure modes of all three.

## Weekly schedule

The schedule below adds up to approximately **26 hours**. It is the lightest lecture week and the heaviest project week — that's deliberate. Treat it as a target.

| Day       | Focus                                       | Lectures | Exercises | Challenges | Quiz/Read | Homework | Mini-Project | Daily Total |
|-----------|---------------------------------------------|---------:|----------:|-----------:|----------:|---------:|-------------:|------------:|
| Monday    | Kanban: visualize, limit WIP, manage flow    |    2h    |    1.5h   |     0h     |    0.5h   |   1h     |     0h       |     5h      |
| Tuesday   | Flow metrics + the cumulative flow diagram   |    2h    |    2h     |     0h     |    0.5h   |   1h     |     0h       |     5.5h    |
| Wednesday | Scrum vs. Kanban + scaling frameworks        |    2h    |    1.5h   |     1h     |    0.5h   |   1h     |     0h       |     6h      |
| Thursday  | Challenges + start the capstone proposal     |    0h    |    0h     |     1.5h   |    0.5h   |   0h     |     1.5h     |     3.5h    |
| Friday    | Capstone proposal — draft                    |    0h    |    0h     |     0h     |    0h     |   0h     |     3h       |     3h      |
| Saturday  | Capstone proposal — polish + rubric self-check|    0h    |    0h     |     0h     |    0h     |   0h     |     2h       |     2h      |
| Sunday    | Quiz + course reflection                     |    0h    |    0h     |     0h     |    0.5h   |   0h     |     0h       |     0.5h    |
| **Total** |                                             | **6h**   | **5h**    | **3.5h**   | **3h**    | **3h**   | **8.5h**     | **26h**     |

## How to navigate this week

Work the pieces in this order.

| # | File | What's inside | Time |
|---|------|---------------|-----:|
| 1 | [lecture-notes/01-kanban-visualize-limit-flow.md](./lecture-notes/01-kanban-visualize-limit-flow.md) | What Kanban is; visualize work, limit WIP, manage flow; how it differs from Scrum | ~2h |
| 2 | [lecture-notes/02-flow-metrics.md](./lecture-notes/02-flow-metrics.md) | Lead time, cycle time, throughput, WIP; Little's Law; reading a cumulative flow diagram | ~2h |
| 3 | [lecture-notes/03-scrum-vs-kanban-and-scaling.md](./lecture-notes/03-scrum-vs-kanban-and-scaling.md) | Choosing Scrum vs. Kanban vs. Scrumban; an honest tour of SAFe, LeSS, Scrum@Scale | ~2h |
| 4 | [exercises/exercise-01-build-a-kanban-board.md](./exercises/exercise-01-build-a-kanban-board.md) | Build a Kanban board with explicit WIP limits on GitHub Projects | ~1.5h |
| 5 | [exercises/exercise-02-compute-flow-metrics.md](./exercises/exercise-02-compute-flow-metrics.md) | Compute lead/cycle time and throughput from sample data | ~2h |
| 6 | [exercises/exercise-03-choose-a-process.md](./exercises/exercise-03-choose-a-process.md) | Pick Scrum/Kanban/hybrid for a described team, with rationale | ~1.5h |
| 7 | [challenges/challenge-01-convert-scrum-to-kanban.md](./challenges/challenge-01-convert-scrum-to-kanban.md) | Convert a struggling Scrum team to Kanban and justify it | ~1.5h |
| 8 | [challenges/challenge-02-argue-safe-adoption.md](./challenges/challenge-02-argue-safe-adoption.md) | Argue for or against adopting SAFe at a growing company | ~1.5h |
| 9 | [mini-project/README.md](./mini-project/README.md) | **Capstone** — choose and defend a full process for a specific team | ~8.5h |
| — | [homework.md](./homework.md) | Practice tasks across the week | ~3h |
| — | [quiz.md](./quiz.md) | 12 self-check questions with an answer key | ~0.5h |
| — | [resources.md](./resources.md) | Curated official docs + high-quality further reading | — |

## By the end of this week you can…

- Draw and staff a Kanban board with WIP limits and explicit policies, on GitHub Projects, for free.
- Compute lead time, cycle time, and throughput from raw start/finish dates, and sanity-check them with Little's Law.
- Read a cumulative flow diagram and diagnose a bottleneck from the shape alone.
- Decide Scrum vs. Kanban vs. Scrumban for a real team and defend it in one paragraph.
- Explain SAFe, LeSS, and Scrum@Scale to a skeptical engineer honestly — trade-offs, not slogans.
- Deliver a written process proposal good enough to hand to a team lead on day one of a new job.

## Up next

This is the last week of C32. When your capstone is committed, you have finished the course — you can run a full Agile team and choose the right process for it. Natural next steps: pair this with [C31 · Crunch Version Control](../../../C31-CRUNCH-VERSION-CONTROL/) if you haven't, and take everything you built here into your next hackathon or internship.

---

*Part of the Code Crunch Worldwide open curriculum · GPL-3.0 · If you find errors, please open an issue or PR.*
