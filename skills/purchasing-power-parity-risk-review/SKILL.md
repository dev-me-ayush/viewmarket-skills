---
name: purchasing-power-parity-risk-review
description: "Stress PPP deviation and real effective exchange rate exposure across G10 and liquid EM currency pairs for gap risk, crowding, correlation, and drawdown. A risk memo with exposure tables, stress results, and concrete limits."
domain: FX & Rates
tags: fx-rates, risk-review, purchasing-power-parity
---

# Purchasing Power Parity Risk Review

Use this skill when the user asks what could go wrong, how much is at risk, or how to de-risk.

## Inputs

- current exposures and weights
- stress scenarios
- liquidity and drawdown constraints

## Workflow

1. Inventory the exposure tied to PPP deviation and real effective exchange rate across G10 and liquid EM currency pairs.
2. Quantify concentration, correlation, and hidden factor overlap.
3. Run gap, liquidity, rate, and correlation-spike stress scenarios.
4. Rank the largest drawdown contributors and single points of failure.
5. Return a risk memo with limits, monitoring triggers, and de-risking options.

## Output

A risk memo with exposure tables, stress results, and concrete limits.

## Guardrails

- Never invent live prices, fills, or fundamentals. State the data source and cutoff.
- Separate observed data, model output, and assumptions.
- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, and the user's stated risk budget.
