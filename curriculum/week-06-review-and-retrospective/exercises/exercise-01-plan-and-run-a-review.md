# Exercise 1 — Plan and run a sprint review demo

**Goal:** Turn a completed sprint (real, or the one you built in Week 5) into a proper Sprint Review — a working-software demo with an agenda — and capture stakeholder feedback as backlog candidates rather than promises.

**Estimated time:** ~1 hour (15 min plan, 30 min run, 15 min capture).

## Setup

Use the sprint from Week 5's mini-project if you have one. If not, use any small project you've built — even a personal side project counts as long as *something runs*. You need:

- One or more **done** backlog items (meeting a Definition of Done) that you can demo live.
- At least one **stakeholder** — a classmate, friend, mentor, or teammate playing the role of "someone who depends on this product." Brief them: *react honestly, ask questions, request things.*
- A place the demo can run that isn't only your laptop's local state — a deployed branch, a preview URL, or at minimum a clean run someone else could reproduce.

## Steps

### 1. Write the agenda (10 min)

Create `review-agenda.md`. Fill in a timeboxed plan based on the Lecture 1 shape:

```markdown
# Sprint Review — <sprint name/date>

Sprint Goal: <one sentence — what this sprint was trying to achieve>
Timebox: 30 min

1. Frame (2 min)      — restate the goal; what "success" meant
2. Demo (15 min)      — items to show, in order:
     - [ ] #<id> <item> — done? (DoD met: y/n)
     - [ ] #<id> <item> — done?
3. Not done (3 min)   — what didn't finish + why (honest, no theater)
4. Feedback (7 min)   — stakeholder reactions captured as backlog candidates
5. What's next (3 min) — PO sketches likely next priorities (NOT planning)
```

### 2. Prepare the demo (5 min)

- For each item you plan to show, confirm it **meets the DoD**. Anything that doesn't, move to the "Not done" section — do not fake it.
- Write the *user-facing story* of each demo: "A user wants to X. Watch — I do X, and here's the result." Not "I built a POST endpoint."
- Open the running product (preview URL / deployed branch) so it's ready. No live `npm install` in front of the audience.

### 3. Run it (30 min)

- **Frame** it: read the Sprint Goal out loud.
- **Demo, then shut up.** Show each item and hand the product to the stakeholder where you can ("you try adding an item"). Resist narrating over silence.
- Be honest about **what didn't finish** and why. One or two sentences. No excuses theater.
- **Ask open questions:** "What would you do with this?" / "Where did that confuse you?" — not "does this look good?"

### 4. Capture feedback (15 min)

In `feedback-log.md`, record every reaction as a **backlog candidate**, not a commitment:

```markdown
| Feedback (verbatim) | Underlying need | Backlog candidate | Priority guess |
|---------------------|-----------------|-------------------|---------------:|
| "Can it export to PDF?" | Wants to email a record | Add PDF export of an order | Med |
| "The cart didn't save when I refreshed" | Expects persistence | Persist cart across sessions | High |
```

Note where you were tempted to say "sure, next sprint" — and didn't. That restraint is the skill.

## Expected result

- `review-agenda.md` with a timeboxed plan.
- A demo that **ran** — real software, ideally touched by the stakeholder.
- `feedback-log.md` translating raw reactions into prioritized backlog candidates.

## Done when…

- [ ] `review-agenda.md` exists and is timeboxed.
- [ ] You demoed at least one item that genuinely meets your DoD.
- [ ] A stakeholder gave at least three pieces of feedback, captured in `feedback-log.md` as candidates (not promises).
- [ ] Your "Not done" section is honest — no item shown that wasn't really done.
- [ ] You can name one moment you resisted committing to a request live.

## Stretch

- Run the demo from a **preview/staging URL** the stakeholder opens on their *own* device. Note how much more feedback hands-on generates vs. watching.
- Convert your top-priority backlog candidate into a real GitHub issue labeled `from:review`.

## Submission

Commit `review-agenda.md` and `feedback-log.md` to your portfolio under `c32-week-06/exercise-01/`.
