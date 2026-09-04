# C32 · Crunch Agile & Scrum

> A free, open-source **8-week Agile & Scrum track** for engineers who can build software but have never run the *process* around it. From "why did waterfall fail?" to running a full Scrum team on a real GitHub Projects board — user stories, sprint planning, estimation, standups, reviews, retrospectives, and the Kanban and scaling ideas beyond Scrum. The course that turns a coder into a teammate.

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)
[![Scrum · Kanban · GitHub Projects](https://img.shields.io/badge/stack-Scrum_·_Kanban_·_GitHub_Projects-2463EB.svg)](#stack)
[![Built in the open](https://img.shields.io/badge/built-in%20the%20open-2463EB.svg)](https://github.com/CODECRUNCHWORLDWIDE)

C32 is a Tier-1 professional-skills course (8 weeks). It's deliberately hands-on: you don't just read about Scrum, you run sprints on a GitHub Projects board with real issues, estimates, and retrospectives. This is the "how teams actually work" course that every hackathon, internship, and first job assumes you already know.

---

## Standards & equivalency

> C32 stands in for a university course in Agile development and Scrum, and for the delivery-process half of a university software engineering course.

**University equivalent.** Two courses, because C32 sits across both.

- **Agile Development and Scrum** — `ISM 4930`, `CS 3733`, `SE 359`. Coverage: full. Every outcome of that course is taught here, and every one of them is assessed.
- **Software Engineering** — `CEN 4010`, `CS 3300`, `CS 2340`. Coverage: partial. Partial means one specific thing here: C32 teaches the *process* half of that course — the roles on a team that ships, version control and issue tracking, planning and estimation, running an iteration, reviewing it and changing how the team works — and it does **not** teach requirements engineering and formal specification, nor does it run the term-long team project with an outside stakeholder that such a course is built around. Both gaps are named again at the bottom of this section.

C32 carries no credit, no transcript entry, no accreditation and no proctored exam. The equivalence is one of **content and skill**: what an accredited section teaches, taught here at the same depth or deeper, and assessed. What a registrar records is not something an open repository can give you.

| University outcome | Where this course teaches it | Depth |
| --- | --- | --- |
| `ISM 4930` · `CS 3733` — Explain the motivation for iterative, incremental delivery and state the values and principles behind it | [Week 01](curriculum/week-01-why-agile/) | deeper |
| `ISM 4930` · `CS 3733` — Describe the roles, artifacts and events of an Agile framework and explain how they form one inspect-and-adapt loop | [Week 02](curriculum/week-02-the-scrum-framework/) | same |
| `ISM 4930` · `CS 3733` — Capture requirements as user stories with acceptance criteria and maintain an ordered product backlog | [Week 03](curriculum/week-03-backlog-and-user-stories/) | deeper |
| `ISM 4930` · `CS 3733` — Estimate work relatively and produce an iteration forecast from measured velocity and team capacity | [Week 04](curriculum/week-04-planning-and-estimation/) | deeper |
| `ISM 4930` · `CS 3733` — Plan and run an iteration: set its goal, coordinate the team daily, and keep progress visible and current | [Week 05](curriculum/week-05-running-a-sprint/) | deeper |
| `ISM 4930` · `CS 3733` — Conduct an iteration review and a retrospective, and act on the results to change how the team works | [Week 06](curriculum/week-06-review-and-retrospective/) | deeper |
| `CEN 4010` · `CS 3300` · `CS 2340` — Coordinate a team's work through version control and an issue-tracking system | [Week 07](curriculum/week-07-github-projects-in-practice/) | same |
| `CEN 4010` · `CS 3300` · `CS 2340` — Compare software process models and justify the one chosen for a given project's constraints | [Week 08](curriculum/week-08-kanban-and-scaling/) | deeper |
| `CEN 4010` · `CS 3300` · `CS 2340` — Elicit, analyse and specify requirements, and record them in a specification document | [Week 03](curriculum/week-03-backlog-and-user-stories/) | lighter |
| `CEN 4010` · `CS 3300` · `CS 2340` — Deliver a term-long team project with an outside stakeholder, from requirements through to a working system | [Week 08](curriculum/week-08-kanban-and-scaling/) | lighter |

Every row above points at a week that **assigns work** on that outcome — an exercise, a challenge, homework, a quiz item or the mini-project — not merely a week that mentions it. The two `lighter` rows are the declared gaps, repeated at the bottom of this section and in the ledger.

**The industry bar.** C32 ships almost no code. Its deliverables are ceremonies, backlogs, boards, forecasts and written artifacts, so each clause of the bar is met in that medium, and where the usual form of the clause does not apply the substitute is stated rather than implied.

| What the job expects | Where this course does it |
| --- | --- |
| Work lands as a commit in a repository you own, not a doc in a chat thread | Every mini-project ends by committing its artifacts to a portfolio repo — [`curriculum/week-05-running-a-sprint/mini-project/README.md`](curriculum/week-05-running-a-sprint/mini-project/README.md) asks for `sprint-goal.md`, `standup-log.md`, `burndown.md` and `review.md` under `c32-week-05/mini-project/` |
| You read work you did not produce and form a judgement on it | [`curriculum/week-02-the-scrum-framework/challenges/challenge-01-diagnose-broken-scrum.md`](curriculum/week-02-the-scrum-framework/challenges/challenge-01-diagnose-broken-scrum.md) — a team's own account of its process, diagnosed violation by violation, each with a named fix |
| Tests exist, and the way to run them is written down | This course produces no program, so there is no test suite to run and we do not pretend otherwise. The substitute is the same in kind: every mini-project closes with an acceptance-criteria checklist the learner ticks against the artifact, and every quiz publishes its answer key on the same page — [`curriculum/week-08-kanban-and-scaling/mini-project/README.md`](curriculum/week-08-kanban-and-scaling/mini-project/README.md) |
| Failure is taught from real output, not invented examples | The failure cases are the ones teams actually produce, quoted as a teammate would describe them: a 45-minute status standup run by a manager, a sprint marked done with testing "later", a retro that has turned into blame — [`curriculum/week-06-review-and-retrospective/challenges/challenge-01-fix-a-blame-retro.md`](curriculum/week-06-review-and-retrospective/challenges/challenge-01-fix-a-blame-retro.md) |
| Tooling is used the way a team uses it | GitHub Issues, labels, milestones, Projects custom fields and saved views, the `gh` CLI, an Actions workflow on `issues: [opened]`, and the Projects GraphQL API — [`curriculum/week-07-github-projects-in-practice/challenges/challenge-02-issue-triage-automation.md`](curriculum/week-07-github-projects-in-practice/challenges/challenge-02-issue-triage-automation.md) |
| The output is portfolio-grade, and written for a stranger | The capstone is a process proposal a team lead could act on without you in the room — team profile, framework choice with alternatives ruled out, board, WIP limits, metrics and cadence — [`curriculum/week-08-kanban-and-scaling/mini-project/README.md`](curriculum/week-08-kanban-and-scaling/mini-project/README.md) |
| The professional task is named, not implied | Every week carries a `Standards this week meets` block whose Industry row states the task somebody is paid to do — [`curriculum/week-01-why-agile/README.md`](curriculum/week-01-why-agile/README.md) |

**Beyond both bars.** Clearing the two floors is entry, not success. Open any of these and check it in under a minute.

| What we add | Which bar it beats | Where it lives |
| --- | --- | --- |
| Every exercise, challenge and quiz question publishes its worked answer on the same page, folded under the question — nothing withheld until a deadline | both | [`curriculum/week-01-why-agile/quiz.md`](curriculum/week-01-why-agile/quiz.md) |
| The course makes the learner build the strongest case against its own subject, naming where fixed-scope contracts, regulated systems and small solo work make Agile the wrong call | university | [`curriculum/week-01-why-agile/challenges/challenge-02-argue-against-agile.md`](curriculum/week-01-why-agile/challenges/challenge-02-argue-against-agile.md) |
| The learner finishes holding a public board and a written process proposal anyone can open, instead of a grade only a registrar can see | both | [`curriculum/week-08-kanban-and-scaling/mini-project/README.md`](curriculum/week-08-kanban-and-scaling/mini-project/README.md) |
| Triage is automated three tiers deep — issue-template defaults, an Actions workflow, then the Projects GraphQL API when the built-ins run out | industry | [`curriculum/week-07-github-projects-in-practice/challenges/challenge-02-issue-triage-automation.md`](curriculum/week-07-github-projects-in-practice/challenges/challenge-02-issue-triage-automation.md) |
| An honest tour of the scaling frameworks — SAFe, LeSS, Scrum@Scale — with the failure modes of each named rather than sold | both | [`curriculum/week-08-kanban-and-scaling/lecture-notes/03-scrum-vs-kanban-and-scaling.md`](curriculum/week-08-kanban-and-scaling/lecture-notes/03-scrum-vs-kanban-and-scaling.md) |
| Retrospective action items are tracked as real issues with named owners, carried into the next sprint and then measured, so the learner finds out whether the change worked | industry | [`curriculum/week-06-review-and-retrospective/challenges/challenge-02-measure-retro-impact.md`](curriculum/week-06-review-and-retrospective/challenges/challenge-02-measure-retro-impact.md) |

**Gaps we declare.** Against the software engineering outcome set, two: C32 does not teach requirements engineering and formal specification — Week 3 stops at user stories and acceptance criteria — and it does not run the term-long team project with an outside stakeholder that such a course is built around; the capstone is a written process proposal for a team, not a delivered system. Against the Agile and Scrum outcome set, none.

---

## Pathway summary

- **Full-time:** 8 weeks · ~24 hrs/week · ~192 hours
- **Working-engineer pace:** 4 months · ~12 hrs/week
- **Evening pace:** 8 months · ~6 hrs/week

See [`SYLLABUS.md`](SYLLABUS.md).

---

## What you will be able to do at the end of 8 weeks

- **Explain why Agile exists** — the failure modes of big-batch/waterfall delivery, the Agile Manifesto's four values and twelve principles, and where Agile does *not* fit.
- **Run the Scrum framework** end to end: the three accountabilities (Product Owner, Scrum Master, Developers), three artifacts, and five events.
- **Write a healthy product backlog**: user stories with the INVEST heuristic, acceptance criteria, and splitting stories that are too big.
- **Plan and estimate a sprint**: story points, planning poker, velocity, and capacity — and why estimating in hours goes wrong.
- **Facilitate the sprint events**: sprint planning, the daily scrum, sprint review, and a retrospective people actually want to attend.
- **Run it all on GitHub Projects**: issues, labels, milestones, a sprint board, automation, roadmaps, and insights.
- **Choose the right tool**: Scrum vs. Kanban, flow metrics (lead/cycle time, WIP limits), and an honest look at scaling frameworks (SAFe, LeSS).

---

## Curriculum (8 weeks)

| Week | Topic | You leave able to… |
|------|-------|--------------------|
| 1 | [Why Agile](curriculum/week-01-why-agile/) | Explain waterfall's failure modes and the Agile Manifesto. |
| 2 | [The Scrum Framework](curriculum/week-02-the-scrum-framework/) | Name every role, artifact, and event and how they connect. |
| 3 | [Backlog & User Stories](curriculum/week-03-backlog-and-user-stories/) | Write INVEST stories with acceptance criteria and split them. |
| 4 | [Planning & Estimation](curriculum/week-04-planning-and-estimation/) | Estimate with points, run planning poker, and track velocity. |
| 5 | [Running a Sprint](curriculum/week-05-running-a-sprint/) | Facilitate a sprint goal, standups, and a GitHub Projects board. |
| 6 | [Review & Retrospective](curriculum/week-06-review-and-retrospective/) | Run a demo and a retro that produces real action items. |
| 7 | [GitHub Projects in Practice](curriculum/week-07-github-projects-in-practice/) | Automate issues, labels, milestones, and roadmaps. |
| 8 | [Kanban & Scaling](curriculum/week-08-kanban-and-scaling/) | Choose Scrum vs. Kanban and read flow metrics (capstone). |

---

## How to navigate a week

Every week folder holds the same structure:

- **`README.md`** — the week overview + how the pieces fit + the week's goal.
- **`lecture-notes/`** — 3 lectures (~1.5–2 hrs each), the conceptual core.
- **`exercises/`** — 3 short, guided reps.
- **`challenges/`** — 2 open-ended problems.
- **`mini-project/`** — one artifact that ties the week together (often a board, doc, or facilitation guide).
- **`homework.md`**, **`quiz.md`**, **`resources.md`** — practice, self-check, and further reading.

---

## Stack

GitHub Projects, GitHub Issues, and a free GitHub account. No paid tools — everything a real team needs is in GitHub. Pairs naturally with [C31 · Crunch Version Control](../C31-CRUNCH-VERSION-CONTROL/).

---

*Part of the Code Crunch Worldwide open curriculum · GPL-3.0 · [Browse all courses](https://codecrunchglobal.vercel.app/courses)*
