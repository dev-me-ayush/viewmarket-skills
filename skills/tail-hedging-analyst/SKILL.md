---
name: tail-hedging-analyst
description: "Tail Hedging and Drawdown Protection Analyst: buying convexity or capping drawdown. Covers put-spread, collar, and futures-overlay hedge designs with cost in basis points. Delivers a hedge proposal with cost, payoff sketch, and operating rules."
domain: Portfolio Construction & Risk
tags: portfolio-construction-and-risk, tail, hedging, analyst
---

# Tail Hedging and Drawdown Protection Analyst

Use this skill when buying convexity or capping drawdown.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Put-spread, collar, and futures-overlay hedge designs with cost in basis points.
- Hedge-ratio and roll/schedule rules rather than one-off trades.
- Basis risk between hedge instrument and portfolio.
- When protection is overpriced and self-insurance via sizing is better.
- Liquidity tiers per holding so de-risking is executable under stress.
- A written investment policy line: mandate, horizon, and drawdown tolerance.

## Example Request

> "Buying convexity or capping drawdown."

Expected deliverable: a hedge proposal with cost, payoff sketch, and operating rules.

## Inputs Required

- Full holdings with derivatives and look-through exposure where available.
- Target weights or policy ranges, if they exist.
- Account tax status and contribution/withdrawal flows.
- Evidence for: put-spread, collar, and futures-overlay hedge designs with cost in basis points.
- Evidence for: hedge-ratio and roll/schedule rules rather than one-off trades.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Portfolio Construction & Risk).
2. Put-spread, collar, and futures-overlay hedge designs with cost in basis points.
3. Hedge-ratio and roll/schedule rules rather than one-off trades.
4. Basis risk between hedge instrument and portfolio.
5. When protection is overpriced and self-insurance via sizing is better.
6. Liquidity tiers per holding so de-risking is executable under stress.
7. A written investment policy line: mandate, horizon, and drawdown tolerance.
8. Cross-check the result against thresholds applied without a mandate or horizon and correlation measured only in calm markets before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a hedge proposal with cost, payoff sketch, and operating rules. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: thresholds applied without a mandate or horizon; correlation measured only in calm markets; rebalancing advice that ignores taxes and turnover; derivatives positions invisible in a holdings list.

## Output Format

A hedge proposal with cost, payoff sketch, and operating rules. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Verify weights sum to 100% including cash and unsettled trades.
- Run the stress case with crisis correlations, not calm-period ones.
- Confirm rebalancing options respect tax lots and turnover budgets.
- Check top-holding overlap through funds and ADRs.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Addressing concentration by adding correlated names.
- Stress math that assumes liquidity which vanishes in a selloff.
- Options exposure invisible in the holdings-based view.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Diagnose before prescribing: no rebalancing list without the exposure table behind it.
