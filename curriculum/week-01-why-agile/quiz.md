# Week 1 — Quiz

Thirteen questions. Lectures closed. Aim for 11/13 before starting Week 2. A mix of multiple-choice and short-answer — the short-answer ones matter most, because Agile is easy to memorize and hard to *understand*.

---

**Q1.** In the strict waterfall model, when does the customer first see working software?

- A) At the end of the first phase.
- B) After each phase gate.
- C) At the very end, near launch.
- D) Continuously throughout.

<details>
<summary>Answer</summary>

**C** — at the very end, near launch. That end-loaded feedback is failure mode #1.

</details>

---

**Q2.** Winston Royce's 1970 paper is famous because:

- A) It invented and recommended the waterfall model.
- B) It drew the sequential model to *criticize* it and argued for iteration.
- C) It first used the word "Agile."
- D) It proved waterfall is optimal for large systems.

<details>
<summary>Answer</summary>

**B** — Royce drew the pure sequential model to warn against it ("risky and invites failure") and argued you must iterate. The industry standardized the diagram and ignored the argument.

</details>

---

**Q3.** The three failure modes of waterfall covered in Lecture 1 are:

- A) Late feedback, integration hell, change treated as failure.
- B) Bad hiring, poor tooling, low budget.
- C) Scope creep, gold-plating, bikeshedding.
- D) Slow compilers, flaky tests, merge conflicts.

<details>
<summary>Answer</summary>

**A** — late feedback, integration hell, change treated as failure.

</details>

---

**Q4.** Why does the cost of fixing a defect rise the later it's discovered?

*(Short answer, one or two sentences.)*

<details>
<summary>Answer</summary>

**Because more work is built on top of the defect the longer it survives.** Fixing it late means unwinding everything built on the wrong assumption, so cost rises roughly with how much downstream work depends on it (the ~1×→30× table).

</details>

---

**Q5.** "Integration hell" happens primarily because:

- A) Developers are lazy about testing.
- B) Components are built separately against documents, then combined all at once, surfacing every mismatch simultaneously.
- C) Version control is too slow.
- D) There are too many meetings.

<details>
<summary>Answer</summary>

**B** — separate components built against documents and combined in one big batch, so every interface mismatch surfaces at once. The fix is continuous integration (many small merges).

</details>

---

**Q6.** Write the four values of the Agile Manifesto, each in the "X over Y" form.

*(Short answer — all four, both sides.)*

<details>
<summary>Answer</summary>

The four values:
- **Individuals and interactions** over processes and tools
- **Working software** over comprehensive documentation
- **Customer collaboration** over contract negotiation
- **Responding to change** over following a plan

(Full marks only if both sides of each are present.)

</details>

---

**Q7.** The most-skipped sentence in the Manifesto — "while there is value in the items on the right, we value the items on the left more" — matters because:

- A) It means the right side is worthless.
- B) It means the values are trade-offs, not a rejection of the right side.
- C) It's a legal disclaimer.
- D) It was added later and isn't really part of the document.

<details>
<summary>Answer</summary>

**B** — it declares the values are *trade-offs* about what to prefer under tension, not a claim that the right side is worthless. Missing this is the #1 Agile misreading.

</details>

---

**Q8.** "Responding to change over following a plan" means:

- A) Agile teams don't plan.
- B) The plan is a hypothesis to revise as you learn, not a contract to defend.
- C) You should change direction whenever you have a new idea.
- D) Plans are useless in software.

<details>
<summary>Answer</summary>

**B** — the plan is a hypothesis to revise, not a contract to defend. (A and D wrongly claim "no plan"; C describes *thrashing*, not responding to change.)

</details>

---

**Q9.** Explain the difference between *incremental* and *iterative* in one sentence each.

*(Short answer.)*

<details>
<summary>Answer</summary>

**Incremental:** build in finished pieces, one complete part at a time. **Iterative:** build a rough whole, then refine it in repeated passes. (Agile = both, *plus* feedback driving what's next.)

</details>

---

**Q10.** Where and when was the Agile Manifesto written, and name two of the software methods whose creators were present.

*(Short answer.)*

<details>
<summary>Answer</summary>

**Snowbird, Utah, February 2001.** Methods present included Scrum, Extreme Programming (XP), Crystal, and Feature-Driven Development (any two).

</details>

---

**Q11.** Which is the *best* single measure of progress, per the principles?

- A) Percentage of the spec documented.
- B) Number of tickets closed.
- C) Working software.
- D) Hours logged.

<details>
<summary>Answer</summary>

**C** — working software is the primary measure of progress (principle 7).

</details>

---

**Q12.** Which of these is a situation where Agile is genuinely a *poor* fit?

- A) A startup web app searching for product-market fit.
- B) An internal analytics dashboard with frequent requirement changes.
- C) Firmware for a pacemaker under FDA certification.
- D) A mobile app with a monthly release cadence.

<details>
<summary>Answer</summary>

**C** — pacemaker firmware under FDA certification: change is costly by design and traceability is mandatory. The others live in the "change cheap, requirements uncertain" quadrant where Agile fits.

</details>

---

**Q13.** State the single-sentence test from Lecture 3 that predicts whether Agile fits a given project.

*(Short answer.)*

<details>
<summary>Answer</summary>

**"Agile fits when change is cheap and requirements are uncertain; it fits poorly when change is expensive or requirements are genuinely fixed."** (Any faithful paraphrase.)

</details>

---

## Scoring

- **11–13:** Solid. Start Week 2.
- **8–10:** Re-read the lecture sections behind your misses, especially any short-answer you fumbled.
- **Below 8:** Re-read all three lectures from the top before Week 2 — the Scrum material assumes this "why" is second nature.
