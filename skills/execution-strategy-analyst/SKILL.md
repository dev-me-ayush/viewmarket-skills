---
name: execution-strategy-analyst
description: "Execution Strategy Analyst: choosing how to trade a decision. Covers VWAP/TWAP/POV schedule design with participation caps and completion rules. Delivers an execution plan per order with schedule and completion rules."
domain: Execution & Market Microstructure
tags: execution-and-market-microstructure, execution, strategy, analyst
---

# Execution Strategy Analyst

Use this skill when choosing how to trade a decision.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- VWAP/TWAP/POV schedule design with participation caps and completion rules.
- Urgency versus cost tradeoff stated per order (alpha decay of the idea).
- Limit versus marketable order tactics by liquidity tier.
- Child-order slicing, pegging, and hidden-liquidity handling.
- An explicit urgency statement: how fast the idea decays versus execution cost.
- Post-trade TCA loop feeding the next order's schedule.

## Example Request

> "Choosing how to trade a decision."

Expected deliverable: an execution plan per order with schedule and completion rules.

## Inputs Required

- Order size versus ADV, spread, and depth at the intended venues.
- Event calendar overlapping the execution window.
- Benchmark definition (arrival, VWAP, close) fixed before trading.
- Evidence for: VWAP/TWAP/POV schedule design with participation caps and completion rules.
- Evidence for: urgency versus cost tradeoff stated per order (alpha decay of the idea).
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Execution & Market Microstructure).
2. VWAP/TWAP/POV schedule design with participation caps and completion rules.
3. Urgency versus cost tradeoff stated per order (alpha decay of the idea).
4. Limit versus marketable order tactics by liquidity tier.
5. Child-order slicing, pegging, and hidden-liquidity handling.
6. An explicit urgency statement: how fast the idea decays versus execution cost.
7. Post-trade TCA loop feeding the next order's schedule.
8. Cross-check the result against participation rates that move the price being chased and arrival-price benchmarks gamed by order slicing before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an execution plan per order with schedule and completion rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: participation rates that move the price being chased; arrival-price benchmarks gamed by order slicing; dark fills assumed uninformed; auction imbalances discovered at the closing print.

## Output Format

An execution plan per order with schedule and completion rules. Include the inputs, data cutoff, key evidence, and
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
