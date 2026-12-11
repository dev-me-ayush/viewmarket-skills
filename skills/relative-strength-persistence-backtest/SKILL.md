---
name: relative-strength-persistence-backtest
description: "Backtest 1/3/6/12-month relative strength persistence versus sector and benchmark on US and developed-market equities with realistic costs, walk-forward splits, and overfitting checks. A validation memo with net performance, robustness, and failure modes."
domain: Equities & Screening
tags: equities, backtest, relative-strength-persistence
---

# Relative Strength Persistence Backtest

Use this skill when the user asks whether a signal worked historically or wants validation.

## Inputs

- signal definition and universe
- history window and data source
- cost, slippage, and borrow assumptions

## Workflow

1. Specify the testable hypothesis for 1/3/6/12-month relative strength persistence versus sector and benchmark on US and developed-market equities.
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
