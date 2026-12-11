---
name: comparable-companies-analyst
description: "Comparable Companies Analyst: building a peer multiple set. Covers peer selection rules (business mix, growth, margins, scale) and rejected peers with reasons. Delivers a comps table with selection rationale and justified multiple range."
domain: Valuation & Modeling
tags: valuation-and-modeling, comparable, companies, analyst
---

# Comparable Companies Analyst

Use this skill when building a peer multiple set.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Peer selection rules (business mix, growth, margins, scale) and rejected peers with reasons.
- Multiple normalization for growth, profitability, and cycle position.
- Trading versus transaction multiples and control-premium context.
- Outlier handling and median-versus-mean presentation.
- A plain-language bridge from the current price to the value range.
- The two assumptions to monitor after publication, with review triggers.

## Example Request

> "Building a peer multiple set."

Expected deliverable: a comps table with selection rationale and justified multiple range.

## Inputs Required

- Three to five years of statements plus current balance-sheet bridge items.
- Peer financials on the same basis and period.
- Discount-rate inputs (risk-free, beta, capital structure) with sources.
- Evidence for: peer selection rules (business mix, growth, margins, scale) and rejected peers with reasons.
- Evidence for: multiple normalization for growth, profitability, and cycle position.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Peer selection rules (business mix, growth, margins, scale) and rejected peers with reasons.
3. Multiple normalization for growth, profitability, and cycle position.
4. Trading versus transaction multiples and control-premium context.
5. Outlier handling and median-versus-mean presentation.
6. A plain-language bridge from the current price to the value range.
7. The two assumptions to monitor after publication, with review triggers.
8. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a comps table with selection rationale and justified multiple range. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

A comps table with selection rationale and justified multiple range. Include the inputs, data cutoff, key evidence, and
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
