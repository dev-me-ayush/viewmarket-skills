---
name: operational-risk-analyst
description: "Operational Risk and Incident Playbook Analyst: when systems or brokers fail mid-trade. Covers failure-mode inventory: feed outage, broker disconnect, bad data, fat finger, runaway bot. Delivers an incident playbook with drills and contact tree."
domain: Compliance, Tax & Operations
tags: compliance-tax-and-operations, risk, analyst
---

# Operational Risk and Incident Playbook Analyst

Use this skill when when systems or brokers fail mid-trade.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Failure-mode inventory: feed outage, broker disconnect, bad data, fat finger, runaway bot.
- Kill switches and order-cancel-all procedures rehearsed.
- Incident timeline, loss attribution, and post-mortem template.
- Vendor/broker contact tree tested quarterly.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Compliance, Tax & Operations).
2. Failure-mode inventory: feed outage, broker disconnect, bad data, fat finger, runaway bot. Record the evidence, the implication, and what would change the conclusion.
3. Kill switches and order-cancel-all procedures rehearsed. Record the evidence, the implication, and what would change the conclusion.
4. Incident timeline, loss attribution, and post-mortem template. Record the evidence, the implication, and what would change the conclusion.
5. Vendor/broker contact tree tested quarterly. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against wash-sale windows crossed across accounts and PDT and position limits discovered after the fact before presenting it.
7. Deliver: an incident playbook with drills and contact tree. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: wash-sale windows crossed across accounts; PDT and position limits discovered after the fact; best-execution duties assumed satisfied by a single broker; pennies of tax saved with dollars of friction.

## Output Format

An incident playbook with drills and contact tree. Include the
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
