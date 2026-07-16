# Mini-Project — Estimate a backlog and produce a first Sprint Plan

> Take a real backlog, estimate the whole thing in story points, then produce a **first Sprint Plan**: a Sprint Goal, a set of selected items, and the capacity math that justifies the selection. This is the week's capstone — everything from all three lectures lands here.

**Estimated time:** ~3–4 hours, best done Friday after the exercises and challenges.

This is the artifact a Product Owner and a team actually produce before Sprint 1 of a project. By the end you'll have a document you could hand to a real team and say "here's what we're doing first, and here's the math behind it."

---

## The backlog

Use **one** of these — pick whichever you'll enjoy more:

- **Option A (recommended):** the backlog you built in **Week 3's mini-project** ("turn a product idea into a backlog"). Reusing it means you're planning *your own* product, which is far more instructive.
- **Option B:** the provided backlog below — a **"community book-swap" web app** — if you'd rather not depend on Week 3.

<details>
<summary>Option B backlog — Book-Swap app (16 stories)</summary>

| # | Story |
|---|-------|
| 1 | A visitor can browse available books without an account. |
| 2 | A user can register with email + password. |
| 3 | A user can log in and log out. |
| 4 | A user can list a book they own (title, author, condition, photo). |
| 5 | A user can edit or delete their own listing. |
| 6 | A user can search listings by title or author. |
| 7 | A user can filter listings by distance from their location. |
| 8 | A user can request to swap for a listed book. |
| 9 | A book owner can accept or decline a swap request. |
| 10 | Both users see a confirmation with a suggested meetup once a swap is accepted. |
| 11 | A user can rate the other party after a completed swap. |
| 12 | A user has a profile page showing their listings and rating. |
| 13 | A user gets an email when someone requests one of their books. |
| 14 | An admin can remove an inappropriate listing. |
| 15 | A user can report a listing or another user. |
| 16 | The app is usable on a phone screen (responsive layout). |

</details>

You need **at least 12 stories** with acceptance criteria. If yours has fewer, add some.

---

## Deliverable

A directory in your portfolio `c32-week-04/mini-project/` containing:

1. `backlog-estimated.md` — the full backlog with a point value on every story and a one-line rationale.
2. `sprint-plan.md` — the first Sprint Plan (Goal + selected items + capacity math).
3. **Optional but encouraged:** a screenshot of the same data on a **GitHub Projects** board with a `Points` number field (setup in Lecture 2, §7).

---

## Suggested workflow

### Phase 1 — Establish references and estimate (60–90 min)

1. Pick **2–3 reference stories** from the backlog at different sizes (a small, a medium, a large) and fix their points. Write down *why* each is its number.
2. Rank the whole backlog smallest-to-largest before assigning numbers (Exercise 1's trick).
3. Point every story on the **1, 2, 3, 5, 8, 13, 20** scale. Any story at **13+ must be flagged to split** — do the split now and re-point the pieces.
4. Total the backlog. This is your project size in points.

### Phase 2 — Set a velocity assumption (15 min)

You have no history yet (it's Sprint 1). State an **assumed starting velocity** and justify it. Reasonable approach: use the **person-days method** from Lecture 3 for a hypothetical team, or simply assume a modest first-Sprint velocity (e.g., 15–20 for a small team) and note that you'll correct it after real data. Write the assumption down explicitly — an assumption you can see is one you can fix.

### Phase 3 — Compute capacity for Sprint 1 (30 min)

Invent a plausible-but-specific team and Sprint:

```text
Team:            3 developers, 2-week Sprint (10 days each)
This Sprint:     one dev onboarding, ~60% effective for the Sprint
Ceremonies:      ~1 day/person
Focus factor:    0.7 (new team, expect friction)
```

Work the capacity math (person-days → subtractions → focus factor → convert to points). Show every step. Land on a **point capacity** for Sprint 1.

### Phase 4 — Write the Sprint Plan (45–60 min)

1. **Sprint Goal:** one sentence naming an *outcome*, not a ticket list. It should describe a thin, valuable, shippable slice (often: "a visitor can browse and a user can list a book" — a walking skeleton).
2. **Select the Sprint Backlog:** pull stories from the top of the (prioritized) backlog that (a) **serve the Goal** and (b) **fit under capacity**, leaving slack. Show the running total.
3. **Show the math:** capacity vs. selected points, with a sentence on the slack you left and why.
4. **Forecast the whole project:** total backlog ÷ assumed velocity → a **range** of Sprints, stated as a range, plus the sentence you'd tell a stakeholder.
5. **Name what you deferred and why** — the stories that didn't make the cut and whether it's about capacity or about the Goal.

### Phase 5 — Polish + commit (20 min)

Re-read `sprint-plan.md` out loud. Would a stranger understand what Sprint 1 delivers and why those items? Tighten. Commit and push.

---

## Acceptance criteria

- [ ] `backlog-estimated.md` has **≥ 12 stories**, each with a point value on the Fibonacci scale and a one-line rationale.
- [ ] You stated **2–3 reference stories** and their points before estimating the rest.
- [ ] Every story originally ≥ 13 was **split** and the pieces re-pointed (or a clear justification for keeping it whole).
- [ ] `sprint-plan.md` contains a **one-sentence Sprint Goal** describing an outcome, not a task list.
- [ ] Capacity is computed with **shown arithmetic** (person-days → subtractions → focus factor → points).
- [ ] The **selected points are less than capacity** (you left slack), and you say why.
- [ ] Every selected item **serves the Sprint Goal**; deferred items are named with a reason.
- [ ] The project forecast is a **range of Sprints**, not a single false-precision number.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Estimation quality | 25% | Consistent, reference-anchored points; risk reflected in numbers; big stories split |
| Capacity math | 20% | Correct, shown, realistic; slack left below capacity |
| Sprint Goal | 20% | A crisp outcome sentence; selected items visibly serve it |
| Forecast honesty | 15% | A range, not a date; a clear stakeholder message |
| Prioritization | 10% | Selected slice is thin, valuable, and shippable; deferrals justified |
| Clarity | 10% | A stranger could read the plan and know what Sprint 1 delivers |

---

## Why this matters

This is the deliverable that turns Weeks 1–3 (why Agile, the Scrum framework, a real backlog) into something a team can *act on*. In **Week 5** you'll take exactly this plan, build it on a GitHub Projects board, and run the Sprint against it — standups, the board, the daily scrum. A sloppy plan makes a miserable Sprint; a clear one makes Week 5 easy. Do this well and you're carrying momentum straight into running your first real Sprint.

---

When done: push and start [Week 5 — Running a Sprint](../../week-05-running-a-sprint/).
