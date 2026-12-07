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

The 24 exact duplicate pairs have been identified for consideration during data cleaning. **No rows have been deleted.**

## Current Project Status

- [x] Load the raw dataset into Pandas.
- [x] Inspect dataset dimensions and column names.
- [x] Inspect data types across all columns.
- [x] Complete missing-value count and percentage audit for all columns.
- [x] Investigate the `discount_pct` distribution and skewness.
- [x] Inspect discount frequencies and potential out-of-range values.
- [x] Explore the relationship between `promotion` and `discount_pct`.
- [x] Identify and inspect exact duplicate records.
- [ ] Investigate object columns and validate data types.
- [ ] Investigate and decide how to handle missing values.
- [ ] Validate and handle inconsistent or out-of-range values.
- [ ] Remove exact duplicates if confirmed appropriate during cleaning.
- [ ] Complete exploratory data analysis (EDA).
- [ ] Perform feature engineering and prepare forecasting targets/features.
- [ ] Split data appropriately for time-based forecasting.
- [ ] Train and compare models.
- [ ] Evaluate models using suitable metrics (for example, MAE, RMSE, and R² where appropriate).
- [ ] Build and deploy the prediction interface with Streamlit.

## Important Data-Cleaning Note

No missing values have been filled, no duplicate rows have been deleted, and no data types or suspicious values have been changed as part of the work documented here. The figures above describe the raw dataset and the investigations completed so far. Cleaning decisions will be recorded only after they are tested and justified by the data and business context.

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

🚧 In progress — initial data understanding and audit completed; data cleaning is next.
