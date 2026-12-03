# TailWatch — Solana Long-Tail Token Sentinel Agent

**A 24/7 agent that watches Solana's long tail so you don't have to.**

Thousands of new Solana pools appear every day. Almost all are noise — and a
few are either genuine early momentum or outright traps. TailWatch patrols
the new-pool and trending lists around the clock, snapshots everything it
sees, detects anomalies against its own history, scores every token with
transparent rules, and publishes auditable briefs — then keeps score of
itself with a paper portfolio.

## The loop (research → monitor → decide → act)

- **Research** — pulls Solana new pools, trending pools and token data
  (price, liquidity, volume, FDV) from CoinGecko's onchain APIs.
- **Monitor** — maintains a watchlist in SQLite; every pass snapshots each
  token and diffs it against the previous snapshot (volume surges, liquidity
  drains, price breaks).
- **Decide** — a transparent rule engine produces two separate scores,
  *opportunity* and *risk*, and every point is explained by a named rule with
  its data point attached. No black box: if the agent can't cite evidence,
  it doesn't get to have an opinion.
- **Act** — fires alerts with human-readable briefs, maintains a paper
  portfolio to prove (or disprove) its own judgement in public, and attaches
  a Jupiter swap link to each brief for humans who want to act — link only;
  TailWatch never holds keys and never touches real funds.

## Status

Milestone 1 (2026-12-02): project skeleton, keyless CoinGecko /
GeckoTerminal adapter (an Analyst API key can be dropped into `.env` later
with no code changes), SQLite store, scoring engine v1.1 (crash damping),
one full agent pass, brief renderer. See `sample_output.md` for a real run.

Milestone 2 (2026-12-03, in progress): paper-trading engine + scheduler
are live and verified — `tailwatch/paper.py` (entry on qualifying alerts,
exits on take-profit +50% / stop-loss −25% / risk ≥ 80 / 72h time stop;
$10,000 virtual capital, $100 stakes, max 10 positions) and `run_daemon.py`
(passes every 15 min by default, survives data-source failures). Tests in
`tests/test_paper.py` all pass on constructed data, and a live verification
pass (2026-12-03) scored 39 tokens, fired 8 alerts and opened the first 5
paper positions. Paper trading only — nothing here moves real funds.

Next: public dashboard — live since 2026-12-03 evening (a day ahead of plan):
`python3 render_dashboard.py` writes `dashboard/index.html` + `data.json`
from the SQLite store (portfolio mark-to-market, leaderboard, alert stream,
trade history; "Data by CoinGecko API" on every page); `run_daemon.py`
regenerates it after every pass, best-effort so a render failure can never
break the sentinel loop. Serve it with any static host, e.g.
`python3 -m http.server` inside `dashboard/`.

## Quick start

```bash
cp .env.example .env        # keyless mode works out of the box
python3 run_once.py         # one pass; writes sample_output.md
```

## Layout

```
tailwatch/
  config.py     settings + .env loading (secrets live here, nowhere else)
  coingecko.py  CoinGecko / GeckoTerminal adapter (normalized pool records)
  store.py      SQLite schema: tokens, snapshots, alerts, paper_trades
  scoring.py    transparent rule scoring (opportunity vs risk, documented)
  agent.py      one pass of the research→monitor→decide→act loop
  brief.py      alert → human-readable brief with evidence + Jupiter link
run_once.py     entry point
```

## Data attribution

Data by Coingecko API

## Notes

- Public API etiquette: requests are serialized with spacing; pool counts
  per pass are modest.
- Paper trading only. Nothing in this project can move real funds.
