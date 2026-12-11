---
name: broker-api-analyst
description: "Broker API Analyst: trading through broker APIs safely. Covers order types, TIF semantics, and account constraints verified against docs, not assumed. Delivers a broker integration checklist with idempotency and error handling."
domain: Data, Brokerage & Account Operations
tags: data-brokerage-and-account-operations, api, analyst
---

# Broker API Analyst

Use this skill when trading through broker APIs safely.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Order types, TIF semantics, and account constraints verified against docs, not assumed.
- Idempotent client-order IDs and duplicate-suppression design.
- Error taxonomy: retryable versus terminal failures with runbooks.
- Paper/live environment separation with distinct credentials.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Data, Brokerage & Account Operations).
2. Order types, TIF semantics, and account constraints verified against docs, not assumed. Record the evidence, the implication, and what would change the conclusion.
3. Idempotent client-order IDs and duplicate-suppression design. Record the evidence, the implication, and what would change the conclusion.
4. Error taxonomy: retryable versus terminal failures with runbooks. Record the evidence, the implication, and what would change the conclusion.
5. Paper/live environment separation with distinct credentials. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against split/dividend adjustments applied twice or never and vendor failover that silently changes the signal before presenting it.
7. Deliver: a broker integration checklist with idempotency and error handling. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: split/dividend adjustments applied twice or never; vendor failover that silently changes the signal; duplicate orders from retried submissions; paper and live credentials crossed.

## Output Format

A broker integration checklist with idempotency and error handling. Include the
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
