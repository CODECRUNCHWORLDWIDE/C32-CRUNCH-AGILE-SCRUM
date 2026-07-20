# Lecture 1 — The Three Accountabilities

> **Duration:** ~2 hours. **Outcome:** You can name the three accountabilities in Scrum — Product Owner, Scrum Master, Developers — say exactly what each is *on the hook for*, and spot the three or four most common ways each one gets warped in real teams.

## 1. Why "accountability," not "role"

Week 1 left you convinced that Agile is about shortening the feedback loop. Scrum is the most-used concrete framework for doing that, and its designers were careful with words. The 2020 Scrum Guide deliberately stopped calling them "roles" and started calling them **accountabilities**.

That is not pedantry. A "role" sounds like a costume you put on — a job title, a seat on an org chart. An **accountability** is a set of outcomes that will be *your fault if they don't happen*. Scrum defines exactly three of them, held by one team:

| Accountability | Held by | On the hook for |
|----------------|---------|-----------------|
| **Product Owner** | One person | The product's *value* — is the team building the right thing? |
| **Scrum Master** | One person | The *way of working* — is Scrum actually helping, or in the way? |
| **Developers** | Everyone who builds | The *Increment* — is a usable, done slice produced every Sprint? |

Together these people are the **Scrum Team**. The Guide caps a Scrum Team at around **10 people or fewer**. There are no sub-teams and no hierarchy inside it — a Scrum Master does not manage the Developers, and the Product Owner is not "the boss." They are three accountabilities pointed at one Product Goal.

Hold onto one rule for the whole lecture: **one accountability can be held by a person who also does other work, but the accountability itself never disappears.** A Developer can also be the Scrum Master. That is legal. What is *not* legal is "nobody owns the backlog" or "we don't really have a Scrum Master." When an accountability has no owner, the work it protects rots.

```mermaid
flowchart TD
  ST["Scrum Team - one team, no sub-teams"]
  ST --> PO["Product Owner - accountable for value"]
  ST --> SM["Scrum Master - accountable for way of working"]
  ST --> DEV["Developers - accountable for the Increment"]
```
*Three accountabilities inside one Scrum Team - no reporting lines between them.*

## 2. The Product Owner — accountable for value

The Product Owner (PO) is a **single person** — not a committee, not a "product council." The Guide is blunt about this because value dies by consensus. If ten stakeholders each get a veto, the backlog becomes a random walk.

The PO owns the **Product Backlog**: what goes in it, what it says, and — crucially — **the order**. That ordering *is* the product strategy expressed as a to-do list. The PO answers, every single day:

- What is the most valuable thing to build next?
- What does "valuable" even mean for this product right now — revenue, retention, learning, risk reduction?
- What are we deliberately *not* doing, so the team can focus?

### What the PO actually does

```text
Owns:      Product Goal, Product Backlog content + order, "is this valuable?"
Decides:   priority, scope trade-offs, when to release
Does NOT:  assign tasks to Developers, estimate for them, dictate "how"
```

The PO may delegate the *writing* of backlog items to others, but stays accountable for them. Think of it like a restaurant: the PO decides the menu and the order dishes go out; the kitchen (Developers) decides how to cook each dish.

### PO anti-patterns

| Anti-pattern | What it looks like | Why it hurts |
|--------------|--------------------|--------------|
| **The proxy PO** | A PO with no real authority who must "check with the actual decision-maker" for everything. | Decisions stall; the Sprint waits on someone outside the team. |
| **The committee** | Priority set by a room of stakeholders voting. | No single order; the backlog thrashes; nobody is accountable. |
| **The scribe PO** | PO only writes tickets others dictate, never says "no." | Backlog becomes an unranked wishlist; team drowns. |
| **The absentee PO** | Shows up at Sprint Planning, vanishes until the next one. | Developers guess at intent; wrong things get built. |

A healthy PO is *available*, *decisive*, and *comfortable saying no* — including to their own boss.

## 3. The Scrum Master — accountable for the way of working

The Scrum Master (SM) is the most misunderstood accountability, so slow down here.

The SM is **not** a project manager, **not** a secretary who books rooms, and **not** the person the Developers report to. The SM is accountable for the **Scrum Team's effectiveness** — that the team understands Scrum, practices it well, and keeps getting better at delivering value. The Guide describes the SM as a *true leader who serves* the team and the organization. "Servant leadership" is the usual shorthand.

Concretely the SM works on three fronts:

1. **Serves the Developers** — coaches self-management and cross-functionality, helps remove impediments (a broken build server, a blocking dependency, an unclear requirement), keeps the events useful and time-boxed.
2. **Serves the Product Owner** — helps with backlog techniques, helps the team understand the need for clear, ordered items, facilitates stakeholder collaboration.
3. **Serves the organization** — helps leadership and other teams adopt Scrum, removes barriers *between* the team and the rest of the company.

### The impediment test

The single best mental model for the SM: *"What is slowing this team down that they cannot fix themselves?"* Then go fix that. A slow CI pipeline, a manager who keeps pulling a Developer onto other work, a stakeholder who reopens scope mid-Sprint — those are impediments, and clearing them is SM work.

### SM anti-patterns

| Anti-pattern | What it looks like | Why it hurts |
|--------------|--------------------|--------------|
| **The scrum-cop** | Enforces ceremony rigidly, cares that the standup happened, not that it helped. | Team performs Scrum theater; the framework becomes bureaucracy. |
| **The secretary** | Only books rooms, takes notes, updates the board *for* the team. | Team never learns to self-manage; SM becomes a bottleneck. |
| **The boss** | Assigns work, runs performance reviews, decides who does what. | Kills self-management; recreates command-and-control. |
| **The part-time afterthought** | "You're also the Scrum Master, in your spare time." | Impediments never get cleared; nobody protects the process. |

A good litmus test: if the SM disappeared for a Sprint, a healthy team keeps running, but *impediments start piling up*. That pile is the SM's real job.

## 4. The Developers — accountable for the Increment

**Developers** are everyone on the Scrum Team who does the work of creating a usable Increment each Sprint. Note the width of that word: a "Developer" in Scrum is not only a programmer. A designer, a tester, a data engineer, a technical writer — if you help build the Increment, you are a Developer in Scrum's sense.

The Developers are accountable for:

- **Creating a plan for the Sprint** — the Sprint Backlog.
- **Instilling quality** by holding to the **Definition of Done**.
- **Adapting their plan each day** toward the Sprint Goal.
- **Holding each other accountable** as professionals.

The defining property is **self-management**: the Developers themselves decide *who does what, how, and in what order* inside the Sprint. Nobody outside the team hands out tasks. This is the hardest cultural shift for teams coming from a "manager assigns tickets" world, and it is the whole point.

### Cross-functional, as a team

The team as a whole must have *all* the skills needed to go from idea to done Increment — coding, testing, design, whatever the product needs. Individuals need not each be full-stack; the **team** must be complete. If every database change has to wait on one person outside the team, the team is not cross-functional, and that gap is an impediment for the SM to raise.

```text
Developers own:  the Sprint Backlog, the "how," daily re-planning, code + tests + quality
Developers do NOT wait for: task assignments, permission to pick the next item
```

### Developer anti-patterns

| Anti-pattern | What it looks like | Why it hurts |
|--------------|--------------------|--------------|
| **The order-takers** | Wait for someone to assign each ticket. | Self-management never forms; the team stays a resource pool. |
| **The silo** | "That's the backend person's job, not mine." | Work-in-progress piles up behind one specialist; flow stalls. |
| **DoD optional** | "We'll write the tests next Sprint." | Increment isn't really done; invisible debt compounds. |
| **The hero** | One person quietly does everything overnight. | Bus factor of one; the team never levels up; burnout. |

## 5. How the three connect

Picture the three accountabilities as three questions the team asks constantly:

- **Product Owner:** *Are we building the right thing?* (value)
- **Developers:** *Are we building the thing right, and is it done?* (the Increment)
- **Scrum Master:** *Is our way of working helping us do both?* (effectiveness)

None outranks the others. The PO cannot tell Developers *how* to build; the Developers cannot overrule the PO on *what's* most valuable; the SM cannot order either around. The tension between "right thing" and "thing right" is *designed in* — that friction, resolved every Sprint, is what keeps a team honest.

A useful way to remember the boundary lines:

| Question | Owner |
|----------|-------|
| *What* do we build, and in what order? | Product Owner |
| *How* do we build it, and who does what? | Developers |
| *Is Scrum working*, and what's blocking us? | Scrum Master |
| Is it *done* (meets Definition of Done)? | Developers (standard the whole team upholds) |
| Is it *valuable* enough to release? | Product Owner |

## 6. One team, no sub-teams

A closing subtlety the Guide added in 2020: there is **one** Scrum Team, focused on **one** Product Goal, with **no sub-teams or hierarchies** inside it. Before 2020, people spoke of "the Development Team" as if it were a separate unit the PO handed work to. That framing bred an us-versus-them wall — "the business" throwing requirements over to "the devs." The 2020 language deliberately dissolves that wall: PO, SM, and Developers are *one* team that succeeds or fails together.

If your team still talks about "the business side" and "the dev side" as opposing camps that negotiate, you have a structural bug, not a personality problem — and Lecture 3's events are partly designed to heal it.

## 7. Check yourself

- Name the three accountabilities and the one thing each is *on the hook for* in a single word.
- Why does Scrum insist the Product Owner is one person, not a committee?
- Give two things a Scrum Master does and two things a Scrum Master must *not* do.
- Is a UX designer who builds the Increment a "Developer" in Scrum's sense? Why?
- What does "self-management" mean for the Developers, concretely?
- Your PO forwards every priority decision to a VP who is not on the team. Which anti-pattern is that, and why does it hurt?

If you can answer all six without peeking, move to Lecture 2 — the artifacts these people produce.

## Further reading

- **The 2020 Scrum Guide — "Scrum Team":** <https://scrumguides.org/scrum-guide.html#scrum-team>
- **Scrum.org — "What is a Scrum Master?":** <https://www.scrum.org/resources/what-is-a-scrum-master>
- **Scrum.org — "What is a Product Owner?":** <https://www.scrum.org/resources/what-is-a-product-owner>
