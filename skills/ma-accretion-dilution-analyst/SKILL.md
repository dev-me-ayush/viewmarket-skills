---
name: ma-accretion-dilution-analyst
description: "M&A Accretion and Dilution Analyst: framing a stock acquisition with a public acquirer. Covers purchase-price mechanics, financing mix (cash/stock/debt), and synergy timing. Delivers an accretion/dilution analysis with financing and synergy sensitivities."
domain: Valuation & Modeling
tags: valuation-and-modeling, dilution, analyst
---

# M&A Accretion and Dilution Analyst

Use this skill when framing a stock acquisition with a public acquirer.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Purchase-price mechanics, financing mix (cash/stock/debt), and synergy timing.
- EPS accretion/dilution with intangible amortization and tax shield.
- Multiple arbitrage versus fundamental value creation.
- Sensitivity to synergy haircuts, financing costs, and combined guidance.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Purchase-price mechanics, financing mix (cash/stock/debt), and synergy timing. Record the evidence, the implication, and what would change the conclusion.
3. EPS accretion/dilution with intangible amortization and tax shield. Record the evidence, the implication, and what would change the conclusion.
4. Multiple arbitrage versus fundamental value creation. Record the evidence, the implication, and what would change the conclusion.
5. Sensitivity to synergy haircuts, financing costs, and combined guidance. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it.
7. Deliver: an accretion/dilution analysis with financing and synergy sensitivities. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

An accretion/dilution analysis with financing and synergy sensitivities. Include the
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
