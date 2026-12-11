---
name: insider-institutional-flow
description: "Insider and Institutional Flow Tracker: reading ownership and insider signals. Covers insider buys/sells by role, size, and clustering, separating routine sales from open-market conviction. Delivers a flow summary table distinguishing conviction signals from routine turnover."
domain: Equities & Screening
tags: equities-and-screening, institutional, flow
---

# Insider and Institutional Flow Tracker

Use this skill when reading ownership and insider signals.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Insider buys/sells by role, size, and clustering, separating routine sales from open-market conviction.
- Institutional holder changes, 13F-style concentration, and passive versus active ownership.
- Congressional and large-holder disclosures where available, with reporting-lag caveats.
- Ownership overhang: lockup supply, concentrated holders, and index weight.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Equities & Screening).
2. Insider buys/sells by role, size, and clustering, separating routine sales from open-market conviction. Record the evidence, the implication, and what would change the conclusion.
3. Institutional holder changes, 13F-style concentration, and passive versus active ownership. Record the evidence, the implication, and what would change the conclusion.
4. Congressional and large-holder disclosures where available, with reporting-lag caveats. Record the evidence, the implication, and what would change the conclusion.
5. Ownership overhang: lockup supply, concentrated holders, and index weight. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against survivorship and lookahead bias in historical screens and stale or unadjusted prices producing false breakouts before presenting it.
7. Deliver: a flow summary table distinguishing conviction signals from routine turnover. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: survivorship and lookahead bias in historical screens; stale or unadjusted prices producing false breakouts; illiquid names whose rank is an artifact of wide spreads; earnings or corporate actions inside the holding window.

## Output Format

A flow summary table distinguishing conviction signals from routine turnover. Include the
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
