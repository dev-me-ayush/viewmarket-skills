---
name: volatility-band-analyst
description: "Volatility Band Analyst: using Bollinger/Keltner bands, ATR, or implied-versus-realized volatility. Covers band-width regimes: squeeze, expansion, and %B location of price. Delivers a volatility regime note with ATR ranges for planning."
domain: Technical Analysis
tags: technical-analysis, band, analyst
---

# Volatility Band Analyst

Use this skill when using Bollinger/Keltner bands, ATR, or implied-versus-realized volatility.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Band-width regimes: squeeze, expansion, and %B location of price.
- ATR-based ranges for stops and sizing instead of arbitrary percentages.
- Realized volatility term structure across lookback windows.
- Band-tag behavior statistics and failure modes in strong trends.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Band-width regimes: squeeze, expansion, and %B location of price. Record the evidence, the implication, and what would change the conclusion.
3. ATR-based ranges for stops and sizing instead of arbitrary percentages. Record the evidence, the implication, and what would change the conclusion.
4. Realized volatility term structure across lookback windows. Record the evidence, the implication, and what would change the conclusion.
5. Band-tag behavior statistics and failure modes in strong trends. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
7. Deliver: a volatility regime note with ATR ranges for planning. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

A volatility regime note with ATR ranges for planning. Include the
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
