# Lecture 3 — Turning retros into change: action items that stick

> **Duration:** ~1.5 hours. **Outcome:** You can turn a wall of retro sticky notes into a *small* set of well-written, owned, tracked action items — and you know how to make sure they actually happen next sprint instead of dying in a doc.

## 1. The retro's dirty secret

Most teams are fine at the *talking* part of a retrospective. They gather data, they generate insight, everyone nods. Then the sprint ends, the notes get pasted into a doc, and nothing changes. Next retro, the same complaints resurface. This is the single most common reason teams conclude "retros are a waste of time."

They're not wrong that *their* retros are a waste of time. The problem is that a retro's value is realized entirely in **phase 4 — decide what to do** — and everything after it. Discussion is the setup; **change is the payoff.** A retro that ends with a warm feeling and no committed change is a support group, not an improvement engine.

This lecture is about the last two phases and the sprint that follows: writing good action items, giving them owners, tracking them like real work, and checking whether they landed.

## 2. Narrow before you write

A retro often surfaces 15–30 observations. You cannot fix 20 things next sprint. Trying to is how you fix zero.

**Pick 1–3 improvements.** That's it. Fewer, done, beats many, forgotten. The discipline of choosing is itself valuable — it forces the team to name what matters most.

How to narrow:

- **Dot voting.** Each person gets 3 dots; spend them on the notes that matter most. The top 1–3 win. Fast, democratic, visible.
- **Impact vs. effort.** Plot candidate improvements on a 2×2. Prefer high-impact / low-effort ("quick wins") to start; they build the habit of things-actually-changing.
- **Theme clustering.** Group related notes; often five complaints share one root cause, and fixing the root fixes all five.

The goal of narrowing is a shortlist of **problems worth solving**, phrased as problems — not yet solutions. "We keep finding integration bugs on the last day" is a problem worth solving.

## 3. What makes an action item *good*

A vague action item is a wish. Compare:

```text
Bad:   "Improve testing."
Bad:   "Communicate better."
Bad:   "Everyone should write more tests."
Good:  "Add a CI check that fails the PR if coverage on changed files
        drops below 70% — Priya sets it up by Wed, we trial it this sprint."
```

The bad ones share three flaws: no owner, no definition of done, and nobody could tell next sprint whether they happened. The good one is **specific, owned, time-bound, and verifiable.**

Borrow **SMART** for action items:

| Letter | Question | Bad → Good |
|--------|----------|-----------|
| **S**pecific | What exactly changes? | "Better docs" → "Write a README section on local DB setup" |
| **M**easurable | How do we know it's done? | "Fewer bugs" → "Zero P1 bugs found after code-freeze" |
| **A**chievable | Can we do it in one sprint? | "Rewrite the test suite" → "Add tests for the payment module" |
| **R**elevant | Does it fix a real retro problem? | Tie every action back to an observation |
| **T**ime-bound | By when? | "Eventually" → "By Thursday" |

An action item that can't be made SMART is usually a *symptom*, not an action — dig for the underlying change you can actually make.

### Two kinds of action item

1. **Process change** — a new working agreement that persists ("we open PRs by end of day 3", "no meetings on Wednesday afternoons"). These change the *system*.
2. **One-off task** — a discrete piece of work ("Sam adds the CI coverage gate"). These have a clear done state.

Both are legitimate. Process changes are higher-leverage but harder to verify; one-off tasks are easy to track but only help if they address a root cause. A healthy retro produces some of each.

## 4. Every action item needs an owner

**An action item without a single named owner will not happen.** "The team will do X" means no one does X. This is diffusion of responsibility, and it is the second-biggest killer of retro follow-through after picking too many items.

Rules for owners:

- **One name, not a team.** The owner is accountable for it moving — they don't have to do all the work, but they drive it.
- **The owner opts in.** Assigning someone in absentia (or over their protest) produces a zombie item. Ask "who'll own this?" and let someone claim it.
- **Rotate ownership** over time so improvement work doesn't always fall on the same conscientious person.
- The **Scrum Master owns the *system* of follow-through** — making sure items are tracked and revisited — but not every item itself.

```text
Action:  Add CI coverage gate on changed files (fail < 70%)
Owner:   Priya
Due:     Wed this sprint (trial through sprint end)
Done when: PR template shows the check; team agrees to keep it at next retro
Links:   #412 (the bug that triggered this)
```

## 5. Track action items like real work — because they are

If retro actions live in a separate "retro notes" doc that no one opens until the next retro, they're invisible, and invisible work doesn't get done. Put them **where the team already looks every day: the sprint board.**

On **GitHub Projects** (the course stack), the clean pattern:

- Create a **GitHub Issue** for each action item. Title it as the action; put owner, due, and "done when" in the body.
- Label it `retro-action` (and optionally `process` vs `task`) so you can filter and count them.
- **Assign** the owner on the issue.
- Add it to the **current sprint** on the Projects board — it competes for capacity with feature work, on purpose. Improvement is real work; give it a real slot.
- Link it to the item that caused it (`Closes #...` or a reference), so the trail from problem → change is visible.

```bash
# One action item, straight onto the board, from the terminal:
gh issue create \
  --title "Add CI coverage gate on changed files (fail < 70%)" \
  --body "From retro 2026-07-10. Owner: @priya. Due: Wed. Done when: check appears on PRs and survives to next retro. Root cause of #412." \
  --label "retro-action,process" \
  --assignee priya
```

The bar: **a retro action item should be as trackable as any user story.** Same board, same visibility, same "is it done?" at the daily scrum.

## 6. Follow through: the loop that makes retros credible

Writing the item is the middle of the story. The end is verifying it happened.

The follow-through loop:

1. **Carry it into the sprint.** Action items go on *this* sprint's board, not "someday."
2. **Surface it in the daily scrum.** If a `retro-action` is on the board, it's fair game for "any blockers?" — the Scrum Master keeps it visible.
3. **Review it at the *next* retro, first thing.** Before gathering new data, spend 5 minutes on: *did last sprint's actions happen? did they help?* This single habit is what separates teams that improve from teams that spin.
4. **Close the loop out loud.** "We shipped the coverage gate; integration bugs dropped from 6 to 1." Celebrating a *completed improvement* trains the team that retros are worth the hour.

```mermaid
flowchart TD
  A["Carry into this sprint board"] --> B["Surface at daily scrum"]
  B --> C["Review at next retro first"]
  C --> D["Close the loop out loud"]
  D --> A
```
*The follow-through loop that turns action items into credibility.*

| Retro state | What the team believes |
|-------------|------------------------|
| Actions written, never revisited | "Retros are theater." |
| Actions revisited, some done | "Retros sometimes help." |
| Actions revisited every time, most done, impact named | "Retros are how we get better." |

Getting to that third row is the entire point of this lecture.

## 7. Measuring whether it worked

You can't always measure an improvement, but when you can, do — it turns "I feel like standups are better" into evidence. Lightweight signals:

- **Directly tied metrics** — the coverage-gate action ties to "P1 bugs found after freeze"; track it sprint over sprint.
- **Flow metrics** (previewed here, full treatment in Week 8) — cycle time, throughput, carry-over. If an action was meant to speed delivery, watch these.
- **A retro health check** — a quick 1–5 "how useful was this retro?" at close (phase 5), trended over time.
- **The simplest signal of all:** *did the same complaint come back?* If "we test too late" appears three retros running, your actions aren't working — change the approach, don't re-log the complaint.

Challenge 2 this week is a full exercise in measuring retro impact. For now, internalize: **an improvement you can't detect is indistinguishable from no improvement.**

## 8. Putting it together — a worked example

```text
RETRO OBSERVATION (phase 2):
  "Integration bugs keep surfacing on the last day of the sprint."  (7 dot-votes)

INSIGHT (phase 3):
  Root cause — we merge feature branches late, so integration only happens
  at the end. Not a people problem; a timing problem in our workflow.

DECISION (phase 4) — ONE action item:
  Action:    Merge to the integration branch by end of day 3, behind a flag.
  Type:      Process change (new working agreement).
  Owner:     Marcus (drives it; whole team follows the agreement).
  Tracked:   Issue #418, label retro-action/process, on this sprint's board.
  Done when: By next retro, ≥80% of stories merged by day 3; late-sprint
             integration bugs down from ~6 to ≤2.

FOLLOW-THROUGH:
  - Marcus raises it at daily scrum on day 3 ("who hasn't merged?").
  - Next retro opens by checking #418: 5 of 6 stories merged by day 3;
    late bugs dropped to 1. Kept as a permanent working agreement.
```

That is a retro doing its job: a real problem, a root cause, *one* SMART owned tracked action, and a verified improvement next sprint.

## 9. Check yourself

- Why do most teams' retros fail to produce change — where exactly does the value get lost?
- How many action items should a team commit to per sprint, and why so few?
- Rewrite "improve communication" as a SMART, owned action item.
- What happens to an action item owned by "the team"?
- Where should retro action items live, and why not in a separate notes doc?
- What is the one 5-minute habit that most separates teams that improve from teams that spin?

Answer all six, then start the exercises — you'll plan a review, run a retro, and turn its output into tracked action items.
