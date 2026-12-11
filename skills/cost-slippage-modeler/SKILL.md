---
name: cost-slippage-modeler
description: "Transaction Cost and Slippage Modeler: realistic trading-cost modeling. Covers commission schedules, spreads, market impact, borrow, and financing built per venue. Delivers a cost model with breakeven-cost statement per strategy."
domain: Backtesting & Strategy Validation
tags: backtesting-and-strategy-validation, slippage, modeler
---

# Transaction Cost and Slippage Modeler

Use this skill when realistic trading-cost modeling.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Commission schedules, spreads, market impact, borrow, and financing built per venue.
- Cost sensitivity: which edge assumptions die first as costs rise.
- Slippage by order type, size, and time of day from execution data.
- Breakeven cost level stated next to every performance claim.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Backtesting & Strategy Validation).
2. Commission schedules, spreads, market impact, borrow, and financing built per venue. Record the evidence, the implication, and what would change the conclusion.
3. Cost sensitivity: which edge assumptions die first as costs rise. Record the evidence, the implication, and what would change the conclusion.
4. Slippage by order type, size, and time of day from execution data. Record the evidence, the implication, and what would change the conclusion.
5. Breakeven cost level stated next to every performance claim. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against same-day data used before it could have been known and cost-free backtests promoted to live trading before presenting it.
7. Deliver: a cost model with breakeven-cost statement per strategy. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: same-day data used before it could have been known; cost-free backtests promoted to live trading; one lucky regime presented as general evidence; parameter grids searched until noise looks like alpha.

## Output Format

A cost model with breakeven-cost statement per strategy. Include the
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
