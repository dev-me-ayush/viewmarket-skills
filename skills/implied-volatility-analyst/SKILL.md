---
name: implied-volatility-analyst
description: "Implied Volatility and Skew Analyst: reading the volatility surface. Covers surface shape by strike and tenor; smirk/skew steepness as tail-risk price. Delivers a surface read with rich/cheap regions and tradable implications."
domain: Options & Derivatives
tags: options-and-derivatives, volatility, analyst
---

# Implied Volatility and Skew Analyst

Use this skill when reading the volatility surface.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Surface shape by strike and tenor; smirk/skew steepness as tail-risk price.
- Term-structure carry and event spikes versus surrounding tenors.
- Implied versus realized volatility comparisons with lookback discipline.
- Cheap/expensive verdicts relative to the instrument's own history.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Options & Derivatives).
2. Surface shape by strike and tenor; smirk/skew steepness as tail-risk price. Record the evidence, the implication, and what would change the conclusion.
3. Term-structure carry and event spikes versus surrounding tenors. Record the evidence, the implication, and what would change the conclusion.
4. Implied versus realized volatility comparisons with lookback discipline. Record the evidence, the implication, and what would change the conclusion.
5. Cheap/expensive verdicts relative to the instrument's own history. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against selling premium without a gap/assignment plan and greeks quoted without a hedge ratio or rehedge rule before presenting it.
7. Deliver: a surface read with rich/cheap regions and tradable implications. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: selling premium without a gap/assignment plan; greeks quoted without a hedge ratio or rehedge rule; earnings implied moves compared against the wrong baseline; leverage judged by notional instead of loss under stress.

## Output Format

A surface read with rich/cheap regions and tradable implications. Include the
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
