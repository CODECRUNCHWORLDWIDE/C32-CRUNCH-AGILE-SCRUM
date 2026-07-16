# Exercise 3 — Split an Oversized Story Three Ways

**Goal:** Take one epic and split it *three different ways* — by workflow, by data/operations, and by effort/simple-first — then judge which split you'd actually use. By the end you can look at any too-big story and see the seams.

**Estimated time:** 45 minutes.

## The oversized story

```
Epic: As a member I want to manage my profile on CrunchConnect
      (a student-club networking site), so that others can find and contact me.

Rough scope the PM listed:
  - Edit name, bio, photo, and links (GitHub, LinkedIn, personal site).
  - Set which fields are public vs. members-only vs. private.
  - Upload and crop a profile photo.
  - Add skills/tags so people can find you by skill.
  - See who viewed your profile.
  - Get notified when someone messages you.
```

This is an epic — it won't fit a sprint, it bundles several ideas, and it's hard to estimate. You'll split it three ways.

## Split 1 — By workflow steps (10 min)

Treat the profile as a *sequence a member walks through* and slice off each step. Write 4–6 stories, each a step, ordered so the first is a usable skeleton.

Write them in `solutions.md` as a numbered list of story titles (full `As a…` form for at least the first two). Example starter:

```
1. As a member I want to edit my name and bio so I have a basic profile.   [ship first — skeleton]
2. As a member I want to add my links so people can reach me elsewhere.
3. ...
```

## Split 2 — By data / operations (10 min)

Now split the *same epic* along its **data types or operations**. Options: split by *field type* (text fields vs. photo vs. tags vs. privacy settings), or by *CRUD* on the profile (create, read/view, update, delete), or by *privacy level* (public fields first, then members-only, then private). Pick one axis and produce 4–6 stories.

State which axis you chose in one line, then list the stories.

## Split 3 — By effort / simple-first (10 min)

Split the same epic by building the **simplest valuable version first** and peeling the expensive parts into later stories. The photo feature is the obvious candidate — "upload a photo" is cheap; "upload *and crop* with a nice UI" is expensive. So is "skills/tags": exact-match tags are cheap, autocomplete + suggestions are expensive.

Produce 4–6 stories ordered by value-per-effort, cheapest-useful first.

## Step 4 — Judge and choose (15 min)

Now the real skill. In `solutions.md`, answer:

1. **Which split would you actually use, and why?** (Often it's a *blend* — e.g., workflow for the overall shape, effort-split within the photo story. Say so.)
2. **Run your chosen slices through INVEST.** For your top three stories, confirm each is still **Valuable** and **Small**. If any slice delivers nothing a user can see, you sliced horizontally — fix it.
3. **Which one story would you ship first if you could only ship one?** Defend it in two sentences.
4. **Which two items from the PM's scope are lowest value / could be cut entirely?** (Hint: "see who viewed your profile" and "message notifications" may not belong in a *profile* epic at all.)

## Expected result

A `solutions.md` with three complete splits of the same epic (by workflow, by data, by effort), plus a reasoned choice of which to use, an INVEST check on the top slices, and a first-ship pick.

## Done when…

- [ ] Three distinct splits of the same epic, each 4–6 stories.
- [ ] Split 2 names its chosen axis explicitly.
- [ ] Split 3 orders stories cheapest-useful-first.
- [ ] A reasoned choice of which split (or blend) you'd use.
- [ ] Top three chosen slices confirmed Valuable + Small.
- [ ] A defended "ship this first" pick and two "could cut" items.

## Stretch

- Add Given/When/Then acceptance criteria (happy path + one edge) to your "ship first" story.
- Find a *fourth* way to split this epic (by persona? by business rule?) and add it.

## Submission

Commit `solutions.md` to your portfolio under `c32-week-03/exercise-03/`.
