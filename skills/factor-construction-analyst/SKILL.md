---
name: factor-construction-analyst
description: "Factor Construction Analyst: building and standardizing factors. Covers point-in-time definitions, winsorization, and orthogonalization choices documented. Delivers a factor specification sheet with construction audit trail."
domain: Quant Research & Factor Investing
tags: quant-research-and-factor-investing, construction, analyst
---

# Factor Construction Analyst

Use this skill when building and standardizing factors.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Point-in-time definitions, winsorization, and orthogonalization choices documented.
- Sector/size/beta neutralization tradeoffs made explicit.
- Data-snooping controls: pre-registered definitions and trial counting.
- Replication checks across regions and sub-periods.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Quant Research & Factor Investing).
2. Point-in-time definitions, winsorization, and orthogonalization choices documented. Record the evidence, the implication, and what would change the conclusion.
3. Sector/size/beta neutralization tradeoffs made explicit. Record the evidence, the implication, and what would change the conclusion.
4. Data-snooping controls: pre-registered definitions and trial counting. Record the evidence, the implication, and what would change the conclusion.
5. Replication checks across regions and sub-periods. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against leakage between feature construction and labels and backtest-only universes that never existed before presenting it.
7. Deliver: a factor specification sheet with construction audit trail. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: leakage between feature construction and labels; backtest-only universes that never existed; capacity claimed from prices that could not absorb the size; factor blends tuned until they memorize the sample.

## Output Format

A factor specification sheet with construction audit trail. Include the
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
