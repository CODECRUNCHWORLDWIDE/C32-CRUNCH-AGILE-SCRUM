# Exercise 3 — Set up built-in automation

**Goal:** Make the project from Exercise 2 maintain itself. Turn on the built-in workflows so new items land in Todo, closed items move to Done, and stale Done items archive — no code. Then prove each one fires.

**Estimated time:** 90 minutes.

## Prerequisites

- Exercise 2 done: a project with a `Status` field and issues on it.

## Steps

### 1. Open the Workflows page (5 min)

Open the project in the browser (`gh project view 5 --owner "@me" --web`), then **⋯ menu (top right) → Workflows**. You'll see a list of built-in automations, each with a toggle.

### 2. Item added → Status: Todo (10 min)

- Click **Item added to project**.
- Set the action: **Set** `Status` **to** `Todo`.
- Toggle **On**, **Save**.

**Test it:** create a new issue and add it to the project:

```bash
gh issue create --title "Automation smoke test" --body "temp" --label "type/chore"
gh project item-add 5 --owner "@me" --url <the new issue URL>
```

Refresh the board — the new card should appear in **Todo** without you setting it.

### 3. Item closed → Status: Done (15 min)

- Click **Item closed** → set `Status` to `Done` → **On** → **Save**.
- Also enable **Pull request merged** → `Status` = `Done` (so merging a PR that fixes an issue moves the card too).

**Test it:** close an issue three different ways and confirm each moves the card to Done:

```bash
# a) close directly
gh issue close <issue-number>

# b) close via a commit message on the default branch
git commit --allow-empty -m "Fix login bug\n\nFixes #<issue-number>"
git push
```

Each closed issue's card should land in **Done** automatically. This is the highest-value automation on the board: closing the issue *is* moving the card.

### 4. Auto-archive stale Done items (15 min)

- Click **Auto-archive items**.
- Filter: `is:closed updated:<@today-2w`
- Toggle **On**, **Save**.

This removes Done items untouched for two weeks so the board stays about current work. Archived items aren't deleted — find them under the project's **⋯ → Archived items** and restore if needed.

### 5. Auto-add new bugs (20 min)

- Click **Auto-add to project**.
- Choose the `crunchpay` repository.
- Filter: `is:issue is:open label:type/bug`
- Toggle **On**, **Save**.

**Test it:** file a bug and watch it appear on the board *without* manually adding it:

```bash
gh issue create --title "Auto-add test bug" --body "temp" --label "type/bug,priority/p2,area/ui"
```

Wait a few seconds, refresh the project. The bug should be on the board (in Todo, thanks to step 2). Non-bug issues should **not** auto-add — file a `type/chore` and confirm it stays off the board.

### 6. Document the automation (15 min)

In `AUTOMATION.md`, list each workflow you enabled, its trigger, and its effect — the way you'd brief a teammate inheriting the board.

## Expected result

- New items auto-land in Todo.
- Closing an issue (any way) moves its card to Done.
- Done items older than two weeks archive automatically.
- New `type/bug` issues auto-add to the board; other issues don't.
- The board now updates itself as work happens in the repo.

## Done when…

- [ ] **Item added → Todo** verified with a fresh item.
- [ ] **Item closed → Done** verified via `gh issue close` *and* a `Fixes #N` commit.
- [ ] **Auto-archive** enabled with a `is:closed updated:<@today-2w` filter.
- [ ] **Auto-add** adds `type/bug` issues and ignores non-bugs.
- [ ] `AUTOMATION.md` documents every enabled workflow.

## Stretch

- Enable **Item reopened → Status: In Progress** and test reopening a closed issue.
- Add a **Code changes requested → In Progress** workflow and trigger it with a PR review.
- Read the `actions/add-to-project` docs and sketch (don't build yet) a workflow file that would auto-add across *two* repos — you'll build it in Challenge 2.

## Submission

Commit `AUTOMATION.md` plus before/after screenshots of the board (showing a card that moved on its own) to `c32-week-07/exercise-03/`.
