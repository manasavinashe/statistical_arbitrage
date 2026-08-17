# Statistical Arbitrage in Cryptocurrencies

**Manas Ganesh Avinashe**

Does the equity-market pairs-trading edge survive in crypto once realistic
transaction costs are charged? This repository backtests that question end to
end on 86 liquid coins over 2019–2024, out of sample, against a buy-and-hold
Bitcoin benchmark — and tests momentum and intraday seasonality as alternatives.

Developed as part of the [WallStreetQuants](https://www.thewallstreetquants.com/)
quant-research bootcamp.

## Answer

Yes for correlation-selected pairs, marginally for cointegration, and no for
momentum or seasonality. All figures below are **net of 20bps all-in costs**
(7bps commission + 13bps assumed slippage), applied as daily turnover × 20bps,
over 2019-01-01 → 2024-08-16 (2,057 out-of-sample days).

| Strategy | Ann. return | Ann. vol | Sharpe | Hit rate | Max DD | Info ratio |
|---|---|---|---|---|---|---|
| **Correlation, dynamic pairs** | 32.66% | 20.84% | **1.57** | 52.42% | −20.35% | **1.25** |
| Cointegration, dynamic pairs | 21.65% | 22.39% | 0.97 | 50.90% | −23.15% | 0.90 |
| Cointegration, static pairs (v1.0) | 20.77% | 13.82% | 1.50 | 53.12% | −16.00% | 0.63 |
| Buy-and-hold BTC (benchmark) | 43.96% | 53.55% | 0.82 | 51.36% | — | — |

- Roughly **2× the benchmark's risk-adjusted return at 39% of its volatility**.
- **Market-neutral in practice:** residual returns correlate −0.03 with BTC, so
  the return is not repackaged beta. IR is computed against a 252-day rolling
  beta to BTC.
- **Correlation beat cointegration** (Sharpe 1.57 vs 0.97) — the opposite of the
  textbook prior.
- **Not a hand-picked parameter:** Sharpe moves only 1.57 → 1.33 as the exit
  threshold sweeps 0.1 → 0.7.

### Variants tested and rejected

| Variant | Result |
|---|---|
| K-Means clustering before pair selection | Sharpe 1.57 → 0.20, IR −0.41 |
| Time-series MA-crossover momentum | Sharpe 0.53 vs benchmark 0.54 |
| Cross-sectional momentum | Sharpe −1.72, ann. return −30.66% |
| Intraday BTC seasonality (21:00 → 23:00 UTC) | Sharpe 1.42 gross, **−4.78 net** |

The seasonality result is the cleanest cost lesson here: a profitable gross
signal becomes a 6.2-Sharpe-point loser purely from round-tripping daily.

### Honest caveats

- The correlation strategy's equity curve is **flat over 2022–2024** despite
  quarterly pair updates — the edge decays in the later sample, and why is not
  investigated here.
- Signal parameters (90-day window, |z| > 1 entry) are fixed by convention, not
  walk-forward validated; only 2018 is held out as in-sample.
- Max drawdown is computed on compounded returns while the equity curves plot
  cumulative sums — the two conventions are not interchangeable.

## Method

**Universe.** Top 1,000 coins by volume from the CoinGecko Pro API
(2018-01-01 → 2024-08-16); stablecoins and wrapped tokens dropped, then coins
with <90% daily-price coverage filtered out — **86 tradeable coins** from 937
pulled. 2018 is in-sample; 2019 onward is out of sample.

**Pair selection** — two families, compared head to head over identical signal
logic so selection is the only variable:

- *Cointegration:* every 6 months, OLS-regress log prices of each pair over the
  trailing year, run an Augmented Dickey-Fuller test on the residuals, keep
  pairs with p < 0.05 and, per coin, the most negative ADF statistic. 3,655 pair
  combinations tested per rebalance (parallelised with `joblib`); ~67–80 pairs
  survive.
- *Correlation:* every 3 months, take the correlation matrix of log prices over
  the trailing 2 years and keep, per coin, the top 5 pairs with |corr| ≥ 0.9.

**Signal.** 90-day rolling hedge ratio `beta = corr × (vol_j / vol_i)`; residual
spread `eps = log p_i − (beta·log p_j + alpha)`, z-scored on a 90-day rolling
mean and std. Enter at |z| > 1, exit at |z| below a threshold swept over
{0.1, 0.2, 0.5, 0.7}. Positions are normalised daily so the book stays fully
invested and dollar-balanced, returns are lagged one day to kill look-ahead, and
turnover × 20bps is subtracted for net returns.

**Order-level backtests.** The breakout (CTB) and correlation alphas were ported
out of the notebooks into the `twsq` `Alpha` interface
(`prepare` / `rebalance` / `on_exit`), which routes market orders and writes
order and position-P&L ledgers with per-order fees. CTB: 100 orders over 444
days, Sharpe 1.59, $3,728 total PnL on $1,000-per-position sizing.

## Layout

| Path | Contents |
|---|---|
| `Data/` | CoinGecko fetcher notebook + cached daily price/volume pickle (937 coins × 2,568 rows). Paginated pull, 10-worker `ThreadPoolExecutor`, checkpoint/resume. |
| `Reversal/` | Pairs-trading research: cointegration (static and dynamic), correlation (dynamic), and the K-Means clustering variant. |
| `Momentum/` | MA-crossover momentum (daily and hourly) and the intraday seasonality study. |
| `alphas/` | `twsq` implementations of the CTB breakout and correlation alphas, with `backtest/orders.csv` and `pos_pnl.csv` ledgers. |
| `Reports/` | Exported PDF write-ups of the three headline pairs backtests. |
| `QuantStats.ipynb` | Tearsheet generation over `full_sample_ret.pkl`. |

## Stack

Python · pandas · NumPy · statsmodels (OLS, `adfuller`) · scikit-learn (KMeans) ·
yellowbrick · joblib · matplotlib / seaborn · quantstats · Jupyter ·
CoinGecko Pro REST API · `twsq` alpha framework.

## Running it

Notebooks are self-contained and run top to bottom. `Data/Price_Volume_1D Data -
CoinGecko.ipynb` needs a CoinGecko Pro API key (set `api_key` in the fetch cell);
unzip `Data/CoinGecko_px_vol_1D.pkl.zip` to skip the pull. The `alphas/` scripts
require the `twsq` package from the bootcamp.

## Disclaimer

Research code. Backtested results only — no capital was ever deployed, and
nothing here is investment advice.
