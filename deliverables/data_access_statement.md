# Data access statement (draft, Dec 4)

*Draft for the team repo README and the report. Owner: Nikhil. Final due Dec 10.*

This repository contains code and documentation only. It does not contain any licensed data or data derived row-by-row from licensed sources. To reproduce the results, a user needs the access described below.

## Licensed data via WRDS (not redistributed)

| Source | Used for | Owner / license |
|---|---|---|
| CRSP US Stock (CIZ format): daily and monthly stock files, delistings, names, market index and risk-free series | Universe, prices, returns, beta, delisting returns, six-month alpha target | Center for Research in Security Prices, University of Chicago Booth School of Business |
| CRSP/Compustat Merged (CCM) link history | Linking CRSP securities to Compustat companies point-in-time | CRSP |
| Compustat North America (fundamentals quarterly and annual, GICS history) | Earnings quality, valuation and credit scores; industry classification | S&P Global Market Intelligence |
| I/B/E/S (summary statistics and identifiers) | Analyst EPS revisions, forward earnings | LSEG (formerly Refinitiv) |

All four are licensed to the University of Michigan through Wharton Research Data Services (WRDS). Access requires a WRDS account under a subscribing institution. Under the WRDS terms of use, the raw data and files derived from it at the stock level (the WRDS caches, `financial_panel_top2000.parquet`, `financial_features.parquet`, the Form 4 files linked to CRSP, and the merged `capstone_model_panel.parquet`) are not published in this repository and must stay within WRDS or on team members' machines. The report and repository show only aggregated results (monthly counts, coverage rates, model statistics and portfolio returns).

To rebuild these files, run the financial pipeline notebooks in WRDS JupyterHub as described in the README. The merge manifest (`data_merge/capstone_merge_manifest.json`) records SHA-256 fingerprints so a rebuilt panel can be checked against the reference run.

## Public data

| Source | Used for | Terms |
|---|---|---|
| SEC "Insider Transactions Data Sets" (Forms 3, 4, 5), quarterly ZIP files on sec.gov | Insider purchases and sales, insider roles, filing dates | US government public data. The SEC asks automated users to identify themselves in the User-Agent header and to stay under its request rate limit; Notebook 01 does this. |

## Team-maintained derived data

The Form 4 staging file produced by Insider Notebook 01 is stored in a private Hugging Face dataset maintained by Kirtland Corregan, so teammates and graders do not need to repeat the SEC download. It contains only public SEC data. Access is by invitation and needs a Hugging Face token (`HF_TOKEN`), which is read from Colab Secrets or an environment variable and is never stored in the code. Contact the team for access.

## Personal information

Form 4 filings name the reporting insiders. Our features aggregate insiders to the stock-month level and the repository publishes no named insider rankings.

## Open items before final

- [ ] Confirm with the mentor that aggregate figures and tables derived from WRDS data are acceptable in a public report (normal practice, but worth stating).
- [ ] Confirm whether the Hugging Face dataset will remain available after the course, or state that it may be withdrawn.
- [ ] Add a short license statement for the repository code (for example MIT) if the team wants one.
