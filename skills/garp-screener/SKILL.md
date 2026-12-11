---
name: garp-screener
description: "Growth at a Reasonable Price Screener: screening for growth bought at a defensible multiple. Covers growth measured on revenue, earnings, and cash flow with quality of growth checks. Delivers a GARP shortlist with growth, multiple, and revision evidence per name."
domain: Equities & Screening
tags: equities-and-screening, garp, screener
---

# Growth at a Reasonable Price Screener

Use this skill when screening for growth bought at a defensible multiple.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Growth measured on revenue, earnings, and cash flow with quality of growth checks.
- PEG and EV/Sales-to-growth normalization against sector peers.
- Revision breadth: rising estimates supporting the growth claim.
- Valuation guardrails: what growth is already priced in, and downside cases.
- Dividend and buyback support versus dilutive issuance over the holding window.
- Index membership, float, and passive-ownership effects on liquidity.

## Example Request

> "Screening for growth bought at a defensible multiple."

Expected deliverable: a GARP shortlist with growth, multiple, and revision evidence per name.

## Inputs Required

- Point-in-time constituent lists and corporate-action-adjusted prices.
- Liquidity data: ADV, spread, and borrow availability per name.
- Catalyst calendar (earnings, lockups, index events) for the window.
- Evidence for: growth measured on revenue, earnings, and cash flow with quality of growth checks.
- Evidence for: PEG and EV/Sales-to-growth normalization against sector peers.
- Current positions, constraints, and risk limits when they exist; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Equities & Screening).
2. Growth measured on revenue, earnings, and cash flow with quality of growth checks.
3. PEG and EV/Sales-to-growth normalization against sector peers.
4. Revision breadth: rising estimates supporting the growth claim.
5. Valuation guardrails: what growth is already priced in, and downside cases.
6. Dividend and buyback support versus dilutive issuance over the holding window.
7. Index membership, float, and passive-ownership effects on liquidity.
8. Cross-check the result against survivorship and lookahead bias in historical screens and stale or unadjusted prices producing false breakouts before presenting it. Record the evidence, the implication, and what would change the conclusion.
9. Deliver: a GARP shortlist with growth, multiple, and revision evidence per name. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: survivorship and lookahead bias in historical screens; stale or unadjusted prices producing false breakouts; illiquid names whose rank is an artifact of wide spreads; earnings or corporate actions inside the holding window.

## Output Format

A GARP shortlist with growth, multiple, and revision evidence per name. Include the inputs, data cutoff, key evidence, and
unresolved gaps in every deliverable.

## Quality Checks

- Re-rank with a different lookback and confirm the leaders survive.
- Verify adjusted prices around splits and special dividends.
- Confirm every flagged name is actually tradable at the stated size.
- Cross-check the shortlist against the sector-relative ranking.
- Separate observed data, model output, and assumptions in the text.
- If a required input is unavailable, say so and downgrade the conclusion instead of guessing.

## Failure Modes

- A screen dominated by one hot sector mistaken for stock selection.
- Names ranked on unadjusted closes that gapped on corporate actions.
- Earnings-week entries sized as ordinary swing trades.

## Guardrails

- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, borrow availability, and stated risk budgets.
- For leveraged or binary outcomes, size for the adverse case first.
- Never present screen output as a recommendation list without the risk flags attached.
