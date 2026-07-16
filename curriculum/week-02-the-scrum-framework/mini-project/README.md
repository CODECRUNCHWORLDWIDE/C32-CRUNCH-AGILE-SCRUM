# Mini-Project — Map a Team onto the Full Scrum Framework

> Take one real team (yours, a club, a past project group) or the provided sample team, and map it completely onto Scrum: every accountability, every artifact with its commitment, every event on a cadence — as a **one-page diagram plus notes**. This is Week 2's capstone: it forces you to hold the whole framework in your head at once and apply it to real humans.

**Estimated time:** 3–4 hours, spread across the back half of the week.

This is the artifact every later week builds on. In Week 5 you'll *run* a sprint on a GitHub Projects board; here you design the framework that board will implement. Do it well now and the rest of the course has a foundation.

---

## Deliverable

A directory in your portfolio repo `c32-week-02/mini-project/` containing:

1. `scrum-map.svg` (or `.png` / `.pdf`) — the **one-page diagram**: the team's accountabilities, the three artifacts with their commitments, and the five events on a Sprint timeline, all on one page.
2. `scrum-map.md` — the **notes**: who holds each accountability and why, the actual Product Goal / Sprint Goal / Definition of Done you wrote, and the event cadence with time-boxes.
3. `sources.md` — one paragraph on which team you mapped (real or the sample below) and any assumptions you made.

---

## Option A — Use your own team

Pick a team you've actually been on: a hackathon squad, a class project group, a club committee, an open-source project, your workplace team. Real is better — the friction of mapping messy reality onto a clean framework is the learning.

## Option B — The sample team (if you have no team to use)

**BrightBin** — a startup building a smart-recycling app that photographs an item and tells you which bin it goes in.

- **Nadia** — obsessed with the user problem, decides what's worth building, talks to city waste departments.
- **Tomas, Yuki** — mobile engineers.
- **Ravi** — ML engineer (the image classifier).
- **Elle** — designer, also writes some frontend.
- **Sofia** — engineering manager, technical, wants the team to work smoothly and unblock fast.
- **Marcus** — a city-council stakeholder who wants monthly updates.

Ships to app stores every ~3 weeks; two-week Sprints intended.

---

## Suggested workflow

### Phase 1 — Accountabilities (45 min)

For your chosen team, decide and write in `scrum-map.md`:

- The **one** Product Owner, with a one-sentence justification.
- The **one** Scrum Master, and whether they're also a Developer.
- The **Developers** (remember: designers, ML, QA all count if they build the Increment).
- Anyone who is a **stakeholder, not on the team** — and why.
- Confirm team size ≤ 10.

### Phase 2 — Artifacts + commitments (45 min)

Write, concretely, for this team's product:

- A **Product Goal** (one sentence, a real destination).
- A first **Sprint Goal** that serves it.
- A **Definition of Done** (6–10 items) fit for the product's tech.

### Phase 3 — Events + cadence (45 min)

- Choose a **Sprint length** and defend it.
- Lay out all **five events** with time-boxes proportional to that length.
- Note how the Sprint cadence relates to the team's release rhythm.

### Phase 4 — Draw + polish (60–90 min)

Put it all on **one page**. Suggested layout:

```text
┌───────────────────────────────────────────────────────────────┐
│  TEAM NAME — Scrum Map                                         │
│                                                               │
│  ACCOUNTABILITIES        ARTIFACTS → COMMITMENTS              │
│   PO:  ____              Product Backlog → Product Goal: "…"  │
│   SM:  ____              Sprint Backlog  → Sprint Goal:  "…"  │
│   Devs: ____ ____ ____   Increment       → Definition of Done │
│   (stakeholders: ____)                                        │
│                                                               │
│  THE SPRINT (2 weeks) ───────────────────────────────────────│
│   Plan ─► [ Daily Scrum × N + work ] ─► Review ─► Retro       │
│    ≤4h        15m/day                    ≤2h       ≤1.5h       │
│   └──── feedback loop: Review adapts backlog ────────────────┘│
└───────────────────────────────────────────────────────────────┘
```

Tools (all free): **Excalidraw** <https://excalidraw.com/>, **draw.io** <https://www.diagrams.net/>, **Mermaid** <https://mermaid.live/>, or paper + camera.

---

## Acceptance criteria

- [ ] `scrum-map.svg` (or equivalent) fits on **one page** and shows all three accountabilities, all three artifacts *with* their commitments, and all five events on a timeline.
- [ ] Exactly **one** Product Owner and **one** Scrum Master are shown.
- [ ] `scrum-map.md` gives a one-sentence justification for each accountability assignment.
- [ ] A concrete Product Goal, first Sprint Goal, and 6–10-item Definition of Done are written — not placeholders.
- [ ] The five events have time-boxes proportional to the chosen Sprint length.
- [ ] The diagram shows the **feedback loop** (Review's output feeding the next Planning).
- [ ] Stakeholders outside the team are identified, not mislabelled as team members.

---

## Rubric

| Criterion | Weight | "Great" looks like |
|-----------|------:|--------------------|
| Accountabilities correct | 20% | One PO, one SM, right Developers, stakeholders excluded — all justified |
| Artifacts + commitments | 25% | Concrete, connected Product/Sprint Goal + a tailored Definition of Done |
| Events + cadence | 20% | All five, right time-boxes, sensible Sprint↔release relationship |
| Feedback loop shown | 15% | The diagram makes the inspect-adapt loop *visible*, not just a list of boxes |
| Clarity of the one-pager | 10% | Readable by someone who hasn't taken the course |
| Justifications | 10% | Every choice has a defensible one-sentence "because…" |

---

## Why this matters

You will reuse this map for the rest of C32. Week 3 fills the Product Backlog with real INVEST stories; Week 4 estimates them; Week 5 runs the very Sprint cadence you drew here on a live GitHub Projects board. A team that can't be drawn on one page is a team that doesn't yet understand its own process — and now yours can.

---

When done: commit, push, and move to [Week 3 — Backlog & User Stories](../../week-03-backlog-and-user-stories/), where the Product Backlog you sketched here gets real items.
