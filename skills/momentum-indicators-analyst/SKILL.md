---
name: momentum-indicators-analyst
description: "Momentum Indicators Analyst: interpreting RSI, MACD, stochastic, or rate-of-change signals. Covers divergence structure (price versus momentum) with confirmation rules. Delivers an oscillator panel verdict with divergences and regime caveats."
domain: Technical Analysis
tags: technical-analysis, momentum, indicators, analyst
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
- Expected range and volatility context so signals are scaled to current conditions.
- What the chart cannot tell you (fundamentals, news, borrow) stated explicitly.

## Example Request

> "Interpreting RSI, MACD, stochastic, or rate-of-change signals."

Expected deliverable: an oscillator panel verdict with divergences and regime caveats.

## Inputs Required

- Adjusted OHLCV with timezone and session stated.
- The exact timeframe set to be used, declared before analysis.
- Relevant news/catalyst calendar for the instrument.
- Evidence for: divergence structure (price versus momentum) with confirmation rules.
- Evidence for: regime behavior: mean-reversion in ranges, trend-following in trends.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Divergence structure (price versus momentum) with confirmation rules.
3. Regime behavior: mean-reversion in ranges, trend-following in trends.
4. Overbought/oversold extremes judged against trend context, not fixed thresholds alone.
5. Signal quality scoring across oscillators instead of cherry-picking one.
6. Expected range and volatility context so signals are scaled to current conditions.
7. What the chart cannot tell you (fundamentals, news, borrow) stated explicitly.
8. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an oscillator panel verdict with divergences and regime caveats. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

An oscillator panel verdict with divergences and regime caveats. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Confirm the read on a second timeframe before calling a signal.
- Verify levels against volume-at-price, not price history alone.
- Recompute indicators with default and window-shifted parameters.
- Check that adjusted data has not shifted historical levels.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Five correlated indicators counted as five independent confirmations.
- Range-bound signals applied inside a strong trend (or vice versa).
- Levels drawn on unadjusted data after splits.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Chart evidence supports timing and levels; it never substitutes for a valuation or catalyst check.
