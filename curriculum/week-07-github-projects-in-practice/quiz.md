# Week 7 — Quiz

Twelve questions. Lectures closed. Aim for 10/12 before Week 8.

---

**Q1.** In the three-axis label scheme, which is **not** one of the three core axes?

- A) `type/`
- B) `priority/`
- C) `area/`
- D) `assignee/`

<details>
<summary>Answer</summary>

**D** — the three axes are type, priority, area. Assignee is a built-in field, not a label axis.

</details>

---

**Q2.** Why prefix labels with `type/`, `priority/`, `area/`?

- A) GitHub requires a prefix.
- B) It makes the label list self-group and filters unambiguous.
- C) It changes the label color automatically.
- D) It's required for milestones to work.

<details>
<summary>Answer</summary>

**B** — prefixes make labels group alphabetically and make filters unambiguous.

</details>

---

**Q3.** A milestone's progress bar is computed from:

- A) Story points completed.
- B) The number of issues closed vs. total.
- C) Days elapsed vs. the due date.
- D) Commits pushed.

<details>
<summary>Answer</summary>

**B** — issues closed vs. total. It counts issues, not points — coarse but honest.

</details>

---

**Q4.** Which `gh label create` flag makes the command idempotent (safe to re-run)?

- A) `--repeat`
- B) `--idempotent`
- C) `--force`
- D) `--update`

<details>
<summary>Answer</summary>

**C** — `--force` updates an existing label instead of erroring, making the script re-runnable.

</details>

---

**Q5.** In the new Projects, a "board" is best described as:

- A) The single source of truth for all items.
- B) A separate copy of the data you drag cards around on.
- C) One *view* (a layout) over the project's underlying table of items.
- D) A deprecated feature.

<details>
<summary>Answer</summary>

**C** — a board is one view/layout over the project's table. The *rows* are the truth.

</details>

---

**Q6.** You want recurring, dated two-week sprints as a project field. Which field type?

- A) Single-select
- B) Date
- C) Number
- D) Iteration

<details>
<summary>Answer</summary>

**D** — an iteration field generates recurring dated sprints.

</details>

---

**Q7.** Which is a **project field**, not a repo-level attribute?

- A) A `type/bug` label
- B) A milestone
- C) An assignee
- D) A `Status` single-select

<details>
<summary>Answer</summary>

**D** — `Status` is a project single-select field. Labels, milestones, and assignees live on the repo/issue.

</details>

---

**Q8.** The roadmap layout needs which of these to place bars on the timeline?

- A) Story-point estimates.
- B) Date information — a date-field pair or an iteration field.
- C) A milestone on every item.
- D) At least one closed issue.

<details>
<summary>Answer</summary>

**B** — date info: a Start/Target date-field pair or an iteration field.

</details>

---

**Q9.** Which single built-in workflow gives the most everyday value?

- A) Auto-archive items.
- B) Item reopened → In Progress.
- C) Item closed / PR merged → Status: Done.
- D) Code changes requested → In Progress.

<details>
<summary>Answer</summary>

**C** — Item closed / PR merged → Done makes "close the issue" and "move the card" the same action.

</details>

---

**Q10.** Why can't the default `GITHUB_TOKEN` power `actions/add-to-project`?

- A) It's expired by default.
- B) It lacks permission to write to Projects; you need a PAT with project scope.
- C) Projects don't support Actions.
- D) It only works on private repos.

<details>
<summary>Answer</summary>

**B** — the default token can't write Projects; use a PAT (or fine-grained token) with project scope stored as a secret.

</details>

---

**Q11.** The GitHub Projects API is:

- A) REST only.
- B) GraphQL only.
- C) Both REST and GraphQL.
- D) There is no API.

<details>
<summary>Answer</summary>

**B** — the new Projects API is GraphQL only; there's no REST endpoint for it.

</details>

---

**Q12.** What does a **burn-up** chart show that a milestone progress bar does not?

- A) Who closed each issue.
- B) Scope changing over time (the total line moving) alongside completed work.
- C) The exact due date.
- D) Code coverage.

<details>
<summary>Answer</summary>

**B** — a burn-up plots total scope and completed work over time, so scope creep (the total line jumping) is visible.

</details>

If you scored 10+: ship the mini-project. 8–9: re-read the missed lecture sections. <8: re-read Lectures 2 and 3 from the top.

---
