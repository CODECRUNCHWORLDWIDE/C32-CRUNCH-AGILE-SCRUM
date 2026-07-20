# Lecture 3 — Choosing a Process, and an Honest Look at Scaling

> **Duration:** ~2 hours. **Outcome:** You can decide Scrum vs. Kanban vs. Scrumban for a described team and defend it, and you can explain SAFe, LeSS, and Scrum@Scale to a skeptical engineer — what each actually proposes, where it fits, and how it fails — without marketing and without contempt.

## 1. There is no "best" process

The most important sentence in this course: **process is a tool fitted to a context, not a badge of virtue.** A team that ships great software with a whiteboard and no ceremonies is not "less Agile" than a team running textbook Scrum. The Agile Manifesto (Week 1) puts "individuals and interactions over processes and tools" *first* for a reason.

So the question is never "which framework is best?" It's **"what does *this* team, with *these* constraints, need?"** This lecture gives you a way to answer that, and then applies the same honesty to the harder question of scaling beyond one team.

## 2. A decision framework: Scrum vs. Kanban vs. Scrumban

Work through these questions about the specific team. Each nudges you toward one answer.

| Question | Leans **Scrum** | Leans **Kanban** |
|----------|-----------------|------------------|
| Is the work plannable in batches, or interrupt-driven? | Plannable — you can commit a scope for 1–2 weeks | Interrupt-driven — tickets arrive unpredictably |
| Can the team protect a sprint from mid-flight changes? | Yes, stakeholders respect the boundary | No, priorities shift daily (ops, support, security) |
| How uniform are item sizes? | Fairly uniform — estimation is meaningful | Wildly variable — estimation is noise |
| Does the team benefit from a planning/review rhythm? | Yes — cadence helps stakeholders and morale | Not really — cadence feels like overhead |
| How mature is the team at self-management? | New-ish — needs prescribed roles/events as scaffolding | Mature — can self-discipline without ceremonies |
| What does the org most need to improve? | Predictability and stakeholder trust | Speed of delivery and responsiveness |

If most answers land in the left column, run **Scrum**. If most land right, run **Kanban**. If they split — which is common — you want a hybrid.

```mermaid
flowchart TD
  A["Answer the six questions for this team"] --> B{"Where do most answers land"}
  B -->|"Mostly left column"| C["Run Scrum"]
  B -->|"Mostly right column"| D["Run Kanban"]
  B -->|"Split roughly evenly"| E["Run Scrumban"]
```
*Working the decision framework's six questions down to a process choice.*

### Scrumban: the honest hybrid

**Scrumban** is not a cop-out; it's often the correct answer. The usual recipe:

- **Keep from Scrum:** a cadence you find useful — often a lightweight planning/replenishment meeting and a retrospective — and a prioritized backlog with someone accountable for it.
- **Take from Kanban:** a persistent board with **explicit WIP limits per column**, continuous pull instead of a locked sprint scope, and **flow metrics** (cycle time, throughput) instead of, or alongside, velocity.
- **Drop:** the requirement that the sprint scope is fixed and the board resets each sprint.

A very common real-world Scrumban team runs two-week retros and a weekly backlog-replenishment meeting, but pulls work continuously against WIP limits and measures cycle time. It has Scrum's heartbeat and Kanban's flow engine. When someone says "we do Scrum but we don't reset the board and we use WIP limits," they're doing Scrumban whether they call it that or not.

### How to defend a choice

A good process recommendation is one paragraph and names three things: (1) the **team's dominant constraint** (interrupt-driven? new to Agile? unpredictable sizes?), (2) the **framework** you chose, and (3) the **two or three specific practices** you're keeping or dropping *because of that constraint*. "This is a support team drowning in unplannable tickets, so Scrum's fixed sprint is a bad fit; I'd run Kanban with a WIP limit of 3 on In-Progress and track 85th-percentile cycle time as our SLE" beats "Kanban is more flexible" every time. You'll write exactly this kind of paragraph in Exercise 3 and, at full length, in the capstone.

## 3. The scaling problem

Everything so far assumes **one team** of, say, 3–9 developers. Real products are often built by dozens or hundreds of engineers across many teams who must ship *one coherent product*. That creates problems a single team never has:

- **Dependencies:** Team A can't finish until Team B's API lands.
- **Alignment:** 12 teams optimizing locally can build 12 things that don't add up to one product.
- **Integration:** merging the work of 100 people into a releasable whole, often, without chaos.
- **Prioritization across teams:** who decides what the whole group builds next?

"Scaling frameworks" are attempts to answer these. The honest truth up front: **all of them add coordination overhead, and none of them fixes a broken engineering culture.** They organize collaboration; they don't manufacture it. With that said, here are the three worth knowing.

## 4. SAFe (Scaled Agile Framework)

**What it is:** the most prescriptive and most widely adopted enterprise scaling framework. SAFe organizes multiple teams into an **Agile Release Train (ART)** — typically 50–125 people — that plans together on a fixed cadence (a **Program Increment**, usually 8–12 weeks) at a big event called **PI Planning**. It layers roles (Release Train Engineer, Product Management, System Architect) and constructs (portfolio, large solution) above the team level.

| | |
|---|---|
| **Best fit** | Large enterprises with many teams, heavy compliance/coordination needs, and leadership that wants a top-to-bottom, off-the-shelf structure. |
| **Real strengths** | Gives a huge org a common vocabulary and a synchronized planning rhythm; PI Planning genuinely surfaces cross-team dependencies in one room; leadership finds it legible. |
| **Honest criticisms** | It's heavy and top-down — critics argue it recreates the very command-and-control structures Agile was meant to dissolve, adds layers of roles and ceremonies, and can reduce team autonomy. Its detractors call it "Agile theater for management." |
| **Failure mode** | Adopted as a box-ticking reorg — new titles, same behaviors — so you get the overhead of Agile with none of the autonomy. |

SAFe is the framework you're most likely to encounter at a big company and the one most likely to start a fight in an engineering channel. Know it well enough to have an informed opinion, which is Challenge 2's whole point.

## 5. LeSS (Large-Scale Scrum)

**What it is:** the minimalist's answer. LeSS's thesis is "**scale by descaling**" — take regular Scrum and add as little as possible. Multiple teams (up to ~8 in "LeSS," more in "LeSS Huge") share **one Product Owner and one Product Backlog** for the whole product, run a **common sprint**, and produce **one integrated increment**. There is deliberately no new layer of managers or elaborate roles.

| | |
|---|---|
| **Best fit** | Orgs that already do Scrum well and want to grow to a handful of teams without importing bureaucracy. |
| **Real strengths** | Keeps team autonomy and the spirit of Scrum; minimal new machinery; one backlog forces genuine whole-product prioritization. |
| **Honest criticisms** | Demands real organizational change (fewer managers, more cross-functional teams) that many companies won't stomach; harder to "install" than SAFe precisely because it asks you to remove structure, not add it; scales to a dozen-ish teams, not hundreds. |
| **Failure mode** | Leadership wants LeSS's autonomy but won't dismantle the management layers LeSS assumes are gone — so it stalls. |

LeSS and SAFe are philosophical opposites: SAFe adds structure to control scale; LeSS removes structure to preserve agility. Neither is "right"; they fit different orgs and different appetites for change.

## 6. Scrum@Scale

**What it is:** created by Scrum co-author Jeff Sutherland, Scrum@Scale scales by **fractal repetition** — a "Scrum of Scrums" where representatives from each team coordinate as if they were themselves a Scrum team, and this pattern repeats upward. It separates two cycles: a **Scrum Master cycle** (the "how" — coordinating delivery) and a **Product Owner cycle** (the "what" — coordinating priorities), meeting in an Executive Action Team.

| | |
|---|---|
| **Best fit** | Orgs that want to scale Scrum's *pattern* itself rather than adopt a separate heavyweight framework, and that like modular, grow-as-you-need coordination. |
| **Real strengths** | Lightweight and modular — you add coordination only where you need it; stays close to core Scrum; the two-cycle split cleanly separates "what" from "how." |
| **Honest criticisms** | Less prescriptive means less off-the-shelf guidance — you have to design a lot yourself; "Scrum of Scrums" can become a meeting about meetings if not disciplined; smaller ecosystem and training footprint than SAFe. |
| **Failure mode** | The coordination meetings multiply until representatives spend their week in Scrums-of-Scrums instead of building. |

## 7. Comparing the three honestly

| | **SAFe** | **LeSS** | **Scrum@Scale** |
|---|----------|----------|-----------------|
| Prescription | Very high | Low | Low–medium |
| Adds new roles/layers | Many | Almost none | Few (coordination roles) |
| Scales to | Hundreds+ | ~8 teams (Huge: more) | Modular, in principle large |
| Philosophy | Add structure to control scale | Remove structure to preserve agility | Repeat the Scrum pattern fractally |
| Biggest risk | Heavyweight "Agile theater" | Org won't make the real changes | Meeting overload |
| Enterprise adoption | Highest | Moderate | Moderate |

```mermaid
flowchart TD
  A["Scaling philosophy"] --> B["SAFe: add structure to control scale"]
  A --> C["LeSS: remove structure to preserve agility"]
  A --> D["Scrum at Scale: repeat the Scrum pattern fractally"]
```
*Three opposite philosophies for the same coordination problem.*

**The meta-point for your career:** when someone proposes a scaling framework, the useful questions are not "is SAFe good or bad?" They are: *What specific coordination problem are we trying to solve? Is it actually a scaling problem, or a communication/architecture problem in disguise? What's the lightest thing that could solve it? And are we willing to make the organizational changes this framework assumes?* A team that can't ship with one Scrum team will not be saved by fifty. Scaling frameworks coordinate healthy teams; they do not create them.

## 8. Bringing it home

You now have the whole toolbox this course set out to give you: why Agile exists, the full Scrum framework, backlogs and stories, estimation, running sprints on a real board, reviews and retros, GitHub Projects in practice, and now Kanban, flow metrics, and an honest map of scaling. The capstone asks you to use all of it: pick a real (or realistic) team and defend a complete process for it. That's not a school exercise — it's the exact conversation you'll have in the first month of a new job.

## 9. Check yourself

- Give the three questions you'd ask a team to decide Scrum vs. Kanban, and how each answer points.
- What is Scrumban, concretely — name two things it keeps from Scrum and two it takes from Kanban.
- In one sentence each, what is the core idea of SAFe, LeSS, and Scrum@Scale?
- SAFe and LeSS are called philosophical opposites. Why?
- Name the characteristic failure mode of each of the three scaling frameworks.
- A director says "we're falling behind, let's adopt SAFe." What three questions do you ask before agreeing?

If you can answer all six, you're ready for the challenges and the capstone.

## Further reading

- **Scrum Guide (for the Scrum baseline):** <https://scrumguides.org/>
- **The Kanban Guide:** <https://kanban.university/kanban-guide/>
- **Scaled Agile Framework (official):** <https://scaledagileframework.com/>
- **Large-Scale Scrum (LeSS, official):** <https://less.works/>
- **Scrum@Scale Guide (official):** <https://www.scrumatscale.com/scrum-at-scale-guide/>
- **Atlassian — "Scaling agile" overview (vendor-neutral-ish):** <https://www.atlassian.com/agile/agile-at-scale>
