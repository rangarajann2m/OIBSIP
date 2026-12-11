# Retail Sales Data – Exploratory Data Analysis

**Oasis Infobyte (OIBSIP) | Data Analytics | Level 1 – Task 1**

## Project overview
This project explores a simulated e-commerce retail sales dataset to identify sales patterns, customer demographics, product performance, and potential business opportunities.

## Tools and technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook / Google Colab

## Dataset
The input CSV contains order and customer IDs, gender, age, product category, product name, quantity, price, order date, payment method, city, and rating. The analysis assumes that Price is the unit price and calculates Total Sales as Quantity × Price.

The data is simulated and is not representative of actual company sales. Obtain the original CSV from its publisher. Add the original dataset URL and license here before publishing this repository.

## Analysis workflow
1. Dataset inspection and descriptive statistics (mean, median, mode, standard deviation).
2. Data preparation, duplicate checks, date conversion, and revenue calculation.
3. Monthly and quarterly sales trends.
4. Customer age and gender distribution.
5. Top-selling products by units sold and revenue by product category.
6. Correlation heatmap of numerical variables.
7. City-wise revenue, payment method distribution, and average ratings by category.
8. Written observations and business recommendations.

## Files
- `Retail_Sales_Analysis.ipynb` — analysis code, visualizations, and observations.
- `cleaned_retail_sales.csv` — processed dataset, if redistribution is permitted.
- `README.md` — project documentation.

## How to run
1. Open `Retail_Sales_Analysis.ipynb` in Google Colab.
2. Run the cells in order.
3. When prompted, upload the original retail sales CSV (not the cleaned CSV).
4. Review the tables, charts, and written observations.

For a local Python environment, the main dependencies are `pandas`, `numpy`, `matplotlib`, and `seaborn`. The Colab-specific upload/download cells need to be adapted for local execution.

## Business applications
The analysis can inform inventory planning, targeted marketing, checkout improvements, and investigations into customer satisfaction. See the notebook for dataset-specific findings and recommendations.

## Limitations
Simulated transactions cannot establish real-world customer behaviour. Partial months and quarters may affect comparisons. Correlation does not imply causation. Recommendations should be validated using representative real-world data.

## Acknowledgement
Completed as part of the Oasis Infobyte Data Analytics internship task.
