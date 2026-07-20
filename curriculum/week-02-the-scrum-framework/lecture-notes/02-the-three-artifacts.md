# Lecture 2 — The Three Artifacts and Their Commitments

> **Duration:** ~2 hours. **Outcome:** You can name the three Scrum artifacts — Product Backlog, Sprint Backlog, Increment — pair each with the commitment that gives it focus, and explain why a commitment without an artifact (or an artifact without a commitment) is a broken half.

## 1. What an "artifact" is, and why they exist

In Scrum, an **artifact** is a piece of work or of value made *visible* so the team can inspect it and adapt. That word — *visible* — is the whole game. Scrum runs on empiricism: you can only make good decisions about things you can actually see. Hidden work cannot be inspected, and un-inspected work cannot be improved.

There are exactly three artifacts, and the 2020 Scrum Guide gave each one a **commitment** — a single measure of progress or quality that keeps the artifact honest:

| Artifact | Commitment | The commitment answers |
|----------|-----------|------------------------|
| **Product Backlog** | **Product Goal** | *Where is this product going?* |
| **Sprint Backlog** | **Sprint Goal** | *Why is this Sprint worth doing?* |
| **Increment** | **Definition of Done** | *Is this actually finished and usable?* |

The pairing is the key idea of this lecture. An artifact without its commitment drifts. A Product Backlog with no Product Goal is a pile of tickets pointed nowhere. A Sprint Backlog with no Sprint Goal is a checklist with no reason. An Increment with no Definition of Done is a claim of "done" that nobody can verify. Each commitment exists to give its artifact **focus and a way to measure progress**.

## 2. The Product Backlog → committed to the Product Goal

### The artifact

The **Product Backlog** is the single, ordered, ever-changing list of everything that *might* improve the product. It is the one authoritative source of work for the Scrum Team — if it isn't in the backlog, the team isn't working on it. Items near the top are small, clear, and ready; items lower down are large and fuzzy. That is intentional: you refine detail *just in time*, not all up front.

Typical item shapes (you'll go deep on these in Week 3):

```text
[top, ready now]   "As a returning user, I can reset my password by email"      3 pts
                   "Add rate-limiting to the login endpoint"                     5 pts
[middle]           "Improve onboarding" (needs splitting)                        ~13 pts
[bottom, vague]    "Some kind of analytics dashboard, eventually"                ??? 
```

The ongoing act of adding detail, estimates, and order to items is **Product Backlog refinement**. It is not a formal event — it's continuous, low-ceremony work the team does a little at a time so the top of the backlog is always ready for the next Sprint Planning.

### The commitment: the Product Goal

The **Product Goal** is the artifact's commitment. It is a single, longer-term objective the whole team is heading toward — a described future state of the product, concrete enough to plan against and to know when you've reached it. Examples:

- "Become the fastest way for a solo developer to deploy a static site — under 60 seconds, no config."
- "Support offline-first note-taking on mobile so the app works with zero signal."

The Product Goal lives *in* the Product Backlog and sits above the individual items: the backlog is the plan; the Product Goal is the destination that plan serves. A team can only pursue **one Product Goal at a time**. When it's met (or abandoned), the team commits to the next one. Every item in the backlog should, ultimately, be there because it moves the product toward that Goal — if you can't explain how an item serves the Goal, question whether it belongs.

## 3. The Sprint Backlog → committed to the Sprint Goal

### The artifact

The **Sprint Backlog** is the Developers' plan for *this* Sprint. It has three parts, and the Guide states them as a neat sentence — *the why, the what, and the how*:

| Part | What it is |
|------|-----------|
| **The why** | The **Sprint Goal** (the commitment) |
| **The what** | The set of Product Backlog items chosen for this Sprint |
| **The how** | The Developers' actionable plan for delivering them |

The Sprint Backlog is **by the Developers, for the Developers**. They build it in Sprint Planning and update it *throughout* the Sprint as they learn — adding tasks they discover, dropping ones that turn out unnecessary. It is a living plan with enough detail that daily progress can be inspected at the Daily Scrum. It is emphatically *not* a fixed contract handed down from the PO.

### The commitment: the Sprint Goal

The **Sprint Goal** is the single objective for the Sprint — one sentence answering *why is this Sprint worth doing?* It is the commitment that gives the Sprint Backlog focus and coherence. Examples:

- "Users can sign up and log in with email and password."
- "The checkout flow works end to end on mobile."

Two things make the Sprint Goal powerful:

1. **It creates flexibility in scope.** The Developers commit to the *Goal*, not to every last item on the list. If, mid-Sprint, item #4 turns out unnecessary to hit the Goal, or a simpler path appears, the Developers renegotiate the *items* with the PO — but the Goal holds steady. You commit to an outcome, not to a fixed checklist.
2. **It makes the team a team.** Selected items might individually be tackled by different people, but the shared Sprint Goal is why they row in the same direction rather than working on disconnected islands.

If you can't write a single coherent Sprint Goal for a Sprint, that's a smell: it usually means the Sprint is a grab-bag of unrelated tickets, and the team will fragment.

## 4. The Increment → committed to the Definition of Done

### The artifact

An **Increment** is a concrete, usable step toward the Product Goal — working product, not a document or a promise. Each Increment is *additive* to all prior ones and must work with them (verified together). A Sprint may produce several Increments; the sum is shown at the Sprint Review.

The critical bar: **an item is only part of an Increment when it meets the Definition of Done.** Work that isn't done doesn't count, isn't demoed, and isn't released. Half-finished work is not a small Increment — it is *no* Increment.

### The commitment: the Definition of Done (DoD)

The **Definition of Done** is the artifact's commitment: a shared, explicit checklist describing the *state* an Increment must reach to be considered complete and releasable. It is a quality standard, agreed by the whole team, applied to *every* item. A sample DoD for a web product:

```text
Definition of Done — a backlog item is DONE when:
  [ ] Code reviewed and merged to main
  [ ] Unit + integration tests written and passing in CI
  [ ] No linter or type errors
  [ ] Meets the item's acceptance criteria
  [ ] Documented (README / changelog updated if user-facing)
  [ ] Deployed to staging and manually smoke-tested
  [ ] Accessible (keyboard + screen-reader checked) if UI
```

Why the DoD matters so much:

- It makes "done" **objective** instead of an argument. Nobody debates whether something is finished; you check it against the list.
- It creates **transparency** — everyone, including stakeholders, knows what "done" buys them.
- It **prevents hidden debt.** Without a DoD, "done" quietly means "works on my machine," and the untested, undocumented gap accumulates until it capsizes the product.

If the organization has an org-wide DoD, the team's DoD must meet *or exceed* it — you can be stricter than the standard, never looser.

## 5. Putting the three together

The three artifacts nest inside each other by time horizon:

```text
PRODUCT BACKLOG ── commitment: PRODUCT GOAL ── (the whole journey)
        │  select for a Sprint
        ▼
   SPRINT BACKLOG ── commitment: SPRINT GOAL ── (this ~2-week slice)
        │  Developers do the work, holding to...
        ▼
     INCREMENT ── commitment: DEFINITION OF DONE ── (the usable result)
```

Read top to bottom: the Product Goal is the horizon; each Sprint the team pulls a slice off the Product Backlog into a Sprint Backlog under a single Sprint Goal; the Developers turn that into an Increment that meets the Definition of Done; the done Increment moves the product a step closer to the Product Goal. Then the loop runs again.

```mermaid
flowchart LR
  PB["Product Backlog - commitment Product Goal"] --> SB["Sprint Backlog - commitment Sprint Goal"]
  SB --> INC["Increment - commitment Definition of Done"]
  INC -.->|"moves product toward the Goal"| PB
```
*Each artifact nests inside the next, each kept honest by its own commitment.*

Read as commitments, the three answer three timescales of the same question — *are we making real progress?*

| Timescale | Artifact | Commitment | "Progress" means |
|-----------|----------|-----------|------------------|
| Months | Product Backlog | Product Goal | Closer to the product's destination |
| One Sprint | Sprint Backlog | Sprint Goal | This Sprint's objective is met |
| Per item | Increment | Definition of Done | The item is genuinely finished |

## 6. Common artifact failures

| Failure | Symptom | Root cause |
|---------|---------|-----------|
| **Backlog with no Product Goal** | Team ships features that don't add up to anything. | Missing commitment; no destination. |
| **Sprint of unrelated tickets** | Can't state a one-sentence Sprint Goal. | No Sprint Goal; the Sprint is a to-do dump. |
| **"Done" that isn't done** | Bugs and "just needs testing" leak into next Sprint. | Weak or ignored Definition of Done. |
| **PO-owned Sprint Backlog** | PO adds tasks mid-Sprint; Developers can't re-plan. | Sprint Backlog treated as a contract, not the Developers' plan. |
| **Backlog nobody refines** | Sprint Planning takes all day, items are still fuzzy. | No continuous refinement; detail added too late. |

## 7. Check yourself

- List the three artifacts and, for each, its commitment.
- The Product Goal lives *inside* which artifact?
- The Sprint Backlog is "the why, the what, and the how." Which part is the Sprint Goal?
- Why does committing to the Sprint Goal (not the item list) give the Developers flexibility?
- A teammate says a feature is "done" but the tests aren't written. Which commitment settles the argument, and how?
- How many Product Goals can a team pursue at once?

If all six are easy, continue to Lecture 3 — the five events that operate on these artifacts.

## Further reading

- **The 2020 Scrum Guide — "Scrum Artifacts":** <https://scrumguides.org/scrum-guide.html#scrum-artifacts>
- **Scrum.org — "What is a Product Backlog?":** <https://www.scrum.org/resources/what-is-a-product-backlog>
- **Scrum.org — "What is a Definition of Done?":** <https://www.scrum.org/resources/what-is-a-definition-of-done>
