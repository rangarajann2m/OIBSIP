# Cafe Sales Data Cleaning & Preprocessing

**Oasis Infobyte (OIBSIP) — Data Analytics | Level 1, Task 3**  
**Author:** Rangarajan S

## Objective
Transform a simulated, messy cafe sales dataset into an analysis-ready dataset while documenting cleaning decisions and preserving rejected transactions for review.

## Dataset
[Cafe Sales — Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

The dataset includes transaction IDs, items, quantities, unit prices, total spending, payment methods, locations and transaction dates. Check the dataset license before redistributing the original or derived data.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn and Google Colab.

## Workflow
1. Inspect dataset structure, missing values, invalid placeholders and duplicates.
2. Standardize text values and correct numeric and date types.
3. Recover missing transaction amounts, prices or quantities using the relationship `Total Spent = Quantity × Price Per Unit` where possible.
4. Label missing categorical information as `Not Recorded` rather than inventing values.
5. Preserve incomplete or financially inconsistent transactions separately for review.
6. Detect statistical outliers using the interquartile range (IQR) method; retain valid outliers.
7. Compare data quality before and after cleaning and export the results.

## Project files
| File | Description |
| --- | --- |
| `Cafe_Sales_Data_Cleaning.ipynb` | Cleaning workflow, visualizations and documentation |
| `cleaned_cafe_sales.csv` | Cleaned dataset |
| `rejected_transactions.csv` | Records requiring further review |
| `data_cleaning_report.csv` | Before-and-after quality metrics |
| `README.md` | Project documentation |

CSV outputs should be shared only if permitted by the dataset license.

## How to run
1. Download the source dataset from Kaggle and extract the CSV.
2. Open the notebook in Google Colab.
3. Run cells in order, uploading the original CSV when prompted.
4. Inspect the final validation report, outlier report and comparison charts.
5. Run the export cell to download the output CSV files.

## Results and limitations
Actual row counts, missing-value counts, duplicate counts and retention rates are produced by the notebook and its exported report. Missing categorical values labelled `Not Recorded` remain unknown; a zero null count does not mean all original information was recovered. Formula-based recovery assumes the recorded transaction follows the stated price-times-quantity relationship. Statistical outliers are not necessarily errors. Findings from simulated data may not reflect real cafe operations.
