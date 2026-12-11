---
name: crypto-tax-analyst
description: "Crypto Tax and Reporting Analyst: cost basis and reporting for digital assets. Covers lot accounting (FIFO/specific identification) with exchange-export reconciliation. Delivers a crypto tax workpaper set with lot ledger and open items."
domain: Compliance, Tax & Operations
tags: compliance-tax-and-operations, tax, analyst
---

# Crypto Tax and Reporting Analyst

Use this skill when cost basis and reporting for digital assets.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Lot accounting (FIFO/specific identification) with exchange-export reconciliation.
- Staking, lending, and fork/airdrop income characterization.
- Cross-border reporting triggers (foreign account and exchange rules).
- Record retention tying every disposal to a source document.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Compliance, Tax & Operations).
2. Lot accounting (FIFO/specific identification) with exchange-export reconciliation. Record the evidence, the implication, and what would change the conclusion.
3. Staking, lending, and fork/airdrop income characterization. Record the evidence, the implication, and what would change the conclusion.
4. Cross-border reporting triggers (foreign account and exchange rules). Record the evidence, the implication, and what would change the conclusion.
5. Record retention tying every disposal to a source document. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against wash-sale windows crossed across accounts and PDT and position limits discovered after the fact before presenting it.
7. Deliver: a crypto tax workpaper set with lot ledger and open items. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: wash-sale windows crossed across accounts; PDT and position limits discovered after the fact; best-execution duties assumed satisfied by a single broker; pennies of tax saved with dollars of friction.

## Output Format

A crypto tax workpaper set with lot ledger and open items. Include the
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
