---
name: macro-event-reaction-analyst
description: "Macro Event Reaction Analyst: CPI, payrolls, and policy surprises. Covers consensus distribution and surprise thresholds that actually move markets. Delivers a macro-print playbook with surprise scenarios per asset."
domain: Event-Driven Trading
tags: event-driven-trading, reaction, analyst
---

# Macro Event Reaction Analyst

Use this skill when CPI, payrolls, and policy surprises.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Consensus distribution and surprise thresholds that actually move markets.
- First-reaction versus trend-day behavior by asset class.
- Hedging or flattening rules into scheduled binary prints.
- Second-round effects through rates, dollar, and credit channels.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. Consensus distribution and surprise thresholds that actually move markets. Record the evidence, the implication, and what would change the conclusion.
3. First-reaction versus trend-day behavior by asset class. Record the evidence, the implication, and what would change the conclusion.
4. Hedging or flattening rules into scheduled binary prints. Record the evidence, the implication, and what would change the conclusion.
5. Second-round effects through rates, dollar, and credit channels. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it.
7. Deliver: a macro-print playbook with surprise scenarios per asset. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

A macro-print playbook with surprise scenarios per asset. Include the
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
