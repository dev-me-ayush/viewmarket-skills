---
name: corporate-actions-analyst
description: "Corporate Actions and Adjustments Analyst: splits, dividends, mergers, and spin-offs in data. Covers adjustment methodology (price versus total-return) chosen per use case. Delivers an adjustments policy with worked verification examples."
domain: Data, Brokerage & Account Operations
tags: data-brokerage-and-account-operations, actions, analyst
---

# Corporate Actions and Adjustments Analyst

Use this skill when splits, dividends, mergers, and spin-offs in data.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Adjustment methodology (price versus total-return) chosen per use case.
- Merger consideration, spin-off allocation, and mandatory/voluntary action handling.
- Restatement and revision policy for backfills.
- Verification samples against exchange notices.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Data, Brokerage & Account Operations).
2. Adjustment methodology (price versus total-return) chosen per use case. Record the evidence, the implication, and what would change the conclusion.
3. Merger consideration, spin-off allocation, and mandatory/voluntary action handling. Record the evidence, the implication, and what would change the conclusion.
4. Restatement and revision policy for backfills. Record the evidence, the implication, and what would change the conclusion.
5. Verification samples against exchange notices. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against split/dividend adjustments applied twice or never and vendor failover that silently changes the signal before presenting it.
7. Deliver: an adjustments policy with worked verification examples. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: split/dividend adjustments applied twice or never; vendor failover that silently changes the signal; duplicate orders from retried submissions; paper and live credentials crossed.

## Output Format

An adjustments policy with worked verification examples. Include the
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
