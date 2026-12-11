---
name: intraday-range-gap-analyst
description: "Intraday Range and Gap Analyst: trading opening ranges, gaps, or intraday structure. Covers opening-range break, fade, and extension statistics by regime. Delivers an intraday plan with range rules, gap scenarios, and level references."
domain: Technical Analysis
tags: technical-analysis, gap, analyst
---

# Intraday Range and Gap Analyst

Use this skill when trading opening ranges, gaps, or intraday structure.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Opening-range break, fade, and extension statistics by regime.
- Gap typology (breakaway, continuation, exhaustion) and fill propensity by size and catalyst.
- VWAP and prior-day levels as intraday magnets and boundaries.
- Time-of-day effects and news-morning behavior.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Opening-range break, fade, and extension statistics by regime. Record the evidence, the implication, and what would change the conclusion.
3. Gap typology (breakaway, continuation, exhaustion) and fill propensity by size and catalyst. Record the evidence, the implication, and what would change the conclusion.
4. VWAP and prior-day levels as intraday magnets and boundaries. Record the evidence, the implication, and what would change the conclusion.
5. Time-of-day effects and news-morning behavior. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
7. Deliver: an intraday plan with range rules, gap scenarios, and level references. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

An intraday plan with range rules, gap scenarios, and level references. Include the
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
