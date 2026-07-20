# Lecture 3 — Automation, roadmaps, and insights

> **Duration:** ~1.5 hours. **Outcome:** You can turn on built-in workflows so the board maintains itself, extend automation with `actions/add-to-project` and the GraphQL API when the built-ins run out, read a roadmap layout driven by dates or iterations, and interpret the Insights charts — a status breakdown, a burn-up, and a custom chart.

## 1. Why automate the board

Every manual step on a board is a step someone forgets. If a human has to remember to add each new issue to the project, set its status to "Done" when it's closed, and archive it a week later, then on a busy day the board drifts out of sync with reality — and a board you can't trust is worse than no board, because people make decisions from it. Automation's job is to make the board **reflect reality without anyone maintaining it**. The rule of thumb: if a state change is mechanical and predictable ("issue closed → status Done"), a human should never do it by hand.

GitHub gives you three tiers of automation, and you should reach for them in order:

| Tier | Tool | Reach for it when… |
|------|------|-------------------|
| 1 | **Built-in workflows** | The trigger is one of the common lifecycle events (added, closed, merged, reopened). Zero code. |
| 2 | **`actions/add-to-project`** | You want to auto-add issues matching a label/query, driven by a GitHub Actions workflow. |
| 3 | **GraphQL API** (`gh api graphql`) | You need to set arbitrary fields, do bulk edits, or logic the built-ins can't express. |

Start at Tier 1. Most teams never need Tier 3.

## 2. Tier 1 — built-in workflows

Every project has a **Workflows** page: open the project → **⋯ menu** (top right) → **Workflows**. You get a list of pre-built automations, each with an on/off toggle and a little configuration. No YAML, no code. The ones that matter:

| Workflow | Trigger | Effect | Typical config |
|----------|---------|--------|----------------|
| **Item added to project** | An item is added | Set a field | Set `Status` = `Todo` |
| **Item reopened** | Issue/PR reopened | Set a field | Set `Status` = `In Progress` |
| **Item closed** | Issue/PR closed | Set a field | Set `Status` = `Done` |
| **Pull request merged** | PR merged | Set a field | Set `Status` = `Done` |
| **Code changes requested** | Review requests changes | Set a field | Set `Status` = `In Progress` |
| **Auto-add to project** | New issue/PR in a repo matches a filter | Add it to the project | Filter: `is:issue,is:open,label:type/bug` |
| **Auto-archive items** | Item matches a filter | Archive it | Filter: `is:closed updated:<@today-2w` |

The three you'll turn on first:

1. **Item added → Status: Todo.** Every new card lands in the right column automatically.
2. **Item closed → Status: Done** (and **PR merged → Status: Done**). Close an issue anywhere — from the CLI, from a commit message like `Fixes #40`, from the issue page — and its card slides to Done. This is the single highest-value automation: it means "closing the issue" and "moving the card" are the same action.
3. **Auto-archive items** with filter `is:closed updated:<@today-2w`. Done items older than two weeks leave the board so it stays about *current* work, without deleting anything (archived items are recoverable).

To turn one on: Workflows → click the workflow → toggle **On** → set the field value or filter → **Save**. That's the whole thing.

### Auto-add: the built-in that spans repos

**Auto-add to project** watches a repository and adds any new item matching a filter. Configure it with a filter that reuses your Lecture 1 label scheme:

```
is:issue is:open label:type/bug
```

Now every new bug filed in that repo appears on your board automatically, tagged and ready to triage. You can point the same project at multiple repos, each with its own auto-add filter. This is Tier 1 doing 80% of what most teams call "our triage automation."

## 3. Tier 2 — `actions/add-to-project`

When the built-in auto-add isn't flexible enough — you want to add items on a custom event, across a whole org, or with logic — use GitHub's official Action, `actions/add-to-project`, in a workflow file. This lives in the **repo** (`.github/workflows/`), not the project:

```yaml
# .github/workflows/add-to-project.yml
name: Add issues to project
on:
  issues:
    types: [opened, labeled]
jobs:
  add-to-project:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/add-to-project@v1.0.2
        with:
          project-url: https://github.com/users/YOU/projects/5
          github-token: ${{ secrets.ADD_TO_PROJECT_PAT }}
          labeled: type/bug, priority/p0
          label-operator: OR
```

Key points:

- `project-url` is your project's URL (user or org).
- `github-token` must be a **personal access token** (classic, with `repo` + `project` scopes, or a fine-grained token with project write) stored as a **repository secret** — the default `GITHUB_TOKEN` cannot write to Projects. Create the secret in the repo's **Settings → Secrets and variables → Actions**. Never paste a token into the YAML.
- `labeled` + `label-operator` filter which issues get added: here, anything labeled `type/bug` *or* `priority/p0`.

This runs on GitHub-hosted runners, free for public repos and within the generous free minutes for private ones.

## 4. Tier 3 — the GraphQL API (a taste)

The Projects API is **GraphQL only** — there is no REST endpoint for the new Projects. You'll rarely hand-write this, but you should recognize it, because it's how bulk edits and "set field to X" automations work under the hood. `gh api graphql` sends a query:

```bash
# Read the project's ID and its fields' IDs
gh api graphql -f query='
  query($owner: String!, $number: Int!) {
    user(login: $owner) {
      projectV2(number: $number) {
        id
        fields(first: 20) {
          nodes {
            ... on ProjectV2FieldCommon { id name }
          }
        }
      }
    }
  }' -F owner=YOU -F number=5
```

Mutations set a field on an item:

```bash
gh api graphql -f query='
  mutation($project: ID!, $item: ID!, $field: ID!, $value: String!) {
    updateProjectV2ItemFieldValue(input: {
      projectId: $project, itemId: $item, fieldId: $field,
      value: { singleSelectOptionId: $value }
    }) { projectV2Item { id } }
  }' -F project=<PID> -F item=<IID> -F field=<FID> -F value=<OPTID>
```

You don't need to memorize this. The takeaway: **anything the UI can do, GraphQL can do, so any automation is possible** — you're just choosing how much plumbing to write. Use the built-ins until you truly can't.

## 5. The roadmap layout

The **roadmap** is a third layout (alongside board and table) that plots items on a **timeline**. It's the view a product owner shows a stakeholder: what's happening this quarter, laid out left to right by date.

A roadmap needs **date information** to place bars on the timeline. You feed it one of two things:

- **Two date fields** — a `Start` and a `Target` date field — and each item draws a bar from start to target.
- **An iteration field** — each item's bar spans its sprint's dates.

To build one: new view → **Roadmap** layout → in the view's **⋯ → Settings** (or the date-field picker in the roadmap header), set the **Start date field** and **Target date field** (or choose your iteration field as the date source). Then:

- **Zoom** the timeline: month, quarter, or year (top-right of the roadmap).
- **Group** rows by a field (e.g., group by `area/*` or by Epic) to get swimlanes.
- **Markers**: overlay milestones/iterations as vertical lines so you can see sprint boundaries against the bars.

A roadmap is still just a *view* — the same items as your board and table, drawn on a calendar. Drag a bar to change its dates and the underlying date fields update. This is what you build in Challenge 1: a quarter of work, laid out and legible.

## 6. Insights: reading the charts

**Insights** (the 📈 icon on the project, or `Insights` in the project menu) turns your items into charts. There are two kinds:

| Chart kind | Reads from | Answers |
|------------|-----------|---------|
| **Current** | The items *right now* | "How many items per status / priority / assignee today?" |
| **Historical** | Snapshots over **time** | "Is our Done count climbing? Are we burning down?" |

Insights ships a default **"Burn up"** chart. A burn-up plots, over time, two lines: total scope (all items in the iteration) and completed work (items in Done). When the completed line rises to meet the total line, the sprint is finished. Unlike a burndown, a burn-up makes **scope creep visible** — if the "total" line jumps mid-sprint, someone added work. That's a conversation for the retro (Week 6).

### Build a custom chart

New chart → pick a type:

- **Column / bar** — count items grouped by a field. "Open issues by priority" (X = Priority, group by Status) shows your triage backlog shape at a glance.
- **Line (historical)** — a field's value over time. "Story points completed per week."
- **Stacked bar** — items by iteration, stacked by status — a per-sprint throughput picture.

Set the chart's **filter** (e.g., `iteration:@current`), its **X-axis** (a field), and its **grouping** (another field), then **Save**. Saved charts get their own URL you can drop into a README or share in the sprint review.

> **Free-tier note.** Historical charts (the time-series ones, including the burn-up trend) are a **Insights** feature. On free personal accounts you get current charts and a limited window of historical data; full historical Insights is richest on organization projects. Current charts and the burn-up are enough for this course — don't pay for anything.

## 7. Putting it together: a self-running board

Here's the whole automation stack on one board:

1. **Auto-add** pulls new `type/bug` issues onto the board (Tier 1).
2. **Item added → Status: Todo** files them in the right column (Tier 1).
3. Developers work; **PR merged → Status: Done** and **Item closed → Status: Done** move cards without anyone dragging (Tier 1).
4. **Auto-archive** clears Done items older than two weeks (Tier 1).
5. The **roadmap view** shows the quarter; the **board view** shows the sprint; the **Insights burn-up** shows progress.

```mermaid
flowchart LR
  A["New type/bug issue filed"] --> B["Auto-add to project"]
  B --> C["Status: Todo"]
  C --> D["Work happens"]
  D --> E["Issue closed or PR merged"]
  E --> F["Status: Done"]
  F --> G["Auto-archive after two weeks"]
```

*The chained built-in workflows that let a board maintain itself with no manual dragging.*

Nobody maintains this. That's the goal. You'll build exactly this in the mini-project.

## 8. Check yourself

- Name the three tiers of Projects automation and when to use each.
- Which single built-in workflow gives the most value, and what does it do?
- Why can't the default `GITHUB_TOKEN` power `actions/add-to-project`?
- What two things can feed the roadmap layout's timeline?
- What does a **burn-up** chart show that a milestone progress bar doesn't?
- Is the Projects API REST or GraphQL?

If you can answer all six, you're ready for the challenges and the mini-project.

## Further reading

- **Automating your project (built-in workflows)** — GitHub Docs: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations>
- **`actions/add-to-project`**: <https://github.com/actions/add-to-project>
- **Using the GraphQL API for Projects**: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects>
- **About Insights for Projects**: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/about-insights-for-projects>
- **The roadmap layout**: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/changing-the-layout-of-a-view>
