# Lecture 1 — Issues, Labels, and Milestones: a scheme that scales

> **Duration:** ~1.5 hours. **Outcome:** You can design a label taxonomy that stays readable past 200 issues, and you can use milestones as both releases and sprints — with due dates, a progress bar, and a burndown you can actually read.

## 1. Why this matters before you touch a board

A GitHub Projects board is only ever as good as the issues feeding it. If your issues are unlabeled, unmilestoned mush, no view, filter, or automation can save you — you're just dragging cards around a prettier pile. Labels and milestones are the **metadata layer**. They are what every saved view, every automation rule, and every chart later in the week reads from. Get them right and Projects feels like magic. Get them wrong and you'll spend Week 8 wondering why nothing filters cleanly.

The failure mode is predictable. A repo starts with GitHub's eight default labels. Six months later it has forty: `bug`, `Bug`, `bugfix`, `urgent`, `URGENT`, `priority`, `high-priority`, `p1`, `needs-triage`, `frontend`, `front-end`, `ui`, `css`... Nobody knows which to use, so people stop labeling, and the metadata layer rots. The fix is not "more discipline." The fix is a **scheme** — a small, orthogonal set of axes that a newcomer can guess correctly on their first issue.

## 2. Issues are the atom

Everything on a Code Crunch board is an **issue** (or a pull request, which is an issue with code attached). An issue has, at minimum, a title and a body. On top of that it carries:

| Attribute | What it's for | Scope |
|-----------|---------------|-------|
| **Labels** | Categorize: type, priority, area, status-ish | Repo-level |
| **Milestone** | Group into a release or a sprint, with a due date | Repo-level |
| **Assignee(s)** | Who's doing it | Repo-level |
| **Project fields** | Status, Estimate, Iteration, custom fields | Project-level (Week 2 lecture) |

Note the split: **labels and milestones live on the repo**, so they travel with the issue everywhere. **Project fields** live on the project. This lecture is about the repo-level metadata; Lecture 2 is about the project layer. Both matter — a healthy issue has both.

Create one from the CLI to see the shape:

```bash
gh issue create \
  --title "Login button does nothing on Safari" \
  --body "Steps to reproduce: ...\nExpected: ...\nActual: ..." \
  --label "type/bug,priority/p1,area/auth" \
  --milestone "Sprint 12"
```

That single command sets type, priority, area, and sprint in one shot. That is only possible because the labels and the milestone *already exist* with predictable names. Designing those names is the job.

## 3. The three-axis label scheme

The core idea: labels answer **orthogonal questions**, and you should be able to apply exactly one label per axis without contradiction. Prefix each axis so the label list groups itself alphabetically and so filters are unambiguous.

| Axis | Prefix | Answers | Example values |
|------|--------|---------|----------------|
| **Type** | `type/` | What *kind* of work is this? | `type/bug`, `type/feature`, `type/chore`, `type/docs`, `type/spike` |
| **Priority** | `priority/` | How urgent? | `priority/p0`, `priority/p1`, `priority/p2`, `priority/p3` |
| **Area** | `area/` | Which part of the product? | `area/auth`, `area/billing`, `area/ui`, `area/api`, `area/infra` |

Three axes cover 90% of what teams need. A healthy issue has one label from each: `type/bug` + `priority/p1` + `area/auth`. That's readable at a glance and it filters perfectly.

```mermaid
flowchart TD
  A["A healthy issue"] --> B["type/bug"]
  A --> C["priority/p1"]
  A --> D["area/auth"]
  B --> E["Readable, filterable issue"]
  C --> E
  D --> E
```

*One label from each orthogonal axis combines into a single issue that filters cleanly.*

Beyond the three axes, keep a **small** set of meta/status labels for workflow signals that don't fit an axis:

| Label | Meaning |
|-------|---------|
| `needs-triage` | Not yet sorted — no priority/area set |
| `blocked` | Waiting on something external |
| `good-first-issue` | Newcomer-friendly (GitHub gives this one special UI) |
| `help-wanted` | Team is inviting outside contributors |
| `wontfix` | Decided against; closing without action |

That's it. Resist the urge to add a fourth axis or ten more meta labels. **If you can't name the axis a label belongs to, don't create the label.**

### Colors that carry meaning

Use color as a second channel, consistent within an axis. A convention that reads well:

| Group | Color family | Hex example |
|-------|-------------|-------------|
| `type/*` | Blue | `#2463EB` |
| `priority/p0` | Bright red (screams) | `#B60205` |
| `priority/p1` | Orange | `#D93F0B` |
| `priority/p2` | Yellow | `#FBCA04` |
| `priority/p3` | Grey | `#BFC9CA` |
| `area/*` | Green | `#0E8A16` |
| meta (`blocked`, `needs-triage`) | Purple | `#5319E7` |

Now a wall of issues is *scannable*: red dots are on fire, blue dots are types, green dots are areas. Color is doing work.

### Create the whole scheme from the CLI

Don't click 20 times in the web UI. Script it:

```bash
# Types (blue)
gh label create "type/bug"      --color 2463EB --description "A defect" --force
gh label create "type/feature"  --color 2463EB --description "New capability" --force
gh label create "type/chore"    --color 2463EB --description "Maintenance, no user-facing change" --force
gh label create "type/docs"     --color 2463EB --description "Documentation only" --force
gh label create "type/spike"    --color 2463EB --description "Time-boxed research" --force

# Priorities (red -> grey)
gh label create "priority/p0" --color B60205 --description "Drop everything" --force
gh label create "priority/p1" --color D93F0B --description "This sprint" --force
gh label create "priority/p2" --color FBCA04 --description "Soon" --force
gh label create "priority/p3" --color BFC9CA --description "Someday / nice to have" --force

# Areas (green) — tailor to your product
gh label create "area/auth"    --color 0E8A16 --description "Login, sessions, permissions" --force
gh label create "area/billing" --color 0E8A16 --description "Payments, invoices" --force
gh label create "area/ui"      --color 0E8A16 --description "Components, styling" --force
```

`--force` makes the command idempotent: run the script again and it updates instead of erroring. That means the script *is* your label documentation — commit it as `labels.sh` in the repo. List what you have with `gh label list --limit 100`.

### Prune the defaults

GitHub seeds every repo with `bug`, `documentation`, `duplicate`, `enhancement`, `good first issue`, `help wanted`, `invalid`, `question`, `wontfix`. Keep the ones that map to your scheme (rename `good first issue` → keep, `help wanted` → keep), delete the rest so nobody uses `bug` when your scheme says `type/bug`:

```bash
gh label delete "enhancement" --yes   # you use type/feature instead
gh label delete "invalid" --yes
gh label delete "question" --yes       # or keep if you triage questions
```

## 4. Milestones: two jobs, one feature

A **milestone** is a named bucket of issues with an optional **due date** and a built-in **progress bar** (closed vs. open). GitHub gives you one milestone feature, but teams use it for two different jobs. Know which you're doing.

| Use milestones as… | Named like | Due date? | Lifespan |
|--------------------|-----------|-----------|----------|
| **Sprints** | `Sprint 12`, `Sprint 13` | End of the sprint | 1–2 weeks, then closed |
| **Releases** | `v1.4`, `Q3 Launch` | Ship date | Until shipped |

For Scrum, the common pattern is **milestone = sprint**. Every issue you commit to in sprint planning gets the `Sprint 12` milestone. The progress bar becomes a live "how much of the sprint is done" gauge, and the due date is the sprint end. When the sprint closes, you close the milestone; anything unfinished moves to the next.

Some teams run *both* axes — a sprint milestone for the cadence and a release label (or a project field) for the release train. If you do, keep milestones for sprints and push release grouping into a Project single-select field (Lecture 2). Don't try to make one milestone mean two things.

### Create and manage milestones

There's no dedicated `gh milestone` subcommand, so use the REST API through `gh api`:

```bash
# Create a sprint milestone with a due date (ISO 8601, UTC)
gh api repos/:owner/:repo/milestones \
  -f title="Sprint 12" \
  -f state="open" \
  -f description="Sprint goal: ship password reset" \
  -f due_on="2026-07-31T23:59:59Z"

# List milestones and their progress
gh api repos/:owner/:repo/milestones --jq '.[] | "\(.title): \(.closed_issues)/\(.open_issues + .closed_issues) closed, due \(.due_on)"'
```

`:owner/:repo` is auto-filled by `gh` from the current repo. Assign an issue at creation with `--milestone "Sprint 12"`, or move one later:

```bash
gh issue edit 42 --milestone "Sprint 13"
```

### Reading the milestone as a burndown

Open the milestone in the browser (`Issues → Milestones`). You get:

- A **progress bar**: percent of issues closed. Coarse — it counts issues, not story points — but honest.
- **Open / closed counts**: your remaining scope.
- A **due date** with a "past due" warning when you blow it.

This is a poor-man's burndown, and for many teams it's enough. When you want a real points-based burn-up with a trend line, that's the Projects **Insights** charts in Lecture 3 — but they read from the *milestone and labels you set here*. Metadata first, charts later.

## 5. A worked example

You're the Scrum Master for a small product, `crunchpay`. Sprint 12's goal is "ship password reset." In planning you pull five issues. The setup, end to end:

```bash
# 1. The sprint milestone exists (created above): "Sprint 12", due 2026-07-31.

# 2. Label + milestone each committed issue:
gh issue edit 40 --add-label "type/feature,priority/p1,area/auth" --milestone "Sprint 12"
gh issue edit 41 --add-label "type/bug,priority/p0,area/auth"     --milestone "Sprint 12"
gh issue edit 42 --add-label "type/chore,priority/p2,area/infra"  --milestone "Sprint 12"

# 3. Sanity check what's in the sprint:
gh issue list --milestone "Sprint 12" --label "priority/p0"
```

Now anyone can answer "what's the most urgent auth work in this sprint?" with a single filter: `milestone:"Sprint 12" label:priority/p0 label:area/auth`. That query works in the web UI search bar, in `gh issue list`, and — as you'll see next lecture — as an auto-add rule and a saved Project view. **The scheme you designed is the API the rest of the week is built on.**

## 6. Anti-patterns to avoid

- **The 40-label swamp.** More labels ≠ more information. Orthogonal axes beat a long flat list every time.
- **Priority inflation.** If everything is `p0`, nothing is. Cap `p0` at "the site is down." Most work is `p2`.
- **Overlapping labels.** `bug` and `type/bug` both existing means people use both randomly. Pick one, delete the other.
- **Milestones that never close.** A "Backlog" milestone with 300 open issues is not a milestone; it's a graveyard. Milestones have due dates for a reason.
- **Labeling in the UI, one click at a time.** Script the scheme so it's reproducible and reviewable.

## 7. Check yourself

- Name the three label axes and give one example value for each.
- Why prefix labels with `type/`, `priority/`, `area/` instead of leaving them flat?
- What are the two different jobs teams use milestones for, and which suits a Scrum sprint?
- Which `gh` flag makes `gh label create` idempotent, and why does that matter?
- Where does a milestone's progress bar get its percentage from — issues or story points?
- Write the search query for "all open `p1` bugs in the auth area in Sprint 12."

If you can answer all six, move to Lecture 2 and put this metadata onto a real board.

## Further reading

- **Managing labels** — GitHub Docs: <https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels>
- **About milestones** — GitHub Docs: <https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones>
- **`gh label` manual**: <https://cli.github.com/manual/gh_label>
