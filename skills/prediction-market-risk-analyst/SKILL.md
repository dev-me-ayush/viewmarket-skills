---
name: prediction-market-risk-analyst
description: "Prediction Market Execution and Risk Analyst: trading event contracts safely. Covers paper-trading-first workflow and phased live limits. Delivers an execution and risk checklist for event markets."
domain: Prediction Markets
tags: prediction-markets, prediction, market, risk, analyst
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
- Resolution-source and dispute-process terms quoted before trading.
- Correlated-contract exposure aggregated by theme, not per contract.

## Example Request

> "Trading event contracts safely."

Expected deliverable: an execution and risk checklist for event markets.

## Inputs Required

- Contract specifications and resolution criteria from the venue.
- Order-book depth, spreads, and fees at intended size.
- Base rates and comparable forecast track records.
- Evidence for: paper-trading-first workflow and phased live limits.
- Evidence for: resolution-dispute and platform-risk monitoring.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Prediction Markets).
2. Paper-trading-first workflow and phased live limits.
3. Resolution-dispute and platform-risk monitoring.
4. Position limits per event theme and settlement-currency risk.
5. Exit rules when new information invalidates the thesis.
6. Resolution-source and dispute-process terms quoted before trading.
7. Correlated-contract exposure aggregated by theme, not per contract.
8. Cross-check the result against prices treated as probabilities without liquidity checks and resolution rules read after taking the position before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an execution and risk checklist for event markets. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: prices treated as probabilities without liquidity checks; resolution rules read after taking the position; correlated event contracts double-counted as diversification; fees and spreads ignored in thin books.

## Output Format

An execution and risk checklist for event markets. Include the inputs, data cutoff, key evidence, and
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
