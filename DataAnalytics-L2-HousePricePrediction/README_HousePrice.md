# House Price Prediction with Linear Regression

**Oasis Infobyte Summer Internship Program (OIBSIP) | Data Analytics | Level 2, Task 1**

Author: Nandini Palagani

## Overview

This project builds a Linear Regression model that predicts house prices from features such as area, bathrooms, stories, parking and air conditioning. It also shows which features raise or lower the price the most.

## Tech Stack

Python, pandas, numpy, scikit-learn, matplotlib, seaborn, Jupyter Notebook (Google Colab)

## Dataset

Housing Prices dataset from Kaggle (`Housing.csv`).

- 545 houses, 13 columns
- Target: `price`
- Features: area, bedrooms, bathrooms, stories, parking, mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus
- No missing values and no duplicate rows

## Project Structure

```
DataAnalytics-L2-HousePricePrediction/
├── house_price_prediction.ipynb   # Full analysis notebook
├── Housing.csv                    # Dataset
├── screenshots/                   # Key charts and tables
└── README.md
```

## Steps

1. **Data check:** shape, data types, nulls, duplicates, descriptive statistics
2. **Exploration:** price distribution, price vs area, price by bathrooms, air conditioning, furnishing status and preferred area
3. **Feature selection discussion:** which features are likely to predict price, and why
4. **Encoding:** One-Hot Encoding of the yes/no and furnishing columns (14 columns after encoding)
5. **Correlation heatmap**
6. **Train/test split:** 80/20 (436 training rows, 109 test rows)
7. **Linear Regression** model
8. **Evaluation:** MSE, RMSE, MAE and R²
9. **Plots:** actual vs predicted price, residual plot, residual distribution
10. **Coefficient analysis**
11. **Bonus:** comparison with Ridge and Lasso

## Results

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Linear Regression | 1,324,507 | 970,043 | 0.653 |
| Ridge | 1,332,026 | 966,849 | 0.649 |
| Lasso | 1,324,973 | 970,049 | 0.653 |

- The Linear Regression model explains about **65% of the variation** in house prices.
- Train R² is 0.686 and Test R² is 0.653, so the model is not overfitting.
- Ridge and Lasso perform about the same as plain Linear Regression, so regularization gives no real improvement on this dataset.

## Key Insights

- **Bathrooms, area, air conditioning and number of stories** have the biggest effect on price. Each extra bathroom adds about 1.09 million, and air conditioning adds about 0.79 million.
- A preferred area and a basement also raise the price.
- Unfurnished houses sell for about 0.41 million less, and semi-furnished houses for about 0.13 million less, than furnished ones.
- Correlation with price is strongest for area (0.54), bathrooms (0.52) and air conditioning (0.45).

## Limitations

- The model under-predicts the most expensive houses (above about 10 million).
- The dataset has only 545 rows.
- A linear model cannot capture complex patterns. Using the logarithm of price, or a model such as Random Forest, could improve the results.

## How to Run

1. Open `house_price_prediction.ipynb` in Jupyter Notebook or Google Colab.
2. Upload `Housing.csv` to the same location.
3. Run all cells (Runtime > Run all).

Requirements: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Demo Video

LinkedIn post: _add your link here_
