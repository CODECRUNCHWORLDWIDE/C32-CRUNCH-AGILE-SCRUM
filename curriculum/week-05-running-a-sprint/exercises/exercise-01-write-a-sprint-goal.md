# Exercise 1 — Write a Strong Sprint Goal

**Goal:** Take a raw, unfocused backlog and produce one Sprint Goal that is an *outcome*, not an inventory — and that would survive a mid-sprint scope fight.

**Estimated time:** ~60 minutes. **You need:** a text file. No tooling.

## The backlog

You've inherited the following sprint backlog for a small notes app. The team's velocity is about **13 points**. The items (with estimates) are:

| # | Item | Est |
|--:|------|----:|
| 1 | Users can create a note | 2 |
| 2 | Users can edit a note | 2 |
| 3 | Users can delete a note | 1 |
| 4 | Notes autosave every few seconds | 3 |
| 5 | Add a dark mode toggle | 2 |
| 6 | Refactor the storage layer to be async | 5 |
| 7 | Add a "share note by link" feature | 5 |
| 8 | Fix: long notes overflow the screen | 1 |
| 9 | Add analytics events for note actions | 2 |

That's 23 points of *stuff* competing for 13 points of capacity. Your job is not to pick 13 points of items — it's to find the **outcome** worth committing to, then let the items fall out of it.

## Steps

1. **Read for the story.** Ask: what could a user *do at the end of this sprint that they can't do now* that would be worth a demo? Write that down in one plain sentence.
2. **Draft the goal** using the scaffold from Lecture 1:
   ```
   So that <who> can <new capability>,
   this sprint we will <deliver this outcome>.
   ```
3. **Select the items that serve the goal.** Mark each of the nine items as **Core** (needed for the goal), **Secondary** (nice, fits if there's room), or **Out** (not this sprint). Keep the Core set at or under ~13 points.
4. **Apply the deletion test.** Try to delete one Core item without breaking the goal. If you *can*, your goal might be too broad or the item might be Secondary. If deleting *any single item* breaks it, your goal is probably an inventory — reshape it.
5. **Pressure-test it.** Imagine a stakeholder on day 4 says "can we also add share-by-link?" Write the one sentence you'd say back, referencing your goal.
6. **Write the runner-up.** Draft a *second, different* goal from the same backlog (e.g. focused on reliability instead of core CRUD). One sentence on why you'd pick one over the other.

## Expected result

A file `sprint-goal.md` containing:

- Your chosen Sprint Goal (one sentence, outcome-shaped).
- The nine items tagged Core / Secondary / Out, with a one-line reason each.
- Your deletion-test result.
- Your one-sentence response to the day-4 share-by-link request.
- The runner-up goal + why you chose the one you chose.

## Sample of a strong answer (don't peek until you've drafted yours)

<details>
<summary>Reveal after attempting</summary>

**Goal:** *So that a user can capture and manage their notes without fear of losing work, this sprint we deliver create/edit/delete with reliable autosave.*

- Core: #1 create (2), #2 edit (2), #3 delete (1), #4 autosave (3), #8 overflow fix (1) = **9 pts**. All serve "capture and manage without losing work."
- Secondary: #5 dark mode (2), #9 analytics (2) — fit if there's room, don't touch the goal.
- Out: #6 async refactor (5, internal, no user outcome this sprint), #7 share-by-link (5, a *different* goal — a whole feature of its own).
- **Deletion test:** drop dark mode → goal intact (good, it was Secondary). Drop autosave → goal breaks ("without losing work" is gone) → autosave is correctly Core.
- **Day-4 response:** "Share-by-link is a great next goal — I'm adding it to the backlog for the PO to rank. It's not part of *this* sprint's goal, which is reliable capture and management."
- **Runner-up:** a reliability-first goal ("make the storage layer async and rock-solid"). Rejected because it delivers no visible user outcome to demo — Week 6's review would have nothing to show.

</details>

## Done when…

- [ ] `sprint-goal.md` exists with a single, outcome-shaped Sprint Goal.
- [ ] All nine items are tagged Core / Secondary / Out with reasons.
- [ ] Your Core set is ≤ ~13 points and every Core item plausibly serves the goal.
- [ ] You wrote a one-sentence, goal-referencing response to the mid-sprint request.
- [ ] You can state, in one sentence, why an outcome goal beats "just do the top 13 points."

## Submission

Commit `sprint-goal.md` to your portfolio under `c32-week-05/exercise-01/`.
