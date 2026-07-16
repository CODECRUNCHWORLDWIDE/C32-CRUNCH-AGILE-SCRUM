# Exercise 2 — Facilitate a Daily Scrum

**Goal:** Run a 15-minute Daily Scrum from a script, catch the anti-patterns as they happen, and practise re-planning the day around the Sprint Goal instead of collecting status reports.

**Estimated time:** ~60 minutes. **You need:** this script and a timer. Do it with three friends if you can; otherwise role-play all four seats yourself, out loud.

## The setup

**Sprint Goal:** *So that a returning shopper can check out with a saved card, this sprint we deliver saved-card purchase end to end.*

**Day:** 6 of a 10-day sprint. It's the halfway-plus point — the day the standup earns its keep.

**Board, right to left:**

| Done | In Review | In Progress | Sprint Backlog |
|------|-----------|-------------|----------------|
| Saved-card UI | Charge a saved card | Handle failed charge (Ana, since day 4) | Confirmation email |
| | | Refactor cart module (Ben) | Analytics event |

**The team:** Ana, Ben, Chandra (Developers). You are the **Scrum Master / facilitator.**

## The script (read each line, then decide your move)

Run the standup by **walking the board right-to-left**. As each line comes up, note in `standup-notes.md`: *which anti-pattern, if any, is showing*, and *what you (the facilitator) do about it.*

1. **You:** "Let's walk the board. 'Charge a saved card' is in review — what does it need to reach Done?"
2. **Chandra:** "I opened the PR yesterday, nobody's reviewed it. I'll just wait."
3. **Ben:** "I spent yesterday on the cart refactor. Today I'll keep going on it. No blockers." *(He looks only at you while saying this.)*
4. **Ana:** "Still on the failed-charge handling, same as the last two days. It's fiddly. I think the retry logic has an edge case with expired cards — actually, let me explain, so if the token is stale then the SDK returns a 402 but only sometimes, and…"
5. **Ben** *(interrupting)*: "Oh, that's because you need to refresh the token first, let me pull up the code—"
6. **Chandra:** "Wait, is the confirmation email even started? It's still in Sprint Backlog and nobody's on it. That's part of the goal, right?"
7. **You:** *(the meeting is at 11 minutes; two items untouched, one rabbit-hole open, one PR rotting, one person stuck two days)*

## Your task

For each numbered line, write in `standup-notes.md`:

- **Signal / anti-pattern** (from Lecture 2): status theatre? manager stand-up? rabbit-hole? WIP problem? a stuck item? an unowned goal-critical item?
- **Facilitator move:** the exact sentence you'd say.

Then write a short **"what I'd do next"** paragraph: given it's day 6 and the goal is at risk, how do you re-plan the day in the last few minutes?

## What to listen for (grade yourself against this)

| Line | The thing to catch | A good facilitator move |
|-----:|--------------------|--------------------------|
| 2 | A PR rotting in review = a WIP/flow blocker; "I'll just wait" is passive | "Ben or Ana, can one of you review Chandra's PR right after standup? Let's not let it age." |
| 3 | Reporting *to you* (status theatre); also, is the cart refactor even serving the goal? | "Ben, the refactor isn't part of the goal — could you swarm the failed-charge item or review the PR instead?" |
| 4 | Item stuck 2+ days = probably too big or needs help; also drifting into a rabbit-hole | "Sounds stuck — let's swarm it. Ben, pair with Ana after this. Parking the edge-case detail." |
| 5 | Classic rabbit-hole — two people solving live while others watch | "Parking lot — you two take it right after. Moving on." |
| 6 | A **goal-critical** item (confirmation email) unowned and untouched | "Good catch. Who can own the email today? It's part of the goal." |
| 7 | Timebox nearly blown; re-plan, don't ramble | Close with concrete assignments, not a summary. |

The meta-lesson: you should have re-planned **three items** in this standup (review the PR, swarm the stuck item, assign the email) and parked **one** deep-dive. If your notes only *recorded* what people said, you ran a status meeting.

## Done when…

- [ ] `standup-notes.md` tags each of lines 2–6 with a signal/anti-pattern.
- [ ] For each, you wrote the exact facilitator sentence you'd say.
- [ ] Your "what I'd do next" paragraph re-plans the day around the goal (assignments, swarming, parking lot) — not a recap.
- [ ] You can state why walking the board beats going person-by-person here.

## Stretch

- Rewrite line 3 as the version Ben *should* have given if the team walked the board around *items* instead of *people*.
- Draft the async (written) version of this same standup: what would each person post, and what would you, scanning it, pull people into a call about?

## Submission

Commit `standup-notes.md` to your portfolio under `c32-week-05/exercise-02/`.
