---
name: fee-goal-planning-analyst
description: "Fee Audit and Goal Planning Analyst: costs and goal funding probability. Covers all-in fee audit: fund expenses, advisory fees, spreads, and platform charges. Delivers a fee audit with goal-funding probabilities and savings actions."
domain: Wealth & Personal Finance
tags: wealth-and-personal-finance, planning, analyst
---

# Fee Audit and Goal Planning Analyst

Use this skill when costs and goal funding probability.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- All-in fee audit: fund expenses, advisory fees, spreads, and platform charges.
- Goal funding probability under savings-rate and return scenarios.
- Fee-drag projection in dollars over the planning horizon.
- Consolidation candidates that cut cost without changing the plan.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Wealth & Personal Finance).
2. All-in fee audit: fund expenses, advisory fees, spreads, and platform charges. Record the evidence, the implication, and what would change the conclusion.
3. Goal funding probability under savings-rate and return scenarios. Record the evidence, the implication, and what would change the conclusion.
4. Fee-drag projection in dollars over the planning horizon. Record the evidence, the implication, and what would change the conclusion.
5. Consolidation candidates that cut cost without changing the plan. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against asset allocation copied without the household's liabilities and tax harvesting that triggers wash sales before presenting it.
7. Deliver: a fee audit with goal-funding probabilities and savings actions. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: asset allocation copied without the household's liabilities; tax harvesting that triggers wash sales; sequence-of-returns risk ignored in retirement timing; fees compounding quietly across funds and advisors.

## Output Format

A fee audit with goal-funding probabilities and savings actions. Include the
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
