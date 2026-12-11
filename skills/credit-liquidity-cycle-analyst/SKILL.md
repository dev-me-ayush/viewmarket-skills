---
name: credit-liquidity-cycle-analyst
description: "Credit and Liquidity Cycle Analyst: credit spreads and financial conditions. Covers investment-grade and high-yield spread levels versus default and issuance context. Delivers a credit-cycle memo with leading indicators and refinancing map."
domain: Macro & Market Regimes
tags: macro-and-market-regimes, cycle, analyst
---

# Credit and Liquidity Cycle Analyst

Use this skill when credit spreads and financial conditions.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Investment-grade and high-yield spread levels versus default and issuance context.
- Financial-conditions indices decomposed into rates, credit, FX, and equity channels.
- Bank lending standards and refinancing walls.
- Liquidity spirals: when spreads feed back into growth.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Macro & Market Regimes).
2. Investment-grade and high-yield spread levels versus default and issuance context. Record the evidence, the implication, and what would change the conclusion.
3. Financial-conditions indices decomposed into rates, credit, FX, and equity channels. Record the evidence, the implication, and what would change the conclusion.
4. Bank lending standards and refinancing walls. Record the evidence, the implication, and what would change the conclusion.
5. Liquidity spirals: when spreads feed back into growth. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-indicator recession calls and regime labels applied without asset-price confirmation before presenting it.
7. Deliver: a credit-cycle memo with leading indicators and refinancing map. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-indicator recession calls; regime labels applied without asset-price confirmation; nowcasts quoted without revision history; geopolitical narratives priced before supply facts exist.

## Output Format

A credit-cycle memo with leading indicators and refinancing map. Include the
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
