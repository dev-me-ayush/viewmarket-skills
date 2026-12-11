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

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Rate-differential carry after hedging costs and bid-ask realities. Record the evidence, the implication, and what would change the conclusion.
3. Carry crash asymmetry: slow gains, sudden losses, volatility targeting. Record the evidence, the implication, and what would change the conclusion.
4. Funding-currency selection and cross-checks versus risk reversals. Record the evidence, the implication, and what would change the conclusion.
5. Exit triggers from vol spikes, rate repricing, or risk-off flows. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it.
7. Deliver: a carry proposal with net yield, crash risk, and exit rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A carry proposal with net yield, crash risk, and exit rules. Include the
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
