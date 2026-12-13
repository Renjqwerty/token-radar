# Token Radar

A pre-launch radar for DeFi protocols, built for [make.fun](https://make.fun)'s *Build the best token launch radar* bounty.

[![make.fun bounty](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Renjqwerty/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Renjqwerty/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

Every protocol here records no token yet. The radar ranks them by what a token would be worth if the record stayed as it is, and gives each one a farm plan.

## What it does

`main.ts` reads the sealed DefiLlama snapshot, scores every pre-token protocol, and writes:

- `board.json`, the ranked board: the whole watchlist plus early pre-token protocols below the floor, each row with an implied value and a farm plan;
- `data.js`, the dashboard's dataset;
- `dashboard/`, a static page with no network: the board, a detail view for every protocol, and filters by search, category, chain and TVL floor;
- `dossier.json`, the summary the judge reads, written by `vendor/makefun-board.ts`.

## The value model

```
implied = round( tvl_usd
              x base_multiple
              x (1 + clamp(change_7d, floor, cap) / 100 x growth_weight)
              x (maturity_floor + min(age_days, maturity_days) / maturity_days x maturity_range)
              x sector_multiple(category)
              x chain_multiple(chains) )
```

TVL is the base. Seven-day growth is clamped and weighted gently. Age since the protocol was first listed is the best record of how long it has run with no token. The sector sets how much of TVL a governance token typically captures, and each chain past the first adds a share. No protocol name is special-cased.

## Launch readiness

Beside the value, each row gets a readiness call, `hot`, `warm` or `cold` with a score out of 100 and the reasons behind it: this week's growth, how long the protocol has run with no token, how many chains it counts on and how large its TVL is. It answers a different question from implied value: not what a launch is worth, but how soon a farm position is worth opening. The board filters on it, and each protocol's detail view lists its reasons.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22.18 or later, standard library only. Open `out/dashboard/index.html` in a browser.

## License

MIT
