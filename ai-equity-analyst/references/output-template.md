# Output Template

Produce the report in this structure and order. Every claim carries a citation;
commentary-based claims carry a verbatim quote and a Hard/Soft label.

**Keep it tight.** This is a decision tool, not an essay — surface the verdict and the few
things that actually move it. Concretely:
- **Don't print all 38 scorecard rows.** Show a short financial snapshot, then list only the rows that are **Watch/Fail** (with citation + one-line why). State that the rest pass.
- **Cap Bull and Bear at ~5 bullets each** — the most decision-relevant ones, one line each.
- **One quote per claim, not three.** Trim management waffle to the operative phrase.
- No restating the same point across sections. If the user wants the full grid or more depth, they'll ask.

---

## Template

```markdown
# {Company} — Equity Analysis ({latest quarter}, as of {date})

**Sector:** {sector}  |  **Market Cap:** ₹{x} Cr  |  **Verdict:** {BUY-quality / WATCH / REJECT}
**Documents analyzed:** {Investor PPT FYxx; concalls QxFYxx–QxFYxx; earnings update}
**Basis:** {Standalone / Consolidated}

> *What they do, in one line (explain-to-a-10-year-old):* {…} `[citation]`

**Management tone:** {Extraordinarily optimistic / Cautiously optimistic / Defensive / Evasive / Neutral} — {one sentence: what's driving the tone and whether the numbers back it up}

---

## 1. Gate Check — Initial Mental Checks
| Check | Finding | Status | Citation |
|-------|---------|--------|----------|
| Government ownership | … | Pass/Fail | … |
| Market cap band (₹1,000–50,000 Cr) | … | Pass/Fail | … |
| Recently profitable (short history OK) | … | Pass/Fail | … |
| ROE level | … | Pass/Watch/Fail | … |
| Secular vs cyclical | … | Pass/Watch | … |

---

## 2. Snapshot & Scorecard
**Financials:** Sales ₹{x} Cr ({+y}% YoY) · PAT ₹{x} Cr ({+y}% YoY) · OPM {x}% · ROE {x}% · ROCE {x}% · CFO ₹{x} Cr · Mcap ₹{x} Cr `[citations]`

Then the checklist verdict in one line, and **only the rows that warrant attention**:

| Checklist row | Value | Status | Signal | Citation |
|---|---|---|---|---|
| {only Watch/Fail rows} | … | Watch/Fail | Hard/Soft | … |

*All other checklist rows: Pass.* (Full 38-row grid available on request.) Use `Not found in provided docs` only if a gap couldn't be filled via enrichment.

---

## 3. Bull Case  *(max ~5)*
- **{claim}.** "{operative quote}" `[citation]` **[signal]**

## 4. Bear Case  *(max ~5 — hunt the Soft-vs-Hard gap)*
- **{claim / risk}.** "{operative quote}" `[citation]` **[signal]** — {one-line why}

---

## 5. Promise vs. Delivery
*(Backward-looking — only if multiple quarters provided. Two tracks: financial numbers (which can be managed) and strategic commitments (which are harder to disguise).)*

**Track A — Financial**
| Management said | What happened | Verdict |
|---|---|---|
| Revenue / margin / cash guidance `[earlier QxFYxx]` | Actual result `[later QxFYxx]` | Delivered / Pending / Gap |

**Track B — Strategy & Capability**
| Announced | What happened | Verdict |
|---|---|---|
| Plant / fleet / store / product launch `[QxFYxx]` | Actual status — on time? at cost? `[QxFYxx]` | On track / Delayed / Dropped |

---

## 6. Latest Guidance & Outlook
*(Forward-looking — the **most recent** quarter's guidance only. This is what to track next quarter; pair it against §5's track record to judge how much to trust it.)*

{One paragraph: the forward story in plain prose — where management says the business is going, the headline targets, and the one or two mechanisms they're betting on. Write it the way a sharp analyst would summarise it to a colleague. Specific numbers woven in. End with a single sentence on how much to trust it, given the §5 track record.}

- **Revenue / growth:** {latest number or range} `[latest QxFYxx]`
- **Margins / PAT:** {latest} `[cite]`
- **Expansion / capex / capacity:** {latest plan + timeline} `[cite]`
- **Other targets:** {debt, cash flow, mix, exports, etc.} `[cite]`

---

## 7. Verdict & Open Questions
**Verdict:** {BUY-quality / WATCH / REJECT} — {2–3 sentences: can it compound PAT ~25%? fit vs Ideal Business Model? the single biggest reason to own and not to own.}

**Opportunity cost:** {better/worse peer comparison if available, else note none provided.}

**Open questions for next concall:**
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
> count across Bihar/Jharkhand — buys stock on credit, sells to walk-in customers for cash. `[Workshop slide 29]`

## 1. Gate Check
Govt ownership: None ✓ · Mcap ₹1,904 Cr (in band) ✓ · Recently profitable (FY21/22) ✓ · ROE 55% ✓ · Secular ✓ → **Gate clear.** `[Grid; Slide 29]`

## 2. Snapshot & Scorecard
**Financials:** Sales +42.8% YoY · PAT +175% YoY · ROE 55% · CFO (H1) ₹21.77 Cr · Mcap ₹1,904 Cr `[Grid]`

| Checklist row | Value | Status | Signal | Citation |
|---|---|---|---|---|
| CFO vs PAT | H1 CFO ₹21.77 Cr | Watch | — | `[Grid]` |
| Growth estimate | Mgmt ~25% run-rate (forward) | Watch | Soft | `[Slide 29, pt 8]` |

*All other rows: Pass* (volume-led growth, negative working capital, store runway, low capex).

## 3. Bull Case
- **Negative-WC model compounding fast.** Buys on credit/sells on cash; ROE 55%, PAT +175% YoY, strong operating leverage. `[Slide 29, pt 5]` **[Hard]**
- **Visible store runway.** 88 → 150 stores by FY25 (~25% CAGR), entering new states. `[Slide 29, pts 6–7]` **[Hard]**

## 4. Bear Case
- **Growth guidance unproven.** "~25% run rate going forward" — verify before trusting. `[Slide 29, pt 8]` **[Soft]**
- **Concentration + online disruption.** State-centric; online competition. `[Slide 29, pt 9]` **[Soft]**

## 5. Promise vs. Delivery

**Track A — Financial**
| Management said | What happened | Verdict |
|---|---|---|
| "~25% run rate going forward" `[Slide 29, pt 8]` | Check vs Q3FY23+ reported sales | Pending |

**Track B — Strategy & Capability**
| Announced | What happened | Verdict |
|---|---|---|
| 88 → 150 stores by FY25 `[Slide 29, pt 6]` | Track store count each quarter | Pending |

## 6. Latest Guidance & Outlook *(Q2FY23 — to track)*
- **Stores:** 88 → 150 by FY25 (~20-25% CAGR), new states (WB/UP/MP/Chhattisgarh) `[Slide 29, pts 6-7]`
- **Growth:** ~25% run-rate going forward `[Slide 29, pt 8]`
- **Tone:** confident, single-quarter track record — verify next quarter before fully trusting.

## 7. Verdict & Open Questions
**Verdict: BUY-quality.** Strong fit to the Ideal Business Model (high ROE, low capex, buy-credit/sell-cash, scalable, secular). Own it for compounding store-led growth at high ROE; the watch-out is geographic concentration + online disruption.
**Opportunity cost:** beats Electronics Mart India on ROE and store growth; EMI also has a "Bajaj" trademark overhang. `[Slide 30]`
**Open questions:** same-store vs new-store growth? margin trend in new states? online strategy?

---
*Quality only. Timing is your separate decision. Research/education, not SEBI-registered advice.*
```
