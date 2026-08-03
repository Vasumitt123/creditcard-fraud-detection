# Credit Card Fraud Detection

Project Overview-

This project demonstrates exploratory data analysis and a simple machine learning workflow to detect credit card fraud using the provided dataset. It includes data preprocessing, feature exploration, model training, and evaluation in the Jupyter notebook.

Files-
code.ipynb — main Jupyter notebook with analysis, preprocessing, modeling, and evaluation.
creditcard.csv — dataset (original source: Kaggle credit card fraud detection).

Dataset-
The dataset contains credit card transactions with a severe class imbalance (fraudulent vs. legitimate). Typical columns:

Time — seconds elapsed between each transaction and the first transaction in the dataset.
V1...V28 — PCA components (anonymized features).
Amount — transaction amount.
Class — target (0 = legitimate, 1 = fraud).

Notebook summary-
Data loading and initial checks (missing values, class distribution).
Exploratory data analysis (distributions, correlations, fraud patterns).
Preprocessing (scaling, train/test split, handling imbalance).
Modeling (model such as Logistic Regression)
