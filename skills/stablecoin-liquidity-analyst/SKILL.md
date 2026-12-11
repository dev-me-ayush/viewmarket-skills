---
name: stablecoin-liquidity-analyst
description: "Stablecoin and Liquidity Analyst: stablecoin supply as a market signal. Covers aggregate and per-venue stablecoin supply growth versus risk-asset prices. Delivers a stablecoin liquidity note with depeg-risk flags."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, liquidity, analyst
---

# Stablecoin and Liquidity Analyst

Use this skill when stablecoin supply as a market signal.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Aggregate and per-venue stablecoin supply growth versus risk-asset prices.
- Depeg and issuer risks by stablecoin type and collateral.
- Yield-bearing stablecoin tradeoffs versus money-market alternatives.
- Crypto liquidity spirals when stablecoin credit tightens.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Aggregate and per-venue stablecoin supply growth versus risk-asset prices. Record the evidence, the implication, and what would change the conclusion.
3. Depeg and issuer risks by stablecoin type and collateral. Record the evidence, the implication, and what would change the conclusion.
4. Yield-bearing stablecoin tradeoffs versus money-market alternatives. Record the evidence, the implication, and what would change the conclusion.
5. Crypto liquidity spirals when stablecoin credit tightens. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: a stablecoin liquidity note with depeg-risk flags. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A stablecoin liquidity note with depeg-risk flags. Include the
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
