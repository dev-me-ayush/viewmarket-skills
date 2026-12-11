---
name: multiple-cycle-analyst
description: "Relative Valuation and Multiple Cycle Analyst: judging whether a multiple is historically or cyclically extreme. Covers multiple history versus rates, growth, and quality regimes. Delivers a multiple-cycle verdict with normalized-earnings framing."
domain: Valuation & Modeling
tags: valuation-and-modeling, cycle, analyst
---

# Relative Valuation and Multiple Cycle Analyst

Use this skill when judging whether a multiple is historically or cyclically extreme.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Multiple history versus rates, growth, and quality regimes.
- Through-cycle earnings normalization for cyclicals.
- Peer-relative percentile framing for the current multiple.
- What multiple contraction or expansion the thesis can survive.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Valuation & Modeling).
2. Multiple history versus rates, growth, and quality regimes. Record the evidence, the implication, and what would change the conclusion.
3. Through-cycle earnings normalization for cyclicals. Record the evidence, the implication, and what would change the conclusion.
4. Peer-relative percentile framing for the current multiple. Record the evidence, the implication, and what would change the conclusion.
5. What multiple contraction or expansion the thesis can survive. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against multiples compared across unlike business mixes and discount-rate assumptions smuggled in without sensitivity before presenting it.
7. Deliver: a multiple-cycle verdict with normalized-earnings framing. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: multiples compared across unlike business mixes; discount-rate assumptions smuggled in without sensitivity; peak-cycle earnings capitalized as if permanent; minorities, leases, and pensions dropped from enterprise value.

## Output Format

A multiple-cycle verdict with normalized-earnings framing. Include the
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
