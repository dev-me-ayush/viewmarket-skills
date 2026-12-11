---
name: valuation-suite
description: "Valuation Suite: a user wants a defensible intrinsic-value range. Covers triangulate comparable multiples, DCF, reverse DCF, and sum-of-the-parts and reconcile differences. Delivers a valuation range with method-by-method bridges and key sensitivities."
domain: Valuation & Modeling
tags: valuation-and-modeling, valuation, suite
---

# Valuation Suite

Use this skill when a user wants a defensible intrinsic-value range.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Triangulate comparable multiples, DCF, reverse DCF, and sum-of-the-parts and reconcile differences.
- Enterprise-value bridge: cash, debt, leases, pensions, and minority interests.
- Scenario weighting (bull/base/bear) with probabilities tied to evidence.
- State the implied expectations in the price and what would invalidate the range.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Triangulate comparable multiples, DCF, reverse DCF, and sum-of-the-parts and reconcile differences. Record the evidence, the implication, and what would change the conclusion.
3. Enterprise-value bridge: cash, debt, leases, pensions, and minority interests. Record the evidence, the implication, and what would change the conclusion.
4. Scenario weighting (bull/base/bear) with probabilities tied to evidence. Record the evidence, the implication, and what would change the conclusion.
5. State the implied expectations in the price and what would invalidate the range. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it.
7. Deliver: a valuation range with method-by-method bridges and key sensitivities. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

A valuation range with method-by-method bridges and key sensitivities. Include the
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
