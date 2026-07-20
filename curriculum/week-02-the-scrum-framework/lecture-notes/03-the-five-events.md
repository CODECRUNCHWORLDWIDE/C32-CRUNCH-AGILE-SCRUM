# Lecture 3 — The Five Events and the Feedback Loop

> **Duration:** ~2 hours. **Outcome:** You can name the five Scrum events, say what each inspects and what it adapts, give a realistic time-box for each, and draw how they chain into one continuous feedback loop instead of five isolated meetings.

## 1. Events are not "meetings" — they are inspect-and-adapt points

If you take one idea from this lecture, take this: Scrum's events exist to create **regular, formal opportunities to inspect an artifact and adapt** based on what you find. They replace the chaos of ad-hoc, whenever-someone-feels-like-it meetings with a small, predictable rhythm. Every event has a purpose tied to an artifact from Lecture 2, and every event is **time-boxed** — it has a maximum length so it can't sprawl.

There are five events. The first one is special: it is a *container* the other four live inside.

| Event | It's a... | Inspects | Adapts | Time-box (2-week Sprint) |
|-------|-----------|----------|--------|--------------------------|
| **The Sprint** | Container for everything | — | — | Fixed length, ≤ 1 month |
| **Sprint Planning** | Start of the Sprint | Product Backlog | Sprint Backlog (creates it) | ≤ 4 hours |
| **Daily Scrum** | Daily | Progress to the Sprint Goal | Sprint Backlog (the plan) | 15 min, every day |
| **Sprint Review** | End of the Sprint | The Increment | Product Backlog | ≤ 2 hours |
| **Sprint Retrospective** | After the Review | How the team worked | The team's own process | ≤ 1.5 hours |

Time-boxes scale with Sprint length; the numbers above are the Guide's *maximums* for a two-week Sprint. Shorter is fine and usually better.

## 2. The Sprint — the heartbeat

The **Sprint** is a fixed-length period — **one month or less**, most teams pick **one or two weeks** — during which a usable Increment is created. The moment one Sprint ends, the next begins. There is no gap, no "week off between Sprints."

The Sprint is the container: Sprint Planning, the Daily Scrums, the work itself, the Sprint Review, and the Retrospective all happen *inside* it. Its fixed length is what makes everything else predictable — a steady cadence you can plan a business, a demo schedule, and a life around.

Rules that protect the Sprint:

- **Length is fixed.** You don't extend a Sprint because you're "almost done." If it's not done, it's not done, and it goes back to the backlog.
- **No changes that endanger the Sprint Goal.** The PO doesn't get to swap out the Goal mid-Sprint on a whim.
- **Scope can be clarified and renegotiated** between PO and Developers as they learn — but around a stable Goal.
- **Only the PO can cancel a Sprint**, and only if the Sprint Goal becomes obsolete (e.g., the market shifts, the feature is cancelled). This is rare.

Why a fixed, short length? Because it **caps risk to one Sprint's worth of cost.** If the team is heading the wrong way, you find out in days, not quarters. That is Week 1's "shorten the feedback loop" made mechanical.

## 3. Sprint Planning — "what and how?"

**When:** the first thing in the Sprint. **Time-box:** up to 4 hours for a two-week Sprint (proportionally longer for a month, shorter for a week). **Who:** the whole Scrum Team; the PO may invite others for advice.

Planning answers three questions, in order:

1. **Why is this Sprint valuable?** The PO proposes how the product could increase in value; the team collaborates to define a **Sprint Goal**. *This must be finalized before Planning ends.*
2. **What can be Done this Sprint?** The Developers, in conversation with the PO, select Product Backlog items for the Sprint. They judge how much they can take on — using past **velocity** (Week 4), their **capacity** for this Sprint, and their Definition of Done. *The Developers decide how much to pull in; nobody pushes work onto them.*
3. **How will the work get done?** For at least the first items, the Developers decompose them into a plan of tasks — enough that they can inspect progress daily.

The output of Planning is the **Sprint Backlog**: the Sprint Goal (why), the selected items (what), and the plan (how).

```text
INPUT   Product Backlog (ordered, top refined) + velocity + capacity + DoD
                       │  Sprint Planning (≤4h)
                       ▼
OUTPUT  Sprint Backlog = Sprint Goal  +  selected items  +  plan
```

## 4. The Daily Scrum — the 15-minute re-plan

**When:** the same time and place every working day. **Time-box:** **15 minutes**, hard. **Who:** the **Developers**. The PO and SM participate only if they're actively working on Sprint Backlog items; otherwise they're welcome but not required.

The purpose is narrow and often misremembered: the Daily Scrum is for the **Developers to inspect progress toward the Sprint Goal and adapt the Sprint Backlog** — to produce an actionable plan for the next day of work. That's it. It is a **planning** event, not a status report to a manager.

The old "three questions" (what did I do, what will I do, what's blocking me) are *one optional format*, not a rule. What matters is that the Developers leave with a shared, updated plan and a list of what's in the way. Many teams simply walk the board right-to-left, focusing on what's blocked or close to done.

Common Daily Scrum failures:

| Failure | Fix |
|---------|-----|
| Reporting status to the SM/manager, one by one | Face the *board* and the *Goal*, not a person; it's the team's plan, not a check-in. |
| Solving problems in the 15 minutes | Note the problem; take the deep-dive discussion offline with just the people involved. |
| Runs 40 minutes | It's time-boxed at 15. Park detail; end on time. |
| Cancelled "because we talk all day anyway" | The point isn't talking — it's a daily *re-plan* against the Goal. Keep it. |

## 5. Sprint Review — inspect the Increment with the world

**When:** near the end of the Sprint. **Time-box:** up to 2 hours for a two-week Sprint. **Who:** the Scrum Team **and stakeholders** — the one event that formally invites the outside in.

The team and stakeholders inspect the **Increment** — what was actually built, working — and discuss what changed in the environment: new market info, competitor moves, budget shifts, user feedback. Together they figure out what to do next. The Review's outcome is an **adapted Product Backlog**: reordered, added to, trimmed, based on real reactions to real working software.

Two anti-patterns to avoid:

- **It is not a one-way "demo theater."** A Review where the team presents and stakeholders clap is a waste. The value is the *conversation* — stakeholders reacting, priorities shifting, the backlog changing as a result.
- **It is not an acceptance gate.** "Done" was already settled by the Definition of Done during the Sprint. The Review is about *what next*, not *is this finished*.

```text
INPUT   The Increment (done) + stakeholders + market/context changes
                       │  Sprint Review (≤2h) — a working session
                       ▼
OUTPUT  Adapted Product Backlog  →  feeds the NEXT Sprint Planning
```

That arrow — Review output feeding the next Planning — is the biggest loop in Scrum. It's how the product steers.

## 6. Sprint Retrospective — the team inspects itself

**When:** after the Review, closing the Sprint. **Time-box:** up to 1.5 hours for a two-week Sprint. **Who:** the Scrum Team, privately (no stakeholders — psychological safety matters here).

Everything before this inspects the *product*. The Retrospective inspects the *process*: how did we work together — our interactions, tools, Definition of Done, what helped, what got in the way? The team identifies the most impactful improvements and picks concrete ones to try next Sprint. The best teams add one or two of those improvement actions straight into the *next* Sprint Backlog so they actually happen instead of evaporating.

A retro that produces no action item was a therapy session, not a Retrospective. You'll go deep on running these in Week 6; for now, know its place in the loop: it's where the *team itself* gets better, Sprint over Sprint.

## 7. The whole loop

Now assemble it. Read this as one continuous cycle, not five separate meetings:

```text
        ┌──────────────────── THE SPRINT (fixed length, e.g. 2 weeks) ────────────────────┐
        │                                                                                  │
  Product Backlog ─► SPRINT PLANNING ─► Sprint Backlog ─► [ work + DAILY SCRUM × N ] ─► Increment
        ▲                (what/how)         (the plan)         (inspect & re-plan daily)     │
        │                                                                                    │
        │                                                                          SPRINT REVIEW
        │                                                                       (inspect Increment
        │  adapted backlog ◄──────────────────────────────────────────────────  with stakeholders)
        │                                                                                    │
        │                                                                       SPRINT RETROSPECTIVE
        └──────────── better process feeds the next Sprint ◄──────────────────  (inspect the team)
                                        │
                                        ▼
                                 next Sprint begins immediately
```

```mermaid
flowchart LR
  PB["Product Backlog"] --> SP["Sprint Planning"]
  SP --> SB["Sprint Backlog"]
  SB --> DS["Daily Scrum - repeats each day"]
  DS --> SB
  SB --> INC["Increment"]
  INC --> SR["Sprint Review"]
  SR --> AB["Adapted Product Backlog"]
  AB --> RETRO["Sprint Retrospective"]
  RETRO --> PB
```
*The Sprint loop - Planning builds the plan, the Daily Scrum re-plans it, Review and Retrospective feed the next Sprint.*

Each event closes a feedback loop at a different tempo:

| Loop | Tempo | Inspect | Adapt |
|------|-------|---------|-------|
| Daily Scrum | Every day | Progress to Sprint Goal | The day's plan (Sprint Backlog) |
| Sprint Review | Every Sprint | The Increment | The Product Backlog / direction |
| Sprint Retrospective | Every Sprint | How the team worked | The team's process |

Nested loops — a fast daily one inside a slower per-Sprint pair — are exactly the "tighten the feedback loop" idea from Week 1, made into a schedule. The three empirical pillars underneath all of it are **transparency** (artifacts are visible), **inspection** (the events look at them), and **adaptation** (the events change what happens next).

## 8. Why skipping an event breaks the loop

Because each event feeds the next, dropping one snaps a link:

- Skip **Planning** → no Sprint Goal, no shared plan → the Sprint is a random-ticket grab-bag.
- Skip the **Daily Scrum** → no daily re-plan → problems fester unseen until the Sprint ends.
- Skip the **Review** → no stakeholder inspection → the backlog stops steering; you build the wrong thing longer.
- Skip the **Retrospective** → no process inspection → the team makes the same mistakes forever.
- Break **the Sprint** (variable length, mid-Sprint Goal swaps) → the whole cadence loses its predictability and risk cap.

Scrum is a system, not a menu. You can tune the *how* of each event, but removing one removes a feedback loop the others rely on.

## 9. Check yourself

- Name the five events and give the time-box for each in a two-week Sprint.
- Which event is a *container* for the others?
- The Daily Scrum is *for* whom, and is it a status report? Explain.
- What does the Sprint Review produce as output, and where does that output go next?
- What's the difference in what the Review inspects vs. what the Retrospective inspects?
- Who can cancel a Sprint, and under what condition?
- A team drops the Retrospective "to save time." Which feedback loop just broke, and what's the long-term cost?

If you can answer all seven, you've got the full Scrum framework — accountabilities, artifacts, events — and how they interlock. Take it to the exercises.

## Further reading

- **The 2020 Scrum Guide — "Scrum Events":** <https://scrumguides.org/scrum-guide.html#scrum-events>
- **Scrum.org — "What is a Sprint?":** <https://www.scrum.org/resources/what-is-a-sprint>
- **Scrum.org — "What is a Daily Scrum?":** <https://www.scrum.org/resources/what-is-a-daily-scrum>
