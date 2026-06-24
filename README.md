# AI Equity Analyst

A Claude **skill** that reads an Indian listed company's investor presentation and ~1 year of
earnings-call (concall) transcripts, then produces a **citation-grounded bull-case and
bear-case report** by applying a fixed quality-investing checklist — and separates promoter
spin from verifiable signal.

It decides **WHAT** is worth owning (business quality + valuation context). It deliberately
does **not** decide **WHEN** to buy — timing, technicals, chart reading, and market sentiment
are a separate decision layer.

## How it works

You drop in the documents; the agent:

1. Runs an **initial gate** (market cap band, no government ownership, profitable history, ROE) and rejects weak ideas fast.
2. Fills a **~34-row checklist scorecard** (ROE, operating leverage, volume vs value growth, CFO vs PAT, CAPEX, moat, etc.).
3. Tracks **quarter-over-quarter delivery** — did management deliver on what they guided last quarter?
4. Writes a **bull case and bear case** where every claim cites the exact passage and carries a **Hard / Soft / Spin** label.
5. Produces a **spin-vs-signal ledger** (management said X → reality → Delivered/Pending/Gap).

Every claim is traceable, e.g. `[Q3FY26 concall, CFO, on margins]` with a verbatim quote.

## Install

**Claude Code / claude.ai (personal skills):** copy the `ai-equity-analyst/` folder into your
skills directory (e.g. `~/.claude/skills/`), or upload the packaged `.skill` file in claude.ai
settings.

Then in any chat:

```
Use the ai-equity-analyst skill. Here's the investor PPT and the last 4 concall transcripts for {Company}.
[paste / attach documents]
```

If you name a company without documents, it will ask for them — it analyzes only the source
documents you provide, never from memory.

## Where to get the documents

- **www.bseindia.com** — investor presentations, earnings updates, concall transcripts (Announcements)
- **www.screener.in** — financials, concall transcripts, and the headline ratios

## Structure

```
ai-equity-analyst/
├── SKILL.md                          # workflow, rules, citation discipline, scope boundary
└── references/
    ├── checklist-framework.md        # the full checklist: gate, 13 pillars, 34-row grid, hierarchy
    ├── reading-the-docs.md           # spin-vs-signal method, QoQ delivery tracking, Indian accounting tells
    └── output-template.md            # exact report format + worked example
```

## Credit

The investment checklist encoded here is adapted from the **Investment Checklist workshop by
Rajarshi Shome / Shome Partnership** (an educational initiative for retail investors). This
skill operationalizes that framework; it does not reproduce the workshop materials.

## Disclaimer

Research and education only. **Not SEBI-registered investment advice.** Always verify figures
against primary filings and do your own work.
