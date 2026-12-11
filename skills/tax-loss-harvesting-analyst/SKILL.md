---
name: tax-loss-harvesting-analyst
description: "Tax-Loss Harvesting Analyst: harvesting losses without wash sales. Covers candidate selection by loss size, holding period, and replacement correlation. Delivers a harvest candidate list with replacement pairs and timing notes."
domain: Wealth & Personal Finance
tags: wealth-and-personal-finance, harvesting, analyst
---

# Tax-Loss Harvesting Analyst

Use this skill when harvesting losses without wash sales.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Candidate selection by loss size, holding period, and replacement correlation.
- Wash-sale-safe replacement pairs across accounts including IRAs.
- Gain budgeting so harvesting does not waste future offsets.
- Year-end timing rules and broker-lot verification.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Wealth & Personal Finance).
2. Candidate selection by loss size, holding period, and replacement correlation. Record the evidence, the implication, and what would change the conclusion.
3. Wash-sale-safe replacement pairs across accounts including IRAs. Record the evidence, the implication, and what would change the conclusion.
4. Gain budgeting so harvesting does not waste future offsets. Record the evidence, the implication, and what would change the conclusion.
5. Year-end timing rules and broker-lot verification. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against asset allocation copied without the household's liabilities and tax harvesting that triggers wash sales before presenting it.
7. Deliver: a harvest candidate list with replacement pairs and timing notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: asset allocation copied without the household's liabilities; tax harvesting that triggers wash sales; sequence-of-returns risk ignored in retirement timing; fees compounding quietly across funds and advisors.

## Output Format

A harvest candidate list with replacement pairs and timing notes. Include the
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
