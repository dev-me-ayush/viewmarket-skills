---
name: growth-inflation-analyst
description: "Growth and Inflation Regime Analyst: splitting growth from inflation signals. Covers activity nowcasts (PMI, labor, production) versus price nowcasts (CPI/PCE components). Delivers a two-axis regime read with component evidence."
domain: Macro & Market Regimes
tags: macro-and-market-regimes, inflation, analyst
---

# Growth and Inflation Regime Analyst

Use this skill when splitting growth from inflation signals.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Activity nowcasts (PMI, labor, production) versus price nowcasts (CPI/PCE components).
- Sticky versus volatile inflation components and shelter lags.
- Growth-inflation combinations mapped to equity style and duration preferences.
- Data-revision risk on the latest prints.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Macro & Market Regimes).
2. Activity nowcasts (PMI, labor, production) versus price nowcasts (CPI/PCE components). Record the evidence, the implication, and what would change the conclusion.
3. Sticky versus volatile inflation components and shelter lags. Record the evidence, the implication, and what would change the conclusion.
4. Growth-inflation combinations mapped to equity style and duration preferences. Record the evidence, the implication, and what would change the conclusion.
5. Data-revision risk on the latest prints. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against single-indicator recession calls and regime labels applied without asset-price confirmation before presenting it.
7. Deliver: a two-axis regime read with component evidence. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: single-indicator recession calls; regime labels applied without asset-price confirmation; nowcasts quoted without revision history; geopolitical narratives priced before supply facts exist.

## Output Format

A two-axis regime read with component evidence. Include the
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
