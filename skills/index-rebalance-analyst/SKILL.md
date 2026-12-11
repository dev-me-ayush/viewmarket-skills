---
name: index-rebalance-analyst
description: "Index Rebalance Analyst: inclusion/deletion and rebalance flow. Covers announcement-to-effective timeline and passive flow estimation. Delivers a rebalance playbook with flow estimates and timing rules."
domain: Event-Driven Trading
tags: event-driven-trading, index, rebalance, analyst
---

# Index Rebalance Analyst

Use this skill when inclusion/deletion and rebalance flow.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Announcement-to-effective timeline and passive flow estimation.
- Front-running risk and crowded-trade detection around the event.
- Add/delete asymmetry: deletions often overshoot fundamentals.
- Post-rebalance reversal rules with liquidity checks.
- A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
- Borrow, liquidity, and gap-risk checks specific to the event window.

## Example Request

> "Inclusion/deletion and rebalance flow."

Expected deliverable: a rebalance playbook with flow estimates and timing rules.

## Inputs Required

- Primary event documents: deal terms, meeting calendars, lockup schedules.
- Options-implied move and historical reaction distribution for the name.
- Position limits and event-risk budget for the portfolio.
- Evidence for: announcement-to-effective timeline and passive flow estimation.
- Evidence for: front-running risk and crowded-trade detection around the event.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. Announcement-to-effective timeline and passive flow estimation.
3. Front-running risk and crowded-trade detection around the event.
4. Add/delete asymmetry: deletions often overshoot fundamentals.
5. Post-rebalance reversal rules with liquidity checks.
6. A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
7. Borrow, liquidity, and gap-risk checks specific to the event window.
8. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a rebalance playbook with flow estimates and timing rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

A rebalance playbook with flow estimates and timing rules. Include the inputs, data cutoff, key evidence, and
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
