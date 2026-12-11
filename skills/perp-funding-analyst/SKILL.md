---
name: perp-funding-analyst
description: "Perpetual Futures and Funding Analyst: perpetual swap positioning and carries. Covers funding-rate level, persistence, and cash-and-carry economics after fees. Delivers a perp positioning report with carry math and cascade levels."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, funding, analyst
---

# Perpetual Futures and Funding Analyst

Use this skill when perpetual swap positioning and carries.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Funding-rate level, persistence, and cash-and-carry economics after fees.
- Open-interest build-up versus price confirmation or divergence.
- Liquidation-cascade levels from clustered leverage.
- Venue differences in funding mechanics and mark-price sources.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Funding-rate level, persistence, and cash-and-carry economics after fees. Record the evidence, the implication, and what would change the conclusion.
3. Open-interest build-up versus price confirmation or divergence. Record the evidence, the implication, and what would change the conclusion.
4. Liquidation-cascade levels from clustered leverage. Record the evidence, the implication, and what would change the conclusion.
5. Venue differences in funding mechanics and mark-price sources. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: a perp positioning report with carry math and cascade levels. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A perp positioning report with carry math and cascade levels. Include the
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
