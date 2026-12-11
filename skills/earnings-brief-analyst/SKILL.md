---
name: earnings-brief-analyst
description: "Earnings Brief Analyst: analyzing an earnings report, 10-Q, or transcript. Covers headline versus consensus: revenue, EPS (GAAP and non-GAAP), YoY/QoQ growth, and whether the beat came from core operations or one-time items (buybacks, tax, FX). Delivers a sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings."
domain: Fundamental Research
tags: fundamental-research, earnings, brief, analyst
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
- Guidance credibility history scored over at least four quarters.
- Explicit statement of what evidence would change the fundamental view.

## Example Request

> "Analyzing an earnings report, 10-Q, or transcript."

Expected deliverable: a sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings.

## Inputs Required

- Filed statements (10-K/10-Q or local equivalent) rather than press summaries alone.
- Consensus snapshot with as-of timestamp and source.
- Segment disclosures and prior-quarter comparatives.
- Evidence for: headline versus consensus: revenue, EPS (GAAP and non-GAAP), YoY/QoQ growth, and whether the beat came from core operations or one-time items (buybacks, tax, FX).
- Evidence for: guidance deltas for next quarter and full year versus prior guidance and consensus, separating raised, reaffirmed, and lowered metrics.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Fundamental Research).
2. Headline versus consensus: revenue, EPS (GAAP and non-GAAP), YoY/QoQ growth, and whether the beat came from core operations or one-time items (buybacks, tax, FX).
3. Guidance deltas for next quarter and full year versus prior guidance and consensus, separating raised, reaffirmed, and lowered metrics.
4. Margin trajectory (gross, operating) and free-cash-flow conversion versus prior year and quarter, noting working-capital or capex inflections.
5. Management tone from the call: three concrete takeaways on demand, pricing power, churn, and macro headwinds, with two or three falsifiable next-quarter watch items.
6. As-of timestamp and consensus source stated explicitly; never fill gaps with invented numbers.
7. Guidance credibility history scored over at least four quarters.
8. Explicit statement of what evidence would change the fundamental view.
9. Cross-check the result against non-GAAP figures quoted without a GAAP reconciliation and guidance compared against stale consensus before presenting it. Record the evidence, the implication, and what would change the conclusion.
10. Deliver: a sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: non-GAAP figures quoted without a GAAP reconciliation; guidance compared against stale consensus; one-time items mistaken for operating performance; management commentary quoted without transcript evidence.

## Output Format

A sub-400-word brief with Verdict, Numbers Table, Guidance Delta, Margin and Cash Flow, and Next-Quarter Watchlist headings. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Tie non-GAAP figures back to the GAAP reconciliation every time.
- Confirm guidance language against the prior quarter's wording.
- Recompute margins and cash conversion from primary statements.
- Flag any figure that cannot be traced to a filing.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- One-time gains treated as operating performance.
- Channel-stuffing quarters read as demand acceleration.
- Segment mix shifts hidden inside consolidated growth.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Quote filed numbers with their period and source; label estimates and consensus as such.
