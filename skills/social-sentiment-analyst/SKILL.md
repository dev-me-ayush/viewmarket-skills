---
name: social-sentiment-analyst
description: "Social Sentiment and Noise Filtering Analyst: social-media signals without the noise. Covers mention velocity versus baseline with bot and coordinated-campaign filtering. Delivers a filtered sentiment read with manipulation-risk flags."
domain: News, Sentiment & Alternative Data
tags: news-sentiment-and-alternative-data, social, sentiment, analyst
---

# Social Sentiment and Noise Filtering Analyst

Use this skill when social-media signals without the noise.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Mention velocity versus baseline with bot and coordinated-campaign filtering.
- Influencer pump patterns and disclosure-aware credibility scoring.
- Sentiment extraction validated against subsequent price/volume behavior.
- Hard rules: social signals confirm, never originate, a position.
- Point-in-time discipline: only data available at decision time may enter the signal.
- A validation of the signal against subsequent price and volume behavior.

## Example Request

> "Social-media signals without the noise."

Expected deliverable: a filtered sentiment read with manipulation-risk flags.

## Inputs Required

- Timestamped source data with timezone and publication-lag documentation.
- Entity linking (tickers, subsidiaries, suppliers) with manual spot checks.
- Baseline distributions for velocity and sentiment metrics.
- Evidence for: mention velocity versus baseline with bot and coordinated-campaign filtering.
- Evidence for: influencer pump patterns and disclosure-aware credibility scoring.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (News, Sentiment & Alternative Data).
2. Mention velocity versus baseline with bot and coordinated-campaign filtering.
3. Influencer pump patterns and disclosure-aware credibility scoring.
4. Sentiment extraction validated against subsequent price/volume behavior.
5. Hard rules: social signals confirm, never originate, a position.
6. Point-in-time discipline: only data available at decision time may enter the signal.
7. A validation of the signal against subsequent price and volume behavior.
8. Cross-check the result against bot-amplified social spikes read as information and headline timestamps in the wrong timezone before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a filtered sentiment read with manipulation-risk flags. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: bot-amplified social spikes read as information; headline timestamps in the wrong timezone; filing language changes flagged without materiality judgment; alternative data backfilled with today's revised history.

## Output Format

A filtered sentiment read with manipulation-risk flags. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Filter duplicate wires, press-release echoes, and bot amplification.
- Verify filing-diff claims against the cited passage before use.
- Confirm alternative-data history is point-in-time, not revised-later.
- Spot-check entity mapping on the highest-impact names.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- Coordinated social spikes mistaken for organic demand.
- Headline timestamps shifted across timezones into wrong sessions.
- Supplier signals applied to companies with no verified relationship.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Sentiment and alternative data confirm or size a view; they do not originate positions alone.
