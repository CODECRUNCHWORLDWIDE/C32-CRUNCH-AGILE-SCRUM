# Challenge 2 — Argue, with evidence, where Agile is the wrong choice

**Time:** ~2 hours. **Difficulty:** Medium-hard. **No single right answer.**

## Why this challenge exists

It is easy to parrot "Agile is better." It is much harder — and far more valuable — to identify a real situation where Agile is the *wrong* tool and defend that position against someone who's drunk the Kool-Aid. This challenge builds the intellectual honesty that separates a professional from an evangelist. If you can't argue the other side, you don't understand the trade-off.

## Your task

Write a short, evidence-based position paper, `agile-wrong-here.md`, arguing that for **one specific project you choose or invent**, Agile (specifically Scrum-style iterative delivery) is the wrong choice, and something more plan-driven fits better.

### Pick your case from one of these families (or invent your own)

- A **safety-critical / regulated** system (medical device firmware, avionics, industrial control, automotive braking).
- A **fixed-scope, fixed-price contract** (a government tender, a client who legally requires a fixed deliverable list and date).
- A **hardware-coupled** project where change is genuinely expensive (software that ships burned into ROM; a spacecraft you cannot patch after launch).
- A **tiny / solo** effort where the ceremony is pure overhead.
- Your own case — but it must be *specific*, not "big companies."

## What your paper must contain

1. **The project, concretely.** One paragraph. Specific enough that the constraints are real: what is it, who's the customer, what are the hard limits (regulation, contract, physics, budget)?

2. **The core argument.** State plainly *why* Agile fits poorly here. Tie it to specific Manifesto values or principles it collides with (e.g., "welcome changing requirements, even late" directly conflicts with a certification process where every change re-triggers a six-month audit).

3. **Evidence, not just assertion.** Bring at least **two** concrete pieces of support. These can be:
   - A real standard or regulation (DO-178C, IEC 61508, FDA guidance) and what it demands.
   - A documented real-world example or failure.
   - A cost/consequence calculation (e.g., "each requirement change here costs ~X because…").

4. **Steelman the other side.** Write the *strongest* version of the counter-argument — how would a committed Agile practitioner respond? ("Use hybrid models," "iterate on the non-critical parts," etc.) Take it seriously.

5. **Your rebuttal.** Answer the steelman. Concede what's true, then explain why your position still holds for the *core* of the project.

## Constraints

- No strawmen. If your counter-argument is weak on purpose, you fail the challenge. The steelman must be something a smart person would actually say.
- "Agile is bad because meetings are annoying" is not an argument. Attack the *fit*, not the *aesthetics*.
- Cite your two-plus pieces of evidence with links or references.

## How success is judged

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| The case is specific and real | 15% | Concrete constraints, not "enterprise software" |
| Argument ties to actual values/principles | 25% | Names the specific collision, e.g. principle 2 vs. certification |
| Real evidence, ≥2 pieces | 25% | A standard, a case, or a cost — with citation |
| Steelman is genuinely strong | 20% | You'd struggle to answer it — then you do |
| Rebuttal concedes and holds | 15% | Nuanced, not defensive; "yes, and here's why it still fails" |

## A warning about the trap

The lazy version of this challenge picks "solo weekend project" because it's the easy case. That's allowed, but it's the *least* interesting — the ceremony-is-overhead argument is nearly trivial. You'll learn far more picking a case where Agile has a *real* pull (a genuinely uncertain regulated product) and still arguing, honestly, that plan-driven wins for the certified core. Difficulty is the point.

## Deliverable

`agile-wrong-here.md`, one to two pages, committed to `c32-week-01/challenges/`. Bring it to the quiz-day reflection ready to defend out loud.
