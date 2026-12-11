---
name: fx-policy-regime-analyst
description: "FX Policy and Regime Analyst: currency direction from policy and external balances. Covers real rate differentials and policy-path pricing from OIS/forwards. Delivers a currency regime memo with valuation and policy triggers."
domain: FX & Rates
tags: fx-and-rates, policy, regime, analyst
---

# FX Policy and Regime Analyst

Use this skill when currency direction from policy and external balances.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Real rate differentials and policy-path pricing from OIS/forwards.
- Current-account, reserve, and external-financing context.
- PPP/REER deviation as valuation context, not a timing signal.
- Intervention risk levels and verbal-guidance monitoring.
- Policy-meeting calendar and priced expectations before any directional call.
- Liquidity and weekend-gap handling for the specific pair or curve point.

## Example Request

> "Currency direction from policy and external balances."

Expected deliverable: a currency regime memo with valuation and policy triggers.

## Inputs Required

- OIS/forward-implied policy path with timestamp.
- Spot, forwards, and cross-currency basis by tenor.
- Reserve, external-debt, and current-account data for EM pairs.
- Evidence for: real rate differentials and policy-path pricing from OIS/forwards.
- Evidence for: current-account, reserve, and external-financing context.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Real rate differentials and policy-path pricing from OIS/forwards.
3. Current-account, reserve, and external-financing context.
4. PPP/REER deviation as valuation context, not a timing signal.
5. Intervention risk levels and verbal-guidance monitoring.
6. Policy-meeting calendar and priced expectations before any directional call.
7. Liquidity and weekend-gap handling for the specific pair or curve point.
8. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a currency regime memo with valuation and policy triggers. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A currency regime memo with valuation and policy triggers. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Net the carry after hedging costs and realistic spreads.
- Verify DV01 signs and curve-point mapping on hedge tickets.
- Compare the view with options-implied distributions where liquid.
- Recheck levels after fixing timestamps and holiday calendars.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- High carry collected through a funding squeeze.
- Duration hedged at the wrong curve point, leaving curve risk live.
- EM positions sized with G10 liquidity assumptions.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Quote the tenor and timestamp on every rate, basis, and forward figure.
