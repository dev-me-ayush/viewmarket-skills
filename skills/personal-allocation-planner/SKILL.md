---
name: personal-allocation-planner
description: "Personal Portfolio and Allocation Planner: household-level asset allocation. Covers balance-sheet inventory: accounts, debts, employer stock, and pensions. Delivers a household allocation plan with account-level implementation."
domain: Wealth & Personal Finance
tags: wealth-and-personal-finance, personal, allocation, planner
---

# Personal Portfolio and Allocation Planner

Use this skill when household-level asset allocation.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Balance-sheet inventory: accounts, debts, employer stock, and pensions.
- Goal-based allocation with horizon and spending needs per goal.
- Tax location of assets across taxable and sheltered accounts.
- Rebalancing bands coordinated with contributions and withdrawals.
- Household-specific constraints (employer stock rules, residency, account types) confirmed first.
- Review triggers tied to life events, not only calendar dates.

## Example Request

> "Household-level asset allocation."

Expected deliverable: a household allocation plan with account-level implementation.

## Inputs Required

- Complete balance sheet including debts, pensions, and employer plans.
- Account statements with cost basis and fee disclosures.
- Goals with horizons and required spending amounts.
- Evidence for: balance-sheet inventory: accounts, debts, employer stock, and pensions.
- Evidence for: goal-based allocation with horizon and spending needs per goal.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Wealth & Personal Finance).
2. Balance-sheet inventory: accounts, debts, employer stock, and pensions.
3. Goal-based allocation with horizon and spending needs per goal.
4. Tax location of assets across taxable and sheltered accounts.
5. Rebalancing bands coordinated with contributions and withdrawals.
6. Household-specific constraints (employer stock rules, residency, account types) confirmed first.
7. Review triggers tied to life events, not only calendar dates.
8. Cross-check the result against asset allocation copied without the household's liabilities and tax harvesting that triggers wash sales before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a household allocation plan with account-level implementation. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: asset allocation copied without the household's liabilities; tax harvesting that triggers wash sales; sequence-of-returns risk ignored in retirement timing; fees compounding quietly across funds and advisors.

## Output Format

A household allocation plan with account-level implementation. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Verify cost basis against custodian statements before harvesting or selling.
- Confirm wash-sale windows across all household accounts including IRAs.
- Recompute funding probabilities with conservative return assumptions.
- Trace every fee figure to a fund or advisor disclosure.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Allocations copied from templates that ignore the household's liabilities.
- Harvesting that triggers wash sales in a spouse's or IRA account.
- Retirement timing set without sequence-of-returns testing.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Household plans are educational frameworks; coordinate tax and legal steps with qualified professionals.
