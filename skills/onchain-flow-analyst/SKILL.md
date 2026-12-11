---
name: onchain-flow-analyst
description: "On-Chain Flow Analyst: exchange and wallet flow signals. Covers exchange netflows and reserve trends with entity-adjustment caveats. Delivers an on-chain flow memo separating signal from plumbing noise."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, onchain, flow, analyst
---

# On-Chain Flow Analyst

Use this skill when exchange and wallet flow signals.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Exchange netflows and reserve trends with entity-adjustment caveats.
- Large-wallet accumulation/distribution behavior.
- Stablecoin supply and exchange stablecoin balances as dry-powder context.
- False-signal controls: internal transfers, custody migrations, staking flows.
- Venue-level execution and withdrawal-status check before sizing.
- Tax-lot and entity (spot/derivatives) treatment noted per position.

## Example Request

> "Exchange and wallet flow signals."

Expected deliverable: an on-chain flow memo separating signal from plumbing noise.

## Inputs Required

- Multi-venue prices with funding and open interest by venue.
- On-chain series with entity-adjustment methodology stated.
- Token supply/unlock schedule and protocol risk disclosures.
- Evidence for: exchange netflows and reserve trends with entity-adjustment caveats.
- Evidence for: large-wallet accumulation/distribution behavior.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Exchange netflows and reserve trends with entity-adjustment caveats.
3. Large-wallet accumulation/distribution behavior.
4. Stablecoin supply and exchange stablecoin balances as dry-powder context.
5. False-signal controls: internal transfers, custody migrations, staking flows.
6. Venue-level execution and withdrawal-status check before sizing.
7. Tax-lot and entity (spot/derivatives) treatment noted per position.
8. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an on-chain flow memo separating signal from plumbing noise. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

An on-chain flow memo separating signal from plumbing noise. Include the inputs, data cutoff, key evidence, and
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
