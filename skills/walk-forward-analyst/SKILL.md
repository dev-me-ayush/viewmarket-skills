---
name: walk-forward-analyst
description: "Walk-Forward and Out-of-Sample Analyst: honest temporal validation. Covers anchored versus rolling walk-forward design matched to signal horizon. Delivers a walk-forward report with in/out-of-sample comparison."
domain: Backtesting & Strategy Validation
tags: backtesting-and-strategy-validation, walk, forward, analyst
---

# Walk-Forward and Out-of-Sample Analyst

Use this skill when honest temporal validation.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Anchored versus rolling walk-forward design matched to signal horizon.
- Embargo gaps between train and test periods.
- Parameter refit discipline and what is allowed to change live.
- Out-of-sample decay expectations set before seeing results.
- A go/no-go decision with the evidence standard stated in advance.
- The conditions under which the strategy must be re-validated or stopped.

## Example Request

> "Honest temporal validation."

Expected deliverable: a walk-forward report with in/out-of-sample comparison.

## Inputs Required

- Point-in-time data with delisting returns and revision history.
- Cost model parameters sourced from actual fills or schedules.
- The exact tradable universe and rebalancing rules under test.
- Evidence for: anchored versus rolling walk-forward design matched to signal horizon.
- Evidence for: embargo gaps between train and test periods.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Backtesting & Strategy Validation).
2. Anchored versus rolling walk-forward design matched to signal horizon.
3. Embargo gaps between train and test periods.
4. Parameter refit discipline and what is allowed to change live.
5. Out-of-sample decay expectations set before seeing results.
6. A go/no-go decision with the evidence standard stated in advance.
7. The conditions under which the strategy must be re-validated or stopped.
8. Cross-check the result against same-day data used before it could have been known and cost-free backtests promoted to live trading before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a walk-forward report with in/out-of-sample comparison. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: same-day data used before it could have been known; cost-free backtests promoted to live trading; one lucky regime presented as general evidence; parameter grids searched until noise looks like alpha.

## Output Format

A walk-forward report with in/out-of-sample comparison. Include the inputs, data cutoff, key evidence, and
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
