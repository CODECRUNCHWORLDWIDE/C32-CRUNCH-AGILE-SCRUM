# Week 8 — Resources

Free and public unless noted. Each link has a one-line "why this."

## Kanban — the primary sources

- **The Kanban Guide (Kanban University / David J. Anderson lineage)** — the canonical, concise definition of the practices: <https://kanban.university/kanban-guide/>
  *Why:* the closest thing to a normative spec for the Kanban Method; read it once end to end.
- **Atlassian Agile Coach — Kanban** — a clean, practical explainer with board examples: <https://www.atlassian.com/agile/kanban>
  *Why:* the fastest way to see WIP limits and columns applied to software teams.
- **"Kanban vs. Scrum" — Atlassian** — a balanced side-by-side: <https://www.atlassian.com/agile/kanban/kanban-vs-scrum>
  *Why:* reinforces Lecture 1's comparison table with a second voice.

## Flow metrics — go deep here

- **ActionableAgile / Daniel Vacanti** — the standard modern treatment of flow metrics and forecasting: <https://actionableagile.com/>
  *Why:* the source most working practitioners cite for cycle time, throughput, and percentile-based forecasting.
- **"When Will It Be Done?" — Daniel Vacanti** (book, not free but widely summarized) — the practitioner's bible on predictability without estimates.
  *Why:* if one book changes how you think about "when's it done," it's this one.
- **GitHub Docs — Insights from your project** — how to chart status over time on a free GitHub Project: <https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project>
  *Why:* you can build a rough cumulative flow view with the tools you already have.
- **Little's Law (Wikipedia)** — the queueing-theory background: <https://en.wikipedia.org/wiki/Little%27s_law>
  *Why:* the assumptions section is worth reading so you don't oversell the law.

## Choosing a process

- **The Scrum Guide** — the Scrum baseline you're comparing against: <https://scrumguides.org/>
  *Why:* short, free, authoritative; re-skim it so the comparison is fair.
- **"Scrumban" overview — Atlassian** — the hybrid, explained: <https://www.atlassian.com/agile/kanban/scrumban>
  *Why:* the honest hybrid is often the right answer; see it named and defined.

## Scaling — read the primary sources, then the critics

- **Scaled Agile Framework (SAFe) — official** — the full framework, from the source: <https://scaledagileframework.com/>
  *Why:* form your own opinion from the primary material, not from hot takes.
- **Large-Scale Scrum (LeSS) — official** — the "scale by descaling" framework: <https://less.works/>
  *Why:* the minimalist counterpoint to SAFe; the principles page is the fast read.
- **Scrum@Scale Guide — official** — the fractal Scrum-of-Scrums approach: <https://www.scrumatscale.com/scrum-at-scale-guide/>
  *Why:* short, and the two-cycle (SM/PO) split is a genuinely useful idea.
- **Atlassian — "Agile at scale"** — a vendor-neutral-ish overview of the landscape: <https://www.atlassian.com/agile/agile-at-scale>
  *Why:* a map before you dive into any one framework.

## Tools you'll actually use (all free)

- **GitHub Projects (Projects v2)** — boards, WIP-style workflows, insights, on a free account: <https://docs.github.com/en/issues/planning-and-tracking-with-projects>
- **Google Sheets / LibreOffice Calc** — for the flow-metrics computations and CFD chart.
- **Mermaid** — quick diagrams (boards, CFD sketches) in a markdown file: <https://mermaid.live/>

## Glossary

| Term | Definition |
|------|------------|
| **Kanban** | A pull-based method: visualize work, limit WIP, manage flow. No prescribed roles or timeboxes. |
| **WIP** | Work-in-progress — items started but not finished. Capped per column in Kanban. |
| **WIP limit** | The maximum number of items allowed in a column at once. The engine of Kanban. |
| **Pull system** | Work is pulled in only when capacity frees up, vs. a push system that assigns regardless of load. |
| **Lead time** | Time from *request* to *delivery*. The customer's clock. |
| **Cycle time** | Time from *work start* to *delivery*. The team's clock. |
| **Throughput** | Items finished per unit of time. Velocity's honest, estimate-free cousin. |
| **Little's Law** | `Cycle Time = WIP ÷ Throughput` (for a stable system). Why limiting WIP speeds delivery. |
| **Cumulative flow diagram (CFD)** | A stacked chart of items per state over time; band width = WIP, band slope = rate. |
| **Scrumban** | A hybrid: Scrum cadence/retro plus Kanban WIP limits, pull, and flow metrics. |
| **SAFe** | Scaled Agile Framework — prescriptive enterprise scaling via Agile Release Trains and PI Planning. |
| **LeSS** | Large-Scale Scrum — scale by *descaling*; one backlog, one PO, minimal new structure. |
| **Scrum@Scale** | Scale by fractal repetition — a Scrum-of-Scrums coordinating teams. |

---

*Broken link? Open an issue or PR.*
