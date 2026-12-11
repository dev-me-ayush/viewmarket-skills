---
name: wash-sale-tax-lot-analyst
description: "Wash Sale and Tax Lot Analyst: tax-aware position management. Covers wash-sale window tracking across accounts and substantially-identical replacements. Delivers a tax-lot plan with wash-sale-safe replacement pairs."
domain: Compliance, Tax & Operations
tags: compliance-tax-and-operations, wash, sale, tax, lot
---

# Wash Sale and Tax Lot Analyst

Use this skill when tax-aware position management.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Wash-sale window tracking across accounts and substantially-identical replacements.
- FIFO versus specific-lot selection sequenced with harvest candidates.
- Gain/loss budgeting so rebalancing does not create surprise tax bills.
- Coordination rules when the same security sits in multiple accounts.
- A deadline calendar with an owner per obligation and evidence link.
- An escalation contact for brokers, custodians, and advisors.

## Example Request

> "Tax-aware position management."

Expected deliverable: a tax-lot plan with wash-sale-safe replacement pairs.

## Inputs Required

- Account types, jurisdictions, and holding-period records.
- Broker/custodian statements reconciled to internal lots.
- Current rule thresholds verified against official sources.
- Evidence for: wash-sale window tracking across accounts and substantially-identical replacements.
- Evidence for: FIFO versus specific-lot selection sequenced with harvest candidates.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Compliance, Tax & Operations).
2. Wash-sale window tracking across accounts and substantially-identical replacements.
3. FIFO versus specific-lot selection sequenced with harvest candidates.
4. Gain/loss budgeting so rebalancing does not create surprise tax bills.
5. Coordination rules when the same security sits in multiple accounts.
6. A deadline calendar with an owner per obligation and evidence link.
7. An escalation contact for brokers, custodians, and advisors.
8. Cross-check the result against wash-sale windows crossed across accounts and PDT and position limits discovered after the fact before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a tax-lot plan with wash-sale-safe replacement pairs. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: wash-sale windows crossed across accounts; PDT and position limits discovered after the fact; best-execution duties assumed satisfied by a single broker; pennies of tax saved with dollars of friction.

## Output Format

A tax-lot plan with wash-sale-safe replacement pairs. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Trace every reported figure back to fills or statements.
- Simulate wash-sale and limit checks across all linked accounts.
- Confirm retention periods and storage for orders and communications.
- Re-verify thresholds after any account or jurisdiction change.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Tax lots reconstructed from memory instead of statements.
- Limit breaches discovered in month-end reports.
- Records kept in personal notes that cannot be produced on request.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Verify rule thresholds against official sources at time of use; this skill is not tax advice.
