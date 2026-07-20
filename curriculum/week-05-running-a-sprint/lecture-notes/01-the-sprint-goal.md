# Lecture 1 — The Sprint Goal and the Commitment It Creates

> **Duration:** ~2 hours. **Outcome:** You can write a Sprint Goal as a single outcome (not a ticket list), explain why the Scrum Guide calls it a *commitment*, and draw the line between legitimate re-planning and scope creep — including who is allowed to move that line.

## 1. Why a sprint needs a goal at all

Here is the failure mode this lecture exists to prevent. A team pulls twelve stories into a sprint because the velocity math said twelve fit. Two weeks later they've finished nine. Nobody can say whether the sprint "succeeded," because there was never anything to succeed *at* — only a list to burn down. Some of the nine were the important ones; some were filler. The team shipped motion, not outcome.

A **Sprint Goal** fixes this by giving the sprint a single reason to exist. The 2020 Scrum Guide names it one of three **commitments**, each attached to an artifact:

| Artifact | Commitment | What it forces |
|----------|-----------|----------------|
| Product Backlog | Product Goal | A longer-term objective the backlog serves |
| **Sprint Backlog** | **Sprint Goal** | **A single objective for this sprint** |
| Increment | Definition of Done | A shared bar for "done" |

Note the word *commitment*, not *description* or *summary*. The Sprint Goal is a promise the Developers make — to themselves and to stakeholders — about the outcome they intend to deliver, even if the exact set of backlog items shifts along the way.

## 2. Goal vs. backlog: outcome, not inventory

The single most common beginner mistake is writing a Sprint Goal that is just the sprint backlog restated. Compare:

| Not a Sprint Goal (inventory) | A Sprint Goal (outcome) |
|-------------------------------|-------------------------|
| "Do CHECKOUT-101, 102, 104, and 110." | "A shopper can complete a purchase with a saved card, end to end." |
| "Finish the login stuff." | "New users can sign up and log in without emailing support." |
| "Various bug fixes and the search spike." | "Search returns correct results in under one second on the top 20 queries." |

The right-hand column has three properties the left-hand column lacks:

1. **It describes a change in the world**, not a change in your issue tracker. A stakeholder can tell whether it happened.
2. **It survives scope negotiation.** If CHECKOUT-104 turns out to be unnecessary, the goal is still intact. If you *drop* CHECKOUT-104, you haven't failed the goal.
3. **It creates focus for trade-offs.** When something new lands mid-sprint, the goal is the yardstick: "does this help us let a shopper complete a purchase with a saved card? No? Then not this sprint."

A useful test: **could you delete one item from the sprint backlog and still meet the goal?** If yes, you have a goal. If deleting any single item breaks the goal, you probably wrote an inventory.

## 3. The anatomy of a strong Sprint Goal

A workable Sprint Goal answers three implicit questions: *for whom*, *what outcome*, and *why now*. You don't need a rigid template, but the following scaffold gets beginners there fast:

```
So that <who> can <do something they couldn't before>,
this sprint we will <deliver this outcome>.
```

Worked example, from a raw backlog:

> **Raw backlog:** payment gateway integration, saved-card UI, card validation, error states, receipt email, analytics event on purchase, refactor the cart module.
>
> **Sprint Goal:** *So that a returning shopper can check out in under a minute, this sprint we will make purchasing with a previously-saved card work end to end — including validation and a confirmation the shopper trusts.*

Notice what happened to "refactor the cart module" and "analytics event on purchase." Neither is required to meet the goal. They may still ride along if there's capacity, but they are now clearly **secondary** — and if the sprint gets tight, they are the first to go without anyone feeling like the sprint failed.

### Qualities of a good goal

| Quality | Why it matters |
|---------|----------------|
| **Singular** | One goal. A sprint with three goals has none — the team can't prioritize between them under pressure. |
| **Outcome-oriented** | Describes value delivered, not tasks performed. |
| **Testable** | You can stand at the review and say yes or no. "Improve checkout" is not testable; "check out with a saved card" is. |
| **Achievable but not trivial** | If it's guaranteed, it's not steering anything. If it's impossible, it demoralizes. |
| **Owned by the Developers** | Crafted collaboratively in Sprint Planning, not handed down. People defend goals they helped write. |

## 4. Where the Sprint Goal comes from: Sprint Planning

The Sprint Goal is produced in **Sprint Planning**, the event that starts every sprint. The Scrum Guide frames planning around three topics:

1. **Why is this sprint valuable?** → the Product Owner proposes how the sprint could advance the Product Goal; the whole team collaborates to craft **one Sprint Goal**.
2. **What can be done this sprint?** → Developers pull backlog items they believe will meet the goal, using velocity and capacity as guides (that's Week 4's material).
3. **How will the chosen work get done?** → Developers decompose enough of the top items into a plan they trust.

```mermaid
flowchart LR
  A["Why is this sprint valuable"] --> B["Craft one Sprint Goal"]
  B --> C["What can be done this sprint"]
  C --> D["Pull items that serve the goal"]
  D --> E["How will the work get done"]
  E --> F["Decompose the top items into a plan"]
```
*The three Sprint Planning topics, in order — the goal disciplines everything after it.*

The Sprint Goal comes out of topic 1 and then *disciplines* topics 2 and 3. Items get pulled **because** they serve the goal — not the goal reverse-engineered from whatever items happened to be at the top of the backlog.

> **Sequencing note:** it is fine, and common, for the goal to be drafted first and refined as the team sees what actually fits. What is *not* fine is finishing planning without a goal because "we'll just do the top of the backlog."

## 5. The commitment, precisely

People hear "commitment" and panic — *does this mean we're on the hook to finish every ticket?* No. Read the distinction carefully, because it's the crux of the whole lecture:

- The team commits to the **Sprint Goal** (the outcome).
- The team **forecasts** the set of backlog items (the inventory).

A forecast is a best-effort prediction, not a blood oath. The Sprint Backlog is explicitly described as **"the Developers' plan"** — a living thing they update throughout the sprint. If, three days in, the team learns that item 7 is unnecessary and item 12 (not originally pulled) is the real path to the goal, **they swap them.** That is not scope creep. That is the plan doing its job.

The commitment lives one level up, at the goal. The forecast can flex underneath it all day long.

```
Sprint Goal   ── commitment (stable) ──────────────────────►  reviewed at Sprint Review
     │
     └── Sprint Backlog ── forecast (flexes daily) ──► the Developers re-plan as they learn
```

## 6. Scope creep vs. legitimate re-planning

This is where careers are made or quietly derailed. Both of the following involve the sprint backlog changing mid-sprint. One is healthy; one erodes the sprint.

| | Legitimate re-planning | Scope creep |
|--|------------------------|-------------|
| **Who initiates** | The Developers, from what they learned | An outside request pushed in mid-sprint |
| **Relationship to goal** | Serves the same Sprint Goal | Often unrelated to the goal, or quietly enlarges it |
| **Effect on the commitment** | Goal unchanged | Goal silently grows or blurs |
| **Example** | Swap a redundant task for a better path to the goal | "While you're in there, also add gift cards" |

The rule the Scrum Guide gives you is quietly powerful: **"No changes are made that would endanger the Sprint Goal."** That single sentence is your shield. It does *not* say "no changes." It says no changes **that endanger the goal.** Re-planning that keeps the goal intact is welcome. Additions that put the goal at risk are refused — or they replace something, or they wait for the next sprint.

### Who gets to move the line?

- **Scope of the goal itself:** only by agreement between the **Product Owner** (who owns *what* is valuable) and the **Developers** (who own *whether* it's feasible). Neither side dictates.
- **Which items serve the goal, and how:** the **Developers**, continuously, without asking permission.
- **Killing the sprint entirely:** only the **Product Owner** can **cancel** a sprint, and only when the Sprint Goal becomes obsolete. This is rare and expensive; don't reach for it.

The Scrum Master's job here is not to say yes or no to scope — it's to make sure the conversation happens at the right level, with the right people, against the goal.

```mermaid
flowchart TD
  A["Mid-sprint change requested"] --> B{"Does it endanger the Sprint Goal"}
  B -- No --> C["Developers replan freely no permission needed"]
  B -- Yes --> D{"What is actually changing"}
  D -- "Which items serve the goal" --> E["Developers decide continuously"]
  D -- "Scope of the goal itself" --> F["Product Owner and Developers agree together"]
  D -- "Goal is now obsolete" --> G["Only the Product Owner can cancel the sprint"]
```
*Who gets to move which line, once a change threatens the Sprint Goal.*

## 7. Protecting the sprint in practice

Theory is easy; the hallway ambush is hard. Concrete moves that keep a sprint intact:

1. **Make the goal visible.** Pin it to the top of the board (Lecture 3 shows you how in GitHub Projects). A goal nobody can see is a goal nobody defends.
2. **Route new requests to the backlog, not the sprint.** "Great idea — I'm adding it to the Product Backlog and the PO will rank it. It's not in *this* sprint." The Product Backlog is the pressure-release valve.
3. **Trade, don't stack.** If a mid-sprint item genuinely can't wait, something of equal size comes *out*. The sprint is a fixed-size box; you don't get to overfill it.
4. **Name the cost out loud.** "Adding this risks the goal we committed to on Monday. Are we, together, changing the goal?" Forcing the trade-off into the open usually ends the ambush.
5. **Escalate to the PO, not around them.** Scope decisions belong with the Product Owner. Developers who quietly absorb every request train stakeholders to bypass the process.

We drill exactly these moves in **Challenge 2** (the mid-sprint scope change) later this week.

## 8. Worked mini-case

Read this and decide, for each event, whether it's legitimate re-planning, scope creep, or a goal change — then check yourself against Section 9.

> **Goal:** *So that a returning shopper can check out with a saved card, this sprint we deliver saved-card purchase end to end.*
>
> - **Tue:** Devs realize the planned custom validation is redundant — the payment SDK validates cards already. They delete the validation task and add a smaller "handle SDK validation errors" task.
> - **Wed:** Sales asks the team to "also support Apple Pay, customers keep asking."
> - **Thu:** The PO and Devs agree the confirmation email is essential to a shopper *trusting* the purchase, and it was under-scoped; they pull in a follow-up task and drop the secondary analytics task to make room.

## 9. Check yourself

- Why does the Scrum Guide call the Sprint Goal a *commitment* while calling the Sprint Backlog a *forecast*?
- Give the one-sentence test that distinguishes a Sprint Goal from a sprint backlog.
- Rewrite this into a real goal: "Do TICKET-12, TICKET-15, and the search bug."
- A stakeholder asks for a new feature on day 4. What are your three possible responses, and who decides?
- Who can change the *scope of the goal*? Who can change *which items serve it*? Who can *cancel* the sprint?
- In the Section 8 case: which event is legitimate re-planning, which is scope creep, and which is a negotiated goal refinement? (Tue = re-planning; Wed = scope creep, route to backlog; Thu = negotiated refinement between PO and Devs, with a trade.)

If you can answer all six without scrolling up, move to Lecture 2.

## Further reading

- **The 2020 Scrum Guide — "Sprint Planning" and "Commitments":** <https://scrumguides.org/scrum-guide.html>
- **Roman Pichler — "Great Sprint Goals":** <https://www.romanpichler.com/blog/how-to-set-goals-for-your-scrum-team/>
- **Atlassian Agile Coach — "Sprints":** <https://www.atlassian.com/agile/scrum/sprints>
