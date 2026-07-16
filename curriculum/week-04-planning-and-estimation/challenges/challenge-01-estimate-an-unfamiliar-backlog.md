# Challenge 1 — Estimate an unfamiliar backlog and defend it

**Time:** ~60 minutes. **Difficulty:** Medium.

## Scenario

You've just joined a team building an **inventory-management system for a chain of veterinary clinics** — a domain you know nothing about. It's your first refinement session. The Product Owner drops a backlog on you and says, "We need rough sizes by end of day so we can forecast the quarter." You cannot become a domain expert in an afternoon. You have to estimate anyway — and then **defend** the estimates when the PO pushes back.

This is the real skill. On a real team you routinely estimate work in a domain you only half-understand. The goal is not to be *right*; it's to estimate *responsibly* and to be explicit about what would change your mind.

## The backlog

Scale: **1, 2, 3, 5, 8, 13, 20**, plus **`?`**. There is **no reference story** given — establishing one is part of the challenge.

| # | Story |
|---|-------|
| A | Record a new animal patient (species, breed, owner, microchip ID). |
| B | Flag a medication as contraindicated for a species (e.g., a drug that's toxic to cats). |
| C | Generate a printable vaccination certificate as a PDF. |
| D | Sync inventory levels with an external veterinary-supply distributor's API. |
| E | Alert staff when a controlled-substance count doesn't reconcile at end of day. |
| F | Bulk-import 5 years of patient history from the clinic's old system (format: "we'll send you a spreadsheet"). |
| G | Add a search box that finds a patient by owner phone number. |

## Constraints

- You may **not** invent domain facts to make an item easy. If you don't know how contraindication data works, that uncertainty must show up in the estimate (higher points) or in a `?`.
- You must **pick and state your own reference story** from within this backlog before estimating the rest.
- Every estimate needs a written rationale **and** an explicit "what would change this number" note.
- At least one item should be a **`?` or a split recommendation** — some of these are not estimable as written.

## Hints

<details>
<summary>How to establish a reference with no history</summary>

Pick the item you understand *best* and that feels most "medium," and declare it your anchor (e.g., "Story A, record a patient, is a 3 — it's a standard create-form-with-validation"). Everything else is relative to that. You're allowed to bootstrap this way; it's exactly what a new team does.

</details>

<details>
<summary>Where the traps are</summary>

- **D (external API)** and **F (data import from an unknown format)** are uncertainty bombs. "We'll send you a spreadsheet" is a five-alarm unknown — you cannot size the cleanup without seeing the data.
- **B and E** hide *domain rules* (drug/species toxicity tables; controlled-substance reconciliation law) that carry compliance risk. Effort may be small; risk is not.
- **G** is almost certainly your smallest — it's a search box on data you already store.

</details>

## What to produce

In `estimates.md`:

1. Your chosen **reference story** and its point value, with justification.
2. A table: story, points (or `?`), rationale, and "what would change this number."
3. A short **"biggest risks"** paragraph naming the two items you're least confident about and what you'd do to de-risk them (spike? split? get a domain expert in the room?).
4. A **defense drill**: for three of your estimates, write the PO's likely objection ("Why is F a 13? It's just an import!") and your one-paragraph response.

## How success is judged

| Criterion | What "strong" looks like |
|-----------|--------------------------|
| Responsible sizing | Uncertainty visibly raises numbers; unknowables become `?`/spikes, not fake precision |
| Reference discipline | A stated anchor, and every estimate is relative to it |
| Risk awareness | You correctly flag D and F (and the compliance angle on B/E) as the danger zone |
| Defensibility | Your responses to PO pushback are calm, evidence-based, and name assumptions |
| Intellectual honesty | You never pretend to know domain facts you don't |

The best submissions estimate *confidently* while being *loud* about what they don't know. That combination — decisive but honest — is exactly what a team wants from an estimator.

## Submission

Commit `estimates.md` to your portfolio under `c32-week-04/challenge-01/`.
