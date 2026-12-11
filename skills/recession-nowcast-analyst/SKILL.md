---
name: recession-nowcast-analyst
description: "Recession Nowcast Analyst: probability of recession over the next 4-4 quarters. Covers labor-market momentum (claims, payroll breadth, temp help) as coincident truth serum. Delivers a recession probability range with signal-by-signal evidence."
domain: Macro & Market Regimes
tags: macro-and-market-regimes, recession, nowcast, analyst
---

# Recession Nowcast Analyst

Use this skill when probability of recession over the next 4-4 quarters.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Labor-market momentum (claims, payroll breadth, temp help) as coincident truth serum.
- Curve/credit signals weighted by their post-1990 reliability, not mythology.
- Sector earnings breadth and inventory cycles as confirmation.
- Scenario loss estimates by asset class if recession arrives.
- What the regime call means for sizing and hedging, stated in basis points.
- The two incoming data releases that could overturn the classification.

## Example Request

> "Probability of recession over the next 4-4 quarters."

Expected deliverable: a recession probability range with signal-by-signal evidence.

## Inputs Required

- Nowcast inputs with revision vintages, not only final revised data.
- Policy stance indicators: real rates, balance sheet, fiscal impulse.
- Cross-asset confirmation set (curve, credit, dollar, commodities).
- Evidence for: labor-market momentum (claims, payroll breadth, temp help) as coincident truth serum.
- Evidence for: curve/credit signals weighted by their post-1990 reliability, not mythology.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Macro & Market Regimes).
2. Labor-market momentum (claims, payroll breadth, temp help) as coincident truth serum.
3. Curve/credit signals weighted by their post-1990 reliability, not mythology.
4. Sector earnings breadth and inventory cycles as confirmation.
5. Scenario loss estimates by asset class if recession arrives.
6. What the regime call means for sizing and hedging, stated in basis points.
7. The two incoming data releases that could overturn the classification.
8. Cross-check the result against single-indicator recession calls and regime labels applied without asset-price confirmation before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a recession probability range with signal-by-signal evidence. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-indicator recession calls; regime labels applied without asset-price confirmation; nowcasts quoted without revision history; geopolitical narratives priced before supply facts exist.

## Output Format

A recession probability range with signal-by-signal evidence. Include the inputs, data cutoff, key evidence, and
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
