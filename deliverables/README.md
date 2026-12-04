# Deliverables: Nikhil's final-submission pieces

Work for the team's final submission (due Dec 14, 2026), built on the team repo `kirtlandcorregan/mads-capstone-multifactor-ml` as of Dec 4. These are drafts to review and then copy into the team repo or report.

| File | Assignment | Status | Team deadline |
|---|---|---|---|
| [del_01_data_dictionary.ipynb](del_01_data_dictionary.ipynb) | Data dictionary (builds the two files below) | Draft | Draft Dec 9, final Dec 10 |
| [data_dictionary.md](data_dictionary.md), [data_dictionary.csv](data_dictionary.csv) | Data dictionary for all 90 columns of the merged panel | Draft | Dec 10 |
| [glossary.md](glossary.md) | Glossary of acronyms and terms | Draft | Dec 10 |
| [data_access_statement.md](data_access_statement.md) | Data access statement | Draft | Draft Dec 7, final Dec 10 |
| [requirements_draft.txt](requirements_draft.txt) | Dependency file | Draft; modeling libraries pending | Draft Dec 8, verify Dec 10 |
| [preflight_checklist_draft.md](preflight_checklist_draft.md) | Pre-flight checklist and Slack post | Draft; refresh after fresh clone | Dec 7 |
| [references_and_ethics_draft.md](references_and_ethics_draft.md) | References, ethical issue, mentor feedback | Draft | Dec 10 |
| [ai_appendix_inputs.md](ai_appendix_inputs.md) | AI appendix inputs | Draft | Inputs Dec 8 |
| [del_02_data_figures.ipynb](del_02_data_figures.ipynb), [figures/](figures/) | Data-only report figures D1-D4 | Draft | Draft Dec 11 |

## Running the notebooks

Both notebooks read `../cache/capstone_model_panel.parquet` (the team's merged panel, WRDS-derived, kept out of Git) and check its SHA-256 against the team merge manifest. Run them from this folder with the project environment (`uv run jupyter lab` from the repo root).

Outputs contain only column-level or monthly/yearly aggregates, no stock-level rows.

## Waiting on the team repo

- Result figures (cumulative returns, alpha by portfolio, IC by year): after the modeling and backtest notebooks land (draft Dec 9).
- Final dependency check: same.
- Fresh-clone run of the merge notebook: needs the three input Parquets from Kirt or Krystian.
