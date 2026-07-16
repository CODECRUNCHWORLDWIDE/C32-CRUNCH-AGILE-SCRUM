# Week 7 — Resources

Free, public, no signup beyond a GitHub account. GitHub's own docs are the canonical source — the product moves fast, so trust the docs over any blog post.

## Required reading

- **About Projects** — the mental model (items + fields + views). Read this first:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects>
- **Quickstart for Projects** — build one end to end in ten minutes:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects>
- **Managing labels** — the metadata layer everything reads from:
  <https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels>
- **About milestones** — sprints vs. releases, due dates, progress:
  <https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones>

## Fields, views, and the query language

- **Understanding fields** — every field type and when to use it:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields>
- **Changing the layout of a view** — board, table, roadmap:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/changing-the-layout-of-a-view>
- **Filtering projects** — the query syntax (`iteration:@current`, `no:assignee`, `-status:Done`):
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/filtering-projects>

## Automation

- **Built-in automations** — the Workflows page, no code:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations>
- **`actions/add-to-project`** — the official Action for auto-adding items, with examples:
  <https://github.com/actions/add-to-project>
- **Using the API to manage Projects** — the GraphQL API (the only API for the new Projects):
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects>
- **Automating Projects using Actions** — patterns for Actions-driven automation:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/automating-projects-using-actions>

## Insights

- **About Insights for Projects** — current vs. historical charts, the burn-up:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/about-insights-for-projects>
- **Creating charts** — build a custom chart step by step:
  <https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/creating-charts>

## Command-line reference (keep open in a tab)

- **`gh project` manual** — every project subcommand:
  <https://cli.github.com/manual/gh_project>
- **`gh label` manual**:
  <https://cli.github.com/manual/gh_label>
- **`gh api` manual** — for milestones and GraphQL:
  <https://cli.github.com/manual/gh_api>
- **GitHub CLI overall manual**:
  <https://cli.github.com/manual/>

## Deeper / optional

- **GraphQL API explorer** — poke the Projects API interactively (login required):
  <https://docs.github.com/en/graphql/overview/explorer>
- **GitHub Skills — "Copilot"-free hands-on courses** (some cover Issues/Projects):
  <https://skills.github.com/>
- **A note on classic Projects being deprecated** — so you don't follow an old tutorial:
  <https://github.blog/changelog/2024-05-23-sunset-of-projects-classic/>

## Glossary

| Term | Definition |
|------|------------|
| **Label** | Repo-level tag on an issue/PR. Travels with the issue everywhere. Use for intrinsic attributes. |
| **Milestone** | Repo-level bucket with a due date + progress bar. Used as a sprint or a release. |
| **Project (new)** | A user/org-owned table of items with custom fields and many saved views. Not a board. |
| **Item** | A row in a project — an issue, PR, or draft. |
| **Field** | A column on a project. Types: text, number, date, single-select, iteration. |
| **View** | A saved lens on the items: a layout (board/table/roadmap) + filter + grouping. |
| **Iteration field** | A field of recurring, dated time-boxes — your sprints. |
| **Built-in workflow** | A no-code automation on the project (Item added/closed, auto-add, auto-archive). |
| **`actions/add-to-project`** | The official GitHub Action to auto-add items from a repo workflow. |
| **Burn-up** | A historical chart of total scope vs. completed work over time; makes scope creep visible. |
| **Classic Projects** | The deprecated board-only predecessor. Don't build new ones. |

---

*Broken link? Open an issue. GitHub reorganizes docs URLs occasionally — search the doc title if a link 404s.*
