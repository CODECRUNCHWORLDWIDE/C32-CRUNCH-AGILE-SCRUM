# Exercise 1 — Build a Kanban Board with WIP Limits

**Goal:** Turn a GitHub Project into a working Kanban board whose columns mirror a real workflow, with explicit WIP limits you actually enforce. By the end you can build the board the capstone will ask you to design.

**Estimated time:** ~1.5 hours.

## Setup

You need a free GitHub account and a Project (Projects v2). If you built one in Week 5 or 7, reuse it. Otherwise:

1. Go to your profile → **Projects** → **New project** → start from the **Board** template.
2. Name it `c32-w8-kanban`.
3. Create 8–10 issues in any repo you own (they can be throwaway: "Add login page," "Fix nav bug," "Write API docs," etc.). Add them to the project.

You now have a board with a default `Status` field (`Todo` / `In Progress` / `Done`).

## Part A — Model your real workflow (20 min)

The default three columns hide the waiting states where time is lost (Lecture 1, §3). Redesign the `Status` field to reflect a fuller flow. Edit the `Status` single-select field and set these options, in order:

```
Backlog → Ready → In Progress → In Review → Done
```

`Ready` is the buffer of prioritized, well-formed work that's cleared to start. `In Review` is its own column because "waiting for review" is real time, not a footnote. Drag your issues so a few sit in each column.

Write one sentence in a file `board-design.md` explaining *why* each column exists — especially why you split `Ready` and `In Review` out instead of using plain `Todo`/`In Progress`/`Done`.

## Part B — Set and label WIP limits (25 min)

GitHub Projects does not hard-enforce WIP limits, so you enforce them by **policy + a visible signal**. Do both:

1. In `board-design.md`, write down a WIP limit for each active column, with a one-line justification. A sane starting point for a solo learner simulating a 3-person team:

   | Column | WIP limit | Why |
   |--------|----------:|-----|
   | Ready | 4 | Enough primed work, not a hoard |
   | In Progress | 3 | ~one per developer; forces finishing |
   | In Review | 2 | Review is the usual bottleneck; cap it tight |

2. Make the limit **visible on the board**. Rename each column's display to include the cap, or add a note — e.g. set the column header context so anyone reading the board sees `In Progress (3)`. (If your tool can't rename the swimlane, record the limits in a pinned note or the project README so they're visible, not tribal knowledge.)

## Part C — Feel the limit bite (20 min)

Now simulate flow and hit the wall on purpose.

1. Fill `In Progress` to its limit (3 items).
2. Try to pull a 4th item from `Ready` into `In Progress`. **Stop.** You're at the limit.
3. In `board-design.md`, answer: *You have free time and In Progress is full. What are the three things Kanban says you should do instead of starting item #4?* (Hint: help finish something in flight; review a waiting item; improve the board/policies.)
4. Move one `In Progress` item to `In Review`. Notice `In Review` is now at 1 of 2. Move another. Now `In Review` is full — and *now* you can pull from `Ready` into `In Progress`. Record what you observed about how work "pulls" through the board.

## Part D — Write the explicit policies (15 min)

Kanban's 4th practice is "make policies explicit." In `board-design.md`, add a short **Definition of Done per column** — the rule for when an item may leave that column:

- **Ready → In Progress:** item has a clear acceptance criterion and no blocking dependency.
- **In Progress → In Review:** code is written and self-tested; a PR is open.
- **In Review → Done:** PR approved and merged; acceptance criterion met.

## Expected result

A GitHub Project board with five workflow-mirroring columns, visible WIP limits, and a `board-design.md` that captures the column rationale, the limits, the "what to do when full" answer, and the per-column policies.

## Done when…

- [ ] The board has columns that mirror a real workflow, including at least one explicit waiting/buffer state (`Ready` or `In Review`).
- [ ] Every active column has a WIP limit that is **visible on or beside the board**, not just in your head.
- [ ] `board-design.md` justifies each column and each limit in one line.
- [ ] You demonstrated (and described) pulling an item and hitting a WIP limit.
- [ ] `board-design.md` lists a Definition of Done for each column transition.

## Stretch

- Add a `Blocked` visual signal (a label or a field) and a policy for how blocked items are surfaced daily.
- Add an **expedite lane** policy: how does a genuine emergency jump the queue, and what's the rule that stops "everything is an emergency"?
- Turn on **Projects Insights** and note which chart would let you watch these WIP limits over time.

## Submission

Commit `board-design.md` and a screenshot of your board to your portfolio under `c32-week-08/exercise-01/`.
