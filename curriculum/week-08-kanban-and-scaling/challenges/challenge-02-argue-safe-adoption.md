# Challenge 2 — Argue For or Against Adopting SAFe

**Time:** ~1.5 hours. **Difficulty:** Medium–Hard. **No single right answer.**

## The scenario

"Northwind" is a company that grew from one product team to **six teams (about 55 engineers)** in eighteen months. Symptoms of that growth:

- Teams keep blocking each other — Team A ships late because Team C's API wasn't ready, and nobody saw the dependency coming.
- There's no shared view of what the whole group is building next quarter; each team prioritizes locally.
- Integration is painful: six teams merge into one product and something breaks most weeks.
- Leadership wants "one plan we can all see" and a predictable cadence they can report to the board.

A VP has proposed **adopting SAFe** across all six teams, complete with Agile Release Trains and quarterly PI Planning. The engineering staff is split: some want the structure, others are convinced it'll bury them in ceremony. You've been asked to write a **one-page position paper** taking a clear side.

## Your task

Write `northwind-safe-position.md` that:

1. **Takes a clear side** — recommend adopting SAFe, *or* recommend a lighter alternative (LeSS, Scrum@Scale, or "fix the specific problems without a big framework"). Wishy-washy "it depends" without a recommendation fails.
2. **Diagnoses honestly.** Which of Northwind's problems are *genuine scaling/coordination* problems (that a framework can help with) and which are actually **architecture or communication** problems in disguise (that no framework fixes)? This distinction is the heart of the challenge.
3. **Engages the trade-offs from Lecture 3.** If you're pro-SAFe, name its real costs and how you'd mitigate them. If you're anti-SAFe, name what you'd lose by not adopting it and what you'd do instead to solve the dependency/alignment/integration problems.
4. **Addresses the strongest opposing argument.** Steel-man the other side in a sentence or two, then answer it. A paper that only argues one way is weaker than one that beats the best counter.
5. **Makes a concrete first move.** Whatever you recommend, name the *first* change you'd make in month one — not the whole transformation, the first step.

## Constraints

- No slogans. "SAFe is Agile theater" and "SAFe brings alignment" are both banned unless you back them with a specific mechanism.
- You must distinguish scaling problems from architecture/communication problems at least once, explicitly.
- Your recommendation must fit **six teams / 55 people** specifically — an answer that would only make sense at 500 people, or at one team, misses the scenario.

## Hints

<details>
<summary>The architecture-in-disguise trap</summary>

"Team A is blocked by Team C's API" and "integration breaks weekly" often aren't scaling problems — they're **architecture and integration-practice** problems (tight coupling between teams' code, no continuous integration, unclear service boundaries). A scaling framework can make the dependencies *visible* (PI Planning does this well), but it won't decouple the architecture. Naming this distinction is the single highest-value move in this paper.
</details>

<details>
<summary>Sizing the recommendation</summary>

SAFe's full apparatus is aimed at large enterprises (hundreds+). Six teams is right at the low end — plausibly better served by **LeSS** (one backlog, one PO, shared sprint, minimal new roles) or **Scrum@Scale** (a lightweight Scrum-of-Scrums for cross-team coordination). If you go pro-SAFe anyway, justify why 55 people need that much machinery.
</details>

<details>
<summary>The honest cost of each path</summary>

Pro-SAFe cost: overhead, reduced team autonomy, risk of "reorg theater." Anti-SAFe cost: you have to design your own coordination mechanisms, and you lose SAFe's ready-made vocabulary and the legibility leadership craves. Name whichever cost you're accepting.
</details>

## How success is judged

| Dimension | What "strong" looks like |
|-----------|--------------------------|
| Clear position | Picks a side and commits; no fence-sitting |
| Diagnosis | Explicitly separates scaling problems from architecture/communication ones |
| Trade-off honesty | Names the real cost of the recommended path, not just its benefits |
| Counter-argument | Steel-mans the opposing view, then answers it |
| Concreteness | Fits 55 people specifically; names a real month-one first step |

## Submission

Commit `northwind-safe-position.md` to your portfolio under `c32-week-08/challenge-02/`.
