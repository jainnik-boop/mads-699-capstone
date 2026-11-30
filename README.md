# MADS 699 Capstone: multifactor ML equity ranking with SEC Form 4 insider signals

University of Michigan MADS (SIADS 699) capstone. The project ranks US equities each month with a
multifactor machine-learning model built from Compustat and CRSP fundamentals, prices and risk measures,
and tests whether insider-trading signals from SEC Form 4 filings add information on top of it.

The work has two tracks that meet on a shared `permno` + month-end key:

1. **Financial track** (`notebooks/financial/`): point-in-time features, a walk-forward model and a
   top-50 portfolio backtest.
2. **Form 4 track** (`notebooks/form4/`): downloads, cleans and validates SEC Form 4 insider transactions
   and links them to CRSP securities, ready to become insider features.

## Repository layout

```
notebooks/
├── financial/   fin_01 WRDS pull → fin_02 features + panel → fin_03 models + backtest
├── form4/       Notebook 1 SEC download → Notebook 2 cleaning → Notebook 3 market-data link, beta runtime test
├── utils/       local_db_and_checks: DuckDB views over the Parquet outputs + Notebook 3 count checks
└── reference/   earlier financial pipeline v2 prototype, kept for comparison
output/financial_track/   results of the full run: IC, performance, feature diagnostics, cumulative-return chart
schema/                   master feature schema v3.1 (feature dictionary read by fin_02)
docs/                     proposal, evaluation plan, Form 4 design decisions, status and plan
pyproject.toml, uv.lock   Python 3.11 environment (uv)
```

## Pipeline, end to end

| Step | Notebook | Input | Output |
| --- | --- | --- | --- |
| 1 | `form4/form4_notebook_01_sec_download` | SEC quarterly Form 4 ZIPs | raw insider transactions (also published as a Hugging Face dataset) |
| 2 | `form4/form4_notebook_02_data_cleaning` | raw transactions | cleaned, grouped open-market purchase and sale events |
| 3 | `form4/form4_notebook_03_add_market_data` | cleaned events + CRSP/CCM | 774,255 validated trade events linked to `permno` |
| 4 | `financial/fin_01_wrds_pull` | WRDS (Compustat, CCM, CRSP monthly + daily, index, risk-free) | `cache/*.parquet` |
| 5 | `financial/fin_02_features_panel` | cache + `schema/` | monthly feature panel keyed by `permno` + `date` |
| 6 | `financial/fin_03_model_backtest` | feature panel | walk-forward models, IC and backtest in `output/financial_track/` |
| - | `utils/local_db_and_checks` | Parquet outputs | DuckDB views and published-count checks |

### Financial track method

- 34 of the 45 v3.1 features (value, quality, growth, capital, momentum, risk, behavioural, expectations);
  the rest need IBES, short interest or the insider features.
- VAL_01, VAL_05, QUA_07 and QUA_09 use trailing-twelve-month quarterly figures, usable the day after the
  earnings announcement date (`rdq`); valuation ratios use CRSP month-end market equity summed across share classes.
- Point-in-time top-1,500 universe, six-month beta-adjusted alpha target, purged labels.
- Walk-forward LightGBM and a rank-composite model, out of sample 2016 to 2025.
- Top-50 cap-weighted portfolio rebalanced monthly against the cap-weighted universe, 10 bps per side costs.

## Results so far (out of sample, Jan 2016 to Nov 2025)

| Model | Mean IC vs 6M alpha | IC hit rate | Net annual return | Benchmark | Net CAPM alpha (t) |
| --- | --- | --- | --- | --- | --- |
| LightGBM | 0.065 | 75% | 11.1% | 15.6% | -2.5% (-1.0) |
| Composite | 0.065 | 73% | 10.1% | 15.6% | -1.4% (-0.4) |

The ranking signal is real (IC around 0.065) but mostly a low-risk effect: risk features dominate, and the
top decile has a beta near 0.9 against about 1.7 for the bottom. That ranks beta-adjusted alpha well while raw
returns trail the benchmark. Next steps are adding the Form 4 insider features and settling the target and
portfolio construction. Full numbers are in `output/financial_track/`.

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

- **CRSP and Compustat** data come from WRDS under an academic licence and are not included. Run
  `fin_01_wrds_pull` with your own WRDS account to rebuild `cache/`. Anything under `cache/` or `data/`,
  and any per-security output, stays out of version control.
- **SEC Form 4** filings are public. Notebook 2 reads the extracted transactions from a Hugging Face
  dataset and needs an `HF_TOKEN` with read access.

## Credits

Team project for SIADS 699. The Form 4 notebooks and the reference pipeline prototype were written by
teammates; the financial track notebooks were written by Nikhil Jain.
