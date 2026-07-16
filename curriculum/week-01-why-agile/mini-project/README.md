# Mini-Project — Re-plan a real waterfall plan, the Agile way

> Find a *real* waterfall-style plan — not the toy one from Challenge 1 — and re-plan it iteratively, with a written rationale defending every major decision. This is the deliverable that ties Week 1 together: it forces you to apply the failure-mode diagnosis (Lecture 1), the values (Lecture 2), and the "where it fits" judgment (Lecture 3) to something that actually exists.

**Estimated time:** ~4 hours, across Friday and Saturday.

This mini-project produces **one artifact**: a re-planning document that takes a real, plan-driven project and reshapes it into iterative delivery — with the rationale that makes it defensible rather than just "we added sprints."

---

## Step 0 — Find a real plan (30 min)

You need a genuine waterfall-style plan. Good sources, in order of preference:

1. **Your own past project** — a school assignment, a hackathon, a work project that was planned "build everything, then ship." Best option: you know the real constraints.
2. **A public project plan or RFP** — government IT tenders are openly published and almost always waterfall. Search for "[your country] government software RFP" or "request for proposal software development." These are gold: real, detailed, and honestly plan-driven.
3. **An open-source project's original roadmap** — some large projects published a big-bang v1.0 plan you can find in old docs or issues.
4. **A documented case study** — plenty of write-ups exist of large waterfall projects (some famous failures). Use the plan described in the write-up.

Whatever you pick, it must have: a set of features/requirements, and a delivery approach that is clearly *plan-then-build-then-ship*, not iterative. Record the source in your deliverable.

> If you genuinely can't find one, you may extend the "Ledger" case from Challenge 1 — but with *more* features and real constraints added. The whole point is realism, so try hard to find a real one first.

## Deliverable

A folder `c32-week-01/mini-project/` in your portfolio containing:

1. `original-plan.md` — the plan as you found it (or a faithful summary + a link to the source).
2. `agile-replan.md` — your re-planned, iterative version. This is the main artifact.
3. `rationale.md` — the *why* behind your decisions (can be merged into `agile-replan.md` if you prefer, but the reasoning must be present).

## What `agile-replan.md` must contain

### 1. Failure-mode diagnosis (apply Lecture 1)

Before re-planning, diagnose. For the original plan, identify which of the three failure modes it's exposed to (late feedback / integration hell / change-as-failure) and quote the specific parts of the plan that create that exposure. You can't fix what you haven't named.

### 2. The re-plan itself

Reshape the project into iterations. It must include, concretely:

- **Iteration length** and why.
- **A prioritized backlog** — the features, ordered by *value and risk*, not by component. Show the ordering as a table.
- **Iteration 1's slice** — the smallest genuinely-usable thing, and what feedback it's designed to gather.
- **A feedback loop** — who sees working software, how often, and how their reaction changes the plan.
- **At least one "maximize work not done" call** — something in the original scope you'd defer or cut, and how iterative delivery lets you decide that with evidence.

### 3. The rationale (apply Lectures 2 & 3)

For each *major* decision, one short paragraph tying it back to a value or principle. Example: "I front-loaded the bank-sync integration because it's the highest-uncertainty item; principle 2 (welcome change) is only affordable if we surface the scary unknowns early, while there's still time to change course cheaply."

### 4. The honesty check (apply Lecture 3)

One short section: **is Agile actually right for this project?** If your chosen plan is safety-critical, fixed-scope, or otherwise a poor fit, *say so* and describe a hybrid instead of forcing pure Scrum. A re-plan that admits "the certified core stays plan-driven, but the reporting layer goes iterative" is *stronger*, not weaker, than one that pretends everything should be sprints. Do not force the framework where it hurts.

## Milestones

| When | Milestone |
|------|-----------|
| Friday | Plan found and recorded; failure-mode diagnosis drafted |
| Saturday AM | Prioritized backlog + iteration 1 slice defined |
| Saturday PM | Rationale written; honesty check done; committed |

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Real, specific source plan | 15% | An actual plan with real constraints, cited |
| Failure-mode diagnosis | 15% | Names the exposures with evidence from the plan |
| Re-plan quality | 25% | Small first slice; ordered by value+risk; real feedback loop |
| Rationale tied to values/principles | 20% | Each major decision defended by a specific value/principle |
| Honesty check | 15% | Recognizes fit; proposes hybrid where pure Agile is wrong |
| Clarity & polish | 10% | Readable by someone who wasn't in your head |

## Why this matters

Every later week of C32 assumes you can look at *work* and reshape it into *iterations*. This is that skill, practiced once on something real before the stakes rise. It's also the single best interview artifact from Week 1: "here's a real plan, here's how I'd run it iteratively, and here's where I'd *keep* it plan-driven" is exactly the judgment hiring managers are listening for.

---

When done: commit, push, and start [Week 2 — The Scrum Framework](../../week-02-the-scrum-framework/).
