---
name: crypto-market-analyst
description: "Crypto Market Analyst: overview reads on major crypto assets. Covers trend, volatility regime, and cross-exchange price coherence for spot markets. Delivers a crypto market overview with liquidity tiers and event map."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, crypto, market, analyst
---

# Crypto Market Analyst

Use this skill when overview reads on major crypto assets.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Trend, volatility regime, and cross-exchange price coherence for spot markets.
- Liquidity tiers: which assets can absorb size without moving the market.
- Correlation to risk assets and BTC dominance context.
- Event calendar: upgrades, unlocks, listings/delistings, and macro prints.
- Venue-level execution and withdrawal-status check before sizing.
- Tax-lot and entity (spot/derivatives) treatment noted per position.

## Example Request

> "Overview reads on major crypto assets."

Expected deliverable: a crypto market overview with liquidity tiers and event map.

## Inputs Required

- Multi-venue prices with funding and open interest by venue.
- On-chain series with entity-adjustment methodology stated.
- Token supply/unlock schedule and protocol risk disclosures.
- Evidence for: trend, volatility regime, and cross-exchange price coherence for spot markets.
- Evidence for: liquidity tiers: which assets can absorb size without moving the market.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Trend, volatility regime, and cross-exchange price coherence for spot markets.
3. Liquidity tiers: which assets can absorb size without moving the market.
4. Correlation to risk assets and BTC dominance context.
5. Event calendar: upgrades, unlocks, listings/delistings, and macro prints.
6. Venue-level execution and withdrawal-status check before sizing.
7. Tax-lot and entity (spot/derivatives) treatment noted per position.
8. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a crypto market overview with liquidity tiers and event map. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

A crypto market overview with liquidity tiers and event map. Include the inputs, data cutoff, key evidence, and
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
