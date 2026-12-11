---
name: rebalancing-analyst
description: "Rebalancing and Transition Analyst: planning trades to reach target weights. Covers calendar versus threshold rebalancing with drift bands. Delivers a sequenced rebalancing plan with costs and tax notes."
domain: Portfolio Construction & Risk
tags: portfolio-construction-and-risk, rebalancing, analyst
---

# Rebalancing and Transition Analyst

Use this skill when planning trades to reach target weights.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Calendar versus threshold rebalancing with drift bands.
- Tax lots, wash-sale windows, and gain budgeting sequenced into the plan.
- Turnover and transaction-cost estimates per option.
- Transition path that keeps risk within limits during the move.
- Liquidity tiers per holding so de-risking is executable under stress.
- A written investment policy line: mandate, horizon, and drawdown tolerance.

## Example Request

> "Planning trades to reach target weights."

Expected deliverable: a sequenced rebalancing plan with costs and tax notes.

## Inputs Required

- Full holdings with derivatives and look-through exposure where available.
- Target weights or policy ranges, if they exist.
- Account tax status and contribution/withdrawal flows.
- Evidence for: calendar versus threshold rebalancing with drift bands.
- Evidence for: tax lots, wash-sale windows, and gain budgeting sequenced into the plan.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Portfolio Construction & Risk).
2. Calendar versus threshold rebalancing with drift bands.
3. Tax lots, wash-sale windows, and gain budgeting sequenced into the plan.
4. Turnover and transaction-cost estimates per option.
5. Transition path that keeps risk within limits during the move.
6. Liquidity tiers per holding so de-risking is executable under stress.
7. A written investment policy line: mandate, horizon, and drawdown tolerance.
8. Cross-check the result against thresholds applied without a mandate or horizon and correlation measured only in calm markets before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a sequenced rebalancing plan with costs and tax notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: thresholds applied without a mandate or horizon; correlation measured only in calm markets; rebalancing advice that ignores taxes and turnover; derivatives positions invisible in a holdings list.

## Output Format

A sequenced rebalancing plan with costs and tax notes. Include the inputs, data cutoff, key evidence, and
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
