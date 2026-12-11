---
name: purchasing-power-parity-screener
description: "Screen G10 and liquid EM currency pairs on PPP deviation and real effective exchange rate, rank the results, and filter for liquidity and data quality. A ranked shortlist table with thresholds, risks, and cutoff notes."
domain: FX & Rates
tags: fx-rates, screener, purchasing-power-parity
---

# Purchasing Power Parity Screener

Use this skill when the user asks to scan, rank, filter, or shortlist instruments.

## Inputs

- universe and liquidity floor
- ranking horizon
- maximum list size

## Workflow

1. Confirm the scan universe and state the liquidity floor for G10 and liquid EM currency pairs.
2. Compute PPP deviation and real effective exchange rate with point-in-time inputs where available.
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
