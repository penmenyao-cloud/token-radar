# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/penmenyao-cloud/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/penmenyao-cloud/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a frozen snapshot of 758 DeFi protocols and ranks every one that records no token and is not an exchange, a bridge, a versioned pool, a named wrapped or staked product, or an exchange's product — 227 protocols, the whole 40-protocol watchlist included — by an implied value calibrated on the market itself. The dashboard is filterable and sortable, shows a factor-by-factor breakdown for every protocol including its calibration source, and gives each a seven-step farm plan with chain-aware gas bands, time windows, and a concrete exit condition. Protocols whose token already trades are shown apart, with their market cap, never ranked by implied value — but their market caps are what calibrate every row.

## The model

The value is a regression the program fits from the snapshot's own live-token protocols (market cap above zero, locked value above zero) at runtime: it regresses log(market cap / TVL) on centred log TVL, then takes each category's mean residual from that fit, shrunk toward zero by the category's live sample. On this snapshot: 128 live-token protocols, fitted intercept −1.496 log ratio at the centre log TVL 17.71, fitted slope −0.478 — the ratio falls as protocols get bigger, so a flat median-ratio anchor overprices big protocols and underprices small ones. The anchor keeps only half the fitted slope (the full slope wins on absolute error but costs a little ordering accuracy), and the category effect is shrunk with k = 20 (a category with 15 live protocols earns 43% weight; with 1, under 5%). The 20 rows in categories with no live-token protocol at all get no category effect, and the row says so. Out-of-sample 5-fold cross-validation, 5 seeds: RMSE 2.16 and Spearman 0.42, against 2.32 and 0.41 for the previous median-ratio model with its multipliers.

```
implied = round(TVL × anchor)
anchor  = exp(intercept + 0.5 × slope × (log(TVL) − centre) + category effect)
```

There is no growth multiplier and no maturity multiplier: both were in the previous model and both were validated out — dropping them improved out-of-sample RMSE and ranking, the growth multiplier is anti-correlated with the ratio (a TVL spike mechanically depresses market cap / TVL), and the fitted age and seven-day-change coefficients were insignificant. Age still sets the farm plan's hold, and the seven-day change is still shown on the board; neither prices a row. Chain breadth is not a factor either: its fitted coefficient was insignificant and it cost ordering accuracy. No protocol name is special-cased, and no fitted number is hand-written: the program fits the regression from the snapshot at runtime, so the same program on a different snapshot prices its rows off that snapshot's own market. The dashboard recomputes every row from the same formula and checks the number the board carries.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

This writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` into `out/`. Running it twice writes the same bytes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=85aycs8w&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
