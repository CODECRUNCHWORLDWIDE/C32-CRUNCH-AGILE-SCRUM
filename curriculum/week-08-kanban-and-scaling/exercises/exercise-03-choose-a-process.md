# Exercise 3 — Choose a Process for a Team

**Goal:** Practice the core capstone skill in miniature. Read three team descriptions and recommend Scrum, Kanban, or Scrumban for each — with a one-paragraph rationale that names the team's dominant constraint and the specific practices you'd keep or drop.

**Estimated time:** ~1.5 hours.

## How to answer

Use the decision framework from Lecture 3 (§2). For each team, your paragraph must name three things:

1. The team's **dominant constraint** (interrupt-driven? new to Agile? unpredictable item sizes? needs predictability?).
2. The **framework** you chose (Scrum, Kanban, or Scrumban).
3. **Two or three concrete practices** you're keeping, dropping, or setting *because of that constraint* — e.g. a specific WIP limit, whether you fix a sprint scope, which metric you track.

Vague answers ("Kanban is more flexible") score zero. Specific answers ("interrupt-driven support work, so no fixed sprint; Kanban with In-Progress WIP capped at 3 and 85th-pct cycle time as our SLE") score full marks.

Write your answers in a file `process-choices.md`, one section per team.

## Team 1 — "Aegis" (production support / SRE)

Six engineers keep a payments platform running. Work arrives as alerts and tickets, unpredictably, all day. Roughly 40% of a week is genuinely urgent (something is degraded); the rest is smaller fixes and toil-reduction. Every attempt to run two-week sprints has collapsed by Wednesday because the plan gets blown up by an incident. Leadership keeps asking "why do you never hit your sprint commitments?" The team is experienced and self-disciplined.

**Recommend a process and justify it.**

## Team 2 — "Lumen" (new product, brand-new team)

Five developers, freshly assembled, building a greenfield mobile app. Nobody on the team has worked in Agile before; they've been coding solo. Requirements are reasonably plannable — the product owner can describe a coherent chunk of work for the next two weeks and protect it. Stakeholders want a predictable demo rhythm to build confidence. Item sizes are fairly uniform (mostly screens and endpoints). The team needs to *learn how to work as a team*.

**Recommend a process and justify it.**

## Team 3 — "Forge" (mature product team, mixed work)

Eight developers on a stable SaaS product. About 60% of their work is plannable feature development; the other 40% is a steady stream of customer-reported bugs and small requests that can't wait two weeks. They currently run Scrum, but they constantly break their own sprint by pulling in "just one urgent bug," then feel guilty at the retro. They like their two-week retrospective and their backlog-refinement habit and don't want to lose them. They've started measuring cycle time and like it.

**Recommend a process and justify it.**

## Expected result

`process-choices.md` with three well-argued paragraphs, each naming a constraint, a framework, and specific practices.

## Done when…

- [ ] Each of the three teams has a recommendation with a clearly named dominant constraint.
- [ ] Each recommendation names at least two concrete, specific practices (a real WIP number, a real metric, a real cadence decision) — not generic adjectives.
- [ ] At least one of your three answers is a **hybrid (Scrumban)** and explains what it keeps from each side. (If none of the three struck you as a hybrid, re-read Team 3.)
- [ ] No answer relies on "framework X is just better."

## Stretch

- For Team 1, write the one-line **expedite policy** that lets a real incident jump the board without turning every ticket into an "emergency."
- For Team 2, name the one Scrum event you'd protect most fiercely for a brand-new team, and why.
- Invent a **Team 4** of your own from a job you'd like to have, and choose its process. (Save it — it's a great starting point for the capstone.)

## Submission

Commit `process-choices.md` to your portfolio under `c32-week-08/exercise-03/`.
