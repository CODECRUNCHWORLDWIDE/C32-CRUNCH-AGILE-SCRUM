# Week 7 — Homework

Five problems, ~2.5 hours total. Do them on the practice repo/project you built in the exercises. Commit each to your portfolio under `c32-week-07/homework/`.

---

## Problem 1 — Audit a messy label set (25 min)

Find a real open-source repo with a sprawling label list (search GitHub for a popular project and open its `Issues → Labels`). In `label-audit.md`:

1. List its labels and sort each into an axis (type / priority / area / status / meta) or "orphan."
2. Identify at least **three problems**: duplicates (`bug` + `type: bug`), missing axes, priority inflation, unprefixed chaos, etc.
3. Propose a cleaned-up 3-axis scheme for that project — the labels you'd keep, rename, or delete.

**Acceptance:** `label-audit.md` with the sorted table, three named problems, and a proposed scheme.

---

## Problem 2 — Milestones as sprints, scripted (25 min)

Write `sprints.sh` that creates **the next three sprint milestones** on your repo via `gh api`, each two weeks apart with a due date, and a one-line goal in the description.

**Acceptance:**

- `sprints.sh` runs clean and creates three dated milestones.
- A verification command in the file that lists milestones with their due dates and open/closed counts.
- One sentence: why is milestone-as-sprint a better fit for Scrum than milestone-as-release here?

---

## Problem 3 — Build a fifth view (25 min)

Add a new saved view to your project that answers a question the four exercise views don't. Some ideas: **"Blocked"** (`label:blocked`), **"Unestimated"** (`no:estimate` — items missing a story-point estimate), **"This week's P0/P1"** (`iteration:@current priority:P0,P1`).

**Acceptance:**

- Screenshot of the view.
- In `view-05.md`: the exact filter query, the layout/grouping, and the one sentence describing the question it answers and who'd use it.

---

## Problem 4 — Prove an automation with a paper trail (30 min)

Pick one automation on your board (e.g., **Item closed → Done**). Demonstrate it end to end and capture the evidence:

1. Screenshot the card's starting column.
2. Trigger it from the CLI (`gh issue close N`, or a `Fixes #N` commit).
3. Screenshot the card in Done.
4. In `automation-proof.md`, explain which tier this automation is, what event triggered it, and one failure mode (what would *stop* it from firing).

**Acceptance:** `automation-proof.md` with before/after screenshots and the three-part explanation.

---

## Problem 5 — Read a chart (25 min)

Configure the **burn-up** chart on your project for the current sprint (add a few closed items so there's a trend). In `chart-reading.md`:

1. Screenshot the burn-up.
2. Describe in plain English what the two lines are doing.
3. Answer: is this sprint on track, ahead, or behind — and how can you tell?
4. Answer: if the "total scope" line jumped up mid-sprint, what happened, and where would you raise it?

**Acceptance:** `chart-reading.md` with the screenshot and all four answers.

---

## Time budget

| Problem | Time |
|--------:|----:|
| 1 | 25 min |
| 2 | 25 min |
| 3 | 25 min |
| 4 | 30 min |
| 5 | 25 min |
| **Total** | **~2.5 h** |

After homework, ship the [mini-project](./mini-project/README.md) and take the [quiz](./quiz.md).
