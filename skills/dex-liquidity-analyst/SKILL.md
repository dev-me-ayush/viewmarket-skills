---
name: dex-liquidity-analyst
description: "DEX Liquidity and Execution Analyst: routing trades on decentralized venues. Covers pool depth, fee tier, and price-impact curves for the intended size. Delivers a DEX execution plan with impact estimates and MEV controls."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, liquidity, analyst
---

# DEX Liquidity and Execution Analyst

Use this skill when routing trades on decentralized venues.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Pool depth, fee tier, and price-impact curves for the intended size.
- MEV/sandwich exposure and private-RPC or batch-auction mitigation.
- Impermanent-loss and fee-income math for LP decisions.
- Bridge and settlement risks when holding or moving assets.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Pool depth, fee tier, and price-impact curves for the intended size. Record the evidence, the implication, and what would change the conclusion.
3. MEV/sandwich exposure and private-RPC or batch-auction mitigation. Record the evidence, the implication, and what would change the conclusion.
4. Impermanent-loss and fee-income math for LP decisions. Record the evidence, the implication, and what would change the conclusion.
5. Bridge and settlement risks when holding or moving assets. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: a DEX execution plan with impact estimates and MEV controls. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A DEX execution plan with impact estimates and MEV controls. Include the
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
