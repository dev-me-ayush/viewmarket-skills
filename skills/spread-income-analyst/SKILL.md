---
name: spread-income-analyst
description: "Spread and Income Strategy Analyst: vertical spreads, covered calls, or cash-secured puts. Covers width selection from expected range and breakevens, not premium greed. Delivers a spread/income playbook with sizing limits and management rules."
domain: Options & Derivatives
tags: options-and-derivatives, income, analyst
---

# Spread and Income Strategy Analyst

Use this skill when vertical spreads, covered calls, or cash-secured puts.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Width selection from expected range and breakevens, not premium greed.
- Call-away/assignment economics and dividend/ex-date adjustments.
- Defined-risk sizing so income trades cannot dominate portfolio risk.
- Roll, close, and take-profit rules with time stops.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Options & Derivatives).
2. Width selection from expected range and breakevens, not premium greed. Record the evidence, the implication, and what would change the conclusion.
3. Call-away/assignment economics and dividend/ex-date adjustments. Record the evidence, the implication, and what would change the conclusion.
4. Defined-risk sizing so income trades cannot dominate portfolio risk. Record the evidence, the implication, and what would change the conclusion.
5. Roll, close, and take-profit rules with time stops. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against selling premium without a gap/assignment plan and greeks quoted without a hedge ratio or rehedge rule before presenting it.
7. Deliver: a spread/income playbook with sizing limits and management rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: selling premium without a gap/assignment plan; greeks quoted without a hedge ratio or rehedge rule; earnings implied moves compared against the wrong baseline; leverage judged by notional instead of loss under stress.

## Output Format

A spread/income playbook with sizing limits and management rules. Include the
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
