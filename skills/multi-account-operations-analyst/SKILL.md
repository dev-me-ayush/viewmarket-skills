---
name: multi-account-operations-analyst
description: "Multi-Account Operations Analyst: allocating across accounts fairly. Covers allocation methods (pro-rata, rotation, average price) with fairness checks. Delivers an allocation policy with fairness controls and error handling."
domain: Data, Brokerage & Account Operations
tags: data-brokerage-and-account-operations, multi, account, operations, analyst
---

# Multi-Account Operations Analyst

Use this skill when allocating across accounts fairly.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Allocation methods (pro-rata, rotation, average price) with fairness checks.
- Account restrictions, tax lots, and suitability differences honored per account.
- Block-trade documentation and post-allocation reporting.
- Error-correction procedures that never favor one account.
- A reconciliation sample tying feed/broker records to internal books.
- An incident contact and escalation path per vendor and broker.

## Example Request

> "Allocating across accounts fairly."

Expected deliverable: an allocation policy with fairness controls and error handling.

## Inputs Required

- Vendor/broker documentation for the exact APIs and order types used.
- Account constraints, margin terms, and entitlement scopes.
- Session calendars and symbol-master versions.
- Evidence for: allocation methods (pro-rata, rotation, average price) with fairness checks.
- Evidence for: account restrictions, tax lots, and suitability differences honored per account.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Data, Brokerage & Account Operations).
2. Allocation methods (pro-rata, rotation, average price) with fairness checks.
3. Account restrictions, tax lots, and suitability differences honored per account.
4. Block-trade documentation and post-allocation reporting.
5. Error-correction procedures that never favor one account.
6. A reconciliation sample tying feed/broker records to internal books.
7. An incident contact and escalation path per vendor and broker.
8. Cross-check the result against split/dividend adjustments applied twice or never and vendor failover that silently changes the signal before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an allocation policy with fairness controls and error handling. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: split/dividend adjustments applied twice or never; vendor failover that silently changes the signal; duplicate orders from retried submissions; paper and live credentials crossed.

## Output Format

An allocation policy with fairness controls and error handling. Include the inputs, data cutoff, key evidence, and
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
