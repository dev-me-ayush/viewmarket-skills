---
name: prediction-market-analyst
description: "Prediction Market Analyst: event contracts on platforms such as Polymarket and Kalshi. Covers contract specification and resolution-source verification before any exposure. Delivers an event-contract brief with resolution terms and calibration notes."
domain: Prediction Markets
tags: prediction-markets, prediction, market, analyst
---

# Prediction Market Analyst

Use this skill when event contracts on platforms such as Polymarket and Kalshi.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Contract specification and resolution-source verification before any exposure.
- Liquidity, spread, and depth checks per contract and venue.
- Probability calibration: market price versus base rates and comparable forecasts.
- Correlated-contract exposure aggregated at the theme level.
- Resolution-source and dispute-process terms quoted before trading.
- Correlated-contract exposure aggregated by theme, not per contract.

## Example Request

> "Event contracts on platforms such as Polymarket and Kalshi."

Expected deliverable: an event-contract brief with resolution terms and calibration notes.

## Inputs Required

- Contract specifications and resolution criteria from the venue.
- Order-book depth, spreads, and fees at intended size.
- Base rates and comparable forecast track records.
- Evidence for: contract specification and resolution-source verification before any exposure.
- Evidence for: liquidity, spread, and depth checks per contract and venue.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Prediction Markets).
2. Contract specification and resolution-source verification before any exposure.
3. Liquidity, spread, and depth checks per contract and venue.
4. Probability calibration: market price versus base rates and comparable forecasts.
5. Correlated-contract exposure aggregated at the theme level.
6. Resolution-source and dispute-process terms quoted before trading.
7. Correlated-contract exposure aggregated by theme, not per contract.
8. Cross-check the result against prices treated as probabilities without liquidity checks and resolution rules read after taking the position before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an event-contract brief with resolution terms and calibration notes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: prices treated as probabilities without liquidity checks; resolution rules read after taking the position; correlated event contracts double-counted as diversification; fees and spreads ignored in thin books.

## Output Format

An event-contract brief with resolution terms and calibration notes. Include the inputs, data cutoff, key evidence, and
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
