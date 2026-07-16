# Exercise 1 — Point a backlog against a reference story

**Goal:** Size a small backlog in story points by comparing each item to a fixed reference story. By the end, "bigger, smaller, or the same?" is your automatic first move.

**Estimated time:** ~45–60 minutes.

## The reference story

Your team has already finished this story and agreed it is worth **3 points**. It is your ruler. Do not change it.

> **REF · "Add a contact form"** — a name/email/message form on a static marketing page that POSTs to an existing email-sending endpoint. Standard validation, no new backend, done this kind of thing before. **= 3 points.**

Keep the definition of a point in mind (Lecture 1): **effort + complexity + uncertainty**, on the Fibonacci scale **1, 2, 3, 5, 8, 13, 20**. Remember there is no "4" or "6."

## The backlog to estimate

You're building a small task-tracker web app. Size each item **relative to the 3-point reference**. For each, write the point value **and one sentence of rationale** into `solution.md`.

| # | Story |
|---|-------|
| 1 | Change the app's primary accent color from blue to green across the CSS theme. |
| 2 | Add a "due date" field to a task (DB column, form input, display). |
| 3 | Let a user drag-and-drop tasks to reorder them, persisting the new order. |
| 4 | Add full-text search across all of a user's tasks. |
| 5 | Show a "3 tasks due today" count badge in the header. |
| 6 | Integrate a third-party calendar (Google Calendar) two-way sync for due dates. |
| 7 | Add a confirmation dialog before deleting a task. |
| 8 | Add "email me a daily digest of my tasks" (scheduled job + email template + opt-in setting). |

## Steps

1. **Anchor first.** Re-read the reference. Fix its feel in your head: moderate, familiar, low-risk = 3.
2. **Sort before you score.** Quickly rank the eight items from smallest to largest *before* assigning any number. Relative order is easier than absolute size and it prevents anchoring mistakes.
3. **Score against the ruler.** For each item ask: more or less effort than the contact form? More complexity? More unknowns? Land on a card. If something feels "between 3 and 5," Fibonacci forces a choice — pick the one your rationale supports.
4. **Flag the risky ones.** Mark any item where *uncertainty* (not effort) is what drove the number up. Those are your candidates for a spike or a split.
5. **Sum it.** Total your points. Note which single item dominates the backlog.

## Expected result

Your `solution.md` should look like this (numbers are illustrative — yours may differ by a card with good reasoning):

```markdown
| # | Story                        | Points | Rationale                                         |
|---|------------------------------|-------:|---------------------------------------------------|
| 1 | Accent color change          |      1 | Trivial CSS, done before, no unknowns             |
| 2 | Due-date field               |      3 | Same shape as the reference: field + form + view  |
| 7 | Delete confirmation dialog   |      2 | Small UI, slightly less than the reference        |
| ...                                                                            |
| 6 | Google Calendar 2-way sync   |     13 | External API, auth, conflict handling, big unknowns |
```

A reasonable ranking, smallest to largest: **1, 5, 7, 2, 4, 3, 8, 6**. If the color change isn't your smallest and the calendar sync isn't your largest, re-examine — those two are near the ends for almost everyone.

## Done when…

- [ ] `solution.md` has a point value **and** a one-sentence rationale for all eight stories.
- [ ] Every value is a real card on the scale (1, 2, 3, 5, 8, 13, 20) — no 4s, 6s, or 7s.
- [ ] You ranked the items smallest-to-largest before scoring, and the order is defensible.
- [ ] You flagged at least one story whose size is driven by **uncertainty**, not effort.
- [ ] You can state, in one sentence, which story dominates the backlog and whether it should be **split** before a Sprint takes it on.

## Stretch

- Re-point the backlog with a **different reference**: call story #2 (due-date field) your 3 instead. Do any relative sizes change? They shouldn't much — if they do, your anchor was shaky.
- Convert your Fibonacci numbers to **t-shirt sizes** (XS–XL). Which scale felt more honest for this backlog, and why?
- Pick the 13-point story and **split it** into two or three stories each ≤ 5. (Preview of the value of small stories — Week 8's flow metrics love small.)

## Submission

Commit `solution.md` to your portfolio under `c32-week-04/exercise-01/`.
