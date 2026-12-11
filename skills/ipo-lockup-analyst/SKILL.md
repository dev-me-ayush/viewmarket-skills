---
name: ipo-lockup-analyst
description: "IPO and Lockup Analyst: IPO allocations and lockup expiries. Covers IPO skill: float, allocation behavior, and first-day price discovery risks. Delivers an IPO/lockup calendar with supply-risk grading."
domain: Event-Driven Trading
tags: event-driven-trading, ipo, lockup, analyst
---

# IPO and Lockup Analyst

Use this skill when IPO allocations and lockup expiries.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- IPO skill: float, allocation behavior, and first-day price discovery risks.
- Lockup-expiry supply calendar by holder type with staggered-release handling.
- Post-IPO stabilization and quiet-period expiry effects.
- Short-availability and borrow constraints around lockups.
- A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
- Borrow, liquidity, and gap-risk checks specific to the event window.

## Example Request

> "IPO allocations and lockup expiries."

Expected deliverable: an IPO/lockup calendar with supply-risk grading.

## Inputs Required

- Primary event documents: deal terms, meeting calendars, lockup schedules.
- Options-implied move and historical reaction distribution for the name.
- Position limits and event-risk budget for the portfolio.
- Evidence for: IPO skill: float, allocation behavior, and first-day price discovery risks.
- Evidence for: lockup-expiry supply calendar by holder type with staggered-release handling.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. IPO skill: float, allocation behavior, and first-day price discovery risks.
3. Lockup-expiry supply calendar by holder type with staggered-release handling.
4. Post-IPO stabilization and quiet-period expiry effects.
5. Short-availability and borrow constraints around lockups.
6. A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
7. Borrow, liquidity, and gap-risk checks specific to the event window.
8. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an IPO/lockup calendar with supply-risk grading. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

An IPO/lockup calendar with supply-risk grading. Include the inputs, data cutoff, key evidence, and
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
