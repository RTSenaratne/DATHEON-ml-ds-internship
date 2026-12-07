# Task 2: California Housing Price Regression

## Objective

Predict California district median house values using demographic, housing, and location features.

## Files

- `task_02_housing_regression.ipynb` — exploratory analysis, feature engineering, preprocessing, model comparison, and diagnostic plots.
- `housing.csv` — California housing data (20,640 rows).

## Approach

The notebook inspects missing values and correlations, then engineers rooms-per-household, bedrooms-per-room, population-per-household, and income-times-rooms features. It uses an 80/20 train/test split and a preprocessing pipeline that imputes missing numeric values with the median, scales numeric features, imputes categorical values with the most frequent category, and one-hot encodes them.

It compares Ordinary Least Squares (Linear Regression), Ridge, and Lasso. Ridge and Lasso regularization strengths are selected with five-fold GridSearchCV using negative RMSE. The notebook reports RMSE, MAE, and R² and plots predicted versus actual values and residual diagnostics for Ridge.

## Run

From this folder, open `task_02_housing_regression.ipynb` in Jupyter and run the cells from top to bottom. The notebook expects `housing.csv` in the same folder.

**Libraries:** numpy, pandas, matplotlib, seaborn, scikit-learn.
