# ViewMarket Agent Skills

Official, portable agent skills for **ViewMarket** — designed to work across local coding agents (Claude Code, Cursor, Codex, Antigravity), terminal agents, and web-based AI chats (ChatGPT, Claude.ai).

This repository contains **145 comprehensive skills** across **20 trading domains** (fewer than 10 per domain). Every skill is a complete workflow at `skills/<slug>/SKILL.md`, registered in `skills.json` at the repo root.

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
| Backtesting & Strategy Validation | 8 |
| Compliance, Tax & Operations | 7 |
| Crypto & Digital Assets | 9 |
| Data, Brokerage & Account Operations | 8 |
| Equities & Screening | 8 |
| Event-Driven Trading | 7 |
| Execution & Market Microstructure | 7 |
| Fundamental Research | 8 |
| Futures & Commodities | 7 |
| FX & Rates | 7 |
| Macro & Market Regimes | 7 |
| News, Sentiment & Alternative Data | 7 |
| Options & Derivatives | 8 |
| Portfolio Construction & Risk | 8 |
| Prediction Markets | 4 |
| Quant Research & Factor Investing | 8 |
| Technical Analysis | 8 |
| Trading Psychology & Performance | 6 |
| Valuation & Modeling | 7 |
| Wealth & Personal Finance | 6 |

The full list of slugs, descriptions, and tags is in `skills.json`.

## Adding or Updating Skills

1. Add a new folder under `skills/<slug>/SKILL.md` with YAML frontmatter (`name`, `description`).
2. Register the skill in `skills.json` at the repo root.
3. Push to `main` — the ViewMarket dashboard Skills tab automatically syncs from this repository.

## Attribution

Each curated skill consolidates research findings from public upstream repositories (see `ATTRIBUTION.md`). Bodies in this repository are original consolidated workflows.
