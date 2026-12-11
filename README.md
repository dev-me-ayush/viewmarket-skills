# ViewMarket Agent Skills

Official, portable agent skills for **ViewMarket** — designed to work across local coding agents (Claude Code, Cursor, Codex, Antigravity), terminal agents, and web-based AI chats (ChatGPT, Claude.ai).

This repository contains **1569 skills** across **24 trading domains**. Every skill lives at `skills/<slug>/SKILL.md` and is registered in `skills.json` at the repo root.

## Quick Install (CLI / Coding Agents)

Install a specific skill using the `skills` CLI:

```bash
npx skills add dev-me-ayush/viewmarket-skills --skill stock-scanner
```

Replace `stock-scanner` with any slug from `skills.json`.

## Direct Download (Terminal)

```bash
mkdir -p .agents/skills/stock-scanner && curl -fsSL https://raw.githubusercontent.com/dev-me-ayush/viewmarket-skills/main/skills/stock-scanner/SKILL.md -o .agents/skills/stock-scanner/SKILL.md
```

## Skills by Domain

| Domain | Skills |
| --- | ---: |
| Crypto & Digital Assets | 223 |
| Valuation & Modeling | 149 |
| Equities & Screening | 139 |
| Brokerage & Order Management | 80 |
| Fundamental Research | 77 |
| Technical Analysis | 72 |
| Execution & Market Microstructure | 70 |
| Quant Research & Validation | 64 |
| Event-Driven & Earnings Trading | 63 |
| Backtesting & Strategy Validation | 55 |
| Wealth, Retirement & Personal Finance | 51 |
| Compliance, Tax & Regulation | 50 |
| Derivatives & Options | 50 |
| Futures & Commodities | 50 |
| FX & Rates | 50 |
| Macro & Regime Analysis | 50 |
| Market Data & Integrations | 50 |
| News, Sentiment & Alternative Data | 50 |
| Portfolio Construction & Risk | 50 |
| Quant Research & Factor Investing | 50 |
| Trading Psychology & Journaling | 50 |
| Trading Decisions | 19 |
| Prediction Markets | 6 |
| Portfolio & Risk | 1 |

The full list of slugs, descriptions, and tags is in `skills.json`.

## Adding or Updating Skills

1. Add a new folder under `skills/<slug>/SKILL.md` with YAML frontmatter (`name`, `description`).
2. Register the skill in `skills.json` at the repo root.
3. Push to `main` — the ViewMarket dashboard Skills tab automatically syncs from this repository.

## Attribution

566 skills in this repository were imported from public upstream repositories listed in `ATTRIBUTION.md`. The remaining skills are original to ViewMarket or pre-existing page skills.
