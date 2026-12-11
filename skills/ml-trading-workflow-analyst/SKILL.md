---
name: ml-trading-workflow-analyst
description: "Machine Learning for Trading Workflow Analyst: applying ML to market data without leakage. Covers label design (horizons, barriers, triple-barrier options) matched to the tradable decision. Delivers an ML workflow plan with validation design and monitoring rules."
domain: Quant Research & Factor Investing
tags: quant-research-and-factor-investing, trading, workflow, analyst
---

# Machine Learning for Trading Workflow Analyst

Use this skill when applying ML to market data without leakage.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Label design (horizons, barriers, triple-barrier options) matched to the tradable decision.
- Purged/embargoed cross-validation and walk-forward discipline.
- Feature hygiene: stationarity, lookahead audits, and regime features.
- Model monitoring: drift, decay, and kill-switch criteria.
- An explicit trial log: every variant tested, including discarded ones.
- Live monitoring metrics (IC, turnover, crowding) with review triggers.

## Example Request

> "Applying ML to market data without leakage."

Expected deliverable: an ML workflow plan with validation design and monitoring rules.

## Inputs Required

- Point-in-time fundamentals and prices with survivorship handling documented.
- Data-availability timestamps for every feature.
- Cost, borrow, and financing assumptions per market.
- Evidence for: label design (horizons, barriers, triple-barrier options) matched to the tradable decision.
- Evidence for: purged/embargoed cross-validation and walk-forward discipline.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Quant Research & Factor Investing).
2. Label design (horizons, barriers, triple-barrier options) matched to the tradable decision.
3. Purged/embargoed cross-validation and walk-forward discipline.
4. Feature hygiene: stationarity, lookahead audits, and regime features.
5. Model monitoring: drift, decay, and kill-switch criteria.
6. An explicit trial log: every variant tested, including discarded ones.
7. Live monitoring metrics (IC, turnover, crowding) with review triggers.
8. Cross-check the result against leakage between feature construction and labels and backtest-only universes that never existed before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: an ML workflow plan with validation design and monitoring rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: leakage between feature construction and labels; backtest-only universes that never existed; capacity claimed from prices that could not absorb the size; factor blends tuned until they memorize the sample.

## Output Format

An ML workflow plan with validation design and monitoring rules. Include the inputs, data cutoff, key evidence, and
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
