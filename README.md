# Pre-Release ROI Analysis: Allocating a $15M Studio Production Budget

**Author:** SudoAxolotl

## Overview
This project looks at whether a mid-sized film studio should put a $15M production budget into a single mid-budget release or split it across two or three smaller Horror or Comedy films.

To answer this using only details known before a movie releases, I cleaned and merged five raw CSV tables (`movies_metadata.csv`, `ratings.csv`, `credits_curated.csv`, `keywords_curated.csv`, and `links.csv`) into a 23-column Analytic Base Table (`9,082` movies) and tested a pre-release Logistic Regression classifier against a majority-class baseline.

## Data Hygiene, Privacy, and Leakage Controls
- **Placeholder Filtering:** Replaced `0` values and corrupted unit-error entries under `$10,000` in production budgets (`4,491` missing) and box-office revenues (`4,379` missing) with `NaN` so false outliers did not skew ROI calculations.
- **Point-in-Time History:** Built `recurring_director` and `recurring_top_cast` flags using only catalog films released strictly before each movie's `release_year` so same-year and future releases could not leak into training features.
- **PII Minimization:** Grouped `99,810` user-level rating events by `movieId` before joining, stripping `userId` records from the final table while keeping a 1:1 grain (`0` duplicate keys, `0` dropped rows) verified in SQLite and DuckDB.
- **Pre-Release Feature Split:** Kept post-release outcomes (`revenue_clean`, `vote_count`, `popularity`, and `user_rating_mean`) strictly separate from model predictors.

## Key Findings
- **Model vs. Baseline (`763`-film test split):** The pre-release Logistic Regression model reached **58.85%** accuracy (vs. **57.54%** baseline), **0.5910** ROC AUC (vs. **0.5000**), and a **0.2386** Brier score (vs. **0.2443**).
- **Genre & Budget Tiers:** Indie (`>$0-$2M]`) and Micro/Low (`>$2M-$10M]`) Horror films hit 100%+ ROI **80.0%** and **76.7%** of the time (**13.37x** and **3.00x** median ROI), compared to **57.3%** (**1.32x** median ROI) for Mid-Budget Horror and **52.7%** (**1.22x** median ROI) for Mid-Budget Comedy.
- **Feature Associations:** Being a Horror film (`odds ratio = 1.61`) had the strongest positive tie to hitting 100%+ ROI, while having a recurring top-billed cast (`odds ratio = 0.63`) was tied to lower percentage ROI odds, likely due to higher upfront actor salaries.
- **Limitations:** Over half of the catalog (`5,267` of `9,082` films) lacks valid budget or revenue figures, gross ROI excludes marketing and distribution costs, and the model over-predicts Horror hits (`100.0%` predicted vs. `57.7%` actual) at the default `0.50` cutoff.

## Repository Structure
- `notebooks/final_build_movies_project.ipynb` — Main end-to-end report with data profiling, SQL validation, modeling, charts, and ethical/responsible-use notes.
- `outputs/movies_final_abt.csv` — Final cleaned Analytic Base Table (`9,082 rows x 23 columns`).
- `outputs/movies_data_dictionary.csv` — Column-level documentation (`23 rows x 6 columns`).
- `outputs/movies_model_metrics.csv` — Test-set performance comparison against the majority-class baseline.
- `reports/horror_comedy_roi_by_tier.png` — Side-by-side comparison of 100%+ ROI hit rates and median ROI multiples across budget tiers.
- `reports/final_build_movies_project.html` — Standalone HTML export of the executed notebook.

## How to Run
```bash
pip install -r requirements.txt
jupyter nbconvert --to html notebooks/final_build_movies_project.ipynb --output-dir reports
```
Open `notebooks/final_build_movies_project.ipynb` and run **Restart & Run All** (`random_state=42`).
