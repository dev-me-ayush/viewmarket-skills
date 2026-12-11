---
name: technical-analysis-suite
description: "Technical Analysis Suite: a user wants a full chart read on one instrument. Covers trend structure: higher highs/lows, moving-average stacking (20/50/200), and slope persistence. Delivers one integrated chart brief with trend, levels, scenarios, and invalidation."
domain: Technical Analysis
tags: technical-analysis, analysis, suite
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

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Trend structure: higher highs/lows, moving-average stacking (20/50/200), and slope persistence. Record the evidence, the implication, and what would change the conclusion.
3. Momentum, volatility, and volume reads integrated into one verdict instead of isolated signals. Record the evidence, the implication, and what would change the conclusion.
4. Key levels with invalidation points and expected behavior at each level. Record the evidence, the implication, and what would change the conclusion.
5. Multi-timeframe alignment from daily down to execution timeframe. Record the evidence, the implication, and what would change the conclusion.
6. Scenario branches: continuation, reversal, and range scenarios with triggers. Record the evidence, the implication, and what would change the conclusion.
7. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
8. Deliver: one integrated chart brief with trend, levels, scenarios, and invalidation. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

One integrated chart brief with trend, levels, scenarios, and invalidation. Include the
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
