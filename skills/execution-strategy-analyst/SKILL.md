---
name: execution-strategy-analyst
description: "Execution Strategy Analyst: choosing how to trade a decision. Covers VWAP/TWAP/POV schedule design with participation caps and completion rules. Delivers an execution plan per order with schedule and completion rules."
domain: Execution & Market Microstructure
tags: execution-and-market-microstructure, strategy, analyst
---

# Execution Strategy Analyst

Use this skill when choosing how to trade a decision.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- VWAP/TWAP/POV schedule design with participation caps and completion rules.
- Urgency versus cost tradeoff stated per order (alpha decay of the idea).
- Limit versus marketable order tactics by liquidity tier.
- Child-order slicing, pegging, and hidden-liquidity handling.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Execution & Market Microstructure).
2. VWAP/TWAP/POV schedule design with participation caps and completion rules. Record the evidence, the implication, and what would change the conclusion.
3. Urgency versus cost tradeoff stated per order (alpha decay of the idea). Record the evidence, the implication, and what would change the conclusion.
4. Limit versus marketable order tactics by liquidity tier. Record the evidence, the implication, and what would change the conclusion.
5. Child-order slicing, pegging, and hidden-liquidity handling. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against participation rates that move the price being chased and arrival-price benchmarks gamed by order slicing before presenting it.
7. Deliver: an execution plan per order with schedule and completion rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: participation rates that move the price being chased; arrival-price benchmarks gamed by order slicing; dark fills assumed uninformed; auction imbalances discovered at the closing print.

## Output Format

An execution plan per order with schedule and completion rules. Include the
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
