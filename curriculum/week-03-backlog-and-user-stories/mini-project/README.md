# Mini-Project — From Idea to an Ordered Backlog of INVEST Stories

> Take one product idea and turn it into a real, ordered Product Backlog: INVEST user stories with acceptance criteria, epics left vague, sizes on the top, and a defensible order. This is the artifact a Product Owner brings to a team's first sprint planning.

**Estimated time:** 5 hours, spread across Friday and Saturday.

This week's lectures gave you the pieces — backlogs, DEEP, user stories, INVEST, acceptance criteria, splitting. The mini-project assembles them into the one deliverable that ties Week 3 together and feeds directly into Week 4 (estimation) and Week 5 (running a sprint on this exact backlog). Do this well and the next two weeks are mostly mechanical.

---

## Choose your product

Pick **one** idea you understand well enough to have opinions about. Options:

- **Reuse** the StudySwap backlog from Challenge 1 (recommended — you've already started).
- One of the course products: **CrunchEats** (campus food ordering), **CrunchNotes** (student notes), **CrunchConnect** (club networking).
- **Your own** idea — a tool for your hackathon team, your club, your side project. Best if you're genuinely motivated by it.

Whatever you pick, you must be able to name its **one-sentence core value**. If you can't, pick something else.

---

## Deliverable

A directory in your portfolio repo `c32-week-03/mini-project/` containing:

1. `product-brief.md` — the idea framed: core value, 3–4 personas, the riskiest assumption, and the "walking skeleton" (the thinnest path through the product that delivers value).
2. `backlog.md` — the ordered backlog itself (details below).
3. `story-map.md` (or an image/link) — a story map: the user journey across the top, stories stacked below by priority, with a line marking your first release slice.
4. `README.md` — a short cover note: what the product is, how to read your backlog, and what you'd do next.

You may build the backlog as **GitHub Issues on a GitHub Project board** instead of `backlog.md` (recommended if you're comfortable — it's Week 5's home). If you do, export or screenshot it and link it from `backlog.md`.

---

## Requirements for `backlog.md`

- **At least 18 items**, ordered top-to-bottom in a single strict sequence (no ties).
- A healthy **mix of PBI types**: mostly user stories, plus **≥2 epics** (one-liners, left un-split on purpose), **≥1 spike**, and **≥1 enabler/technical item** with its value named.
- Every user story in **`As a … I want … so that …`** form with a "so that" that survives the "so what?" test.
- The **top 8 stories** each carry:
  - **Acceptance criteria** — at least one happy-path *and* one edge case. Use Given/When/Then for behavioral stories.
  - A **rough size** (T-shirt: S/M/L/XL, or a story-point guess — you'll formalize this in Week 4).
  - A note that they meet your **Definition of Ready** (write a short DoR at the top of the file and check the top 8 against it).
- **At least one epic must be split** somewhere in the backlog: show the epic *and* the stories you broke out of it, and note which splitting pattern (workflow / data / effort) you used.
- A short **ordering rationale**: for the top 6, one line each explaining why it sits where it does (value / cost / risk / dependency).

---

## Suggested workflow

### Friday — draft (2.5h)

1. **Frame (30 min).** Write `product-brief.md`: core value, personas, riskiest assumption, walking skeleton.
2. **Brain-dump (45 min).** List every capability the product might need — fast and rough, no ordering, no polishing. Aim for 25–30 raw items. Don't filter yet.
3. **Shape into stories (60 min).** Convert the dump into INVEST stories. Merge duplicates, promote big ones to epics, cut anything you'd never build. Kill the "As a user" phrasing — name personas.
4. **Rough order (15 min).** Drag the walking-skeleton stories to the top. Leave the rest loosely ranked; you'll tighten tomorrow.

### Saturday — refine, order, polish (2.5h)

5. **Detail the top (60 min).** For the top 8, write acceptance criteria (happy + edge), add sizes, and check them against your Definition of Ready. Split at least one epic here.
6. **Order strictly (30 min).** Force a single sequence, no ties. Write the top-6 rationale lines.
7. **Story map (30 min).** Lay out the journey and mark your first release slice (a thin horizontal cut). Tools: Excalidraw, a markdown table, or paper + photo.
8. **DEEP-check & polish (30 min).** Run DEEP over the whole thing. Write the cover `README.md`. Re-read aloud; tighten the "so that" clauses.

---

## Acceptance criteria

- [ ] `product-brief.md` states a one-sentence core value, 3–4 personas, the riskiest assumption, and a walking skeleton.
- [ ] `backlog.md` has ≥18 items in a strict order (no ties).
- [ ] The backlog includes ≥2 epics (un-split one-liners), ≥1 spike, ≥1 enabler.
- [ ] Top 8 stories each have acceptance criteria (≥1 happy + ≥1 edge), a size, and pass a stated Definition of Ready.
- [ ] At least one epic is visibly split, with the pattern named.
- [ ] Top-6 ordering rationale is present (one line each, citing value/cost/risk/dependency).
- [ ] A story map exists with a marked first-release slice.
- [ ] Every "so that" survives the "so what?" test.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|-------:|--------------------|
| Story quality | 25% | INVEST-shaped, honest value clauses, right size |
| Acceptance criteria | 20% | Given/When/Then, real values, covers happy path + meaningful edges |
| Ordering | 20% | Strict sequence; rationale cites value/cost/risk/dependency, not vibes |
| Backlog health (DEEP) | 15% | Sharp top, vague bottom, sizes on top, no ties, mixed PBI types |
| Splitting | 10% | An epic split into valuable vertical slices, pattern named |
| Story map + framing | 10% | Journey is clear; the first-release slice is a genuinely thin, usable thread |

---

## Why this matters

This backlog is not a throwaway. In **Week 4** you'll estimate these exact stories with planning poker and use them to plan a first sprint. In **Week 5** you'll load the top of this backlog onto a live GitHub Projects board and *run a sprint against it*. A weak backlog now means weak planning and a messy sprint later; a strong one carries you through half the course.

More broadly: the ability to turn "I have an idea" into "here's the ordered list of what to build, and why in that order" is the single most transferable skill in this course. Every hackathon, internship, and first job assumes you can do it. Now you can — on paper. Make it real.

---

When done: commit, push, and start [Week 4 — Planning & Estimation](../../week-04-planning-and-estimation/). Bring this backlog with you.
