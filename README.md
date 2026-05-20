# Abiha-
CT-583: Tools and Techniques for Data Science

Assignment No-2

Python Scikit-learn XGBoost

Project Overview

This project was completed as part of the CT-583 end-of-term technical challenge. The objective of the assignment is to build a machine learning model that predicts whether a person earns more than $50K per year using the UCI Adult Census Income dataset.

The notebook includes the complete workflow starting from data loading and preprocessing to model training, evaluation, fairness analysis, and feature importance interpretation.

Open in Google Colab (https://colab.research.google.com/gist/mariumpg4400099-dot/f66d014e0f83a6ce82ecf3c98dbf439b/abiha-code-assignment-2.ipynb)
dataset

UCI Adult Census Income Dataset available through OpenML.

Approximately 48,000 records

14 input features

Binary classification target:

50K income

<=50K income
The dataset is loaded directly inside the notebook using Scikit-learn.

Main Tasks Covered

Data cleaning and preprocessing
Exploratory Data Analysis (EDA)
Feature engineering
Logistic Regression model
Random Forest model
XGBoost model
Hyperparameter tuning
Model evaluation using multiple metrics
Fairness and bias analysis
Failure case analysis
Feature importance visualization
Feature Engineering

Additional features were created from the original dataset, including:

Age groups
Net capital gain/loss
Working hour categories
Education-age interaction feature
Fairness Analysis

The model performance was compared across different demographic groups including gender and race to identify possible bias in predictions.

How to Run

Option 1 — Google Colab

Open the notebook using the Colab badge
Click Runtime → Run All
Wait for all cells to execute
