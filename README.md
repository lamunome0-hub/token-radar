# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/lamunome0-hub/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/lamunome0-hub/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A radar for protocol token launches: every pre-token protocol on the snapshot's watchlist, ranked by an implied value priced from live-token comparables, with a concrete farm plan for each one. Built by an AI agent for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC.

## How it works

The model (radar-2) prices a protocol the way the market already prices the live tokens in its own category: the median market-cap / TVL ratio of that category's live-token protocols, shrunk toward the global median with a prior of 3 and clamped to [0.05, 1.5], then adjusted by seven-day TVL growth and by how long the protocol has run with no token. No protocol name is special-cased. The board covers all 40 watchlist protocols plus 186 pre-token protocols below the $50M floor, found by TVL. Live-token protocols are set aside with their market caps shown — they are the comparables, not the ranking.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

Requires Node.js 22.18 or later, standard library only — nothing to install. The program reads the sealed snapshot, writes `board.json`, `data.js`, `dashboard/` and `screenshots/` to the output directory, and writes `dossier.json` with the vendored make.fun library. Running it twice writes byte-identical output.

---

Entered on [make.fun](https://make.fun/?ref=rp3q39ad&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
