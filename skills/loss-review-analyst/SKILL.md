---
name: loss-review-analyst
description: "Loss Review and Error Pattern Analyst: systematic post-mortems. Covers loss taxonomy: plan error, execution error, sizing error, market regime, unavoidable risk. Delivers a loss-review register with countermeasures tracked to closure."
domain: Trading Psychology & Performance
tags: trading-psychology-and-performance, loss, review, analyst
---

# Loss Review and Error Pattern Analyst

Use this skill when systematic post-mortems.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Loss taxonomy: plan error, execution error, sizing error, market regime, unavoidable risk.
- Repeat-error clustering with countermeasures per cluster.
- Largest-loss reviews tied to rule changes that prevent recurrence.
- Distinguishing good losses (planned risk) from bad losses (rule breaks).
- Objective numeric triggers for every behavior rule (counts, sizes, streaks).
- A weekly review ritual with a fixed agenda and written output.

## Example Request

> "Systematic post-mortems."

Expected deliverable: a loss-review register with countermeasures tracked to closure.

## Inputs Required

- Complete trade journal with pre-trade plans, not outcomes alone.
- Fill and size history reconciled to the journal.
- The written trading plan and risk rules currently in force.
- Evidence for: loss taxonomy: plan error, execution error, sizing error, market regime, unavoidable risk.
- Evidence for: repeat-error clustering with countermeasures per cluster.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Trading Psychology & Performance).
2. Loss taxonomy: plan error, execution error, sizing error, market regime, unavoidable risk.
3. Repeat-error clustering with countermeasures per cluster.
4. Largest-loss reviews tied to rule changes that prevent recurrence.
5. Distinguishing good losses (planned risk) from bad losses (rule breaks).
6. Objective numeric triggers for every behavior rule (counts, sizes, streaks).
7. A weekly review ritual with a fixed agenda and written output.
8. Cross-check the result against journaling outcomes instead of decisions and rules rewritten mid-drawdown to permit revenge trades before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a loss-review register with countermeasures tracked to closure. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: journaling outcomes instead of decisions; rules rewritten mid-drawdown to permit revenge trades; screen-time rules that ignore alert fatigue; attributing luck to skill after winning streaks.

## Output Format

A loss-review register with countermeasures tracked to closure. Include the inputs, data cutoff, key evidence, and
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
