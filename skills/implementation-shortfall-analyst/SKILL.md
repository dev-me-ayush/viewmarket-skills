---
name: implementation-shortfall-analyst
description: "Implementation Shortfall Analyst: measuring true execution cost. Covers arrival-price shortfall decomposition: delay, impact, and opportunity cost. Delivers a TCA report with shortfall attribution and broker scorecards."
domain: Execution & Market Microstructure
tags: execution-and-market-microstructure, implementation, shortfall, analyst
---

# Implementation Shortfall Analyst

Use this skill when measuring true execution cost.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Arrival-price shortfall decomposition: delay, impact, and opportunity cost.
- Benchmark selection matched to trader intent (arrival, VWAP, close).
- Post-trade TCA by broker/venue/algorithm with evidence.
- Feedback into future sizing and scheduling decisions.
- An explicit urgency statement: how fast the idea decays versus execution cost.
- Post-trade TCA loop feeding the next order's schedule.

## Example Request

> "Measuring true execution cost."

Expected deliverable: a TCA report with shortfall attribution and broker scorecards.

## Inputs Required

- Order size versus ADV, spread, and depth at the intended venues.
- Event calendar overlapping the execution window.
- Benchmark definition (arrival, VWAP, close) fixed before trading.
- Evidence for: arrival-price shortfall decomposition: delay, impact, and opportunity cost.
- Evidence for: benchmark selection matched to trader intent (arrival, VWAP, close).
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Execution & Market Microstructure).
2. Arrival-price shortfall decomposition: delay, impact, and opportunity cost.
3. Benchmark selection matched to trader intent (arrival, VWAP, close).
4. Post-trade TCA by broker/venue/algorithm with evidence.
5. Feedback into future sizing and scheduling decisions.
6. An explicit urgency statement: how fast the idea decays versus execution cost.
7. Post-trade TCA loop feeding the next order's schedule.
8. Cross-check the result against participation rates that move the price being chased and arrival-price benchmarks gamed by order slicing before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a TCA report with shortfall attribution and broker scorecards. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: participation rates that move the price being chased; arrival-price benchmarks gamed by order slicing; dark fills assumed uninformed; auction imbalances discovered at the closing print.

## Output Format

A TCA report with shortfall attribution and broker scorecards. Include the inputs, data cutoff, key evidence, and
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
