# Exercise 1 — Spot the waterfall smells

**Goal:** Read a described project, identify the waterfall failure modes hiding in it, and name the concrete symptom that reveals each one. This trains the diagnostic instinct you'll use for the rest of the course.

**Estimated time:** ~1 hour.

**Depends on:** Lecture 1.

## The scenario

Read this project description slowly. It's a composite of real projects, written to hide several problems in plain sight.

> **Project: "Atlas" — a customer support portal for MidCorp Insurance.**
>
> In January, a business analyst spent six weeks interviewing the support team and produced a 90-page requirements document. It was signed off by the VP of Support in March. The engineering team — a database group, a backend group, and a frontend group, sitting in three different offices — each took the parts of the document relevant to them and began building against the interface descriptions in the appendix.
>
> The plan is a single launch in November. Until then, there are no demos to the support team, because "there's nothing to show until it's all connected." The three groups sync by email; each maintains its own copy of the interface spec. The frontend group asked in June whether dates would arrive as strings or numbers and never got a clear answer, so they guessed.
>
> In August, a competitor launched a feature that lets customers upload photos of damage directly. The VP of Support wants Atlas to do this too, but the contract with the engineering vendor lists 47 fixed features and adding photo upload triggers a formal change request that legal estimates will take six weeks to negotiate.
>
> Integration is scheduled for October — one month before launch.

## What to do

Produce a file `smells.md` with the following.

### Part A — Identify the failure modes (30 min)

For each of the **three failure modes** from Lecture 1 (late feedback, integration hell, change-treated-as-failure), do this:

1. **Name the failure mode.**
2. **Quote the specific sentence(s)** from the scenario that reveal it.
3. **Explain in 2–3 sentences** what will likely go wrong as a result.

You should find at least one clear instance of each of the three. Some sentences reveal more than one.

### Part B — Predict the disaster (15 min)

Write a short paragraph (5–8 sentences) predicting how the November launch actually goes. Be specific: what breaks in October integration? What does the support team say when they finally see Atlas? What happens with the photo-upload feature?

### Part C — One-line fixes (15 min)

For each failure mode you found, write **one sentence** naming the single change that would most reduce that risk. Don't design a whole process — just the highest-leverage fix. (Example shape: "Instead of X, do Y.")

## Expected result

A strong `smells.md`:

- Correctly identifies all three failure modes with a direct quote for each.
- The "late feedback" find points at the no-demos-until-November / signed-off-in-March gap.
- The "integration hell" find points at the three separate offices, separate copies of the spec, the dates guess, and integration one month before launch.
- The "change treated as failure" find points at the 47 fixed features + six-week change-request negotiation for photo upload.
- The disaster prediction is concrete, not generic ("it'll be late" is weak; "the date-format mismatch surfaces in October integration and the frontend needs a week of rework it wasn't scheduled for" is strong).

## Done when…

- [ ] `smells.md` names all three failure modes.
- [ ] Each failure mode has a direct quote from the scenario as evidence.
- [ ] Each has a 2–3 sentence consequence.
- [ ] Part B predicts a specific disaster, not a vague one.
- [ ] Part C gives one high-leverage fix per failure mode.
- [ ] Committed to `c32-week-01/exercises/`.

## Stretch

- Find a *fourth* problem not on the three-failure-mode list (hint: look at how the three groups communicate, and at team topology). Name it and say which Agile principle from Lecture 3 addresses it.
- Rewrite the vendor contract clause about the 47 features into a shape that would let Atlas add photo upload without a six-week fight. (Preview of Challenge 1.)
