# Statistical Arbitrage in Cryptocurrencies

**One-liner:** A backtesting study that hunts for mean-reverting pairs among 86
liquid cryptocurrencies and trades the spread between them, plus momentum and
intraday-seasonality strategies tested as alternatives.
**Context:** WallStreetQuants quant-research bootcamp project
**Dates:** [NEEDS CONFIRMATION: start – end months]
**Role:** Solo — Manas confirmed (2026-08-16) he built this himself during the bootcamp.
**Status:** Research backtest. Two strategies (CTB breakout, Correlation pairs)
were additionally wired into the `twsq` live-alpha framework and run through its
paper backtest engine; `run_live` is called for CTB in `alphas/long-ctb.py` but
there is no evidence in the repo of capital ever being deployed.
**Repo / link:** `/Users/manas/Downloads/Statistical-Arbitrage-in-Cryptocurrencies-main`

## Attribution — resolved

Manas confirmed on 2026-08-16: "i did it, in bootcamp, my own project." The
project was built by him during the WallStreetQuants bootcamp. Note for
interview prep only: cell outputs in `QuantStats.ipynb` carry a bootcamp
instructor/teammate path (`/Users/tungyuenlok/anaconda3/...`), so that one
tearsheet notebook was executed elsewhere — the strategy research, backtests
and results in `Reversal/`, `Momentum/`, `Data/` and `alphas/` are Manas's.

## Manas's angle
[NOT YET GIVEN in his own words — ask what he wants the recruiter to take away.
Working assumption used for the Finance resume: the project is about proving a
market-neutral edge survives realistic transaction costs, and about the
discipline of killing strategies that don't.]

## Problem
Pairs trading is a standard statistical-arbitrage strategy in equities, but the
crypto market is young, retail-dominated and largely un-arbitraged, so it is an
open question whether the same mean-reversion edge exists there and whether it
survives crypto's transaction costs (~7bps commission plus assumed 13bps
slippage = 20bps all-in per market order). The project tests that end to end,
out of sample, against a buy-and-hold Bitcoin benchmark.

## Approach
Universe: top 1,000 coins by volume pulled from the CoinGecko Pro API
(2018-01-01 to 2024-08-16), stablecoins and wrapped tokens dropped, then coins
with <90% daily-price coverage filtered out, leaving **86 tradeable coins**.
2018 is held back as in-sample; 2019-01-01 onward (2,057 days) is out-of-sample.

Two pair-selection families were built and compared head to head:
- **Cointegration:** every 6 months, OLS-regress log prices of each pair over the
  trailing year, run an Augmented Dickey-Fuller test on the residuals, keep pairs
  with p < 0.05 and, per coin, the most negative ADF test statistic. 3,655 pair
  combinations are tested per rebalance (parallelised with `joblib`), ~67–80
  pairs survive each period.
- **Correlation:** every 3 months, take the correlation matrix of log prices over
  the trailing 2 years and keep, per coin, the top 5 pairs with |corr| ≥ 0.9.

Signal is identical for both so the comparison is clean: a 90-day rolling
hedge ratio beta = corr × (vol_j / vol_i), residual spread
eps = log p_i − (beta·log p_j + alpha), z-scored on a 90-day rolling mean and
std. Enter at |z| > 1 (short i / long beta·j, or the reverse), exit at |z| below
a threshold swept over {0.1, 0.2, 0.5, 0.7}. Positions are normalised each day
so the book is fully invested and dollar-balanced, returns are lagged one day to
avoid look-ahead, and turnover × 20bps is subtracted to get net returns.

Rejected variants, all tested and measured (see Results):
- **K-Means clustering before pair selection** (k = 4, elbow/silhouette/
  Calinski-Harabasz examined) — intended to make pairs more economically similar.
- **Static pair selection** (pairs picked once on the in-sample window and never
  updated) versus the dynamic re-selection above.
- **Time-series and cross-sectional momentum** on moving-average crossovers, with
  a Sharpe heatmap over short windows 1–52 and long windows 100–265.
- **Intraday seasonality** — buy BTC at 21:00 UTC, exit 23:00 UTC.

## Stack
Python, pandas, NumPy, statsmodels (OLS, `adfuller`), scikit-learn (KMeans),
yellowbrick (KElbowVisualizer), joblib (parallel ADF), matplotlib/seaborn,
quantstats (tearsheets), Jupyter. CoinGecko Pro REST API with a
ThreadPoolExecutor (10 workers) fetcher and checkpoint/resume to disk. `twsq`
alpha framework for the order-level backtests in `alphas/`.

## Scale
- Data volume: 937 coins × 2,568 daily price+volume rows pulled (12 MB pickle);
  86 coins retained after the 90%-coverage filter.
- Temporal: 2018-01-01 → 2024-08-16; 1 year in-sample, 2,057 out-of-sample days
  (~5.6 years). Daily bars for pairs/momentum; hourly bars for seasonality.
- Search: 3,655 pair combinations ADF-tested per semi-annual rebalance ×
  12 rebalances × 4 exit thresholds ≈ 175k cointegration tests per full sweep;
  correlation variant re-selects quarterly (23 updates).
- Parameter sweeps: 4 exit thresholds; momentum grid of 18 short × 17 long
  windows = 306 parameter combinations per momentum variant.
- Order-level backtests: 100 CTB orders over 444 days (5 coins, 2023-07 →),
  136 Correlation orders over 256 days (10 coins, 2024-01 →).
- Team: bootcamp cohort project, size unknown. [NEEDS NUMBER: team size]

## Results (net of 20bps costs, out-of-sample, vs buy-and-hold BTC)

Headline comparison, 2019-01-01 → 2024-08-16:

| Strategy | Ann. return | Ann. vol | Sharpe | Hit rate | Max DD | Max DD duration | Holding period | Info ratio |
|---|---|---|---|---|---|---|---|---|
| **Correlation, dynamic pairs** | 32.66% | 20.84% | **1.57** | 52.42% | −20.35% | 271 d | 8.79 d | **1.25** |
| Cointegration, dynamic pairs | 21.65% | 22.39% | 0.97 | 50.90% | −23.15% | 236 d | 20.23 d | 0.90 |
| Cointegration, static pairs (v1.0) | 20.77% | 13.82% | 1.50 | 53.12% | −16.00% | 128 d | 19.92 d | 0.63 |
| Buy-and-hold BTC (benchmark) | 43.96% | 53.55% | 0.82 | 51.36% | — | 824 d | — | — |

- **Sharpe 1.57 vs 0.82** for buy-and-hold BTC — the strategy earns ~2× the
  risk-adjusted return of the benchmark at 39% of its volatility (20.8% vs 53.6%).
- **Correlation beat cointegration on Sharpe 1.57 vs 0.97** and IR 1.25 vs 0.90,
  the opposite of the textbook prior — the cointegration notebook's own
  conclusion is that "cointegration did not perform as well as expected".
- **Market-neutral in practice:** correlation of the strategy's residual returns
  with BTC is −0.03 (cointegration variant), i.e. the return is not repackaged
  beta. IR 1.25 is computed against a 252-day rolling beta to BTC.
- **Max drawdown −20.35% vs Bitcoin's 824-day drawdown duration** (strategy's
  worst drawdown lasted 271 days).
- **K-Means clustering before pair selection was rejected:** Sharpe collapsed to
  0.20 and information ratio went negative at −0.41 over 2022-2024, with a
  557-day max drawdown duration — clustering removed more good pairs than bad.
- **Momentum was rejected on evidence:** time-series MA-crossover momentum scored
  Sharpe 0.53 against buy-and-hold BTC's 0.54 over the same window — no edge for
  the turnover — and cross-sectional momentum was outright negative at Sharpe
  −1.72 (annualised return −30.66%).
- **Intraday seasonality was killed by costs, not by signal:** buying BTC at
  21:00–22:00 UTC and exiting at 23:00 returned 22.48% cumulative at Sharpe 1.42
  gross over 2020-2024, but Sharpe fell to **−4.78** net of transaction costs
  because the strategy round-trips every day.
- **Exit-threshold sensitivity:** correlation-variant Sharpe moves only 1.57 →
  1.33 across thresholds 0.1 → 0.7 (cointegration 0.95 → 0.97), so the result is
  not a single hand-picked parameter.
- **Order-level CTB breakout alpha** (28-day high entry / 7-day low exit, 5 coins
  from 2023-07): Sharpe 1.59, total PnL $3,728 on $1,000-per-position sizing,
  max drawdown −$833 lasting 186 days.

## Money angle
- All P&L figures are net of an explicit 20bps all-in cost assumption (7bps
  commission + 13bps assumed slippage), applied as turnover × 20bps daily.
- Average daily turnover 22.8% (correlation variant) versus 9.9% (cointegration)
  — the correlation strategy trades 2.3× as much for its higher Sharpe, and its
  cost drag is the dominant term separating gross from net.
- The seasonality result is the cleanest cost lesson in the project: a Sharpe-1.42
  gross signal becomes Sharpe −4.78 net, a 6.2-point swing purely from execution.
- Order-level backtests carry per-order fees explicitly (e.g. $2.60 on a $1,001
  ETH/USDT market order ≈ 26bps).
- No AUM, capital allocation, or realised P&L in live capital exists.
  [NEEDS NUMBER: notional capital assumed for the pairs book, if any]

## Geospatial angle
Not applicable.

## Deployment angle
- Data pipeline: paginated CoinGecko Pro fetch of the top 1,000 coins,
  10-worker ThreadPoolExecutor, checkpoint file so an interrupted pull resumes
  without re-fetching, periodic incremental save every 50 coins.
- Two strategies were ported out of notebooks into the `twsq` `Alpha` class
  interface (`prepare` / `rebalance` / `on_exit`), which routes market orders and
  produces order and position-P&L ledgers — `alphas/CTB/backtest/orders.csv`
  (100 orders) and `alphas/Correlation/backtest/orders.csv` (136 orders).
- `CTB.run_live(...)` is invoked in `alphas/long-ctb.py`; the correlation
  equivalent is present but commented out. [NEEDS CONFIRMATION: was anything
  ever run live / on paper against a real exchange feed?]

## Analysis angle
- The central question: does the equity-market pairs-trading edge survive in
  crypto after realistic costs? Answer: yes for correlation-selected pairs
  (Sharpe 1.57, IR 1.25), marginally for cointegration (0.97), and no for
  momentum or intraday seasonality.
- Statistics used: OLS on log prices, Augmented Dickey-Fuller stationarity
  testing at p < 0.05, rolling 90-day correlation/covariance/volatility, z-scores
  on rolling spread mean and std, t-statistics on hourly returns grouped by hour
  and weekday, rolling 252-day beta and residual-return information ratio,
  K-Means with elbow / silhouette / Calinski-Harabasz diagnostics.
- Design choices that materially changed the answer, each measured:
  re-selecting pairs quarterly rather than semi-annually or once; taking the top
  3–5 pairs per coin rather than the single best; correlation over cointegration.
- Honest negative result recorded in the notebook itself: the correlation
  strategy's equity curve is flat over 2022-2024 despite frequent pair updates —
  the edge decays in the later sample.

## Gaps
- **Attribution.** Which notebooks, strategies and analyses did Manas personally
  write? Which were teammates'? What was his specific role in the cohort?
- **Dates.** When did the bootcamp run, and over what months was this built?
- **Team size** and how work was divided.
- Whether any strategy was ever run live or on paper against a live feed.
- Why the correlation strategy's returns flatten after 2022 — is it decay of the
  edge, universe drift, or the 2-year correlation lookback going stale? Not
  investigated in the repo.
- The 2018 in-sample period is only one year for a 6-year test; no walk-forward
  validation of the *signal* parameters (90-day window, |z| > 1 entry) — these
  are fixed by convention, not fitted or validated.
- Max-drawdown numbers use a compounded-return drawdown while the equity curves
  plot cumulative sums; the two are not the same and the reported −20.35% should
  be re-derived on one convention before being quoted in an interview.

## Canonical pointers

1. Tested whether the equity-market pairs-trading edge survives in crypto after
   realistic costs, ingesting 937 CoinGecko coins over 2018-2024 via a
   checkpointed 10-worker threaded fetch and filtering to 86 with ≥90% daily
   price coverage.
2. Built two competing pair-selection engines over identical signal logic —
   joblib-parallelised ADF cointegration screening of 3,655 pair combinations
   per semi-annual rebalance at p<0.05, and quarterly correlation screening at
   |corr|≥0.9 — so the selection method was the only variable.
3. Traded a 90-day rolling-beta log-price spread, entering at |z|>1 and exiting
   on a threshold swept over 0.1 to 0.7, with daily normalisation to a
   dollar-balanced fully invested book and a one-day return lag to kill
   look-ahead.
4. Found correlation-selected pairs beat cointegration-selected over 2,057
   out-of-sample days on Sharpe 1.57 vs 0.97 and information ratio 1.25 vs 0.90,
   inverting the textbook prior that cointegration is the sounder screen.
5. Delivered net-of-cost Sharpe 1.57 against buy-and-hold Bitcoin's 0.82, at
   20.8% annualised volatility versus Bitcoin's 53.6%, with residual returns
   correlated -0.03 to BTC.
6. Rejected a K-Means pre-clustering step after it cut Sharpe from 1.57 to 0.20
   and turned information ratio negative at -0.41, and rejected momentum after
   TS crossovers scored Sharpe 0.53 against the benchmark's 0.54 and XS
   momentum scored -1.72.
7. Showed an intraday BTC seasonality signal worth Sharpe 1.42 gross collapses
   to -4.78 net once 20bps per round trip is charged, the same 7bps commission
   plus 13bps slippage assumption priced into every headline result.
8. Ported the breakout and correlation alphas out of notebooks into the twsq
   Alpha framework, producing order-level backtests of 100 and 136 filled market
   orders with per-order fees and daily position P&L ledgers.
