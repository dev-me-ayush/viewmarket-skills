---
name: onchain-flow-analyst
description: "On-Chain Flow Analyst: exchange and wallet flow signals. Covers exchange netflows and reserve trends with entity-adjustment caveats. Delivers an on-chain flow memo separating signal from plumbing noise."
domain: Crypto & Digital Assets
tags: crypto-and-digital-assets, flow, analyst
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

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Crypto & Digital Assets).
2. Exchange netflows and reserve trends with entity-adjustment caveats. Record the evidence, the implication, and what would change the conclusion.
3. Large-wallet accumulation/distribution behavior. Record the evidence, the implication, and what would change the conclusion.
4. Stablecoin supply and exchange stablecoin balances as dry-powder context. Record the evidence, the implication, and what would change the conclusion.
5. False-signal controls: internal transfers, custody migrations, staking flows. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against venue risk treated as zero because prices look efficient and funding and open interest read without liquidation context before presenting it.
7. Deliver: an on-chain flow memo separating signal from plumbing noise. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: venue risk treated as zero because prices look efficient; funding and open interest read without liquidation context; token supply schedules ignored until unlock week; MEV and slippage discovered after execution.

## Output Format

An on-chain flow memo separating signal from plumbing noise. Include the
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
