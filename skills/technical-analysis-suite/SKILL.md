---
name: technical-analysis-suite
description: "Technical Analysis Suite: a user wants a full chart read on one instrument. Covers trend structure: higher highs/lows, moving-average stacking (20/50/200), and slope persistence. Delivers one integrated chart brief with trend, levels, scenarios, and invalidation."
domain: Technical Analysis
tags: technical-analysis, technical, analysis, suite
---

# Technical Analysis Suite

Use this skill when a user wants a full chart read on one instrument.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Trend structure: higher highs/lows, moving-average stacking (20/50/200), and slope persistence.
- Momentum, volatility, and volume reads integrated into one verdict instead of isolated signals.
- Key levels with invalidation points and expected behavior at each level.
- Multi-timeframe alignment from daily down to execution timeframe.
- Scenario branches: continuation, reversal, and range scenarios with triggers.
- Expected range and volatility context so signals are scaled to current conditions.
- What the chart cannot tell you (fundamentals, news, borrow) stated explicitly.

## Example Request

> "A user wants a full chart read on one instrument."

Expected deliverable: one integrated chart brief with trend, levels, scenarios, and invalidation.

## Inputs Required

- Adjusted OHLCV with timezone and session stated.
- The exact timeframe set to be used, declared before analysis.
- Relevant news/catalyst calendar for the instrument.
- Evidence for: trend structure: higher highs/lows, moving-average stacking (20/50/200), and slope persistence.
- Evidence for: momentum, volatility, and volume reads integrated into one verdict instead of isolated signals.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Trend structure: higher highs/lows, moving-average stacking (20/50/200), and slope persistence.
3. Momentum, volatility, and volume reads integrated into one verdict instead of isolated signals.
4. Key levels with invalidation points and expected behavior at each level.
5. Multi-timeframe alignment from daily down to execution timeframe.
6. Scenario branches: continuation, reversal, and range scenarios with triggers.
7. Expected range and volatility context so signals are scaled to current conditions.
8. What the chart cannot tell you (fundamentals, news, borrow) stated explicitly.
9. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it. Record the evidence, the implication, and what would change the conclusion.
10. Deliver: one integrated chart brief with trend, levels, scenarios, and invalidation. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

One integrated chart brief with trend, levels, scenarios, and invalidation. Include the inputs, data cutoff, key evidence, and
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
