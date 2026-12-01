# MADS 699 Capstone: multifactor ML equity ranking with SEC Form 4 insider signals

University of Michigan MADS (SIADS 699) capstone. The project ranks US equities each month with a
multifactor machine-learning model built from Compustat and CRSP fundamentals, prices and risk measures,
and tests whether insider-trading signals from SEC Form 4 filings add information on top of it.

The work has two tracks that meet on a shared `permno` + month-end key:

1. **Financial track** (`notebooks/financial/`): point-in-time features, walk-forward models and a
   portfolio backtest (Portfolio A, financial features only). The current version is **ver22**.
2. **Form 4 track** (`notebooks/form4/`): downloads, cleans and validates SEC Form 4 insider transactions
   and links them to CRSP securities, ready to become insider features.

## Repository layout

```
notebooks/
├── financial/   fin_01 WRDS pull → fin_02 features + panel → fin_03 models + backtest
│                *_ver22 = current pipeline; files without a suffix = Nov 8 baseline
├── form4/       Notebook 1 SEC download → Notebook 2 cleaning → Notebook 3 market-data link, beta runtime test
├── utils/       local_db_and_checks: DuckDB views over the Parquet outputs + Notebook 3 count checks
└── reference/   earlier financial pipeline v2 prototype and the ver2 Ridge/XGBoost backtest, kept for comparison
output/financial_track_ver22/  ver22 validation results: model comparison, IC, performance, deciles, charts
output/financial_track/        Nov 8 baseline results
output/exploratory_backtest_results.csv  separate threshold-strategy exploration with a 2023-2025 holdout
schema/                   master feature schema v3.1 (feature dictionary read by fin_02)
docs/                     proposal, evaluation plan, Form 4 design decisions, status and plan
docs/financial/           pipeline summary, Nov 16 review, feature-input issues, modelling-outcomes log
pyproject.toml, uv.lock   Python 3.11 environment (uv)
```

## Pipeline, end to end

| Step | Notebook | Input | Output |
| --- | --- | --- | --- |
| 1 | `form4/form4_notebook_01_sec_download` | SEC quarterly Form 4 ZIPs | raw insider transactions (also published as a Hugging Face dataset) |
| 2 | `form4/form4_notebook_02_data_cleaning` | raw transactions | cleaned, grouped open-market purchase and sale events |
| 3 | `form4/form4_notebook_03_add_market_data` | cleaned events + CRSP/CCM | 774,255 validated trade events linked to `permno` |
| 4 | `financial/fin_01_wrds_pull_ver22` | WRDS (Compustat, CCM, CRSP, I/B/E/S, OptionMetrics, 13F, short interest) | `cache/*.parquet` |
| 5 | `financial/fin_02_features_panel_ver22` | cache + `schema/` | `cache/financial_panel_v22.parquet`, monthly panel keyed by `permno` + `date` |
| 6 | `financial/fin_03_model_backtest_ver22` | feature panel | walk-forward models, IC and backtest in `output/` (results copied to `output/financial_track_ver22/`) |
| - | `utils/local_db_and_checks` | Parquet outputs | DuckDB views and published-count checks |

### Financial track method (ver22)

- **Universe:** top 2,000 US common stocks by market cap each month, price at least $3, trailing 20-day
  average dollar volume at least $2M, $500M market-cap floor, 99% price coverage. Delisted stocks stay in
  through delisting, one row per company, recent IPOs eligible and flagged.
- **Features:** the 34 v3.1 schema features, with fixes to FINQ_03 (goodwill no longer deducted twice)
  and EXP_01 (inputs winsorised at the 1st/99th percentiles). 44 extra candidates (traditional ratios,
  analyst, short-interest, options and 13F signals) were tested and dropped; they stay in the panel.
- **Target:** six-month alpha against the CRSP value-weighted index with Blume-adjusted beta
  (0.67 x beta + 0.33), purged walk-forward training from 2006, validation 2011-2022, holdout 2023 onward.
- **Frozen model:** LambdaRank (linear gain) score blended with a low-volatility rank; 150 holdings,
  cap-weighted with a 5% cap, top-225 retention buffer, 3-month minimum hold, 10 bps per side costs.
  Frozen before any Form 4 data was looked at.

## Results so far (validation, 2011-2022, net of costs, cap-weighted)

| Model (top 50 unless stated) | Annual return | CAPM alpha (t) | Beta | Sharpe | Turnover / month |
| --- | --- | --- | --- | --- | --- |
| Benchmark (cap-weighted universe) | 11.6% | - | 1.00 | 0.76 | - |
| Four-category equal-weight composite | 6.8% | -5.9% (-2.16) | 1.22 | 0.40 | 34% |
| LightGBM, 34 features | 10.7% | -0.2% (-0.13) | 0.95 | 0.70 | 46% |
| Random Forest, 34 features | 13.2% | +3.1% (1.91) | 0.85 | 0.93 | 32% |
| LambdaRank + low-volatility rank | 12.8% | +4.5% (2.48) | 0.67 | 1.04 | 25% |
| **LambdaRank + low vol, 150 stocks, buffer + 3-month hold (frozen)** | **14.2%** | **+5.3% (3.62)** | **0.70** | **1.15** | **9%** |

Most of the gain comes from blending in the low-volatility rank; plain models on the 34 features add little.
The holdout (2023 onward) has not been run for the frozen model yet; it will be run once, for Portfolio A
and the Form 4 Portfolio B together. Full tables are in `output/financial_track_ver22/` and
`docs/financial/Financial_Pipeline_Summary.docx`; every scenario tried is logged in
`docs/financial/Modelling_outcomes.xlsx`.

`output/exploratory_backtest_results.csv` is a separate exploration of threshold rules with credit screens
(cumulative %). Those strategies beat the CRSP market over 2015-2022 but every one trails it in the 2023-2025
holdout. The strategies are net of trading costs while the CRSP benchmark rows are gross.

**Next steps:** merge the Form 4 features on `permno` + month-end, run Portfolio B with the frozen model,
then run the holdout once for both.

## Setup

```bash
uv sync --extra wrds
```

```bash
uv run jupyter lab
```

The notebooks find the project root as the first folder at or above them that contains `schema/`, and
create `cache/`, `data/` and `output/` next to it.

## Data access and licensing

This repository holds code, documentation and aggregate results only.

- **CRSP, Compustat, I/B/E/S, OptionMetrics and Thomson 13F** data come from WRDS under an academic licence and are not included. Run
  `fin_01_wrds_pull` with your own WRDS account to rebuild `cache/`. Anything under `cache/` or `data/`,
  and any per-security output (scores, holdings), stays out of version control.
- **SEC Form 4** filings are public. Notebook 2 reads the extracted transactions from a Hugging Face
  dataset and needs an `HF_TOKEN` with read access.

## Credits

Team project for SIADS 699. The Form 4 notebooks and the reference pipeline prototype were written by
teammates. The financial track notebooks were written by Nikhil Jain; the ver2 and ver22 revisions
(change logs at the top of each notebook) were made together with teammates.
