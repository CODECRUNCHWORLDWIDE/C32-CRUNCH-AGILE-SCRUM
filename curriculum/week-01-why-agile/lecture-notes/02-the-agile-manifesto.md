# Lecture 2 — The Agile Manifesto

> **Duration:** ~1.5 hours. **Outcome:** You can recite the four values as trade-off statements, tell the story of where and when they were written, and explain precisely what "responding to change over following a plan" does — and does not — mean.

## 1. The document itself

In February 2001, seventeen software practitioners met at a ski lodge in Snowbird, Utah, and wrote a document short enough to fit on a napkin. It is called the **Manifesto for Agile Software Development**. Here is its core, in full — it's public, and you should be able to reproduce it from memory by Sunday:

> We are uncovering better ways of developing software by doing it and helping others do it. Through this work we have come to value:
>
> - **Individuals and interactions** over processes and tools
> - **Working software** over comprehensive documentation
> - **Customer collaboration** over contract negotiation
> - **Responding to change** over following a plan
>
> That is, while there is value in the items on the right, we value the items on the left more.

That last line is the most-skipped and most-important sentence in the whole document. We'll come back to it.

The Manifesto is backed by **twelve principles** — those are Lecture 3. This lecture is about the four values and the history that produced them.

## 2. The history: why 2001, and why these people

The word "Agile" was chosen at Snowbird, but the ideas weren't invented there. Through the 1990s, several practitioners had independently developed "lightweight" methods as a rebellion against the heavy, document-driven processes of the era:

| Method | Originator(s) | Core idea |
|--------|---------------|-----------|
| **Scrum** | Ken Schwaber, Jeff Sutherland | Short iterations ("sprints"), a small set of roles and events. This is the bulk of C32. |
| **Extreme Programming (XP)** | Kent Beck | Engineering practices: pair programming, test-first, continuous integration, small releases. |
| **Crystal** | Alistair Cockburn | Process weight should scale with team size and criticality. |
| **Feature-Driven Development** | Jeff De Luca, Peter Coad | Organize work around small, client-valued features. |

By 2000 these "lightweight" people knew each other's work and were tired of the word "lightweight" (it sounded unserious). They gathered to find common ground. They disagreed on many specifics — some were Scrum people, some XP people — but they found they *agreed* on a small set of underlying values. Those became the Manifesto. The signatories included Kent Beck, Ward Cunningham, Martin Fowler, Ken Schwaber, Jeff Sutherland, Alistair Cockburn, Robert C. Martin, and others.

Two things made 2001 the right moment. First, **the tools had caught up**: version control, automated testing, and (soon) the web made it practical to release software often instead of once. Second, **the failures were undeniable**: the 1990s was littered with multi-year, multi-million-dollar software projects that shipped late, over budget, or not at all. The room was reacting to real pain, not theory.

## 3. Reading the values as trade-offs, not slogans

The single most common misreading of Agile is to treat the left side as good and the right side as evil. The Manifesto explicitly refuses this: *"while there is value in the items on the right, we value the items on the left more."* Each value is a statement about **what to prefer when the two are in tension** — not a command to abandon the right side.

Let's take each value seriously, both halves.

### Value 1 — Individuals and interactions *over* processes and tools

The claim: a good team with a mediocre process will beat a mediocre team with a great process. Software is built by people talking to each other; when you have a hard problem, you solve it by two humans at a whiteboard, not by filling in a form. Over-investing in process and tooling — heavyweight ticketing systems, mandatory templates, approval chains — often *slows* the people it was meant to help.

But the right side still matters. A team of ten with *no* process is chaos. The point is that process should serve the people, not the reverse. When you find yourself following a step because "the tool requires it," not because it helps, that's the value talking.

**Concrete example:** Two developers disagree on an API design. The process-heavy answer: file a design-decision document, route it for review, wait three days. The Agile answer: get them in a room (or a call) for twenty minutes and decide. Use the document *after* to record the decision, not to make it.

### Value 2 — Working software *over* comprehensive documentation

The claim: the primary measure of progress is software that runs, not documents that describe software that might someday run. A 200-page design spec can be 100% "complete" while zero features work. Working software can't lie about its state — it either does the thing or it doesn't.

The right side still matters. You *do* need documentation — an API reference, an architecture overview, a runbook for the on-call engineer at 3 a.m. The word that carries the weight is **comprehensive**. The Manifesto is against documentation for documentation's sake — the giant up-front spec nobody reads and that's out of date the moment code is written. It is not against a useful README.

**Concrete example:** Instead of a 40-page requirements document, you write a thin slice — a login screen that actually authenticates — and demo it. The stakeholder learns more from thirty seconds with the real thing than from forty pages describing it.

### Value 3 — Customer collaboration *over* contract negotiation

The claim: you get better software when the customer is a continuous partner than when the relationship is adversarial, mediated by a contract that fixes exactly what will be delivered. A contract that specifies every feature up front locks in the guesses made on day one — the very guesses that late feedback proves wrong.

The right side still matters. Contracts exist for good reasons: they protect both parties, they define money and scope, they're sometimes legally required. The point is that a contract should create room for collaboration, not replace it. (This is directly in tension with fixed-scope contracts — which is exactly why Lecture 3 lists them as a place Agile struggles.)

**Concrete example:** Rather than a contract that says "deliver these 47 features by June," you agree to deliver *the most valuable working software you can each month*, with the customer reprioritizing at every step. The customer collaborates on *what's next* instead of enforcing *what was promised*.

### Value 4 — Responding to change *over* following a plan

This is the value at the heart of the whole course, so it gets its own section.

## 4. What "responding to change" really means

The claim: because requirements in software are guesses that reality keeps disproving, a process should make change *cheap and welcome*, not expensive and resisted. When you learn something new — from a user, a competitor, a failed experiment — the right response is to adjust the plan, not to defend it.

Now the crucial clarification, because this value is the most abused:

**"Responding to change over following a plan" does NOT mean "no plan."** It means the plan is a *hypothesis*, not a *contract*. Agile teams plan constantly — arguably *more* than waterfall teams, because they replan every iteration. What they refuse to do is treat a plan made when they knew the least as binding when they know the most.

| "Responding to change" IS… | "Responding to change" is NOT… |
|-----------------------------|-------------------------------|
| Replanning frequently as you learn | Never planning |
| Treating the plan as revisable | Ignoring the plan entirely |
| Welcoming new information | Chasing every shiny idea (that's *thrashing*) |
| Changing direction with evidence | Changing direction on a whim |
| Keeping options open cheaply | Refusing to commit to anything |

The distinction matters because "we're Agile, we don't need a plan" is the single most common way teams misuse the word — and it's the opposite of what the Manifesto says. Anti-Agile really means anti-*rigid*-plan. A good Agile team always knows what it's doing next; it just doesn't pretend to know exactly what it's doing in six months, because it can't.

There's a useful mental model here: think of a plan like a GPS route. You still enter a destination and follow a route — that's planning. But when the road is closed, the GPS *recalculates* instead of insisting you drive into the barricade. Waterfall drives into the barricade because the route was signed off in month one. Agile recalculates.

## 5. Iterative, incremental, Agile — three words people confuse

You'll hear these used interchangeably. They're not the same, and being precise marks you as someone who actually understands this.

| Term | Means | Analogy (painting the Mona Lisa) |
|------|-------|----------------------------------|
| **Incremental** | Build in pieces, one finished part at a time. | Paint the final image one square inch at a time — each square done and never revisited. |
| **Iterative** | Build a rough whole, then refine it in passes. | Sketch the whole portrait faint, then do passes adding detail and correcting. |
| **Agile** | Iterative + incremental + *feedback drives what you do next*. | Sketch the whole, show it to the client each pass, and let their reaction change what you refine next. |

Agile is not just "work in small chunks." It's "work in small chunks *and use what each chunk teaches you to decide the next chunk*." The feedback loop is the essential ingredient. Increments without feedback is just a slower waterfall.

## 6. A caution: the Manifesto is not a method

The Manifesto tells you *what to value*. It does not tell you *what to do on Monday morning*. That's deliberate — and it's why the rest of C32 exists. Scrum, Kanban, and XP are concrete frameworks that operationalize these values into roles, events, and practices. The values are the "why"; the frameworks are the "how."

```mermaid
flowchart TD
  A["Four values"] --> B["Twelve principles"]
  B --> C["Scrum"]
  B --> D["Extreme Programming"]
  B --> E["Kanban"]
  C --> F["Daily team practices"]
  D --> F
  E --> F
```
*The values are the why, the frameworks are the how, and daily practices are what a team actually does on Monday morning.*

This is also why "doing Agile" and "being agile" diverge. A team can run every Scrum ceremony — stand-ups, sprints, retros — and still be rigid, un-collaborative, and afraid of change. That's "doing Agile" while violating the Manifesto. The ceremonies are worthless if the values underneath them are absent. Keep this in mind for the rest of the course: the practices are a means, never the point.

## 7. Check yourself

- Recite the four values from memory. For each, state both the left and the right side.
- What is the single most-skipped sentence in the Manifesto, and why does it matter?
- Where and when was the Manifesto written, and name three of the methods whose authors were in the room.
- Explain why "responding to change" does *not* mean "no plan." Use the GPS analogy or your own.
- Give the difference between iterative, incremental, and Agile in one sentence each.
- What's the difference between "doing Agile" and "being agile"?

If you can do all six without notes, move to Lecture 3.

## Further reading

- **The Agile Manifesto (primary source)** — read the actual page; it's short: <https://agilemanifesto.org/>
- **The list of signatories** — the seventeen people: <https://agilemanifesto.org/authors.html>
- **Martin Fowler, "The New Methodology"** — a contemporaneous essay explaining the shift: <https://martinfowler.com/articles/newMethodology.html>
- **Dave Thomas, "Agile is Dead (Long Live Agility)"** — a signatory's warning about the word being hollowed out: <https://pragdave.me/thoughts/active/2014-03-04-time-to-kill-agile.html>
