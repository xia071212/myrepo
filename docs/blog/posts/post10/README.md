# Which Blocks Should Philly Revisit?

Can weekly follow-up visits identify more blocks with repeat illegal-dumping reports than a rule based on last month’s complaint count? The benchmark, logistic regression and gradient-boosted trees each select ten recently closed blocks per Monday. In the 2025 test they recorded 321, 381 and 382 hits across 480 slots.

[Read Blog 10](https://xia071212.github.io/myrepo/blog/posts/post10/index.html) · [Model input CSV](https://github.com/xia071212/blog10repo/blob/main/data/block_weeks.csv) · [Main analysis](https://github.com/xia071212/blog10repo/blob/main/code/reproduce.py)

## Data and sources

The City of Philadelphia’s Philly311 service requests supply all observations. The four annual CSVs are frozen extracts downloaded December 6, 2026, filtered to the service name `Illegal Dumping` by UTC request year. Each raw row is a request; each modeling row is one eligible block on one Monday. All five CSVs are included. [Official dataset](https://opendataphilly.org/datasets/311-service-and-information-requests/) · [City data terms](https://metadata.phila.gov/#help/help-faqs/what-are-the-terms-of-use/)

| File in data/ | Rows | Contents and role |
|---|---:|---|
| [2022.csv](https://github.com/xia071212/blog10repo/blob/main/data/2022.csv) | 24,030 | Request-level history for the first 2023 predictors. |
| [2023.csv](https://github.com/xia071212/blog10repo/blob/main/data/2023.csv) | 22,600 | Requests and closures for the training period, including observed repeat reports. |
| [2024.csv](https://github.com/xia071212/blog10repo/blob/main/data/2024.csv) | 22,172 | Requests and closures for validation and subsequent refitting. |
| [2025.csv](https://github.com/xia071212/blog10repo/blob/main/data/2025.csv) | 22,651 | Requests and closures used to construct held-out candidate lists and score their outcomes. |
| [block_weeks.csv](https://github.com/xia071212/blog10repo/blob/main/data/block_weeks.csv) | 44,143 | The exact model input for the benchmark and both ML methods. Read this file to inspect the predictors and outcome together. |
| [checksums.txt](https://github.com/xia071212/blog10repo/blob/main/data/checksums.txt) | | SHA-256 fingerprints for verifying the five published CSVs. |

The annual extracts contain `service_request_id` for deduplication, `requested_datetime` for complaint histories and labels, and `closed_datetime` for eligibility. The block key uses `address` and `zipcode`; `lat` and `lon` are retained for geographic checks. The numbered-address rule matched 75,600 of 91,453 requests.

| Columns in block_weeks.csv | Definition |
|---|---|
| `monday`, `zipcode`, `street`, `hundred_block` | Prediction date and block identifier. For example, 1200 represents house numbers 1200–1299 on that street in that ZIP. These columns identify observations and resolve ties. |
| `days_1_7`, `days_8_30`, `days_31_90`, `days_91_365` | Numbers of prior complaints in four nonoverlapping windows. The benchmark uses the sum of the first two. |
| `days_since` | Days from the most recent prior complaint to Monday. |
| `repeat` | Binary outcome: one if a new complaint arrived on that block during the 30 days starting Monday, zero otherwise. |

## Definitions and analysis design

A block qualifies when at least one case closed during the preceding Monday–Sunday week. Timestamps are converted to Philadelphia dates before counting. Each block appears once per weekly list and may reappear in later weeks. Each prediction has a complete within-year outcome window. A hit is a subsequent recorded report.

| Stage | Block-weeks | How the data are used |
|---|---:|---|
| 2023 training | 14,013 | Fit candidate models using five complaint-history predictors. |
| 2024 validation | 14,554 | Select model settings by weekly top-ten hits, using pooled average precision to break ties. |
| 2023–2024 final fit | 28,567 | Refit the selected settings on both development years. |
| 2025 test | 15,576 | Freeze both models and compare the three methods on 48 Mondays. |

The benchmark ranks by 30-day count, then by complaint recency. All methods break remaining ties with a stable block identifier. The weekly capacity of ten is illustrative. Permutation importance measures the change in top-ten hits after shuffling one feature among candidates on the same Monday.

## Code and requirements

| File | Purpose |
|---|---|
| [code/download.py](https://github.com/xia071212/blog10repo/blob/main/code/download.py) | Optional refresh from the city API. Writes the four annual extracts in data/. Run in a separate copy to retain the published snapshot; the city revises its records. |
| [code/build_panel.py](https://github.com/xia071212/blog10repo/blob/main/code/build_panel.py) | Rebuilds block_weeks.csv from the four annual extracts. Deduplicates cases, groups addresses, constructs Monday candidates and computes the five predictors and 30-day label. |
| [code/reproduce.py](https://github.com/xia071212/blog10repo/blob/main/code/reproduce.py) | Reads block_weeks.csv directly, fits and tunes the models, scores the test lists, and regenerates every file in results/. |
| [requirements.txt](https://github.com/xia071212/blog10repo/blob/main/requirements.txt) | Python dependencies and versions used by the scripts. |

## Results used in the article

| File in results/ | What it contains |
|---|---|
| [validation.csv](https://github.com/xia071212/blog10repo/blob/main/results/validation.csv) | 2024 hits and average precision for each candidate setting. |
| [performance.csv](https://github.com/xia071212/blog10repo/blob/main/results/performance.csv) | Main 2025 comparison and counts of hits on blocks added to or removed from the benchmark list. |
| [performance.md](https://github.com/xia071212/blog10repo/blob/main/results/performance.md) | Formatted version of the article’s performance table. |
| [weights.csv](https://github.com/xia071212/blog10repo/blob/main/results/weights.csv) | Logistic regression coefficients in original feature units. Exponentiating a coefficient gives the odds multiplier per additional unit. |
| [importance.csv](https://github.com/xia071212/blog10repo/blob/main/results/importance.csv) | Average hits lost after twelve within-week shuffles for each feature and model. |
| [importance.png](https://github.com/xia071212/blog10repo/blob/main/results/importance.png) | The article’s permutation-importance figure for logistic regression. |
| [capacity.csv](https://github.com/xia071212/blog10repo/blob/main/results/capacity.csv) | Test hits and precision when each method selects 5, 10, 20 or 50 blocks per week. |

## Reproducing the analysis

1. Download or clone the repository and install the package versions listed in requirements.txt.
2. From the repository root, run `python code/reproduce.py` to reproduce the article directly from the included modeling CSV. The analysis runs offline once the packages are installed.
3. To verify the raw-to-result workflow, first run `python code/build_panel.py`, then run `python code/reproduce.py`. Compare the rebuilt CSV against data/checksums.txt and the outputs against the committed results. On macOS, `shasum -a 256 -c data/checksums.txt` checks all five inputs from the repository root.
