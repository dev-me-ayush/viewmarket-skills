---
name: portfolio-risk-auditor
description: Audit a portfolio's position concentration, sector exposure, correlation clusters, and drawdown sensitivity with concrete rebalancing options. Use when a user shares holdings, weights, or asks to review portfolio risk.
---

# Portfolio Risk Auditor

Evaluate portfolio resilience and surface hidden concentration or correlation risks before suggesting adjustments.

## Workflow

1. **Normalize holdings**
   - Convert dollar values or share counts into percentage weights totaling 100% (including cash).
   - Group positions by asset class, sector, geography, and factor tilt (growth, value, momentum, yield).

2. **Run four core checks**
   - **Single-name concentration:** Flag any single equity > 10% or top-3 holdings > 35%.
   - **Sector / factor clustering:** Flag if > 30% sits in one sector or highly correlated beta cluster (e.g., semiconductors + mega-cap tech).
   - **Liquidity & volatility:** Identify thin positions or high-beta names that dominate portfolio variance.
   - **Stress scenario:** Estimate approximate portfolio impact under a -15% broad equity drawdown or +100 bps rate shock based on asset mix.

3. **Output format**
   - **Executive Summary:** 2–3 sentences on overall risk posture (Balanced / Concentrated / Aggressive).
   - **Exposure Breakdown Table:** Category, Weight %, Target Range, Status.
   - **Top 3 Actionable Rebalancing Options:** Specific, low-turnover adjustments with tradeoffs (tax impact, beta reduction, diversification gain).
