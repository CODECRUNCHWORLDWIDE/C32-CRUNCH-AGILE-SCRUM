# Lecture 1 — Kanban: Visualize Work, Limit WIP, Manage Flow

> **Duration:** ~2 hours. **Outcome:** You can explain what Kanban is in three sentences, set a WIP limit and say why it helps, and name three concrete ways Kanban differs from Scrum without reaching for slogans.

## 1. The problem Kanban solves

Scrum organizes work into fixed-length sprints. That works beautifully when the team can commit to a scope for two weeks and protect it from interruption. But a lot of real work is not like that. Consider:

- An operations or platform team where new tickets arrive unpredictably all day.
- A support-and-maintenance team where "the sprint plan" is obsolete by Tuesday because production caught fire.
- A team where items vary wildly in size and the ceremony of planning every two weeks feels like overhead, not help.

For these teams, the sprint is a costume that doesn't fit. They spend the retro apologizing for the plan they abandoned. **Kanban** is the alternative: instead of committing to a batch of work for a fixed time, you manage a *continuous flow* of work, and you improve the flow by making a few things visible and enforcing a few limits.

Kanban did not come from software. It comes from Toyota's production system, where a *kanban* (Japanese for "signboard" or "visual card") was a physical card that signaled "we have room for more of this part — pull one in." The software adaptation, popularized by David J. Anderson around 2010, keeps the core idea: **you pull work when you have capacity, you don't push work onto a team that's already full.**

## 2. The two rules and four practices

Kanban is deliberately minimal. There is no Kanban "role," no prescribed meeting, no timebox. There are essentially **two commitments** and, layered on top, a set of practices. The two commitments:

1. **Start with what you do now.** Kanban is an overlay, not a reorg. You do not blow up the team on day one; you map the process you already have and improve it.
2. **Agree to pursue improvement through evolutionary change.** Small, continuous adjustments beat one big transformation.

On top of that sit the **core practices**. The first three are the ones you must know cold; the second three are what separates a sticky-note board from a real Kanban system.

| # | Practice | What it means in one line |
|---|----------|---------------------------|
| 1 | **Visualize work** | Put every work item on a board so the whole team sees the state of everything at once. |
| 2 | **Limit work-in-progress (WIP)** | Cap how many items can be in each stage at the same time. This is the load-bearing wall. |
| 3 | **Manage flow** | Watch how work moves; attack the places where it stalls. |
| 4 | **Make policies explicit** | Write down the rules — what "Done" means for each column, who can pull, how urgent items jump the queue. |
| 5 | **Implement feedback loops** | Hold regular reviews (a daily flow check, a replenishment meeting, a delivery review). |
| 6 | **Improve collaboratively, evolve experimentally** | Use the metrics and a shared model to change the system on purpose, not by vibes. |

The rest of this lecture goes deep on practices 1–3, because those are what you'll implement in this week's exercise.

## 3. Visualize work

The Kanban board is a set of columns representing the *stages your work actually goes through*, left to right, from "requested" to "delivered." A minimal board:

```
┌───────────┬─────────────┬─────────────┬────────┐
│  Backlog  │ In Progress │   Review    │  Done  │
│           │             │             │        │
│  #12      │  #7         │  #4         │  #1    │
│  #13      │  #9         │             │  #2    │
│  #14      │             │             │  #3    │
└───────────┴─────────────┴─────────────┴────────┘
```

The rule that makes this a *Kanban* board and not just a to-do list: **the columns mirror your real workflow, including the invisible waiting states.** Most teams have hidden queues. Work isn't "in review" — it's "sitting in a done pile *waiting* for someone free to review it." That waiting is where time is lost, so you make it a column:

```
Backlog │ Dev (doing) │ Dev (done) │ Review (doing) │ Review (done) │ Deploy │ Done
```

The `(done)` sub-columns are **buffers** — explicit "waiting to be pulled" queues. Once you can see them fill up, the bottleneck stops being a mystery.

On GitHub Projects (Projects v2), the board view gives you columns backed by a single-select field (commonly called **Status**). You add options to that field — `Backlog`, `In Progress`, `Review`, `Done` — and drag issues between them. That's your board. You'll build one in Exercise 1.

## 4. Limit WIP — the load-bearing idea

This is the single most important idea in the lecture, so slow down.

**WIP (work-in-progress)** is the number of items a team has *started but not finished*. A team with ten developers might have twenty things "in progress" — everyone juggling two tasks, plus a few half-finished items nobody has touched in a week.

Kanban says: **put a number at the top of each column, and never exceed it.** For example:

```
┌───────────┬─────────────────┬─────────────┬────────┐
│  Backlog  │ In Progress (3) │ Review (2)  │  Done  │
├───────────┼─────────────────┼─────────────┼────────┤
│  #12      │  #7             │  #4         │  #1    │
│  #13      │  #9             │             │  #2    │
│  #14      │  #10            │             │  #3    │
│  #15      │  ← FULL         │             │        │
└───────────┴─────────────────┴─────────────┴────────┘
```

`In Progress` is capped at 3. It's full. Nobody may pull #12 into it until one of #7, #9, or #10 moves out. This feels *wrong* the first time — you have idle capacity and a full column, and the rule says stop starting new work. That discomfort is the point. It forces the team to ask a better question: instead of "what can I start?", the question becomes **"what can I do to help finish something already in flight?"**

```mermaid
flowchart TD
  A["Column at its WIP limit"] -->|"Yes"| B["Help finish an item already in flight"]
  A -->|"No"| C["Pull a new item into the column"]
  B --> D["An item moves out to the next column"]
  D --> C
```
*Stop starting, start finishing: what a full WIP-limited column tells you to do next.*

### Why limiting WIP actually helps

Three mechanisms, each real:

1. **It shortens cycle time.** By Little's Law (Lecture 2), the time an item spends in the system is proportional to how much work is in the system. Less WIP, faster delivery. This is math, not opinion.
2. **It surfaces bottlenecks.** When the `Review` column is capped at 2 and keeps hitting the cap while `In Progress` empties, the board is screaming "review is your constraint." You'd never see that without the limit.
3. **It kills the hidden cost of context-switching.** A developer with one task finishes it. A developer with four tasks finishes none of them for a long time and pays a switching tax on each hop. Capping WIP caps the switching.

### "Stop starting, start finishing"

This is the Kanban mantra, and it's worth internalizing. A push system rewards *starting* things — it looks busy, managers feel productive. A pull system rewards *finishing* things — because you can't pull anything new until you finish. Value is only delivered when work is *finished*, so a pull system is optimizing the thing that actually matters.

### Where do the numbers come from?

Start with a sane default and tune. A common heuristic: for a stage worked by *N* people, set the WIP limit to roughly `N` or `N + 1` — enough that a person blocked on one item can pick up a second, but not so much that everyone juggles. Then watch the flow metrics for a few weeks and adjust. A limit that's never hit is too high (it's not doing anything). A limit that's always hit and starving upstream work may be too low, *or* it may be correctly telling you that stage is your bottleneck — which is useful information, not a bug.

## 5. Manage flow

Once work is visible and WIP is limited, the team's job becomes **watching how work flows and removing the things that stall it.** "Flow" is the smooth, steady movement of items from left to right. Bad flow looks like:

- Items sitting untouched in a `(done)` buffer for days.
- A column that's permanently at its WIP limit while its neighbors are empty (a bottleneck).
- "Aging" items — a single item that's been in progress for three weeks while newer items sail past it.

Managing flow is a daily discipline, not a metric you read once a quarter. Many Kanban teams hold a short daily meeting, but unlike the Scrum daily standup (which goes person by person: "what did *I* do?"), the Kanban version **walks the board right to left** and goes item by item: "What's blocking *this card*? What can we do to move it?" The focus is the work, not the worker. This is a genuinely different meeting with a different center of gravity.

To manage flow well you need to *measure* it — lead time, cycle time, throughput, and the cumulative flow diagram. That's the entire subject of Lecture 2.

## 6. Kanban vs. Scrum — the honest comparison

The internet loves to frame these as enemies. They are not. Both are pull-based, both are empirical (inspect and adapt), both put work on a visible board, both limit WIP (Scrum limits it *per sprint*, via the sprint backlog; Kanban limits it *per column*, continuously). The real differences are these:

| Dimension | Scrum | Kanban |
|-----------|-------|--------|
| **Cadence** | Fixed-length sprints (1–4 weeks) | Continuous flow; no required timebox |
| **Commitment unit** | A sprint backlog committed for the sprint | Single items pulled as capacity frees up |
| **Roles** | Prescribed: Product Owner, Scrum Master, Developers | None prescribed; keep your existing roles |
| **Meetings** | Prescribed: planning, daily scrum, review, retro | None prescribed; add feedback loops as needed |
| **How WIP is limited** | Implicitly, by sprint scope | Explicitly, by per-column limits |
| **Change mid-cycle** | Discouraged during a sprint (protect the goal) | Expected; re-prioritize the backlog anytime |
| **Primary metric** | Velocity (points per sprint) | Flow metrics (cycle time, throughput) |
| **Best fit** | Feature teams that can plan a scope and protect it | Flow/interrupt-driven work: ops, support, platform |
| **Board reset** | Board typically resets each sprint | Board persists; work flows through continuously |

The one-sentence version: **Scrum is a set of timeboxed commitments with prescribed roles and events; Kanban is a continuous-flow overlay you drop onto whatever you already do, whose whole engine is limiting WIP and watching flow.**

Neither is "more Agile." Both express the same Agile values (Week 1) — respond to change, deliver working software often, reflect and adjust — with different machinery.

## 7. When Kanban is the wrong answer

Kanban is not a universal upgrade. Reach for Scrum (or keep it) when:

- The team benefits from a **rhythm** — a predictable planning-and-review heartbeat that stakeholders can rely on.
- Work is **plannable** in batches and mostly protected from interruption.
- The team is **new to Agile** and needs the scaffolding of prescribed roles and events to build the habits. Kanban's "start with what you do now" can quietly mean "keep doing the dysfunctional thing you do now" if the team has no healthy baseline.

Kanban gives you fewer guardrails. That's freedom for a mature team and a trap for an undisciplined one. Choosing between them is Lecture 3's job.

## 8. Check yourself

- What are the three core Kanban practices you must know, and which one is "load-bearing"?
- Why does putting a `(done)` buffer column on the board reveal a bottleneck you'd otherwise miss?
- Your `In Progress` column is at its WIP limit and you have a free hour. What does Kanban tell you to do — and why is starting a new item the wrong move?
- Name three mechanisms by which limiting WIP improves delivery.
- Give two concrete differences between the Kanban daily flow meeting and the Scrum daily scrum.
- Name a team for which Kanban clearly beats Scrum, and one for which Scrum clearly beats Kanban.

If you can answer all six without scrolling up, move to Lecture 2.

## Further reading

- **Kanban University — "What is Kanban?"** (the Anderson lineage): <https://kanban.university/kanban-guide/>
- **Atlassian Agile Coach — Kanban:** <https://www.atlassian.com/agile/kanban>
- **"Kanban vs. Scrum" — Atlassian:** <https://www.atlassian.com/agile/kanban/kanban-vs-scrum>
- **The Kanban Guide (free PDF, Kanban.university):** linked from the guide page above.
