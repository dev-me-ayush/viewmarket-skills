---
name: comparable-companies-analyst
description: "Comparable Companies Analyst: building a peer multiple set. Covers peer selection rules (business mix, growth, margins, scale) and rejected peers with reasons. Delivers a comps table with selection rationale and justified multiple range."
domain: Valuation & Modeling
tags: valuation-and-modeling, companies, analyst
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

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Peer selection rules (business mix, growth, margins, scale) and rejected peers with reasons. Record the evidence, the implication, and what would change the conclusion.
3. Multiple normalization for growth, profitability, and cycle position. Record the evidence, the implication, and what would change the conclusion.
4. Trading versus transaction multiples and control-premium context. Record the evidence, the implication, and what would change the conclusion.
5. Outlier handling and median-versus-mean presentation. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it.
7. Deliver: a comps table with selection rationale and justified multiple range. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

A comps table with selection rationale and justified multiple range. Include the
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
