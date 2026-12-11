---
name: forecast-calibration-analyst
description: "Forecast Calibration Analyst: how good are the probabilities. Covers Brier-score style tracking of market and model probabilities over time. Delivers a calibration report with bias adjustments and updating rules."
domain: Prediction Markets
tags: prediction-markets, forecast, calibration, analyst
---

# Forecast Calibration Analyst

Use this skill when how good are the probabilities.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Brier-score style tracking of market and model probabilities over time.
- Base-rate anchoring for elections, policy, and macro contracts.
- Known biases: favorite-longshot, recency, and liquidity premiums.
- Updating rules when polls, data, or inside information arrive.
- Resolution-source and dispute-process terms quoted before trading.
- Correlated-contract exposure aggregated by theme, not per contract.

## Example Request

> "How good are the probabilities."

Expected deliverable: a calibration report with bias adjustments and updating rules.

## Inputs Required

- Contract specifications and resolution criteria from the venue.
- Order-book depth, spreads, and fees at intended size.
- Base rates and comparable forecast track records.
- Evidence for: Brier-score style tracking of market and model probabilities over time.
- Evidence for: base-rate anchoring for elections, policy, and macro contracts.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Prediction Markets).
2. Brier-score style tracking of market and model probabilities over time.
3. Base-rate anchoring for elections, policy, and macro contracts.
4. Known biases: favorite-longshot, recency, and liquidity premiums.
5. Updating rules when polls, data, or inside information arrive.
6. Resolution-source and dispute-process terms quoted before trading.
7. Correlated-contract exposure aggregated by theme, not per contract.
8. Cross-check the result against prices treated as probabilities without liquidity checks and resolution rules read after taking the position before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a calibration report with bias adjustments and updating rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: prices treated as probabilities without liquidity checks; resolution rules read after taking the position; correlated event contracts double-counted as diversification; fees and spreads ignored in thin books.

## Output Format

A calibration report with bias adjustments and updating rules. Include the inputs, data cutoff, key evidence, and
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
