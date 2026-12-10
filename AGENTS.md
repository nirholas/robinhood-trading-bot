# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Automated Robinhood Crypto trading bot: rule-based entries on new pair launches (holders, dev buy, liquidity, momentum) plus copy trading that mirrors tracked wallets. Web dashboard, CLI, optional Telegram. Paper mode by default.

- Source: https://github.com/nirholas/robinhood-trading-bot
- Primary language: JavaScript
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `bin/rhbot.js`: the `rhbot` CLI (start, status, wallets, rules, trades, signals, pause, resume, keygen).
- `src/bot.js`: orchestrator that owns the store, chain client, market, trader, scanner, copy tracker, risk manager, web server and Telegram bridge.
- `src/chain/`: `hood.js` (Robinhood Chain client on `hoodchain` and `viem`), `market.js` (prices, metadata), `trader.js` (paper and live execution).
- `src/signals/`: `newpairs.js` (NOXA and Odyssey launch scanner and enrichment), `rules.js` (declarative rule engine).
- `src/copytrade/`: `tracker.js` (wallet swap detection) and `mirror.js` (sizing and mirroring).
- `src/risk.js`: entry caps and exit monitor. `src/store.js`: SQLite via `node:sqlite`. `src/config.js`: env and `data/config.json`.
- `src/web/`: dashboard server and `public/index.html`. `src/telegram.js`: alerts and commands.
- `plugins/rhbot/` and `.claude-plugin/`: Claude Code plugin that runs the bot in paper mode.
- `test/`: `node --test` suites for risk gates, rule engine and swap classification.

Plain ES modules, no build step. Node.js `^22.20.0 || >=24.5.0` (see `engines`).

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| run the bot (paper mode) | `npm start` or `npx rhbot start` |
| test | `npm test` |

`test/tracker.test.js` imports `hoodchain`, so run `npm install` before `npm test`.

## Rules for changes

- Paper mode must stay the default. Live trading requires `MODE=live`, `LIVE_TRADING=1` and `ROBINHOOD_CHAIN_PRIVATE_KEY` together (`src/chain/trader.js`, `src/chain/hood.js`). Do not weaken that gate, and never attach a signer when live mode is off.
- Risk caps in `src/risk.js` apply to every buy from rules, copy trading and manual orders. New entry paths must go through `Risk.checkBuy`.
- A rule condition on a field the enrichment could not populate must fail closed.
- Never run live trades from tests or scripts, and never put a private key in the repo, a test or a log line.
- Add a test beside the code you change, and update the README when commands, env vars or config fields change.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-trading-bot/issues
- Questions and ideas: https://github.com/nirholas/robinhood-trading-bot/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-trading-bot/security/advisories/new, never in a public issue.
