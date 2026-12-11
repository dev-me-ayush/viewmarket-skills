---
name: inventory-supply-analyst
description: "Inventory and Supply Analyst: stockpiles, draws, and balances. Covers exchange inventories, stockpile draws/builds, and days of cover. Delivers a supply-demand balance memo with swing-factor sensitivities."
domain: Futures & Commodities
tags: futures-and-commodities, supply, analyst
---

# Inventory and Supply Analyst

Use this skill when stockpiles, draws, and balances.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Exchange inventories, stockpile draws/builds, and days of cover.
- Supply-demand balance sensitivity to the two or three swing factors.
- Logistics bottlenecks that make headline stocks less available.
- Price levels where the balance argument breaks.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Futures & Commodities).
2. Exchange inventories, stockpile draws/builds, and days of cover. Record the evidence, the implication, and what would change the conclusion.
3. Supply-demand balance sensitivity to the two or three swing factors. Record the evidence, the implication, and what would change the conclusion.
4. Logistics bottlenecks that make headline stocks less available. Record the evidence, the implication, and what would change the conclusion.
5. Price levels where the balance argument breaks. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against continuous-contract charts read as tradable prices and roll yield ignored in total-return math before presenting it.
7. Deliver: a supply-demand balance memo with swing-factor sensitivities. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: continuous-contract charts read as tradable prices; roll yield ignored in total-return math; seasonality fitted on a handful of years; delivery and first-notice dates discovered too late.

## Output Format

A supply-demand balance memo with swing-factor sensitivities. Include the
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
