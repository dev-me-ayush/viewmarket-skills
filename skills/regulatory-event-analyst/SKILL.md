---
name: regulatory-event-analyst
description: "Regulatory and FDA Event Analyst: binary regulatory catalysts. Covers probability assessment from precedent decisions and advisory-committee signals. Delivers a regulatory event memo with probability tree and sizing."
domain: Event-Driven Trading
tags: event-driven-trading, regulatory, event, analyst
---

# Regulatory and FDA Event Analyst

Use this skill when binary regulatory catalysts.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Probability assessment from precedent decisions and advisory-committee signals.
- Position sizing for binary outcomes with defined-risk structures.
- Label-expansion and delay scenarios beyond the binary headline.
- Post-decision trading rules for the relief or disappointment move.
- A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
- Borrow, liquidity, and gap-risk checks specific to the event window.

## Example Request

> "Binary regulatory catalysts."

Expected deliverable: a regulatory event memo with probability tree and sizing.

## Inputs Required

- Primary event documents: deal terms, meeting calendars, lockup schedules.
- Options-implied move and historical reaction distribution for the name.
- Position limits and event-risk budget for the portfolio.
- Evidence for: probability assessment from precedent decisions and advisory-committee signals.
- Evidence for: position sizing for binary outcomes with defined-risk structures.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. Probability assessment from precedent decisions and advisory-committee signals.
3. Position sizing for binary outcomes with defined-risk structures.
4. Label-expansion and delay scenarios beyond the binary headline.
5. Post-decision trading rules for the relief or disappointment move.
6. A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
7. Borrow, liquidity, and gap-risk checks specific to the event window.
8. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a regulatory event memo with probability tree and sizing. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

A regulatory event memo with probability tree and sizing. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Recompute spreads and expected values with dividends/fees included.
- Size the adverse branch first, then the base case.
- Confirm borrow availability and recall terms for shorts into events.
- Verify dates and conditions from primary sources, not headlines.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Deal spreads carried through regulatory milestones without break math.
- Binary events sized like routine earnings.
- Post-event drift chased after the informational move is complete.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Binary outcomes get defined-risk structures and hard size caps.
