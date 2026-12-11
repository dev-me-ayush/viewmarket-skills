---
name: order-book-analyst
description: "Order Book and Liquidity Analyst: reading depth and queue dynamics. Covers depth imbalance, spread, and queue-position signals with decay handling. Delivers a liquidity read with usable-depth estimates and caution flags."
domain: Execution & Market Microstructure
tags: execution-and-market-microstructure, book, analyst
---

# Order Book and Liquidity Analyst

Use this skill when reading depth and queue dynamics.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Depth imbalance, spread, and queue-position signals with decay handling.
- Spoofing/layering awareness: treat displayed size as provisional.
- Liquidity withdrawal patterns around news and opens.
- Usable-depth estimation for realistic order sizing.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Execution & Market Microstructure).
2. Depth imbalance, spread, and queue-position signals with decay handling. Record the evidence, the implication, and what would change the conclusion.
3. Spoofing/layering awareness: treat displayed size as provisional. Record the evidence, the implication, and what would change the conclusion.
4. Liquidity withdrawal patterns around news and opens. Record the evidence, the implication, and what would change the conclusion.
5. Usable-depth estimation for realistic order sizing. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against participation rates that move the price being chased and arrival-price benchmarks gamed by order slicing before presenting it.
7. Deliver: a liquidity read with usable-depth estimates and caution flags. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: participation rates that move the price being chased; arrival-price benchmarks gamed by order slicing; dark fills assumed uninformed; auction imbalances discovered at the closing print.

## Output Format

A liquidity read with usable-depth estimates and caution flags. Include the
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
