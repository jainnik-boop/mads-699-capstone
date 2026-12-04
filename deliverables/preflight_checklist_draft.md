# Pre-flight checklist (draft from the Dec 4 repo snapshot)

*Owner: Nikhil. Refresh from a real fresh clone on Dec 6, team review, post in the team-and-mentor Slack channel on Dec 7 and submit the link once for the team.*

Status key: **Met**, **Partial** (counts as unmet), **Unmet**. Status reflects `kirtlandcorregan/mads-capstone-multifactor-ml` main as of the Dec 4 ZIP snapshot.

## Repository

| Spec | Status (Dec 4) | What remains | Owner | Target |
|---|---|---|---|---|
| Git repo, mentor has access | Check | Confirm the mentor is a collaborator on the private repo | Kirt | Dec 6 |
| README documents how to run the code | Unmet | No top-level README; only `legacy project files/README.md` (says "In progress", single author). Folder READMEs exist for the financial and insider pipelines; `data_merge/README.md` is one line. Need notebook order, environments (WRDS JupyterHub vs Colab vs local), inputs, outputs, run steps | Krystian, Kirt | Draft Dec 6, final Dec 11 |
| Dependency file | Unmet | Draft ready in `deliverables/requirements_draft.txt`; add modeling libraries once those notebooks land | Nikhil | Draft Dec 8, verify Dec 10 |
| Code that generates results and figures | Unmet | Modeling and backtest notebooks not in repo yet; figure code: data figures drafted (`del_02`), result figures pending | Kirt (models), Krystian + Nikhil (figures) | Dec 9-11 |
| Cleaned code (no unused code/files, relative paths, no keys) | Partial | No hard-coded keys found (HF_TOKEN and SEC contact are read at run time). To fix: Colab absolute paths `/content/drive/...` in Insider NB01-02; commented-out WRDS path block in the merge notebook; `legacy project files/` folder (old README, PROJECT_STATUS.md, duplicate NB01) to remove or justify; Colab badge in NB02 points to a path without `insider_pipeline/`; folder name `financial_date_pipeline` looks like a typo | Krystian leads, notebook owners | Findings Dec 8, fixes Dec 11 |
| Data access statement | Unmet | Draft ready in `deliverables/data_access_statement.md` | Nikhil | Draft Dec 7, final Dec 10 |
| Attribution of adapted code, licenses respected | Partial | FIN_02 cites the CRSP CIZ guide; other notebooks need a check for adapted code and source links | Notebook owners | Dec 11 |

## Fresh clone and README-only run (Nikhil, Dec 6-7)

| Notebook | Can run from a fresh clone? | Notes |
|---|---|---|
| Data merge | Yes, if the three input Parquets are shared | Check output SHA-256 against the manifest (`d164d625...`). Nikhil's existing local copy of the merged panel already matches |
| FIN_01, FIN_02, StarMine features | Only in WRDS JupyterHub | Record as "requires WRDS access", not as a failure |
| Insider NB01-02 | Colab or local | NB01 downloads from SEC (slow); NB02 can pull the staged file from Hugging Face with HF_TOKEN |
| Insider NB03-05 | Only in WRDS JupyterHub | |
| Modeling / backtest | Not in repo yet | |

## Report

| Spec | Status (Dec 4) | Owner | Target |
|---|---|---|---|
| Project statement | Unmet (draft pending) | Kirt | Dec 10 |
| Methodology | Unmet | Kirt | Dec 10 |
| Evaluation strategy | Unmet | Kirt | Dec 10 |
| Technical depth (multiple MADS courses) | Unmet | Kirt | Dec 10 |
| Translation of results | Unmet | Kirt | Dec 11 |
| Broader impacts and one ethical issue | Unmet; draft in `deliverables/references_and_ethics_draft.md` | Krystian, Nikhil | Dec 10 |
| Technical writing | Unmet until report assembled | Kirt | Dec 13 |
| At least 3 original visuals, explained in text | Partial: 4 data figures drafted; result figures pending | Krystian, Nikhil | Dec 11 |
| At least 3 sources, consistent citations, References section | Partial: source list drafted | Krystian, Nikhil | Dec 10 |
| Statement of work | Unmet | Kirt | Dec 13 |
| Mentor feedback addressed | Unmet | Krystian, Nikhil | Dec 10 |
| AI appendix (diagram, models and settings, prompt, evaluation example) | Unmet; Nikhil's inputs drafted | Everyone | Inputs Dec 8, Dec 11 |

## Other

| Spec | Status (Dec 4) | Owner | Target |
|---|---|---|---|
| 3-5 minute video or poster | Unmet | Kirt, Krystian | Dec 14 |
| Post in #mads-capstone-gallery | Unmet | Kirt, Krystian | Dec 14 |

**Total unmet as of Dec 4: count after the Dec 6 refresh.** (On the snapshot, nearly every spec is still open, which is expected four days before the analysis deadline.)

## Scan items from the pre-flight instructions

- [ ] Absolute paths: Colab Drive paths in Insider NB01-02 (and the legacy copy)
- [ ] Credentials: none hard-coded found; tokens read at run time
- [ ] Commented-out code: merge notebook WRDS path block; check others on Dec 6
- [ ] Charts: readable text, labeled axes (data figures checked; result figures pending)
- [ ] Acronyms and jargon defined at first use (see `deliverables/glossary.md`)
- Dashboard / demo: N/A

## Flag for the team (not a spec, but affects the report text)

The repo's FIN_02 universe has no market-cap floor. In the merged panel, 6.2% of stock-months are companies under $500M market value, and in a few months the smallest is around $15-25M (fewer than 2,000 companies pass the price and liquidity screens in 2008-2013). The Nov 23 revised outline described a $500M floor. The report should describe the universe as the code builds it, or the team should add the floor.

## Draft Slack post (fill in on Dec 7)

> **Pre-flight checklist (team: [names])**
> If we submitted today we would miss **[N] specs**:
> 1. [spec]: [what remains] ([owner], [date])
> 2. ...
> Fresh-clone test (Dec 6): [what ran, what needs WRDS, gaps found].
> Scan: absolute paths [..], credentials [none found], commented-out code [..], charts [..], acronyms [..]. Dashboard/demo: N/A.
