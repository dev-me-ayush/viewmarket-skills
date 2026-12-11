---
name: defi-yield-risk-analyst
description: "DeFi Yield and Risk Analyst: staking, lending, and LP yield evaluation. Covers yield source decomposition: real fees versus emissions versus leverage. Delivers a yield risk memo decomposing return sources and failure modes."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, defi, yield, risk, analyst
---

# DeFi Yield and Risk Analyst

Use this skill when staking, lending, and LP yield evaluation.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Yield source decomposition: real fees versus emissions versus leverage.
- Smart-contract, oracle, and governance risks per protocol.
- Staking slashing, lockup, and validator-concentration risks.
- Sustainable-yield verdict with stress scenarios.
- Venue-level execution and withdrawal-status check before sizing.
- Tax-lot and entity (spot/derivatives) treatment noted per position.

## Example Request

> "Staking, lending, and LP yield evaluation."

Expected deliverable: a yield risk memo decomposing return sources and failure modes.

## Inputs Required

- Multi-venue prices with funding and open interest by venue.
- On-chain series with entity-adjustment methodology stated.
- Token supply/unlock schedule and protocol risk disclosures.
- Evidence for: yield source decomposition: real fees versus emissions versus leverage.
- Evidence for: smart-contract, oracle, and governance risks per protocol.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Yield source decomposition: real fees versus emissions versus leverage.
3. Smart-contract, oracle, and governance risks per protocol.
4. Staking slashing, lockup, and validator-concentration risks.
5. Sustainable-yield verdict with stress scenarios.
6. Venue-level execution and withdrawal-status check before sizing.
7. Tax-lot and entity (spot/derivatives) treatment noted per position.
8. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a yield risk memo decomposing return sources and failure modes. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A yield risk memo decomposing return sources and failure modes. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Cross-check prices across at least two liquid venues.
- Separate exchange flows caused by internal custody moves from real flows.
- Verify unlock dates and holder classes from primary schedules.
- Confirm slippage at intended size on the actual venue/pool.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Funding extremes read as direction without liquidation context.
- Yield quoted from emissions mistaken for sustainable fees.
- Concentrated exposure to a single failing venue or stablecoin.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Treat venue and issuer risk as position risk; cap exposure per venue explicitly.
