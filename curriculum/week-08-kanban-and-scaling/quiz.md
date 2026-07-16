# Week 8 — Quiz

Twelve questions. Lectures closed. Aim for 10/12 before you call the course done.

---

**Q1.** Which is a *core* Kanban practice?

- A) Hold a fixed two-week sprint.
- B) Limit work-in-progress.
- C) Appoint a Scrum Master.
- D) Estimate every item in story points.

---

**Q2.** The Kanban mantra "stop starting, start finishing" exists mainly because:

- A) Starting work is technically harder than finishing it.
- B) Value is delivered only when work is *finished*, so a pull system optimizes the thing that matters.
- C) Managers dislike seeing work in progress.
- D) It's faster to type.

---

**Q3.** Which is a genuine difference between Kanban and Scrum?

- A) Only Scrum puts work on a visible board.
- B) Kanban has no prescribed roles or fixed-length timeboxes; Scrum does.
- C) Only Kanban limits work-in-progress.
- D) Scrum is Agile and Kanban is not.

---

**Q4.** The difference between **lead time** and **cycle time** is:

- A) There is none; they're synonyms.
- B) Lead time starts when the customer *requests*; cycle time starts when the team *begins work*.
- C) Cycle time includes deployment; lead time does not.
- D) Lead time is measured in points; cycle time in days.

---

**Q5.** Your lead time is 25 days but your cycle time is 3 days. The most likely problem is:

- A) Developers are slow.
- B) Items sit in the backlog for a long time before anyone starts them (a queue/prioritization problem).
- C) The deployment pipeline is broken.
- D) WIP limits are too low.

---

**Q6.** **Throughput** is:

- A) The number of items started per week.
- B) The number of items finished per unit of time.
- C) The average size of an item in points.
- D) The number of items currently in progress.

---

**Q7.** Little's Law, in the form most useful for reasoning about WIP limits, is:

- A) `Throughput = WIP × Cycle Time`
- B) `Cycle Time = WIP ÷ Throughput`
- C) `WIP = Cycle Time ÷ Throughput`
- D) `Lead Time = Cycle Time + Throughput`

---

**Q8.** A team ships 5 items/week and holds 20 in progress. If they cut WIP to 10 with throughput unchanged, cycle time goes from about:

- A) 4 weeks to 2 weeks.
- B) 2 weeks to 4 weeks.
- C) 4 weeks to 4 weeks (no change).
- D) 20 weeks to 10 weeks.

---

**Q9.** On a cumulative flow diagram, a band that **widens steadily** over time indicates:

- A) Healthy, stable flow.
- B) Work piling up in that stage — a bottleneck.
- C) Throughput increasing.
- D) The team took a holiday.

---

**Q10.** Why report the **85th-percentile** cycle time instead of the average?

- A) It's always a smaller number, which looks better.
- B) Cycle-time distributions are right-skewed; the average hides the slow tail, and a percentile is a promise you can actually keep.
- C) Averages can't be computed in a spreadsheet.
- D) Percentiles don't require any data.

---

**Q11.** **Scrumban** is best described as:

- A) Scrum with longer sprints.
- B) A hybrid: a useful cadence/retro from Scrum plus per-column WIP limits, continuous pull, and flow metrics from Kanban.
- C) Kanban with a Scrum Master added.
- D) A scaling framework for large enterprises.

---

**Q12.** Which statement about scaling frameworks is the honest one?

- A) SAFe is strictly better than LeSS for every company.
- B) A scaling framework can coordinate healthy teams but won't fix a broken engineering culture or decouple a tangled architecture.
- C) LeSS scales to hundreds of teams more easily than SAFe.
- D) Adopting any scaling framework guarantees faster delivery.

---

## Answer key

<details>
<summary>Reveal after attempting</summary>

1. **B** — limiting WIP is a core practice (with visualize work and manage flow). Sprints, Scrum Masters, and story points are Scrum, not Kanban.
2. **B** — value is realized only on *finish*; a pull system can't start new work until something finishes, so it optimizes finishing.
3. **B** — Kanban prescribes no roles and no timeboxes. Both frameworks use boards, both limit WIP (differently), and both are Agile.
4. **B** — the only difference is the start clock: request (lead) vs. work-start (cycle). The gap between them is queue time.
5. **B** — a huge lead-time/cycle-time gap is a backlog queue problem. The fix is intake and prioritization, not faster typing.
6. **B** — items *finished* per unit time. Items in progress is WIP; items started is arrivals.
7. **B** — `Cycle Time = WIP ÷ Throughput`. This is why cutting WIP (at fixed throughput) cuts cycle time.
8. **A** — `20/5 = 4` weeks → `10/5 = 2` weeks. Half the WIP, half the cycle time.
9. **B** — a widening band means arrivals into that stage outpace departures: a bottleneck.
10. **B** — skewed distributions make the average misleading; the 85th percentile is a service-level expectation you keep 85% of the time.
11. **B** — Scrumban keeps a useful Scrum cadence and adds Kanban's WIP limits, continuous pull, and flow metrics.
12. **B** — frameworks coordinate healthy teams; they don't manufacture culture or fix architecture. None guarantees speed.

</details>

**Scoring:** 10+ — you've got it; finish the capstone with confidence. 7–9 — re-read the lecture behind each miss. <7 — re-read all three lectures before the capstone; this is the material a job will test.
