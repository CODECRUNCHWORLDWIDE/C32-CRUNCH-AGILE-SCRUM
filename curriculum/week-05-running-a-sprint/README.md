# Week 5 — Running a Sprint

> *A sprint is not "two weeks of tickets." It's a short, bounded bet: one goal, a team that owns it, and a board that tells the truth about progress every single day. This week you learn to place that bet and defend it.*

Welcome to Week 5 of **C32 · Crunch Agile & Scrum**. Weeks 3 and 4 gave you a healthy backlog and a plan you can estimate. Now the sprint actually starts. By Sunday you will be able to write a Sprint Goal that a team can rally behind, run a Daily Scrum that isn't a status meeting, and drive the whole thing on a real **GitHub Projects** board with issues, columns, and a burndown you can read at a glance.

The through-line for the week: **the goal creates the commitment; the standup protects the commitment; the board makes the commitment visible.** Everything below is a variation on those three moves.

## Learning objectives

By the end of this week, you will be able to:

- **Write** a Sprint Goal that is a single outcome, not a list of tickets — and explain the commitment it creates.
- **Protect** a sprint from scope creep: know what "the Sprint Backlog is the Developers' to change" actually means, and where the line is.
- **Facilitate** a Daily Scrum in under 15 minutes that plans the next day of work instead of reporting on the last.
- **Name** the common standup anti-patterns — status theatre, the manager stand-up, the rabbit-hole — and defuse each.
- **Apply** a WIP (work-in-progress) limit and explain why "stop starting, start finishing" beats working on everything at once.
- **Build** a GitHub Projects board: columns that model your real flow, issues as sprint items, and a board view that a stakeholder can read.
- **Read** a burndown and a burnup chart well enough to tell "on track" from "in trouble" by mid-sprint.

## Standards this week meets

| Bar | What this week is measured against |
| --- | --- |
| University | `CS 3733` — Plan and run an iteration: set its goal, coordinate the team daily, and keep progress visible and current. |
| Industry | Run the board a team actually works from — issues carrying acceptance criteria and estimates, a work-in-progress limit you respect, and a daily re-plan the moment an item sticks. |
| Beyond the bar | The sprint is operated rather than described: five simulated days, one item deliberately stuck for two of them, a burndown updated each day and a board screenshot per day as the evidence the sprint was run — `mini-project/README.md` |

## Prerequisites

- **Weeks 1–4 of C32** complete. You should have a backlog of INVEST user stories and a first sprint's worth of estimates (story points, planning poker, a velocity guess).
- A free **GitHub account** and basic Git/GitHub familiarity (C31 Weeks 1–3, or equivalent). You will create issues and a Projects board this week.
- No paid tooling. Everything runs on the GitHub Free tier.

## Topics covered

- The Sprint Goal as a commitment device — one outcome, negotiable scope
- Scope creep vs. legitimate re-planning, and who gets to decide
- The Daily Scrum: purpose, the three-question trap, and better formats
- Anti-patterns: status theatre, the manager-run standup, WIP sprawl, the rabbit-hole
- WIP limits and flow: "stop starting, start finishing"
- GitHub Projects: fields, views, columns, issues-as-items, saved board layout
- Burndown and burnup intuition — what each shows and what each hides

## Weekly schedule

The schedule below adds up to approximately **24 hours**. Treat it as a target, not a contract.

| Day       | Focus                                      | Lectures | Exercises | Challenges | Quiz/Read | Homework | Mini-Project | Daily Total |
|-----------|--------------------------------------------|---------:|----------:|-----------:|----------:|---------:|-------------:|------------:|
| Monday    | The Sprint Goal + protecting the sprint    |   2h     |   1h      |    0h      |   0.5h    |   1h     |     0h       |    4.5h     |
| Tuesday   | The Daily Scrum + anti-patterns + WIP      |   2h     |   1.5h    |    0h      |   0.5h    |   1h     |     0h       |    5h       |
| Wednesday | Running the work on a GitHub Projects board|   2h     |   1.5h    |    0h      |   0.5h    |   1h     |     0h       |    5h       |
| Thursday  | Challenges (rescue + scope change)         |   0h     |   0h      |    2h      |   0.5h    |   1h     |     0h       |    3.5h     |
| Friday    | Mini-project build (board + first updates) |   0h     |   0h      |    0h      |   0h      |   0h     |     2.5h     |    2.5h     |
| Saturday  | Mini-project run (daily updates + review)  |   0h     |   0h      |    0h      |   0h      |   0h     |     2h       |    2h       |
| Sunday    | Quiz + reflection                          |   0h     |   0h      |    0h      |   1.5h    |   0h     |     0h       |    1.5h     |
| **Total** |                                            | **6h**   | **4h**    | **2h**     | **4h**    | **4h**   | **4.5h**     | **24h**     |

## How to navigate this week

Work the pieces in this order.

| # | File | What's inside | Time |
|--:|------|---------------|-----:|
| 1 | [README.md](./README.md) | This overview | 15m |
| 2 | [lecture-notes/01-the-sprint-goal.md](./lecture-notes/01-the-sprint-goal.md) | The Sprint Goal, the commitment it creates, and protecting scope | ~2h |
| 3 | [lecture-notes/02-the-daily-scrum.md](./lecture-notes/02-the-daily-scrum.md) | What the standup is for, anti-patterns, and WIP limits | ~2h |
| 4 | [lecture-notes/03-the-github-projects-board.md](./lecture-notes/03-the-github-projects-board.md) | Columns, issues as sprint items, and burndown/burnup intuition | ~2h |
| 5 | [exercises/exercise-01-write-a-sprint-goal.md](./exercises/exercise-01-write-a-sprint-goal.md) | Turn a raw backlog into one strong Sprint Goal | ~1h |
| 6 | [exercises/exercise-02-facilitate-a-daily-scrum.md](./exercises/exercise-02-facilitate-a-daily-scrum.md) | Run a scripted standup; learn what to listen for | ~1h |
| 7 | [exercises/exercise-03-build-a-sprint-board.md](./exercises/exercise-03-build-a-sprint-board.md) | Build a GitHub Projects board with issues and columns | ~1.5h |
| 8 | [challenges/challenge-01-rescue-an-off-track-sprint.md](./challenges/challenge-01-rescue-an-off-track-sprint.md) | Rescue a sprint that's off-track at the halfway point | ~1h |
| 9 | [challenges/challenge-02-handle-mid-sprint-scope-change.md](./challenges/challenge-02-handle-mid-sprint-scope-change.md) | Handle a stakeholder pushing a mid-sprint scope change | ~1h |
| 10 | [mini-project/README.md](./mini-project/README.md) | Build and run a GitHub Projects sprint board for one sprint | ~4.5h |
| 11 | [homework.md](./homework.md) | Practice tasks reinforcing the week | ~4h |
| 12 | [quiz.md](./quiz.md) | 13 self-check questions with an answer key | ~1h |
| 13 | [resources.md](./resources.md) | Official docs + curated further reading | — |

## By the end of this week you can…

- Take a messy backlog and a rough plan and produce **one Sprint Goal** the whole team would defend.
- Run a Daily Scrum that leaves the team with a **plan for today**, not a pile of status updates.
- Stand up a **GitHub Projects board** that models your flow and reads clearly to someone outside the team.
- Look at a burndown mid-sprint and decide, with reasons, whether to **hold, re-plan, or renegotiate scope**.

## Up next

[Week 6 — Review & Retrospective](../week-06-review-and-retrospective/) — the two events that close the sprint and feed the next one.

---

*If you find errors, please open an issue or PR.*
