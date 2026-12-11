---
name: business-model-analyst
description: "Business Model Analyst: understanding how a company actually makes money. Covers revenue architecture: segments, pricing model, recurrence, and customer concentration. Delivers a business-model map with value chain, revenue mix, and key dependencies."
domain: Fundamental Research
tags: fundamental-research, model, analyst
---

# Business Model Analyst

Use this skill when understanding how a company actually makes money.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Revenue architecture: segments, pricing model, recurrence, and customer concentration.
- Cost structure and operating leverage through the cycle.
- Ecosystem position: suppliers, distributors, partners, and platform dependence.
- What must stay true for the model to keep compounding.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Fundamental Research).
2. Revenue architecture: segments, pricing model, recurrence, and customer concentration. Record the evidence, the implication, and what would change the conclusion.
3. Cost structure and operating leverage through the cycle. Record the evidence, the implication, and what would change the conclusion.
4. Ecosystem position: suppliers, distributors, partners, and platform dependence. Record the evidence, the implication, and what would change the conclusion.
5. What must stay true for the model to keep compounding. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against non-GAAP figures quoted without a GAAP reconciliation and guidance compared against stale consensus before presenting it.
7. Deliver: a business-model map with value chain, revenue mix, and key dependencies. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: non-GAAP figures quoted without a GAAP reconciliation; guidance compared against stale consensus; one-time items mistaken for operating performance; management commentary quoted without transcript evidence.

## Output Format

A business-model map with value chain, revenue mix, and key dependencies. Include the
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
