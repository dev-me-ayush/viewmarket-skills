---
name: chart-pattern-analyst
description: "Chart Pattern Analyst: evaluating flags, wedges, triangles, or reversal patterns. Covers pattern completion criteria and measured-move objectives set before entry. Delivers a pattern assessment with objective, invalidation, and reliability note."
domain: Technical Analysis
tags: technical-analysis, pattern, analyst
---

# Chart Pattern Analyst

Use this skill when evaluating flags, wedges, triangles, or reversal patterns.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Pattern completion criteria and measured-move objectives set before entry.
- Historical reliability of the pattern in this instrument class and regime.
- False-breakout characteristics and invalidation placement.
- Pattern quality scoring (base length, volume signature, market context).

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Pattern completion criteria and measured-move objectives set before entry. Record the evidence, the implication, and what would change the conclusion.
3. Historical reliability of the pattern in this instrument class and regime. Record the evidence, the implication, and what would change the conclusion.
4. False-breakout characteristics and invalidation placement. Record the evidence, the implication, and what would change the conclusion.
5. Pattern quality scoring (base length, volume signature, market context). Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
7. Deliver: a pattern assessment with objective, invalidation, and reliability note. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

A pattern assessment with objective, invalidation, and reliability note. Include the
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
