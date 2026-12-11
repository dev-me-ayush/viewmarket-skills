---
name: walk-forward-analyst
description: "Walk-Forward and Out-of-Sample Analyst: honest temporal validation. Covers anchored versus rolling walk-forward design matched to signal horizon. Delivers a walk-forward report with in/out-of-sample comparison."
domain: Backtesting & Strategy Validation
tags: backtesting-and-strategy-validation, forward, analyst
---

# Walk-Forward and Out-of-Sample Analyst

Use this skill when honest temporal validation.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Anchored versus rolling walk-forward design matched to signal horizon.
- Embargo gaps between train and test periods.
- Parameter refit discipline and what is allowed to change live.
- Out-of-sample decay expectations set before seeing results.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Backtesting & Strategy Validation).
2. Anchored versus rolling walk-forward design matched to signal horizon. Record the evidence, the implication, and what would change the conclusion.
3. Embargo gaps between train and test periods. Record the evidence, the implication, and what would change the conclusion.
4. Parameter refit discipline and what is allowed to change live. Record the evidence, the implication, and what would change the conclusion.
5. Out-of-sample decay expectations set before seeing results. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against same-day data used before it could have been known and cost-free backtests promoted to live trading before presenting it.
7. Deliver: a walk-forward report with in/out-of-sample comparison. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: same-day data used before it could have been known; cost-free backtests promoted to live trading; one lucky regime presented as general evidence; parameter grids searched until noise looks like alpha.

## Output Format

A walk-forward report with in/out-of-sample comparison. Include the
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
