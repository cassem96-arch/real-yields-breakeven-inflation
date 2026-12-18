# TIPS Real Yields & Market Inflation Breakevens Monitor

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Decomposes nominal U.S. Treasury yields into TIPS real yields (5Y and 10Y) and market-implied inflation expectations (5Y, 10Y, and 5Y5Y forward breakevens) to diagnose whether bond moves reflect growth or inflation fears.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `daily` calendar, truncates to the common end date (`2026-12-16`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `20`- and `50`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-02 to 2026-12-16)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **739 trading days** analyzed (`2024-01-02` to `2026-12-16`), with **0** missing values remaining after cleaning.
- **10-Year TIPS Real Yield (`DFII10`)**: latest **2.81%** (+1.09 pp vs end-2023), currently in **Uptrend**.
- **Period range for 10-Year TIPS Real Yield**: low of **1.53%** (2024-09-17) to high of **2.95%** (2026-10-05).
- **Unusual-move alerts**: **43** flagged for `DFII10` (|change| > 2x prior 20-period std dev).
- **5-Year TIPS Real Yield (`DFII5`)**: latest **2.66%** (+0.94 pp since end-2023).
- **10-Year Breakeven Inflation (`T10YIE`)**: latest **2.09%** (-0.07 pp since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `DFII10` | 10-Year TIPS Real Yield | Daily, percent | [DFII10](https://fred.stlouisfed.org/series/DFII10) | 2026-12-18 04:45 CT | 2003-01-02 to 2026-12-16 |
| `DFII5` | 5-Year TIPS Real Yield | Daily, percent | [DFII5](https://fred.stlouisfed.org/series/DFII5) | 2026-12-18 04:45 CT | 2003-01-02 to 2026-12-16 |
| `T10YIE` | 10-Year Breakeven Inflation | Daily, percent | [T10YIE](https://fred.stlouisfed.org/series/T10YIE) | 2026-12-18 04:45 CT | 2003-01-02 to 2026-12-17 |
| `T5YIE` | 5-Year Breakeven Inflation | Daily, percent | [T5YIE](https://fred.stlouisfed.org/series/T5YIE) | 2026-12-18 04:45 CT | 2003-01-02 to 2026-12-17 |
| `T5YIFR` | 5Y5Y Forward Inflation Rate | Daily, percent | [T5YIFR](https://fred.stlouisfed.org/series/T5YIFR) | 2026-12-18 04:45 CT | 2003-01-02 to 2026-12-17 |
| `DGS10` | 10-Year Nominal Treasury | Daily, percent | [DGS10](https://fred.stlouisfed.org/series/DGS10) | 2026-12-18 04:45 CT | 1962-01-02 to 2026-12-16 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `10Y Breakeven Inflation` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
