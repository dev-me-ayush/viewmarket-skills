---
name: reverse-dcf-analyst
description: "Reverse DCF Analyst: inferring what the price already assumes. Covers solve for the growth/margin path implied by the current price. Delivers an implied-expectations memo with required delivery versus history."
domain: Valuation & Modeling
tags: valuation-and-modeling, reverse, dcf, analyst
---

# Reverse DCF Analyst

Use this skill when inferring what the price already assumes.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Solve for the growth/margin path implied by the current price.
- Compare implied assumptions with history and peer delivery.
- Probability framing: how much good news is required to justify the price.
- Margin-of-safety statement versus the base case.
- A plain-language bridge from the current price to the value range.
- The two assumptions to monitor after publication, with review triggers.

## Example Request

> "Inferring what the price already assumes."

Expected deliverable: an implied-expectations memo with required delivery versus history.

## Inputs Required

- Three to five years of statements plus current balance-sheet bridge items.
- Peer financials on the same basis and period.
- Discount-rate inputs (risk-free, beta, capital structure) with sources.
- Evidence for: solve for the growth/margin path implied by the current price.
- Evidence for: compare implied assumptions with history and peer delivery.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Solve for the growth/margin path implied by the current price.
3. Compare implied assumptions with history and peer delivery.
4. Probability framing: how much good news is required to justify the price.
5. Margin-of-safety statement versus the base case.
6. A plain-language bridge from the current price to the value range.
7. The two assumptions to monitor after publication, with review triggers.
8. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an implied-expectations memo with required delivery versus history. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

An implied-expectations memo with required delivery versus history. Include the inputs, data cutoff, key evidence, and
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
