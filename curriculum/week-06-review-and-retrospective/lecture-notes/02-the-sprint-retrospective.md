# Lecture 2 — The Sprint Retrospective: psychological safety and formats

> **Duration:** ~1.5 hours. **Outcome:** You can facilitate a retrospective that people actually want to attend, run at least four named formats (Start/Stop/Continue, Mad-Sad-Glad, 4Ls, Sailboat) and pick the right one for the situation, and you understand *why* psychological safety is the whole ballgame.

## 1. Review inspects the product; retro inspects the team

The Sprint Review (Lecture 1) asked *"is the product any good?"*. The Sprint **Retrospective** asks a different question: *"is the way we work any good, and how do we improve it?"*

The Scrum Guide frames it precisely: the retrospective exists to **plan ways to increase quality and effectiveness**. The team inspects how the last sprint went with regard to individuals, interactions, processes, tools, and its Definition of Done — then identifies the most helpful changes and picks a few to try next sprint.

Two things follow from that definition:

1. The retro is about **process and people**, not features. "The checkout page is slow" is review material. "We keep discovering slowness on the last day because we test late" is retro material.
2. The retro's output is **change** — concrete improvements the team commits to. A retro that produces only feelings is half a retro (Lecture 3 covers the other half).

It is the last event of the sprint, timeboxed to **at most 3 hours for a one-month sprint** — usually **45–75 minutes** for a two-week sprint.

## 2. Psychological safety is the precondition, not a nice-to-have

Here is the uncomfortable truth: **a retrospective is only as good as the honesty in the room, and honesty is only as available as people feel safe.**

Amy Edmondson's research at Harvard defined **psychological safety** as a shared belief that the team is safe for interpersonal risk-taking — that you can admit a mistake, ask a "dumb" question, or disagree with the senior person without being punished or humiliated. Google's *Project Aristotle*, which studied what made teams effective, found psychological safety was the single biggest differentiator — above talent, above seniority.

Without it, retros predictably fail in one of two ways:

- **Silence.** Everyone says "went fine, no blockers", nothing improves, the meeting is a ritual.
- **Blame.** Problems get pinned on people ("QA dropped the ball") instead of the system that let the problem happen. People get defensive; next time they'll say even less.

Facilitator moves that *build* safety:

| Move | Why it works |
|------|--------------|
| Open with the **Prime Directive** (below) | Sets the norm out loud before anyone speaks. |
| Attack the **system**, not people | "What let this bug reach prod?" not "Who wrote this bug?" |
| Facilitator (Scrum Master) has **no stake in the outcome** | People won't be candid if their manager is scoring them. |
| Managers who *are* present go **last and speak least** | Power silences. If the boss speaks first, that's the "right" answer now. |
| Use **anonymous input** when trust is low | Sticky notes / a shared board collected before discussion. |
| **Timebox** and **rotate** who facilitates | Predictability is safe; variety keeps it from going stale. |

Norm Kerth's **Prime Directive**, read at the top of many retros:

> "Regardless of what we discover, we understand and truly believe that everyone did the best job they could, given what they knew at the time, their skills and abilities, the resources available, and the situation at hand."

It sounds soft. It is load-bearing. It gives everyone permission to surface a problem without it being read as an accusation.

## 3. The five-phase structure (Derby & Larsen)

Almost every good retro, whatever the format, follows the five phases from *Agile Retrospectives* (Esther Derby & Diana Larsen):

| Phase | Purpose | Time (60-min retro) |
|-------|---------|--------------------:|
| 1. **Set the stage** | Get everyone present and talking; read the Prime Directive. | 5 min |
| 2. **Gather data** | Surface what actually happened — facts *and* feelings. | 15 min |
| 3. **Generate insight** | Ask *why*; find root causes and patterns. | 15 min |
| 4. **Decide what to do** | Pick a *small* number of improvements. Assign owners. | 15 min |
| 5. **Close** | Summarize commitments; a quick check on the retro itself. | 5 min |

```mermaid
flowchart LR
  A["Set the stage"] --> B["Gather data"]
  B --> C["Generate insight"]
  C --> D["Decide what to do"]
  D --> E["Close"]
```
*The five phases every retro format fits inside.*

The **format** you choose (next section) is mostly a way to structure phases 2–3 — how you gather data and generate insight. Phase 4 (decide) is where retros live or die, and it's the whole subject of Lecture 3.

## 4. Four formats worth knowing cold

You don't need fifty formats. You need a few you can run in your sleep, and the judgment to match one to the moment.

### 4.1 Start / Stop / Continue

The workhorse. Three columns.

| Column | Prompt |
|--------|--------|
| **Start** | What should we *begin* doing? |
| **Stop** | What should we *quit* doing? |
| **Continue** | What's working that we should keep? |

- **Best for:** almost any team, especially new ones. Fast, unambiguous, action-oriented — items are nearly action items already.
- **Watch out:** can feel mechanical if overused every single sprint.

### 4.2 Mad / Sad / Glad

Emotion-first. Three columns keyed to feeling.

| Column | Prompt |
|--------|--------|
| **Mad** | What frustrated or angered you? |
| **Sad** | What disappointed you? |
| **Glad** | What made you happy or proud? |

- **Best for:** surfacing morale, tension, and burnout that a purely logical format hides. Good after a rough sprint.
- **Watch out:** needs decent safety already, or people won't name real feelings. Facilitator must steer feelings toward *causes*, not let it become a venting session.

### 4.3 The 4Ls — Liked / Learned / Lacked / Longed for

More reflective; good for depth.

| L | Prompt |
|---|--------|
| **Liked** | What did you enjoy or appreciate? |
| **Learned** | What new thing did you figure out? |
| **Lacked** | What was missing that you needed? |
| **Longed for** | What did you wish you'd had? |

- **Best for:** after a milestone, a release, or onboarding a new person — moments with a lot to reflect on. "Lacked" and "Longed for" tend to expose systemic gaps (tooling, docs, staffing).
- **Watch out:** more open-ended; can sprawl without firm timeboxing.

### 4.4 The Sailboat (a.k.a. Speedboat)

A visual metaphor. Draw a boat on the sea.

| Element | Represents |
|---------|-----------|
| **Wind** (sails) | What's pushing us forward — helps and momentum. |
| **Anchors** | What's slowing us down — drag and impediments. |
| **Rocks** | Risks ahead that could sink us. |
| **Island / sun** | The goal — where we're trying to get. |

- **Best for:** connecting daily friction to a bigger goal; teams that respond to visuals; forward-looking risk-spotting (the rocks).
- **Watch out:** the metaphor can eat time; keep the drawing crude.

### Choosing a format

| Situation | Reach for |
|-----------|-----------|
| Default / new team | Start / Stop / Continue |
| Morale seems low; tension in the air | Mad / Sad / Glad |
| Post-milestone reflection | 4Ls |
| Need to link friction to the goal / spot risks | Sailboat |
| Retros feel stale | Rotate to any you haven't used lately |

The meta-rule: **vary the format**, but never let novelty become the point. A boring format that yields two real improvements beats a delightful one that yields none.

## 5. Remote and async retros

Distributed teams retro constantly; the mechanics differ:

- **Shared board** — a collaborative whiteboard, a shared doc, or even a GitHub Discussion / issue with reaction voting. Everyone adds notes simultaneously (parallel input beats round-robin — it's faster and quieter voices aren't drowned out).
- **Silent writing first, then discuss.** 5 minutes of everyone typing notes *before* anyone talks. This alone fixes the "loudest person sets the agenda" problem.
- **Dot voting** to prioritize — each person gets 3 votes to spend on the notes that matter most. Focuses phase 4 on what the team actually cares about.
- **Async option** when timezones don't overlap: collect input over 24 hours, then a short live call only to decide actions.

## 6. Facilitation anti-patterns

| Anti-pattern | Smell | Fix |
|--------------|-------|-----|
| **The blame game** | Problems attributed to named people | Prime Directive; reframe to "what in the system allowed this?" (Challenge 1) |
| **Groundhog Day** | Same complaints every sprint, never fixed | The problem isn't the retro — it's the *follow-through* (Lecture 3) |
| **Manager monologue** | Senior person talks first and most | They go last, speak least, or step out |
| **Feelings dump** | Lots of venting, zero decisions | Timebox gather-data; force phase 4 to happen |
| **The 20-action-item retro** | Everything is a priority | Pick 1–3. More than that and none get done |
| **Skipping it** | "We're too busy to retro" | The busiest teams need it most; shorten, don't skip |

## 7. Check yourself

- What question does the retro answer that the review does not?
- Define psychological safety in one sentence. Why is it the precondition for a useful retro?
- Recite the gist of the Prime Directive and say what it's *for*.
- Name the five phases of a retro in order.
- Match each format to a situation: low morale / brand-new team / post-milestone / need to spot risks.
- Why should a manager in the room speak last and least?

If you can do all six, go to Lecture 3 — turning all this talk into change that sticks.
