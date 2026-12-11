---
name: support-resistance-analyst
description: "Support and Resistance Analyst: identifying and grading key price levels. Covers level quality: touch count, reaction size, volume at the level, and recency. Delivers a graded level map with plans for breaks and failures."
domain: Technical Analysis
tags: technical-analysis, resistance, analyst
---

# Support and Resistance Analyst

Use this skill when identifying and grading key price levels.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Level quality: touch count, reaction size, volume at the level, and recency.
- Confluence with prior highs/lows, round numbers, VWAP, and moving averages.
- Break-versus-failure behavior plans for each major level.
- How levels migrate after a decisive close through them.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Level quality: touch count, reaction size, volume at the level, and recency. Record the evidence, the implication, and what would change the conclusion.
3. Confluence with prior highs/lows, round numbers, VWAP, and moving averages. Record the evidence, the implication, and what would change the conclusion.
4. Break-versus-failure behavior plans for each major level. Record the evidence, the implication, and what would change the conclusion.
5. How levels migrate after a decisive close through them. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
7. Deliver: a graded level map with plans for breaks and failures. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

A graded level map with plans for breaks and failures. Include the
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
