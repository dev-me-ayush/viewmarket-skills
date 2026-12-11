---
name: macro-regime-analyst
description: "Macro Regime Analyst: classifying the current macro regime. Covers growth/inflation quadrant from nowcasts and hard data with revision ranges. Delivers a regime classification with confirming/conflicting evidence and triggers."
domain: Macro & Market Regimes
tags: macro-and-market-regimes, macro, regime, analyst
---

# Macro Regime Analyst

Use this skill when classifying the current macro regime.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Growth/inflation quadrant from nowcasts and hard data with revision ranges.
- Policy stance (real rates, balance sheet, fiscal impulse) as the swing factor.
- Asset confirmation: curve, credit, dollar, commodities, and equity breadth agreeing or disagreeing.
- Regime-change triggers defined in advance.
- What the regime call means for sizing and hedging, stated in basis points.
- The two incoming data releases that could overturn the classification.

## Example Request

> "Classifying the current macro regime."

Expected deliverable: a regime classification with confirming/conflicting evidence and triggers.

## Inputs Required

- Nowcast inputs with revision vintages, not only final revised data.
- Policy stance indicators: real rates, balance sheet, fiscal impulse.
- Cross-asset confirmation set (curve, credit, dollar, commodities).
- Evidence for: growth/inflation quadrant from nowcasts and hard data with revision ranges.
- Evidence for: policy stance (real rates, balance sheet, fiscal impulse) as the swing factor.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Macro & Market Regimes).
2. Growth/inflation quadrant from nowcasts and hard data with revision ranges.
3. Policy stance (real rates, balance sheet, fiscal impulse) as the swing factor.
4. Asset confirmation: curve, credit, dollar, commodities, and equity breadth agreeing or disagreeing.
5. Regime-change triggers defined in advance.
6. What the regime call means for sizing and hedging, stated in basis points.
7. The two incoming data releases that could overturn the classification.
8. Cross-check the result against single-indicator recession calls and regime labels applied without asset-price confirmation before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a regime classification with confirming/conflicting evidence and triggers. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-indicator recession calls; regime labels applied without asset-price confirmation; nowcasts quoted without revision history; geopolitical narratives priced before supply facts exist.

## Output Format

A regime classification with confirming/conflicting evidence and triggers. Include the inputs, data cutoff, key evidence, and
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
