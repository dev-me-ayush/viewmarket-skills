---
name: event-contract-pricing-analyst
description: "Event Contract Pricing Analyst: valuing binary and scalar event contracts. Covers expected-value math with fees, spreads, and slippage for the intended size. Delivers a pricing memo with EV math and size limits."
domain: Prediction Markets
tags: prediction-markets, event, contract, pricing, analyst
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
- Resolution-source and dispute-process terms quoted before trading.
- Correlated-contract exposure aggregated by theme, not per contract.

## Example Request

> "Valuing binary and scalar event contracts."

Expected deliverable: a pricing memo with EV math and size limits.

## Inputs Required

- Contract specifications and resolution criteria from the venue.
- Order-book depth, spreads, and fees at intended size.
- Base rates and comparable forecast track records.
- Evidence for: expected-value math with fees, spreads, and slippage for the intended size.
- Evidence for: scenario trees for multi-outcome and scalar markets.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Prediction Markets).
2. Expected-value math with fees, spreads, and slippage for the intended size.
3. Scenario trees for multi-outcome and scalar markets.
4. Arbitrage checks across venues and related contracts with leg risk.
5. Sizing by Kelly-style fractions capped for model uncertainty.
6. Resolution-source and dispute-process terms quoted before trading.
7. Correlated-contract exposure aggregated by theme, not per contract.
8. Cross-check the result against prices treated as probabilities without liquidity checks and resolution rules read after taking the position before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a pricing memo with EV math and size limits. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: prices treated as probabilities without liquidity checks; resolution rules read after taking the position; correlated event contracts double-counted as diversification; fees and spreads ignored in thin books.

## Output Format

A pricing memo with EV math and size limits. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Recompute expected value net of fees and realistic slippage.
- Compare market prices with base-rate frequencies for similar events.
- Verify settlement currency and platform withdrawal behavior.
- Paper-trade the workflow before live capital.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Thin-book prices treated as probabilities.
- Resolution ambiguity discovered after position entry.
- Thematic concentration disguised as many small contracts.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Cap size by theme and by model uncertainty, and read resolution rules first.
