# AI Equity Analyst

An AI analyst that reads an Indian company's investor presentations and earnings call
transcripts, then tells you whether the business is as good as management claims —
and backs every conclusion with an exact quote from the source documents.

It tells you **WHAT** is worth owning (business quality). Not **WHEN** or **at what
price** — timing, technicals, and market sentiment are your call.

## How it works

Drop in the investor presentations and earnings call transcripts of any Indian listed
company; the agent:

1. Fills a 33-question checklist covering profitability, growth quality, competitive
   position, and cash health.
2. Tracks whether management actually kept their past promises — what they said last
   quarter vs. what actually happened.
3. Writes a bull case and bear case where every claim cites the exact passage — and
   flags whether it's a **Hard** signal (a real number or specific commitment) or
   **Soft** (a vague opinion or hedged guidance).
4. Produces an execution ledger of promises vs. reality
   (management said X → reality → Delivered / Pending / Gap).

Every claim is traceable, e.g. `[Q3FY26 concall, CFO, on margins]` with a verbatim quote.

## Install

**Claude Code / claude.ai:** copy the `ai-equity-analyst/` folder into your skills
directory (e.g. `~/.claude/skills/`), or upload the packaged `.skill` file in
claude.ai settings.

Then in any chat:

```
Use the ai-equity-analyst skill. Here's the latest investor PPTs and concall
transcripts for {Company}.
[paste / attach documents]
```

If you name a company without documents, it will ask for them — it analyzes only the
source documents you provide, never from memory. The more quarters you provide, the
better the delivery tracking.

## Where to get the documents

- [www.bseindia.com](https://www.bseindia.com) — investor presentations, earnings
  updates, and concall transcripts (under Announcements)
- [www.screener.in](https://www.screener.in) — financials, concall transcripts, and
  key ratios

## Structure

```
ai-equity-analyst/
├── SKILL.md                       # the agent's workflow, rules, and scope
└── references/
    ├── checklist-framework.md     # the full 33-question quality checklist
    ├── reading-the-docs.md        # how to read filings, spot management spin,
    │                                and track promises
    └── output-template.md         # the exact report format + a worked example
```

## Disclaimer

Research and education only. **Not SEBI-registered investment advice.** Always verify
figures against primary filings and do your own work.
