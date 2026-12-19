# Sales Forecasting

A hands-on Data Science and Machine Learning project focused on exploring historical retail sales data, identifying patterns, preparing data, and building models to forecast future sales. This is a learning project covering data understanding, cleaning, analysis, model development, and an interactive Streamlit application.

## Project Objectives

- Understand the dataset and its features.
- Clean and prepare data for analysis.
- Explore sales distributions, trends, and relationships.
- Engineer useful features for forecasting.
- Train and evaluate forecasting models.
- Build an interactive application to demonstrate forecasts.

## Tools & Technologies

- Python, Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (planned for model development)
- Streamlit (selected for the application)

## Project Structure

```text
Sales-Forecasting/
├── data/
│   ├── sales_data.csv
│   └── sales_data_cleaned.csv
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_model_training.ipynb
│   └── 06_model_evaluation.ipynb
├── app/
│   └── streamlit_app.py
├── README.md
└── requirements.txt
```

## Dataset Overview

The project uses an intentionally uncleaned retail sales dataset.

| Item | Details |
|---|---|
| Original rows | 8,796 |
| Columns | 12 |
| Date range | January 2024–December 2025 (as represented in the source data) |
| Stores | S001–S003 |
| Products | P101–P104 |
| Categories | Beverages, Snacks, Personal Care, Household |

### Dataset columns

`date`, `store_id`, `product_id`, `category`, `units_sold`, `unit_price`, `discount_pct`, `promotion`, `holiday`, `stock_on_hand`, `advertising_spend`, `revenue`.

## Work Completed

### 1. Data Understanding

Completed in `notebooks/01_data_understanding.ipynb`.

- Loaded the raw CSV and confirmed its original shape: **8,796 rows × 12 columns**.
- Inspected column names, data types, descriptive statistics, and missing-value counts.
- Identified mixed or unexpected values in `date`, `units_sold`, `unit_price`, and `advertising_spend`.
- Investigated `discount_pct`, which had strong right skew (skewness approximately **10.97**).
- Identified unusual discount values of **-10, 110, and 150**. These were not changed during cleaning.
- Compared `promotion` with `discount_pct`; promotion status did not uniquely determine the discount value.

### 2. Data Cleaning

Main cleaning work completed in `notebooks/02_data_cleaning.ipynb`.

- Removed exact duplicate records in the working dataset.
- Removed rows with missing dates and converted `date` to `datetime64[ns]`.
- Replaced the four `twenty` text entries in `units_sold` with numeric `20`.
- Converted `units_sold` to numeric. The 9 `unknown` entries and originally missing quantities were coerced to missing values and filled with the median.
- Filled missing `category` values using the mode.
- Filled missing `unit_price` values using the median.
- Filled missing `discount_pct` values using the median.
- Filled missing `stock_on_hand` values using the mean; observed skewness was close to zero (approximately **0.03**).
- Converted `advertising_spend` to numeric and filled missing values using the mean; observed skewness was close to zero (approximately **0.057**).
- Checked `revenue`; it was already `float64` and had no missing values.
- Retained the 8 negative `units_sold` values because their meaning was not confirmed. They may represent returns or data errors.
- Left unusual discount values unchanged.

### Imputation values used

| Column | Method | Value used |
|---|---|---:|
| `category` | Mode | Most frequent category |
| `units_sold` | Median | 46 |
| `unit_price` | Median | 78.52 |
| `discount_pct` | Median | 0 |
| `stock_on_hand` | Mean | 114.3455 |
| `advertising_spend` | Mean | 508.3876 |

### Final cleaning checks

The final checks in the notebook reported:

- **8,779 rows × 12 columns**
- **0 missing values**
- `date` stored as `datetime64[ns]`
- ID and category fields stored as `object`
- Numeric sales and business fields stored as numeric types

**Row-count reconciliation note:** The reported final shape of 8,779 rows does not reconcile with the original 8,796 rows if all 24 exact duplicate occurrences and 17 missing-date rows were both removed (that arithmetic would produce 8,755 rows). The final shape above is recorded as observed in the notebook; the discrepancy can be checked later if exact row-level reconciliation becomes important.

## Current Project Status

- [x] Load and understand the raw dataset.
- [x] Inspect dataset dimensions, columns, and data types.
- [x] Audit missing values.
- [x] Investigate `discount_pct` distribution and unusual values.
- [x] Examine the relationship between `promotion` and `discount_pct`.
- [x] Identify and remove exact duplicate records in the cleaning workflow.
- [x] Investigate and convert text values in `units_sold`.
- [x] Handle missing values in the working dataset.
- [x] Convert the date column to datetime.
- [x] Verify final data types and missing-value counts.
- [ ] Complete exploratory data analysis (EDA).
- [ ] Perform feature engineering.
- [ ] Prepare a time-aware training and testing split.
- [ ] Train and compare forecasting models.
- [ ] Evaluate models using suitable metrics such as MAE and RMSE.
- [ ] Build the interactive Streamlit application.

## Planned Workflow

1. Data understanding.
2. Data cleaning.
3. Exploratory data analysis.
4. Feature engineering.
5. Time-based train/test split.
6. Model training and comparison.
7. Model evaluation.
8. Streamlit application and deployment.

## Project Goal

Develop an end-to-end sales forecasting workflow that uses historical retail data to estimate future sales and demonstrate how forecasting can support business planning and inventory decisions.

## Status

**In progress** — data understanding and the main data-cleaning workflow are complete. The next stage is exploratory data analysis (EDA).
