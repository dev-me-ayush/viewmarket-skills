---
name: portfolio-construction-analyst
description: "Portfolio Construction Analyst: designing or redesigning an allocation. Covers goals, horizon, liabilities, and drawdown tolerance stated before any weights. Delivers a target allocation with sleeve roles, expected risk, and implementation notes."
domain: Portfolio Construction & Risk
tags: portfolio-construction-and-risk, construction, analyst
---

# Portfolio Construction Analyst

Use this skill when designing or redesigning an allocation.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Goals, horizon, liabilities, and drawdown tolerance stated before any weights.
- Strategic allocation with role-per-sleeve justification (growth, income, hedge, liquidity).
- Diversification measured by risk contribution, not line-item count.
- Implementation vehicles and fee/tax placement per sleeve.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Portfolio Construction & Risk).
2. Goals, horizon, liabilities, and drawdown tolerance stated before any weights. Record the evidence, the implication, and what would change the conclusion.
3. Strategic allocation with role-per-sleeve justification (growth, income, hedge, liquidity). Record the evidence, the implication, and what would change the conclusion.
4. Diversification measured by risk contribution, not line-item count. Record the evidence, the implication, and what would change the conclusion.
5. Implementation vehicles and fee/tax placement per sleeve. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against thresholds applied without a mandate or horizon and correlation measured only in calm markets before presenting it.
7. Deliver: a target allocation with sleeve roles, expected risk, and implementation notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: thresholds applied without a mandate or horizon; correlation measured only in calm markets; rebalancing advice that ignores taxes and turnover; derivatives positions invisible in a holdings list.

## Output Format

A target allocation with sleeve roles, expected risk, and implementation notes. Include the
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
