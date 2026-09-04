# Week 7 — GitHub Projects in Practice

> **Goal:** Turn a pile of issues into a system that runs itself. By Sunday you can design a label + milestone scheme that scales, build board / table / roadmap views over the same items, and wire up built-in automation so cards move without anyone dragging them — all on a real GitHub Projects board you can hand to a team.

Weeks 5 and 6 taught you to *run* a sprint and *close the loop* with a review and retro. You did it with a board you mostly moved by hand. That works for one team for one sprint. It does not scale, and every manual step is a step someone forgets. Week 7 is where the board grows up: a labeling scheme with rules, milestones that map to releases and sprints, multiple saved views onto one dataset, a quarter-long roadmap, and automation that does the boring parts. This is the "GitHub Projects, properly" week that every other tool (Jira, Linear, Asana) is trying to be — except this one is free and lives next to your code.

## Learning objectives

By the end of this week you will be able to:

- **Design** a label taxonomy (type / priority / status / area) that stays legible past 200 issues, and know why a flat list of 40 random labels does not.
- **Use** milestones as releases *and* as sprints — with due dates, progress bars, and a burndown you can read.
- **Explain** the difference between classic Projects and the new Projects, and why the new one is a database with views, not a board.
- **Build** three views over one project: a sprint **board**, a triage **table** with custom fields, and a **roadmap** driven by dates or iterations.
- **Add** custom fields — single-select, iteration, number, date — and know which field type each job needs.
- **Configure** built-in workflows: auto-add matching issues, set status on close, archive done items — no GitHub Actions required.
- **Automate** the harder cases with `actions/add-to-project` and the `gh` CLI + GraphQL when the built-ins run out.
- **Read** the Insights charts: a burn-up, a status breakdown, and a custom chart by priority.

## Standards this week meets

| Bar | What this week is measured against |
| --- | --- |
| University | `CS 3300` — Coordinate a team's work through version control and an issue-tracking system. |
| Industry | Set up the tracker a team will inherit from you: a label and milestone scheme still legible past two hundred issues, board, table and roadmap views over one dataset, and enough automation that the board maintains itself. |
| Beyond the bar | Triage is automated three tiers deep — issue-template default labels, an Actions workflow on `issues: [opened]`, then the Projects GraphQL API through `gh` when the built-ins run out — `challenges/challenge-02-issue-triage-automation.md` |

## Prerequisites

- A free **GitHub account** and the **`gh` CLI** installed and authenticated (`gh auth login`). Check with `gh auth status`.
- A repo you own to practice on — the sprint board repo from Week 5 is ideal. If you don't have one, `gh repo create c32-practice --public --clone` gets you started in ten seconds.
- Comfort with issues, labels, and a Scrum board from Weeks 2–6. You do **not** need to know GraphQL; we build up to it.

Everything this week uses the **free tier**. Projects, unlimited issues, milestones, and the built-in automation workflows are all free on public *and* private repos.

## Topics covered

- The three-axis label scheme: `type/*`, `priority/*`, `area/*`, plus a few status/meta labels — and label colors that mean something.
- Milestones as sprints vs. milestones as releases; due dates, the progress bar, and the built-in burndown.
- Classic Projects (deprecated) vs. the new Projects (a spreadsheet with superpowers).
- Layouts: **board**, **table**, **roadmap** — and that they are *views*, not copies.
- Custom field types: text, number, date, single-select, **iteration**.
- Saved views, grouping, sorting, slicing, and filtering with the project's query syntax.
- Built-in workflows (Project → Settings → Workflows) and where they stop.
- `actions/add-to-project` and a first taste of the Projects GraphQL API via `gh`.
- Insights: current charts, historical charts, burn-up, and one custom chart.

## Weekly schedule

The schedule adds up to roughly **24 hours**. Treat it as a target, not a contract.

| Day       | Focus                                       | Lectures | Exercises | Challenges | Quiz/Read | Homework | Mini-Project | Daily Total |
|-----------|---------------------------------------------|---------:|----------:|-----------:|----------:|---------:|-------------:|------------:|
| Monday    | Labels + milestones that scale              |    1.5h  |    1h     |     0h     |    0.5h   |   0.5h   |     0h       |     3.5h    |
| Tuesday   | The new Projects: boards, tables, fields    |    1.5h  |    1.5h   |     0h     |    0.5h   |   0.5h   |     0h       |     4h      |
| Wednesday | Automation, roadmaps, insights              |    1.5h  |    1.5h   |     0h     |    0.5h   |   0.5h   |     0h       |     4h      |
| Thursday  | Roadmap challenge                           |    0h    |    0h     |     1.5h   |    0h     |   0.5h   |     1h       |     3h      |
| Friday    | Triage-automation challenge                 |    0h    |    0h     |     1.5h   |    0h     |   0.5h   |     1h       |     3h      |
| Saturday  | Mini-project (stand up + automate a board)  |    0h    |    0h     |     0h     |    0h     |   0h     |     4h       |     4h      |
| Sunday    | Quiz + reflection                           |    0h    |    0h     |     0h     |    1.5h   |   0h     |     1h       |     2.5h    |
| **Total** |                                             | **4.5h** | **4h**    | **3h**     | **2.5h**  | **2.5h** | **7h**       | **24h**     |

## How to navigate this week

Work top to bottom. The lectures teach the *why*; the exercises give you the reps; the challenges have no single right answer; the mini-project ties it together.

| # | File | What's inside | Time |
|---|------|---------------|-----:|
| 1 | [lecture-notes/01-issues-labels-milestones.md](./lecture-notes/01-issues-labels-milestones.md) | A label scheme that scales; milestones as releases and sprints | 1.5h |
| 2 | [lecture-notes/02-github-projects-boards-views.md](./lecture-notes/02-github-projects-boards-views.md) | The new Projects: boards, tables, custom fields, saved views | 1.5h |
| 3 | [lecture-notes/03-automation-roadmaps-insights.md](./lecture-notes/03-automation-roadmaps-insights.md) | Built-in workflows, the roadmap layout, and the charts | 1.5h |
| 4 | [exercises/exercise-01-label-milestone-scheme.md](./exercises/exercise-01-label-milestone-scheme.md) | Design + create a label and milestone scheme for a project | 1h |
| 5 | [exercises/exercise-02-build-project-views.md](./exercises/exercise-02-build-project-views.md) | Build board, table, and roadmap views over one project | 1.5h |
| 6 | [exercises/exercise-03-built-in-automation.md](./exercises/exercise-03-built-in-automation.md) | Turn on auto-add and status-on-close automation | 1.5h |
| 7 | [challenges/challenge-01-quarter-roadmap.md](./challenges/challenge-01-quarter-roadmap.md) | Model a quarter-long roadmap in Projects | 1.5h |
| 8 | [challenges/challenge-02-issue-triage-automation.md](./challenges/challenge-02-issue-triage-automation.md) | Automate an issue-triage workflow end to end | 1.5h |
| 9 | [mini-project/README.md](./mini-project/README.md) | Stand up + automate a real board for a sample product | 4h |
| — | [homework.md](./homework.md) | Five practice tasks (~2.5h) | 2.5h |
| — | [quiz.md](./quiz.md) | 12 self-check questions + answer key | 1h |
| — | [resources.md](./resources.md) | Official docs + curated further reading | — |

## By the end of this week you can…

- Stand up a GitHub Projects board for a product and explain every field on it.
- Write a label + milestone scheme you'd be happy to inherit six months later.
- Build board, table, and roadmap views that answer different questions from the same data.
- Automate auto-add, status-on-close, and archive so the board maintains itself.
- Read a burn-up and a status chart and say what they mean for the sprint.

## Up next

[Week 8 — Kanban & Scaling](../week-08-kanban-and-scaling/) — the capstone: flow metrics, WIP limits, Scrum vs. Kanban, and choosing a process you can defend.

---

*If you find errors, please open an issue or PR.*
