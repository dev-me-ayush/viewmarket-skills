---
name: volume-price-action-analyst
description: "Volume and Price Action Analyst: confirming moves with volume behavior. Covers relative volume versus its own history and versus the sector. Delivers a volume confirmation verdict tied to specific price levels."
domain: Technical Analysis
tags: technical-analysis, action, analyst
---

# Volume and Price Action Analyst

Use this skill when confirming moves with volume behavior.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Relative volume versus its own history and versus the sector.
- OBV and accumulation/distribution trend agreement with price.
- Climax volume, dry-ups, and effort-versus-result divergences.
- Volume-at-price clusters that form real support and resistance.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Technical Analysis).
2. Relative volume versus its own history and versus the sector. Record the evidence, the implication, and what would change the conclusion.
3. OBV and accumulation/distribution trend agreement with price. Record the evidence, the implication, and what would change the conclusion.
4. Climax volume, dry-ups, and effort-versus-result divergences. Record the evidence, the implication, and what would change the conclusion.
5. Volume-at-price clusters that form real support and resistance. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-timeframe conclusions contradicted by higher timeframes and unadjusted splits and dividends distorting levels before presenting it.
7. Deliver: a volume confirmation verdict tied to specific price levels. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-timeframe conclusions contradicted by higher timeframes; unadjusted splits and dividends distorting levels; overfit parameter choices that only worked on one sample; treating correlation of indicators as independent confirmation.

## Output Format

A volume confirmation verdict tied to specific price levels. Include the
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
