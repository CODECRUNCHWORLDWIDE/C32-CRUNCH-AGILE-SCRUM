# Exercise 2 — Match Artifacts to Their Commitments

**Goal:** Lock in the three artifact→commitment pairs, then prove you understand them by writing a real example of each for one product. By the end, "which commitment gives *this* artifact focus?" is instant.

**Estimated time:** 40 minutes. **Do after:** Lecture 2.

## Part A — The matching (10 min)

In a scratch file `commitments.md`, match each artifact on the left to its commitment on the right, and add a one-line "the commitment answers…" for each.

```text
Artifacts                    Commitments
1. Product Backlog     A. Sprint Goal
2. Sprint Backlog      B. Definition of Done
3. Increment           C. Product Goal
```

Then finish these three sentences:

- The **Product Goal** answers the question: ______
- The **Sprint Goal** answers the question: ______
- The **Definition of Done** answers the question: ______

## Part B — Write real examples (25 min)

Pick a product you know or invent one (a to-do app, a bike-share service, a course platform — anything). Then write **all three commitments** for it, concretely:

1. **A Product Goal** — one sentence describing a real destination for the product, specific enough to know when you've arrived. *Bad:* "make the app better." *Good:* "let a commuter plan, pay for, and start any city transit trip in under 30 seconds."
2. **A Sprint Goal** — one sentence, a single objective a team could plausibly hit in two weeks, that clearly serves the Product Goal above. *Bad:* "do tickets 12, 15, 19." *Good:* "a rider can buy a single-ride ticket with a saved card."
3. **A Definition of Done** — a checklist of 5–8 items describing when *any* backlog item on your product is truly finished (code review, tests, docs, deploy, accessibility… tailor it to your product).

## Part C — Stress-test them (5 min)

Answer in `commitments.md`:

- Does your Sprint Goal *serve* your Product Goal? Write the one sentence connecting them.
- Mid-Sprint, a selected item turns out unnecessary to hit the Sprint Goal. What does the team do — and which commitment makes that flexibility legal?
- A teammate calls an item "done" but skipped two of your DoD items. Is it in the Increment? Why not?

## Expected result

`commitments.md` contains: a correct 3-way match, three answered questions, a concrete Product Goal + Sprint Goal + Definition of Done for one product, and the three stress-test answers.

<details>
<summary>Answer key — Part A</summary>

- **1 → C** Product Backlog is committed to the **Product Goal** — answers *"where is this product going?"*
- **2 → A** Sprint Backlog is committed to the **Sprint Goal** — answers *"why is this Sprint worth doing?"*
- **3 → B** Increment is committed to the **Definition of Done** — answers *"is this actually finished and usable?"*

**Part C model answers:**
- The team renegotiates the *items* with the Product Owner and drops or swaps the now-unnecessary one; the **Sprint Goal** is what they committed to, not the item list, so changing items is fine as long as the Goal still holds.
- No — it's not in the Increment. The **Definition of Done** is the objective bar; an item that misses DoD items is not done, isn't demoed, and doesn't ship.

</details>

## Done when…

- [ ] All three artifacts correctly matched to their commitments.
- [ ] The three "answers the question" sentences are written.
- [ ] A concrete Product Goal, Sprint Goal, and 5–8-item Definition of Done exist for one product.
- [ ] You wrote the sentence linking your Sprint Goal up to your Product Goal.
- [ ] The three stress-test questions are answered.

## Stretch

- Write a *second* Sprint Goal for the same product that would move it toward the same Product Goal — proving a Product Goal spans many Sprints.
- Take an org-wide DoD (invent a loose one) and write a *stricter* team DoD that meets or exceeds it. Note which items you tightened.
