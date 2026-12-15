# Sales Forecasting

A Data Science and Machine Learning project focused on exploring historical retail sales data, discovering patterns, and building models to predict future sales. The project is being developed as a hands-on learning experience, from data understanding and cleaning through model development and deployment.

## Project Objectives

- Understand the dataset, its structure, and its features.
- Identify and handle missing, inconsistent, and potentially invalid data.
- Explore sales distributions, trends, and relationships between variables.
- Engineer useful features for forecasting.
- Train and evaluate machine-learning models.
- Build an interactive application to demonstrate predictions.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn (planned for model development)
- Streamlit (selected for deployment)

## Dataset Overview

The project uses a raw, intentionally uncleaned retail sales dataset.

| Item | Details |
|---|---|
| Rows | 8,796 |
| Columns | 12 |
| Date range shown in the dataset | January 2024–December 2025 |
| Stores | S001–S003 |
| Products | P101–P104 |
| Categories | Beverages, Snacks, Personal Care, Household |

### Dataset columns

`date`, `store_id`, `product_id`, `category`, `units_sold`, `unit_price`, `discount_pct`, `promotion`, `holiday`, `stock_on_hand`, `advertising_spend`, `revenue`.

## Work Completed So Far

### 1. Data understanding and initial audit

Completed in `notebooks/01_data_understanding.ipynb`.

- Loaded the raw CSV into a Pandas DataFrame.
- Confirmed the raw DataFrame shape: **(8,796, 12)**.
- Inspected column names, data types, descriptive statistics, and missing values.
- Identified columns stored as `object` that need further inspection: `date`, `units_sold`, `unit_price`, and `advertising_spend`. The ID and category columns are also stored as `object`, which may be appropriate for identifiers and labels.

### 2. Missing-value audit

| Column | Missing count | Missing percentage |
|---|---:|---:|
| `category` | 105 | 1.193724% |
| `advertising_spend` | 88 | 1.000455% |
| `units_sold` | 80 | 0.909504% |
| `discount_pct` | 70 | 0.795816% |
| `stock_on_hand` | 52 | 0.591178% |
| `unit_price` | 52 | 0.591178% |
| `date` | 17 | 0.193270% |
| `store_id` | 0 | 0% |
| `product_id` | 0 | 0% |
| `promotion` | 0 | 0% |
| `holiday` | 0 | 0% |
| `revenue` | 0 | 0% |

No missing values have been filled at this stage.

### 3. `discount_pct` investigation

Descriptive statistics observed before cleaning:

| Statistic | Value |
|---|---:|
| Count | 8,726 |
| Mean | 1.213041 |
| Standard deviation | 4.887678 |
| Minimum | -10 |
| 25th percentile | 0 |
| Median (50th percentile) | 0 |
| 75th percentile | 0 |
| Maximum | 150 |
| Skewness | 10.97148391432724 |

The distribution is strongly right-skewed. A histogram with KDE was plotted to inspect its shape. The KDE curve is a smoothed estimate of the distribution, while the histogram bars show the frequency of values within bins.

Observed discount frequencies:

| Discount value (%) | Count |
|---:|---:|
| -10 | 2 |
| 0 | 7,918 |
| 5 | 195 |
| 10 | 205 |
| 15 | 196 |
| 20 | 206 |
| 110 | 2 |
| 150 | 2 |

The values **-10, 110, and 150** are potential data-quality issues because they fall outside the usual 0–100% discount range. They have been identified but **not changed or removed**.

### 4. Relationship between `promotion` and `discount_pct`

A row-normalized cross-tabulation (`pd.crosstab(..., normalize='index') * 100`) was used to compare discount percentages within each promotion group. Percentages below are calculated among records with a non-missing `discount_pct` value in each promotion group.

| Promotion | -10% | 0% | 5% | 10% | 15% | 20% | 110% | 150% |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 (inactive) | 0.013680 | 99.931601 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.027360 | 0.027360 |
| 1 (active) | 0.070621 | 43.290960 | 13.771186 | 14.477401 | 13.841808 | 14.548023 | 0.000000 | 0.000000 |

Interpretation so far:

- Among records with `promotion = 0` and a known discount, **99.931601%** have a 0% discount.
- Among records with `promotion = 1` and a known discount, **43.290960%** have a 0% discount; the remaining known values are mainly 5%, 10%, 15%, and 20%.
- Therefore, `promotion` is related to `discount_pct`, but it does not uniquely determine the discount value. It should not be used to automatically fill every missing discount without further validation.

Of the **70** missing `discount_pct` values:

| Promotion status | Missing discount records |
|---|---:|
| 0 (inactive) | 58 |
| 1 (active) | 12 |
| **Total** | **70** |

One of the 12 displayed records with `promotion = 1` and a missing discount (DataFrame index **2319**) also has a missing `units_sold` value. This is an observation about that inspected subset, not a complete missing-value audit of `units_sold`.

### 5. Duplicate-record investigation

- `df.duplicated().sum()` identified **24 duplicate occurrences** (the repeated copies, excluding their first occurrences).
- `df[df.duplicated(keep=False)]` displayed **48 rows** belonging to duplicate pairs.
- The duplicate pairs were identical across all **12 columns**, including `date`, `store_id`, `product_id`, and the remaining sales fields.
- Grouping by `date`, `store_id`, and `product_id` produced **8,755 combinations**, of which **24 combinations** occurred more than once; the maximum occurrence count was **2**.
- The grouping excludes rows with missing values in any of its grouping columns. The dataset has 17 missing `date` values, which accounts for the difference between the grouped row total (8,779) and the full dataset row count (8,796), assuming the ID columns have no missing values as shown in the audit.

The 24 exact duplicate pairs were confirmed as exact duplicates and removed in the data-cleaning notebook. The working DataFrame was reduced from **8,796** to **8,772 rows** (12 columns).

### 6. Data cleaning progress — `units_sold`

Work started in `notebooks/02_data_cleaning.ipynb`. The following checks and changes have been completed or identified so far:

- Confirmed and removed **24 exact duplicate occurrences**; the working DataFrame now contains **8,772 rows and 12 columns**.
- Investigated `units_sold`, which was initially stored as `object` rather than a numeric type.
- Found **4** text entries containing `twenty`; these were replaced with the numeric value `20` in the working DataFrame and verified (no `twenty` entries remained; four numeric `20` values were present).
- Found **8** entries containing the text `unknown`. These have **not** been imputed or otherwise changed.
- The original missing-value audit identified **80** missing `units_sold` values. These have **not** been imputed yet.
- Identified **8 negative `units_sold` records**. Their meaning is unresolved; they may represent returns or data errors, and the dataset has no confirmed return indicator. They have **not** been removed or replaced.
- No decimal-valued numeric quantities were found in the check performed.
- Exploratory statistics calculated after coercing non-numeric values to missing and excluding missing values were: mean **51.7047**, median **46**, mode **28**, and skewness **0.6857**. These are preliminary statistics and include the 8 negative quantities; they are not yet the basis for an imputation decision.
- The 8 negative records were distributed across products as follows: P104 (5), P101 (2), and P102 (1). By store: S003 (4), S001 (2), S002 (1), and `s001` (1). The `S001`/`s001` capitalization difference is a potential identifier inconsistency to investigate. The records were observed on different dates.

No imputation decision has been made for `units_sold`. The negative values, `unknown` entries, and original missing values remain under investigation.

### 7. `discount_pct` — missing-value pattern investigation

The missing discounts were separated by promotion status and inspected individually:

| Promotion status | Missing `discount_pct` values |
|---|---:|
| 0 (inactive) | 58 |
| 1 (active) | 12 |
| **Total** | **70** |

The 12 missing values among promoted records were further compared across category, product, and store. Because category and store labels use inconsistent capitalization, a temporary analysis copy was created and those labels were standardized with `strip()` and `upper()` for grouping. The original DataFrame was not modified by this normalization.

| Grouping field (promoted records) | Group with highest missing rate | Missing / total | Missing rate |
|---|---|---:|---:|
| Normalized category | SNACKS | 5 / 363 | 1.377410% |
| Product | P102 | 5 / 365 | 1.369863% |
| Normalized store | S001 | 5 / 470 | 1.063830% |

These are descriptive patterns in the inspected data, not proof of why the values are missing. The `promotion` flag also does not uniquely determine the discount: among promoted records with a known discount, 43.290960% have a 0% discount, while other records have discounts of 5%, 10%, 15%, or 20% (with one -10% anomaly).

**Decision so far:** no missing `discount_pct` values have been imputed. The 58 missing values for inactive promotions and the 12 missing values for active promotions remain unresolved pending further validation and a justified cleaning decision. The unusual values -10%, 110%, and 150% also remain unchanged.

## Current Project Status

- [x] Load the raw dataset into Pandas.
- [x] Inspect dataset dimensions and column names.
- [x] Inspect data types across all columns.
- [x] Complete missing-value count and percentage audit for all columns.
- [x] Investigate the `discount_pct` distribution and skewness.
- [x] Inspect discount frequencies and potential out-of-range values.
- [x] Explore the relationship between `promotion` and `discount_pct`.
- [x] Identify, inspect, and remove 24 exact duplicate occurrences in the working DataFrame.
- [x] Investigate `units_sold` text values and replace the four unambiguous `twenty` entries with 20.
- [ ] Complete the `units_sold` investigation, including negative values, `unknown`, missing values, and final type conversion.
- [x] Inspect the 58 missing discounts for inactive promotions and the 12 missing discounts for active promotions; compare promoted-record missingness by normalized category, product, and store.
- [ ] Decide whether and how to impute the 70 missing `discount_pct` values, using further validation and business context.
- [ ] Investigate remaining object columns and validate data types.
- [ ] Investigate and decide how to handle remaining missing values.
- [ ] Validate and handle inconsistent or out-of-range values.
- [ ] Complete exploratory data analysis (EDA).
- [ ] Perform feature engineering and prepare forecasting targets/features.
- [ ] Split data appropriately for time-based forecasting.
- [ ] Train and compare models.
- [ ] Evaluate models using suitable metrics (for example, MAE, RMSE, and R² where appropriate).
- [ ] Build and deploy the prediction interface with Streamlit.

## Important Data-Cleaning Note

No missing values have been imputed. The 24 exact duplicate occurrences have been removed from the working DataFrame, and the four `twenty` text entries in `units_sold` have been converted to numeric 20. Other suspicious values, including negative quantities and `unknown` entries, remain unresolved. Raw-dataset audit figures are distinguished from the working DataFrame cleaning steps above. Further cleaning decisions will be recorded only after they are tested and justified by the data and business context.

## Planned Workflow

1. Data loading and understanding.
2. Data-quality assessment and cleaning.
3. Exploratory data analysis.
4. Feature engineering and time-aware train/test split.
5. Model training and comparison.
6. Model evaluation.
7. Streamlit application and deployment.

## Project Goal

Develop an end-to-end sales forecasting system that uses historical retail data to estimate future sales and support business planning, inventory decisions, and resource allocation.

## Status

🚧 In progress — initial data audit, exact-duplicate investigation, and the first round of `discount_pct` missingness analysis are documented. Duplicate removal and the initial `units_sold` checks were performed in the cleaning workflow. No missing values have been imputed. Date parsing, remaining column-level investigations, and final cleaning decisions are still pending.
