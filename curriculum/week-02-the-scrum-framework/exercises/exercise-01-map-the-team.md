# Exercise 1 — Map the Team onto the Three Accountabilities

**Goal:** Given a described team, assign every person to exactly one Scrum accountability — Product Owner, Scrum Master, or Developers — and justify each in one sentence. By the end, spotting "who owns what" is automatic.

**Estimated time:** 35 minutes. **Do after:** Lecture 1.

## The scenario

**MapleLeaf Learning** builds a language-learning web app. Meet the eight people involved:

| # | Person | What they do day to day |
|---|--------|--------------------------|
| 1 | **Aisha** | Decides which features ship next, keeps the priority list, tells stakeholders "not this quarter." Has final say on scope. |
| 2 | **Ben** | Writes backend APIs. Also runs the standup and coaches the team on Scrum; clears blockers with IT. |
| 3 | **Chen** | Frontend developer. Builds the UI, writes component tests. |
| 4 | **Dae** | UX designer. Designs the flows and screens the team then builds. |
| 5 | **Priya** | The company's VP of Product. Sets yearly strategy; is *not* in the daily team. Aisha updates her monthly. |
| 6 | **Omar** | QA / test automation. Writes end-to-end tests, defines part of the Definition of Done. |
| 7 | **Lena** | Data engineer. Builds the pipeline feeding the app's progress analytics. |
| 8 | **Sam** | A stakeholder from Marketing who attends Sprint Reviews to give feedback. |

## Your task

In a scratch file `mapping.md`, produce a table with three columns: **Person**, **Accountability (or "not on the Scrum Team")**, **One-sentence justification.**

Rules to apply from Lecture 1:

- There is exactly **one** Product Owner and **one** Scrum Master.
- "Developers" = everyone on the team who helps build the Increment (not only programmers — designers, testers, data folks count).
- Some people in the list are **not on the Scrum Team at all** — mark them so and say why.
- A person can hold an accountability *and* also be a Developer (that's legal). If someone does, note it.

## Steps

1. For each person, ask: do they own **value** (PO), the **way of working** (SM), or building the **Increment** (Developer)? Or are they outside the team?
2. Write the one-sentence justification *first* — the label follows from it.
3. Count your Developers. Add up the whole Scrum Team. Is it ≤ 10? (It should be.)
4. Flag anyone who is a classic anti-pattern risk (e.g., someone outside the team who could turn into a "proxy" decision-maker).

## Expected result

Your `mapping.md` should conclude with a Scrum Team of a sensible size, exactly one PO, exactly one SM (who is also a Developer here), the builders correctly grouped, and the non-team people identified.

<details>
<summary>Answer key — try the whole thing first</summary>

| Person | Accountability | Why |
|--------|----------------|-----|
| Aisha | **Product Owner** | Owns priority, scope, and the "no" — the one person accountable for value. |
| Ben | **Scrum Master** (and a Developer) | Coaches Scrum and clears impediments = SM; also builds APIs, so also a Developer. Legal to hold both. |
| Chen | **Developer** | Builds the Increment (frontend + tests). |
| Dae | **Developer** | Designers who help build the Increment are Developers in Scrum's sense. |
| Priya | **Not on the Scrum Team** | A VP setting yearly strategy from outside; she's a stakeholder/manager, not the PO. Risk: if Aisha must clear every call with Priya, Aisha becomes a *proxy PO*. |
| Omar | **Developer** | QA/test automation builds and helps define the DoD — a Developer. |
| Lena | **Developer** | Data engineering for the product Increment = Developer. |
| Sam | **Not on the Scrum Team** | A Marketing stakeholder who attends the Review to give feedback — invited to the Review, not a team member. |

**Scrum Team:** Aisha (PO), Ben (SM + Dev), Chen, Dae, Omar, Lena (Devs) = **6 people.** Well within the ≤10 cap. Priya and Sam are stakeholders.

**Key traps:** (a) calling Priya the "real PO" — accountability sits with Aisha, the one on the team with actual authority; (b) excluding Dae/Omar/Lena from "Developers" because they don't write app code — wrong, the term is wide; (c) refusing to let Ben be both SM and Developer — that's allowed.

</details>

## Done when…

- [ ] Every one of the eight people has a label and a one-sentence justification.
- [ ] Exactly one PO and one SM are identified.
- [ ] The non-team stakeholders are correctly excluded, with reasons.
- [ ] You noted the *proxy PO* risk around Priya.
- [ ] Your total Scrum Team size is ≤ 10.

## Stretch

- Rewrite the scenario so it contains a **committee PO** anti-pattern, then say how you'd fix it.
- Ben is both SM and a Developer. Argue in three sentences for *and* against splitting those onto two people.
