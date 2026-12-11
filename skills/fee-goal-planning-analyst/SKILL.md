---
name: fee-goal-planning-analyst
description: "Fee Audit and Goal Planning Analyst: costs and goal funding probability. Covers all-in fee audit: fund expenses, advisory fees, spreads, and platform charges. Delivers a fee audit with goal-funding probabilities and savings actions."
domain: Wealth & Personal Finance
tags: wealth-and-personal-finance, fee, goal, planning, analyst
---

# Fee Audit and Goal Planning Analyst

Use this skill when costs and goal funding probability.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- All-in fee audit: fund expenses, advisory fees, spreads, and platform charges.
- Goal funding probability under savings-rate and return scenarios.
- Fee-drag projection in dollars over the planning horizon.
- Consolidation candidates that cut cost without changing the plan.
- Household-specific constraints (employer stock rules, residency, account types) confirmed first.
- Review triggers tied to life events, not only calendar dates.

## Example Request

> "Costs and goal funding probability."

Expected deliverable: a fee audit with goal-funding probabilities and savings actions.

## Inputs Required

- Complete balance sheet including debts, pensions, and employer plans.
- Account statements with cost basis and fee disclosures.
- Goals with horizons and required spending amounts.
- Evidence for: all-in fee audit: fund expenses, advisory fees, spreads, and platform charges.
- Evidence for: goal funding probability under savings-rate and return scenarios.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Wealth & Personal Finance).
2. All-in fee audit: fund expenses, advisory fees, spreads, and platform charges.
3. Goal funding probability under savings-rate and return scenarios.
4. Fee-drag projection in dollars over the planning horizon.
5. Consolidation candidates that cut cost without changing the plan.
6. Household-specific constraints (employer stock rules, residency, account types) confirmed first.
7. Review triggers tied to life events, not only calendar dates.
8. Cross-check the result against asset allocation copied without the household's liabilities and tax harvesting that triggers wash sales before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a fee audit with goal-funding probabilities and savings actions. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: asset allocation copied without the household's liabilities; tax harvesting that triggers wash sales; sequence-of-returns risk ignored in retirement timing; fees compounding quietly across funds and advisors.

## Output Format

A fee audit with goal-funding probabilities and savings actions. Include the inputs, data cutoff, key evidence, and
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
