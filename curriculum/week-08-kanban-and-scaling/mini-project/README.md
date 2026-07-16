# Mini-Project (Capstone) — Choose and Defend a Full Process for a Team

> This is the capstone of C32. Everything you learned — why Agile, Scrum's roles and events, backlogs, estimation, running sprints, reviews and retros, GitHub Projects, and now Kanban, flow metrics, and scaling — comes together in one deliverable: a written **process proposal** for a specific team, good enough to hand to a real team lead on day one of a new job.

**Estimated time:** 8–9 hours, spread across Thursday–Saturday.

This is not an essay about Agile. It is a **decision** — you pick a complete process for one concrete team and defend it: the framework, the board, the metrics, and the cadence. A hiring manager reading this should think "I'd let this person set up our process."

---

## Deliverable

A directory in your portfolio repo `c32-week-08/mini-project/` containing:

1. `process-proposal.md` — the main document (~1,200–2,000 words).
2. `board.md` (or a screenshot / link) — the actual board design: columns, WIP limits, policies. You may reuse and extend Exercise 1's board.
3. `metrics-plan.md` — which flow metrics you'll track, how, and what you'll promise stakeholders.

---

## Step 1 — Choose your team

Pick **one** team to write for. Options:

- A **real team** you're on or have been on (anonymize as needed).
- A team from a company you'd like to work at, inferred from public info.
- The `Team 4` you invented in Exercise 3.
- One of the archetypes below if you want a clean slate:
  - **A** — 5-person greenfield product team, new to Agile, plannable work, wants a demo rhythm.
  - **B** — 6-person platform/SRE team, interrupt-driven, wildly variable item sizes.
  - **C** — 8-person mature SaaS team, ~60% planned features / ~40% urgent bugs, likes its retro.
  - **D** — a group of **4 teams / ~35 people** building one product, hitting cross-team dependencies (this one forces you to engage scaling).

Write a short **team profile** at the top of `process-proposal.md`: size, kind of work, how work arrives, item-size variability, team maturity, and the org's single biggest pain. Everything downstream must trace back to this profile.

---

## Step 2 — Choose and justify the framework

State your choice — **Scrum, Kanban, or Scrumban** (and if you picked archetype D, also whether any scaling coordination is needed). Then justify it using the Lecture 3 decision framework. Your justification must name:

- the team's **dominant constraint**,
- **why the framework you chose fits it**, and
- **why the other options fit worse** — you must actively rule out at least one alternative, not just praise your pick.

---

## Step 3 — Design the board

In `board.md`, give the concrete board:

- The **columns**, left to right, mirroring the team's real workflow — including at least one explicit buffer/waiting state.
- A **WIP limit** for each active column, each with a one-line justification tied to team size.
- **Explicit policies**: a Definition of Done for each column transition, and — if the work is interrupt-driven — an **expedite policy** that says exactly what qualifies as urgent and how it flows.

---

## Step 4 — Plan the metrics

In `metrics-plan.md`, specify:

- Which **flow metrics** you'll track (lead time, cycle time, throughput, WIP — and/or velocity if you kept Scrum), and *why those*.
- **How** you'll gather them (GitHub Projects Insights, CSV export + spreadsheet — name the mechanism).
- The **one service-level expectation** you'll promise stakeholders, stated as a percentile ("we deliver 85% of requests within N days"), and why a percentile beats an average.
- One **leading indicator you'll watch** to catch trouble early (e.g., a widening In-Progress band on the CFD, or aging items past a threshold).

---

## Step 5 — Define the cadence

In `process-proposal.md`, lay out the team's **rhythm**:

- What recurring events exist (planning/replenishment, daily flow check or standup, review/demo, retrospective) and their frequency.
- For each, one line on **its purpose** — no ceremony without a reason.
- If you dropped a standard Scrum event, say **why** it doesn't earn its place for this team.

---

## Step 6 — Write the defense and the risks

Close `process-proposal.md` with:

- A **200–300 word argument** aimed at a skeptical stakeholder (a manager or a senior engineer who prefers a different process). Persuade, don't lecture.
- A short **"what could go wrong"** section: name two honest risks of *your own* recommendation and how you'd detect and respond to each. A proposal that admits no downside is not credible.

---

## Milestones

| Milestone | By | Output |
|-----------|-----|--------|
| M1 — Team profile + framework choice | Thursday | Profile section + framework justification drafted |
| M2 — Board + metrics | Friday | `board.md` and `metrics-plan.md` complete |
| M3 — Cadence + defense + risks | Saturday | Full `process-proposal.md` drafted |
| M4 — Polish + rubric self-check | Saturday | Read aloud, tighten, verify against the rubric below |

---

## Acceptance criteria

- [ ] `process-proposal.md` opens with a concrete team profile and traces every later decision back to it.
- [ ] A clear framework choice (Scrum / Kanban / Scrumban) with a justification that **actively rules out at least one alternative**.
- [ ] `board.md` has real columns (with a buffer state), numeric WIP limits, per-column Definitions of Done, and — if relevant — an expedite policy.
- [ ] `metrics-plan.md` names specific metrics, a gathering mechanism, and one percentile-based SLE.
- [ ] A defined cadence where every event has a stated purpose.
- [ ] A 200–300 word persuasive defense aimed at a named skeptic.
- [ ] An honest risks section naming two downsides of *your own* proposal.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Fit of framework to team | 25% | Choice flows inevitably from the profile; alternatives ruled out with reasons |
| Board & policy design | 20% | Columns mirror real flow; WIP limits and policies are concrete and justified |
| Metrics plan | 20% | Right metrics, real gathering method, honest percentile-based SLE |
| Cadence | 15% | Every event earns its place; nothing cargo-culted |
| Persuasion & honesty | 20% | Defense would move a skeptic; risks section is genuinely self-critical |

---

## Why this matters

This is the exact deliverable a new team lead, an intern who wants to stand out, or an engineer proposing a change produces in their first month. Nobody hands you a "correct" process — you read the team, choose, and defend the choice. Do this well and you've proven the thing C32 set out to teach: not that you can *recite* Scrum, but that you can **run the right process for a real team and say why.**

That's the whole course. Finish this, commit it, and you're done with C32.

---

When done: commit everything under `c32-week-08/mini-project/`. Congratulations — you've completed Crunch Agile & Scrum.
