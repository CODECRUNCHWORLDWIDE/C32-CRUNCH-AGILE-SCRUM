# Lecture 1 — The Product Backlog: ordering, refinement, and DEEP

> **Duration:** ~1.5 hours. **Outcome:** You can explain what a Product Backlog is, why it is *ordered* rather than merely *prioritized*, who owns it, what refinement is for, and you can judge a backlog's health with the DEEP heuristic.

## 1. The one list that matters

Scrum has exactly one place where all future work lives: the **Product Backlog**. The Scrum Guide describes it as an emergent, ordered list of everything that is known to be needed in the product. Read that slowly, because every word is load-bearing:

- **Emergent** — it is never finished. It grows and changes as you learn.
- **Ordered** — it is a single ranked sequence, top to bottom, not a set of buckets.
- **Everything known to be needed** — features, fixes, tech work, research. If it might be worth doing, it lives here.
- **The product** — one backlog per product, not per team, not per person.

Why does having *one* ordered list matter so much? Because the alternative is chaos. When work lives in six spreadsheets, a Slack channel, three people's heads, and a pile of sticky notes, nobody can answer the only question that matters at planning time: **"What is the single most valuable thing we could build next?"** The backlog exists to make that question answerable in five seconds.

The **Product Owner (PO)** is accountable for the backlog: its content, its order, and that it is visible and understood. Anyone can *add* to it or *suggest* an order, but the PO has the final say on order. This single point of accountability is what prevents the "everything is priority one" death spiral.

## 2. Ordering is stronger than prioritizing

Most people use "prioritize" to mean "tag things High / Medium / Low." That is prioritization, and it is not enough. If you have forty items tagged "High," you still don't know what to build first.

**Ordering** means every item has a distinct rank. Item #1 is done before item #2. There are no ties. This is uncomfortable — it forces a decision between two things you both want — and that discomfort is the point.

| | Prioritizing | Ordering |
|---|---|---|
| Output | Labels (High/Med/Low) | A single ranked sequence |
| Ties allowed? | Yes — many "High" items | No — every item has a unique position |
| Answers "what's next?" | No — still ambiguous | Yes — it's the top item |
| Forces trade-off decisions | Weakly | Strongly |

A useful ordering is not just "value first." A good PO orders by a blend of:

- **Value** — how much does this help users / the business?
- **Cost** — how expensive is it to build? (Cheap + valuable floats up.)
- **Risk** — does this retire a dangerous unknown? (Risky-but-critical work goes early, while there's time to react.)
- **Dependencies** — does other work need this first?
- **Learning** — will building this teach us something that reorders everything below it?

There are lightweight scoring aids — **WSJF** (Weighted Shortest Job First: value ÷ effort), **Cost of Delay**, **MoSCoW** (Must / Should / Could / Won't) — but none of them replace judgment. They are conversation starters. The PO still has to commit to a single order.

## 3. The shape of a backlog: a pyramid, not a spreadsheet

A healthy backlog is not uniformly detailed. The top is sharp; the bottom is fuzzy. Picture a pyramid:

```
        TOP  (next 1-2 sprints)
       ┌───────────────┐
       │  small, ready │  <- INVEST stories, acceptance criteria, estimated
       │   stories     │
      ┌┴───────────────┴┐
      │   medium items   │  <- roughed out, some detail, rough size
     ┌┴─────────────────┴┐
     │      epics         │  <- big themes, one line each, no detail yet
    ┌┴───────────────────┴┐
    │   raw ideas / notes  │  <- "someday maybe", a title and nothing more
    └──────────────────────┘
       BOTTOM (far future)
```

The top items are the ones you'll pull into the next sprint or two, so they must be small, detailed, and ready. Items near the bottom might be a single sentence — an epic like "billing" or "mobile app" — because detailing them now would be waste. You might reorder them, merge them, or delete them before you ever build them. **Detailing work you may never do is one of Agile's classic wastes.**

```mermaid
flowchart TD
  A["Small ready stories - next 1 to 2 sprints"] --> B["Medium items - some detail"]
  B --> C["Epics - one line each"]
  C --> D["Raw ideas and notes - far future"]
```
*The backlog pyramid: detail decreases as items sink toward the bottom.*

## 4. Refinement: the continuous gardening of the backlog

**Backlog refinement** (older books say "grooming") is the ongoing activity of keeping the top of the backlog healthy. It is *not* one of Scrum's five events — there's no fixed ceremony required — but the Scrum Guide expects it to happen continuously. In practice many teams book a recurring session (often ~1 hour per week, or ~5–10% of capacity) plus ad-hoc conversations.

Refinement does four things:

1. **Adds detail** to items rising toward the top — acceptance criteria, notes, mockups, open questions.
2. **Splits** items that are too big to fit a sprint into smaller stories (you'll learn how in Lecture 3).
3. **Estimates** items so the PO can order by cost as well as value (you'll learn estimation in Week 4).
4. **Re-orders and prunes** — promotes newly urgent work, demotes stale work, deletes items that no longer make sense.

```mermaid
flowchart LR
  A["Top of backlog"] --> B["Add detail"]
  B --> C["Split large items"]
  C --> D["Estimate"]
  D --> E["Reorder and prune"]
  E --> A
```
*Refinement is a continuous loop that keeps the top of the backlog Ready.*

A refinement session is a *conversation*, not a PO handing down decrees. The Developers ask "why?" and "what about…?"; the PO explains the intent; together they surface the acceptance criteria and the risks. The output is a top-of-backlog where the next several items are **Ready** (Lecture 3's Definition of Ready).

> **Rule of thumb:** refine enough that you always have ~2 sprints of Ready work at the top — no more, no less. Refine too little and planning stalls because nothing is ready. Refine too much and you waste effort detailing work that changes before you build it.

## 5. DEEP: a health check for the whole backlog

Roman Pichler popularized a four-letter test for backlog health: **DEEP**. Where INVEST (Lecture 2) judges a *single story*, DEEP judges the *whole backlog*.

| Letter | Stands for | A healthy backlog… | Smell if violated |
|--------|------------|--------------------|-------------------|
| **D** | **Detailed appropriately** | Top items are detailed with acceptance criteria; bottom items are one-liners | Everything is either vague, or everything is over-specified two years out |
| **E** | **Emergent** | Changes continuously — items added, removed, re-ordered as you learn | The backlog looks identical month over month; it's a frozen requirements doc |
| **E** | **Estimated** | Items have a rough size, so the PO can order by cost/value | No sizes anywhere; PO orders by gut with no sense of expense |
| **P** | **Prioritized** (ordered) | One clear order, top to bottom, no ties | A flat pile, or forty "P1" items |

Run DEEP on any backlog like a checklist:

- **D** — Is the top detailed enough to pull into a sprint *this week*? Is the bottom mercifully vague?
- **E (emergent)** — When did an item last get added, killed, or moved? If "never," the backlog is dead.
- **E (estimated)** — Do the top ~15 items have a size? (Even T-shirt sizes S/M/L count early on.)
- **P** — Point at item #1. Then #2. Is the order unambiguous?

If all four pass, planning next week will be smooth. If any fail, you've found the work to do in refinement.

## 6. What lives in a backlog (and what doesn't)

A backlog is not only user stories. It holds several **Product Backlog Item (PBI)** types:

| PBI type | What it is | Example |
|----------|-----------|---------|
| **User story** | A small slice of user-visible value | "As a shopper I want to save items to a wishlist so that I can buy later." |
| **Bug** | Something that's broken and worth fixing | "Checkout button does nothing on Safari." |
| **Technical / enabler** | Work with no direct user face but real value | "Upgrade the database driver to a supported version." |
| **Spike** | A time-boxed research task to reduce uncertainty | "Spend one day evaluating two payment providers; recommend one." |
| **Epic** | A big theme not yet split into stories | "Wishlists." |

Everything competes for the same ordered slots. A tech upgrade and a shiny feature sit in one list and the PO must rank one above the other. That forced comparison is healthy — it stops "we'll do tech debt later" (later never comes) and stops gold-plating features while the foundation rots.

What does *not* belong in the backlog: solved problems, duplicate items, and "ideas" so vague nobody could act on them even after a conversation. Prune ruthlessly. A backlog of 500 items is not a rich backlog; it's an unsearchable graveyard. If you would never realistically build item #300, delete it — the idea will come back if it matters.

## 7. A worked example

Imagine a small team building **CrunchEats**, a campus food-ordering app. Here's a slice of their backlog, ordered:

```
1. As a student I want to browse today's menu so I can decide what to order.        [S, ready]
2. As a student I want to add items to a cart so I can order several at once.        [S, ready]
3. As a student I want to pay with a saved card so checkout is one tap.              [M, ready]
4. As a vendor I want to see incoming orders so I can start cooking.                 [M, refining]
5. Bug: menu images load sideways on some phones.                                    [S, ready]
6. Epic: order tracking ("where's my food?")                                         [L, not split]
7. Epic: ratings & reviews                                                           [XL, one line]
8. Spike: which payment provider — Stripe vs. campus card system? (1 day)            [—]
```

Notice: the top five are small and ready; the epics at #6 and #7 are single lines; there's a spike at #8 to retire a payment unknown *before* they detail the paying stories above it (in a real board they might move that spike higher precisely because item #3 depends on it). This is DEEP in action — detailed at the top, vague at the bottom, estimated, and unambiguously ordered.

## 8. Common failure modes

- **The junk drawer.** Everything anyone ever mentioned, never pruned, never ordered. Nobody trusts it, so people track "real" work elsewhere. Fix: prune hard, order strictly.
- **The frozen spec.** A giant document written once, up front, in full detail. Violates *emergent* and *detailed-appropriately*. Fix: keep the bottom vague; refine continuously.
- **The tie festival.** Forty "must-have" items. Violates *ordered*. Fix: force a single sequence; ties are banned.
- **The PO bottleneck.** Only the PO ever touches the backlog and refuses to let Developers refine. Fix: refinement is a team conversation; the PO owns the *order*, not a monopoly on detail.
- **Over-refinement.** Detailing items twelve months out. Pure waste. Fix: refine ~2 sprints deep, no more.

## 9. Check yourself

- What are the four load-bearing words in "an emergent, ordered list of everything known to be needed"?
- Why is *ordering* stronger than *prioritizing*? Give the one-sentence difference.
- Who is accountable for the order of the backlog? Who may contribute to it?
- What are the four things refinement does?
- Spell out DEEP and give the smell for each violated letter.
- Name three PBI types that are not user stories.
- Why should the top of a backlog be detailed but the bottom vague?

If you can answer all seven without scrolling up, move to Lecture 2.

## Further reading

- **The Scrum Guide 2020 — "Product Backlog":** <https://scrumguides.org/scrum-guide.html#product-backlog>
- **Roman Pichler — "DEEP: The Product Backlog":** <https://www.romanpichler.com/blog/make-the-product-backlog-deep/>
- **Mike Cohn (Mountain Goat Software) — "Product Backlog":** <https://www.mountaingoatsoftware.com/agile/scrum/scrum-tools/product-backlog>
