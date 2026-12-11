---
name: performance-attribution-analyst
description: "Performance Tearsheets and Attribution: explaining where returns actually came from. Covers return decomposition: beta, factors, selection, timing, costs, and financing. Delivers a tearsheet with attribution and drawdown anatomy."
domain: Backtesting & Strategy Validation
tags: backtesting-and-strategy-validation, performance, attribution, analyst
---

# Performance Tearsheets and Attribution

Use this skill when explaining where returns actually came from.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Return decomposition: beta, factors, selection, timing, costs, and financing.
- Drawdown anatomy: worst episodes, recovery times, and regime tags.
- Hit rate, payoff asymmetry, and expectancy by setup variant.
- Benchmark-relative attribution with tracking-error context.
- A go/no-go decision with the evidence standard stated in advance.
- The conditions under which the strategy must be re-validated or stopped.

## Example Request

> "Explaining where returns actually came from."

Expected deliverable: a tearsheet with attribution and drawdown anatomy.

## Inputs Required

- Point-in-time data with delisting returns and revision history.
- Cost model parameters sourced from actual fills or schedules.
- The exact tradable universe and rebalancing rules under test.
- Evidence for: return decomposition: beta, factors, selection, timing, costs, and financing.
- Evidence for: drawdown anatomy: worst episodes, recovery times, and regime tags.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Backtesting & Strategy Validation).
2. Return decomposition: beta, factors, selection, timing, costs, and financing.
3. Drawdown anatomy: worst episodes, recovery times, and regime tags.
4. Hit rate, payoff asymmetry, and expectancy by setup variant.
5. Benchmark-relative attribution with tracking-error context.
6. A go/no-go decision with the evidence standard stated in advance.
7. The conditions under which the strategy must be re-validated or stopped.
8. Cross-check the result against same-day data used before it could have been known and cost-free backtests promoted to live trading before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a tearsheet with attribution and drawdown anatomy. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: same-day data used before it could have been known; cost-free backtests promoted to live trading; one lucky regime presented as general evidence; parameter grids searched until noise looks like alpha.

## Output Format

A tearsheet with attribution and drawdown anatomy. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Run the bias checklist line by line and sign it off.
- Perturb every parameter and require a plateau, not a spike.
- Compare in-sample, walk-forward, and holdout results side by side.
- Verify paper-trading fills against backtest assumptions.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Parameters tuned on the same data used to claim out-of-sample success.
- Overflow of trials presented as a single discovery.
- Results that exist only before transaction costs.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- A backtest is a hypothesis test: report what would falsify the strategy.
