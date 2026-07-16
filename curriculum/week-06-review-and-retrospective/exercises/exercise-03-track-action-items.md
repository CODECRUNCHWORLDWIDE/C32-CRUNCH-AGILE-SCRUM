# Exercise 3 — Turn retro output into tracked action items

**Goal:** Take the 1–3 chosen improvements from Exercise 2 and turn each into a **SMART, owned, tracked** action item — a real GitHub issue on your sprint board, not a line in a doc no one reopens. This is the step where a retro stops being talk and becomes change.

**Estimated time:** ~1 hour.

## Setup

- Your `retro-notes.md` from Exercise 2 (its "chosen improvements" list).
- A GitHub repo with a **GitHub Projects** board (reuse your Week 5 board).
- The **`gh` CLI** authenticated: run `gh auth status` — if it errors, `gh auth login`.

## Steps

### 1. Make each improvement SMART (15 min)

For every chosen improvement, rewrite the rough draft into a SMART action. Fill this table in `action-items.md`:

| Field | Example |
|-------|---------|
| **Problem** (from retro) | Integration bugs surface on the last day |
| **Action** (Specific) | Merge feature branches to `integration` by end of day 3, behind a flag |
| **Type** | Process change |
| **Owner** (one name) | @marcus |
| **Measurable / Done when** | ≥80% of stories merged by day 3; late-sprint integration bugs ≤2 |
| **Due** (Time-bound) | This sprint |
| **Root-cause link** | #412 |

Reject any "action" you can't make specific and measurable — that's a symptom, not an action. Dig for the real change.

### 2. Assign a single owner each (5 min)

- **One name per item**, and the owner **opts in** — no assigning-in-absentia.
- If the same person owns everything, rebalance. Improvement work is shared.

### 3. Create a tracked issue per item (20 min)

Create a GitHub issue for each, labeled so you can find and count them later:

```bash
# Create the retro-action label once (ignore error if it exists):
gh label create retro-action --color FBCA04 --description "Improvement from a retrospective" 2>/dev/null || true
gh label create process --color 0E8A16 2>/dev/null || true

# One action item → one tracked issue:
gh issue create \
  --title "Merge to integration branch by end of day 3 (behind a flag)" \
  --body "From retro 2026-07-10.
Owner: @marcus
Type: process change
Done when: >=80% of stories merged by day 3; late-sprint integration bugs <=2.
Root cause of #412." \
  --label "retro-action,process" \
  --assignee marcus
```

Repeat for each action item. Confirm they were created:

```bash
gh issue list --label retro-action
```

### 4. Put them on the sprint board (15 min)

- Add each `retro-action` issue to your **current sprint** in GitHub Projects (via the web UI or `gh project item-add`). They compete for capacity with feature work *on purpose* — improvement is real work.
- Set each item's status to your board's first column (e.g. `Todo`).
- In `action-items.md`, note where each issue lives (issue number + which sprint).

## Expected result

Each retro improvement now exists as a labeled, assigned, board-tracked GitHub issue — as visible and trackable as any user story.

## Done when…

- [ ] `action-items.md` has a SMART row for each chosen improvement.
- [ ] Every action item has **one named owner** who opted in.
- [ ] Each is a real GitHub issue labeled `retro-action` and assigned.
- [ ] `gh issue list --label retro-action` shows them all.
- [ ] Each issue is added to the current sprint on your Projects board.
- [ ] No item is owned by "the team."

## Stretch

- Add a `retro-action` **saved filter/view** on your Projects board so anyone can see open improvements at a glance.
- Write yourself a one-line reminder to **revisit these at the next retro** — the follow-through loop from Lecture 3 §6 is what makes any of this matter.

## Submission

Commit `action-items.md` (with links to the created issues) to your portfolio under `c32-week-06/exercise-03/`.
