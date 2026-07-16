# Exercise 3 — Audit a team against the twelve principles

**Goal:** Score a described team against all twelve principles, producing a defensible number and — more importantly — the evidence and the two highest-leverage improvements. This is the exact analysis you'll do on your *own* team later in the course.

**Estimated time:** ~1 hour.

**Depends on:** Lecture 3.

## The team to audit

> **Team "Nimbus" — six engineers building an internal analytics tool at a mid-size company.**
>
> Nimbus runs two-week sprints and ships to a staging server at the end of each. Real users (the finance team) see a demo roughly once a month, when a manager remembers to invite them. The Product Owner is a busy director who answers questions over email, usually within a day or two, and rarely attends the team's meetings.
>
> The team has automated tests, but they're flaky and often skipped to "make the sprint." Requirements change often; when they do, the tech lead groans and the team treats it as disruption. Two engineers are routinely working weekends to hit sprint commitments. The team holds a daily stand-up (15 min) and a retrospective every sprint — but the retro's action items from three sprints ago are still not done. Architecture decisions are made by the tech lead alone and announced to the team.

## What to do

Produce a file `audit.md` with three parts.

### Part A — Score each principle (35 min)

Make a table with one row per principle (all twelve). Score each **0, 1, or 2**:

- **2** — the team clearly lives this principle.
- **1** — partial / inconsistent.
- **0** — the team violates or ignores this principle.

| # | Principle (short) | Score | Evidence from the scenario |
|--:|-------------------|:-----:|----------------------------|

The **Evidence** column is mandatory and is where the real work is — quote or paraphrase the specific detail from the scenario that justifies your score. A score with no evidence is worth nothing.

Sum the scores at the bottom (max 24).

### Part B — The two worst (15 min)

Identify the **two principles Nimbus scores lowest on** and, for each, write 3–4 sentences: what the current behavior is, why it's harmful, and the single concrete change that would raise the score.

### Part C — One sentence to the tech lead (10 min)

Write the single sentence you'd say to Nimbus's tech lead if you had one shot to improve the team. Make it about the highest-leverage problem, not the easiest.

## What a strong audit finds

You don't have to match this exactly, but a well-reasoned audit tends to flag:

- **Principle 4** (business + devs work together *daily*) — scores low; the PO is absent and answers by email.
- **Principle 6** (face-to-face) — low-ish; PO communicates asynchronously and rarely attends.
- **Principle 8** (sustainable pace) — low; two engineers work weekends routinely.
- **Principle 9** (technical excellence) — low; flaky tests get skipped.
- **Principle 2** (welcome change) — low; change is treated as disruption.
- **Principle 12** (reflect and *adjust*) — low; retros happen but action items don't get done, so reflection isn't producing change.
- **Principle 11** (self-organizing / emergent design) — low; architecture is dictated by one person.
- Principles 1, 3, 7 (deliver frequently) — mixed; they sprint and ship to staging (good) but real-user feedback is monthly and accidental (weak).

## Done when…

- [ ] All twelve principles are scored 0/1/2 with specific evidence.
- [ ] Scores are summed.
- [ ] The two lowest are analyzed with a concrete fix each.
- [ ] The one-sentence recommendation targets leverage, not ease.
- [ ] Committed to `c32-week-01/exercises/`.

## Stretch

- Notice the interaction: Nimbus "welcomes change" poorly (principle 2) *partly because* its tests are flaky (principle 9), so change is genuinely risky. Write two sentences on how fixing 9 would make 2 easier — this is the "principles reinforce each other" idea from Lecture 3.
- Re-score assuming you fixed only the single highest-leverage problem. How many other principles' scores move as a side effect? That number tells you where leverage lives.
