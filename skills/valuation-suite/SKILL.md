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
- A plain-language bridge from the current price to the value range.
- The two assumptions to monitor after publication, with review triggers.

## Example Request

> "A user wants a defensible intrinsic-value range."

Expected deliverable: a valuation range with method-by-method bridges and key sensitivities.

## Inputs Required

- Three to five years of statements plus current balance-sheet bridge items.
- Peer financials on the same basis and period.
- Discount-rate inputs (risk-free, beta, capital structure) with sources.
- Evidence for: triangulate comparable multiples, DCF, reverse DCF, and sum-of-the-parts and reconcile differences.
- Evidence for: enterprise-value bridge: cash, debt, leases, pensions, and minority interests.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Triangulate comparable multiples, DCF, reverse DCF, and sum-of-the-parts and reconcile differences.
3. Enterprise-value bridge: cash, debt, leases, pensions, and minority interests.
4. Scenario weighting (bull/base/bear) with probabilities tied to evidence.
5. State the implied expectations in the price and what would invalidate the range.
6. A plain-language bridge from the current price to the value range.
7. The two assumptions to monitor after publication, with review triggers.
8. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a valuation range with method-by-method bridges and key sensitivities. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

A valuation range with method-by-method bridges and key sensitivities. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Sensitize the answer to each major assumption and rank the drivers.
- Confirm enterprise value includes leases, pensions, and minorities.
- Sanity-check terminal value share of total DCF value.
- Compare implied growth against delivered history and peer delivery.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Peak-cycle earnings capitalized at a growth multiple.
- Terminal growth quietly doing most of the valuation work.
- Peer multiples averaged across unlike business mixes.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- A value range without its assumptions and sensitivities is not a deliverable.
