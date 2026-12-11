---
name: tokenomics-analyst
description: "Tokenomics and Unlock Analyst: supply schedules and value accrual. Covers emission, burns, and fee-revenue accrual with sustainability checks. Delivers a tokenomics report with unlock calendar and overhang assessment."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, tokenomics, analyst
---

# Tokenomics and Unlock Analyst

Use this skill when supply schedules and value accrual.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Emission, burns, and fee-revenue accrual with sustainability checks.
- Vesting/unlock calendar by holder class and likely seller behavior.
- Insider and foundation allocation overhang versus float.
- Governance and upgrade risks that change the supply rules.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Emission, burns, and fee-revenue accrual with sustainability checks. Record the evidence, the implication, and what would change the conclusion.
3. Vesting/unlock calendar by holder class and likely seller behavior. Record the evidence, the implication, and what would change the conclusion.
4. Insider and foundation allocation overhang versus float. Record the evidence, the implication, and what would change the conclusion.
5. Governance and upgrade risks that change the supply rules. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: a tokenomics report with unlock calendar and overhang assessment. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A tokenomics report with unlock calendar and overhang assessment. Include the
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
