---
name: momentum-quality-screener
description: "Momentum Quality Screener: finding durable momentum rather than one-day spikes. Covers price momentum plus earnings-revision momentum as separate signals. Delivers a scored momentum shortlist with the signal mix shown per name."
domain: Equities & Screening
tags: equities-and-screening, quality, screener
---

# Momentum Quality Screener

Use this skill when finding durable momentum rather than one-day spikes.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Price momentum plus earnings-revision momentum as separate signals.
- Accumulation evidence: up-volume weeks, institutional sponsorship proxies, and dry-up before breakouts.
- Skip zones: earnings in the next week, news-driven spikes without follow-through, extended names far from trend support.
- A composite score with documented weights instead of an opaque rank.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Equities & Screening).
2. Price momentum plus earnings-revision momentum as separate signals. Record the evidence, the implication, and what would change the conclusion.
3. Accumulation evidence: up-volume weeks, institutional sponsorship proxies, and dry-up before breakouts. Record the evidence, the implication, and what would change the conclusion.
4. Skip zones: earnings in the next week, news-driven spikes without follow-through, extended names far from trend support. Record the evidence, the implication, and what would change the conclusion.
5. A composite score with documented weights instead of an opaque rank. Record the evidence, the implication, and what would change the conclusion.
6. Cross-check the result against survivorship and lookahead bias in historical screens and stale or unadjusted prices producing false breakouts before presenting it.
7. Deliver: a scored momentum shortlist with the signal mix shown per name. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: survivorship and lookahead bias in historical screens; stale or unadjusted prices producing false breakouts; illiquid names whose rank is an artifact of wide spreads; earnings or corporate actions inside the holding window.

## Output Format

A scored momentum shortlist with the signal mix shown per name. Include the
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
