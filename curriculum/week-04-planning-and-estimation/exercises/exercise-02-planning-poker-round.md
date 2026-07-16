# Exercise 2 — Run a planning-poker round (solo simulation)

**Goal:** Run a full planning-poker round by yourself by playing three distinct estimator "voices," so you experience the *mechanic* and — more importantly — the *disagreement-resolution* that is the whole point of the ritual.

**Estimated time:** ~45–60 minutes.

Planning poker is a team ritual, but you can simulate it solo and learn 80% of the value. The trick: genuinely *inhabit* three different perspectives, each with a legitimate reason to see the story differently. Don't strawman them — the exercise only works if all three voices are reasonable.

## The three voices

For each story you'll cast three votes, one per persona. Argue each one honestly.

| Voice | Perspective | Tends to… |
|-------|-------------|-----------|
| **Sam (senior)** | Has seen the codebase for years; knows the shortcuts and the landmines | Vote **low** where a helper already exists, **high** where hidden coupling lurks |
| **Riley (new)** | Joined last month; strong engineer, unfamiliar with *this* system | Vote **high** on anything that touches unknown parts of the code |
| **Jordan (product-minded)** | Thinks about acceptance criteria and edge cases first | Vote **high** when requirements are fuzzy, **low** when they're crisp |

## The stories

Scale: **1, 2, 3, 5, 8, 13, 20**, plus **`?`**. Reference: *"add a validated email field" = 2.*

1. **"Add a dark-mode toggle"** — a switch in settings that flips a CSS theme, remembered per user.
2. **"Export a user's data as CSV"** — a button that downloads all of a user's records as a CSV file.
3. **"Add real-time notifications"** — users see new activity without refreshing (mechanism unspecified).

## Steps

For **each** of the three stories, in `solution.md`:

1. **Clarifying questions.** Write 1–2 questions the Developers would ask the Product Owner *before* voting. (This is the highest-value step — do not skip it.)
2. **Round 1 — reveal.** Record each voice's card **and** a one-sentence rationale. Reveal all three "at once" (write them before you reconcile).
3. **Discuss the outliers.** The **highest** and **lowest** voters explain themselves. Write 2–3 sentences of the discussion — what does each know that the others don't?
4. **Round 2 — re-vote.** Record the new votes after the discussion. Do they converge?
5. **Record the outcome.** A single agreed number, *or* an explicit "send to refinement / write a spike" decision if they can't converge.

## Worked example (do this for all three; here's the shape)

```markdown
### Story 1 — Dark-mode toggle

Clarifying questions:
- Do we already have a theming system, or is color hard-coded everywhere?
- Does "remembered per user" mean a DB setting or just localStorage?

Round 1:
- Sam:    3  — "We already have CSS variables; it's mostly wiring a toggle."
- Riley:  8  — "I don't know how theming works here; sounds like a lot."
- Jordan: 5  — "Depends whether it persists server-side; criteria are fuzzy."

Discussion (high = Riley 8, low = Sam 3):
  Sam shows Riley the existing `--color-*` variables and the settings
  store. Riley didn't know those existed — the unknown that drove the 8
  just evaporated. Jordan gets the PO to confirm localStorage is fine,
  which removes the backend work.

Round 2:
- Sam: 3   Riley: 3   Jordan: 3   →  CONSENSUS: 3
```

## Expected result

- Story 1 should **converge** — the disagreement was *missing knowledge*, which the discussion supplies. Expect it to land around **2–3**.
- Story 2 should converge after clarifying *what "all records" includes* — probably **3–5**.
- Story 3 should **NOT converge** cleanly. "Real-time notifications" with an unspecified mechanism (polling? WebSockets? third-party?) is a spread of **3 to 13+**. The correct outcome is **`?` / send to refinement or write a spike** — recognizing that is the point of the exercise.

## Done when…

- [ ] All three stories have clarifying questions, two rounds of three votes with rationale, and an outcome.
- [ ] At least one story **converges** after discussion and you can name the knowledge that closed the gap.
- [ ] At least one story **does not converge**, and you correctly route it to refinement/spike instead of forcing a number.
- [ ] You never averaged divergent votes into a decimal (e.g., you did not write "6.5").
- [ ] Nowhere did you convert a vote into hours.

## Stretch

- Add a fourth voice, **"Dana (optimist)"**, who always votes one card low. What does an over-optimistic teammate do to consensus, and how would a good Scrum Master handle it?
- Re-run Story 3 *after* writing a one-line spike ("timebox 1 day: pick a notification mechanism"). Re-estimate assuming the spike chose short-polling. Does it converge now?

## Submission

Commit `solution.md` to your portfolio under `c32-week-04/exercise-02/`.
