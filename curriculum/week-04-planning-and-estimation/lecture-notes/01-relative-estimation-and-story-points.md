# Lecture 1 — Why hours lie, and the case for story points

> **Duration:** ~2 hours. **Outcome:** You can explain, without hand-waving, three reasons hour-based estimates fail systematically, define a story point as a blend of effort/complexity/uncertainty, and argue why comparing stories beats predicting durations.

## 1. The question every team gets wrong

Sooner or later a stakeholder points at a backlog item and asks: *"How long will that take?"* It's a fair question. The instinct is to answer in time — "about two days" — and that instinct is exactly the problem.

Watch what happens to that sentence over the next 48 hours:

1. The developer *thinks* "two days" meaning "if nothing goes wrong and I do nothing else."
2. The manager *hears* "two days" meaning "done Thursday, I can promise the client."
3. The estimate becomes a **commitment** nobody agreed to make.
4. Something goes wrong (it always does), the item takes four days, and now the developer is "late" against a number they invented in ten seconds.

Nobody lied. The estimate was honest. But time-based estimates are read as promises, and they are built on a prediction humans are demonstrably bad at making. This lecture is about *why* they fail and what to do instead.

```mermaid
flowchart TD
  A["Developer thinks two days if nothing goes wrong"] --> B["Manager hears two days done Thursday"]
  B --> C["Estimate becomes a commitment nobody agreed to"]
  C --> D["Something goes wrong, item takes four days"]
  D --> E["Developer is late against a number they invented"]
```
*How an honest duration guess quietly turns into a broken promise.*

## 2. Three reasons hour estimates fail systematically

These aren't "your team is bad at estimating" problems. They are structural. Even excellent engineers hit all three.

### 2.1 The planning fallacy

People predict task durations that are systematically **too optimistic**, even when they *know* similar tasks took longer in the past. The classic finding (Kahneman & Tversky, and a large body of work since) is that we estimate the *best-case* path — the one where every step goes right — and quietly ignore the base rate of things that go wrong. Ask someone how long a task will take and they imagine doing it; they don't imagine the merge conflict, the flaky test, the dependency that needs upgrading, or the meeting that eats Tuesday.

### 2.2 Estimates are point values pretending to certainty

"Two days" is a single number. But the honest answer is a **distribution**: maybe 1 day, probably 2, occasionally 6 if the API is undocumented. When you collapse that distribution to one number, you throw away the uncertainty — and the uncertainty is the useful part. Worse, work durations are *right-skewed*: they can't take less than some minimum, but they can blow up arbitrarily on the high side. Averaging point estimates across a plan (the "flaw of averages") produces a schedule that is optimistic more often than not.

### 2.3 Hours don't transfer between people

Your "3 hours" is the senior engineer's "1 hour" and the new hire's "all day." An hour estimate is secretly *"hours for the specific person estimating"* — so it can't be pooled across a team, and it becomes stale the moment someone else picks up the ticket. Relative size, by contrast, is a property of the *work*, not the worker.

| Failure mode | What it does to your plan |
|--------------|---------------------------|
| Planning fallacy | Every estimate skews low; the whole schedule slips |
| Point-value illusion | Uncertainty is hidden, so risk is invisible until it hits |
| Person-dependence | Estimates can't be shared, reused, or averaged honestly |

## 3. The move: estimate *size*, not *time*

Here is the key reframe. Humans are bad at absolute prediction ("how many minutes?") but surprisingly good at **relative comparison** ("is this bigger or smaller than that?").

You can't reliably say how many grams a rock weighs by looking at it. But hand someone two rocks and they'll tell you which is heavier every time. Estimation works the same way. Instead of predicting a duration, we compare each story to other stories and ask: *is this bigger, smaller, or about the same?*

That comparison is stable across people (a big story looks big to everyone), stable across time (it doesn't go stale when someone gets faster), and — critically — it's honest about being *approximate*. We then let real throughput data convert size into time, which is the job of velocity (Lecture 3).

## 4. What a story point actually is

A **story point** is an abstract unit of *size* assigned to a backlog item. It is deliberately **not** hours. A point blends three things into a single number:

- **Effort** — how much work is there? (Lines of code is a bad proxy, but "amount of stuff to do" is the intuition.)
- **Complexity** — how hard is the work? A simple task done a thousand times is low complexity; novel algorithmic work is high.
- **Uncertainty / risk** — how much don't we know? Unknowns, unclear requirements, and shaky dependencies all push the number up.

Two stories can have the same effort but different points because one is riskier. A one-line change to code nobody understands can be a bigger point value than a hundred lines of boilerplate you've written before.

> **The single most important rule:** a story point is *relative*, and it only has meaning **within one team**. Team A's 5 and Team B's 5 are unrelated numbers. Never compare velocities or point values across teams — it is the fastest way to turn a useful tool into a weapon.

### Why abstraction is a feature, not a bug

The whole reason we use an abstract unit is to **break the reflex** of translating back to hours. The moment "8 points" means "8 days" in someone's head, all three failure modes from Section 2 come flooding back. Points let a team talk about size without triggering the commitment-and-blame cycle. If your organization keeps demanding an hours conversion, that's a signal the culture isn't ready for points yet — a real problem, but a cultural one, not a technical one.

## 5. A worked comparison

Suppose your team has already agreed that a small, familiar story — *"Add a 'remember me' checkbox to the login form"* — is worth **2 points**. That's our reference (much more on reference stories in Lecture 2). Now size three new stories *relative to it*:

| Story | Reasoning vs. the 2-point reference | Points |
|-------|--------------------------------------|-------:|
| Add a "forgot password" email flow | More effort (email templating, token, expiry), some risk (email deliverability) — clearly bigger, but not enormous | 5 |
| Change the button color on the profile page | Trivial, done it before, no unknowns — smaller than the reference | 1 |
| Add "sign in with Google" (OAuth) | New protocol, external provider, security surface, lots of unknowns — much bigger | 13 |

Notice nobody said "hours." Everyone can look at that table and sanity-check it: OAuth being ~6× the checkbox feels right; the color change being half feels right. That "feels right across the team" check is the actual quality signal.

### 5.1 Triangulation: size against more than one anchor

Comparing to a *single* reference works, but it gets shaky at the extremes — a story much bigger than your 2-point anchor is hard to size against it alone. The fix is **triangulation**: hold each new story up against *several* already-sized stories at once, from different parts of the scale.

Concretely, keep a few settled stories visible — say a known **2**, a known **5**, and a known **13** — and ask two questions about the new story:

1. Which settled story is it **closest to** in size?
2. Is it **bigger or smaller** than that one, and by roughly how much?

So for "add a CSV export": *"Bigger than our 2-point email field, smaller than our 13-point payment integration, and about the same as our 5-point paginated list — call it a 5."* Two comparisons, cross-checked, and you've placed it far more reliably than a single lonely comparison could. This is the everyday mechanic of estimation once a team has a handful of anchors; Lecture 2 turns those anchors into a formal reference set.

### 5.2 What points are decidedly *not*

To keep the concept clean, be strict about what a point is **not**:

| A point is NOT… | Because… |
|-----------------|----------|
| Hours in disguise | The whole purpose is to break the time-and-commitment reflex |
| A measure of value | A tiny story can be hugely valuable; size ≠ worth. The PO owns value, the team owns size |
| A performance metric | Point a person against, and they'll inflate estimates — the number stops meaning anything |
| Comparable across teams | Each team's scale is its own; a 5 here and a 5 there are unrelated |
| A promise | It's an estimate of size, carrying uncertainty by design |

## 6. Estimating in points, in three sentences

If you internalize nothing else:

1. Pick a **reference story** everyone knows and agree on its number.
2. For every other story, ask **"bigger, smaller, or the same?"** relative to stories you've already sized.
3. Use an abstract scale with **growing gaps** (next lecture) so you're never pretending to false precision.

## 7. Common objections, answered

**"Management needs a date."** They do — and they'll get a *better* one from velocity-based forecasting (Lecture 3) than from summed hour-guesses. You are not refusing to forecast; you're refusing to fake precision. The forecast comes from data, not vibes.

**"Points are just hours with extra steps."** Only if you let a fixed conversion sneak in. A point is size; time-per-point *emerges* from measurement and varies. If your team quietly agrees "a point is a day," you've reinvented hours and reimported all their problems.

**"New teams have no reference story."** True. A brand-new team's first few Sprints of estimates will be noisy — that's expected. You bootstrap by picking any medium story, calling it a 3 or 5, and calibrating from there. Accuracy improves fast once real velocity data arrives.

**"Why not just not estimate?"** A legitimate school of thought (#NoEstimates) says: slice everything small and count stories instead of pointing them. It works well for mature, flow-oriented teams — we cover it in Week 8. But you should learn to estimate *before* you decide to stop; skipping the skill isn't the same as outgrowing it.

## 8. Where points fit in the Scrum machinery

Points are not a Scrum *rule* — the Scrum Guide doesn't mention them. They are a widely-adopted **practice** that plugs into Scrum at three points:

- **Backlog refinement:** the Product Owner and Developers size items so the backlog is "ready" enough to plan.
- **Sprint Planning:** the team uses points + velocity to decide how much to pull in (Lecture 3).
- **Forecasting / roadmapping:** summed points ÷ velocity gives a range of Sprints to finish an epic.

```mermaid
flowchart LR
  A["Backlog refinement PO and Developers size items"] --> B["Sprint Planning team uses points plus velocity"]
  B --> C["Forecasting and roadmapping points divided by velocity gives a Sprint range"]
```
*Where story points plug into the Scrum machinery, from sizing to forecasting.*

Everything downstream this week depends on the mental shift you just made: **estimate size, measure time.** Get that backwards and nothing else works.

One more framing that helps it stick. Think of estimation as a two-stage pipeline:

```text
  size (points)  ──────────────►  time (dates)
     ▲                                 ▲
  humans are GOOD at             velocity/data is GOOD at
  relative comparison            converting size → time
```

The mistake hour-estimation makes is asking humans to do *both* stages at once — compare *and* convert — in their heads, instantly, under pressure. Splitting the pipeline lets each stage be done by whatever is best at it: people compare sizes, measured throughput does the time conversion. That division of labor is the entire idea behind points and velocity.

## 9. Check yourself

- Name the three structural reasons hour estimates fail. Which one explains why you can't hand your estimate to a teammate?
- Define a story point using the words *effort*, *complexity*, and *uncertainty*.
- Why is it a red flag if your team agrees "one point equals one day"?
- Given a 2-point reference story, roughly what would you point a task that is "twice the work but also full of unknowns"? Defend the number.
- Explain to a skeptical manager, in two sentences, how you'll give them a delivery date without estimating in hours.

If you can answer all five without notes, move to Lecture 2 and learn how a team *agrees* on these numbers.

## Further reading

- **Scrum Guide 2020 (the canonical source; note it does *not* mandate points):** <https://scrumguides.org/scrum-guide.html>
- **Mountain Goat Software — "What Are Story Points?" (Mike Cohn):** <https://www.mountaingoatsoftware.com/blog/what-are-story-points>
- **Kahneman & Tversky, the planning fallacy (overview):** <https://en.wikipedia.org/wiki/Planning_fallacy>
