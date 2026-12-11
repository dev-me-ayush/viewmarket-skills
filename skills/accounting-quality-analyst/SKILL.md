---
name: accounting-quality-analyst
description: "Accounting Quality and Red Flags Analyst: screening for aggressive or fragile accounting. Covers accrual anomalies, non-GAAP adjustments versus GAAP, and recurring 'one-time' items. Delivers a red-flag register with severity grades and follow-up checks."
domain: Fundamental Research
tags: fundamental-research, quality, analyst
---

# Accounting Quality and Red Flags Analyst

Use this skill when screening for aggressive or fragile accounting.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Accrual anomalies, non-GAAP adjustments versus GAAP, and recurring 'one-time' items.
- Related-party transactions, auditor changes, and late filings.
- Working-capital and capex capitalization red flags.
- Cash-tax versus book-tax gaps and other divergence signals.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Fundamental Research).
2. Accrual anomalies, non-GAAP adjustments versus GAAP, and recurring 'one-time' items. Record the evidence, the implication, and what would change the conclusion.
3. Related-party transactions, auditor changes, and late filings. Record the evidence, the implication, and what would change the conclusion.
4. Working-capital and capex capitalization red flags. Record the evidence, the implication, and what would change the conclusion.
5. Cash-tax versus book-tax gaps and other divergence signals. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against non-GAAP figures quoted without a GAAP reconciliation and guidance compared against stale consensus before presenting it.
7. Deliver: a red-flag register with severity grades and follow-up checks. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: non-GAAP figures quoted without a GAAP reconciliation; guidance compared against stale consensus; one-time items mistaken for operating performance; management commentary quoted without transcript evidence.

## Output Format

A red-flag register with severity grades and follow-up checks. Include the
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
