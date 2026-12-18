# RESULTS: TIPS Real Yields & Market Inflation Breakevens Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-02 to 2026-12-16** (739 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **860**
- Holiday / all-missing rows dropped: **38**
- Partial rows after common end date dropped: **1**
- Single-series gap values forward-filled: **0**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **739**

## Period summary (2024-01-02 to 2026-12-16)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| 10-Year TIPS Real Yield (`DFII10`) | 1.72% | 2.81% | +1.09 pp | 1.53% (2024-09-17) | 2.95% (2026-10-05) | 43 | Uptrend |
| 5-Year TIPS Real Yield (`DFII5`) | 1.72% | 2.66% | +0.94 pp | 1.11% (2026-02-27) | 2.77% (2026-12-03) | 40 | Uptrend |
| 10-Year Breakeven Inflation (`T10YIE`) | 2.16% | 2.09% | -0.07 pp | 2.02% (2024-09-10) | 2.50% (2026-05-04) | 49 | Downtrend |
| 5-Year Breakeven Inflation (`T5YIE`) | 2.12% | 2.07% | -0.05 pp | 1.86% (2024-09-06) | 2.72% (2026-05-04) | 56 | Downtrend |
| 5Y5Y Forward Inflation Rate (`T5YIFR`) | 2.20% | 2.11% | -0.09 pp | 2.02% (2025-04-04) | 2.46% (2024-07-19) | 42 | Downtrend |
| 10-Year Nominal Treasury (`DGS10`) | 3.88% | 4.90% | +1.02 pp | 3.63% (2024-09-16) | 5.31% (2026-10-05) | 44 | Downtrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| 10-Year TIPS Real Yield | 2024 | 250 | 1.72% | 2.24% | +0.52 pp | 16 | 14 | 2 |
| 10-Year TIPS Real Yield | 2025 | 249 | 2.24% | 1.93% | -0.31 pp | 12 | 7 | 5 |
| 10-Year TIPS Real Yield | 2026 | 240 | 1.93% | 2.81% | +0.88 pp | 15 | 10 | 5 |
| 5-Year TIPS Real Yield | 2024 | 250 | 1.72% | 2.00% | +0.28 pp | 12 | 8 | 4 |
| 5-Year TIPS Real Yield | 2025 | 249 | 2.00% | 1.47% | -0.53 pp | 13 | 6 | 7 |
| 5-Year TIPS Real Yield | 2026 | 240 | 1.47% | 2.66% | +1.19 pp | 15 | 13 | 2 |
| 10-Year Breakeven Inflation | 2024 | 250 | 2.16% | 2.34% | +0.18 pp | 20 | 11 | 9 |
| 10-Year Breakeven Inflation | 2025 | 249 | 2.34% | 2.25% | -0.09 pp | 13 | 5 | 8 |
| 10-Year Breakeven Inflation | 2026 | 240 | 2.25% | 2.09% | -0.16 pp | 16 | 4 | 12 |
| 5-Year Breakeven Inflation | 2024 | 250 | 2.12% | 2.38% | +0.26 pp | 15 | 8 | 7 |
| 5-Year Breakeven Inflation | 2025 | 249 | 2.38% | 2.26% | -0.12 pp | 18 | 8 | 10 |
| 5-Year Breakeven Inflation | 2026 | 240 | 2.26% | 2.07% | -0.19 pp | 23 | 10 | 13 |
| 5Y5Y Forward Inflation Rate | 2024 | 250 | 2.20% | 2.30% | +0.10 pp | 18 | 8 | 10 |
| 5Y5Y Forward Inflation Rate | 2025 | 249 | 2.30% | 2.24% | -0.06 pp | 10 | 4 | 6 |
| 5Y5Y Forward Inflation Rate | 2026 | 240 | 2.24% | 2.11% | -0.13 pp | 14 | 5 | 9 |
| 10-Year Nominal Treasury | 2024 | 250 | 3.88% | 4.58% | +0.70 pp | 19 | 13 | 6 |
| 10-Year Nominal Treasury | 2025 | 249 | 4.58% | 4.18% | -0.40 pp | 10 | 4 | 6 |
| 10-Year Nominal Treasury | 2026 | 240 | 4.18% | 4.90% | +0.72 pp | 15 | 8 | 7 |

## Regime analysis (10Y Breakeven Inflation terciles)

Tercile cut points computed from `T10YIE` over the analysis window: Low <= **2.28**, Medium, High > **2.34**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| 10-Year TIPS Real Yield | Low | 265 | 2.04% | +0.00 pp | +0.03 pp | 14 | 5.3% |
| 10-Year TIPS Real Yield | Medium | 244 | 2.05% | +0.00 pp | +0.03 pp | 15 | 6.2% |
| 10-Year TIPS Real Yield | High | 230 | 2.08% | +0.00 pp | +0.03 pp | 14 | 6.1% |
| 5-Year TIPS Real Yield | Low | 265 | 1.80% | +0.00 pp | +0.04 pp | 11 | 4.2% |
| 5-Year TIPS Real Yield | Medium | 244 | 1.76% | +0.00 pp | +0.04 pp | 12 | 4.9% |
| 5-Year TIPS Real Yield | High | 230 | 1.69% | +0.00 pp | +0.03 pp | 17 | 7.4% |
| 10-Year Breakeven Inflation | Low | 265 | 2.22% | -0.00 pp | +0.02 pp | 20 | 7.5% |
| 10-Year Breakeven Inflation | Medium | 244 | 2.32% | -0.00 pp | +0.02 pp | 16 | 6.6% |
| 10-Year Breakeven Inflation | High | 230 | 2.39% | +0.00 pp | +0.02 pp | 13 | 5.7% |
| 5-Year Breakeven Inflation | Low | 265 | 2.21% | -0.00 pp | +0.02 pp | 19 | 7.2% |
| 5-Year Breakeven Inflation | Medium | 244 | 2.38% | +0.00 pp | +0.02 pp | 19 | 7.8% |
| 5-Year Breakeven Inflation | High | 230 | 2.50% | +0.00 pp | +0.02 pp | 18 | 7.8% |
| 5Y5Y Forward Inflation Rate | Low | 265 | 2.22% | -0.00 pp | +0.02 pp | 18 | 6.8% |
| 5Y5Y Forward Inflation Rate | Medium | 244 | 2.26% | -0.00 pp | +0.02 pp | 13 | 5.3% |
| 5Y5Y Forward Inflation Rate | High | 230 | 2.28% | +0.00 pp | +0.02 pp | 11 | 4.8% |
| 10-Year Nominal Treasury | Low | 265 | 4.25% | -0.00 pp | +0.04 pp | 12 | 4.5% |
| 10-Year Nominal Treasury | Medium | 244 | 4.37% | +0.00 pp | +0.04 pp | 17 | 7.0% |
| 10-Year Nominal Treasury | High | 230 | 4.47% | +0.01 pp | +0.04 pp | 15 | 6.5% |
