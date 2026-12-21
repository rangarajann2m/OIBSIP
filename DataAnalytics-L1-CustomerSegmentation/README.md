# Customer Segmentation Analysis Using K-Means Clustering

**Oasis Infobyte (OIBSIP) | Data Analytics | Level 1 – Task 2**  
**Author:** Rangarajan S

## Objective

Segment customers of an online retail business according to their purchasing behaviour using Recency, Frequency and Monetary (RFM) analysis and K-Means clustering. Use the resulting profiles to propose targeted marketing strategies.

## Dataset

[Daqing Chen, Online Retail (2015), UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail). DOI: [10.24432/C5BW33](https://doi.org/10.24432/C5BW33).

The original dataset contains 541,909 transaction-line records from a UK online retailer during December 2010–December 2011. Prices are in pounds sterling. The dataset is licensed under CC BY 4.0. The exported customer-level files are derived from this dataset through filtering, aggregation and clustering.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Google Colab.

## Methodology

1. Inspect transaction data and missing values.
2. Remove exact duplicate records, transactions without customer identifiers or dates, cancellations and non-positive purchase quantities or prices.
3. Calculate customer-level RFM features:
   - Recency: days since the most recent valid purchase, relative to the day after the latest observed purchase.
   - Frequency: number of distinct purchase invoices.
   - Monetary: total observed valid purchase value in GBP.
4. Calculate average order value and historical customer spending.
5. Apply log transformation and StandardScaler to the three RFM features.
6. Use the Elbow Method to estimate a suitable number of clusters and inspect silhouette scores.
7. Fit K-Means and visualize clusters with Frequency–Monetary and Recency–Monetary scatter plots.
8. Profile cluster size, purchasing behaviour and spending; assign descriptive segment labels and recommend marketing actions.

## Project files

| File | Purpose |
| --- | --- |
| `Customer_Segmentation_Analysis.ipynb` | Analysis, model training, charts and conclusions |
| `customer_segments.csv` | Customer-level RFM features, cluster numbers and segment labels |
| `cluster_profile.csv` | Aggregate customer segment profiles |
| `README.md` | Project documentation |

The original Excel dataset can be downloaded from the UCI source linked above.

## How to run

1. Download and extract Online Retail.xlsx from UCI.
2. Open the notebook in Google Colab.
3. Run the cells in sequence and upload the original Excel file when prompted.
4. Inspect the Elbow chart, silhouette scores, cluster visualizations and profile table.
5. Run the export cell to save the customer segments and profile table.

## Results and limitations

Refer to the executed notebook and exported profile table for the observed cluster count, customer counts and silhouette score. Segment labels are descriptive and based on relative RFM values, not independently validated customer types. Multiple clusters can receive the same descriptive label. Monetary values represent valid purchase value rather than net revenue, since returns and cancellations are excluded. Historical spend is a proxy for customer value, not a prediction of future lifetime value. The results reflect this historical dataset and should be validated with current business data before practical use.

## Acknowledgement

Developed as part of the Oasis Infobyte Data Analytics internship.
