# Mini-Project — Facilitate a full retrospective and produce a tracked action-item list

> Run a complete Sprint Retrospective from scratch — pick a format, facilitate all five phases with real people, and walk out with a shortlist of SMART, owned action items tracked on a GitHub Projects board. This is the week's capstone: everything from the three lectures, applied once, for real.

**Estimated time:** ~3 hours, spread across facilitation prep, the session itself, and write-up.

This mini-project produces one artifact: a **retro facilitation pack** — the plan you ran, the notes you gathered, and the tracked action-item list with owners — good enough that someone else on your team could pick it up and run the next retro from it.

---

## Deliverable

A directory in your portfolio `c32-week-06/mini-project/` containing:

1. `facilitation-plan.md` — the format you chose, why, and your timeboxed five-phase agenda.
2. `retro-record.md` — what actually happened: gathered data, insights/root causes, dot-vote results.
3. `action-items.md` — the final SMART, owned action items, each linked to a tracked GitHub issue.
4. `reflection.md` — a short honest write-up of how the facilitation went and what you'd do differently.

You'll also leave real artifacts *outside* the portfolio: GitHub issues labeled `retro-action`, added to a sprint board.

---

## Requirements

- **Real people.** Facilitate with at least two others — your study group, a real team, or classmates running a shared project. A solo "retro" doesn't exercise the facilitation skills this project is testing.
- **A named format**, chosen deliberately for your team's situation (not just the first one you remember).
- **All five phases**, timeboxed, with the Prime Directive read at the start.
- **Silent-writing-first** in the gather-data phase and **dot-voting** to narrow.
- **1–3 action items** — no more. Each SMART, each with exactly one opted-in owner.
- **Tracked on a board** — each action item is a real GitHub issue (label `retro-action`), assigned, and added to a sprint.

---

## Milestones

### Milestone 1 — Plan (30 min)

Write `facilitation-plan.md`:

- State your team's situation in a sentence, then the **format you picked and why** (map it to Lecture 2 §4.4).
- Draft the **timeboxed five-phase agenda** (minutes per phase; total 45–60 min).
- List your **materials**: board/whiteboard, dot-vote mechanism, timer, the Prime Directive text.

### Milestone 2 — Facilitate (45–60 min)

Run it. Read the Prime Directive. Hold the timebox. Use silent writing, cluster, ask "why," dot-vote. Capture everything into `retro-record.md` as you go (or right after).

### Milestone 3 — Turn output into tracked action items (45 min)

For each chosen improvement, make it SMART, assign one owner, and create a tracked issue:

```bash
gh issue create \
  --title "<the action, specifically>" \
  --body "From retro <date>. Owner: @<user>. Type: <process|task>. Done when: <measurable>. Root cause of #<id>." \
  --label "retro-action" \
  --assignee <user>
gh issue list --label retro-action
```

Add each to your current sprint on the Projects board. Record issue numbers in `action-items.md`.

### Milestone 4 — Reflect + commit (30 min)

Write `reflection.md` (200–300 words): what went well in your facilitation, what was awkward, whether the team felt safe, and what you'd change. Commit everything.

---

## Acceptance criteria

- [ ] `facilitation-plan.md` names a format, justifies it, and has a timeboxed five-phase agenda.
- [ ] The retro was run with **real people** and all five phases happened.
- [ ] The Prime Directive was read; silent-writing and dot-voting were used.
- [ ] `retro-record.md` captures gathered data, root-cause insights, and vote results.
- [ ] `action-items.md` lists **1–3** SMART items, each with **one opted-in owner**.
- [ ] Each action item is a real GitHub issue labeled `retro-action`, assigned, and on a sprint board.
- [ ] `reflection.md` is honest about what worked and what didn't.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Format fit | 15% | Format clearly matched to the team's real situation, justified |
| Facilitation | 25% | All five phases, timeboxed, Prime Directive + silent writing + voting used well |
| Safety | 15% | Evidence the room felt safe — quiet voices heard, no blame |
| Action-item quality | 25% | 1–3 items, each SMART and owned by one person; no "team will…" |
| Tracking | 10% | Real labeled, assigned issues on a live sprint board |
| Reflection | 10% | Honest, specific, names a concrete change for next time |

---

## Why this matters

Facilitating a retro that people trust and that produces real change is a *career* skill, not a course exercise. Scrum Masters, tech leads, and eventually engineering managers all live or die on this. Do it once, for real, with the full loop — format → phases → SMART owned actions → tracked on the board — and you'll have done what most working teams still do badly. Keep this pack; it's the seed of your personal facilitation library.

---

When done: push, then start [Week 7 — GitHub Projects in Practice](../../week-07-github-projects-in-practice/), where you'll automate the very board now carrying your action items.
