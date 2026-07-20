# Lecture 3 — Acceptance Criteria, Definition of Ready, and Splitting Stories

> **Duration:** ~2 hours. **Outcome:** You can write acceptance criteria in Given/When/Then that cover happy path and edges, tell a Definition of Ready from a Definition of Done, and split an oversized story three reliable ways.

## 1. Acceptance criteria: the "Confirmation" C

Lecture 2 said a story has three Cs — Card, Conversation, **Confirmation**. Acceptance criteria (AC) are that confirmation: the conditions that must be true for the story to be considered done and correct. They answer, unambiguously, **"how will we know this works?"**

Good AC do three jobs:

1. **Define done** — they end the "is it finished?" argument before it starts.
2. **Scope the story** — they draw the line between what's in and what's out. (Anything not in the AC is out, which is how you stop scope creep.)
3. **Seed the tests** — each criterion is a test case waiting to be written.

AC are written *before* development starts — ideally during refinement — and agreed between the PO and Developers. If you write them after coding, you're just describing what you happened to build.

## 2. Two styles: rule-based and scenario-based

There are two common formats. Good teams use both, picking per story.

### Rule-based (a checklist)

A bulleted list of conditions. Best for simple, list-like constraints.

```
Story: As a shopper I want to enter a promo code so I can get a discount.

Acceptance criteria:
- A valid code applies its discount to the order total.
- An expired or unknown code shows "This code isn't valid" and changes nothing.
- Only one promo code can be active at a time.
- The discount is shown as a separate line in the order summary.
```

### Scenario-based: Given / When / Then

Borrowed from **Behaviour-Driven Development (BDD)** and the Gherkin syntax used by tools like Cucumber. Best when behavior depends on context or state. The shape:

```
Given <some starting context / precondition>
When  <some action happens>
Then  <some observable outcome>
```

Same promo-code story, scenario style:

```
Scenario: valid code
  Given a cart with a $100 subtotal
  And a valid promo code "SAVE10" for 10% off
  When the shopper applies "SAVE10"
  Then the order total becomes $90
  And a "-$10.00 (SAVE10)" line appears in the summary

Scenario: expired code
  Given a cart with any subtotal
  And an expired promo code "OLD2020"
  When the shopper applies "OLD2020"
  Then the message "This code isn't valid" is shown
  And the order total is unchanged
```

| | Rule-based | Given/When/Then |
|---|---|---|
| Best for | Simple constraints, lists | Behavior that depends on state/context |
| Reads like | A checklist | A concrete example / test case |
| Maps to | Manual QA checklist | Automated acceptance tests (Cucumber, etc.) |
| Risk | Can be vague ("handles errors") | Verbose if overused on trivial rules |

**Given** sets up the world. **When** is the single action under test. **Then** is the observable result — something you can *see or measure*, not an internal implementation detail. A good G/W/T scenario is a specific example with real numbers, not a generality. "Then the total is correct" is useless; "Then the order total becomes $90" is a test.

## 3. Covering the edges, not just the happy path

The single most common AC failure is writing only the **happy path** — the case where everything goes right — and forgetting the messy reality. For any story, walk this checklist and ask "what should happen when…":

| Edge category | Ask… |
|---------------|------|
| **Empty / zero** | What if the input is empty, the list has no items, the cart is $0? |
| **Boundary** | What at exactly the limit? (Code expires *today* — valid or not? Max 10 items — is 10 allowed?) |
| **Invalid input** | Wrong format, too long, negative numbers, script injection, emoji in a name field? |
| **Duplicate / conflict** | Apply the same code twice? Two people edit the same record? |
| **Permission** | What if the actor isn't allowed to do this? |
| **Failure / offline** | Network drops mid-action; the payment provider times out; the server errors? |
| **Concurrency / state** | The item sold out between "add to cart" and "checkout"? |
| **Locale / format** | Different currency, timezone, date format, right-to-left text? |

You won't cover every one for every story — that would bloat small stories into epics. The skill is judgment: name the edges that *matter for this story's value* and make an explicit decision (handle it, or declare it out of scope). A promo-code story must handle "expired" and "unknown"; it can reasonably declare "stacking multiple codes" out of scope with one line. **An out-of-scope decision written down is worth ten unspoken assumptions.**

## 4. Definition of Ready vs. Definition of Done

Two gates bracket a story's life. They are different, and confusing them causes real pain.

| | Definition of Ready (DoR) | Definition of Done (DoD) |
|---|---|---|
| **Gate before…** | pulling a story *into* a sprint | calling a story *complete* |
| **Question it answers** | "Is this story clear enough to start?" | "Is this story truly finished?" |
| **Owned/checked by** | PO + Developers at refinement/planning | Developers, at every story |
| **Applies to** | one story | every story (it's a team-wide standard) |
| **Example items** | has a clear value, has AC, is estimated, is small, dependencies known | code reviewed, tests pass, merged, docs updated, deployed to staging |

```mermaid
flowchart LR
  A["Story idea"] --> B{"Definition of Ready gate"}
  B -->|Not ready| C["Refine further"]
  C --> B
  B -->|Ready| D["Sprint - build the story"]
  D --> E{"Definition of Done gate"}
  E -->|Not done| D
  E -->|Done| F["Shipped"]
```
*Two gates bracket a story's life: Definition of Ready lets it into a sprint, Definition of Done lets it out.*

A sample **Definition of Ready** (customize per team):

```
A story is READY when:
- [ ] It follows a clear form and the value ("so that") is real.
- [ ] It passes INVEST — especially Small and Testable.
- [ ] It has acceptance criteria covering the key happy path and edges.
- [ ] It's estimated by the Developers.
- [ ] External dependencies are identified (and unblocked, or noted).
- [ ] Any needed designs/mockups/data are attached or linked.
```

DoR is a *filter*, not a bureaucratic wall. Used well, it stops half-baked stories from entering a sprint and blowing it up mid-week. Used badly, it becomes a mini-waterfall where nothing can start until a checklist is perfect. Keep it lightweight; a story that's 90% ready and well understood can start — judgment over ceremony.

You'll build the **Definition of Done** in Week 5 (it's about the sprint mechanics). For now, just know DoR ≠ DoD: Ready is the entry gate, Done is the exit gate.

## 5. Why split stories at all?

A story must be **Small** (the S in INVEST) — it fits in a sprint, ideally a few days. Big stories are dangerous because:

- They can't be finished in a sprint, so they carry over — and carry-over hides how much is really left.
- They're hard to estimate accurately (big things have big error bars).
- They delay feedback: you learn nothing until the whole giant thing lands.
- They hide multiple ideas that should be ordered separately.

Splitting turns one big story into several small ones, **each of which is still independently valuable and shippable**. That last part is the whole game. The wrong way to split is by *technical layer* (database story, backend story, UI story) — none of those is shippable alone, and none delivers value until all three land. The right way is **vertical slices**: each small story is a thin cut through the whole stack that a user could actually use.

```
WRONG — horizontal (by layer): nothing ships until all three done
  ┌─────────────── UI ───────────────┐
  ├──────────── business logic ───────┤   <- one big story sliced flat
  └─────────────── database ──────────┘

RIGHT — vertical (by value): each slice ships on its own
  ┌──┐ ┌──┐ ┌──┐ ┌──┐
  │UI│ │UI│ │UI│ │UI│
  │BL│ │BL│ │BL│ │BL│   <- four thin stories, each usable
  │DB│ │DB│ │DB│ │DB│
  └──┘ └──┘ └──┘ └──┘
```

## 6. Three reliable ways to split (SPIDR-flavored)

There are many splitting patterns (Richard Lawrence's list, Mike Cohn's SPIDR). You'll master three that cover the vast majority of real stories. This week's Exercise 3 asks you to apply all three to *one* story.

### Split 1 — By workflow steps

Take a story that's really a *sequence* and slice off each step. Ship the skeleton first, then enrich.

- **Epic:** "As a shopper I want to check out and pay."
- **Split:**
  1. Enter a shipping address.
  2. Choose a shipping method.
  3. Enter payment details.
  4. Review and place the order.
  5. Receive a confirmation email.

Ship #4 first as a bare "place order" (address hard-coded, free shipping only, cash on delivery) to prove the flow end-to-end, then add the others. Each step is a usable increment.

```mermaid
flowchart LR
  A["Enter shipping address"] --> B["Choose shipping method"]
  B --> C["Enter payment details"]
  C --> D["Review and place order"]
  D --> E["Receive confirmation email"]
```
*Splitting the checkout epic by workflow step, each step shippable on its own.*

### Split 2 — By data / operations (CRUD or variations)

When a story bundles multiple data types, operations, or variations, split along those.

- **Epic:** "As a shopper I want to manage my wishlist."
- **Split by operation (CRUD):**
  1. **Create** — add an item to the wishlist.
  2. **Read** — view my wishlist.
  3. **Update** — reorder / rename the wishlist.
  4. **Delete** — remove an item.
- Or **split by data variation** — "accept payment" → *credit card* first, then *PayPal*, then *store credit*, then *gift card*. Each payment type is its own story.

### Split 3 — By effort / simple-first (happy path, then the hard parts)

Build the simplest valuable version first; peel the expensive edge cases into follow-up stories.

- **Epic:** "As a user I want to search products."
- **Split:**
  1. Exact-match search on product name (the 80% case, cheap).
  2. Add typo tolerance / fuzzy matching.
  3. Add filters (price, category).
  4. Add sort options.

Story #1 alone is shippable and useful. The rest are ordered by value-per-effort and may never all get built — which is fine, because #1 already delivered.

Other patterns worth knowing (in `resources.md`): split by **business rule**, by **acceptance criteria** (one AC becomes its own story), by **role/persona**, and carving out a **spike** when uncertainty is what's blocking a size.

## 7. How to tell a good split from a bad one

After splitting, run each resulting slice back through INVEST — especially **V** and **S**:

- **Each slice is still Valuable.** If a slice delivers nothing a user can see or use, you sliced horizontally. Re-slice vertically.
- **Each slice is Small.** If a "split" story still won't fit a sprint, split again.
- **The slices are roughly Independent.** Some ordering is fine (step 1 before step 5), but avoid a web of mutual dependencies.
- **You can still ship #1 alone and stop.** The best sign of a good split: the first slice, shipped by itself, already made something better. Everything after is enrichment.

A quick smell test — the **"hamburger method"** questions: *Could we do a cheaper version of this? A slower/manual version? A version for one type of user only? A version that handles only the common case?* Every "yes" is a candidate split.

## 8. A fully worked example

```
Epic: As a member I want to book a room in the campus makerspace.  [XL — too big]

Split by WORKFLOW:
  1. See available rooms for today.                 [S]
  2. Book a room for a time slot.                    [S]
  3. See / cancel my bookings.                       [S]
  4. Get a reminder before my booking.               [S]

Now take story 2 and add ACCEPTANCE CRITERIA:

Story 2: As a member I want to book a room for a time slot,
         so that I have a guaranteed space to work.

Scenario: successful booking (happy path)
  Given room "Lab A" is free from 2:00-3:00pm
  When I book "Lab A" for 2:00-3:00pm
  Then the booking is confirmed
  And "Lab A" shows as taken for 2:00-3:00pm to everyone

Scenario: double-booking (conflict edge)
  Given "Lab A" is already booked 2:00-3:00pm by someone else
  When I try to book "Lab A" for 2:30-3:30pm
  Then the booking is rejected
  And I see "That room is taken for part of your slot"

Scenario: over the limit (boundary edge)
  Given I already have 3 active bookings (the per-member max)
  When I try to make a 4th booking
  Then it is rejected with "You've reached your 3-booking limit"

Out of scope (noted explicitly): recurring bookings; booking on behalf of others.
```

Notice: the epic became four small stories (workflow split); one story got happy-path + two real edges (conflict, boundary) as Given/When/Then; and two things were explicitly pushed out of scope. That's the whole week in one example.

## 9. Check yourself

- What three jobs do acceptance criteria do?
- Write the Given/When/Then skeleton and say what each keyword is for.
- Name five edge categories you'd check beyond the happy path.
- What's the difference between Definition of Ready and Definition of Done? Which gate is which?
- Why is splitting by technical layer wrong? What's the right axis?
- Name the three splitting patterns from this lecture and give a one-line example of each.
- After splitting, which two INVEST letters do you most need to re-check on each slice?

If you can answer all seven, you're ready for the exercises.

## Further reading

- **Richard Lawrence — "Patterns for Splitting User Stories":** <https://agileforall.com/patterns-for-splitting-user-stories/>
- **Mike Cohn — "Five Simple but Powerful Ways to Split User Stories (SPIDR)":** <https://www.mountaingoatsoftware.com/blog/five-simple-but-powerful-ways-to-split-user-stories>
- **Cucumber — "Gherkin Reference" (Given/When/Then):** <https://cucumber.io/docs/gherkin/reference/>
- **Roman Pichler — "The Definition of Ready":** <https://www.romanpichler.com/blog/the-definition-of-ready-in-scrum/>
