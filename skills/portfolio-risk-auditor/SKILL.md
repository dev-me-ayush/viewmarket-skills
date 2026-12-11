---
name: portfolio-risk-auditor
description: "Portfolio Risk Auditor: a user shares holdings or asks to review portfolio risk. Covers normalize holdings into percentage weights totaling 100% including cash; group by asset class, sector, geography, and factor tilt. Delivers an executive summary (Balanced/Concentrated/Aggressive), exposure breakdown table, and top-3 rebalancing options."
domain: Portfolio Construction & Risk
tags: portfolio-construction-and-risk, risk, auditor
---

# Portfolio Risk Auditor

Use this skill when a user shares holdings or asks to review portfolio risk.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Normalize holdings into percentage weights totaling 100% including cash; group by asset class, sector, geography, and factor tilt.
- Single-name concentration: flag any equity over 10% or top-3 holdings over 35%; sector/factor clustering over 30% in one sector or correlated beta cluster.
- Liquidity and volatility: thin positions or high-beta names dominating portfolio variance.
- Stress scenarios: approximate impact of a -15% broad drawdown and +100 bps rate shock from the asset mix, plus a correlation-spike case.
- Derivatives and look-through exposure (options, futures, ETFs) included before judging concentration.
- Three concrete, low-turnover rebalancing options with tax, beta, and diversification tradeoffs.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Portfolio Construction & Risk).
2. Normalize holdings into percentage weights totaling 100% including cash; group by asset class, sector, geography, and factor tilt. Record the evidence, the implication, and what would change the conclusion.
3. Single-name concentration: flag any equity over 10% or top-3 holdings over 35%; sector/factor clustering over 30% in one sector or correlated beta cluster. Record the evidence, the implication, and what would change the conclusion.
4. Liquidity and volatility: thin positions or high-beta names dominating portfolio variance. Record the evidence, the implication, and what would change the conclusion.
5. Stress scenarios: approximate impact of a -15% broad drawdown and +100 bps rate shock from the asset mix, plus a correlation-spike case. Record the evidence, the implication, and what would change the conclusion.
6. Derivatives and look-through exposure (options, futures, ETFs) included before judging concentration. Record the evidence, the implication, and what would change the conclusion.
7. Three concrete, low-turnover rebalancing options with tax, beta, and diversification tradeoffs. Record the evidence, the implication, and what would change the conclusion.
8. Cross-check the result against thresholds applied without a mandate or horizon and correlation measured only in calm markets before presenting it.
9. Deliver: an executive summary (Balanced/Concentrated/Aggressive), exposure breakdown table, and top-3 rebalancing options. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: thresholds applied without a mandate or horizon; correlation measured only in calm markets; rebalancing advice that ignores taxes and turnover; derivatives positions invisible in a holdings list.

## Output Format

An executive summary (Balanced/Concentrated/Aggressive), exposure breakdown table, and top-3 rebalancing options. Include the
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
