---
name: business-model-analyst
description: "Business Model Analyst: understanding how a company actually makes money. Covers revenue architecture: segments, pricing model, recurrence, and customer concentration. Delivers a business-model map with value chain, revenue mix, and key dependencies."
domain: Fundamental Research
tags: fundamental-research, business, model, analyst
---

# Business Model Analyst

Use this skill when understanding how a company actually makes money.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Revenue architecture: segments, pricing model, recurrence, and customer concentration.
- Cost structure and operating leverage through the cycle.
- Ecosystem position: suppliers, distributors, partners, and platform dependence.
- What must stay true for the model to keep compounding.
- Guidance credibility history scored over at least four quarters.
- Explicit statement of what evidence would change the fundamental view.

## Example Request

> "Understanding how a company actually makes money."

Expected deliverable: a business-model map with value chain, revenue mix, and key dependencies.

## Inputs Required

- Filed statements (10-K/10-Q or local equivalent) rather than press summaries alone.
- Consensus snapshot with as-of timestamp and source.
- Segment disclosures and prior-quarter comparatives.
- Evidence for: revenue architecture: segments, pricing model, recurrence, and customer concentration.
- Evidence for: cost structure and operating leverage through the cycle.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Fundamental Research).
2. Revenue architecture: segments, pricing model, recurrence, and customer concentration.
3. Cost structure and operating leverage through the cycle.
4. Ecosystem position: suppliers, distributors, partners, and platform dependence.
5. What must stay true for the model to keep compounding.
6. Guidance credibility history scored over at least four quarters.
7. Explicit statement of what evidence would change the fundamental view.
8. Cross-check the result against non-GAAP figures quoted without a GAAP reconciliation and guidance compared against stale consensus before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a business-model map with value chain, revenue mix, and key dependencies. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: non-GAAP figures quoted without a GAAP reconciliation; guidance compared against stale consensus; one-time items mistaken for operating performance; management commentary quoted without transcript evidence.

## Output Format

A business-model map with value chain, revenue mix, and key dependencies. Include the inputs, data cutoff, key evidence, and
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
