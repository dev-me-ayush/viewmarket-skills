---
name: prediction-market-risk-analyst
description: "Prediction Market Execution and Risk Analyst: trading event contracts safely. Covers paper-trading-first workflow and phased live limits. Delivers an execution and risk checklist for event markets."
domain: Prediction Markets
tags: prediction-markets, risk, analyst
---

# Prediction Market Execution and Risk Analyst

Use this skill when trading event contracts safely.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Paper-trading-first workflow and phased live limits.
- Resolution-dispute and platform-risk monitoring.
- Position limits per event theme and settlement-currency risk.
- Exit rules when new information invalidates the thesis.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Prediction Markets).
2. Paper-trading-first workflow and phased live limits. Record the evidence, the implication, and what would change the conclusion.
3. Resolution-dispute and platform-risk monitoring. Record the evidence, the implication, and what would change the conclusion.
4. Position limits per event theme and settlement-currency risk. Record the evidence, the implication, and what would change the conclusion.
5. Exit rules when new information invalidates the thesis. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against prices treated as probabilities without liquidity checks and resolution rules read after taking the position before presenting it.
7. Deliver: an execution and risk checklist for event markets. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: prices treated as probabilities without liquidity checks; resolution rules read after taking the position; correlated event contracts double-counted as diversification; fees and spreads ignored in thin books.

## Output Format

An execution and risk checklist for event markets. Include the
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
