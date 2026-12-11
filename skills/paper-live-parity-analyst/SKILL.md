---
name: paper-live-parity-analyst
description: "Paper-to-Live Parity Analyst: does live match the backtest/paper record. Covers fill, latency, and slippage deltas between paper and live environments. Delivers a parity checklist with measured deltas and ramp criteria."
domain: Backtesting & Strategy Validation
tags: backtesting-and-strategy-validation, parity, analyst
---

# Paper-to-Live Parity Analyst

Use this skill when does live match the backtest/paper record.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Fill, latency, and slippage deltas between paper and live environments.
- Data-feed equivalence and corporate-action handling parity.
- Shadow-trading procedures before capital ramp-up.
- Divergence alarms with de-risking actions.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Backtesting & Strategy Validation).
2. Fill, latency, and slippage deltas between paper and live environments. Record the evidence, the implication, and what would change the conclusion.
3. Data-feed equivalence and corporate-action handling parity. Record the evidence, the implication, and what would change the conclusion.
4. Shadow-trading procedures before capital ramp-up. Record the evidence, the implication, and what would change the conclusion.
5. Divergence alarms with de-risking actions. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against same-day data used before it could have been known and cost-free backtests promoted to live trading before presenting it.
7. Deliver: a parity checklist with measured deltas and ramp criteria. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: same-day data used before it could have been known; cost-free backtests promoted to live trading; one lucky regime presented as general evidence; parameter grids searched until noise looks like alpha.

## Output Format

A parity checklist with measured deltas and ramp criteria. Include the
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
