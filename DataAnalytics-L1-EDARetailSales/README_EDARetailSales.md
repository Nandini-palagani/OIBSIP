# EDA on Retail Sales Data

**Oasis Infobyte Summer Internship Program (OIBSIP) | Data Analytics | Level 1, Task 1**

Author: Nandini Palagani

## Overview

An Exploratory Data Analysis (EDA) of a retail sales dataset to find sales trends, customer behaviour patterns and actionable business recommendations.

## Tech Stack

Python, pandas, matplotlib, seaborn, Jupyter Notebook (Google Colab)

## Dataset

Retail Sales Dataset from Kaggle (`retail_sales_dataset.csv`).

- 1,000 transactions, 9 columns
- Columns: Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount
- Categories: Beauty, Clothing, Electronics
- No missing values and no duplicate rows

## Project Structure

```
DataAnalytics-L1-EDARetailSales/
├── retail_sales_eda.ipynb      # Full analysis notebook
├── retail_sales_dataset.csv    # Dataset
├── screenshots/                # Chart screenshots
└── README.md
```

## What the Analysis Covers

1. **Data inspection:** shape, data types, null values, duplicates, date conversion
2. **Descriptive statistics:** mean, median, mode, standard deviation
3. **Time series:** monthly and quarterly sales trends
4. **Customer demographics:** age groups, gender split, spend by age and gender
5. **Product analysis:** revenue and units sold by category, top 10 customers by spend
6. **Correlation heatmap** of the numerical variables
7. **Extra analysis:** revenue by category and month heatmap
8. **Conclusion** with business recommendations

## Key Findings

- **Sales trend:** Monthly sales go up and down with no clear steady growth. The peak is May 2023 and the lowest month is September 2023. Q2 and Q4 are the strongest quarters, and Q3 is the weakest.
- **Customers:** Age groups are evenly spread (46-55 is the largest). The gender split is almost even, with slightly more female customers. Females aged 26-35 and 46-55 spend the most, while males lead in the 18-25 and 56-65 groups.
- **Categories:** Electronics (156,905), Clothing (155,580) and Beauty (143,515) are close in revenue. Clothing sells the most units, and Electronics earns more per item.
- **Correlation:** Price per Unit has the strongest link to Total Amount (0.85), then Quantity (0.37). Age has almost no correlation with spending.
- **Non-obvious insight:** May's peak is driven mainly by Electronics (23,245 that month). Electronics is highly seasonal, peaking in May, October and December, while Clothing is the most stable. September is weak across all three categories.

## Business Recommendations

1. **Stock and promote Electronics before May and in Q4**, when its demand peaks.
2. **Run a September campaign** (discounts or bundles), since all categories dip that month.
3. **Target the highest-spending groups:** women aged 26-35 and 46-55, and men aged 18-25. Focus premium offers on higher-priced items, since price drives order value more than quantity, and use Clothing to keep revenue steady.

## Limitations

- The dataset has category-level data only (no product names), so "top products" was replaced by category and top-customer analysis.
- January 2024 contains only a few days of data, so it was excluded from the trend charts to avoid a misleading drop.
- Top customers each have a single large purchase, so repeat-customer analysis is not possible with this data.

## How to Run

1. Open `retail_sales_eda.ipynb` in Jupyter Notebook or Google Colab.
2. Upload `retail_sales_dataset.csv` to the same location.
3. Run all cells (Runtime > Run all).

Requirements: `pandas`, `matplotlib`, `seaborn`

## Demo Video

LinkedIn post: _add your link here_
