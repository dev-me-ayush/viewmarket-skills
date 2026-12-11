---
name: options-strategy-analyzer
description: "Options Strategy Analyzer: structuring a directional, income, or hedging options trade. Covers objective first: hedge, income, leverage, or defined-risk speculation, with payoff diagram in words. Delivers a strategy card with structure, breakevens, max loss, and adjustment rules."
domain: Options & Derivatives
tags: options-and-derivatives, strategy, analyzer
---

# Options Strategy Analyzer

Use this skill when structuring a directional, income, or hedging options trade.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Objective first: hedge, income, leverage, or defined-risk speculation, with payoff diagram in words.
- Strike/tenor selection from implied volatility, skew, and event calendar.
- Maximum loss, breakevens, assignment and early-exercise handling.
- Exit and adjustment rules written before entry.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Options & Derivatives).
2. Objective first: hedge, income, leverage, or defined-risk speculation, with payoff diagram in words. Record the evidence, the implication, and what would change the conclusion.
3. Strike/tenor selection from implied volatility, skew, and event calendar. Record the evidence, the implication, and what would change the conclusion.
4. Maximum loss, breakevens, assignment and early-exercise handling. Record the evidence, the implication, and what would change the conclusion.
5. Exit and adjustment rules written before entry. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against selling premium without a gap/assignment plan and greeks quoted without a hedge ratio or rehedge rule before presenting it.
7. Deliver: a strategy card with structure, breakevens, max loss, and adjustment rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: selling premium without a gap/assignment plan; greeks quoted without a hedge ratio or rehedge rule; earnings implied moves compared against the wrong baseline; leverage judged by notional instead of loss under stress.

## Output Format

A strategy card with structure, breakevens, max loss, and adjustment rules. Include the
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
