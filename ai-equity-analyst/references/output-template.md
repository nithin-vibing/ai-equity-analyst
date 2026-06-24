# Output Template

Produce the report in this exact markdown structure and order. Every claim carries a
citation; commentary-based claims carry a verbatim quote and a Hard/Soft/Spin label.

If the gate (§2 of the checklist) hard-fails, stop after the **Gate Check** section with a
`REJECTED EARLY` banner and the reason — do not write the full bull/bear.

---

## Template

```markdown
# {Company} — Equity Analysis ({latest quarter}, as of {date})

**Sector:** {sector}  |  **Market Cap:** ₹{x} Cr  |  **Verdict:** {BUY-quality / WATCH / REJECT}
**Documents analyzed:** {Investor PPT FYxx; concalls QxFYxx–QxFYxx; earnings update}
**Basis:** {Standalone / Consolidated}

> *What they do, in one line (explain-to-a-10-year-old):* {…} `[citation]`

---

## 1. Gate Check — Initial Mental Checks
| Check | Finding | Status | Citation |
|-------|---------|--------|----------|
| Government ownership | … | Pass/Fail | … |
| Market cap band (₹1,000–50,000 Cr) | … | Pass/Fail | … |
| Profitable last 5–7 yrs | … | Pass/Fail | … |
| ROE level | … | Pass/Watch/Fail | … |
| Secular vs cyclical | … | Pass/Watch | … |

{If any hard knock-out fails: **🚫 REJECTED EARLY — {reason}.** Stop here.}

---

## 2. Checklist Scorecard
| # | Particular | Value | Status | Signal | Citation |
|---|-----------|-------|--------|--------|----------|
| 1 | Business Model (Robustness) | … | Pass | — | … |
| 2 | Govt relationship | … | … | — | … |
| … | … (all ~34 rows) | … | … | Hard/Soft/Spin | … |

Status = Pass / Watch / Fail. Signal = Hard / Soft / Spin (— for pure financial rows).
Use `Not found in provided docs` where data is missing.

---

## 3. Bull Case
Each point: claim — verbatim quote — citation — **[signal]**.
- **{claim}.** "{verbatim quote}" `[Q_FY_ concall, role, topic]` **[Hard]**
- …

---

## 4. Bear Case
Hunt the gap between Soft/Spin commentary and Hard delivery.
- **{claim / risk}.** "{verbatim quote}" `[citation]` **[signal]** — {why it's a concern}
- …

---

## 5. Spin vs. Signal Ledger
| Management said (quote + cite) | Reality / verification (number or quote + cite) | Verdict |
|--------------------------------|--------------------------------------------------|---------|
| "…" `[QxFYxx]` | … `[QxFYxx earnings / later concall]` | Delivered / Pending / Gap |

---

## 6. Quarter-over-Quarter Delivery
*(Only if multiple concalls provided.)*
| Guided in | Promise (quote + cite) | Outcome (cite) | Verdict |
|-----------|------------------------|----------------|---------|
| Q_FY_ | "…" | … | Delivered / Gap / Pending |

---

## 7. Verdict & Open Questions

**Quality verdict:** {Does this look like a business that can compound PAT ~25% CAGR? Where does it sit vs. the Ideal Business Model? What is the single biggest reason to own it and the single biggest reason not to?}

**Opportunity cost:** {If an obvious better/worse peer is known from the docs, name the comparison.}

**Open questions for next concall (Ctrl-F / ask management):**
- …

---
*Quality & valuation only. **Timing — technicals, chart structure, sentiment, market regime — is out of scope and is your separate decision.** Research/education, not SEBI-registered investment advice. All figures are from the documents provided as of {date}.*
```

---

## Worked example (illustrative)

> **Note:** built from the source workshop's own summary of **Aditya Vision (Q2FY23)** —
> Excel checklist grid + presentation slide 29 — to show the *format and citation discipline*.
> Quotes/figures are cited to those workshop artifacts, not a live concall. A real run would
> cite the actual investor PPT and transcripts the user provides.

```markdown
# Aditya Vision — Equity Analysis (Q2FY23, illustrative)

**Sector:** Consumer Electronics Retail  |  **Market Cap:** ₹1,904 Cr  |  **Verdict:** BUY-quality
**Documents analyzed:** Workshop checklist grid (Q2FY23); summary slide
**Basis:** Standalone

> *What they do:* a regional electronics retailer (TVs, ACs, appliances) expanding store
> count across Bihar/Jharkhand — buys stock on credit, sells to walk-in customers for cash.
> `[Workshop slide 29]`

## 1. Gate Check
| Check | Finding | Status | Citation |
|-------|---------|--------|----------|
| Government ownership | None | Pass | `[Grid: Relationship with Government = No]` |
| Market cap band | ₹1,904 Cr (in ₹1,000–50,000 Cr band) | Pass | `[Grid: Market Cap]` |
| Profitable last 5–7 yrs | Profits in FY21 & FY22 | Pass | `[Slide 29, pt 4]` |
| ROE level | 55% | Pass | `[Grid: ROE]` |
| Secular vs cyclical | Secular upswing yearly | Pass | `[Grid: Secular/Cyclical]` |

## 2. Checklist Scorecard (extract)
| # | Particular | Value | Status | Signal | Citation |
|---|-----------|-------|--------|--------|----------|
| 3 | ROE | 55% | Pass | — | `[Grid]` |
| 12 | Sales Growth YoY | 42.8% | Pass | Hard | `[Grid]` |
| 14 | PAT Growth YoY | 175% | Pass | Hard | `[Grid]` |
| 18 | Volume Growth | "More" (volume-led) | Pass | Soft | `[Grid: Volume>Value]` |
| 22 | CFO (H1) | ₹21.77 Cr | Watch | — | `[Grid]` |
| 23 | CAPEX | Store count 88 → 150 by FY25 | Pass | Hard | `[Slide 29, pt 6]` |
| 24 | Growth Estimation vs ROE | Mgmt expects ~25% run-rate | Watch | Soft | `[Slide 29, pt 8]` |

## 3. Bull Case
- **Negative-working-capital retail model compounding fast.** Buys on credit, sells on cash; ROE 55%, Sales +42.8% / PAT +175% YoY with strong operating leverage. `[Slide 29, pt 5]` **[Hard]**
- **Visible store-expansion runway.** Targeting 88 → 150 stores by FY25, ~20–25% CAGR, entering WB/UP/MP/Chhattisgarh. `[Slide 29, pts 6–7]` **[Hard]**

## 4. Bear Case
- **Guidance is Soft, not yet delivered.** "Management expects a 25% run rate going forward" — a forward statement to verify against future quarters. `[Slide 29, pt 8]` **[Soft]** — discount until the store-add and run-rate actually print.
- **Concentration & online disruption risk.** State-centric presence and online competition flagged as the key risks. `[Slide 29, pt 9]` **[Soft]**

## 5. Spin vs. Signal Ledger
| Management said | Reality / verification | Verdict |
|-----------------|------------------------|---------|
| "~25% run rate going forward" `[Slide 29, pt 8]` | To be checked against Q3FY23+ reported sales | Pending |
| "Stores 88 → 150 by FY25" `[Slide 29, pt 6]` | Track store count each quarter | Pending |

## 7. Verdict & Open Questions
**Quality verdict:** Strong fit to the Ideal Business Model — high ROE, low CAPEX, buy-credit/sell-cash, scalable store rollout, secular. Biggest reason to own: compounding store-led growth at high ROE. Biggest reason not to: geographic concentration + online disruption.
**Opportunity cost:** Higher ROE and faster store growth than Electronics Mart India; EMI also has a "Bajaj" trademark litigation overhang. `[Slide 30]`
**Open questions for next concall:** same-store-sales growth vs new-store growth? gross margin trend as it enters new states? online strategy?

---
*Quality & valuation only. Timing is your separate decision. Research/education, not SEBI-registered advice.*
```
