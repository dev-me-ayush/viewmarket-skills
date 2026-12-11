---
name: chart-pattern-reliability-playbook
description: "Decision rules for completion rates for flags, wedges, and head-and-shoulders patterns across liquid single-name and index charts, covering setup, invalidation, and position sizing. A one-page rule card, a checklist, and a list of data gaps."
domain: Technical Analysis
tags: technical, playbook, chart-pattern-reliability
---

# Chart Pattern Reliability Playbook

Use this skill when the user asks for decision rules, a repeatable setup, or a trading plan.

## Inputs

- universe and timeframe
- available data source and cutoff
- risk budget and maximum position size

## Workflow

1. Confirm the universe, timeframe, and data cutoff for liquid single-name and index charts.
2. Map the current state of completion rates for flags, wedges, and head-and-shoulders patterns using supplied or connected data.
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
