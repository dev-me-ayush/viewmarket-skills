---
name: information-coefficient-analyst
description: "Information Coefficient Analyst: measuring signal quality honestly. Covers rank IC, IC decay across horizons, and breadth-adjusted expectations (IR). Delivers an IC report with decay table and realistic expectations."
domain: Quant Research & Factor Investing
tags: quant-research-and-factor-investing, information, coefficient, analyst
---

# Information Coefficient Analyst

Use this skill when measuring signal quality honestly.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Rank IC, IC decay across horizons, and breadth-adjusted expectations (IR).
- IC in different regimes and sub-universes, not just pooled.
- Turnover-adjusted IC so the signal survives its own trading costs.
- Statistical significance with trial-count and autocorrelation awareness.
- An explicit trial log: every variant tested, including discarded ones.
- Live monitoring metrics (IC, turnover, crowding) with review triggers.

## Example Request

> "Measuring signal quality honestly."

Expected deliverable: an IC report with decay table and realistic expectations.

## Inputs Required

- Point-in-time fundamentals and prices with survivorship handling documented.
- Data-availability timestamps for every feature.
- Cost, borrow, and financing assumptions per market.
- Evidence for: rank IC, IC decay across horizons, and breadth-adjusted expectations (IR).
- Evidence for: IC in different regimes and sub-universes, not just pooled.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Quant Research & Factor Investing).
2. Rank IC, IC decay across horizons, and breadth-adjusted expectations (IR).
3. IC in different regimes and sub-universes, not just pooled.
4. Turnover-adjusted IC so the signal survives its own trading costs.
5. Statistical significance with trial-count and autocorrelation awareness.
6. An explicit trial log: every variant tested, including discarded ones.
7. Live monitoring metrics (IC, turnover, crowding) with review triggers.
8. Cross-check the result against leakage between feature construction and labels and backtest-only universes that never existed before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an IC report with decay table and realistic expectations. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: leakage between feature construction and labels; backtest-only universes that never existed; capacity claimed from prices that could not absorb the size; factor blends tuned until they memorize the sample.

## Output Format

An IC report with decay table and realistic expectations. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Audit the feature pipeline for leakage with shifted-timestamp tests.
- Recompute IC by regime and sub-universe, not only pooled.
- Deflate performance for the number of trials actually run.
- Estimate capacity at intended size before calling anything scalable.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Restated fundamentals leaking future revisions into history.
- ML labels overlapping features through corporate actions.
- Capacity claimed from mid-prices that could not absorb the size.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- No performance claim without costs, trial count, and out-of-sample evidence.
