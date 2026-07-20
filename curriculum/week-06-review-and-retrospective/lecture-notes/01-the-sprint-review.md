# Lecture 1 — The Sprint Review: a demo, not a status meeting

> **Duration:** ~1.5 hours. **Outcome:** You can run a Sprint Review that shows *working software* and pulls real feedback out of stakeholders — and you can spot, in ten seconds, when a "review" has quietly rotted into a status meeting.

## 1. Why the review exists at all

Everything in Scrum is a bet. You spent a sprint building things you *believed* were valuable. The Sprint Review is where you collect on that bet — or find out you were wrong while it's still cheap to change course.

The Scrum Guide is blunt about the purpose: the Sprint Review is held **to inspect the outcome of the Sprint and determine future adaptations**. It is a *working session*, not a presentation. The whole Scrum Team plus stakeholders look at what got done, talk about what changed in the world since planning, and decide together what to do next.

That last phrase — *decide together what to do next* — is the part teams skip. A demo where nobody's plan changes was a nice show, not a review.

The failure mode has a name in this course: the **status meeting**. In a status meeting, people take turns reporting percentages ("the API is 80% done") to a manager, no software runs, no stakeholder touches anything, and the backlog leaves exactly as it arrived. If that's your review, you are paying the cost of a meeting and getting none of the value.

## 2. Review vs. status meeting, side by side

| Dimension | Sprint Review (good) | Status meeting (bad) |
|-----------|----------------------|----------------------|
| **What's shown** | Working software, run live | Slides, percentages, burndown screenshots |
| **Who talks** | Whole team + stakeholders, two-way | One person reports up to a manager |
| **Who touches the product** | Stakeholders, ideally hands-on | Nobody |
| **Unit of "done"** | A backlog item that meets the Definition of Done | "Almost done", "90%", "just needs testing" |
| **Output** | An adapted Product Backlog + decisions | Notes nobody reads |
| **Emotional tone** | Curiosity — "what did we learn?" | Defensiveness — "am I in trouble?" |
| **The Product Owner's job** | Facilitate feedback, re-order the backlog | Approve/reject like a gate |

A quick diagnostic: **if no software ran, it wasn't a Sprint Review.** Write that on a sticky note.

## 3. "Working software" is a hard bar

The demo must run. Not a Figma mockup, not a slide of a screenshot, not `console.log` output narrated hopefully. Something a stakeholder could, in principle, click.

This is where the **Definition of Done (DoD)** earns its keep. An item is eligible to be shown only if it meets the DoD — tested, integrated, documented to whatever standard the team agreed. Showing half-done work invites two bad outcomes:

1. Stakeholders give feedback on things that will change anyway (wasted feedback).
2. "Done" quietly starts meaning "demoed", and quality debt compounds.

A useful rule: **demo from the same environment a user would hit** — a staging/preview deploy, not the developer's laptop with three terminals of local state. If your stack is on GitHub, a Vercel/Netlify preview URL or a deployed branch is perfect; anyone in the room can open it on their own phone.

```text
Bad:  "Here on my laptop, if I run these three services and seed the DB..."
Good: "Open review.ourapp.dev on your phone. Add an item to the cart. Notice it persists."
```

The second version invites the stakeholder's hands onto the product. Hands-on stakeholders give ten times the feedback of watching ones.

## 4. Who is in the room — and why

| Role | Why they're here |
|------|------------------|
| **Product Owner** | Owns the backlog; facilitates feedback and decides how it reshapes priorities. Not a gatekeeper stamping approve/reject. |
| **Developers** | Show the work, answer "how" and "what's the tradeoff" questions, hear the feedback directly (not filtered through a manager). |
| **Scrum Master** | Keeps it a working session, timeboxes, makes sure quiet stakeholders get heard. |
| **Stakeholders** | The reason the review exists. Real users, sponsors, adjacent teams, support, sales — whoever depends on or funds this product. |

The single most common review smell: **no actual stakeholders in the room.** If the only attendees are the delivery team, you have a glorified standup. Invite the people whose opinion can change the plan. One real user beats five polite colleagues.

## 5. A timeboxed agenda that works

Scrum caps the review at **4 hours for a one-month sprint** (scale down proportionally — for a two-week sprint, ~2 hours or less). Most healthy teams run it in **30–60 minutes**. Here is a reliable shape:

| Segment | Time (2-wk sprint) | What happens |
|---------|-------------------:|--------------|
| 1. Frame | 5 min | PO restates the Sprint Goal and what "success" meant this sprint. |
| 2. Demo | 20–30 min | Developers walk the *done* backlog items, live, ideally hands-on. |
| 3. Not done | 5 min | Honest word on what didn't finish and why — no theater. |
| 4. Feedback | 10–15 min | Stakeholders react; team captures it as backlog candidates, not promises. |
| 5. Context shift | 5 min | Market/budget/priority changes since planning. What's different now? |
| 6. Next | 5 min | PO sketches likely next priorities out loud (this is *not* Sprint Planning). |

```mermaid
flowchart TD
  A["Frame: restate sprint goal"] --> B["Demo: show done items live"]
  B --> C["Not done: honest gaps"]
  C --> D["Feedback: stakeholders react"]
  D --> E["Context shift: what changed"]
  E --> F["Next: PO sketches priorities"]
```
*The six-segment flow of a healthy Sprint Review agenda.*

Two boundaries people blur:

- The review is **not** where you commit to the next sprint's scope — that's Sprint Planning. The review *informs* it.
- The review is **not** the retrospective. Review = the *product*. Retro = the *process* (Lecture 2). Keep them separate even if they're back-to-back.

## 6. Facilitating feedback so it's actually useful

Raw stakeholder reactions come out messy: "I don't love the blue", "can it do X too", "this is great!". Your job is to convert reactions into **backlog candidates** without over-promising.

Techniques:

- **Show, then shut up.** Demo the item, then stop talking. Silence pulls out reactions. Junior teams narrate over the whole demo and get nothing back.
- **Ask open questions.** "What would you do with this?" beats "Does this look good?" (which only ever gets a polite yes).
- **Capture, don't commit.** Every request becomes a Product Backlog item candidate for the PO to prioritize *later* — never "sure, we'll add that next sprint" said live.
- **Separate signal from taste.** "This flow confused me" is signal. "Make the button green" is a proposed solution to an unstated problem — dig for the problem.

```text
Stakeholder: "Can you also export to PDF?"
Weak PO:     "Yeah we'll get that in next sprint."   ← commitment made in the hallway
Strong PO:   "Noted as a backlog candidate. What's the job the PDF does for you —
              printing, emailing, archiving? That tells me how to prioritize it."
```

Log every captured item somewhere durable — a GitHub issue with a `from:review` label is ideal, because it's traceable and lands straight on the board.

## 7. What comes *out* of a good review

A Sprint Review that worked produces artifacts, not just good vibes:

1. **An adapted Product Backlog** — re-ordered, with new candidate items from feedback.
2. **A shared, honest picture** of where the product actually is (what's done, what isn't).
3. **Decisions or open questions** for the PO to resolve before planning.
4. **Stakeholder trust**, banked. Regular, honest demos are how a team earns the latitude to work without micromanagement.

If, at the end, the backlog looks *identical* to how it looked before and no one's mental model changed, the review didn't do its job — investigate why (wrong people in the room? nothing really done? feedback not captured?).

## 8. Common anti-patterns

| Anti-pattern | Smell | Fix |
|--------------|-------|-----|
| **Status theater** | Slides, %-complete, no live software | Ban slides. Demo runs or it doesn't get shown. |
| **Approval gate** | PO "rejects" items like a boss | Reframe PO as feedback facilitator; DoD is the quality gate, not the PO's mood. |
| **Empty room** | Only the delivery team attends | Invite real stakeholders; make the demo worth their time. |
| **Demo-driven development** | Team hacks a fake happy path the night before | Demo from staging; only show DoD-complete work. |
| **One-way broadcast** | Team talks for 55 of 60 minutes | Budget half the time for stakeholder hands + reactions. |
| **Feedback into the void** | Great discussion, nothing captured | Every item → a labeled backlog candidate before people leave. |

## 9. Check yourself

- In one sentence, what is the Sprint Review *for*?
- Name three concrete differences between a Sprint Review and a status meeting.
- Why must demoed items meet the Definition of Done?
- Who, besides the Scrum Team, must be in the room — and what happens if they aren't?
- A stakeholder asks for a new feature mid-demo. What does a strong Product Owner say?
- What three artifacts should a good review leave behind?

If you can answer all six without scrolling up, move to Lecture 2 — the retrospective.
