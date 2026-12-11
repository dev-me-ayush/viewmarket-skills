---
name: derivatives-leverage-analyst
description: "Derivatives Leverage Risk Analyst: using futures options or leveraged structures. Covers loss under gap and margin-spike stress, not just notional exposure. Delivers a leverage risk memo with stress losses and de-lever rules."
domain: Options & Derivatives
tags: options-and-derivatives, derivatives, leverage, analyst
---

# Derivatives Leverage Risk Analyst

Use this skill when using futures options or leveraged structures.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Loss under gap and margin-spike stress, not just notional exposure.
- Margin mechanics: maintenance versus initial, intraday hikes, broker liquidation policy.
- Correlation to the underlying book so leverage does not double-count one bet.
- De-leveraging triggers defined before stress arrives.
- Early-assignment and dividend-date handling for the chosen strikes.
- A pre-written adjustment plan for the two most likely adverse moves.

## Example Request

> "Using futures options or leveraged structures."

Expected deliverable: a leverage risk memo with stress losses and de-lever rules.

## Inputs Required

- Live chain with bid/ask, open interest, and volume per strike.
- Implied-volatility surface and the event calendar (earnings, macro, expiry).
- Account margin type and existing delta/gamma/vega exposures.
- Evidence for: loss under gap and margin-spike stress, not just notional exposure.
- Evidence for: margin mechanics: maintenance versus initial, intraday hikes, broker liquidation policy.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Options & Derivatives).
2. Loss under gap and margin-spike stress, not just notional exposure.
3. Margin mechanics: maintenance versus initial, intraday hikes, broker liquidation policy.
4. Correlation to the underlying book so leverage does not double-count one bet.
5. De-leveraging triggers defined before stress arrives.
6. Early-assignment and dividend-date handling for the chosen strikes.
7. A pre-written adjustment plan for the two most likely adverse moves.
8. Cross-check the result against selling premium without a gap/assignment plan and greeks quoted without a hedge ratio or rehedge rule before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a leverage risk memo with stress losses and de-lever rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: selling premium without a gap/assignment plan; greeks quoted without a hedge ratio or rehedge rule; earnings implied moves compared against the wrong baseline; leverage judged by notional instead of loss under stress.

## Output Format

A leverage risk memo with stress losses and de-lever rules. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Price the structure at executable bid/ask, not mid, before recommending.
- Stress the position for a one-day gap and a volatility spike.
- Confirm maximum loss and margin under the adverse scenario.
- Verify ex-dividend and assignment risk on short American-style legs.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Premium selling sized as income instead of underwritten risk.
- Multi-leg orders legged into a moving market.
- 0DTE short premium carried through a binary event.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- No naked short-volatility structures without a written gap and margin plan.
