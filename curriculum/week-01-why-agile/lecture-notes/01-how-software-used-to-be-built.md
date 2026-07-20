# Lecture 1 — How software used to be built

> **Duration:** ~1.5 hours. **Outcome:** You can describe the waterfall model in your own words, explain why it *seemed* reasonable, and name its three signature failure modes — late feedback, integration hell, and change-treated-as-failure — with a concrete example of each.

## 1. Why start with the thing we're replacing

You cannot understand a solution until you understand the problem it solves. Agile is a *reaction*. If you learn Scrum ceremonies without knowing what pain they were invented to relieve, you'll cargo-cult them — you'll run a daily stand-up because "that's what Agile teams do," not because you understand what a stand-up is *for*. So we begin with the old way. Not to mock it — it was a rational response to the tools of its time — but to see exactly where it broke, so the fixes make sense.

The old way has a name: **waterfall**. It's the model where you complete each phase of a project fully before starting the next, like water flowing down a series of steps, never back up.

## 2. What waterfall actually is

The canonical waterfall sequence looks like this:

| Phase | What happens | Typical output |
|-------|--------------|----------------|
| **Requirements** | Analysts interview stakeholders and write down everything the system must do. | A requirements specification document. |
| **Design** | Architects turn requirements into a technical blueprint. | A design document, diagrams, schemas. |
| **Implementation** | Developers write code to match the design. | Source code. |
| **Verification** | Testers check the code against the requirements. | Test reports, bug lists. |
| **Maintenance** | The system is deployed and fixed over time. | Patches, support tickets. |

Each phase has a "gate." You do not start Design until Requirements is signed off. You do not start Implementation until Design is signed off. The signatures are the point — they create accountability and a paper trail. On a big government or defense contract in 1985, that paper trail was how you got paid.

```mermaid
flowchart LR
  A["Requirements"] -->|"sign-off gate"| B["Design"]
  B -->|"sign-off gate"| C["Implementation"]
  C -->|"sign-off gate"| D["Verification"]
  D -->|"sign-off gate"| E["Maintenance"]
```
*Waterfall's gated phases — each stage must be signed off before the next can begin.*

The seductive logic: *measure twice, cut once.* Fixing a mistake in requirements costs pennies; fixing it after the system ships costs a fortune. So spend heavily up front to get requirements perfect, and the rest follows cleanly. If you've ever built a house, this feels obviously correct — you don't pour the foundation and then decide where the kitchen goes.

## 3. The Royce misreading (important history)

Waterfall is almost always attributed to **Winston Royce's 1970 paper**, "Managing the Development of Large Software Systems." Here's the twist: Royce drew the strict top-down diagram *in order to criticize it*.

Royce's actual words about the simple sequential model: he called it "risky and invites failure." His paper then spent its remaining pages arguing you must **iterate** — build the thing twice, feed testing back into design, involve the customer throughout. The industry took his first diagram, ignored his argument, and standardized the very thing he warned against. For twenty years, "waterfall" was taught as best practice using a diagram its author drew as a *counterexample*.

The lesson for you: the failure modes below were *known* in 1970. Agile in 2001 was not a new insight so much as the industry finally listening to advice it had been given three decades earlier — once the tools (version control, automated tests, cheap deployment) made the better way practical.

## 4. Failure mode #1 — Late feedback

In strict waterfall, the customer sees working software at the *end*. Requirements are gathered in month 1; the system is demonstrated in month 18. Everything in between is documents and internal milestones.

Why is this fatal? Because **software requirements are guesses**, and the only reliable way to test a guess is to put working software in front of a real user. When the feedback loop is 18 months long, you discover you built the wrong thing 18 months too late.

Consider a concrete case. A team is told: "Build a reporting dashboard; users need to export to PDF." Eighteen months of work later, the demo happens. The users say: "Oh — we never actually print these. We paste them into Slack. We need a shareable link, not a PDF." That's not a bug. Every line of code did exactly what the spec said. The *spec* was wrong, and there was no mechanism to find out until the end.

The economics are brutal. The later a defect (or a wrong assumption) is found, the more it costs to fix, because more work is built on top of it. A rough, widely-cited rule of thumb:

| Defect found in… | Relative cost to fix |
|------------------|---------------------:|
| Requirements     | 1×                   |
| Design           | ~5×                  |
| Implementation   | ~10×                 |
| Testing          | ~15×                 |
| Production       | ~30×+                |

Waterfall pushes discovery to the *right* on this table — the most expensive place. The whole point of short feedback loops (which you'll build in later weeks with sprints and reviews) is to drag discovery back to the left.

## 5. Failure mode #2 — Integration hell

In waterfall, work is divided by component. The database team builds the database. The API team builds the API. The frontend team builds the UI. Each works for months against a *document* describing the others' interfaces — not the real thing.

Then comes **integration**: the day everyone's code is finally combined. And it doesn't work. The API team assumed dates were ISO-8601 strings; the frontend team assumed Unix timestamps. The database team added a "required" field the API team never heard about. Every one of these mismatches is invisible until integration, because until then, nobody ran the pieces together.

The name for the resulting scramble is **integration hell** — a period, often weeks, of frantic debugging where the schedule was supposed to be "done." The deeper problem is that the amount of integration pain grows faster than the number of components, because every pair of components can disagree.

```
# The economics of big-batch integration:
# With N components integrated all at once, the number of
# component pairs that can silently disagree is:

pairs = N * (N - 1) / 2

# 3 components ->  3 possible mismatches
# 5 components -> 10 possible mismatches
# 10 components -> 45 possible mismatches
```

The Agile-era fix is **continuous integration**: combine everyone's work *many times a day* into a shared build that runs automatically. Instead of one catastrophic merge at month 18, you get hundreds of tiny merges, each surfacing a mismatch while it's still one line to fix. You'll see this idea again in C31 (Version Control) and throughout C32 — small batches beat big batches almost everywhere.

## 6. Failure mode #3 — Change treated as failure

This is the deepest one. In waterfall, the plan is sacred. Requirements are signed off, and any change to them is a *deviation* — it triggers a "change request," a re-estimation, a re-negotiation, often a fight over who pays. The entire process is built to *resist* change, because change threatens the signed plan the whole method depends on.

But here is the thing every experienced builder knows: **requirements change because the world changes and because building the thing teaches you what you actually needed.** A competitor ships a feature. A regulation shifts. A user sees version one and realizes what they truly want. In waterfall, all of these are treated as problems — friction, scope creep, failures of the original analysis.

Agile's radical move was to flip this. It says: change is not a failure of planning; it is *the normal condition of software*, and a good process should make change cheap and welcome rather than expensive and resisted. You don't eliminate planning — you plan in a way that *expects* to be revised.

| Assumption | Waterfall's stance | Agile's stance |
|------------|--------------------|----------------|
| Requirements | Knowable up front, then frozen | Discovered continuously |
| Change | A deviation to control | Expected and welcomed |
| The plan | A commitment to defend | A hypothesis to revise |
| Feedback | Gathered at the end | Gathered every iteration |
| Success | "We built what the spec said" | "We built what the user needed" |

## 7. When waterfall was actually fine

To be fair — and you must be fair, because Lecture 3 asks you to defend waterfall in some cases — the model works when its core assumption holds: **requirements really are knowable and stable up front, and the cost of getting the plan wrong is enormous.**

That describes some real work: building a bridge, launching a satellite, manufacturing a physical product where re-tooling the factory costs millions. In those domains, the up-front cost of thorough planning is small next to the cost of change, so front-loading analysis is rational. The mistake was never "waterfall exists"; it was "waterfall for *everything*, including a web app where deploying a change costs almost nothing."

Hold onto this nuance. The lazy version of this course would tell you waterfall is always bad. It isn't. It's *usually* the wrong fit for software, for reasons specific to software: software is cheap to change, its requirements are unusually uncertain, and its users can't tell you what they want until they see it.

## 8. Check yourself

- In your own words, what is the waterfall model, and what is a "phase gate"?
- What did Winston Royce actually argue in his 1970 paper, and how was it misread?
- Name the three failure modes covered here. Give a one-sentence example of each.
- Why does the cost of fixing a defect rise the later it's found?
- Why does integration pain grow faster than the number of components?
- Name one type of project where waterfall is a *reasonable* choice, and say why.

If you can answer all six without looking, move to Lecture 2.

## Further reading

- **Winston Royce, "Managing the Development of Large Software Systems" (1970)** — the original paper, PDF: <https://www.praxisframework.org/files/royce1970.pdf>
- **Martin Fowler, "Continuous Integration"** — the canonical essay on the fix for integration hell: <https://martinfowler.com/articles/continuousIntegration.html>
- **The Standish "CHAOS" reports** — decades of data on software project outcomes (read critically; the methodology is debated): <https://www.standishgroup.com/>
