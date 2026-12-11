---
name: smart-routing-analyst
description: "Smart Order Routing and Venue Analyst: routing and venue selection. Covers venue ranking by fill quality, fees/rebates, and adverse selection. Delivers a routing policy with venue scorecard and review cadence."
domain: Execution & Market Microstructure
tags: execution-and-market-microstructure, smart, routing, analyst
---

# Smart Order Routing and Venue Analyst

Use this skill when routing and venue selection.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Venue ranking by fill quality, fees/rebates, and adverse selection.
- Dark versus lit routing logic and information-leakage controls.
- Latency and queue effects in routing decisions.
- Periodic venue review evidence for best-execution duties.
- An explicit urgency statement: how fast the idea decays versus execution cost.
- Post-trade TCA loop feeding the next order's schedule.

## Example Request

> "Routing and venue selection."

Expected deliverable: a routing policy with venue scorecard and review cadence.

## Inputs Required

- Order size versus ADV, spread, and depth at the intended venues.
- Event calendar overlapping the execution window.
- Benchmark definition (arrival, VWAP, close) fixed before trading.
- Evidence for: venue ranking by fill quality, fees/rebates, and adverse selection.
- Evidence for: dark versus lit routing logic and information-leakage controls.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Execution & Market Microstructure).
2. Venue ranking by fill quality, fees/rebates, and adverse selection.
3. Dark versus lit routing logic and information-leakage controls.
4. Latency and queue effects in routing decisions.
5. Periodic venue review evidence for best-execution duties.
6. An explicit urgency statement: how fast the idea decays versus execution cost.
7. Post-trade TCA loop feeding the next order's schedule.
8. Cross-check the result against participation rates that move the price being chased and arrival-price benchmarks gamed by order slicing before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a routing policy with venue scorecard and review cadence. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: participation rates that move the price being chased; arrival-price benchmarks gamed by order slicing; dark fills assumed uninformed; auction imbalances discovered at the closing print.

## Output Format

A routing policy with venue scorecard and review cadence. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Estimate impact at the planned participation rate before sending.
- Confirm auction cutoff times and imbalance publication for the venue.
- Review markouts by venue and order type after fills.
- Verify clock synchronization across signal and execution paths.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Participation caps that guarantee missing the close.
- Dark-pool fills assumed benign while leaking information.
- TCA benchmarks chosen after the fact to flatter performance.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Define the benchmark and completion rule before the first child order.
