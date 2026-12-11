---
name: short-dated-gamma-analyst
description: "Short-Dated Options and Gamma Analyst: 0DTE or very short-dated options flow. Covers dealer gamma exposure and strike walls around expiry. Delivers a short-dated risk note with gamma map and guardrails."
domain: Options & Derivatives
tags: options-and-derivatives, gamma, analyst
---

# Short-Dated Options and Gamma Analyst

Use this skill when 0DTE or very short-dated options flow.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Dealer gamma exposure and strike walls around expiry.
- Pin risk and afternoon hedge-flow behavior.
- Same-day theta/gamma tradeoffs and slippage in fast markets.
- Hard rules: defined risk only, no naked short-dated premium without a gap plan.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Options & Derivatives).
2. Dealer gamma exposure and strike walls around expiry. Record the evidence, the implication, and what would change the conclusion.
3. Pin risk and afternoon hedge-flow behavior. Record the evidence, the implication, and what would change the conclusion.
4. Same-day theta/gamma tradeoffs and slippage in fast markets. Record the evidence, the implication, and what would change the conclusion.
5. Hard rules: defined risk only, no naked short-dated premium without a gap plan. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against selling premium without a gap/assignment plan and greeks quoted without a hedge ratio or rehedge rule before presenting it.
7. Deliver: a short-dated risk note with gamma map and guardrails. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: selling premium without a gap/assignment plan; greeks quoted without a hedge ratio or rehedge rule; earnings implied moves compared against the wrong baseline; leverage judged by notional instead of loss under stress.

## Output Format

A short-dated risk note with gamma map and guardrails. Include the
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
