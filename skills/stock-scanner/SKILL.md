---
name: stock-scanner
description: "Stock Scanner: a user asks to scan stocks, find setups, filter tickers by criteria, or build a market watchlist. Covers clarify universe (index, sector, or supplied list), horizon (intraday, swing 1-4 weeks, position 1-6 months), and liquidity floor (default ADV at least $20M unless micro-caps are requested). Delivers a compact markdown table (Ticker, Setup Type, Price/Key Level, RVOL, Catalyst/Earnings, Primary Risk) plus setup notes and the exact filters used."
domain: Equities & Screening
tags: equities-and-screening, stock, scanner
---

# Stock Scanner

Use this skill when a user asks to scan stocks, find setups, filter tickers by criteria, or build a market watchlist.

## Scope

This is a complete skill, not a fragment. It consolidates every narrow task
that previously existed for this job into one workflow:

- Clarify universe (index, sector, or supplied list), horizon (intraday, swing 1-4 weeks, position 1-6 months), and liquidity floor (default ADV at least $20M unless micro-caps are requested).
- Momentum and trend: price versus 50-day and 200-day averages, 1M/3M relative strength, and RVOL at least 1.5x on breakout or accumulation days.
- Valuation and quality guardrails: forward P/E, EV/Sales, and earnings-date proximity so catalysts stay visible.
- Sector-relative ranking so a rising market does not make every stock look strong.
- Risk flags: earnings within 7 trading days, halts, heavy short interest, pending dilution or secondary offerings.
- Never invent live quotes; state the data source and cutoff or ask for a connected feed.

## Inputs Required

- The decision to be made, the horizon, and the instrument universe.
- Point-in-time data with source and as-of timestamp (state the cutoff explicitly).
- Current positions, constraints, and risk limits when they exist.
- The user's stated assumptions; never invent live prices, fills, or fundamentals.

## Workflow

1. Confirm the question, horizon, and decision this skill supports. List missing inputs instead of assuming them (Equities & Screening).
2. Clarify universe (index, sector, or supplied list), horizon (intraday, swing 1-4 weeks, position 1-6 months), and liquidity floor (default ADV at least $20M unless micro-caps are requested). Record the evidence, the implication, and what would change the conclusion.
3. Momentum and trend: price versus 50-day and 200-day averages, 1M/3M relative strength, and RVOL at least 1.5x on breakout or accumulation days. Record the evidence, the implication, and what would change the conclusion.
4. Valuation and quality guardrails: forward P/E, EV/Sales, and earnings-date proximity so catalysts stay visible. Record the evidence, the implication, and what would change the conclusion.
5. Sector-relative ranking so a rising market does not make every stock look strong. Record the evidence, the implication, and what would change the conclusion.
6. Risk flags: earnings within 7 trading days, halts, heavy short interest, pending dilution or secondary offerings. Record the evidence, the implication, and what would change the conclusion.
7. Never invent live quotes; state the data source and cutoff or ask for a connected feed. Record the evidence, the implication, and what would change the conclusion.
8. Cross-check the result against survivorship and lookahead bias in historical screens and stale or unadjusted prices producing false breakouts before presenting it.
9. Deliver: a compact markdown table (Ticker, Setup Type, Price/Key Level, RVOL, Catalyst/Earnings, Primary Risk) plus setup notes and the exact filters used. Flag stale data, assumptions, and unresolved gaps explicitly.

## Decision Rules

- State the decision this analysis supports and the action threshold before computing anything.
- Show inputs, timestamps, and data sources so the result can be reproduced.
- Quantify uncertainty: ranges or confidence grades, never false precision.
- End with what would change the conclusion.
- Watch for: survivorship and lookahead bias in historical screens; stale or unadjusted prices producing false breakouts; illiquid names whose rank is an artifact of wide spreads; earnings or corporate actions inside the holding window.

## Output Format

A compact markdown table (Ticker, Setup Type, Price/Key Level, RVOL, Catalyst/Earnings, Primary Risk) plus setup notes and the exact filters used. Include the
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
