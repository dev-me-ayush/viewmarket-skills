---
name: fx-carry-analyst
description: "FX Carry Analyst: carry trades and forward-point economics. Covers rate-differential carry after hedging costs and bid-ask realities. Delivers a carry proposal with net yield, crash risk, and exit rules."
domain: FX & Rates
tags: fx-and-rates, carry, analyst
---

# FX Carry Analyst

Use this skill when carry trades and forward-point economics.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Rate-differential carry after hedging costs and bid-ask realities.
- Carry crash asymmetry: slow gains, sudden losses, volatility targeting.
- Funding-currency selection and cross-checks versus risk reversals.
- Exit triggers from vol spikes, rate repricing, or risk-off flows.
- Policy-meeting calendar and priced expectations before any directional call.
- Liquidity and weekend-gap handling for the specific pair or curve point.

## Example Request

> "Carry trades and forward-point economics."

Expected deliverable: a carry proposal with net yield, crash risk, and exit rules.

## Inputs Required

- OIS/forward-implied policy path with timestamp.
- Spot, forwards, and cross-currency basis by tenor.
- Reserve, external-debt, and current-account data for EM pairs.
- Evidence for: rate-differential carry after hedging costs and bid-ask realities.
- Evidence for: carry crash asymmetry: slow gains, sudden losses, volatility targeting.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Rate-differential carry after hedging costs and bid-ask realities.
3. Carry crash asymmetry: slow gains, sudden losses, volatility targeting.
4. Funding-currency selection and cross-checks versus risk reversals.
5. Exit triggers from vol spikes, rate repricing, or risk-off flows.
6. Policy-meeting calendar and priced expectations before any directional call.
7. Liquidity and weekend-gap handling for the specific pair or curve point.
8. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a carry proposal with net yield, crash risk, and exit rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A carry proposal with net yield, crash risk, and exit rules. Include the inputs, data cutoff, key evidence, and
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
