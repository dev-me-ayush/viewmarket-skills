---
name: futures-execution-risk-analyst
description: "Futures Execution and Margin Risk Analyst: trading futures safely through rolls and margin changes. Covers contract specs, tick values, and position-limit checks per market. Delivers an execution and margin risk checklist per contract."
domain: Futures & Commodities
tags: futures-and-commodities, futures, execution, risk, analyst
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
- Contract specifications (tick value, months, limits) verified for the exact contract.
- Storage, delivery, and convenience-yield context behind the curve shape.

## Example Request

> "Trading futures safely through rolls and margin changes."

Expected deliverable: an execution and margin risk checklist per contract.

## Inputs Required

- Settlement curve across all listed months, not a continuous series alone.
- Exchange margin and position-limit schedules with change history.
- Inventory/stockpile series with publication lag noted.
- Evidence for: contract specs, tick values, and position-limit checks per market.
- Evidence for: margin-change history and stress margin under volatility spikes.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Futures & Commodities).
2. Contract specs, tick values, and position-limit checks per market.
3. Margin-change history and stress margin under volatility spikes.
4. First-notice/delivery avoidance rules for financial participants.
5. Execution windows around rolls and expiry with slippage budgets.
6. Contract specifications (tick value, months, limits) verified for the exact contract.
7. Storage, delivery, and convenience-yield context behind the curve shape.
8. Cross-check the result against continuous-contract charts read as tradable prices and roll yield ignored in total-return math before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an execution and margin risk checklist per contract. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: continuous-contract charts read as tradable prices; roll yield ignored in total-return math; seasonality fitted on a handful of years; delivery and first-notice dates discovered too late.

## Output Format

An execution and margin risk checklist per contract. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Recompute roll yield from tradable contract prices actually held.
- Confirm seasonal windows against at least ten years where available.
- Check COT percentiles against the contract's own history.
- Verify first-notice and delivery dates before holding into expiry.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Backtested continuous-contract returns presented as achievable.
- Seasonality fitted to one weather or supply episode.
- Delivery-month positions held by participants who cannot take delivery.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- State the exact contract month in every price, spread, and margin figure.
