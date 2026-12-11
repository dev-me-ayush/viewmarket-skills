---
name: futures-curve-analyst
description: "Futures Curve and Roll Analyst: contango/backwardation and curve trades. Covers term-structure shape by contract month and roll-yield contribution to returns. Delivers a curve report with roll math and spread-trade framing."
domain: Futures & Commodities
tags: futures-and-commodities, futures, curve, analyst
---

# Futures Curve and Roll Analyst

Use this skill when contango/backwardation and curve trades.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Term-structure shape by contract month and roll-yield contribution to returns.
- Cash-futures basis and delivery economics with storage/convenience yield.
- Curve trades (calendar spreads) with margin and gap-risk notes.
- Roll schedule and liquidity migration between contract months.
- Contract specifications (tick value, months, limits) verified for the exact contract.
- Storage, delivery, and convenience-yield context behind the curve shape.

## Example Request

> "Contango/backwardation and curve trades."

Expected deliverable: a curve report with roll math and spread-trade framing.

## Inputs Required

- Settlement curve across all listed months, not a continuous series alone.
- Exchange margin and position-limit schedules with change history.
- Inventory/stockpile series with publication lag noted.
- Evidence for: term-structure shape by contract month and roll-yield contribution to returns.
- Evidence for: cash-futures basis and delivery economics with storage/convenience yield.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Futures & Commodities).
2. Term-structure shape by contract month and roll-yield contribution to returns.
3. Cash-futures basis and delivery economics with storage/convenience yield.
4. Curve trades (calendar spreads) with margin and gap-risk notes.
5. Roll schedule and liquidity migration between contract months.
6. Contract specifications (tick value, months, limits) verified for the exact contract.
7. Storage, delivery, and convenience-yield context behind the curve shape.
8. Cross-check the result against continuous-contract charts read as tradable prices and roll yield ignored in total-return math before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a curve report with roll math and spread-trade framing. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: continuous-contract charts read as tradable prices; roll yield ignored in total-return math; seasonality fitted on a handful of years; delivery and first-notice dates discovered too late.

## Output Format

A curve report with roll math and spread-trade framing. Include the inputs, data cutoff, key evidence, and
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
