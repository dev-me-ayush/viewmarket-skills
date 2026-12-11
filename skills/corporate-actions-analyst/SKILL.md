---
name: corporate-actions-analyst
description: "Corporate Actions and Adjustments Analyst: splits, dividends, mergers, and spin-offs in data. Covers adjustment methodology (price versus total-return) chosen per use case. Delivers an adjustments policy with worked verification examples."
domain: Data, Brokerage & Account Operations
tags: data-brokerage-and-account-operations, corporate, actions, analyst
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
- A reconciliation sample tying feed/broker records to internal books.
- An incident contact and escalation path per vendor and broker.

## Example Request

> "Splits, dividends, mergers, and spin-offs in data."

Expected deliverable: an adjustments policy with worked verification examples.

## Inputs Required

- Vendor/broker documentation for the exact APIs and order types used.
- Account constraints, margin terms, and entitlement scopes.
- Session calendars and symbol-master versions.
- Evidence for: adjustment methodology (price versus total-return) chosen per use case.
- Evidence for: merger consideration, spin-off allocation, and mandatory/voluntary action handling.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Data, Brokerage & Account Operations).
2. Adjustment methodology (price versus total-return) chosen per use case.
3. Merger consideration, spin-off allocation, and mandatory/voluntary action handling.
4. Restatement and revision policy for backfills.
5. Verification samples against exchange notices.
6. A reconciliation sample tying feed/broker records to internal books.
7. An incident contact and escalation path per vendor and broker.
8. Cross-check the result against split/dividend adjustments applied twice or never and vendor failover that silently changes the signal before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an adjustments policy with worked verification examples. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: split/dividend adjustments applied twice or never; vendor failover that silently changes the signal; duplicate orders from retried submissions; paper and live credentials crossed.

## Output Format

An adjustments policy with worked verification examples. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Send paper orders through every order type before live use.
- Verify idempotency by resubmitting with the same client order ID.
- Diff symbol mappings and corporate actions against exchange notices.
- Confirm paper and live credentials cannot be crossed by configuration.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Duplicate orders after network retries without idempotency.
- Silent vendor failover changing signal values mid-test.
- Adjustment factors applied twice after a vendor schema change.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Trading keys get least-privilege scopes, IP allowlists, and a rotation schedule; research keys stay read-only.
