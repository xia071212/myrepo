# Which Blocks Should Philly Revisit?

[Read the published blog post](https://xia071212.github.io/myrepo/blog/posts/post10/). Replicate the Monday top-ten rankings of Philadelphia blocks with recently closed illegal-dumping cases.

## Data and sources

The City of Philadelphia publishes [Philly311 service and information requests](https://opendataphilly.org/datasets/311-service-and-information-requests/). The source snapshot was obtained December 6, 2026. The annual CSVs select Illegal Dumping cases by UTC request year from 2022 through 2025. The data are updated by the city. The snapshot hashes in data/checksums.txt identify the inputs used in the article.

## Definitions and evaluation

Group numbered addresses by ZIP, normalized street name and hundred block. Submission dates build past counts and future labels. Convert timestamps to Philadelphia local dates. Valid closures in the preceding Monday–Sunday week determine eligibility. Outcomes use the next 30 local calendar days starting Monday. IDs are deduplicated; the weekly lists contain distinct blocks. The inputs count reports in days 1–7, 8–30, 31–90 and 91–365 and the elapsed days since the latest report. One block-week can share history or a subsequent report with another.

Use 2022 as lookback history, 2023 for fitting and 2024 for validation. Select by number of weekly top-ten hits, breaking ties by pooled average precision. Refit on both development years for the frozen 2025 comparison. Drop weeks without a full within-year outcome. The benchmark uses the 30-day total and recency. All ties remaining at the selection boundary use the same stable block key. Average precision uses pooled scores, retaining tied scores. A weekly visit budget of ten is illustrative.

## Reproducing the analysis

Install the packages in requirements.txt. Run code/download.py when a snapshot is needed, then run code/reproduce.py. The outputs in results include the validation grid, model comparison and article table, permutation results and figure, alternative weekly capacities and logistic coefficients in the original units. The frozen model uses its original parameters when each feature is shuffled independently among the candidates in each week.
