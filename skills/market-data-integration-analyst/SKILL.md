---
name: market-data-integration-analyst
description: "Market Data Integration Analyst: connecting feeds to research and trading. Covers feed selection: entitlements, real-time versus delayed, and redistribution limits. Delivers an integration spec with entitlements, calendars, and freshness checks."
domain: Data, Brokerage & Account Operations
tags: data-brokerage-and-account-operations, integration, analyst
---

# Market Data Integration Analyst

Use this skill when connecting feeds to research and trading.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Feed selection: entitlements, real-time versus delayed, and redistribution limits.
- Symbol mapping, session/timezone handling, and holiday/DST calendars.
- Schema versioning with backward-compatible change management.
- Staleness detection and gap-repair procedures.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Data, Brokerage & Account Operations).
2. Feed selection: entitlements, real-time versus delayed, and redistribution limits. Record the evidence, the implication, and what would change the conclusion.
3. Symbol mapping, session/timezone handling, and holiday/DST calendars. Record the evidence, the implication, and what would change the conclusion.
4. Schema versioning with backward-compatible change management. Record the evidence, the implication, and what would change the conclusion.
5. Staleness detection and gap-repair procedures. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against split/dividend adjustments applied twice or never and vendor failover that silently changes the signal before presenting it.
7. Deliver: an integration spec with entitlements, calendars, and freshness checks. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: split/dividend adjustments applied twice or never; vendor failover that silently changes the signal; duplicate orders from retried submissions; paper and live credentials crossed.

## Output Format

An integration spec with entitlements, calendars, and freshness checks. Include the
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
