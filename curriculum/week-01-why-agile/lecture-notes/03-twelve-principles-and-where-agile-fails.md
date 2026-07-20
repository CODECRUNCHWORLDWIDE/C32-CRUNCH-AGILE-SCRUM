# Lecture 3 — The twelve principles, and where Agile does NOT fit

> **Duration:** ~2 hours. **Outcome:** You can connect each of the twelve principles behind the Manifesto to a concrete team practice, and you can name three situations where Agile is a poor fit and explain *why* — without being defensive about it.

## 1. From four values to twelve principles

The four values (Lecture 2) are abstract. The Manifesto's authors knew that, so they published **twelve principles** underneath them — more concrete guidance that turns the values into direction. Below is each principle, restated in plain language, paired with the *practice* that operationalizes it. You'll build most of these practices in later weeks; the goal today is to see the line from principle to practice.

### The economic principles (1, 3, 7) — deliver value early and often

**Principle 1 — Our highest priority is to satisfy the customer through early and continuous delivery of valuable software.**
- *Plain language:* Ship something useful soon, then keep shipping.
- *Practice:* Release a thin but working slice in the first sprint, not a big-bang launch at the end. (Week 5: running a sprint.)

**Principle 3 — Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale.**
- *Plain language:* Short cycles beat long ones.
- *Practice:* Fixed-length sprints (1–4 weeks) that each end in something demonstrable. (Week 4–5.)

**Principle 7 — Working software is the primary measure of progress.**
- *Plain language:* "80% of the tickets closed" is not progress; software that runs is.
- *Practice:* A sprint review that demos *running* software, not a status slide. (Week 6.)

### The change principles (2, 4) — welcome change and collaborate

**Principle 2 — Welcome changing requirements, even late in development. Agile processes harness change for the customer's competitive advantage.**
- *Plain language:* Change is an advantage, not a threat.
- *Practice:* A reprioritizable backlog the customer reshapes every sprint. (Week 3.)

**Principle 4 — Business people and developers must work together daily throughout the project.**
- *Plain language:* No throwing requirements over a wall.
- *Practice:* A Product Owner embedded with the team, available continuously. (Week 2.)

### The people principles (5, 6, 8, 11) — trust, talk, and stay sustainable

**Principle 5 — Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done.**
- *Practice:* Self-organizing teams that pull their own work, rather than a manager assigning tasks. (Week 2, 5.)

**Principle 6 — The most efficient and effective method of conveying information to and within a development team is face-to-face conversation.**
- *Practice:* The daily scrum, pairing, and a bias toward talking over ticket ping-pong. (Week 5.)

**Principle 8 — Agile processes promote sustainable development. The sponsors, developers, and users should be able to maintain a constant pace indefinitely.**
- *Plain language:* No death marches. Burnout is a process failure.
- *Practice:* Estimating capacity honestly with velocity, so you commit to what you can actually sustain. (Week 4.)

**Principle 11 — The best architectures, requirements, and designs emerge from self-organizing teams.**
- *Practice:* Design decisions made by the team building it, not handed down. (Week 2.)

### The craft principles (9, 10, 12) — quality, simplicity, reflection

**Principle 9 — Continuous attention to technical excellence and good design enhances agility.**
- *Plain language:* Sloppy code makes change *harder*, which kills agility. Quality is not a luxury; it's what *enables* responding to change.
- *Practice:* Tests, code review, refactoring — the engineering practices of XP (and C31).

**Principle 10 — Simplicity — the art of maximizing the amount of work not done — is essential.**
- *Plain language:* The best feature is the one you didn't build because it turned out nobody needed it.
- *Practice:* Building the smallest slice that delivers value, then stopping to get feedback. (Week 3.)

**Principle 12 — At regular intervals, the team reflects on how to become more effective, then tunes and adjusts its behavior accordingly.**
- *Plain language:* Improve the process itself, on a schedule.
- *Practice:* The retrospective — a recurring meeting whose only output is changes to how the team works. (Week 6.)

Here's a compact map you can keep:

| Theme | Principles | The practice you'll learn |
|-------|-----------|---------------------------|
| Deliver value early/often | 1, 3, 7 | Sprints ending in demonstrable software |
| Welcome change | 2, 4 | Reprioritizable backlog + embedded Product Owner |
| Trust the people | 5, 6, 8, 11 | Self-organizing teams, daily scrum, sustainable pace |
| Protect the craft | 9, 10, 12 | Tests, simplicity, retrospectives |

## 2. The principles are internally reinforcing

Notice these aren't twelve independent rules — they lock together. You can't "welcome changing requirements" (2) if your code is so brittle that any change breaks three things (violating 9, technical excellence). You can't sustain a "constant pace" (8) if you're not "maximizing work not done" (10) and are instead building features nobody asked for. Reflection (12) is what lets you notice when you're violating the others. When someone says "we tried Agile and it didn't work," it's very often because they adopted some principles (short sprints) while ignoring the ones that make them safe (technical excellence, sustainable pace). Cherry-picking breaks the system.

## 3. Now the honest part: where Agile does NOT fit

A course that only sells you the upside is propaganda, not education. Agile has real boundaries. A professional recognizes them and doesn't force the framework where it hurts. Here are the three big ones.

### 3.1 Fixed-scope, fixed-price contracts

Agile's economic engine is *reprioritization*: the customer changes what's built next based on what they've learned. But a fixed-scope, fixed-price contract says, in writing: "You will deliver exactly these features, for exactly this money, by exactly this date." That contract directly contradicts value #3 (customer collaboration over contract negotiation) and principle #2 (welcome changing requirements) — the contract *forbids* changing scope.

You can't reprioritize a backlog when scope is legally frozen. Consulting shops and government procurement live in this world constantly. There are hybrid workarounds — "fixed budget, variable scope" contracts, or agreeing to a fixed set of *sprints* rather than a fixed set of *features* — but the plain fixed-everything contract is genuinely hostile to Agile. When the money and scope are both locked before work begins, up-front planning (waterfall's strength) fits the constraint better.

### 3.2 Safety-critical and heavily regulated systems

Agile says "welcome changing requirements, even late." Now imagine the software is the flight-control system of an aircraft, the firmware in a pacemaker, or the control logic of a nuclear plant. In those domains:

- Requirements must be **traced and certified** — every line of code maps to a signed-off requirement and a test, for regulators (FAA's DO-178C, the FDA, IEC 61508).
- Change is **expensive by design**, because every change re-triggers a certification cycle that can cost months and millions.
- The cost of a defect isn't a bad review — it's a death.

Here, the up-front rigor that Agile de-emphasizes is exactly what's required. "Move fast and iterate on the pacemaker firmware" is not a joke you want to be part of. (In practice these domains often use *hybrid* models — Agile-ish iteration for the non-critical parts, rigorous waterfall-style verification for the certified core — but the safety-critical core resists pure Agile.)

### 3.3 Tiny or solo work

Most of Scrum's machinery — roles, ceremonies, backlogs, planning poker — exists to coordinate *a team* and manage *communication overhead* between people. If you're a solo developer building a weekend script, that machinery is pure overhead. There's no one to have a daily scrum with. There's no cross-team integration to protect. A retrospective with yourself is a diary entry.

For tiny work, the *values* still apply (ship early, welcome change, keep it simple), but the *framework* is theater. Forcing a one-person project through full Scrum is a classic beginner mistake — it makes you feel professional while slowing you down. Match the process weight to the work: this is literally Alistair Cockburn's Crystal insight from Lecture 2.

### Summary table

| Situation | Why Agile struggles | Better fit |
|-----------|---------------------|------------|
| Fixed-scope / fixed-price contract | Scope is legally frozen; can't reprioritize | Up-front planning; or renegotiate contract shape |
| Safety-critical / regulated | Change is costly by design; certification demands traceability | Rigorous, plan-driven verification (often hybrid) |
| Tiny / solo project | Coordination machinery has no one to coordinate | Just the values; skip the ceremonies |

```mermaid
flowchart TD
  A["New project"] --> B{"Is scope and price fixed by contract"}
  B -->|"Yes"| C["Poor fit - use up front planning"]
  B -->|"No"| D{"Is it safety critical or regulated"}
  D -->|"Yes"| E["Poor fit - use hybrid rigorous verification"]
  D -->|"No"| F{"Is it a tiny or solo project"}
  F -->|"Yes"| G["Skip the ceremonies - keep the values"]
  F -->|"No"| H["Agile fits well"]
```
*Where Agile fits well versus where its core assumptions break down.*

## 4. The nuance that separates pros from cargo-cultists

Notice the pattern across all three: Agile fits when **change is cheap and requirements are uncertain**; it fits poorly when **change is expensive or requirements are genuinely fixed**. That single sentence is the most useful thing in this lecture. It's not "Agile good, waterfall bad." It's "match the process to the shape of the risk."

Most software — web apps, mobile apps, internal tools, startups searching for product-market fit — lives squarely in the "change is cheap, requirements uncertain" quadrant, which is why Agile dominates the industry. But the moment you can articulate *why* it dominates there, you can also spot the corners where it doesn't, and you won't be the person forcing stand-ups onto a solo weekend project or promising fixed scope you'll be punished for changing.

## 5. Check yourself

- Pick any three principles and name the concrete practice each one produces.
- Which principles make "welcoming change" (principle 2) actually *safe* to do? Why does cherry-picking principles break the system?
- Name the three situations where Agile is a poor fit, and give the core reason for each.
- What single sentence predicts whether Agile fits a given project?
- A friend says "we're a two-person startup, let's run full Scrum with all the ceremonies." What do you tell them?
- Explain why a pacemaker's firmware is a bad candidate for "welcome changing requirements, even late."

If you can answer all six, you're ready for this week's exercises.

## Further reading

- **The Twelve Principles (primary source)** — the official list: <https://agilemanifesto.org/principles.html>
- **"Agile Contracts" (Agile Alliance)** — approaches to the fixed-scope contract problem: <https://www.agilealliance.org/agile101/subway-map-to-agile-practices/>
- **DO-178C overview** — why avionics software is certified, not "iterated": <https://en.wikipedia.org/wiki/DO-178C>
- **Alistair Cockburn, "Crystal" / "process weight"** — matching process to team size and criticality: <https://alistair.cockburn.us/crystal-methodologies/>
