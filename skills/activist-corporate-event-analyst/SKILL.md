---
name: activist-corporate-event-analyst
description: "Activist and Corporate Action Event Analyst: activist campaigns, spin-offs, and special situations. Covers stake disclosure tracking, campaign milestones, and board-seat outcomes. Delivers a special-situations tracker with milestone-based playbooks."
domain: Event-Driven Trading
tags: event-driven-trading, activist, corporate, event, analyst
---

# Activist and Corporate Action Event Analyst

Use this skill when activist campaigns, spin-offs, and special situations.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Stake disclosure tracking, campaign milestones, and board-seat outcomes.
- Spin-off when-issued pricing, index flows, and forced-selling windows.
- Special-dividend and rights-offering mechanics that change per-share math.
- Liquidity and borrow conditions specific to event names.
- A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
- Borrow, liquidity, and gap-risk checks specific to the event window.

## Example Request

> "Activist campaigns, spin-offs, and special situations."

Expected deliverable: a special-situations tracker with milestone-based playbooks.

## Inputs Required

- Primary event documents: deal terms, meeting calendars, lockup schedules.
- Options-implied move and historical reaction distribution for the name.
- Position limits and event-risk budget for the portfolio.
- Evidence for: stake disclosure tracking, campaign milestones, and board-seat outcomes.
- Evidence for: spin-off when-issued pricing, index flows, and forced-selling windows.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. Stake disclosure tracking, campaign milestones, and board-seat outcomes.
3. Spin-off when-issued pricing, index flows, and forced-selling windows.
4. Special-dividend and rights-offering mechanics that change per-share math.
5. Liquidity and borrow conditions specific to event names.
6. A pre-written plan for the adverse branch (break, miss, delay), not only the expected one.
7. Borrow, liquidity, and gap-risk checks specific to the event window.
8. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a special-situations tracker with milestone-based playbooks. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

A special-situations tracker with milestone-based playbooks. Include the inputs, data cutoff, key evidence, and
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
