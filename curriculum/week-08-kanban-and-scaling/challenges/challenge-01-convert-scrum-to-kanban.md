# Challenge 1 — Convert a Struggling Scrum Team to Kanban

**Time:** ~1.5 hours. **Difficulty:** Medium. **No single right answer.**

## The scenario

You've joined "Relay," an 7-person team maintaining an internal analytics platform, as their new team lead. They've run Scrum for a year and it's not working:

- Every two-week sprint, they commit to ~12 stories and finish ~7. Morale is low because they "always fail."
- Half of every sprint gets hijacked by urgent data-pipeline breakages and ad-hoc requests from other teams. These can't wait until next sprint.
- Story sizes are wildly inconsistent — some "stories" are 20-minute config tweaks, others are week-long migrations. Estimation meetings have become a running joke.
- Sprint planning takes 3 hours every two weeks and the team resents it.
- But: the team likes their retrospective, and their manager likes having *some* number to report upward.

The previous lead insists "Scrum is fine, the team just isn't disciplined enough." You disagree. Your job: **design the Kanban system that replaces Scrum here, and write the case for the switch.**

## Your task

Produce a document `relay-kanban-proposal.md` that:

1. **Diagnoses the root cause.** Which of Relay's symptoms are actually caused by forcing plannable-in-batches ceremony onto interrupt-driven, wildly-variable work? Separate the real constraint from the "not disciplined enough" scapegoat.
2. **Designs the board.** Give the exact columns (including at least one buffer/waiting state) and a WIP limit for each active column, with a one-line justification per limit. Account for the urgent pipeline breakages — how do they flow (expedite lane? policy?).
3. **Chooses the metrics.** What replaces velocity? Name the specific flow metrics you'll track and the one service-level expectation you'll promise upward so the manager still has a number.
4. **Keeps what works.** Relay likes its retro. Decide what cadence, if any, survives the switch — and say why keeping the retro is *not* a contradiction with going Kanban.
5. **Sells it to the skeptic.** Write a short (150–250 word) argument aimed at the previous lead who thinks "Scrum is fine." Address the discipline claim head-on.

## Constraints

- You may not simply say "Scrum bad, Kanban good." Name the *specific fit problem*.
- Your board must handle the urgent-interrupt reality explicitly, not hand-wave it.
- Your metric choice must give the manager a defensible upward-reporting number.
- Keep at least one useful cadence from the old process; justify it.

## Hints

<details>
<summary>Where the real constraint hides</summary>

Three of Relay's symptoms — "always fail the commitment," "sprint gets hijacked," "estimation is a joke" — are the classic signature of interrupt-driven, high-variability work forced into fixed timeboxes. The commitment fails because the plan was never protectable; estimation is noise because sizes are unbounded. That's a *fit* problem, not a discipline problem.
</details>

<details>
<summary>On the expedite lane</summary>

Kanban handles genuine emergencies with a dedicated **expedite/urgent lane** that bypasses normal WIP limits but has a strict policy: only one item at a time, only for true "the platform is down" cases, and it preempts other work. The discipline is in the *policy that defines what qualifies*, so "expedite" doesn't swallow the whole board.
</details>

<details>
<summary>Giving the manager a number</summary>

Velocity's replacement for upward reporting is usually **throughput** ("we shipped 9 items last week") plus an **85th-percentile cycle time** as a service-level expectation ("85% of requests done within N days"). Both are computed from dates, not estimates, so they're harder to argue with than "we hit 7 of 12 points."
</details>

## How success is judged

| Dimension | What "strong" looks like |
|-----------|--------------------------|
| Diagnosis | Names the fit problem precisely; refutes the "discipline" scapegoat with evidence from the scenario |
| Board design | Concrete columns + a buffer state + numeric WIP limits + an explicit expedite policy |
| Metrics | Specific flow metrics + one honest SLE the manager can report upward |
| Continuity | Keeps a genuinely useful cadence (likely the retro) and explains why that's consistent with Kanban |
| Persuasion | The 150–250 word pitch would actually move a skeptic, not just restate theory |

## Submission

Commit `relay-kanban-proposal.md` to your portfolio under `c32-week-08/challenge-01/`.
