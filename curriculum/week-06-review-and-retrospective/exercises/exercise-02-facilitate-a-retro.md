# Exercise 2 — Facilitate a retro with one named format

**Goal:** Facilitate a Sprint Retrospective end to end, using one named format, running all five phases, and finishing with a shortlist of 1–3 improvements the team wants to make. This exercise produces the raw material that Exercise 3 turns into tracked action items.

**Estimated time:** ~1 hour (10 min prep, 45 min run, 5 min close-out notes).

## Setup

- A **team** — even two other people. If you truly can't assemble one, run it solo reflecting on your own last sprint, but you'll miss the facilitation reps, so borrow people if you possibly can.
- A **board** — a physical wall with sticky notes, or a shared online whiteboard / doc / GitHub Discussion. Anything everyone can write on at once.
- **Pick one format** before you start. Match it to your team's situation (see Lecture 2 §4.4):

| If… | Use |
|-----|-----|
| New team / default | Start / Stop / Continue |
| Morale seems low, tension present | Mad / Sad / Glad |
| Just hit a milestone | 4Ls (Liked / Learned / Lacked / Longed for) |
| Want to link friction to the goal + spot risks | Sailboat |

Write down *why* you chose the format — you'll justify it in the submission.

## Steps — run the five phases

### Phase 1 — Set the stage (5 min)

- Welcome everyone; state the timebox.
- **Read the Prime Directive out loud.** Do not skip this, even if it feels awkward — it sets the safety norm before anyone speaks.
- Quick check-in: one word each on how the sprint felt. Gets every voice into the room early.

### Phase 2 — Gather data (15 min)

- Introduce your format's columns/prompts.
- **Silent writing first:** everyone writes notes on their own for 5 minutes *before* anyone talks. This stops the loudest person from setting the agenda.
- Then everyone posts their notes to the board (or reads them out). No debate yet — just get it all up.

### Phase 3 — Generate insight (15 min)

- **Cluster** related notes into themes.
- For the biggest clusters, ask **"why?"** — push past symptoms toward root causes. ("We tested late" → why? → "we merge late" → why?)
- Keep it about the **system**, not people. If blame creeps in, reframe: "what let this happen?"

### Phase 4 — Decide what to do (7 min)

- **Dot-vote:** each person gets 3 dots, spends them on the problems most worth solving.
- Take the **top 1–3** only. Resist the urge to fix everything.
- For each, draft a rough action (Exercise 3 makes them SMART): *what change, who might own it.*

### Phase 5 — Close (3 min)

- Read back the 1–3 chosen improvements so everyone leaves aligned.
- Quick **retro-on-the-retro:** thumbs up/middle/down on how useful this session was. Note it.

## Capture

Record the whole thing in `retro-notes.md`:

```markdown
# Retro — <date>  ·  Format: <chosen> (why: <reason>)

## Gathered data
- <notes by column/theme>

## Insights / root causes
- <theme> → root cause: <...>

## Chosen improvements (top 1–3 by vote)
1. <problem> — draft action: <what> — possible owner: <who>
2. ...

## Retro health check: <up / middle / down>, note: <...>
```

## Expected result

A facilitated retro that ran all five phases and ended with a **short, voted** list of improvements — not a wall of un-prioritized complaints.

## Done when…

- [ ] You picked a named format and can justify the choice.
- [ ] You read the Prime Directive at the start.
- [ ] All five phases happened, timeboxed.
- [ ] Silent-writing-first was used in Gather Data.
- [ ] The team dot-voted and you left with **1–3** improvements (not 10).
- [ ] `retro-notes.md` captures data, insights, and the chosen improvements.

## Stretch

- Run it **remote/async**: collect notes over 24h in a shared doc, then a 15-min live call only to vote and decide.
- Run the *same* team next sprint with a *different* format and note which surfaced more.

## Submission

Commit `retro-notes.md` to your portfolio under `c32-week-06/exercise-02/`. You'll use its chosen-improvements list directly in Exercise 3.
