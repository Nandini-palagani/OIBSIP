# Customer Segmentation Analysis (RFM + K-Means)

**Oasis Infobyte Summer Internship Program (OIBSIP) | Data Analytics | Level 1, Task 2**

Author: Nandini Palagani

## Overview

This project groups an online retailer's customers into segments based on their buying behaviour, using RFM analysis and K-Means clustering. Each segment gets a suggested marketing action.

## Tech Stack

Python, pandas, numpy, scikit-learn (KMeans, StandardScaler), matplotlib, seaborn, Jupyter Notebook (Google Colab)

## Dataset

Online Retail dataset from Kaggle (`online_retail.csv`, about 541,909 transactions from 1 Dec 2010 to 9 Dec 2011).

- Columns: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country
- Dataset link: _add your Kaggle link here_

The dataset file is large, so it is not uploaded to this repository. Download it from the link above and keep the file name used in the notebook.

## Project Structure

```
DataAnalytics-L1-CustomerSegmentation/
├── customer_segmentation_rfm.ipynb   # Full analysis notebook
├── screenshots/                      # Key charts and tables
└── README.md
```

## Steps

1. **Data quality report:** shape, data types, nulls, duplicates
2. **Cleaning:**
   - removed the extra index column and 5,268 duplicate rows
   - removed rows with no CustomerID (about 25% of the data), because customers cannot be segmented without an ID
   - removed 8,872 cancelled invoices (returns)
   - kept only rows with positive quantity and price
   - created a `TotalPrice` column (Quantity × UnitPrice)
3. **Descriptive statistics:** average purchase value, purchase frequency, customer lifetime value
4. **RFM features:**
   - **Recency:** days since the last purchase
   - **Frequency:** number of orders
   - **Monetary:** total money spent
5. **Scaling:** log transform (the data is very skewed) and `StandardScaler`
6. **Choosing K:** Elbow Method and silhouette score, which gave **K = 4**
7. **K-Means clustering:** scatter plots, cluster profiles and customer counts
8. **Segment naming and marketing recommendations**

## Results

After cleaning: **392,692 rows and 4,338 customers**.

| Segment | Customers | % of Customers | Avg Recency (days) | Avg Frequency | Avg Spend |
|---|---|---|---|---|---|
| Champions | 713 | 16.4% | 12.2 | 13.8 | 8,088 |
| Loyal Customers | 1,166 | 26.9% | 71.6 | 4.1 | 1,802 |
| Recent Customers | 837 | 19.3% | 17.7 | 2.2 | 557 |
| At-Risk / Lost | 1,622 | 37.4% | 181.5 | 1.3 | 341 |

## Marketing Recommendations

| Segment | Recommended action |
|---|---|
| **Champions** | VIP offers, early access to new products, a loyalty program, and asking for reviews and referrals |
| **Loyal Customers** | Bundles and cross-selling to move them toward Champions |
| **Recent Customers** | Welcome emails and a discount on the second purchase to build the habit |
| **At-Risk / Lost** | A win-back campaign with a limited-time discount, without spending heavily on those who do not respond |

## Key Insights

- Only 16% of customers (Champions) spend the most. Each Champion spends about 24 times more than a customer in the largest group.
- The largest group (37%) has not bought for about 6 months, which is a big win-back opportunity.
- Customer lifetime value is very uneven: the average is 2,049, but the median is only 669.

## Limitations

- The data covers about one year and one retailer.
- Customers without a CustomerID (about 25% of rows) could not be included.
- K = 4 was chosen using the elbow method and for marketing usefulness. The silhouette score was slightly higher for K = 2.

## How to Run

1. Open `customer_segmentation_rfm.ipynb` in Jupyter Notebook or Google Colab.
2. Upload the dataset file to the same location.
3. Run all cells (Runtime > Run all).

Requirements: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Demo Video

LinkedIn post: _add your link here_
