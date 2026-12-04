# References, ethical issue and mentor feedback (draft, Dec 4)

*Owners: Krystian and Nikhil. Due Dec 10. Citation style: APA 7. Check every entry against the original before the final report.*

## Suggested references

Grouped by where each would be cited in the report. The report needs at least three; pick the ones the text actually uses.

**Insider trading signals (research question)**

- Cohen, L., Malloy, C., & Pomorski, L. (2012). Decoding inside information. *The Journal of Finance, 67*(3), 1009-1043. https://doi.org/10.1111/j.1540-6261.2012.01740.x (separating routine from opportunistic insiders; motivates the insider skill score)
- Lakonishok, J., & Lee, I. (2001). Are insider trades informative? *The Review of Financial Studies, 14*(1), 79-111. (purchases informative, sales much less so; matches the buy/sell imbalance in Figure D2)
- Seyhun, H. N. (1986). Insiders' profits, costs of trading, and market efficiency. *Journal of Financial Economics, 16*(2), 189-212.
- Jeng, L. A., Metrick, A., & Zeckhauser, R. (2003). Estimating the returns to insider trading: A performance-evaluation perspective. *The Review of Economics and Statistics, 85*(2), 453-471.

**Financial features**

- Sloan, R. G. (1996). Do stock prices fully reflect information in accruals and cash flows about future earnings? *The Accounting Review, 71*(3), 289-315. (earnings quality score)
- Ohlson, J. A. (1995). Earnings, book values, and dividends in equity valuation. *Contemporary Accounting Research, 11*(2), 661-687. (residual income, intrinsic valuation score)
- Empirical Research Partners. (2026, February 18). *The failure model 3.0: The next generation* [Research report]. (credit and failure risk; uploaded reference)
- WRDS Research Team. (2016). *WRDS industry financial ratio manual*. Wharton Research Data Services. (point-in-time lagging of accounting data)

**Machine learning and evaluation**

- Gu, S., Kelly, B., & Xiu, D. (2020). Empirical asset pricing via machine learning. *The Review of Financial Studies, 33*(5), 2223-2273. (ML for cross-sectional return prediction)
- López de Prado, M. (2018). *Advances in financial machine learning*. Wiley. (purged walk-forward validation, backtest overfitting)
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*.
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems, 30*. (SHAP)
- Blume, M. E. (1971). On the assessment of risk. *The Journal of Finance, 26*(1), 1-10. (beta shrinkage, if the final target uses it)

**Data documentation**

- U.S. Securities and Exchange Commission. (n.d.). *Insider transactions data sets* [Data set and readme]. Retrieved from sec.gov.
- Center for Research in Security Prices. (2024). *CRSP US stock databases: Cross reference guide for legacy FIZ/SIZ to CIZ*. (cited in FIN_02 for delisting handling)

## Ethical issue (draft paragraph)

**Who is affected.** Individual investors and advisers who might use an insider-signal ranking; the insiders whose filings are analyzed; and the wider market, if many investors chase the same public signal.

**Main issue: the line between public insider filings and illegal insider trading.** Our model uses only Form 4 filings after they are public, which is legal and is the purpose of the disclosure rule. But a tool marketed as "following insiders" can blur that line for non-expert users, and it creates an incentive to act on filings faster than other investors, which favors those with better technology. We address this by using a strict point-in-time rule (a filing counts only after its public filing date) and by describing the signal accurately as public disclosure analysis.

**Second issue: overstated backtests.** A backtest searched over many feature sets and models can look profitable by chance. In our validation results the insider features added little, and the report should say so plainly rather than present the best variant. Retail readers could lose money acting on an overstated result. Mitigations: a single untouched holdout run once, reporting all variants tried, costs included, and statistical tests for alpha.

**Privacy.** Form 4 data name individual executives. Even though it is public, publishing a ranking of named "skilled" or "unskilled" insiders could harm reputations from a noisy statistic. We aggregate to the stock-month and publish no named rankings.

## Mentor feedback to address

*Fill in from the mentor check-ins. Items the team discussed that may have come from mentor feedback (confirm before listing):*

| Feedback | How the report addresses it | Owner |
|---|---|---|
| [e.g. mismatch between the alpha target and the long-only portfolio evaluation] | | |
| [e.g. portfolio tilts to low-beta stocks] | | |
| | | |
