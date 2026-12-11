---
name: central-bank-event-analyst
description: "Central Bank Event Analyst: trading around policy meetings. Covers priced-in expectations from OIS and options before the meeting. Delivers a meeting playbook with priced expectations and surprise scenarios."
domain: FX & Rates
tags: fx-and-rates, central, bank, event, analyst
---

# Central Bank Event Analyst

Use this skill when trading around policy meetings.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Priced-in expectations from OIS and options before the meeting.
- Statement/dot-plot surprise mapping to front-end rates and FX.
- Press-conference and guidance-language watch items.
- Post-event drift versus immediate reaction behavior.
- Policy-meeting calendar and priced expectations before any directional call.
- Liquidity and weekend-gap handling for the specific pair or curve point.

## Example Request

> "Trading around policy meetings."

Expected deliverable: a meeting playbook with priced expectations and surprise scenarios.

## Inputs Required

- OIS/forward-implied policy path with timestamp.
- Spot, forwards, and cross-currency basis by tenor.
- Reserve, external-debt, and current-account data for EM pairs.
- Evidence for: priced-in expectations from OIS and options before the meeting.
- Evidence for: statement/dot-plot surprise mapping to front-end rates and FX.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (FX & Rates).
2. Priced-in expectations from OIS and options before the meeting.
3. Statement/dot-plot surprise mapping to front-end rates and FX.
4. Press-conference and guidance-language watch items.
5. Post-event drift versus immediate reaction behavior.
6. Policy-meeting calendar and priced expectations before any directional call.
7. Liquidity and weekend-gap handling for the specific pair or curve point.
8. Cross-check the result against carry judged without crash and funding risk and duration hedged with the wrong curve point before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a meeting playbook with priced expectations and surprise scenarios. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: carry judged without crash and funding risk; duration hedged with the wrong curve point; policy expectations read from headlines instead of pricing; EM exposure sized like a G10 position.

## Output Format

A meeting playbook with priced expectations and surprise scenarios. Include the inputs, data cutoff, key evidence, and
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
