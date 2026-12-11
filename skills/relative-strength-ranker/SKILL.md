---
name: relative-strength-ranker
description: "Relative Strength Ranker: ranking a universe by benchmark-relative performance. Covers compute 1/3/6/12-month returns relative to sector and benchmark with point-in-time constituents. Delivers a ranked leaders/laggards table with stability and turnover notes."
domain: Equities & Screening
tags: equities-and-screening, strength, ranker
---

# Relative Strength Ranker

Use this skill when ranking a universe by benchmark-relative performance.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Compute 1/3/6/12-month returns relative to sector and benchmark with point-in-time constituents.
- Persistence: how often the name stayed in the top quintile instead of one lucky window.
- Adjust for volatility so high-beta noise does not dominate the ranking.
- Report rank stability, turnover of the top list, and names entering or leaving the leaders.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Equities & Screening).
2. Compute 1/3/6/12-month returns relative to sector and benchmark with point-in-time constituents. Record the evidence, the implication, and what would change the conclusion.
3. Persistence: how often the name stayed in the top quintile instead of one lucky window. Record the evidence, the implication, and what would change the conclusion.
4. Adjust for volatility so high-beta noise does not dominate the ranking. Record the evidence, the implication, and what would change the conclusion.
5. Report rank stability, turnover of the top list, and names entering or leaving the leaders. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against survivorship and lookahead bias in historical screens and stale or unadjusted prices producing false breakouts before presenting it.
7. Deliver: a ranked leaders/laggards table with stability and turnover notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: survivorship and lookahead bias in historical screens; stale or unadjusted prices producing false breakouts; illiquid names whose rank is an artifact of wide spreads; earnings or corporate actions inside the holding window.

## Output Format

A ranked leaders/laggards table with stability and turnover notes. Include the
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
