---
name: tilt-behavior-analyst
description: "Tilt and Risk Behavior Analyst: detecting deteriorating decision states. Covers tilt signals: trade cadence, size creep, loss-chasing, and rule breaks. Delivers a tilt-detection dashboard with lockout rules."
domain: Trading Psychology & Performance
tags: trading-psychology-and-performance, behavior, analyst
---

# Tilt and Risk Behavior Analyst

Use this skill when detecting deteriorating decision states.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Tilt signals: trade cadence, size creep, loss-chasing, and rule breaks.
- Hard cooldown and lockout rules triggered by objective counts.
- Revenge-trade blocking with a mandatory review step.
- Recovery protocol before resuming full size.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Trading Psychology & Performance).
2. Tilt signals: trade cadence, size creep, loss-chasing, and rule breaks. Record the evidence, the implication, and what would change the conclusion.
3. Hard cooldown and lockout rules triggered by objective counts. Record the evidence, the implication, and what would change the conclusion.
4. Revenge-trade blocking with a mandatory review step. Record the evidence, the implication, and what would change the conclusion.
5. Recovery protocol before resuming full size. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against journaling outcomes instead of decisions and rules rewritten mid-drawdown to permit revenge trades before presenting it.
7. Deliver: a tilt-detection dashboard with lockout rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: journaling outcomes instead of decisions; rules rewritten mid-drawdown to permit revenge trades; screen-time rules that ignore alert fatigue; attributing luck to skill after winning streaks.

## Output Format

A tilt-detection dashboard with lockout rules. Include the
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
