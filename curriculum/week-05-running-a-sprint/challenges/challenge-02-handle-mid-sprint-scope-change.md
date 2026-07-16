# Challenge 2 — Handle a Mid-Sprint Scope Change

**Time:** ~60 minutes. **Difficulty:** Medium. **No single right answer** — you're judged on how you protect the sprint *and* the relationship.

## Scenario

It's **day 6 of a 10-day sprint.** The team is on track toward its goal:

> **Sprint Goal:** *So that a returning shopper can check out with a saved card, this sprint we deliver saved-card purchase end to end.*

At the coffee machine, **Dana — the VP of Sales, a genuinely important stakeholder** — catches you (the Scrum Master):

> "Hey, quick one. A huge prospect says they'll only sign if we support **Apple Pay** at checkout. This is a six-figure deal. Can the team squeeze it into this sprint? It's *checkout stuff*, you're already in there — should be easy, right? I already told the prospect we'd have it this week."

You happen to know Apple Pay is **not** easy — it's a new payment path, easily as big as the whole current sprint, and it does **not** serve the current Sprint Goal (saved *cards*, not wallets).

## Your task

Write `scope-response.md` covering:

1. **Your immediate verbal response to Dana** — word for word. You must (a) not commit on the spot, (b) not dismiss her, (c) route the decision correctly. Two or three sentences.
2. **Who owns this decision, and what happens next.** Who decides whether Apple Pay enters *any* sprint? What's the actual process (hint: Product Backlog, the Product Owner, ranking)?
3. **The trade-off, made explicit.** If Apple Pay genuinely had to happen *this* sprint, what would it cost? Frame it as a trade, not an addition — the sprint is a fixed-size box. What comes out? Is the current goal still reachable? Would the sprint need to be cancelled and re-planned?
4. **The three legitimate outcomes** and when each applies:
   - It goes to the **backlog** for the next sprint (most common, usually right).
   - It **replaces** something this sprint by explicit PO + Developer agreement (only if it's small and truly urgent — it isn't here).
   - The PO **cancels the sprint** because the Sprint Goal is now obsolete (rare, drastic — only if Apple Pay makes the current goal pointless).
5. **How you keep the relationship.** Dana isn't the enemy; she's under real pressure and already made a promise. How do you say no to *this sprint* while being a partner to *her problem*?

## Constraints

- You (Scrum Master) do **not** own scope. You cannot say yes; you also shouldn't just say a flat no. Your job is to route the decision to the **Product Owner** and protect the *goal* until then.
- "No changes are made that would endanger the Sprint Goal" (Scrum Guide). Apple Pay, at that size, endangers it.
- Dana having *already promised the prospect* is her risk to manage — it does not create an obligation that overrides the team's commitment. Be kind about it; don't be captured by it.

## Hints

<details>
<summary>The move in one line</summary>

Acknowledge → don't commit → route to the PO → make the trade visible. "That's important — let's get you and the PO together today to rank it; I want to be straight with you that it's likely a whole sprint of work, not a squeeze, so we'll look at what it would cost." You're a partner to her *goal* (win the deal) while refusing to quietly break the team's *commitment*.

</details>

<details>
<summary>The trap to avoid</summary>

The tempting move is to be a hero: "Sure, we'll find a way." That trains every stakeholder to bypass the process, silently blows up the current goal, and over-promises on a hard integration. Saying "yes" at the coffee machine is the single most damaging thing you can do here.

</details>

## How success is judged

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Routing | 30% | Sends the decision to the PO + backlog; SM doesn't unilaterally accept or reject |
| Protecting the goal | 25% | Invokes "no changes that endanger the goal"; treats Apple Pay as sprint-sized |
| Trade made explicit | 25% | Frames as replace-not-add; names what would come out; considers cancel-and-replan |
| Relationship | 20% | Partners with Dana's real problem; doesn't cave, doesn't stonewall |

## Stretch

- Write the **PO's** likely response once the item is ranked: does Apple Pay top the backlog for next sprint? What would the PO need to know (deal size, deadline, effort) to decide?
- Rewrite your coffee-machine answer for the case where the request *is* small and truly urgent (a one-line copy fix a customer needs today). How does the correct answer change?

## Submission

Commit `scope-response.md` to your portfolio under `c32-week-05/challenge-02/`.
