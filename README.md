# CodeAlpha_CreditScoringModel
A machine learning project that predicts credit risk (good/bad) using Logistic Regression and Random Forest, with model evaluation via Precision, Recall, F1-Score, and ROC-AUC. Built as part of the CodeAlpha ML Internship.

# Credit Scoring Model

Predicts an individual's creditworthiness using classification algorithms, 
built for the CodeAlpha Machine Learning Internship (Task 1).

## Approach
- Data cleaning and preprocessing
- Logistic Regression and Random Forest classifiers
- Evaluation using Precision, Recall, F1-Score, and ROC-AUC

## Results
- Random Forest slightly outperformed Logistic Regression overall (ROC-AUC ~0.64 vs ~0.63)
- Logistic Regression had higher precision; Random Forest had better recall and F1

## Note
The original dataset had no credit-risk label, so a proxy target was created. 
An early version leaked information by including the same columns used to build 
that target, which was identified and corrected — final results reflect the 
leakage-free version.

## Tech
Python, pandas, scikit-learn, matplotlib, seaborn
