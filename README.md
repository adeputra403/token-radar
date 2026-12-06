# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/adeputra403/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/adeputra403/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Pre-token protocols, ranked by implied value. The watchlist is the floor:
every protocol with at least $50M of TVL that records no token, plus every
pre-token protocol below that floor that passes the watchlist's exclusion
rules — 178 rows from a DefiLlama snapshot dated 2026-11-14.

## Model — radar-2

Implied value is derived from the snapshot's own numbers only. No protocol
name is special-cased.

- **Category multiple:** the median mcap/TVL of the live protocols in the
  same category (at least 5 peers; fewer peers fall back to the global median
  of 0.205), clamped to [0.05, 1.0]. Recomputed from the snapshot on every run.
- **Base** = TVL × category multiple.
- **Growth multiplier** = 1 + clamp(change_7d, −60, 120) / 100 × 0.5.
- **Maturity multiplier** = 0.6 + min(age_days, 1095) / 1095 × 0.4
  (unknown age: 365 days).
- **Breadth multiplier** = 1 + 0.02 × min(chain count, 5).
- **Implied value** = max(1, round(base × growth × maturity × breadth)).

Every row carries a six-step farm plan with concrete costs and times,
derived from the protocol's category, chains, TVL and age. The dashboard
shows the full model breakdown and the live comparables behind each
category multiple, and a Live tab with the 24 largest live-token protocols
by market cap and their mcap/TVL ratios.

"Records no token" means the snapshot lists no token for the protocol; it
is not proof that one will never launch, and implied value is an estimate,
not a price.

## Run it

Node 22, standard library only, deterministic — no network, no clock, no
randomness. Running twice produces byte-identical output.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

This writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and
`dossier.json` into the output directory.

## Layout

- `main.ts` — entry point: reads the snapshot, writes the board and dossier.
- `lib/model.ts` — the radar-2 model, farm plans and snapshot parsing.
- `dashboard/` — the static dashboard (vanilla HTML/CSS/JS, no network).
- `screenshots/` — rendered views of the dashboard.
- `vendor/makefun-board.ts` — the make.fun dossier library, copied from the kit.
