---
name: quant-research-suite
description: "Quant Research Suite: running an end-to-end quant research workflow. Covers hypothesis, point-in-time universe, and leakage-safe feature/label construction. Delivers a research memo from hypothesis to deployable portfolio rules."
domain: Quant Research & Factor Investing
tags: quant-research-and-factor-investing, research, suite
---

# Quant Research Suite

Use this skill when running an end-to-end quant research workflow.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Hypothesis, point-in-time universe, and leakage-safe feature/label construction.
- Validation: walk-forward, IC decay, cost models, and capacity before any allocation.
- Portfolio construction: neutralization, turnover control, and risk constraints.
- Monitoring plan for decay, crowding, and regime failure after launch.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Quant Research & Factor Investing).
2. Hypothesis, point-in-time universe, and leakage-safe feature/label construction. Record the evidence, the implication, and what would change the conclusion.
3. Validation: walk-forward, IC decay, cost models, and capacity before any allocation. Record the evidence, the implication, and what would change the conclusion.
4. Portfolio construction: neutralization, turnover control, and risk constraints. Record the evidence, the implication, and what would change the conclusion.
5. Monitoring plan for decay, crowding, and regime failure after launch. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against leakage between feature construction and labels and backtest-only universes that never existed before presenting it.
7. Deliver: a research memo from hypothesis to deployable portfolio rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: leakage between feature construction and labels; backtest-only universes that never existed; capacity claimed from prices that could not absorb the size; factor blends tuned until they memorize the sample.

## Output Format

A research memo from hypothesis to deployable portfolio rules. Include the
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
