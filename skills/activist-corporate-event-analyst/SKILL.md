---
name: activist-corporate-event-analyst
description: "Activist and Corporate Action Event Analyst: activist campaigns, spin-offs, and special situations. Covers stake disclosure tracking, campaign milestones, and board-seat outcomes. Delivers a special-situations tracker with milestone-based playbooks."
domain: Event-Driven Trading
tags: event-driven-trading, event, analyst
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

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Event-Driven Trading).
2. Stake disclosure tracking, campaign milestones, and board-seat outcomes. Record the evidence, the implication, and what would change the conclusion.
3. Spin-off when-issued pricing, index flows, and forced-selling windows. Record the evidence, the implication, and what would change the conclusion.
4. Special-dividend and rights-offering mechanics that change per-share math. Record the evidence, the implication, and what would change the conclusion.
5. Liquidity and borrow conditions specific to event names. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against deal spreads quoted without break-risk math and binary events sized like ordinary earnings before presenting it.
7. Deliver: a special-situations tracker with milestone-based playbooks. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: deal spreads quoted without break-risk math; binary events sized like ordinary earnings; rebalance-day flow assumed free of front-running; post-event drift trades entered after the move is over.

## Output Format

A special-situations tracker with milestone-based playbooks. Include the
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
