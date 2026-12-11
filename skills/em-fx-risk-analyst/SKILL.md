---
name: em-fx-risk-analyst
description: "Emerging Markets FX Risk Analyst: EM currency exposure and crises. Covers reserve adequacy (months of imports, short-term debt cover) and CDS pricing. Delivers an EM risk dashboard with reserve/CDS context and limits."
domain: FX & Rates
tags: fx-and-rates, risk, analyst
---

# Emerging Markets FX Risk Analyst

Use this skill when EM currency exposure and crises.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Reserve adequacy (months of imports, short-term debt cover) and CDS pricing.
- External refinancing walls and capital-flow sensitivity.
- Contagion channels from regional or commodity shocks.
- Position limits and liquidity haircuts specific to EM pairs.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Reserve adequacy (months of imports, short-term debt cover) and CDS pricing. Record the evidence, the implication, and what would change the conclusion.
3. External refinancing walls and capital-flow sensitivity. Record the evidence, the implication, and what would change the conclusion.
4. Contagion channels from regional or commodity shocks. Record the evidence, the implication, and what would change the conclusion.
5. Position limits and liquidity haircuts specific to EM pairs. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it.
7. Deliver: an EM risk dashboard with reserve/CDS context and limits. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

An EM risk dashboard with reserve/CDS context and limits. Include the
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
