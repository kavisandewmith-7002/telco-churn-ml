# Telco Customer Churn Prediction

Binary classification of customer churn using KNN, Logistic Regression and Random Forest (CM2604 Machine Learning coursework).

## Contents
- `churn_analysis.ipynb`: EDA, preprocessing, model tuning and evaluation
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: dataset (Kaggle, Telco Customer Churn)

## How to run
1. Open the notebook in Google Colab
2. Upload the CSV file
3. Runtime -> Restart session and run all

## Results (test set)
| Model | F1 | Recall | ROC-AUC |
|---|---|---|---|
| KNN | 0.581 | 0.575 | 0.828 |
| Logistic Regression | 0.618 | 0.786 | 0.841 |
| Random Forest | 0.626 | 0.714 | 0.838 |
