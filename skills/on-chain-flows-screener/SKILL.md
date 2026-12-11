---
name: on-chain-flows-screener
description: "Screen major tokens, perpetuals, and venues on exchange inflows and outflows plus whale-wallet flows, rank the results, and filter for liquidity and data quality. A ranked shortlist table with thresholds, risks, and cutoff notes."
domain: Crypto & Digital Assets
tags: crypto, screener, on-chain-flows
---

# On-Chain Flows Screener

Use this skill when the user asks to scan, rank, filter, or shortlist instruments.

## Inputs

- universe and liquidity floor
- ranking horizon
- maximum list size

## Workflow

1. Confirm the scan universe and state the liquidity floor for major tokens, perpetuals, and venues.
2. Compute exchange inflows and outflows plus whale-wallet flows with point-in-time inputs where available.
3. Apply thresholds, rank the results, and cap the list at the requested size.
4. Flag stale data, thin liquidity, and names with imminent catalysts.
5. Return a ranked table, the exact filters used, and the data cutoff.

## Output

A ranked shortlist table with thresholds, risks, and cutoff notes.

## Guardrails

- Never invent live prices, fills, or fundamentals. State the data source and cutoff.
- Separate observed data, model output, and assumptions.
- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, and the user's stated risk budget.
