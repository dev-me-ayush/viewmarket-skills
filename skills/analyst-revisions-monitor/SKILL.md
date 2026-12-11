---
name: analyst-revisions-monitor
description: "Monitor estimate-revision breadth and target-price changes across news, filings, and social streams with severity-ranked alerts and escalation rules. An alert schema, severity matrix, and recurring digest template."
domain: News, Sentiment & Alternative Data
tags: sentiment, monitor, analyst-revisions
---

# Analyst Revisions Monitor

Use this skill when the user wants ongoing alerts, surveillance, or a watch routine.

## Inputs

- watchlist
- alert thresholds and severity levels
- notification channel and cooldown

## Workflow

1. Confirm the watchlist and baseline state for news, filings, and social streams.
2. Track estimate-revision breadth and target-price changes and compare each reading with its threshold.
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
