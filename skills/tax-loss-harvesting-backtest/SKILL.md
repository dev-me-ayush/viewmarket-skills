---
name: tax-loss-harvesting-backtest
description: "Backtest harvesting pairs and wash-sale-safe replacements on household balance sheets with realistic costs, walk-forward splits, and overfitting checks. A validation memo with net performance, robustness, and failure modes."
domain: Wealth, Retirement & Personal Finance
tags: wealth, backtest, tax-loss-harvesting
---

# Tax-Loss Harvesting Backtest

Use this skill when the user asks whether a signal worked historically or wants validation.

## Inputs

- signal definition and universe
- history window and data source
- cost, slippage, and borrow assumptions

## Workflow

1. Specify the testable hypothesis for harvesting pairs and wash-sale-safe replacements on household balance sheets.
2. Build a point-in-time dataset and document every survivorship or revision choice.
3. Model commissions, spread, slippage, borrow, and financing costs.
4. Run walk-forward splits plus Monte Carlo or bootstrap robustness checks.
5. Report net returns, drawdown, turnover, deflated Sharpe, and capacity limits.

## Output

A validation memo with net performance, robustness, and failure modes.

## Guardrails

- Never invent live prices, fills, or fundamentals. State the data source and cutoff.
- Separate observed data, model output, and assumptions.
- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, and the user's stated risk budget.
