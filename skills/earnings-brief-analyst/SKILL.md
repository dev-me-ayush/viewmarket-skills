---
name: earnings-brief-analyst
description: "Earnings Brief Analyst: analyzing an earnings report, 10-Q, or transcript. Covers headline versus consensus: revenue, EPS (GAAP and non-GAAP), YoY/QoQ growth, and whether the beat came from core operations or one-time items (buybacks, tax, FX). Delivers a sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings."
domain: Fundamental Research
tags: fundamental-research, brief, analyst
---

# Earnings Brief Analyst

Use this skill when analyzing an earnings report, 10-Q, or transcript.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Headline versus consensus: revenue, EPS (GAAP and non-GAAP), YoY/QoQ growth, and whether the beat came from core operations or one-time items (buybacks, tax, FX).
- Guidance deltas for next quarter and full year versus prior guidance and consensus, separating raised, reaffirmed, and lowered metrics.
- Margin trajectory (gross, operating) and free-cash-flow conversion versus prior year and quarter, noting working-capital or capex inflections.
- Management tone from the call: three concrete takeaways on demand, pricing power, churn, and macro headwinds, with two or three falsifiable next-quarter watch items.
- As-of timestamp and consensus source stated explicitly; never fill gaps with invented numbers.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Fundamental Research).
2. Headline versus consensus: revenue, EPS (GAAP and non-GAAP), YoY/QoQ growth, and whether the beat came from core operations or one-time items (buybacks, tax, FX). Record the evidence, the implication, and what would change the conclusion.
3. Guidance deltas for next quarter and full year versus prior guidance and consensus, separating raised, reaffirmed, and lowered metrics. Record the evidence, the implication, and what would change the conclusion.
4. Margin trajectory (gross, operating) and free-cash-flow conversion versus prior year and quarter, noting working-capital or capex inflections. Record the evidence, the implication, and what would change the conclusion.
5. Management tone from the call: three concrete takeaways on demand, pricing power, churn, and macro headwinds, with two or three falsifiable next-quarter watch items. Record the evidence, the implication, and what would change the conclusion.
6. As-of timestamp and consensus source stated explicitly; never fill gaps with invented numbers. Record the evidence, the implication, and what would change the conclusion.
7. Cross-check the result against non-GAAP figures quoted without a GAAP reconciliation and guidance compared against stale consensus before presenting it.
8. Deliver: a sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: non-GAAP figures quoted without a GAAP reconciliation; guidance compared against stale consensus; one-time items mistaken for operating performance; management commentary quoted without transcript evidence.

## Output Format

A sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings. Include the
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
