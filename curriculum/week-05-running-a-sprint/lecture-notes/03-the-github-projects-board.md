# Lecture 3 — Running the Work on a GitHub Projects Board

> **Duration:** ~2 hours. **Outcome:** You can build a GitHub Projects board whose columns model your real flow, turn backlog items into issues that live on the board, track a sprint with a status field and iterations, and read a burndown or burnup well enough to call "on track" from "in trouble" by mid-sprint.

## 1. Why GitHub Projects, and what it actually is

For C32 we run everything on **GitHub Projects** (the current version, sometimes called "Projects V2"). Reasons: it's free, it lives next to your code and issues, and it's what a huge number of open-source and professional teams actually use. No Jira license, no separate tool to sync.

The mental model matters, because it's different from a plain Trello board:

- A **Project** is a *view over items* — issues and pull requests (and optional draft notes) — plus a set of **custom fields** you define (Status, Estimate, Priority, Iteration, …).
- The same item can appear in many projects and views. The board is not the source of truth for the item; **the issue is.** The board is a *lens*.
- You choose the **layout**: **Board** (Kanban columns), **Table** (spreadsheet), or **Roadmap** (timeline). Same data, three ways to look at it.

```mermaid
flowchart LR
  I["Issues and pull requests"] --> P["Project custom fields"]
  P --> V1["Board view"]
  P --> V2["Table view"]
  P --> V3["Roadmap view"]
```
*One set of items and fields, viewed three different ways — the board is a lens, not the source of truth.*

That "fields + views over issues" model is the whole reason Projects scales from a solo repo to a large org without you rebuilding your data.

## 2. Issues as sprint items

Every sprint item should be a **GitHub Issue**, not just a card. An issue gives you a URL, a discussion thread, assignees, labels, a link to the PR that closes it, and a permanent home. Draft items (quick notes on the board) are fine for brainstorming, but **convert them to issues before they become sprint work.**

A sprint-ready issue has:

| Part | Example |
|------|---------|
| **Title** — outcome-shaped, not vague | "Shopper can pay with a saved card" |
| **Body** — the user story + acceptance criteria | "As a returning shopper… **AC:** saved card charges; failure shows a retry; receipt email sent." |
| **Labels** — type and area | `feature`, `area:checkout` |
| **Estimate** — from Week 4 | `3` (story points, as a custom field) |
| **Assignee** — who's driving it (often set at standup, not planning) | `@you` |

Create issues from the CLI so you can script a whole sprint's worth quickly:

```bash
# Install + authenticate once
gh auth login

# Create an issue with a body and labels
gh issue create \
  --title "Shopper can pay with a saved card" \
  --body "As a returning shopper, I want to pay with a card I saved, so checkout is fast.

**Acceptance criteria**
- [ ] Saved card charges successfully
- [ ] A failed charge shows a retryable error
- [ ] A confirmation email is sent" \
  --label "feature,area:checkout"
```

To add an issue to a project board from the CLI:

```bash
# List your projects to get the number
gh project list --owner "@me"

# Add an existing issue (by URL) to project number 3
gh project item-add 3 --owner "@me" --url https://github.com/yourname/yourrepo/issues/42
```

## 3. Columns that model your real flow

The default board ships with **Todo / In Progress / Done**. That's fine to start, but a column set should mirror how work *actually* moves through your team. A common, honest sprint flow:

| Column | Means | Enter when… |
|--------|-------|-------------|
| **Sprint Backlog** | Committed to this sprint, not started | Pulled in Sprint Planning |
| **In Progress** | Actively being worked | Someone picks it up at standup |
| **In Review** | Code done, awaiting review/QA | PR opened |
| **Done** | Meets the Definition of Done | Merged + acceptance criteria pass |

Columns in GitHub Projects are just the values of a **single-select field** (usually named `Status`). To model the flow above, edit the `Status` field and set its options to `Sprint Backlog`, `In Progress`, `In Review`, `Done`. Group the Board view by `Status` and each option becomes a column; dragging a card between columns just changes the field.

```mermaid
flowchart LR
  A["Sprint Backlog"] --> B["In Progress"] --> C["In Review"] --> D["Done"]
```
*The flow columns should model — each arrow is a queue where time can hide.*

Two design rules:

1. **Add columns only for states where work genuinely waits.** If nothing ever sits in "In Review" because you review instantly, don't add the column — it's noise. Every column is a queue, and queues are where time hides.
2. **"Done" needs a definition.** A card in Done that doesn't meet the Definition of Done is a lie the board tells your stakeholders. Agree what Done means (merged? deployed? acceptance criteria checked?) and hold the line.

### Enforcing WIP on the board

GitHub Projects lets you set a **column limit** on a Board column. Set "In Progress" to a limit near your team size; the column shows a red count when you exceed it — a visible nudge to *finish before starting*. This is Lecture 2's WIP discipline made physical.

## 4. Iterations — modelling the sprint itself

To make a Project *sprint-aware*, add an **Iteration** field. An iteration field defines repeating time-boxes (e.g. 2-week sprints) with real start/end dates. Assign each issue to "Sprint 7," and you can:

- Filter the board to just this sprint's items.
- See automatically what's "current," "past," and "upcoming."
- Feed the burndown/burnup insights (Section 6), which are computed per-iteration.

Set it up: open the project → **Settings** → **+ New field** → type **Iteration** → give it a duration (e.g. 2 weeks). GitHub generates the iteration cycles for you.

## 5. A minimal board build, start to finish

Here's the whole thing end-to-end, the way you'll do it in Exercise 3 and the mini-project:

```bash
# 1. Create a project (org or user scope)
gh project create --owner "@me" --title "Checkout Sprint Board"

# 2. Create a handful of issues
gh issue create --title "Shopper can pay with a saved card" --label "feature,area:checkout"
gh issue create --title "Failed charge shows a retryable error" --label "feature,area:checkout"
gh issue create --title "Send a purchase confirmation email"   --label "feature,area:checkout"

# 3. Add them to the board (repeat item-add per issue URL)
gh project item-add <PROJECT_NUMBER> --owner "@me" --url <ISSUE_URL>
```

Then, in the web UI (fields and views are easiest there):

1. Rename/extend the **Status** field options to your flow columns (Section 3).
2. Add an **Estimate** number field; fill in the story points from Week 4.
3. Add an **Iteration** field; assign each issue to the current sprint.
4. Switch the view to **Board**, group by **Status**.
5. **Pin the Sprint Goal** where the team sees it: put it in the project's **README/description**, or as a short text at the top of the view. A goal nobody sees is a goal nobody defends (Lecture 1).

You now have a board a stakeholder can read in ten seconds and a team can run a standup against.

## 6. Burndown and burnup — reading the sprint's vital signs

The board tells you *where* work is. A **chart** tells you *whether you'll make it*. Two charts, two questions.

### Burndown — "how much is left?"

A **burndown** plots **remaining work** (story points or issue count) on the y-axis against **time** on the x-axis. It starts at the sprint total and should trend to zero by sprint end.

```
points
 20 |*                         ← ideal line: straight from total to 0
    |  *  .                      actual line: the dots
 15 |    *   .
    |       *·                 (actual above ideal = behind)
 10 |         ·  *
    |            ·   *
  5 |               ·   *
    |                  ·  *
  0 +------------------------  day
     M  T  W  T  F  M  T  W
```

How to read it:

| Shape | Reading |
|-------|---------|
| Actual line tracks the ideal | On track. |
| Actual **above** ideal (flatter) | Behind — remaining work isn't dropping fast enough. Act by mid-sprint. |
| Actual **below** ideal | Ahead, or you over-estimated. Consider pulling in a stretch item — carefully. |
| A **flat plateau** for days | Work is *starting* but not *finishing* — the WIP problem from Lecture 2. |
| A sudden **jump up** | Scope was added mid-sprint (or an item grew). Investigate — is the goal at risk? |

The mid-sprint read is the important one: **at the halfway point, are you above or below the line?** That single question drives Challenge 1 this week.

### Burnup — "how much is done, and is scope moving?"

A **burnup** plots **completed work** climbing toward a **total-scope line** at the top. Its superpower over the burndown: it draws **scope as its own line**, so scope creep is *visible*.

```
points
 24 |                    ___    ← scope line jumps up = scope was ADDED
 20 |________________/          (a burndown would hide this as "less progress")
    |                    *
 15 |              *   *        ← completed line climbing toward scope
    |          *
 10 |      *
  5 |  *
  0 +------------------------  day
     M  T  W  T  F  M  T  W
```

A burndown hides added scope as "we're just not making progress." A burnup shows it as **the ceiling moving up.** When someone asks "why didn't we finish?", the burnup is the honest answer: *because the target moved.*

### Where these come from in GitHub

GitHub Projects has **Insights** (charts). You can build a chart of item count or a summed field (like Estimate) over time, filtered to your iteration — that's your burndown/burnup. You don't need to hand-draw them; you need to be able to *read* them. Even if you never open Insights, sketching the burndown by hand each day (remaining points vs. day) builds the intuition, which is the actual goal of this lecture.

## 7. What the board is *not*

- It's **not a substitute for talking.** A moved card is a signal, not a conversation. The standup still happens.
- It's **not a productivity dashboard for managers to rank people by.** The moment cards become a surveillance tool, people game them and the board stops telling the truth.
- It's **not done just because it's built.** The value is in *keeping it current* — a board that's a day stale is worse than no board, because people trust it and it lies.

## 8. Check yourself

- What is a GitHub Project, in the "fields + views over items" mental model?
- Why should sprint items be issues rather than just cards?
- How do you create the columns "Sprint Backlog / In Progress / In Review / Done"?
- What does an **Iteration** field give you that plain columns don't?
- On a burndown, what does a flat plateau for several days tell you? Link it to Lecture 2.
- What can a **burnup** show that a **burndown** hides?
- It's the middle of the sprint and your actual line is well above the ideal. Name two legitimate responses (hint: Lecture 1, Section 6).

If you can answer all seven, you're ready for the exercises.

## Further reading

- **GitHub Docs — "About Projects":** <https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects>
- **GitHub Docs — "About iteration fields":** <https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-iteration-fields>
- **GitHub Docs — "About insights for Projects":** <https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/about-insights-for-projects>
- **GitHub CLI manual — `gh project` / `gh issue`:** <https://cli.github.com/manual/>
