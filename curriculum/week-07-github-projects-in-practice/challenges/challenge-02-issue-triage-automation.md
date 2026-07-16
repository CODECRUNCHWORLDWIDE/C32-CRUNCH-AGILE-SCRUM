# Challenge 2 — Automate an issue-triage workflow

**Time:** ~90 minutes. **Difficulty:** Medium–Hard.

## Scenario

`crunchpay` is getting real users, and issues are pouring in from a bug-report template, from support, and from the team. Right now a human reads each one, labels it, prioritizes it, and drops it on the board. That human is the bottleneck, and on a busy day issues sit unsorted for hours. Your job: **automate triage** so that a new issue is routed as far as possible without anyone touching it, and a human only handles the genuinely ambiguous cases.

## Your task

Design and build an **end-to-end triage pipeline** for new issues, using any mix of the three automation tiers from Lecture 3 (built-in workflows, `actions/add-to-project`, GraphQL). "Triage" here means: get on the board, get a status, get a first-pass label/priority, and land in a queue a human can review.

## Constraints

- A **brand-new issue** must, with zero human action: appear on the project, get `Status: Todo`, and carry a `needs-triage` label.
- Issues matching an obvious rule should be **auto-sorted further**. Define at least **two** rules, e.g.:
  - Title or body contains "crash" / "500" / "cannot log in" → add `priority/p0` (or route to a "Needs attention" view).
  - Filed with the bug template / labeled `type/bug` → auto-add and land in a "Bug triage" view.
- There must be a **human review step**: a saved view ("Triage") that shows exactly the issues still carrying `needs-triage`, oldest first, so a person clears the queue.
- Removing `needs-triage` (the human's action) must **not** break anything downstream.
- The whole pipeline must be **documented** well enough that a teammate could rebuild it from your notes.

## Hints

<details>
<summary>What the built-ins can do for you</summary>

- **Auto-add to project** with filter `is:issue is:open` gets *every* new issue on the board.
- **Item added → Status: Todo** files it.
- You can't apply a *label* with the built-in workflows (they set project fields, not repo labels) — so `needs-triage` labeling is where you reach for Tier 2/3, or a default label in your issue template.
</details>

<details>
<summary>Applying labels automatically</summary>

Two clean options:
1. **Issue template default labels.** In `.github/ISSUE_TEMPLATE/bug.yml`, set `labels: [type/bug, needs-triage]`. Every issue from that template is pre-labeled — no code. This handles a huge fraction of triage for free.
2. **A GitHub Actions workflow.** On `issues: [opened]`, run a step that inspects the title/body and calls `gh issue edit "$NUMBER" --add-label ...`. Use `${{ github.event.issue.number }}` and a keyword check.
</details>

<details>
<summary>A keyword-routing Action sketch</summary>

```yaml
name: Triage new issues
on:
  issues:
    types: [opened]
jobs:
  triage:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - name: Escalate obvious P0s
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          BODY: ${{ github.event.issue.title }} ${{ github.event.issue.body }}
          NUM: ${{ github.event.issue.number }}
          REPO: ${{ github.repository }}
        run: |
          if echo "$BODY" | grep -Eiq 'crash|500|cannot log in|payment failed'; then
            gh issue edit "$NUM" --repo "$REPO" --add-label "priority/p0"
          fi
```

Note: labeling uses the default `GITHUB_TOKEN` (issues scope). *Adding to a Project*, however, needs a PAT with project scope — keep those two concerns separate.
</details>

<details>
<summary>The human step</summary>

Your "Triage" view is a table filtered `label:needs-triage`, sorted by created ascending. A person opens it, sets real priority/area, and removes `needs-triage`. Make sure nothing keys off `needs-triage` in a way that reverses their work (don't have an automation that re-adds it).
</details>

## How success is judged

- **Coverage:** what fraction of triage happens without a human? A great pipeline auto-handles the routine and surfaces only the ambiguous.
- **Correctness:** file test issues (a P0-keyword one, a plain one, a non-bug) and each lands where your rules say it should.
- **Safety:** the human's action (clearing `needs-triage`) sticks — no automation fights it.
- **Rebuildability:** your `TRIAGE.md` lets someone recreate the whole thing.

## Deliverable

- The working pipeline on your repo/project (templates, workflow file(s), enabled built-ins).
- `TRIAGE.md`: a diagram or numbered flow of what happens to a new issue, which tier does each step, and the two+ routing rules — plus evidence (screenshots/logs) of test issues routing correctly.

## Why this matters

Triage automation is where teams win back hours a week and where issues stop rotting unseen. It's also the clearest demonstration that you understand the three automation tiers and *when to use each* — the built-ins for lifecycle, Actions for logic, and a human only where judgment is actually required.
