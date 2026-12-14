# Cleaning Data: Dirty Cafe Sales

**Oasis Infobyte Summer Internship Program (OIBSIP) | Data Analytics | Level 1, Task 3**

Author: Nandini Palagani

## Overview

This project takes a deliberately messy cafe sales dataset and turns it into a clean, analysis-ready dataset. Every cleaning decision is explained in the notebook.

## Tech Stack

Python, pandas, numpy, matplotlib, Jupyter Notebook (Google Colab)

## Dataset

Dirty Cafe Sales dataset from Kaggle (`dirty_cafe_sales.csv`).

- 10,000 rows, 8 columns
- Columns: Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date
- Problems found: all columns stored as text, many missing values, hidden "ERROR" and "UNKNOWN" values, no duplicates

## Project Structure

```
DataAnalytics-L1-CleaningData/
├── cleaning_data_cafe_sales.ipynb   # Full cleaning notebook
├── dirty_cafe_sales.csv             # Raw data
├── cleaned_cafe_sales.csv           # Cleaned data
├── screenshots/                     # Key outputs
└── README.md
```

## Cleaning Steps

1. **Data quality report:** shape, data types, nulls, duplicates
2. **Hidden bad values:** found "ERROR" and "UNKNOWN" in 7 of 8 columns and replaced them with real missing values (NaN)
3. **Data types:** converted Quantity, Price Per Unit and Total Spent to numbers, and Transaction Date to datetime
4. **Missing numbers:** calculated them from the data's own rules instead of guessing:
   - each menu item has a fixed price
   - Total Spent = Quantity × Price Per Unit
5. **Missing text values:** Item, Payment Method and Location were labelled "Unknown", because filling them with the most common value would invent data for thousands of rows
6. **Unrecoverable rows:** 486 rows (about 4.9%) with missing numbers or dates that could not be calculated were removed
7. **Duplicates:** checked, none found
8. **Outliers:** used the IQR method. Total Spent shows 259 outliers, all equal to 25. This is the highest possible total (5 items at a price of 5), so they are valid and were kept
9. **Saved** the cleaned data as `cleaned_cafe_sales.csv`

## Before vs After

| | Before | After |
|---|---|---|
| Row count | 10,000 | 9,514 |
| Duplicate rows | 0 | 0 |
| Null values (including ERROR/UNKNOWN) | 10,082 | 0 |
| Columns with correct data type | 4 of 8 | 8 of 8 |

## Key Decisions

- **Calculated instead of averaged:** missing numbers were derived from other columns, which is more accurate than mean or median filling.
- **"Unknown" for text:** keeps the rows without inventing values.
- **Kept the maximum values:** they are real purchases, not errors.

## How to Run

1. Open `cleaning_data_cafe_sales.ipynb` in Jupyter Notebook or Google Colab.
2. Upload `dirty_cafe_sales.csv` to the same location.
3. Run all cells (Runtime > Run all).

Requirements: `pandas`, `numpy`, `matplotlib`

## Demo Video

LinkedIn post: _add your link here_
