---
name: portfolio-construction-analyst
description: "Portfolio Construction Analyst: designing or redesigning an allocation. Covers goals, horizon, liabilities, and drawdown tolerance stated before any weights. Delivers a target allocation with sleeve roles, expected risk, and implementation notes."
domain: Portfolio Construction & Risk
tags: portfolio-construction-and-risk, portfolio, construction, analyst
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
- Liquidity tiers per holding so de-risking is executable under stress.
- A written investment policy line: mandate, horizon, and drawdown tolerance.

## Example Request

> "Designing or redesigning an allocation."

Expected deliverable: a target allocation with sleeve roles, expected risk, and implementation notes.

## Inputs Required

- Full holdings with derivatives and look-through exposure where available.
- Target weights or policy ranges, if they exist.
- Account tax status and contribution/withdrawal flows.
- Evidence for: goals, horizon, liabilities, and drawdown tolerance stated before any weights.
- Evidence for: strategic allocation with role-per-sleeve justification (growth, income, hedge, liquidity).
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Portfolio Construction & Risk).
2. Goals, horizon, liabilities, and drawdown tolerance stated before any weights.
3. Strategic allocation with role-per-sleeve justification (growth, income, hedge, liquidity).
4. Diversification measured by risk contribution, not line-item count.
5. Implementation vehicles and fee/tax placement per sleeve.
6. Liquidity tiers per holding so de-risking is executable under stress.
7. A written investment policy line: mandate, horizon, and drawdown tolerance.
8. Cross-check the result against thresholds applied without a mandate or horizon and correlation measured only in calm markets before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a target allocation with sleeve roles, expected risk, and implementation notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: thresholds applied without a mandate or horizon; correlation measured only in calm markets; rebalancing advice that ignores taxes and turnover; derivatives positions invisible in a holdings list.

## Output Format

A target allocation with sleeve roles, expected risk, and implementation notes. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Verify weights sum to 100% including cash and unsettled trades.
- Run the stress case with crisis correlations, not calm-period ones.
- Confirm rebalancing options respect tax lots and turnover budgets.
- Check top-holding overlap through funds and ADRs.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Addressing concentration by adding correlated names.
- Stress math that assumes liquidity which vanishes in a selloff.
- Options exposure invisible in the holdings-based view.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Diagnose before prescribing: no rebalancing list without the exposure table behind it.
