# AI appendix: Nikhil's inputs (draft, Dec 4)

*For the team's AI appendix (inputs due Dec 8). Covers how Nikhil used AI on his parts of the project. Teammates add their own sections.*

## Tools and models

| Use | Tool | Model and settings |
|---|---|---|
| Notebook drafting, data checks, research notebooks (res_01 to res_03), documentation | Claude (claude.ai projects with Claude Code, cloud sessions linked to the local project folder) | Claude Opus family (Opus 5.5 for the Dec 4 work below; earlier sessions used the then-current Opus model). Default app settings; temperature is not user-set in this product. Reasoning effort: default. *Confirm the exact models from the session history before final.* |
| Pulling WRDS web-query extracts with a Day Pass | Claude in Chrome (browser automation) driving the WRDS web interface | Same as above |

## Workflow (diagram)

```mermaid
flowchart LR
    A[Nikhil: task and constraints<br/>in plain language] --> B[Claude: plan, then code<br/>in Jupyter notebooks]
    B --> C[Run on real data<br/>local / Colab / WRDS]
    C --> D{Checks pass?<br/>hashes, row counts,<br/>units, charts}
    D -- no --> B
    D -- yes --> E[Nikhil reviews notebook<br/>and outputs]
    E -- changes --> B
    E -- accepted --> F[Commit to personal repo,<br/>share with team]
```

Standing rules Nikhil gave the assistant, which it reused across sessions: notebooks only (no `.py` modules), no WRDS-licensed data in Git, do not change the frozen `fin_03` / ver22 outputs, run the 2023-2025 holdout only on his explicit go, and no AI co-author line in commits.

## How prompts were composed

Prompts state the goal, the source of truth, and what must not change, then leave the method to the assistant and ask for a plan first when the task is large. Context such as file locations, earlier decisions and naming conventions was kept in project notes the assistant re-reads, so prompts could stay short.

**Actual prompt (Dec 4, 2026), verbatim:**

> see the current status of Git repo - the main collaboration repo. Now it is work in progress. Our work so far is ahead of this repo. But the repo is catching up. I want to complete my piece of work as much possible without having to redo. See whats assigned to me (Nikhil)- what do you think we can do safely using the current collab repo as attached in the ZIP

followed, after reviewing the plan, by:

> YES START ALL OF IT AND MAKE A FOLDER IN "OUR REPO" BOTH LOCAL AND GIT WHERE PLACE IT UNDER DELIVERABLES

## How outputs were evaluated (actual examples from Dec 4)

1. **Data identity check.** Before building anything on the local merged panel, its SHA-256 was compared with the `output.sha256` in the team's `capstone_merge_manifest.json`. They matched (`d164d625...`), confirming the deliverables use the same data as the team repo. `del_01_data_dictionary.ipynb` repeats this check every run.
2. **Unit error caught by a sanity check.** The first data-dictionary draft labelled market cap as "USD thousands". Checking a known company (General Electric, Dec 2005: value 370,344) showed the units must be USD millions (about $370B). Shares outstanding were corrected to thousands the same way.
3. **Chart bug caught by looking at the output.** The first coverage heatmap showed insider skill scores available for 100% of stock-months, which is implausible because most stock-months have no insider trade. The cause was a nullable-boolean column being counted with `notna()`. After the fix the row shows 7-37% by year. Two other rendering issues (a `$` sign read as math notation, a legend overlapping a line) were found the same way and fixed.
4. **Claims checked against the source.** Every column definition in the data dictionary was taken from the team repo notebooks' own text, and the notebook asserts that all 90 columns are defined, so a new or renamed column stops the run.

## Optional

The full prompt log can be exported from the Claude project threads if the team adds the optional prompt-log file.
