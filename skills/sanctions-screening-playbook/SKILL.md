---
name: sanctions-screening-playbook
description: "Decision rules for OFAC and sanctions-list screening of counterparties across trading accounts and jurisdictions, covering setup, invalidation, and position sizing. A one-page rule card, a checklist, and a list of data gaps."
domain: Compliance, Tax & Regulation
tags: compliance, playbook, sanctions-screening
---

# Sanctions Screening Playbook

Use this skill when the user asks for decision rules, a repeatable setup, or a trading plan.

## Inputs

- universe and timeframe
- available data source and cutoff
- risk budget and maximum position size

## Workflow

1. Confirm the universe, timeframe, and data cutoff for trading accounts and jurisdictions.
2. Map the current state of OFAC and sanctions-list screening of counterparties using supplied or connected data.
3. Define setup conditions, entry, add, and exit rules with explicit invalidation.
4. Size positions against the risk budget, liquidity, and correlation limits.
5. Return the rule card, a pre-trade checklist, and any unresolved data gaps.

## Output

A one-page rule card, a checklist, and a list of data gaps.

## Guardrails

- Never invent live prices, fills, or fundamentals. State the data source and cutoff.
- Separate observed data, model output, and assumptions.
- This is research and decision support, not personalized investment advice.
- Respect liquidity, position limits, and the user's stated risk budget.
