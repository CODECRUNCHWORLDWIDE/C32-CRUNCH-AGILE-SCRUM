# Exercise 3 — Build a GitHub Projects Sprint Board

**Goal:** Stand up a real GitHub Projects board for one sprint: real issues, flow-shaped columns, an estimate field, an iteration, a WIP limit, and a pinned Sprint Goal. You'll reuse this board in the mini-project — don't delete it.

**Estimated time:** ~90 minutes. **You need:** a free GitHub account, a throwaway repo, and (optionally) the `gh` CLI.

## Setup

```bash
# Once: install and authenticate the GitHub CLI
gh auth login

# Create a throwaway repo to hang issues on
gh repo create notes-app-sprint --public --clone
cd notes-app-sprint
```

Use the Sprint Goal and Core items you produced in **Exercise 1** (or the sample if you'd rather). Example goal:

> *So that a user can capture and manage notes without losing work, this sprint we deliver create/edit/delete with reliable autosave.*

## Steps

### 1. Create the issues (5 of them)

One issue per Core item. Give each a real body with acceptance criteria.

```bash
gh issue create --title "User can create a note" \
  --body "As a user, I want to create a note.

**AC**
- [ ] A new note appears in the list
- [ ] The note is persisted" \
  --label "feature"

# repeat for: edit a note, delete a note, autosave every few seconds, fix long-note overflow
```

### 2. Create the project

```bash
gh project create --owner "@me" --title "Notes App — Sprint 1 Board"
gh project list --owner "@me"     # note the project NUMBER
```

### 3. Add the issues to the board

```bash
# For each issue URL (get them with: gh issue list --json url -q '.[].url')
gh project item-add <NUMBER> --owner "@me" --url <ISSUE_URL>
```

### 4. Shape the columns (web UI)

Open the project in the browser → edit the **Status** field so its options are, in order:
`Sprint Backlog`, `In Progress`, `In Review`, `Done`. Switch the view layout to **Board**, grouped by **Status**. All five issues start in **Sprint Backlog**.

### 5. Add an Estimate field and an Iteration

- **Settings → + New field → Number**, name it `Estimate`. Fill in each issue's story points.
- **Settings → + New field → Iteration**, duration 2 weeks. Assign all five issues to the current iteration ("Sprint 1").

### 6. Set a WIP limit

On the Board view, set a **column limit** on **In Progress** equal to your (imagined) team size — say `3`. Drag two issues into In Progress and confirm the column shows its count; drag a fourth in and confirm it flags the limit.

### 7. Pin the Sprint Goal

Put the Sprint Goal where the team sees it: the project's **README/description** (Settings → short description), or as a text note at the top of the Board view. It must be visible without clicking into anything.

## Expected result

A live GitHub Projects board where:

- 5 issues exist, each with acceptance criteria and an estimate.
- Columns are `Sprint Backlog → In Progress → In Review → Done`.
- An Iteration groups them into "Sprint 1."
- "In Progress" has a WIP limit that visibly flags when exceeded.
- The Sprint Goal is pinned and readable at a glance.

Capture a screenshot of the board as `board.png`.

## Done when…

- [ ] `board.png` shows five issues, four flow columns, and the pinned goal.
- [ ] Each issue is a real GitHub Issue (has a URL and acceptance criteria), not a draft card.
- [ ] The Estimate field is filled for every issue.
- [ ] The Iteration field assigns all issues to one sprint.
- [ ] Exceeding the In Progress WIP limit produces a visible flag.
- [ ] A person who has never seen your project could read the goal and the board state in under a minute.

## Stretch

- Add a second **saved view**: a **Table** grouped by Status, sorted by Estimate. Same data, different lens — see Lecture 3, Section 1.
- Open **Insights** and build a chart of summed `Estimate` over time for this iteration. That's your burndown source.
- Add a `blocked` label and a rule for yourself: any issue that sits untouched two standups gets it.

## Submission

Commit `board.png` and the board URL (in a `board.md`) to your portfolio under `c32-week-05/exercise-03/`.
