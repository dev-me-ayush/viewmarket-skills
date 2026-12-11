# ViewMarket Agent Skills

Official, portable agent skills for **ViewMarket** — designed to work across local coding agents (Claude Code, Cursor, Codex, Antigravity), terminal agents, and web-based AI chats (ChatGPT, Claude.ai).

## Quick Install (CLI / Coding Agents)

Install all skills or pick a specific skill using the `skills` CLI:

```bash
npx skills add dev-me-ayush/viewmarket-skills
```

Install a single skill (for example, `stock-scanner`):

```bash
npx skills add dev-me-ayush/viewmarket-skills --skill stock-scanner
```

## Direct Download (Terminal)

```bash
mkdir -p .agents/skills/stock-scanner && curl -fsSL https://raw.githubusercontent.com/dev-me-ayush/viewmarket-skills/main/skills/stock-scanner/SKILL.md -o .agents/skills/stock-scanner/SKILL.md
```

## Available Skills

| Skill | Domain | Description |
| --- | --- | --- |
| `stock-scanner` | Equities & Screening | Screens equities by momentum, volume surge, valuation, and technical levels into a structured watchlist. |
| `portfolio-risk-auditor` | Portfolio & Risk | Audits portfolio concentration, sector exposure, correlation, and drawdown sensitivity with rebalancing notes. |
| `earnings-brief-analyst` | Fundamental Research | Distills quarterly earnings releases, guidance deltas, and margin trends into a concise decision brief. |

## Adding or Updating Skills

1. Add a new folder under `skills/<slug>/SKILL.md` with YAML frontmatter (`name`, `description`).
2. Register the skill in `skills.json` at the repo root.
3. Push to `main` — the ViewMarket dashboard Skills tab automatically syncs from this repository.
