# Exercise 2 — Build multiple Project views

**Goal:** Create one project over the `crunchpay` issues from Exercise 1, add the custom fields Scrum needs, and build **three saved views** — a sprint board, a triage table, and a roadmap — that answer three different questions from the same data.

**Estimated time:** 90 minutes.

## Prerequisites

- Exercise 1 done: labels, milestones, and 5+ tagged issues exist.
- Project scope granted: `gh auth refresh -s project` if you haven't.

## Steps

### 1. Create the project and add items (15 min)

```bash
gh project create --owner "@me" --title "CrunchPay Delivery"
gh project list --owner "@me"          # note the NUMBER (say, 5)

# Pull every open issue from the repo onto the board:
for url in $(gh issue list --repo "$(gh repo view --json nameWithOwner --jq .nameWithOwner)" \
              --state open --limit 100 --json url --jq '.[].url'); do
  gh project item-add 5 --owner "@me" --url "$url"
done

gh project item-list 5 --owner "@me"   # confirm they're on the board
```

### 2. Add custom fields (20 min)

Add a `Priority` single-select from the CLI, then add `Estimate` (number) and `Sprint` (iteration) in the web UI (`gh project view 5 --owner "@me" --web`):

```bash
gh project field-create 5 --owner "@me" \
  --name "Priority" --data-type SINGLE_SELECT \
  --single-select-options "P0,P1,P2,P3"

gh project field-create 5 --owner "@me" \
  --name "Estimate" --data-type NUMBER

gh project field-list 5 --owner "@me"
```

In the UI: **Settings → + New field → Iteration**, name it `Sprint`, start it on a Monday, duration **2 weeks**. GitHub generates Sprint 1, Sprint 2, … Confirm the `Status` field already exists (Todo / In Progress / Done).

### 3. Fill in the fields (15 min)

Open the **table view** (it's a spreadsheet). For each item, click cells to set `Status`, `Priority`, `Estimate` (story points, e.g. 1/2/3/5/8), and `Sprint` (put a few in the current iteration). Do this by hand in the table — it's faster than the CLI for one-offs.

### 4. Build three views (35 min)

Use the **+** tab to add each view. Name each one.

**View A — "Sprint board"**
- Layout: **Board**
- Group by: **Status**
- Filter: `iteration:@current`
- Result: Todo / In Progress / Done columns showing only this sprint's work.

**View B — "Triage"**
- Layout: **Table**
- Filter: `no:priority` (or `-has:priority` depending on your items)
- Sort: **Created**, ascending (oldest first)
- Result: the pile of un-prioritized work, oldest at the top.

**View C — "Roadmap"**
- Layout: **Roadmap**
- Date source: your `Sprint` iteration field (or add `Start`/`Target` date fields and use those)
- Zoom: **Quarter**
- Group by: `area` label (swimlanes per product area)
- Result: bars on a timeline, one lane per area.

### 5. Prove they're one dataset (5 min)

On **View A (board)**, drag a card from Todo to In Progress. Switch to **View B (table)** — the same item now shows `In Progress`. That's the whole point: one dataset, many lenses.

## Expected result

- A project with `Status`, `Priority`, `Estimate`, and a `Sprint` iteration field.
- All Exercise 1 issues on the board with fields filled in.
- Three named saved views: a board filtered to the current sprint, a triage table sorted oldest-first, and a quarter roadmap grouped by area.
- Editing an item in one view is visible in the others.

## Done when…

- [ ] The project exists and holds all your open issues.
- [ ] Four+ fields exist including an **iteration** field named `Sprint`.
- [ ] "Sprint board" shows only `iteration:@current`, grouped by Status.
- [ ] "Triage" is a table filtered to items with no priority, sorted oldest-first.
- [ ] "Roadmap" plots items on a timeline zoomed to quarter, in area swimlanes.
- [ ] A change made in one view is reflected in another.

## Stretch

- Add a **"My work"** view: table, filter `assignee:@me is:open`.
- Add a **"Bugs"** view grouped by Priority: filter `label:type/bug -status:Done`.
- Group the board by `Priority` instead of `Status` and note how the columns change.

## Submission

Screenshot each of the three views and commit them plus a `VIEWS.md` (what question each view answers) to `c32-week-07/exercise-02/`.
