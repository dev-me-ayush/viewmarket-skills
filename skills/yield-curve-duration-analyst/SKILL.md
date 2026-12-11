---
name: yield-curve-duration-analyst
description: "Yield Curve and Duration Analyst: curve position and duration decisions. Covers curve shape (2s10s, 5s30s, belly versus wings) across regimes. Delivers a curve/duration report with DV01 map and scenario losses."
domain: FX & Rates
tags: fx-and-rates, duration, analyst
---

# Yield Curve and Duration Analyst

Use this skill when curve position and duration decisions.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Curve shape (2s10s, 5s30s, belly versus wings) across regimes.
- Duration and convexity contributions per portfolio bucket.
- Curve trades with DV01-neutral construction and scenario P&L.
- Inversion signals weighed with credit and labor confirmation.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Curve shape (2s10s, 5s30s, belly versus wings) across regimes. Record the evidence, the implication, and what would change the conclusion.
3. Duration and convexity contributions per portfolio bucket. Record the evidence, the implication, and what would change the conclusion.
4. Curve trades with DV01-neutral construction and scenario P&L. Record the evidence, the implication, and what would change the conclusion.
5. Inversion signals weighed with credit and labor confirmation. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it.
7. Deliver: a curve/duration report with DV01 map and scenario losses. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A curve/duration report with DV01 map and scenario losses. Include the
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
