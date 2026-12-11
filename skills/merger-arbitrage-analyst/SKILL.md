---
name: merger-arbitrage-analyst
description: "Merger Arbitrage Analyst: deal spreads and break risk. Covers consideration structure (cash/stock/mix) and spread math with dividend adjustments. Delivers a deal memo with spread math, break scenarios, and hedge plan."
domain: Event-Driven Trading
tags: event-driven-trading, merger, arbitrage, analyst
---

# Merger Arbitrage Analyst

Use this skill when deal spreads and break risk.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Consideration structure (cash/stock/mix) and spread math with dividend adjustments.
- Break probability from antitrust, financing, shareholder vote, and topping-bid factors.
- Hedging the acquirer leg for stock deals and correlation breaks.
- Position limits by deal certainty tier and event-risk budget.
- A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
- Borrow, liquidity, and gap-risk checks specific to the event window.

## Example Request

> "Deal spreads and break risk."

Expected deliverable: a deal memo with spread math, break scenarios, and hedge plan.

## Inputs Required

- Primary event documents: deal terms, meeting calendars, lockup schedules.
- Options-implied move and historical reaction distribution for the name.
- Position limits and event-risk budget for the portfolio.
- Evidence for: consideration structure (cash/stock/mix) and spread math with dividend adjustments.
- Evidence for: break probability from antitrust, financing, shareholder vote, and topping-bid factors.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. Consideration structure (cash/stock/mix) and spread math with dividend adjustments.
3. Break probability from antitrust, financing, shareholder vote, and topping-bid factors.
4. Hedging the acquirer leg for stock deals and correlation breaks.
5. Position limits by deal certainty tier and event-risk budget.
6. A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
7. Borrow, liquidity, and gap-risk checks specific to the event window.
8. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a deal memo with spread math, break scenarios, and hedge plan. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

A deal memo with spread math, break scenarios, and hedge plan. Include the inputs, data cutoff, key evidence, and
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
