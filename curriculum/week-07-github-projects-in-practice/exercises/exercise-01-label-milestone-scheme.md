# Exercise 1 — Design a label + milestone scheme

**Goal:** Turn Lecture 1 into a real, scripted metadata layer on a repo you own. By the end you have a `labels.sh` you can re-run anywhere, two sprint milestones, and a handful of issues correctly tagged.

**Estimated time:** 60 minutes.

## Scenario

You're setting up process on `crunchpay`, a small payments app. It has three product areas — **auth**, **billing**, and **ui** — and the team runs two-week sprints. You need a label taxonomy and the first two sprint milestones, created reproducibly (not by clicking).

## Setup

```bash
# Use your Week 5 repo, or make a fresh one:
gh repo create crunchpay --public --clone
cd crunchpay
gh auth status          # confirm you're logged in
```

## Steps

### 1. Prune the default labels (5 min)

List what GitHub seeded, then delete the ones that clash with the scheme you're about to build:

```bash
gh label list
gh label delete "enhancement" --yes
gh label delete "invalid" --yes
gh label delete "duplicate" --yes
```

Keep `good first issue` and `help wanted` — they get special GitHub UI.

### 2. Write `labels.sh` (20 min)

Create a script that defines the **three-axis scheme** from Lecture 1: `type/*` (blue), `priority/*` (red→grey), `area/*` (green), plus two or three meta labels. Use `--force` so it's idempotent. Minimum contents:

- 4+ `type/` labels
- 4 `priority/` labels (`p0`–`p3`) with distinct colors
- 3 `area/` labels matching the product (`auth`, `billing`, `ui`)
- `needs-triage` and `blocked`

```bash
#!/usr/bin/env bash
set -euo pipefail
gh label create "type/bug"     --color 2463EB --description "A defect" --force
gh label create "type/feature" --color 2463EB --description "New capability" --force
# ... fill in the rest per Lecture 1 ...
gh label create "priority/p0"  --color B60205 --description "Drop everything" --force
# ...
gh label create "area/auth"    --color 0E8A16 --description "Login, sessions" --force
# ...
gh label create "needs-triage" --color 5319E7 --description "Not yet sorted" --force
```

Run it and confirm:

```bash
bash labels.sh
gh label list --limit 100
```

### 3. Create two sprint milestones (15 min)

Using `gh api`, create `Sprint 12` and `Sprint 13` with due dates two weeks apart:

```bash
gh api repos/:owner/:repo/milestones \
  -f title="Sprint 12" -f state="open" \
  -f description="Sprint goal: ship password reset" \
  -f due_on="2026-07-31T23:59:59Z"

gh api repos/:owner/:repo/milestones \
  -f title="Sprint 13" -f state="open" \
  -f due_on="2026-08-14T23:59:59Z"
```

Verify:

```bash
gh api repos/:owner/:repo/milestones \
  --jq '.[] | "\(.title) — due \(.due_on)"'
```

### 4. Tag five issues (20 min)

Create (or reuse) five issues and give each **one label per axis** plus a milestone:

```bash
gh issue create --title "Password reset flow" \
  --body "As a user I want to reset my password." \
  --label "type/feature,priority/p1,area/auth" --milestone "Sprint 12"

gh issue create --title "Card charge fails on retry" \
  --body "Repro: ..." \
  --label "type/bug,priority/p0,area/billing" --milestone "Sprint 12"
# ...three more...
```

Then prove the scheme works with a filter query:

```bash
gh issue list --milestone "Sprint 12" --label "priority/p0"
gh issue list --label "area/auth" --state open
```

## Expected result

- A committed `labels.sh` that recreates the whole scheme in one run.
- `gh label list` shows a clean, prefixed, color-coded taxonomy — no leftover clashing defaults.
- Two open sprint milestones with due dates.
- Five issues, each with exactly one `type/`, one `priority/`, one `area/`, and a milestone.
- Filter queries return the right subsets.

## Done when…

- [ ] `labels.sh` exists, is idempotent (`--force`), and re-running it changes nothing.
- [ ] Every label belongs to one of the three axes or the meta set — no orphans.
- [ ] `Sprint 12` and `Sprint 13` exist with due dates two weeks apart.
- [ ] Each of your five issues has one label per axis + a milestone.
- [ ] `gh issue list --milestone "Sprint 12" --label "priority/p0"` returns the expected issue(s).

## Stretch

- Add a `area/api` and `area/infra` label and reclassify one issue.
- Write a one-liner that reports, per milestone, how many issues are `priority/p0`.
- Add a `CONTRIBUTING.md` section documenting the label scheme so contributors guess right.

## Submission

Commit `labels.sh` and a short `LABELS.md` explaining the scheme to your portfolio under `c32-week-07/exercise-01/`.
