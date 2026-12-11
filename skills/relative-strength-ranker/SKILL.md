---
name: relative-strength-ranker
description: "Relative Strength Ranker: ranking a universe by benchmark-relative performance. Covers compute 1/3/6/12-month returns relative to sector and benchmark with point-in-time constituents. Delivers a ranked leaders/laggards table with stability and turnover notes."
domain: Equities & Screening
tags: equities-and-screening, relative, strength, ranker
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
- Dividend and buyback support versus dilutive issuance over the holding window.
- Index membership, float, and passive-ownership effects on liquidity.

## Example Request

> "Ranking a universe by benchmark-relative performance."

Expected deliverable: a ranked leaders/laggards table with stability and turnover notes.

## Inputs Required

- Point-in-time constituent lists and corporate-action-adjusted prices.
- Liquidity data: ADV, spread, and borrow availability per name.
- Catalyst calendar (earnings, lockups, index events) for the window.
- Evidence for: compute 1/3/6/12-month returns relative to sector and benchmark with point-in-time constituents.
- Evidence for: persistence: how often the name stayed in the top quintile instead of one lucky window.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Equities & Screening).
2. Compute 1/3/6/12-month returns relative to sector and benchmark with point-in-time constituents.
3. Persistence: how often the name stayed in the top quintile instead of one lucky window.
4. Adjust for volatility so high-beta noise does not dominate the ranking.
5. Report rank stability, turnover of the top list, and names entering or leaving the leaders.
6. Dividend and buyback support versus dilutive issuance over the holding window.
7. Index membership, float, and passive-ownership effects on liquidity.
8. Cross-check the result against survivorship and lookahead bias in historical screens and stale or unadjusted prices producing false breakouts before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a ranked leaders/laggards table with stability and turnover notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: survivorship and lookahead bias in historical screens; stale or unadjusted prices producing false breakouts; illiquid names whose rank is an artifact of wide spreads; earnings or corporate actions inside the holding window.

## Output Format

A ranked leaders/laggards table with stability and turnover notes. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Re-rank with a different lookback and confirm the leaders survive.
- Verify adjusted prices around splits and special dividends.
- Confirm every flagged name is actually tradable at the stated size.
- Cross-check the shortlist against the sector-relative ranking.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- A screen dominated by one hot sector mistaken for stock selection.
- Names ranked on unadjusted closes that gapped on corporate actions.
- Earnings-week entries sized as ordinary swing trades.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Never present screen output as a recommendation list without the risk flags attached.
