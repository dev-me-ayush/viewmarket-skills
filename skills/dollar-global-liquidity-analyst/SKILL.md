---
name: dollar-global-liquidity-analyst
description: "Dollar and Global Liquidity Analyst: dollar cycle and global funding. Covers dollar trend drivers: rate differentials, terms of trade, reserve flows. Delivers a dollar/liquidity brief with transmission channels to portfolios."
domain: Macro & Market Regimes
tags: macro-and-market-regimes, dollar, global, liquidity, analyst
---

# Dollar and Global Liquidity Analyst

Use this skill when dollar cycle and global funding.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Dollar trend drivers: rate differentials, terms of trade, reserve flows.
- Global liquidity proxies (central-bank balance sheets, repo, cross-currency basis).
- Transmission to EM assets, commodities, and multinational earnings.
- Dollar extremes and mean-reversion conditions.
- What the regime call means for sizing and hedging, stated in basis points.
- The two incoming data releases that could overturn the classification.

## Example Request

> "Dollar cycle and global funding."

Expected deliverable: a dollar/liquidity brief with transmission channels to portfolios.

## Inputs Required

- Nowcast inputs with revision vintages, not only final revised data.
- Policy stance indicators: real rates, balance sheet, fiscal impulse.
- Cross-asset confirmation set (curve, credit, dollar, commodities).
- Evidence for: dollar trend drivers: rate differentials, terms of trade, reserve flows.
- Evidence for: global liquidity proxies (central-bank balance sheets, repo, cross-currency basis).
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Macro & Market Regimes).
2. Dollar trend drivers: rate differentials, terms of trade, reserve flows.
3. Global liquidity proxies (central-bank balance sheets, repo, cross-currency basis).
4. Transmission to EM assets, commodities, and multinational earnings.
5. Dollar extremes and mean-reversion conditions.
6. What the regime call means for sizing and hedging, stated in basis points.
7. The two incoming data releases that could overturn the classification.
8. Cross-check the result against single-indicator recession calls and regime labels applied without asset-price confirmation before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a dollar/liquidity brief with transmission channels to portfolios. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-indicator recession calls; regime labels applied without asset-price confirmation; nowcasts quoted without revision history; geopolitical narratives priced before supply facts exist.

## Output Format

A dollar/liquidity brief with transmission channels to portfolios. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Require at least two independent data families to agree before labeling a regime.
- Compare the call with market pricing (OIS, spreads) and explain gaps.
- Restate the classification using only data available at past turning points.
- Flag single-release conclusions explicitly.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Curve-only recession calls repeated for several years.
- Revised-later data used to claim the regime was obvious in real time.
- Geopolitical headlines traded before supply facts exist.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Label every macro claim with its data vintage and confidence grade.
