# Challenge 1 — Rewrite a waterfall plan as an iterative one

**Time:** ~2 hours. **Difficulty:** Medium. **No single right answer.**

## Scenario

You've inherited a waterfall project plan for a small product and been asked to re-plan it the iterative/Agile way. Here's the original plan, as a Gantt-style phase list:

> **Product: "Ledger" — a simple expense-tracking web app for freelancers.**
> Planned as one 6-month delivery:
>
> | Month | Phase | Deliverable |
> |------:|-------|-------------|
> | 1 | Requirements | Full spec: accounts, expense entry, categories, receipts, reports, multi-currency, tax export, mobile app, bank sync |
> | 2 | Design | Database schema, API design, UI mockups for all screens |
> | 3–4 | Implementation | Build everything in the spec |
> | 5 | Testing | QA the whole system |
> | 6 | Launch | Ship all features at once |
>
> No customer sees the product until month 6.

## Your task

Produce `ledger-agile-plan.md` that re-plans Ledger as a sequence of short iterations, each delivering *working, demonstrable* software, with feedback shaping what comes next.

You have real freedom in *how* — that's the point. But your plan must make specific decisions about the following, and justify each:

### Required decisions

1. **Iteration length.** Pick one (e.g., 2 weeks) and say why.
2. **The first slice.** What is the *smallest thing* you'd build in iteration 1 that a real freelancer could actually use and give feedback on? (Hint: it is NOT "accounts + expense entry + categories + receipts." Cut deeper.)
3. **Ordering by value and risk.** Sequence the nine features from the spec across iterations. Put the highest-value and highest-*uncertainty* items early; defer the rest. Justify your top three placements.
4. **A feedback mechanism.** How and when does a real user see the product and influence the next iteration? Be concrete.
5. **What you might NOT build.** Name at least one feature from the original spec you'd defer indefinitely or drop, and explain how iterative delivery lets you make that call with evidence instead of guessing.

## Constraints

- You may **not** simply relabel the six months as "sprints" while keeping the same all-at-the-end delivery. Each iteration must end in something a user could touch.
- Total calendar time should be *comparable* to the original (≈6 months) — this is about *sequencing and feedback*, not about promising it faster.
- Assume a team of three developers and one Product Owner.

## Hints

- The waterfall plan orders by *component* (all requirements, then all design…). Agile orders by *feature slice* — each iteration cuts a thin vertical slice through the whole stack (a bit of UI + a bit of API + a bit of DB) that *works*.
- "Bank sync" and "multi-currency" are probably high-uncertainty and high-effort. High uncertainty is an argument for tackling them *early* (to learn) OR deferring them (to ship value first). Pick a side and defend it.
- A good first slice for an expense tracker might be: "log in, type an expense amount + note, see a running total." Ugly but real. Everything else is elaboration.

## How success is judged

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| First slice is genuinely small and usable | 25% | A real freelancer could use it in week 2 and have an opinion |
| Ordering by value AND risk, justified | 25% | Top-three placements defended with reasoning, not vibes |
| Real feedback loop | 20% | Specific: who, when, how it changes the next iteration |
| Something deferred/dropped with rationale | 15% | Shows you understand "maximize work not done" |
| Doesn't cheat (no big-bang-in-disguise) | 15% | Every iteration ends in working software |

## Deliverable

`ledger-agile-plan.md`, committed to `c32-week-01/challenges/`. One to two pages. Tables welcome. This is a strong portfolio piece — treat it like something you'd show an interviewer who asks "how would you plan a project?"
