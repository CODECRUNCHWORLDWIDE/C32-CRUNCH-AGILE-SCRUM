# Week 1 — Why Agile

> *Agile is not a tool, a certification, or a stand-up meeting. It's a bet: that in software, the cost of guessing wrong up front is higher than the cost of changing course often. This week you learn what that bet is a reaction against — and where the bet does NOT pay off.*

Welcome to **C32 · Crunch Agile & Scrum**. Before you can run a sprint, you have to understand what problem sprints solve. Week 1 is history and first principles: how software used to be delivered, why that model failed so often and so expensively, what four sentences a group of practitioners wrote in 2001 to describe a better way, and — just as important — the situations where those four sentences are the *wrong* advice.

You will not touch a Scrum board this week. That starts in Week 2. This week you build the "why" that makes the "how" stick. By Sunday you will be able to walk into any team and explain, without buzzwords, what Agile is a reaction to and whether it actually fits the work in front of you.

## The week's goal

By the end of this week you can **explain waterfall's concrete failure modes and articulate the Agile Manifesto** — its four values, twelve principles, the history that produced it, and the honest boundaries of where it applies.

## Learning objectives

By the end of this week, you will be able to:

- **Describe** the classic waterfall / big-batch delivery model and name its three signature failure modes: late feedback, integration hell, and change treated as failure.
- **Recite and explain** the four values of the Agile Manifesto — not as slogans, but as trade-off statements ("we value X *over* Y") with real examples of each.
- **Explain** what "responding to change over following a plan" actually means, and what it does *not* mean (it is not "no plan").
- **Walk through** the twelve principles behind the Manifesto and connect each to a concrete team practice.
- **Judge honestly** where Agile does not fit: fixed-scope fixed-price contracts, safety-critical/regulated systems, and tiny solo work.
- **Re-plan** a waterfall-style project as an iterative, feedback-driven one — and defend the change with evidence.

## Standards this week meets

| Bar | What this week is measured against |
| --- | --- |
| University | `ISM 4930` — Explain the motivation for iterative, incremental delivery and state the values and principles behind it. |
| Industry | Take a plan somebody else already wrote, re-plan it as a sequence of small releases with feedback between them, and defend the change to the person whose plan it was. |
| Beyond the bar | The course makes the learner build the strongest case against its own subject — fixed-scope fixed-price contracts, safety-critical and regulated systems, and small solo work, argued with evidence rather than dismissed — `challenges/challenge-02-argue-against-agile.md` |

## Prerequisites

- You have built at least one small software project (solo or on a team). No prior process or project-management experience is assumed.
- A GitHub account (free). You won't build a board until Week 2, but create the account now if you don't have one.
- Willingness to argue both sides — one of this week's challenges asks you to argue *against* Agile.

## Topics covered

- The waterfall model as Royce actually described it in 1970 (and the famous misreading).
- Big-batch delivery and the economics of feedback delay.
- Integration hell: why "it works on my machine" scales into a crisis.
- The 2001 Snowbird meeting and the seventeen people who wrote the Manifesto.
- The four values, read as trade-offs, with the left and right sides both taken seriously.
- The twelve principles, grouped into themes.
- Iterative vs. incremental vs. Agile — three words people confuse.
- Where Agile is a poor fit, argued honestly rather than defensively.

## Weekly schedule

The schedule below adds up to approximately **24 hours**. Treat it as a target, not a contract.

| Day       | Focus                                       | Lectures | Exercises | Challenges | Quiz/Read | Homework | Mini-Project | Daily Total |
|-----------|---------------------------------------------|---------:|----------:|-----------:|----------:|---------:|-------------:|------------:|
| Monday    | Waterfall and its failure modes             |   1.5h   |    1h     |     0h     |    0.5h   |   0.5h   |     0h       |    3.5h     |
| Tuesday   | The Agile Manifesto — values + history      |   1.5h   |    1h     |     0h     |    0.5h   |   0.5h   |     0h       |    3.5h     |
| Wednesday | The twelve principles + where Agile fails   |   2h     |    1h     |     1h     |    0.5h   |   0.5h   |     0h       |    5h       |
| Thursday  | Exercises + first challenge                 |   0h     |    1h     |     1h     |    0.5h   |   1h     |     0h       |    3.5h     |
| Friday    | Second challenge + start mini-project       |   0h     |    0h     |     1.5h   |    0h     |   0.5h   |     1h       |    3h       |
| Saturday  | Mini-project (re-plan the project)          |   0h     |    0h     |     0h     |    0h     |   0h     |     3h       |    3h       |
| Sunday    | Quiz + reflection                           |   0h     |    0h     |     0h     |    1.5h   |   0h     |     0h       |    1.5h     |
| **Total** |                                             | **5h**   | **4h**    | **4.5h**   | **3.5h**  | **3h**   | **4h**       | **24h**     |

## How to navigate this week

Work the pieces in this order.

| # | File | What's inside | Time |
|--:|------|---------------|-----:|
| 1 | [lecture-notes/01-how-software-used-to-be-built.md](./lecture-notes/01-how-software-used-to-be-built.md) | Waterfall, big-batch delivery, and its three concrete failure modes | 1.5h |
| 2 | [lecture-notes/02-the-agile-manifesto.md](./lecture-notes/02-the-agile-manifesto.md) | The four values, the 2001 history, and what "responding to change" really means | 1.5h |
| 3 | [lecture-notes/03-twelve-principles-and-where-agile-fails.md](./lecture-notes/03-twelve-principles-and-where-agile-fails.md) | The twelve principles + an honest look at where Agile does NOT fit | 2h |
| 4 | [exercises/README.md](./exercises/README.md) | Index of this week's three exercises | — |
| 5 | [exercises/exercise-01-spot-the-waterfall-smells.md](./exercises/exercise-01-spot-the-waterfall-smells.md) | Spot the waterfall smells in a described project | 1h |
| 6 | [exercises/exercise-02-map-values-to-practices.md](./exercises/exercise-02-map-values-to-practices.md) | Map each Manifesto value to a concrete team practice | 1h |
| 7 | [exercises/exercise-03-audit-against-principles.md](./exercises/exercise-03-audit-against-principles.md) | Audit a team against the twelve principles | 1h |
| 8 | [challenges/README.md](./challenges/README.md) | Index of this week's two challenges | — |
| 9 | [challenges/challenge-01-rewrite-the-plan.md](./challenges/challenge-01-rewrite-the-plan.md) | Rewrite a waterfall project plan as an iterative/Agile one | 2h |
| 10 | [challenges/challenge-02-argue-against-agile.md](./challenges/challenge-02-argue-against-agile.md) | Argue, with evidence, a case where Agile is the wrong choice | 2h |
| 11 | [mini-project/README.md](./mini-project/README.md) | Re-plan a real waterfall plan the Agile way, with rationale | 4h |
| 12 | [homework.md](./homework.md) | Six practice tasks reinforcing the week | 3h |
| 13 | [quiz.md](./quiz.md) | 12 self-check questions with an answer key | 1.5h |
| 14 | [resources.md](./resources.md) | Curated primary sources + high-quality further reading | — |

## By the end of this week you can…

- Explain, in three sentences and without buzzwords, what waterfall is and why it failed on many projects.
- Name all four Agile values and all twelve principles, and give a concrete example of each.
- Tell the difference between iterative, incremental, and Agile.
- Recognize a project where Agile is the *wrong* choice and say why.
- Take a waterfall plan and re-plan it iteratively, with a defensible rationale.

## Up next

[Week 2 — The Scrum Framework](../week-02-the-scrum-framework/) — once you can explain *why* teams need a framework at all, you're ready to learn the most common one.

---

*Part of the Code Crunch Worldwide open curriculum · GPL-3.0 · If you find an error, open an issue or PR.*
