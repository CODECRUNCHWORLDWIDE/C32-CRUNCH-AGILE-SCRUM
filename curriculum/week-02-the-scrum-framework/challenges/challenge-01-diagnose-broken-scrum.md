# Challenge 1 — Diagnose the Broken "Scrum"

**Type:** Open-ended diagnosis. **Estimated time:** 60–90 minutes. **Do after:** all three lectures.

## Scenario

**Nimbus Software** insists it "does Scrum." Here's what actually happens, described by a frustrated new engineer:

> "We have two-week sprints, except they slip — last one ran three weeks because we weren't finished, and the one before was cut to one week because a demo got moved up.
>
> Our 'Product Owner' is really three people: the Head of Sales, the Head of Support, and a Product Manager. They argue about priorities in a weekly meeting and whatever wins that week goes to the top. Mid-sprint, Sales often barges in with 'urgent' new tickets the PM can't refuse.
>
> Standup is 45 minutes. We go around the room and each report our status to our engineering manager, who then reassigns work if he thinks someone's behind. If you're blocked, he tells you who to talk to and we move on.
>
> There's no Sprint Goal — the sprint is just 'whatever's in the sprint column.' Items get marked 'done' when the code is merged; testing and docs happen 'later,' usually never. We haven't shipped a working build to anyone outside the team in two months.
>
> We do a demo at the end, but only the team attends — stakeholders are 'too busy.' We've never held a retrospective; the manager says they're 'a waste of time, just tell me if something's wrong.'
>
> Our Scrum Master also runs three other teams and mostly just updates the Jira board for us."

## Your task

Write a diagnosis in `diagnosis.md` that:

1. **Lists every violation** you can find, grouped under **Accountabilities**, **Artifacts**, and **Events**. Aim for completeness — there are at least a dozen.
2. For **each** violation: name the specific Scrum principle it breaks (cite the accountability / artifact+commitment / event and time-box) and say, in one line, *why it hurts*.
3. **Prescribes a fix** for each — concrete, not "do Scrum properly."
4. Ends with a **"first three things I'd change on Monday"** — you can't fix everything at once; pick the three highest-leverage changes and justify the order.

## Constraints

- Every claim must trace to a specific piece of the framework from this week's lectures. "That feels wrong" is not a diagnosis; "no Sprint Goal, so the Sprint Backlog has no commitment and fragments into unrelated tickets" is.
- No inventing new problems not in the scenario — diagnose *what's there*.
- Keep it tight: one line per violation, one line per fix. This is a triage doc, not an essay.

## Hints

<details>
<summary>Where to look</summary>

- **Accountabilities:** How many POs are there supposed to be? Who's actually assigning the Developers' work, and is that self-management? Is the Scrum Master real or an afterthought?
- **Artifacts:** Is there a Sprint Goal? What does "done" mean here vs. the Definition of Done? Is there a real Increment leaving the building?
- **Events:** Is the Sprint a fixed length? Is the "standup" a Daily Scrum or a status-report-to-manager? Who attends the Review, and is it a conversation? Where's the Retrospective?
- Count the time-box violations specifically — two of them are blatant.

</details>

## How success is judged

| Dimension | Weak | Strong |
|-----------|------|--------|
| **Completeness** | Finds 4–5 obvious issues | Finds ~12+, across all three groups |
| **Precision** | "The PO is wrong" | "Three-person PO violates single-PO accountability → priority thrash, no one owns value" |
| **Fixes** | "Do Scrum right" | Concrete, specific, doable changes tied to each violation |
| **Prioritisation** | Lists everything as equally urgent | Picks the 3 highest-leverage first moves and defends the order |
| **Framework fluency** | Vague Agile vibes | Correctly cites accountabilities, commitments, events, time-boxes |

A great answer reads like something you could hand a real team lead and have them act on it Monday morning.
