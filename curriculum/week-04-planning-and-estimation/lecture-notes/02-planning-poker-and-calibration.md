# Lecture 2 — Planning poker, reference stories, and calibrating a scale

> **Duration:** ~2 hours. **Outcome:** You can run a planning-poker round from deal to consensus, explain why the *disagreement* is the point, pick between Fibonacci and t-shirt sizes with reasons, and anchor a team's scale to reference stories so a "5" stays a "5."

Lecture 1 sold you on estimating *size* instead of *time*. This lecture is the *how*: the ritual a team uses to agree on those sizes without the loudest or most senior voice deciding everything, and the calibration work that keeps the numbers meaningful over months.

## 1. Why we need a ritual at all

If you just go around the table asking each person for a number, two things go wrong immediately:

- **Anchoring.** The first number spoken becomes a gravity well. Say "8" out loud and everyone's estimate drifts toward 8, whether or not 8 is right.
- **Authority bias.** When the tech lead says "that's a 3," the junior who thinks it's a 13 stays quiet. The 13 was the *valuable* signal — it means they see risk the lead doesn't — and it just got silenced.

Planning poker exists to defeat both. It is a **simultaneous-reveal** estimation game, popularized by Mike Cohn / Mountain Goat Software and derived from Wideband Delphi. The mechanic is simple; the psychology is the whole point.

## 2. The scale: numbers with growing gaps

You estimate on a fixed set of allowed values. The two dominant choices:

### 2.1 The Fibonacci-ish sequence

The most common deck: **1, 2, 3, 5, 8, 13, 20, 40, 100** (plus `?` and `∞`/coffee cards). It's *based on* Fibonacci (1, 2, 3, 5, 8, 13…) with round numbers after 13.

Why growing gaps? Because **precision should fall as size rises.** You can genuinely tell a 1 from a 2. You cannot tell a 21 from a 22 — the uncertainty at that size swamps the difference. Forcing estimators to jump 13 → 20 → 40 stops them pretending to a precision that doesn't exist. There is no "6" card, so a story that feels "between 5 and 8" forces a real conversation instead of a lazy split.

### 2.2 T-shirt sizes

**XS, S, M, L, XL** (sometimes XXL). No arithmetic, lower stakes, faster. Great for:

- Brand-new teams still allergic to numbers.
- Coarse, early sizing of an epic or a roadmap before anything is refined.
- Stakeholder-facing conversations where "L" is less inflammatory than "13."

The cost: you can't sum t-shirts for velocity. Teams often map them to points later (S=2, M=3, L=5, XL=8) to regain the arithmetic.

| Scale | Best for | Trade-off |
|-------|----------|-----------|
| Fibonacci (1,2,3,5,8,13,20…) | Sprint-level story estimation | Numbers invite an hours mindset if you're not careful |
| T-shirt (XS–XL) | Epics, roadmaps, brand-new teams | Can't sum for velocity without a mapping |
| Powers of 2 (1,2,4,8,16) | Teams who like clean doubling | Bigger jumps early can feel coarse |

### 2.3 Special cards

- **`?` (question mark):** "I don't understand this story enough to size it." A completely valid vote — it means the story isn't *ready* and needs refinement, not a number.
- **`∞` / coffee cup:** "This is too big to estimate — it's an epic, split it," or "I need a break." Also a real signal.

Anything sized **20 or above should almost always be split**, not estimated. A 40-point story is a confession that you don't understand it yet.

## 3. Reference stories: the anchor that makes points mean something

A number scale is worthless without a **shared sense of what the numbers mean**. That shared sense comes from **reference stories** (also called baseline or anchor stories): a small handful of *already-completed, well-understood* stories that the team agrees represent specific sizes.

> A reference story is a physical ruler for abstract points. "This is our 3. This is our 8. Estimate everything by holding it up against these."

A good starter set:

| Reference | Example | Why it anchors well |
|-----------|---------|---------------------|
| The **2** | "Add a validated email field to a form" | Small, familiar, done many times — low ambiguity |
| The **5** | "Add a paginated list view for an existing model" | Medium, touches UI + data, a bit of thinking |
| The **13** | "Integrate a third-party payment provider (sandbox)" | Big, real unknowns, external dependency |

Rules for choosing them:

1. Use **finished** work the team actually did, so everyone remembers the real cost.
2. Pick references at **different sizes** (a small, a medium, a large) — one anchor isn't enough.
3. **Don't anchor on your biggest story.** Anchor low-to-mid; big stories are the ones you're least sure about.
4. **Re-baseline** when references get stale (Section 6).

## 4. The planning-poker procedure, step by step

Here's a full round for one story. In a real team it's 6–10 people; you'll simulate it solo in Exercise 2.

```
1. The Product Owner reads the story and its acceptance criteria aloud.
2. The Developers ask clarifying questions. The PO answers.
   (No numbers yet. This is the most valuable part.)
3. Everyone privately picks a card from the scale.
4. On a count of three, everyone reveals SIMULTANEOUSLY.
5. If everyone agrees → record the number, next story.
6. If estimates diverge → the HIGHEST and LOWEST voters each explain
   their reasoning. (Not to defend — to share what they see.)
7. Re-vote. Usually the spread collapses as knowledge is shared.
8. Repeat 6–7 until consensus (or "good enough" — see below).
```

The output you care about is **not just the number.** It's everything that surfaced in steps 6–7: the hidden dependency the low voter didn't know about, the "oh, we already have a helper for that" the high voter didn't know about. Planning poker is a **knowledge-sharing engine** disguised as an estimation game.

```mermaid
sequenceDiagram
  participant PO as Product Owner
  participant Dev as Developers
  PO->>Dev: Read the story and acceptance criteria
  Dev->>PO: Ask clarifying questions
  Dev->>Dev: Privately pick a card
  Dev->>Dev: Reveal simultaneously
  alt Everyone agrees
    Dev->>PO: Record the number, next story
  else Estimates diverge
    Dev->>Dev: Highest and lowest voters explain reasoning
    Dev->>Dev: Re-vote
  end
```
*One round of planning poker, from reading the story to a recorded estimate.*

### 4.1 Reaching consensus without forever

You do not need unanimity. Practical stopping rules:

- After 2–3 rounds the spread usually narrows to two adjacent cards (say 5 vs 8). **Take the higher** if risk is the disagreement, or let the two voters agree — either is fine. Don't average to "6.5"; that's false precision and it's not even on the scale.
- If it's still wildly split after three rounds (2 vs 13), the story is **not well understood**. Stop estimating. Send it back to refinement or write a **spike** (a timeboxed investigation) to buy the knowledge.
- **Timebox** the whole session. Refinement/estimation should be a small slice of the Sprint (the Scrum Guide suggests no more than ~10% of the Developers' capacity), not an all-day ordeal.

## 5. Anti-patterns to name and avoid

| Anti-pattern | Why it's bad | Fix |
|--------------|--------------|-----|
| Speaking a number before the reveal | Anchors everyone | Enforce simultaneous reveal (apps/cards) |
| Averaging divergent votes to a decimal | Hides the disagreement you needed to hear | Discuss and re-vote instead |
| Manager/lead estimating *for* the team | Estimates belong to the people doing the work | Only Developers vote |
| Converting points to hours mid-session | Reimports every hour-based failure mode | Ban the word "hours" in the room |
| Sizing acceptance-criteria-less stories | You're guessing, not estimating | Refine first; vote `?` until it's ready |
| Comparing your velocity to another team's | Points aren't cross-team comparable | Never do it; it's the cardinal sin |
| Estimating to "commit" to a hard date | Turns a forecast into a promise | Keep forecast and commitment separate (Lecture 3) |

## 6. Calibration and drift: keeping a 5 a 5

Over months, a team's sense of scale **drifts**. People get faster, the codebase changes, "hard" things become routine. Left alone, point inflation (or deflation) creeps in and velocity numbers stop meaning anything. Two habits keep the scale honest:

1. **Keep visible reference stories.** Pin your 2 / 5 / 13 anchors somewhere the team sees them every planning session. Estimate against the ruler, not against memory.
2. **Re-baseline deliberately, occasionally.** Every quarter or so, pull a few recently-finished stories and ask "knowing what we know now, what were these *really*?" If today's 5 looks like last quarter's 8, acknowledge the drift openly rather than pretending the numbers are comparable. Re-baselining resets the anchors; it does **not** mean retroactively re-pointing old work.

A quick calibration check you can run any time: grab three finished stories, size them blind, and compare to what they were originally pointed. Big systematic gaps mean it's time to re-baseline.

## 7. Tools (all free)

You don't need anything paid. Options, cheapest first:

- **Physical index cards** or literally holding up fingers on "three." Zero cost, works in person.
- **Free web planning-poker apps** (e.g., `planningpokeronline.com`, `scrumpoker-online.org`) for remote teams — simultaneous reveal built in.
- **A shared spreadsheet** with a hidden column, revealed on a count. Clunky but free.
- **GitHub Projects number field:** once the team agrees, record the point value in a custom `Points` number field on the story's card. That's where velocity math (Lecture 3) will read from.

```text
GitHub Projects → your board → ⚙ Settings → + New field
  Name: Points   Type: Number
Then per card: set Points = 5 (the agreed estimate)
```

## 8. Check yourself

- What two psychological problems does simultaneous reveal solve? Name them.
- Why does the scale grow (1,2,3,5,8,13…) instead of being linear (1,2,3,4,5…)?
- A story gets votes of 2 and 13. What do you do — and what do you *not* do?
- What is a reference story, and why should you anchor on a small/medium one rather than your biggest?
- Your team's velocity has been climbing for three months with no new people. Give two innocent explanations and say how re-baselining addresses one.
- When is a `?` card the correct vote?

Answer all six and you're ready for Lecture 3, where points turn into forecasts.

## Further reading

- **Mountain Goat Software — "Planning Poker" (Mike Cohn):** <https://www.mountaingoatsoftware.com/agile/planning-poker>
- **Atlassian Agile Coach — "Story points and estimation":** <https://www.atlassian.com/agile/project-management/estimation>
- **Scrum Guide 2020 — Product Backlog refinement:** <https://scrumguides.org/scrum-guide.html>
