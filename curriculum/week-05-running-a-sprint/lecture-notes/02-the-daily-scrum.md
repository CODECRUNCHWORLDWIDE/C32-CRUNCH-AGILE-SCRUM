# Lecture 2 — The Daily Scrum, Its Anti-Patterns, and WIP Limits

> **Duration:** ~2 hours. **Outcome:** You can explain what the Daily Scrum is *for* (planning the next day toward the Sprint Goal), recognize and defuse the four most common anti-patterns, and apply a work-in-progress limit to make a team finish work instead of just starting it.

## 1. The meeting everybody gets wrong

The Daily Scrum — "standup," "the daily," "morning sync" — is the most-run and most-misunderstood event in Scrum. Nearly every team holds one. Most hold a *status meeting* wearing a standup's clothes. This lecture is about the difference.

Here's the Scrum Guide's actual definition, paraphrased: a **15-minute event for the Developers**, held at the same time and place every working day, whose **purpose is to inspect progress toward the Sprint Goal and adapt the plan for the next day of work.** Read that twice. Two words do all the work: **for the Developers**, and **the next day.**

- **For the Developers** means it is *their* planning meeting. It is not a report to a manager, a Scrum Master, or a Product Owner. Those people may attend, but they attend as guests, not as an audience being briefed.
- **The next day** means it looks *forward*. A standup that only recounts yesterday is an accountability ritual, not a planning session.

## 2. What the Daily Scrum is actually for

Strip away the ceremony and the standup exists to answer one question as a team: **"Given where we are, what is the smartest thing to do in the next 24 hours to protect the Sprint Goal?"**

That question implies three activities:

| Activity | Looks like |
|----------|-----------|
| **Inspect** | Compare real progress against the plan. Are we on a line that reaches the goal by sprint end? |
| **Adapt** | Re-plan the day. Move people to where the goal is at risk. Re-order work. |
| **Surface impediments** | Name blockers loudly enough that someone commits to clearing them *after* the meeting. |

Notice what is *not* on the list: proving you worked, getting permission, solving the problem live. The standup **surfaces** problems; it does not **solve** them (more on that in Section 4).

## 3. The three-question format — and why it's a trap

You have probably seen the classic script:

1. What did I do yesterday?
2. What will I do today?
3. What's blocking me?

The 2017 Scrum Guide suggested it; the 2020 Guide **deliberately removed it** because teams turned it into a curse. The three questions are not wrong, but read literally they produce **status theatre**: each person recites their personal update to the facilitator, one at a time, and nobody actually re-plans. The information flows *to the front of the room* instead of *around the team*.

The fix is to reframe around the **work**, not the **people**. Instead of going person-by-person, **walk the board right-to-left** (from "Done" back toward "To Do") and ask about each *item*:

- What does this item need to move one column right today?
- Who's the best person to push it, and does anything block it?
- Is anything here stuck, and is it endangering the goal?

This is the single highest-leverage change most teams can make to their standup. It shifts the meeting from "twelve status reports" to "one shared plan for the day," and it naturally exposes items that have sat untouched for three days — the ones a person-by-person round would happily hide.

```mermaid
flowchart LR
  D["Done"] --> IR["In Review"] --> IP["In Progress"] --> TD["To Do"]
```
*The standup's discussion order — start near Done and walk back, not person by person.*

## 4. The four anti-patterns (and how to defuse each)

| Anti-pattern | What it looks like | Why it's harmful | Defuse it by… |
|--------------|--------------------|--------------------|---------------|
| **Status theatre** | Everyone reports to the Scrum Master / manager; heads point at one person | No re-planning happens; it's an audit, not a plan | Walk the board, not the roster. Facilitator asks the *team*, not each individual. Ideally the SM says nothing. |
| **The manager stand-up** | A boss runs it, asks pointed "why isn't X done?" questions | Fear replaces honesty; blockers stay hidden | It's the Developers' meeting. Managers observe silently or don't attend. Make it safe to say "I'm stuck." |
| **The rabbit-hole** | Two people start solving a bug in detail; eight people watch | Wastes 8 people's time; blows the 15-minute box | "Let's take that after" — park it in a **parking lot** list and the interested parties meet right after. |
| **The zombie standup** | Mechanical recital, no eye contact, no decisions, same every day | The team has stopped caring; it's cargo-cult | Change the format (walk the board), rotate the facilitator, or ask "what would we do differently if the goal were at risk?" |

Two supporting rules make all four easier to defuse:

- **The parking lot.** Keep a visible list. When a conversation goes deep, someone says "parking lot," it gets written down, and the meeting moves on. Right after standup, only the people who care stay for the deep dive. This one habit saves more time than any other.
- **Timebox out loud.** 15 minutes, hard. If you consistently blow it, that's a signal — usually too many people, or rabbit-holing. Standing up (hence "standup") is a physical timebox: people don't want to stand for 40 minutes.

## 5. What to *listen* for

A good facilitator isn't tracking whether everyone spoke. They're listening for signals that the goal is at risk. Train your ear for these:

| You hear… | It might mean… | You might respond… |
|-----------|----------------|--------------------|
| "Still working on the same thing as yesterday" (twice+) | The item is stuck or too big | "What does it need? Should we split it or swarm it?" |
| "I finished mine, not sure what's next" | Idle capacity while other items are blocked | "Item X is stuck — can you swarm it?" (see WIP, Section 6) |
| "I'll get to it once I finish these other three" | One person juggling too much WIP | "Which one moves the goal? Finish that; drop the rest for now." |
| "Blocked on the design / on ops / on approval" | An impediment the SM must clear | Assign an owner + a follow-up *today*, don't let it float. |
| Silence about a whole column of the board | Work nobody's touching | Point at it: "Nothing's moved here in three days — what's going on?" |

The meta-skill: **listen for the goal, not for effort.** Busy people who are all working hard on the wrong things is exactly the failure a standup is supposed to catch.

## 6. WIP limits: stop starting, start finishing

Here is the counter-intuitive engine room of this lecture. Teams instinctively **start** many things at once — it *feels* productive, everyone's busy. But value is only delivered when something is **finished**. Six items each 80% done deliver **zero** value. Three items finished and two started deliver **three items of value.**

**Work-in-progress (WIP)** is the number of items being actively worked at once. A **WIP limit** caps it. The rallying cry, from the Kanban world (you'll go deeper in Week 8): **"Stop starting, start finishing."**

Why limiting WIP works:

1. **Less context-switching.** Every parallel task carries a switching tax. Fewer parallel tasks, more actual throughput.
2. **Faster feedback.** Finished work can be reviewed, tested, and demoed. Half-finished work can't. Finishing sooner means learning sooner.
3. **Bottlenecks become visible.** When "In Review" hits its limit and nobody can pull new work, the team is *forced* to notice the review queue is the constraint — and swarm it.
4. **Finishing beats starting for the goal.** A Sprint Goal is met by *done* increments, not by *in-progress* ambition.

### A tiny model

Little's Law, informally: **the more things you have in progress, the longer each one takes to finish.** If your "In Progress" column routinely holds eight cards for a four-person team, most cards are aging while nobody touches them. Cap "In Progress" at, say, `team size` or `team size + 1`, and watch cycle time drop.

```
No limit:   [In Progress: 🟦🟦🟦🟦🟦🟦🟦🟦]  → everything half-done, nothing ships
WIP ≤ 4:    [In Progress: 🟦🟦🟦🟦]  [Done: ✅✅✅]  → a steady stream of finished work
```

### Swarming

The natural partner of a WIP limit is **swarming**: when an item is blocked or when someone finishes and the WIP limit blocks them from starting something new, they go *help finish* an in-progress item rather than starting a fresh one. "Finish what's started before you start something new" is the whole discipline in one sentence.

```mermaid
flowchart TD
  A["Developer finishes a task"] --> B{"Is the WIP limit reached"}
  B -- Yes --> C["Swarm an in-progress item instead of starting new"]
  B -- No --> D["Pull the next item from the Sprint Backlog"]
```
*What a developer does next once WIP limits are in play.*

We enforce WIP limits concretely on the GitHub Projects board in Lecture 3 (and GitHub even supports a column item-limit).

## 7. Remote and async standups

Not every team shares a room or a timezone. The purpose doesn't change; the mechanics do:

- **Same-time video:** works well up to ~6 people. Screen-share the board and walk it right-to-left, exactly as in person.
- **Async written standup:** each Developer posts a short update in a channel by a set time, framed around *the board and the goal* ("CHECKOUT-12 moved to review, needs a reviewer; CHECKOUT-18 blocked on staging"). The Scrum Master scans for stuck items and blockers, then pulls the right people into a short live call only if needed.
- **Trap to avoid:** async standups decay into status theatre even faster than live ones, because nobody re-plans. Keep the focus on *items that aren't moving*, not on *what everyone did*.

## 8. Check yourself

- In one sentence, what is the Daily Scrum *for*?
- Why did the 2020 Scrum Guide drop the three-question format? What do you replace it with?
- Whose meeting is it? What should the Scrum Master ideally do during it?
- Name the four anti-patterns and give a one-line defuse for each.
- A teammate says "still on the same task as yesterday" for the second day running. What do you say?
- Explain "stop starting, start finishing" to someone who thinks starting more work is more productive.
- What is swarming, and when does a WIP limit trigger it?

If you can answer all seven, move to Lecture 3.

## Further reading

- **The 2020 Scrum Guide — "The Daily Scrum":** <https://scrumguides.org/scrum-guide.html>
- **Atlassian Agile Coach — "Stand-ups for Agile teams":** <https://www.atlassian.com/agile/scrum/standups>
- **"Stop Starting, Start Finishing!" — Arne Roock (LeanKanban):** <https://leankanban.com/stop-starting-start-finishing/>
- **Henrik Kniberg — "The Daily Cocktail Party" (why WIP hurts):** <https://blog.crisp.se/2009/06/26/henrikkniberg/1246053060000>
