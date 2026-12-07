# Task 1: Iris Species Classification

## Objective

Use flower measurements to classify Iris samples as setosa, versicolor, or virginica.

## Files

- `task_01_classification.ipynb` — data exploration, preprocessing, model training, and evaluation.
- `iris.csv` — 150 samples with sepal and petal measurements and species labels.

## Approach

The notebook checks the dataset for missing values, visualizes feature relationships with a Seaborn pairplot, and uses the four measurements as input features. It creates a stratified 80/20 train/test split, standardizes the features, and compares Logistic Regression with a Decision Tree. It reports accuracy and a classification report, then visualizes confusion matrices and decision boundaries based on petal length and width.

## Recorded result

Both models achieved **93.33% accuracy** on the 30-sample test split in the saved notebook run.

## Run

From this folder, open `task_01_classification.ipynb` in Jupyter and run the cells from top to bottom. The notebook expects `iris.csv` in the same folder.

**Libraries:** numpy, pandas, matplotlib, seaborn, scikit-learn.
