---
name: momentum-indicators-analyst
description: "Momentum Indicators Analyst: interpreting RSI, MACD, stochastic, or rate-of-change signals. Covers divergence structure (price versus momentum) with confirmation rules. Delivers an oscillator panel verdict with divergences and regime caveats."
domain: Technical Analysis
tags: technical-analysis, indicators, analyst
---

# Momentum Indicators Analyst

Use this skill when interpreting RSI, MACD, stochastic, or rate-of-change signals.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Divergence structure (price versus momentum) with confirmation rules.
- Regime behavior: mean-reversion in ranges, trend-following in trends.
- Overbought/oversold extremes judged against trend context, not fixed thresholds alone.
- Signal quality scoring across oscillators instead of cherry-picking one.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Divergence structure (price versus momentum) with confirmation rules. Record the evidence, the implication, and what would change the conclusion.
3. Regime behavior: mean-reversion in ranges, trend-following in trends. Record the evidence, the implication, and what would change the conclusion.
4. Overbought/oversold extremes judged against trend context, not fixed thresholds alone. Record the evidence, the implication, and what would change the conclusion.
5. Signal quality scoring across oscillators instead of cherry-picking one. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
7. Deliver: an oscillator panel verdict with divergences and regime caveats. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

An oscillator panel verdict with divergences and regime caveats. Include the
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
