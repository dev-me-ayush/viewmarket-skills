---
name: greeks-hedging-analyst
description: "Greeks and Hedging Analyst: delta/gamma/vega/theta management. Covers position greeks aggregated at portfolio level, not per-trade fragments. Delivers a greeks dashboard with hedge plan and rebalance bands."
domain: Options & Derivatives
tags: options-and-derivatives, hedging, analyst
---

# Greeks and Hedging Analyst

Use this skill when delta/gamma/vega/theta management.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Position greeks aggregated at portfolio level, not per-trade fragments.
- Hedge ratios, rebalancing bands, and gamma-scalping consequences.
- Vega exposure to vol regime shifts and theta decay scheduling.
- Hedge instrument choice (underlying, futures, options) with basis notes.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Options & Derivatives).
2. Position greeks aggregated at portfolio level, not per-trade fragments. Record the evidence, the implication, and what would change the conclusion.
3. Hedge ratios, rebalancing bands, and gamma-scalping consequences. Record the evidence, the implication, and what would change the conclusion.
4. Vega exposure to vol regime shifts and theta decay scheduling. Record the evidence, the implication, and what would change the conclusion.
5. Hedge instrument choice (underlying, futures, options) with basis notes. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against selling premium without a gap/assignment plan and greeks quoted without a hedge ratio or rehedge rule before presenting it.
7. Deliver: a greeks dashboard with hedge plan and rebalance bands. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: selling premium without a gap/assignment plan; greeks quoted without a hedge ratio or rehedge rule; earnings implied moves compared against the wrong baseline; leverage judged by notional instead of loss under stress.

## Output Format

A greeks dashboard with hedge plan and rebalance bands. Include the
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
