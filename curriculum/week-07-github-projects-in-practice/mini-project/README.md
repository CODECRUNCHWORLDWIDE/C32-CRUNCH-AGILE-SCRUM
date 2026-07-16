# Mini-Project — Stand up and automate a real GitHub Projects board

> Take a sample product from "a repo with some issues" to "a self-running GitHub Projects board" — labels, milestones, custom fields, multiple views, automation, a roadmap, and a burn-up. The board a real team could pick up and run a sprint on tomorrow.

**Estimated time:** 6–7 hours, best spread across Thursday–Saturday.

This is the capstone of Week 7. Everything from the three lectures and the exercises lands in one artifact: a **fully-configured, automated project** for a product of your choice. It's the deliverable because it forces you to make every decision a real Scrum Master makes when setting up a team's board — and to defend those decisions in writing.

---

## Pick a product

Use one of these, or your own real project:

- **`crunchpay`** — the payments app from the exercises (auth, billing, ui, api, infra).
- **`crunchcal`** — a shared calendar app (events, sharing, notifications, sync).
- **A repo you actually own** — your strongest option; the board stays useful after the course.

Whatever you pick, it needs a repo you control and at least **20 issues** (write them — a backlog of realistic user stories and bugs is part of the work).

---

## Deliverable

A GitHub Project (the new Projects) plus a `mini-project/` directory in your portfolio containing:

1. `SETUP.md` — every command and click that built the board, in order, so it's reproducible.
2. `labels.sh` — the scripted label scheme.
3. `AUTOMATION.md` — each automation, its trigger, its effect.
4. `screenshots/` — board view, roadmap view, and one Insights chart.
5. `RETRO.md` — a short reflection: what you'd do differently, where automation helped, where it got in the way.

---

## Requirements

Your board must have all of the following. This is the checklist a reviewer runs.

### Metadata (from Lecture 1)
- A scripted, idempotent **label scheme** with `type/*`, `priority/*`, `area/*` axes + meta labels.
- At least **three milestones** — model them as sprints, with due dates.
- **20+ issues**, each with one label per axis and a milestone.

### The project (from Lecture 2)
- One project holding all 20+ issues.
- Custom fields: **`Status`**, **`Priority`** (single-select), **`Estimate`** (number), **`Sprint`** (iteration).
- **At least four saved views**: a **sprint board** (`iteration:@current`), a **triage table** (`no:priority`), a **roadmap** (quarter zoom, swimlanes), and one more of your choice (e.g., "My work" or "Bugs by priority").

### Automation (from Lecture 3)
- **Item added → Status: Todo.**
- **Item closed / PR merged → Status: Done.**
- **Auto-archive** stale Done items.
- **Auto-add** at least one class of issue (e.g., `type/bug`) to the board.
- Evidence that each fires (a card that moved on its own; a bug that auto-added).

### Insights (from Lecture 3)
- The default **burn-up** chart configured for the current sprint.
- One **custom chart** (e.g., open issues by priority), saved.

---

## Milestones (suggested pacing)

### Phase 1 — Backlog + metadata (Thursday, ~2h)
- Write/import 20+ realistic issues.
- Run `labels.sh`; create the sprint milestones; label and milestone every issue.
- **Checkpoint:** `gh issue list --milestone "Sprint 1" --label priority/p0` returns the right issues.

### Phase 2 — Project + fields + views (Friday, ~2h)
- Create the project, add all issues, add the four custom fields.
- Fill in fields in the table view.
- Build the four+ views.
- **Checkpoint:** editing an item in one view shows in another.

### Phase 3 — Automation + roadmap + insights (Saturday, ~2h)
- Enable all four automations; test each with a real action.
- Build the roadmap view (quarter, swimlanes, markers).
- Configure the burn-up and one custom Insights chart.
- **Checkpoint:** close an issue from the CLI and watch its card move to Done unattended.

### Phase 4 — Document + reflect (Saturday, ~1h)
- Write `SETUP.md`, `AUTOMATION.md`, `RETRO.md`; capture screenshots.
- Re-read `SETUP.md` and confirm someone could rebuild the board from it alone.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Metadata quality | 20% | Clean 3-axis label scheme, scripted; sprints as milestones; every issue tagged |
| Views | 20% | 4+ purposeful views; each answers a distinct question; roadmap is legible |
| Automation | 25% | 4 automations enabled *and demonstrably firing*; board maintains itself |
| Fields | 10% | Status/Priority/Estimate/Iteration all present and used |
| Insights | 10% | Burn-up + one custom chart, correctly scoped to the sprint |
| Documentation | 15% | `SETUP.md` is truly reproducible; `RETRO.md` is honest and specific |

---

## Stretch goals

- Add a **Tier 2** `actions/add-to-project` workflow spanning two repos.
- Add a keyword-based **triage Action** (from Challenge 2) that escalates P0s.
- Wire the burn-up chart's share link into the repo README so progress is public.
- Give the board to a friend and have them run a mock sprint on it; note what confused them.

---

## Why this matters

This board *is* the course's promise: "run a full Scrum team on a real GitHub Projects board." Everything before Week 7 fed into being able to build this; Week 8 will teach you to read the flow metrics coming off it. Keep the board — reuse it for your next hackathon or side project, and you'll never again start a project as an unsorted pile of issues.

---

When done: push everything and start [Week 8 — Kanban & Scaling](../../week-08-kanban-and-scaling/), the capstone.
