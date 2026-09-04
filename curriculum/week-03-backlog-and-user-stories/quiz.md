# Week 3 — Quiz

Fourteen questions — multiple-choice and short-answer. Lectures closed. Aim for 12/14 before Week 4.

---

**Q1.** The Scrum Guide calls the Product Backlog "an emergent, **ordered** list." Why is *ordered* stronger than *prioritized*?

- A) Ordered means alphabetical; prioritized means by date.
- B) Ordered gives every item a unique rank (no ties), so "what's next?" always has one answer.
- C) They mean exactly the same thing.
- D) Prioritized is a newer term that replaced ordered.

<details>
<summary>Answer</summary>

**B** — ordered = a strict sequence with no ties, so "what's next?" has exactly one answer. Prioritizing (High/Med/Low) leaves ties.

</details>

---

**Q2.** Who is accountable for the *order* of the Product Backlog?

- A) The Scrum Master.
- B) The Developers, by vote.
- C) The Product Owner.
- D) Whoever created the item.

<details>
<summary>Answer</summary>

**C** — the Product Owner. Others may contribute items and suggest order, but the PO owns the order.

</details>

---

**Q3.** Spell out **DEEP**. (Short answer — four words.)

<details>
<summary>Answer</summary>

**D**etailed appropriately, **E**mergent, **E**stimated, **P**rioritized (ordered).

</details>

---

**Q4.** A backlog where the top items have detailed acceptance criteria and the bottom items are single-line epics is demonstrating which DEEP letter?

- A) Emergent.
- B) Estimated.
- C) Detailed appropriately.
- D) Prioritized.

<details>
<summary>Answer</summary>

**C** — Detailed *appropriately*: detailed at the top, vague at the bottom.

</details>

---

**Q5.** Write the canonical user-story template. (Short answer — three clauses.)

<details>
<summary>Answer</summary>

**As a** \<persona\>, **I want** \<goal/capability\>, **so that** \<value/reason\>.

</details>

---

**Q6.** Which "so that" clause passes the "so what?" test?

- A) …I want a wishlist, so that I can have a wishlist.
- B) …I want to export to CSV, so that I can export.
- C) …I want to save items, so that I can find them again without re-searching.
- D) …I want dark mode, so that the app has dark mode.

<details>
<summary>Answer</summary>

**C** — the value is a real benefit (find items again), not a restated feature.

</details>

---

**Q7.** In INVEST, the **T** stands for Testable. A story fails **T** when…

- A) it depends on another story.
- B) you can't write pass/fail acceptance criteria for it ("make it nice").
- C) it's too big for a sprint.
- D) the *how* is left open.

<details>
<summary>Answer</summary>

**B** — you can't write objective pass/fail criteria. (A is Independent, C is Small, D is Negotiable.)

</details>

---

**Q8.** "As a user I want the app to be fast." Which INVEST letter does this most clearly fail, and why? (Short answer.)

<details>
<summary>Answer</summary>

**T (Testable)** — "fast" has no measurable target, so you can't write a pass/fail test. (Some also accept it fails *Small*/vague-estimable; the cleanest answer is Testable — fix by giving a target like "results in under 1s".)

</details>

---

**Q9.** What is the difference between a **story** and a **task**?

- A) None — they're synonyms.
- B) A story is user-visible value owned by the PO; a task is an implementation step owned by the Developers.
- C) A task is bigger than a story.
- D) A story is written in code; a task is written in English.

<details>
<summary>Answer</summary>

**B** — story = user-visible value, PO-owned; task = implementation step, Developer-owned, usually created at sprint planning.

</details>

---

**Q10.** "An epic is just a story that got too big to build." True or false, and in one sentence, what do you do about it?

<details>
<summary>Answer</summary>

**True.** Split it into small, individually valuable vertical stories. "Epic" is a status (too big), not a separate species.

</details>

---

**Q11.** In Given/When/Then, which keyword sets up the starting context/precondition?

- A) Given.
- B) When.
- C) Then.
- D) And.

<details>
<summary>Answer</summary>

**A** — Given sets up context/precondition. When = the action. Then = the observable outcome.

</details>

---

**Q12.** You split "As a shopper I want to check out and pay" into: (1) build the database schema, (2) build the payment API, (3) build the checkout UI. What's wrong with this split?

- A) Nothing — it's a clean split.
- B) It's a horizontal split by technical layer; no single slice is shippable or valuable on its own.
- C) There are too many slices.
- D) It should have used Given/When/Then.

<details>
<summary>Answer</summary>

**B** — it's a horizontal split by technical layer; nothing ships until all three land and no slice delivers value alone. Split vertically instead.

</details>

---

**Q13.** What's the difference between a **Definition of Ready** and a **Definition of Done**?

- A) They're the same checklist.
- B) DoR gates a story *into* a sprint (is it clear enough to start?); DoD gates a story as *complete* (is it truly finished?).
- C) DoR is for bugs; DoD is for stories.
- D) DoD comes before DoR.

<details>
<summary>Answer</summary>

**B** — DoR is the entry gate ("clear enough to start?"); DoD is the exit gate ("truly finished?").

</details>

---

**Q14.** Name the three splitting patterns from Lecture 3 and give a one-word example axis for each. (Short answer.)

<details>
<summary>Answer</summary>

**By workflow** (axis: steps), **by data/operations** (axis: CRUD or data variations), **by effort/simple-first** (axis: happy path first, hard parts later). SPIDR-style patterns like *business rule* or *spike* are also acceptable.

</details>

**Scoring:** 12+ → move to the mini-project. 9–11 → re-read the lecture behind each miss. <9 → re-read Lectures 2 and 3 from the top before continuing.

---
