# Exercise 2 — Audit a Set of Stories Against INVEST

**Goal:** Take eight real-world-flavored stories, score each against INVEST, name the letter it fails, and rewrite the failures. By the end you can run INVEST from memory and spot the failing letter in seconds.

**Estimated time:** 45 minutes.

## The stories to audit

Copy this table into `solutions.md`. These are drawn from **CrunchEats**, the campus food-ordering app. Several are deliberately broken.

| # | Story |
|---|-------|
| A | As a student I want to browse today's menu so I can decide what to order. |
| B | As a developer I want to refactor the ordering module so the code is cleaner. |
| C | As a student I want the app to be fast. |
| D | As a student I want a complete account system — signup, login, password reset, two-factor auth, social login, and profile editing. |
| E | As a student I want to reorder my last meal in one tap so I don't have to rebuild the cart. |
| F | As a student I want to pay, but only after the vendor-onboarding story is finished. |
| G | As a student I want AI to predict what I'll want for lunch and pre-fill my cart. |
| H | Add a `POST /orders` endpoint that inserts a row into the `orders` table. |

## Step 1 — Score each story (20 min)

For each story A–H, fill this out in `solutions.md`:

```
Story X:
  I (Independent):  pass / FAIL
  N (Negotiable):   pass / FAIL
  V (Valuable):     pass / FAIL
  E (Estimable):    pass / FAIL
  S (Small):        pass / FAIL
  T (Testable):     pass / FAIL
  Primary failure:  <the single letter that most breaks this story, or "none">
  One-line reason:  <why>
```

You don't need every letter perfect — real stories rarely are. Identify the **primary** failure: the one that would most hurt if this story went into a sprint as-is. A few are actually fine — say so.

## Step 2 — Rewrite the broken ones (20 min)

At least **five** of the eight have a clear primary failure. For each broken story, write a fixed version beneath it. Guidance:

- **C** fails **T** (Testable) — give it a measurable target, or move it to the Definition of Done and say so.
- **D** fails **S** (Small) — it's an epic. Split it into a list of small stories (you don't have to write full stories, a bulleted list of titles is fine).
- **B** and **H** fail **V** (Valuable) — reframe so the value is visible to a user, or explain how you'd bundle/justify the technical work.
- **F** fails **I** (Independent) — remove or minimize the hard ordering dependency.
- **G** fails **E** (Estimable) — it's too unknown. Replace it with a **spike** first, then the real story.

## Step 3 — Reflect (5 min)

In two or three sentences: which INVEST letter was hardest for you to judge, and why? Most people find **V** (is this *really* valuable?) and **S** (is this *really* small?) the trickiest — note where your instinct differed from the analysis.

## Expected result

A `solutions.md` with an INVEST scorecard for all eight stories, a named primary failure for each, and rewritten versions of at least five.

## Done when…

- [ ] All eight stories scored across all six INVEST letters.
- [ ] Each has a named primary failure (or "none — this one's fine").
- [ ] At least five broken stories rewritten so they'd pass.
- [ ] Story D is split into a list of smaller stories.
- [ ] Story G is replaced with a spike + follow-up story.
- [ ] A short reflection on the hardest letter to judge.

## Stretch

- Two of the eight are genuinely fine as written. Identify them and defend why in one line each.
- For your rewrite of story E, add Given/When/Then acceptance criteria including one edge case (what if there is no "last meal" yet?).

## Submission

Commit `solutions.md` to your portfolio under `c32-week-03/exercise-02/`.
