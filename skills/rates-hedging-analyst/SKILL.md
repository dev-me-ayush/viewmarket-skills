---
name: rates-hedging-analyst
description: "Rates Hedging Analyst: hedging rate risk with futures, swaps, or options. Covers DV01-matched hedge design including curve-point selection. Delivers a hedge ticket with ratios, residual risks, and maintenance rules."
domain: FX & Rates
tags: fx-and-rates, rates, hedging, analyst
---

# Rates Hedging Analyst

Use this skill when hedging rate risk with futures, swaps, or options.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- DV01-matched hedge design including curve-point selection.
- Swap-spread and cash-basis risks left unhedged by construction.
- Hedge accounting/economic intent documented so effectiveness can be judged.
- Roll, margin, and convexity adjustments over the hedge life.
- Policy-meeting calendar and priced expectations before any directional call.
- Liquidity and weekend-gap handling for the specific pair or curve point.

## Example Request

> "Hedging rate risk with futures, swaps, or options."

Expected deliverable: a hedge ticket with ratios, residual risks, and maintenance rules.

## Inputs Required

- OIS/forward-implied policy path with timestamp.
- Spot, forwards, and cross-currency basis by tenor.
- Reserve, external-debt, and current-account data for EM pairs.
- Evidence for: DV01-matched hedge design including curve-point selection.
- Evidence for: swap-spread and cash-basis risks left unhedged by construction.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. DV01-matched hedge design including curve-point selection.
3. Swap-spread and cash-basis risks left unhedged by construction.
4. Hedge accounting/economic intent documented so effectiveness can be judged.
5. Roll, margin, and convexity adjustments over the hedge life.
6. Policy-meeting calendar and priced expectations before any directional call.
7. Liquidity and weekend-gap handling for the specific pair or curve point.
8. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a hedge ticket with ratios, residual risks, and maintenance rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A hedge ticket with ratios, residual risks, and maintenance rules. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Net the carry after hedging costs and realistic spreads.
- Verify DV01 signs and curve-point mapping on hedge tickets.
- Compare the view with options-implied distributions where liquid.
- Recheck levels after fixing timestamps and holiday calendars.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- High carry collected through a funding squeeze.
- Duration hedged at the wrong curve point, leaving curve risk live.
- EM positions sized with G10 liquidity assumptions.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Quote the tenor and timestamp on every rate, basis, and forward figure.
