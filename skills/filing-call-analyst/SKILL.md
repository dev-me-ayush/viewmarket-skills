---
name: filing-call-analyst
description: "Filing and Earnings Call Analyst: language analysis of filings and calls. Covers 10-K/10-Q/8-K diffing for material language changes with section context. Delivers a filing/call brief with diffs, tone scores, and citations."
domain: News, Sentiment & Alternative Data
tags: news-sentiment-and-alternative-data, call, analyst
---

# Filing and Earnings Call Analyst

Use this skill when language analysis of filings and calls.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- 10-K/10-Q/8-K diffing for material language changes with section context.
- Management tone, hedging, and Q&A evasiveness scoring with quoted evidence.
- Risk-factor additions/removals tracked quarter over quarter.
- Human-readable summaries that cite the exact passage behind each claim.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (News, Sentiment & Alternative Data).
2. 10-K/10-Q/8-K diffing for material language changes with section context. Record the evidence, the implication, and what would change the conclusion.
3. Management tone, hedging, and Q&A evasiveness scoring with quoted evidence. Record the evidence, the implication, and what would change the conclusion.
4. Risk-factor additions/removals tracked quarter over quarter. Record the evidence, the implication, and what would change the conclusion.
5. Human-readable summaries that cite the exact passage behind each claim. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against bot-amplified social spikes read as information and headline timestamps in the wrong timezone before presenting it.
7. Deliver: a filing/call brief with diffs, tone scores, and citations. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: bot-amplified social spikes read as information; headline timestamps in the wrong timezone; filing language changes flagged without materiality judgment; alternative data backfilled with today's revised history.

## Output Format

A filing/call brief with diffs, tone scores, and citations. Include the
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
