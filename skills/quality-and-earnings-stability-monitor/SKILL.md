---
name: quality-and-earnings-stability-monitor
description: "Monitor gross profitability, accrual, and earnings-stability quality scores across US and developed-market equities with severity-ranked alerts and escalation rules. An alert schema, severity matrix, and recurring digest template."
domain: Equities & Screening
tags: equities, monitor, quality-and-earnings-stability
---

# Quality and Earnings Stability Monitor

Use this skill when the user wants ongoing alerts, surveillance, or a watch routine.

## Inputs

- watchlist
- alert thresholds and severity levels
- notification channel and cooldown

## Workflow

1. Confirm the watchlist and baseline state for US and developed-market equities.
2. Track gross profitability, accrual, and earnings-stability quality scores and compare each reading with its threshold.
3. Assign severity levels and suppress duplicate alerts during cooldown.
4. Define escalation and the human action required per severity.
5. Return the alert schema, a sample digest, and the review cadence.

## Output

An alert schema, severity matrix, and recurring digest template.

## Guardrails

- Never invent live prices, fills, or fundamentals. State the data source and cutoff.
- Separate observed data, model output, and assumptions.
- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, and the user's stated risk budget.
