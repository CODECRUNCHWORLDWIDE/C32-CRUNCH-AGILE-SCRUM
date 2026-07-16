# Week 3 — Homework

Five problems, ~4 hours total. Commit each to your portfolio under `c32-week-03/homework/`. These reinforce the lectures between the exercises and the mini-project.

---

## Problem 1 — Rewrite ten bad stories (45 min)

Below are ten poorly-written stories. In `rewrites.md`, for each one: (a) name the biggest problem in a few words, and (b) rewrite it well.

1. As a user I want a dashboard.
2. As a user I want the system to be secure.
3. Build the login API.
4. As a user I want everything about my account — settings, billing, history, notifications, privacy, and export — in one release.
5. As a user I want a button in the top right that's blue and 44px and says "Go".
6. As a user I want notifications so that I get notifications.
7. As an admin I want reports (make them good).
8. As a user I want AI.
9. As a user I want the page to load fast.
10. As a user I want to log in, but only after the whole design system is finished.

**Acceptance:** `rewrites.md` names a problem and gives an improved story for all ten. At least two rewrites should mention which INVEST letter the original failed.

---

## Problem 2 — INVEST flashcards, from memory (30 min)

Without looking at the lecture, write out INVEST in `invest.md`: the six words, and for each, (a) the one-question test and (b) one sentence on what a *failure* looks like. Then do the same for **DEEP** (backlog health) and the **3 Cs** of a story.

**Acceptance:** All three checklists (INVEST, DEEP, 3 Cs) reproduced from memory, then checked against the lectures with corrections marked in a different style (e.g., ~~struck-through~~ or **bold**). The point is to see what you *didn't* remember.

---

## Problem 3 — Acceptance criteria for a real feature (60 min)

Pick a feature from an app you use daily (e.g., "archive an email", "add a song to a playlist", "split a bill in a payments app"). In `criteria.md`:

1. Write it as a proper user story.
2. Write **one happy-path** Given/When/Then scenario.
3. Write **at least four edge-case** scenarios, each from a *different* category (empty, boundary, invalid, conflict, permission, failure/offline).
4. List two things you're explicitly declaring **out of scope**.

**Acceptance:** `criteria.md` has the story, ≥5 total G/W/T scenarios spanning ≥4 edge categories, and ≥2 out-of-scope lines. Every "Then" is observable and uses concrete values.

---

## Problem 4 — Split three epics (45 min)

In `splits.md`, split each of these epics into 3–6 vertical, valuable stories. For each epic, name which splitting pattern you used (workflow / data / effort / other).

1. "As a user I want to import my data from another app."
2. "As a shopper I want to return an item I bought."
3. "As a teacher I want to grade student submissions."

**Acceptance:** All three epics split into small, valuable slices; the splitting pattern named for each; and for one epic of your choice, a note on which slice you'd ship first and why.

---

## Problem 5 — Audit a real backlog with DEEP (30 min)

Find a public backlog or issue tracker (a GitHub repo's Issues tab for an open-source project works well — try a project you use). In `deep-audit.md`:

1. Link the backlog you looked at.
2. Score it against **DEEP** — one paragraph per letter (Detailed-appropriately, Emergent, Estimated, Prioritized).
3. Note one thing the project does well and one thing you'd change.

**Acceptance:** `deep-audit.md` links a real backlog and scores all four DEEP letters with evidence (e.g., "the top 5 issues have detailed repro steps; issues from 2019 are still open and untouched — weak on *emergent*").

---

## Time budget

| Problem | Time |
|--------:|----:|
| 1 | 45 min |
| 2 | 30 min |
| 3 | 1 h |
| 4 | 45 min |
| 5 | 30 min |
| **Total** | **~3.5–4 h** |

After homework, take the [quiz](./quiz.md), then ship the [mini-project](./mini-project/README.md).
