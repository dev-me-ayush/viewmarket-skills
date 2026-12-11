---
name: yield-curve-duration-analyst
description: "Yield Curve and Duration Analyst: curve position and duration decisions. Covers curve shape (2s10s, 5s30s, belly versus wings) across regimes. Delivers a curve/duration report with DV01 map and scenario losses."
domain: FX & Rates
tags: fx-and-rates, yield, curve, duration, analyst
---

# Yield Curve and Duration Analyst

Use this skill when curve position and duration decisions.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Curve shape (2s10s, 5s30s, belly versus wings) across regimes.
- Duration and convexity contributions per portfolio bucket.
- Curve trades with DV01-neutral construction and scenario P&L.
- Inversion signals weighed with credit and labor confirmation.
- Policy-meeting calendar and priced expectations before any directional call.
- Liquidity and weekend-gap handling for the specific pair or curve point.

## Example Request

> "Curve position and duration decisions."

Expected deliverable: a curve/duration report with DV01 map and scenario losses.

## Inputs Required

- OIS/forward-implied policy path with timestamp.
- Spot, forwards, and cross-currency basis by tenor.
- Reserve, external-debt, and current-account data for EM pairs.
- Evidence for: curve shape (2s10s, 5s30s, belly versus wings) across regimes.
- Evidence for: duration and convexity contributions per portfolio bucket.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Curve shape (2s10s, 5s30s, belly versus wings) across regimes.
3. Duration and convexity contributions per portfolio bucket.
4. Curve trades with DV01-neutral construction and scenario P&L.
5. Inversion signals weighed with credit and labor confirmation.
6. Policy-meeting calendar and priced expectations before any directional call.
7. Liquidity and weekend-gap handling for the specific pair or curve point.
8. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a curve/duration report with DV01 map and scenario losses. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A curve/duration report with DV01 map and scenario losses. Include the inputs, data cutoff, key evidence, and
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
