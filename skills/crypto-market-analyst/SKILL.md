---
name: crypto-market-analyst
description: "Crypto Market Analyst: overview reads on major crypto assets. Covers trend, volatility regime, and cross-exchange price coherence for spot markets. Delivers a crypto market overview with liquidity tiers and event map."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, market, analyst
---

# Crypto Market Analyst

Use this skill when overview reads on major crypto assets.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Trend, volatility regime, and cross-exchange price coherence for spot markets.
- Liquidity tiers: which assets can absorb size without moving the market.
- Correlation to risk assets and BTC dominance context.
- Event calendar: upgrades, unlocks, listings/delistings, and macro prints.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Trend, volatility regime, and cross-exchange price coherence for spot markets. Record the evidence, the implication, and what would change the conclusion.
3. Liquidity tiers: which assets can absorb size without moving the market. Record the evidence, the implication, and what would change the conclusion.
4. Correlation to risk assets and BTC dominance context. Record the evidence, the implication, and what would change the conclusion.
5. Event calendar: upgrades, unlocks, listings/delistings, and macro prints. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: a crypto market overview with liquidity tiers and event map. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A crypto market overview with liquidity tiers and event map. Include the
inputs, data cutoff, key evidence, and unresolved gaps in every deliverable.

## Quality Checks

- Recompute the headline result from a second angle (different window, source, or method).
- Confirm units, currencies, adjustment methods, and timezones before presenting numbers.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Acting on a signal whose data window has already expired.
- Treating a regime-specific pattern as universal.
- Confusing a hedged, net, or adjusted figure with the gross number being quoted.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
