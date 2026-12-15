# Wine Quality Prediction

**Oasis Infobyte Summer Internship Program (OIBSIP) | Data Analytics | Level 2, Task 2**

Author: Nandini Palagani

## Overview

This project trains and compares three classification models (Random Forest, SGD and SVC) to predict whether a wine is **good** or **bad** from its physicochemical properties such as acidity, sugar, alcohol and density.

## Tech Stack

Python, pandas, numpy, scikit-learn (RandomForestClassifier, SGDClassifier, SVC), seaborn, matplotlib, Jupyter Notebook (Google Colab)

## Dataset

Wine Quality dataset (UCI Machine Learning Repository / Kaggle), `winequality.csv`.

- Rows: 6,497 wines (red and white), columns: 13
- Features: fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol, and wine type (red or white)
- Target: `quality` score (about 3 to 9)
- Some columns have a small number of missing values
- Dataset link: _add your Kaggle or UCI link here_

## Project Structure

```
DataAnalytics-L2-WineQualityPrediction/
├── wine_quality_prediction.ipynb   # Full analysis notebook
├── winequality.csv                 # Dataset
├── screenshots/                    # Key charts and tables
└── README.md
```

## Steps

1. **Data check:** shape, data types, nulls, duplicates, class distribution of the quality scores
2. **EDA:** distribution plots for all chemical features and a correlation heatmap
3. **Class imbalance discussion:** most wines score 5, 6 or 7, and the extreme scores (3, 4, 8, 9) are rare
4. **Feature engineering:** grouped quality into **Good (6 or more)** and **Bad (5 or less)**
5. **Preprocessing:**
   - converted the wine type column (red or white) to a number column
   - filled missing values with the median (calculated from the training data only)
   - standardized the features (important for SVC and SGD)
6. **Stratified 80/20 split** so the good/bad ratio is the same in the training and test sets
7. **Trained 3 models:** Random Forest, SGD and SVC
8. **Evaluation:** accuracy, classification report and confusion matrix for each model
9. **Random Forest feature importance**
10. **Comparison table** of all three models

## Results

| Model | Accuracy | F1 (Good) | F1 (weighted) |
|---|---|---|---|
| Random Forest | 0.835 | 0.872 | 0.833 |
| SGD | 0.702 | 0.764 | 0.702 |
| SVC | 0.758 | 0.818 | 0.752 |

- **Best model:** Random Forest, with the highest accuracy (0.835) and F1 score, and it does not need scaled features.
- **Most important features:** alcohol (0.158), volatile acidity (0.117) and density (0.105).

## Key Insights

- The quality classes are imbalanced, so grouping them into good and bad gives more reliable results than predicting the exact score.
- Alcohol has the biggest effect on wine quality: it has the highest correlation with quality (0.44) and the highest feature importance.
- SGD, a simple linear model, performs worst (0.702). SVC reaches 0.758 but finds only 58% of the bad wines. Random Forest captures the non-linear patterns best.
- The wine type (red or white) has almost no effect on the prediction.

## Limitations

- Quality scores are subjective opinions from tasters.
- The extreme scores are rare, so they were merged into the good and bad groups.
- Models used default settings. Hyperparameter tuning or class weights could improve the results.

## How to Run

1. Open `wine_quality_prediction.ipynb` in Jupyter Notebook or Google Colab.
2. Upload the dataset file to the same location (change the file name in the first cell if needed).
3. Run all cells (Runtime > Run all).

Requirements: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Demo Video

LinkedIn post: _add your link here_
