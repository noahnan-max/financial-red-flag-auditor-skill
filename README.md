# Financial Red Flag Auditor Skill

A reusable agent skill for auditing listed-company financial reports, scoring financial quality, and producing structured red-flag analysis reports.

中文名可以理解为：上市公司财报排雷 Skill。它把“读年报找风险”整理成一个可复用的 agent workflow：先收集官方披露，再做数据校验和会计可比性检查，然后按 15 维评分体系生成问题卡，最后输出 Markdown/HTML 报告。

## What It Does

Use this skill when you want an agent to analyze a listed company for:

- annual-report or interim-report red flags
- financial quality scoring
- earnings-management risk signals
- asset quality, profit quality, and cash-flow quality
- parent-company vs consolidated-report differences
- related-party, governance, debt, goodwill, receivables, inventory, capex, or disclosure risks
- a standardized 财报排雷 report

This is not a valuation or stock-picking skill. It is a financial-report credibility and risk-verification workflow.

## Installation

Clone this repository into your agent's skills directory:

```bash
git clone https://github.com/noahnan-max/financial-red-flag-auditor-skill.git ~/.codex/skills/annual-report-red-flag-auditor
```

If your agent uses another skill path, clone it there instead. The important part is that the folder contains `SKILL.md` at the skill root.

## Trigger

Explicit invocation:

```text
$annual-report-red-flag-auditor
```

Example prompts:

```text
Use $annual-report-red-flag-auditor to analyze this listed company annual report for financial red flags and produce a polished HTML report.
```

```text
请用财报排雷流程分析这家上市公司最近 5 年年报，给出财务质量评分、核心风险问题卡和 HTML 报告。
```

The skill should also trigger naturally for requests about annual-report red flags, financial quality scoring, earnings management, asset quality, profit quality, cash-flow quality, related-party risk, or standardized 财报排雷 reports.

## Workflow

1. Build an evidence pack.
   Collect 5-10 years of annual reports when possible, latest interim reports, audit reports, accounting policy changes, related-party disclosures, guarantees, litigation, pledges, regulatory inquiries, penalties, restatements, and auditor changes.

2. Understand the business before scoring.
   Map revenue model, products, customers, suppliers, channels, geography, capacity, pricing, cost drivers, and industry cycle.

3. Run deterministic red-flag rules.
   Screen for clues such as profit-cash-flow divergence, abnormal receivables, inventory pressure, goodwill impairment risk, capitalized R&D, debt pressure, parent/consolidated differences, and related-party exposure.

4. Validate data and source hierarchy.
   Official filings are the final authority. Structured data tools may speed up the work, but core metrics must be reconciled to official disclosures.

5. Check accounting comparability.
   Review accounting policy changes, estimate changes, new standard adoption, prior-period corrections, presentation changes, and restatements before interpreting anomalies.

6. Apply hard gates.
   Severe audit opinions, major restatements, regulatory findings, serious internal-control issues, or other hard red lights can cap the final rating.

7. Score 15 domains.
   Use the 100-point system in `references/scoring-system.md`. Score by evidence, not vibes.

8. Generate issue cards.
   For each P0/P1/P2 risk signal, create an issue card with trigger evidence, business explanation test, accounting explanation test, cash-flow test, asset-side trace, likely causes, verification steps, and score impact.

9. Run severe-conclusion review.
   If the conclusion is severe, run a red-team review and soften wording unless official evidence supports stronger claims.

10. Write a long-form report.
    The preferred output is not a thin dashboard. It should include global judgment, three-statement synthesis, account-level red-flag map, issue cards, scoring explanation, follow-up checklist, and source appendix.

11. Export deliverables.
    Default output is a standalone HTML report plus Markdown source and validation notes. PDF is optional when requested.

## Package Contents

```text
annual-report-red-flag-auditor/
  SKILL.md
  agents/
    openai.yaml
  references/
    accounting-policy-change-protocol.md
    deterministic-red-flag-rules.md
    html-export-standards.md
    long-form-report-standard.md
    market-adapters.md
    pdf-export-standards.md
    red-flag-playbook.md
    report-template.md
    risk-control-protocol.md
    scoring-system.md
```

## Reference Map

- `SKILL.md`: main workflow and trigger instructions
- `references/scoring-system.md`: 15-domain, 100-point scoring model
- `references/deterministic-red-flag-rules.md`: mechanical screening rules
- `references/red-flag-playbook.md`: issue-card playbook
- `references/risk-control-protocol.md`: evidence hierarchy, language controls, and red-team checks
- `references/accounting-policy-change-protocol.md`: comparability checks
- `references/market-adapters.md`: A-share, Hong Kong, US-listed, A+H, and Chinese ADR adapters
- `references/report-template.md`: report structure
- `references/long-form-report-standard.md`: long-form report standard
- `references/html-export-standards.md`: standalone HTML output requirements
- `references/pdf-export-standards.md`: optional PDF rendering and QA
- `agents/openai.yaml`: UI metadata for compatible agent runtimes

## Output Expectations

A complete run should normally produce:

- Markdown source report
- standalone HTML report
- source index
- validation log or calculation notes
- optional PDF report
- optional archive folders for official filings and workpapers

The report should distinguish:

- confirmed facts
- calculated facts
- third-party data
- interpretation
- open questions

## Safety And Compliance

This skill identifies risk signals. It must not state fraud, false disclosure, tunneling, or misconduct as fact unless an official regulator, court, exchange, auditor, or company filing has made that finding.

Reports should include a clear limitation statement such as:

```text
仅供学习研究，不构成投资建议。
```

For external publication, the agent should use stricter source citations, calculation notes, and legal/reputational wording review.

## Requirements

This repository contains workflow instructions and reference materials. It does not bundle a data vendor, PDF parser, browser, or filing downloader.

The executing agent should have appropriate tools for:

- web search or official filing retrieval
- PDF/text extraction
- spreadsheet or table handling when needed
- HTML generation
- browser-based visual inspection
- optional PDF rendering

## License

No license has been declared yet. If you plan to reuse or redistribute this skill, add an explicit license first.
