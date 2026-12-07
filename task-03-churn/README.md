# Task 3: Telco Customer Churn Prediction

## Objective

Predict whether a telecommunications customer will churn and compare two tree-based classifiers.

## Files

- `task_03_churn_classification.ipynb` — data cleaning, preprocessing, imbalance handling, model training, and evaluation.
- `telco_churn.csv` — Telco customer churn data.

## Approach

The notebook converts `TotalCharges` to numeric, removes rows where that conversion leaves a missing value, drops the customer ID, and encodes churn as a binary target. It uses a stratified 80/20 train/test split. Numeric columns are median-imputed and scaled; categorical columns are imputed and one-hot encoded.

SMOTE is applied within each modeling pipeline to address class imbalance. Random Forest and XGBoost are evaluated with stratified five-fold cross-validation using ROC-AUC. The notebook also plots ROC curves, reports classification metrics and a confusion matrix for XGBoost, and visualizes its ten most influential features.

## Recorded results

On the saved run, mean five-fold training ROC-AUC was **0.8252** for Random Forest and **0.8424** for XGBoost. XGBoost achieved **0.78 test accuracy**; its churn-class precision was **0.58** and recall was **0.62**. These metrics reflect the notebook's particular split and configuration.

## Run

From this folder, open `task_03_churn_classification.ipynb` in Jupyter and run the cells from top to bottom. The notebook expects `telco_churn.csv` in the same folder.

**Libraries:** numpy, pandas, matplotlib, scikit-learn, imbalanced-learn, xgboost.
