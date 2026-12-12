# Cortex

**A private research workstation for US equities and crypto.**  
In development · Python · SQLite · JavaScript · macOS

![Cortex research notebook. Five proposals shared one price movement. The review retained one observation and flagged four overlaps.](review.svg)

Cortex began with a question. When a stock drops sharply after a headline, how can we tell whether the market overreacted or the business actually changed?

The project brings price history, company disclosures and contemporary headlines into one workspace. An analyst can challenge a hypothesis, record what would invalidate it and return later to compare the original decision with the evidence that followed. The US equities desk is the primary focus. Crypto provides a second setting with a different trading calendar.

## One bug that changed the design

Five decisions made in quick succession shared the same later quote. An early version gave the next review five examples. A single move could therefore dominate the analyst’s memory.

In the current version the original proposals remain available for inspection, while the review identifies the overlap. In an isolated regression test the five examples became **one observation and four marked overlaps**. The test measures duplicate handling. It says nothing about investment performance.

## What I built

| Work area | Engineering decision | Why it matters |
| --- | --- | --- |
| Market desk | Keep source and freshness visible alongside the chart | A closed session and a failed feed can look identical |
| Research journal | Link Markdown notes to the evidence available when a decision was made | Later headlines cannot silently rewrite the original argument |
| Decision review | Separate price opportunities from recorded paper fills | A promising signal can still be expensive to execute |
| Recovery | Prioritize open observation windows after a restart | A backlog of expired records once delayed a valid quote |
| Operations | Serve the dashboard locally with a small Python and SQLite stack | The target machine is an always-on Mac mini |

## Development record

| Milestone | Work completed |
| --- | --- |
| 0.18 | Added US benchmark comparisons and market exposure diagnostics |
| 0.19 | Added a durable paper-order journal and fill reconciliation |
| 0.20 | Preserved decision inputs for review and improved mobile navigation |
| 0.21 | Added interactive charts, execution-cost analysis and portfolio risk contributions |
| 0.22 | Added overlap detection, outcome coverage and an audit of which summaries reached the analyst |

**Verification.** Local checks cover the research engine, data handling and dashboard. The Linux workflow passed. A macOS test failure remains under investigation. Long-running operation on the target hardware and broker integration still need validation.

**Next research question.** Does access to previous reviews improve later decisions when market information is held constant? A citation in a decision can establish that a summary was referenced. It cannot answer that question by itself.

## About this repository

This is a product and engineering portfolio. The implementation, prompts, strategy parameters, datasets and operational configuration are private. Cortex is experimental, has no verified live track record and offers no trading signals here.

© 2026 Yokaioux111. All rights reserved. No license to reuse or redistribute the project is granted by this overview.
