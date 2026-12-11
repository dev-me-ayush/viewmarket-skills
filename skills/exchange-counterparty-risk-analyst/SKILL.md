---
name: exchange-counterparty-risk-analyst
description: "Exchange and Counterparty Risk Analyst: choosing and monitoring crypto venues. Covers proof-of-reserves quality, custody model, and withdrawal behavior checks. Delivers a venue scorecard with exposure limits and exit triggers."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, risk, analyst
---

# Exchange and Counterparty Risk Analyst

Use this skill when choosing and monitoring crypto venues.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Proof-of-reserves quality, custody model, and withdrawal behavior checks.
- Jurisdiction, licensing, and sanctions exposure per venue.
- Concentration limits and hot-wallet monitoring triggers.
- Exit plan rehearsed before it is needed.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Proof-of-reserves quality, custody model, and withdrawal behavior checks. Record the evidence, the implication, and what would change the conclusion.
3. Jurisdiction, licensing, and sanctions exposure per venue. Record the evidence, the implication, and what would change the conclusion.
4. Concentration limits and hot-wallet monitoring triggers. Record the evidence, the implication, and what would change the conclusion.
5. Exit plan rehearsed before it is needed. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: a venue scorecard with exposure limits and exit triggers. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A venue scorecard with exposure limits and exit triggers. Include the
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
