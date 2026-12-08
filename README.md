# DATHEON Machine Learning & Data Science Internship

This repository contains the practical tasks completed during my DATHEON Machine Learning and Data Science internship. The projects cover supervised classification, regression, customer churn analysis, and natural language processing.

## Internship completion

I completed the **Machine Learning & Data Science Internship** over four weeks, with a completion date of **December 6, 2026**. The certificate lists ID **CERT-DT-2026-FDSGQ** and can be verified at [Datheon's certificate verification page](https://datheon.in/verify).

The accompanying technical scorecard reports **Grade A+ (Distinction)** and a composite rating of **9.3/10**. Its category scores were 9.8/10 for code architecture and functions, 9.5/10 for functional correctness and state logic, 9.2/10 for code hygiene, and 8.2/10 for input resilience and test validation.

The scorecard's recommendations for future projects were to add Python type hints, expand automated test coverage, and keep environment configuration and secrets outside source files.

## Repository structure

| Task | Topic | Main work |
|---|---|---|
| [Task 1: Iris classification](task-01-classification/README.md) | Multi-class classification | Explore the Iris dataset and compare Logistic Regression with a Decision Tree |
| [Task 2: Housing regression](task-02-regression/README.md) | Regression | Engineer features and compare OLS, Ridge, and Lasso models on California housing data |
| [Task 3: Customer churn](task-03-churn/README.md) | Imbalanced binary classification | Build Random Forest and XGBoost pipelines for Telco churn prediction |
| [Task 4: Review sentiment](task-04-sentiment/README.md) | Natural language processing | Clean review text, create TF-IDF features, and train sentiment classifiers |

## Tools and libraries

The notebooks use Python and Jupyter, with pandas and NumPy for data handling, Matplotlib and Seaborn for visualization, and scikit-learn for preprocessing, modeling, and evaluation. Task 3 also uses imbalanced-learn and XGBoost; Task 4 uses NLTK.

## Running the notebooks

1. Clone this repository and open a terminal in the repository directory.
2. Install the libraries needed by the task you want to run.
3. Open the corresponding notebook in Jupyter.
4. Run it from top to bottom. Each task's README lists the dataset and notebook.

Example setup:

```bash
python -m venv .venv
# Activate the environment, then:
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

For Task 3, also install `imbalanced-learn` and `xgboost`. For Task 4, install `nltk`; the notebook downloads the required NLTK resources.

## Notes

The notebooks are learning exercises and their reported metrics depend on the supplied datasets and train/test split. In particular, Task 4's sample is very small, so its test metrics are not a reliable estimate of generalization performance.
