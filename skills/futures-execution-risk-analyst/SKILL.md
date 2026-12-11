---
name: futures-execution-risk-analyst
description: "Futures Execution and Margin Risk Analyst: trading futures safely through rolls and margin changes. Covers contract specs, tick values, and position-limit checks per market. Delivers an execution and margin risk checklist per contract."
domain: Futures & Commodities
tags: futures-and-commodities, risk, analyst
---

# Futures Execution and Margin Risk Analyst

Use this skill when trading futures safely through rolls and margin changes.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Contract specs, tick values, and position-limit checks per market.
- Margin-change history and stress margin under volatility spikes.
- First-notice/delivery avoidance rules for financial participants.
- Execution windows around rolls and expiry with slippage budgets.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Futures & Commodities).
2. Contract specs, tick values, and position-limit checks per market. Record the evidence, the implication, and what would change the conclusion.
3. Margin-change history and stress margin under volatility spikes. Record the evidence, the implication, and what would change the conclusion.
4. First-notice/delivery avoidance rules for financial participants. Record the evidence, the implication, and what would change the conclusion.
5. Execution windows around rolls and expiry with slippage budgets. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against continuous-contract charts read as tradable prices and roll yield ignored in total-return math before presenting it.
7. Deliver: an execution and margin risk checklist per contract. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: continuous-contract charts read as tradable prices; roll yield ignored in total-return math; seasonality fitted on a handful of years; delivery and first-notice dates discovered too late.

## Output Format

An execution and margin risk checklist per contract. Include the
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
