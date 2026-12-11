---
name: unit-economics-analyst
description: "Unit Economics Analyst: evaluating subscription or transaction economics. Covers CAC, LTV, and payback by cohort, including fully loaded acquisition cost. Delivers a unit-economics scorecard with cohort evidence and break-even framing."
domain: Fundamental Research
tags: fundamental-research, economics, analyst
---

# Unit Economics Analyst

Use this skill when evaluating subscription or transaction economics.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- CAC, LTV, and payback by cohort, including fully loaded acquisition cost.
- Retention curves, churn drivers, and expansion revenue quality.
- Contribution margin after variable servicing and support costs.
- Scale sensitivity: which unit metrics improve or worsen with growth.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Fundamental Research).
2. CAC, LTV, and payback by cohort, including fully loaded acquisition cost. Record the evidence, the implication, and what would change the conclusion.
3. Retention curves, churn drivers, and expansion revenue quality. Record the evidence, the implication, and what would change the conclusion.
4. Contribution margin after variable servicing and support costs. Record the evidence, the implication, and what would change the conclusion.
5. Scale sensitivity: which unit metrics improve or worsen with growth. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against non-GAAP figures quoted without a GAAP reconciliation and guidance compared against stale consensus before presenting it.
7. Deliver: a unit-economics scorecard with cohort evidence and break-even framing. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: non-GAAP figures quoted without a GAAP reconciliation; guidance compared against stale consensus; one-time items mistaken for operating performance; management commentary quoted without transcript evidence.

## Output Format

A unit-economics scorecard with cohort evidence and break-even framing. Include the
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
