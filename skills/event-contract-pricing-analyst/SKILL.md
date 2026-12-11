---
name: event-contract-pricing-analyst
description: "Event Contract Pricing Analyst: valuing binary and scalar event contracts. Covers expected-value math with fees, spreads, and slippage for the intended size. Delivers a pricing memo with EV math and size limits."
domain: Prediction Markets
tags: prediction-markets, pricing, analyst
---

# Event Contract Pricing Analyst

Use this skill when valuing binary and scalar event contracts.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Expected-value math with fees, spreads, and slippage for the intended size.
- Scenario trees for multi-outcome and scalar markets.
- Arbitrage checks across venues and related contracts with leg risk.
- Sizing by Kelly-style fractions capped for model uncertainty.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Prediction Markets).
2. Expected-value math with fees, spreads, and slippage for the intended size. Record the evidence, the implication, and what would change the conclusion.
3. Scenario trees for multi-outcome and scalar markets. Record the evidence, the implication, and what would change the conclusion.
4. Arbitrage checks across venues and related contracts with leg risk. Record the evidence, the implication, and what would change the conclusion.
5. Sizing by Kelly-style fractions capped for model uncertainty. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against prices treated as probabilities without liquidity checks and resolution rules read after taking the position before presenting it.
7. Deliver: a pricing memo with EV math and size limits. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: prices treated as probabilities without liquidity checks; resolution rules read after taking the position; correlated event contracts double-counted as diversification; fees and spreads ignored in thin books.

## Output Format

A pricing memo with EV math and size limits. Include the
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
