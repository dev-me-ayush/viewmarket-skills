---
name: cross-currency-basis-analyst
description: "Cross-Currency Basis and Funding Analyst: dollar funding conditions. Covers cross-currency basis by pair and tenor as a funding-stress gauge. Delivers a funding-conditions note with tradable basis levels."
domain: FX & Rates
tags: fx-and-rates, basis, analyst
---

# Cross-Currency Basis and Funding Analyst

Use this skill when dollar funding conditions.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Cross-currency basis by pair and tenor as a funding-stress gauge.
- Quarter-end and year-end dislocation patterns.
- Funding alternatives and their all-in cost comparison.
- Implications for carry and hedged foreign-bond returns.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Cross-currency basis by pair and tenor as a funding-stress gauge. Record the evidence, the implication, and what would change the conclusion.
3. Quarter-end and year-end dislocation patterns. Record the evidence, the implication, and what would change the conclusion.
4. Funding alternatives and their all-in cost comparison. Record the evidence, the implication, and what would change the conclusion.
5. Implications for carry and hedged foreign-bond returns. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it.
7. Deliver: a funding-conditions note with tradable basis levels. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A funding-conditions note with tradable basis levels. Include the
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
