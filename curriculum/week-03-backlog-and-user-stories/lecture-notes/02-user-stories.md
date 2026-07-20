# Lecture 2 — User Stories: the form, INVEST, and story vs. task vs. epic

> **Duration:** ~1.5 hours. **Outcome:** You can write a user story in the `As a … I want … so that …` form where the value clause is real, run any story through INVEST from memory, and tell a story apart from a task and an epic.

## 1. A story is a promise for a conversation

A user story is **not** a requirement. This is the single idea most engineers get wrong when they arrive from a world of specs and tickets.

Ron Jeffries described a story with three Cs:

| The 3 Cs | Meaning |
|----------|---------|
| **Card** | A short written reminder — one or two sentences. Deliberately incomplete. |
| **Conversation** | The real detail lives in a discussion between Developers and the PO, not on the card. |
| **Confirmation** | Acceptance criteria that say how you'll know it's done (Lecture 3). |

The card is a *placeholder* — a promise that the team will talk about this thing when the time comes. That is why stories are short. A traditional requirement tries to be complete and unambiguous on paper so it can be handed off. A story assumes the people building it will be in the room to ask questions, so it can stay small. If your "stories" are three paragraphs of specification, you've written requirements and stapled a template to them.

```mermaid
flowchart LR
  A["Card - short reminder"] --> B["Conversation - real detail happens here"]
  B --> C["Confirmation - acceptance criteria"]
```
*A story moves from a short card, through conversation, to confirmation criteria.*

## 2. The canonical form

The template Rachel Davies popularized at Connextra, now near-universal:

```
As a <type of user / persona>,
I want <some goal or capability>,
so that <the value / reason>.
```

Example:

```
As a returning shopper,
I want to save items to a wishlist,
so that I can find them again without re-searching.
```

Each clause earns its place:

- **`As a <persona>`** — *who* wants this. Not "As a user" (everyone is a user; it says nothing). Name the actual role: a returning shopper, a first-time visitor, a warehouse picker, an admin. Different personas want different things, and naming the persona keeps you honest about *who* you're serving.
- **`I want <goal>`** — *what* they want to accomplish. State the goal, not the UI. "I want to save items for later" — not "I want a heart-shaped button in the top-right."
- **`so that <value>`** — *why* it matters. This is the most important clause and the one people fake. It is the acceptance test for whether the story is worth doing at all.

### The "so that" test

Apply "so what?" to the value clause. If the answer is a restatement of the *want*, the story has no real value and needs rethinking.

| Weak (value = restated feature) | Strong (value = real benefit) |
|---|---|
| …I want a wishlist, **so that I can have a wishlist.** | …I want a wishlist, **so that I can find items again without re-searching.** |
| …I want an export button, **so that I can export.** | …I want to export my report to CSV, **so that I can share numbers with my accountant.** |
| …I want dark mode, **so that the app has dark mode.** | …I want dark mode, **so that I can use the app at night without eye strain.** |

When the "so that" is honest, it often *reshapes* the story. If the real value of the export button is "share numbers with my accountant," maybe the right story is emailing a summary, not a CSV button. The value clause keeps you solving problems instead of shipping widgets.

## 3. INVEST: the six-part quality test for a story

Bill Wake's **INVEST** heuristic is the checklist you run on every story. Six letters, six questions.

| Letter | Property | The question | Fails when… |
|--------|----------|--------------|-------------|
| **I** | **Independent** | Can we build this on its own, in any order? | It's chained to another story ("do X, but only after Y") |
| **N** | **Negotiable** | Is the *how* still open for discussion? | It's a rigid spec with every detail nailed down |
| **V** | **Valuable** | Does it deliver value to a user or customer? | It's a pure technical sub-task with no visible outcome |
| **E** | **Estimable** | Can the team size it? | Too vague or too unknown to estimate; needs a spike first |
| **S** | **Small** | Does it fit comfortably in one sprint (ideally a few days)? | It's an epic wearing a story's clothes |
| **T** | **Testable** | Can we write acceptance criteria that objectively pass/fail? | It's subjective ("make it fast", "make it nice") with no measurable done |

Let's take each with a before/after.

### I — Independent

Stories that must be done in a fixed order handcuff the PO's ability to reorder by value.

- **Bad:** "As a user I want to reset my password (but only after the login story ships)."
- **Better:** Design so each slice stands alone, or accept a *minimal* dependency and note it. Perfect independence is impossible; the goal is to minimize ordering constraints so the PO can sequence by value.

### N — Negotiable

A story is an invitation to collaborate, not a contract. Leave room for the team to find a better *how*.

- **Bad:** "Add a 200ms fade-in on the modal using the easing curve cubic-bezier(0.4,0,0.2,1) triggered on the click handler in checkout.js." (No room to negotiate; it's a design + implementation spec.)
- **Better:** "As a shopper I want confirmation that my item was added so I trust it worked." The team decides *how* (a toast, a badge bump, a fade) in conversation.

### V — Valuable

Every story should be valuable to *someone the PO cares about*. Pure technical work either gets framed as an enabler with a clear payoff, or bundled into a valuable story.

- **Bad:** "As a developer I want to refactor the cart module." (Value to whom? A user sees nothing.)
- **Better:** "As a shopper I want the cart to update instantly when I change quantities, so I'm not left wondering if it worked" — the refactor rides along, delivered as visible value. (Some teams *do* keep enabler stories; the discipline is to always name the eventual payoff.)

### E — Estimable

If the team can't size it, something is missing — usually knowledge. The fix is a **spike** (a time-boxed research story), after which the real story becomes estimable.

- **Bad:** "As a user I want AI-powered recommendations." (How? Which model? Nobody can size this.)
- **Better:** First a spike — "Spend 1 day: prototype a naive 'customers also bought' query; report feasibility." Then the estimable story lands next sprint.

### S — Small

A story should fit inside a single sprint, and ideally take the team only a few days. Anything bigger is an **epic** and must be split (Lecture 3).

- **Bad:** "As a user I want a complete account system (signup, login, reset, 2FA, social login, profile, delete)."
- **Better:** Split into ~6 stories, one per capability, each shippable on its own.

### T — Testable

If you can't write a pass/fail acceptance test, you can't know when you're done, and "done" becomes an argument.

- **Bad:** "As a user I want the app to be fast." (Fast how? Measured where?)
- **Better:** "As a user I want search results in under 1 second on a typical query, so I don't wait." Now it's testable: measure the time.

> **Memory hook:** *"**I** **N**ever **V**alue **E**stimating **S**loppy **T**ickets."* Whatever mnemonic sticks, be able to run all six from memory — you'll do it out loud in refinement dozens of times.

## 4. Story vs. task vs. epic vs. spike

These four words get muddled constantly. They differ by **size** and **audience**.

| Term | Size | Audience | Definition | Example |
|------|------|----------|------------|---------|
| **Epic** | Big (multiple sprints) | Users | A large body of work that must be split into stories before it can be built | "Wishlists" |
| **Story** | Small (fits a sprint) | Users | One thin slice of user-visible value | "Save an item to a wishlist" |
| **Task** | Tiny (hours) | Developers | A step *inside* a story; the team's implementation to-do | "Add the `wishlist_items` table" |
| **Spike** | Time-boxed | The team | Research to reduce uncertainty so a story becomes estimable | "Evaluate two ways to store wishlists (1 day)" |

The nesting looks like this:

```
Epic: Wishlists
  ├─ Story: Save an item to a wishlist
  │     ├─ Task: add wishlist_items table
  │     ├─ Task: add "save" endpoint
  │     └─ Task: add the save control to the product page
  ├─ Story: View my wishlist
  ├─ Story: Remove an item from a wishlist
  └─ Story: Move a wishlist item into the cart
```

```mermaid
flowchart TD
  A["Epic - Wishlists"] --> B["Story - Save an item to a wishlist"]
  A --> C["Story - View my wishlist"]
  A --> D["Story - Remove an item from a wishlist"]
  A --> E["Story - Move a wishlist item into the cart"]
  B --> F["Task - add wishlist items table"]
  B --> G["Task - add save endpoint"]
  B --> H["Task - add save control to product page"]
```
*An epic splits into stories, and each story splits into implementation tasks.*

Two rules that resolve most confusion:

1. **Stories are for the PO/users; tasks are for the Developers.** A story describes *what value*; tasks describe *how we'll build it*. Tasks are usually created during sprint planning (Week 4), not in the backlog. The PO orders stories; the Developers own tasks.
2. **An epic is just a story that got too big to build.** There's no formal boundary — the moment a story won't fit a sprint, treat it as an epic and split it. "Epic" is a status, not a species.

## 5. Personas make stories honest

"As a user" is a red flag. *Everyone* is a user. Naming a real persona forces you to think about *whose* problem you're solving and often reveals that two personas want opposite things.

A lightweight persona is a name, a role, and one goal:

- **Sam, a returning shopper** — wants speed; hates re-typing.
- **Priya, a first-time visitor** — wants trust signals; needs guidance.
- **Marcus, a warehouse picker** — wants a clear queue; works on a phone with gloves on.
- **Dana, an admin** — wants control and an audit trail.

Now compare "As a user I want notifications" with three honest stories: Sam wants order-shipped alerts, Priya wants a welcome nudge, Marcus wants a new-order buzzer. Same word ("notifications"), three different stories, three different values. The persona did that work.

## 6. Story-writing workshops and the story map

Two techniques you'll use in this week's exercises and mini-project:

- **Three-part conversation:** stories emerge from a workshop where the PO, Developers, and (ideally) a user talk through a feature. Write cards *fast and rough*, then refine. Don't polish the wording before you've got the whole shape.
- **Story mapping** (Jeff Patton): lay the user's *journey* left-to-right along the top (the "backbone" of big activities), then stack the detailed stories under each step top-to-bottom by priority. A horizontal slice across the map is a *release* — a thin walk through the whole journey. You'll build one in the mini-project. It's the best cure for "we built login six ways but you can't actually check out yet."

## 7. Anti-patterns to avoid

- **The template zombie.** Forcing `As a … I want … so that …` onto everything, including bugs and tech tasks. A bug can just say "Checkout button dead on Safari." Use the template where it adds clarity; drop it where it doesn't.
- **The fake persona.** "As a user" on every card. Name the real role.
- **The design-doc story.** Every pixel and function specified — violates Negotiable.
- **The value-free story.** Missing or fake "so that." Apply the "so what?" test.
- **The iceberg story.** Looks small, hides an epic. When in doubt, ask "could we ship this on Friday?" If not, split.
- **The horizontal slice.** "Build the whole database layer" — a technical layer, not user value. Slice vertically: a thin story touches UI + logic + data and delivers something a user can see.

## 8. Check yourself

- What are the three Cs, and why do they mean a story can stay short?
- Write the canonical story template from memory.
- What does the "so what?" test catch, and what should you do when a story fails it?
- Spell out INVEST and give the failing condition for each letter.
- What's the difference between a story and a task? Who owns each?
- "An epic is just a story that got too big." Explain in one sentence.
- Why is "As a user" a red flag?

If you can answer all seven, move to Lecture 3.

## Further reading

- **Bill Wake — "INVEST in Good Stories, and SMART Tasks":** <https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/>
- **Mike Cohn — "User Stories and User Story Examples":** <https://www.mountaingoatsoftware.com/agile/user-stories>
- **Jeff Patton — "The New User Story Backlog is a Map":** <https://jpattonassociates.com/the-new-backlog/>
- **Atlassian Agile Coach — "Stories, epics, and initiatives":** <https://www.atlassian.com/agile/project-management/epics-stories-themes>
