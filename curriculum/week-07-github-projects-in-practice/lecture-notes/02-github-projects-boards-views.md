# Lecture 2 — GitHub Projects: boards, tables, custom fields, and saved views

> **Duration:** ~1.5 hours. **Outcome:** You understand that the new Projects is a database, not a board. You can create a project, add custom fields (single-select, iteration, number, date), and build multiple saved views — a board, a table, and a filtered slice — over the same items.

## 1. The mental model: Projects is a spreadsheet with superpowers

Here is the single idea that makes Projects click: **a project is a table of items, and a board is just one way to look at that table.** If you've used Airtable or Notion databases, you already have the model. If you've only used a Trello-style board, you need to unlearn something: the cards are not the truth. The *rows* are the truth. The board, the table, and the roadmap are all **views** — different lenses on the same rows. Change an item in one view and it changes in all of them, because there is only one underlying dataset.

```mermaid
flowchart TD
  Items["Project items - the rows"] --> Board["Board view"]
  Items --> Table["Table view"]
  Items --> Roadmap["Roadmap view"]
  Board -.-> Items
  Table -.-> Items
  Roadmap -.-> Items
```

*Board, table, and roadmap are three lenses on the same underlying rows; an edit in any view updates them all.*

This is why the current product is called "the new Projects" (internally, Projects v2). The old **classic Projects** was a literal board — columns of cards, and that was all it was. It's deprecated: you can't create new classic projects, and GitHub is sunsetting the ones that remain. Everything in this course uses the new Projects. If a tutorial tells you to "add a column to your project board," it's describing the classic product; ignore it.

| | Classic Projects (deprecated) | The new Projects |
|---|---|---|
| Core object | A board of columns | A table of items with fields |
| Views | One board | Board, table, roadmap — many saved views |
| Custom fields | No | Yes: text, number, date, single-select, iteration |
| Automation | Basic | Built-in workflows + Actions + GraphQL |
| Scope | Repo or org | User or org, spanning many repos |
| Status | Being retired | The one you use |

Two more facts that trip people up:

- A project can hold items from **many repositories** (and even draft items that aren't issues yet). It lives on a **user** (`@me`) or an **organization**, not on a single repo.
- **Fields** on a project are separate from **labels/milestones** on the issue (Lecture 1). An issue's `priority/p1` label and the project's `Priority` single-select field are two different things. You'll often mirror one to the other, but they're stored in different places. More on when to use which below.

## 2. Create a project

From the CLI (you may need to grant the `project` scope once: `gh auth refresh -s project`):

```bash
# Create a user-owned project
gh project create --owner "@me" --title "CrunchPay Delivery"

# List your projects to get its number
gh project list --owner "@me"

# View it (NUMBER from the list above)
gh project view 5 --owner "@me" --web   # opens in the browser
```

Every project has a **number** (per owner) and a global **ID** (used by the GraphQL API). The number is what `gh project` commands take; the ID is what automation needs. Get the ID when you need it:

```bash
gh project view 5 --owner "@me" --format json --jq '.id'
```

You can also create a project in the web UI: your profile (or org) → **Projects** → **New project** → pick a template (Board, Table, Roadmap) or start blank. The template only sets the *first* view; you'll add the others yourself.

## 3. Add items

Items are issues, pull requests, or **draft items** (quick notes that don't exist as issues yet — useful for capturing ideas in planning before they're real work).

```bash
# Add an existing issue or PR by URL
gh project item-add 5 --owner "@me" --url https://github.com/you/crunchpay/issues/40

# Add a draft item (title only, no repo)
gh project item-create 5 --owner "@me" --title "Investigate SSO" --body "Spike, ~1 day"

# List what's on the board
gh project item-list 5 --owner "@me"
```

A draft item can be **converted to a real issue** later from the item's menu in the UI — handy when a planning idea graduates into committed work.

## 4. Custom fields: the real power

Out of the box a project has a **Status** single-select field (`Todo`, `In Progress`, `Done`) and the built-in `Title`, `Assignees`, `Labels`, `Milestone`, `Repository`, `Reviewers`, `Linked pull requests`. You add your own. Field type is a decision — pick the one that matches the *question you'll ask of it*:

| Field type | Use it for | Example | Why this type |
|------------|-----------|---------|---------------|
| **Text** | Free notes | "Blocked reason" | No fixed options |
| **Number** | Estimates, counts | `Estimate` (story points) | You'll sum / chart it |
| **Date** | Deadlines, target dates | `Target ship` | Feeds the roadmap layout |
| **Single-select** | Fixed categories | `Priority`: P0/P1/P2, `Status` | You'll group / filter by it |
| **Iteration** | Sprints / time-boxes | `Sprint` | Recurring cadence, feeds roadmap + charts |

The two that matter most for Scrum:

### Single-select

Fixed, colored options — exactly like a label axis, but stored on the project and usable for grouping a board's columns. `Status` is a single-select. Add a `Priority`:

```bash
gh project field-create 5 --owner "@me" \
  --name "Priority" \
  --data-type SINGLE_SELECT \
  --single-select-options "P0,P1,P2,P3"
```

### Iteration

The killer field for Scrum. An **iteration field** defines recurring, dated time-boxes — your sprints. Set a start date and a duration (say, two weeks) and GitHub generates `Sprint 1`, `Sprint 2`, … each with real dates. Assign an item to an iteration and it knows *when* it's scheduled, which powers the roadmap layout and the burn-up chart. Iteration fields are created in the UI (Project → **Settings** → **+ New field** → **Iteration**) because they need the date-range picker; you set the cadence once and GitHub rolls it forward automatically, including a "current iteration" that advances on its own.

> **Label vs. field — when to use which.** Use a **label** when the attribute belongs to the *issue itself* and should travel with it everywhere (a bug is a bug in every project and in the repo's issue list). Use a **project field** when the attribute is about *this project's plan* — Status, Estimate, Iteration, Target ship. Rule of thumb: intrinsic to the work → label; about scheduling/planning the work → field. Many teams mirror `priority/*` labels into a `Priority` field so they can group the board by it; that's fine, just decide which is the source of truth (usually the label) and keep them in sync with automation (Lecture 3).

List the fields you've got:

```bash
gh project field-list 5 --owner "@me"
```

Set a field on an item (this needs IDs, which is the CLI's rough edge — the UI is far easier for one-offs, the CLI for bulk):

```bash
gh project item-edit \
  --id <ITEM_ID> \
  --project-id <PROJECT_ID> \
  --field-id <FIELD_ID> \
  --single-select-option-id <OPTION_ID>
```

For everyday work, set fields by clicking in the **table view** — it's a spreadsheet; you type or pick in a cell. Reserve the CLI/GraphQL for automation and bulk edits.

## 5. Views: board, table, and slices

A fresh project shows one view. Add more with the **+** tab at the top of the project. Each view has three independent settings you tune: **layout**, **filter**, and **grouping/sorting**. Save it and it sticks around as its own tab with its own name.

### The table view

The default power-user view. It's a literal spreadsheet: one row per item, one column per field. Use it to **bulk-edit** (set Status, Estimate, Iteration on ten rows fast), to **triage** (sort by created date, filter `no:priority`), and to see everything at once. Group by any field to get subtotals:

- **Group by** `Status` → sections per status, with counts.
- **Sort by** `Priority` then `Estimate`.
- **Filter** with the query bar (next section).

### The board view

Kanban. Columns come from **grouping by a single-select field** — usually `Status`, but you can group a board by `Priority`, `Assignee`, or `Iteration` too. Drag a card between columns and it updates the underlying field. This is the sprint board you ran in Week 5, except now it's one view among several, and dragging a card to `Done` can *trigger automation* (Lecture 3).

To build a sprint board: new view → **Board** layout → group by `Status` → filter to the current iteration (`iteration:@current`). Now the board shows only this sprint's work, in Todo / In Progress / Done columns.

### Saved slices with the filter query

Every view has a filter written in the project's query syntax — the same language as issue search, extended for fields:

| Query | Shows |
|-------|-------|
| `is:open` | Open items only |
| `status:"In Progress"` | Items whose Status field is In Progress |
| `priority:P0,P1` | High priority (comma = OR) |
| `iteration:@current` | The current sprint |
| `iteration:@next` | Next sprint |
| `no:assignee` | Unassigned — great for triage |
| `label:type/bug -status:Done` | Open bugs still in flight (`-` negates) |
| `assignee:@me is:open` | My open work |

Save several views off these:

- **"Sprint board"** — Board, group by Status, filter `iteration:@current`.
- **"Triage"** — Table, filter `no:priority`, sorted by created (oldest first).
- **"My work"** — Table, filter `assignee:@me is:open`.
- **"Bugs"** — Table, filter `label:type/bug -status:Done`, grouped by Priority.

All four read the same rows. Edit an item's status in "Triage" and it moves on "Sprint board" instantly. That is the whole point: **one dataset, many questions.**

## 6. A worked flow

You inherited a repo of unsorted issues. Standing up a working project takes minutes:

```bash
gh project create --owner "@me" --title "CrunchPay Delivery"          # -> project 5
gh project field-create 5 --owner "@me" --name "Priority" \
  --data-type SINGLE_SELECT --single-select-options "P0,P1,P2,P3"
# (Add an "Estimate" NUMBER field and a "Sprint" ITERATION field in the UI.)

# Pull every open issue from the repo onto the board:
for url in $(gh issue list --repo you/crunchpay --state open --limit 100 --json url --jq '.[].url'); do
  gh project item-add 5 --owner "@me" --url "$url"
done
```

Then in the UI: open the **table view**, bulk-set Status and Priority; add a **board view** grouped by Status filtered to `iteration:@current`; add a **Triage view** filtered `no:priority`. You now have a real, multi-view board — and next lecture we make it maintain itself.

## 7. Check yourself

- In one sentence: what is the relationship between a project, its items, and its views?
- Why is classic Projects the wrong thing to learn in 2026?
- Name the five custom field types and give a Scrum use for each.
- What does grouping a board view by `Status` actually do to the columns?
- Write the filter query for "my open bugs that aren't done yet."
- When should an attribute be a repo **label** vs. a project **field**?

If you can answer all six, move to Lecture 3 and automate the thing.

## Further reading

- **About Projects** — GitHub Docs: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects>
- **Custom fields** — GitHub Docs: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields>
- **Filtering projects** (query syntax): <https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/filtering-projects>
- **`gh project` manual**: <https://cli.github.com/manual/gh_project>
