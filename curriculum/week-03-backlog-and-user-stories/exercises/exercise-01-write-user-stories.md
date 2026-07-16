# Exercise 1 — Write User Stories from a Feature Brief

**Goal:** Turn a messy, feature-shaped brief into a set of well-formed user stories. By the end, the `As a … I want … so that …` form is automatic and your "so that" clauses carry real value.

**Estimated time:** 40 minutes.

## The brief

You're on the team building **CrunchNotes**, a free note-taking app for students. A product manager drops this brief in Slack:

> "We need the notes feature done. Users should be able to make notes, obviously. They want folders to organize them. Search is a must — people have hundreds of notes. Oh, and sharing — a student should be able to send a note to a study buddy. Also it has to work offline because campus wifi is trash. And make it fast."

That's a pile of features, not stories. Your job is to turn it into stories.

## Step 1 — List the personas (5 min)

Before writing stories, name the people. This brief hints at more than one. In `solutions.md`, write 2–4 lightweight personas:

```
- <Name>, a <role> — wants <one goal>.
```

For example, a note-taker and a note-*receiver* (study buddy) are different personas with different needs. Naming them now will make your stories honest.

## Step 2 — Write one story per capability (20 min)

Extract every distinct capability from the brief and write each as a story:

```
As a <persona>,
I want <goal>,
so that <real value>.
```

Aim for **at least 7 stories**. The brief contains: making notes, organizing into folders, searching, sharing, offline support, and "fast" (a trap — see Step 3). Split anything that's obviously an epic (e.g., "folders" might be create-folder, move-note-into-folder, rename-folder).

**Rules:**
- No "As a user." Name the persona.
- Every "so that" must survive the "so what?" test. If your value clause just restates the want, rewrite it.
- State goals, not UI. "I want to find a note quickly" — not "I want a magnifying-glass icon."

## Step 3 — Handle the two traps (10 min)

Two items in the brief are traps. Address both in `solutions.md`:

1. **"Make it fast"** is not a story — it's a non-functional requirement, and as written it's not Testable. Either (a) rewrite it as a testable story with a measurable target, or (b) note that it belongs in the team's Definition of Done as a performance criterion. Explain your choice in one sentence.
2. **"Offline support"** is almost certainly an *epic* (it touches sync, conflict resolution, local storage). Write it as a single epic line and note that it needs splitting later — don't try to make it one story.

## Step 4 — Add value tags (5 min)

For each story, add a one-word guess at its value to help future ordering: `[core]`, `[nice-to-have]`, or `[risky]`. You're not ordering yet — just labeling. (You'll order in Challenge 1 and the mini-project.)

## Expected result

A `solutions.md` containing: 2–4 personas, at least 7 user stories in canonical form with honest value clauses, an explicit decision on the "fast" trap, an epic line for offline, and a value tag on each story.

## Done when…

- [ ] `solutions.md` has 2–4 named personas (none called "user").
- [ ] At least 7 stories in `As a … I want … so that …` form.
- [ ] Every "so that" passes the "so what?" test (no restated features).
- [ ] The "make it fast" trap is explicitly resolved (testable story *or* moved to DoD).
- [ ] "Offline" is captured as an epic, flagged for later splitting.
- [ ] Each story carries a value tag.

## Stretch

- Pick your two strongest stories and add 3 acceptance criteria each (rule-based is fine — you'll do Given/When/Then in Exercise 3 and Challenge 2).
- Identify any two stories that are *not* Independent and note the dependency in one line.

## Submission

Commit `solutions.md` to your portfolio under `c32-week-03/exercise-01/`.
