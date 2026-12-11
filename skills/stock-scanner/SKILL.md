---
name: stock-scanner
description: Screen equities by momentum, relative volume, valuation multiples, and key technical levels into a structured, risk-flagged watchlist. Use when a user asks to scan stocks, find setups, filter tickers by criteria, or build a market watchlist.
---

# Stock Scanner

Produce a disciplined, verifiable equity watchlist from the user's screening criteria without inventing live prices or unverified fundamentals.

## Workflow

1. **Clarify the scan universe and horizon**
   - Confirm market/index scope (e.g., S&P 500, NASDAQ-100, small caps, or a user-supplied ticker list).
   - Confirm timeframe (intraday, swing 1–4 weeks, or position 1–6 months).
   - If the user gives only a theme (e.g., "high-volume AI breakouts"), state the exact filter thresholds you are applying.

2. **Apply structured screening criteria**
   - **Liquidity:** Average daily dollar volume >= \$20M (unless user specifies micro-caps).
   - **Momentum / Trend:** Price vs. 50-day and 200-day moving averages, 1M/3M relative strength.
   - **Volume Confirmation:** Relative volume (RVOL >= 1.5x) on breakout or accumulation days.
   - **Valuation & Quality Guardrails:** Note forward P/E, EV/Sales, or earnings date proximity so catalysts are visible.

3. **Output format**
   Present a compact markdown table first, followed by brief setup notes:

   | Ticker | Setup Type | Price / Key Level | RVOL | Catalyst / Earnings | Primary Risk |
   | --- | --- | --- | --- | --- | --- |

   - Flag any ticker with earnings within 7 trading days.
   - Never fabricate real-time quotes; if live market data is unavailable in the current environment, state the data cutoff or ask the user to supply/connect a data source.
