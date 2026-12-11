---
name: tilt-behavior-analyst
description: "Tilt and Risk Behavior Analyst: detecting deteriorating decision states. Covers tilt signals: trade cadence, size creep, loss-chasing, and rule breaks. Delivers a tilt-detection dashboard with lockout rules."
domain: Trading Psychology & Performance
tags: trading-psychology-and-performance, tilt, behavior, analyst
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
- Objective numeric triggers for every behavior rule (counts, sizes, streaks).
- A weekly review ritual with a fixed agenda and written output.

## Example Request

> "Detecting deteriorating decision states."

Expected deliverable: a tilt-detection dashboard with lockout rules.

## Inputs Required

- Complete trade journal with pre-trade plans, not outcomes alone.
- Fill and size history reconciled to the journal.
- The written trading plan and risk rules currently in force.
- Evidence for: tilt signals: trade cadence, size creep, loss-chasing, and rule breaks.
- Evidence for: hard cooldown and lockout rules triggered by objective counts.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Trading Psychology & Performance).
2. Tilt signals: trade cadence, size creep, loss-chasing, and rule breaks.
3. Hard cooldown and lockout rules triggered by objective counts.
4. Revenge-trade blocking with a mandatory review step.
5. Recovery protocol before resuming full size.
6. Objective numeric triggers for every behavior rule (counts, sizes, streaks).
7. A weekly review ritual with a fixed agenda and written output.
8. Cross-check the result against journaling outcomes instead of decisions and rules rewritten mid-drawdown to permit revenge trades before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a tilt-detection dashboard with lockout rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: journaling outcomes instead of decisions; rules rewritten mid-drawdown to permit revenge trades; screen-time rules that ignore alert fatigue; attributing luck to skill after winning streaks.

## Output Format

A tilt-detection dashboard with lockout rules. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Grade decisions independently of outcomes before reviewing P&L.
- Verify journal completeness against broker fills each week.
- Test whether a pattern survives excluding the best and worst trades.
- Confirm countermeasures from prior reviews were actually implemented.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Rules quietly rewritten during drawdowns to permit revenge trades.
- Journaling only winners, which hides the error distribution.
- Alert overload causing the exact missed-risk errors the routine aims to prevent.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Behavioral findings describe patterns in the record; they are not clinical or personalized advice.
