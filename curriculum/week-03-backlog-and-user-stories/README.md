# Week 3 — Backlog & User Stories

> **Goal:** By Sunday you can take a fuzzy product idea and produce an *ordered* backlog of **INVEST** user stories, each with **Given/When/Then** acceptance criteria — and when a story is too big to fit a sprint, you can split it three different ways without losing value.

Weeks 1 and 2 gave you the *why* (Agile) and the *what* (the Scrum framework: roles, artifacts, events). Week 3 is where you start producing the raw material a Scrum team actually runs on. The Product Backlog is the single most important artifact in Scrum — it is the one ordered list of everything that might be worth doing. If the backlog is healthy, planning is easy and sprints hum. If it's a junk drawer of vague wishes, no ceremony can save you.

This week is deliberately writing-heavy. You will write dozens of stories, tear apart bad ones, and rebuild them. The skill is not memorizing a template — it's judgment: *is this small enough? is it testable? does it deliver value on its own?* That judgment only comes from reps, so this week is mostly reps.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** what a Product Backlog is, who owns it, how ordering differs from prioritization, and what backlog *refinement* is for.
- **Apply** the **DEEP** heuristic (Detailed-appropriately, Emergent, Estimated, Prioritized) to judge whether a backlog is healthy.
- **Write** a user story in the `As a … I want … so that …` form where the *so that* carries real value, not a restated feature.
- **Judge** a story against the **INVEST** heuristic (Independent, Negotiable, Valuable, Estimable, Small, Testable) and fix the ones that fail.
- **Distinguish** a story from a task from an epic, and know when to split an epic into stories.
- **Write** acceptance criteria in **Given/When/Then** form that cover the happy path *and* the tricky edges.
- **Define** a team **Definition of Ready** and use it as a gate before planning.
- **Split** an oversized story by workflow steps, by data/CRUD variations, and by effort/simple-first — and pick the split that keeps each slice valuable.

## Standards this week meets

| Bar | What this week is measured against |
| --- | --- |
| University | `CEN 4010` — Capture requirements as user stories with acceptance criteria and maintain an ordered product backlog. |
| Industry | Turn a stakeholder's vague idea into an ordered backlog a team could start on Monday, every top item small enough to finish inside one sprint and testable enough to argue about. |
| Beyond the bar | One oversized story is split three different ways — by workflow step, by data variation, and simple-first — and the learner has to say which split keeps every slice worth shipping on its own — `exercises/exercise-03-split-an-oversized-story.md` |

## Prerequisites

- Week 1 (Why Agile) and Week 2 (The Scrum framework) completed. You should be able to name the three accountabilities, three artifacts, and five events.
- A free GitHub account. We'll draft stories as GitHub Issues in your practice repo so the muscle memory transfers to Week 5's live board.
- No coding this week. Bring a text editor and a product you actually understand (a to-do app, a campus food-ordering app, a hackathon sign-up site — anything concrete).

## Topics covered

- The Product Backlog as *the* ordered list — and why "ordered" is stronger than "prioritized"
- Backlog refinement (grooming): the continuous activity, not an event
- The DEEP heuristic for backlog health
- The anatomy of a user story: card, conversation, confirmation (the 3 Cs)
- The `As a / I want / so that` form and the personas that make it honest
- INVEST, criterion by criterion, with before/after rewrites
- Story vs. task vs. epic vs. spike — and how they nest
- Acceptance criteria: rule-based lists vs. scenario-based Given/When/Then
- Definition of Ready vs. Definition of Done — two different gates
- Three reliable ways to split a story that's too big, and three traps to avoid

## Weekly schedule

The schedule below adds up to approximately **24 hours**. Treat it as a target, not a contract.

| Day       | Focus                                        | Lectures | Exercises | Challenges | Quiz/Read | Homework | Mini-Project | Daily Total |
|-----------|----------------------------------------------|---------:|----------:|-----------:|----------:|---------:|-------------:|------------:|
| Monday    | The product backlog + DEEP                   |   1.5h   |    1h     |     0h     |    0.5h   |   1h     |     0h       |     4h      |
| Tuesday   | User stories + INVEST                        |   1.5h   |    1.5h   |     0h     |    0.5h   |   1h     |     0h       |     5h      |
| Wednesday | Acceptance criteria, DoR, splitting          |   2h     |    1.5h   |     0h     |    0.5h   |   1h     |     0h       |     5h      |
| Thursday  | Challenges (idea → backlog, edge cases)      |   0h     |    0h     |     2.5h   |    0h     |   1h     |     0h       |     3.5h    |
| Friday    | Mini-project: build the backlog              |   0h     |    0h     |     0h     |    0h     |   0h     |     2.5h     |     2.5h    |
| Saturday  | Mini-project: order, estimate, polish        |   0h     |    0h     |     0h     |    0h     |   0h     |     2.5h     |     2.5h    |
| Sunday    | Quiz + reflection                            |   0h     |    0h     |     0h     |    1.5h   |   0h     |     0h       |     1.5h    |
| **Total** |                                              | **5h**   | **4h**    | **2.5h**   | **3h**    | **4h**   | **5h**       | **24h**     |

## How to navigate this week

Work top to bottom. Each piece assumes the ones above it.

| # | File | What's inside | Time |
|--:|------|---------------|-----:|
| 1 | [lecture-notes/01-the-product-backlog.md](./lecture-notes/01-the-product-backlog.md) | Ordering vs. prioritization, refinement, and the DEEP heuristic | 1.5h |
| 2 | [lecture-notes/02-user-stories.md](./lecture-notes/02-user-stories.md) | The `As a … I want … so that …` form, INVEST, and story vs. task vs. epic | 1.5h |
| 3 | [lecture-notes/03-acceptance-criteria-and-splitting.md](./lecture-notes/03-acceptance-criteria-and-splitting.md) | Given/When/Then, Definition of Ready, and splitting big stories | 2h |
| 4 | [exercises/exercise-01-write-user-stories.md](./exercises/exercise-01-write-user-stories.md) | Turn a feature brief into user stories | 40m |
| 5 | [exercises/exercise-02-audit-against-invest.md](./exercises/exercise-02-audit-against-invest.md) | Score a set of stories against INVEST and fix the failures | 45m |
| 6 | [exercises/exercise-03-split-an-oversized-story.md](./exercises/exercise-03-split-an-oversized-story.md) | Split one epic three different ways | 45m |
| 7 | [challenges/challenge-01-vague-idea-to-backlog.md](./challenges/challenge-01-vague-idea-to-backlog.md) | Turn a vague product idea into an ordered backlog | 75m |
| 8 | [challenges/challenge-02-acceptance-criteria-edge-cases.md](./challenges/challenge-02-acceptance-criteria-edge-cases.md) | Write acceptance criteria that cover the tricky edges | 75m |
| 9 | [mini-project/README.md](./mini-project/README.md) | Turn a product idea into a real, ordered backlog of INVEST stories | 5h |
| — | [homework.md](./homework.md) | Five practice problems (~4h) | 4h |
| — | [quiz.md](./quiz.md) | 14 self-check questions with answer key | 1h |
| — | [resources.md](./resources.md) | Curated further reading | — |

## By the end of this week you can…

- Look at a backlog and say, in one sentence per item, whether it's ready to plan.
- Write a story whose *so that* clause would survive a "so what?" from a skeptical Product Owner.
- Run any story through INVEST from memory and name which letter it fails.
- Split a two-sprint epic into slices you could ship on Friday.
- Hand your backlog to a teammate who has never seen the product and have them understand the top five items.

## Up next

[Week 4 — Planning & Estimation](../week-04-planning-and-estimation/) — now that you have INVEST stories, you'll estimate them with story points and planning poker, then plan your first sprint.

---

*If you find errors, please open an issue or PR. Part of C32 · Crunch Agile & Scrum · GPL-3.0.*
