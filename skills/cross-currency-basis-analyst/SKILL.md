---
name: cross-currency-basis-analyst
description: "Cross-Currency Basis and Funding Analyst: dollar funding conditions. Covers cross-currency basis by pair and tenor as a funding-stress gauge. Delivers a funding-conditions note with tradable basis levels."
domain: FX & Rates
tags: fx-and-rates, cross, currency, basis, analyst
---

# Cross-Currency Basis and Funding Analyst

Use this skill when dollar funding conditions.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Cross-currency basis by pair and tenor as a funding-stress gauge.
- Quarter-end and year-end dislocation patterns.
- Funding alternatives and their all-in cost comparison.
- Implications for carry and hedged foreign-bond returns.
- Policy-meeting calendar and priced expectations before any directional call.
- Liquidity and weekend-gap handling for the specific pair or curve point.

## Example Request

> "Dollar funding conditions."

Expected deliverable: a funding-conditions note with tradable basis levels.

## Inputs Required

- OIS/forward-implied policy path with timestamp.
- Spot, forwards, and cross-currency basis by tenor.
- Reserve, external-debt, and current-account data for EM pairs.
- Evidence for: cross-currency basis by pair and tenor as a funding-stress gauge.
- Evidence for: quarter-end and year-end dislocation patterns.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Cross-currency basis by pair and tenor as a funding-stress gauge.
3. Quarter-end and year-end dislocation patterns.
4. Funding alternatives and their all-in cost comparison.
5. Implications for carry and hedged foreign-bond returns.
6. Policy-meeting calendar and priced expectations before any directional call.
7. Liquidity and weekend-gap handling for the specific pair or curve point.
8. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a funding-conditions note with tradable basis levels. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A funding-conditions note with tradable basis levels. Include the inputs, data cutoff, key evidence, and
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
