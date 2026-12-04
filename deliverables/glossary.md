# Glossary

Acronyms and terms used in the report, defined in plain language. Column-level definitions are in [data_dictionary.md](data_dictionary.md).

## Data sources and identifiers

| Term | Meaning |
|---|---|
| **WRDS** | Wharton Research Data Services, the University of Pennsylvania platform through which the university licenses CRSP, Compustat and I/B/E/S. |
| **CRSP** | Center for Research in Security Prices. Daily and monthly US stock prices, returns, shares outstanding, delistings and the market index. We use the CIZ (2024+) format. |
| **Compustat** | S&P Global database of company financial statements (quarterly and annual), used for accounting-based scores. |
| **I/B/E/S** | Institutional Brokers' Estimate System. Analyst earnings forecasts and consensus estimates. |
| **CCM** | CRSP/Compustat Merged link table. Maps a CRSP security (PERMNO) to a Compustat company (GVKEY) for the dates the link is valid. |
| **PERMNO / PERMCO** | CRSP's permanent identifiers for a security and for a company. They never change when tickers or names change, so they are safe join keys. |
| **GVKEY** | Compustat's permanent company identifier. |
| **CUSIP** | Nine-character security identifier used by I/B/E/S and others; we use the first eight characters. |
| **GICS** | Global Industry Classification Standard: sector (2 digits), industry group (4), industry (6), sub-industry (8). |
| **SEC EDGAR** | The SEC's public filing system. |
| **Form 4** | The SEC filing in which an officer, director or 10% owner reports a trade in their company's stock, normally within two business days. |
| **Open-market purchase / sale (P / S)** | Form 4 transaction codes for trades the insider chose to make at market prices, as opposed to grants, option exercises, gifts or tax withholding. Only P and S are used for signals. |
| **Hugging Face dataset** | A private online copy of the team's staged Form 4 file, so teammates need not repeat the SEC download. |

## Research design

| Term | Meaning |
|---|---|
| **Stock-month** | One row of the panel: one stock in one formation month. |
| **Formation month / formation close** | The month at whose last trading session (the formation close) features are measured and the portfolio is formed. Holdings start the next month. |
| **Point-in-time** | Every value is what an investor could actually have known at the formation close: filings only after their public date, accounting data only after it was released, and identifiers and industries as they were then. |
| **Look-ahead bias** | Accidentally using information that was not yet public, which makes backtests look better than reality. Point-in-time design prevents it. |
| **Survivorship bias** | Testing only on companies that still exist today. We keep delisted stocks and include their delisting returns. |
| **Delisting return** | The final return CRSP records when a stock stops trading (merger, bankruptcy, exchange removal). |
| **Investable universe** | The stocks eligible in a month: up to the 2,000 largest companies with price at least $3 and median daily dollar volume at least $2 million. |
| **Beta** | Sensitivity of a stock's return to the market's return, estimated from the past 252 trading days. |
| **CAPM** | Capital Asset Pricing Model: expected excess return = beta x market excess return. |
| **Alpha (six-month CAPM alpha)** | The model target: a stock's return over the next six months minus what CAPM predicts from its beta. Positive alpha means it beat its risk-adjusted benchmark. |
| **Excess return / risk-free rate** | Return above the return on one-month Treasury bills. |
| **Percentile score** | A value's rank within the month (0 = lowest, 1 or 100 = highest), which removes scale and outliers. |
| **StarMine-inspired scores** | Our five financial scores (EPS revisions, earnings quality, relative valuation, intrinsic valuation, credit health), modeled loosely on the categories of LSEG's commercial StarMine models. They are our own calculations, not StarMine data. |
| **EPS revision** | Change in analysts' consensus earnings-per-share forecast for the current fiscal year. |
| **Accruals** | The part of earnings not backed by cash flow; high accruals often signal lower earnings quality. |
| **Residual income model** | Values a company as book equity plus the present value of expected earnings above the cost of equity. Used for the intrinsic valuation score. |
| **Insider skill score** | For each insider, the shrunk share of their past purchases (or sales) that were followed by positive (or negative) six-month alpha, ranked against other insiders. Uses only outcomes that had matured before the formation date. |
| **Shrinkage** | Pulling an estimate from few observations toward the average, so one lucky trade does not make an insider look skilled. |
| **Walk-forward (expanding window) validation** | Train on all data up to a date, predict the next period, then move forward and retrain. Mimics real-time use. |
| **Purging / embargo** | Dropping training rows whose six-month label window overlaps the test period, so the model never learns from outcomes it is about to be tested on. |
| **Holdout** | A final period (2023 onward) kept untouched until the model is frozen, run once. |
| **IC (information coefficient)** | Rank correlation between a model's scores and the realized target across stocks in a month. |
| **Long-only top-N portfolio** | Buy the N highest-scored stocks, here weighted by market value with a cap per stock. |
| **Turnover** | Share of the portfolio replaced each month; drives trading costs. |
| **bps** | Basis points; 1 bp = 0.01%. |
| **Sharpe ratio** | Average excess return divided by its volatility. |
| **LightGBM / XGBoost** | Gradient-boosted decision tree libraries used for the ranking models. |
| **SHAP** | SHapley Additive exPlanations: attributes each prediction to the features that drove it. |
| **SHA-256 / manifest** | A file fingerprint. The merge manifest records the fingerprints of inputs and output so anyone can confirm they used the same data. |
