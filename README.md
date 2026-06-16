# Credit Risk Modelling and Loan Default Prediction

## Project Overview

This project focuses on building a Credit Risk Modelling system to help banks identify potential loan defaulters before approving a loan application. Using a dataset of 20,000 borrower records, the objective is to analyze customer financial and credit information and predict whether a borrower is likely to repay the loan or default.

By applying data analysis and machine learning techniques, the project demonstrates how financial institutions can make more informed lending decisions, reduce credit risk, and improve overall portfolio quality.

## Dataset Information

The dataset contains borrower-related information, including:

* Age
* Annual Income
* Monthly Income
* Debt-to-Income Ratio
* Credit Score
* Loan Amount
* Interest Rate
* Loan Term
* Monthly Installment
* Number of Open Accounts
* Total Credit Limit
* Current Balance
* Delinquency History
* Public Records
* Number of Delinquencies

The target variable indicates whether the borrower successfully repaid the loan or defaulted.

## Methodology

### 1. Data Cleaning and Preparation

The dataset was examined for missing values, inconsistencies, and extreme observations. Outliers were identified using the Interquartile Range (IQR) method and treated where necessary through percentile capping.

### 2. Exploratory Data Analysis (EDA)

Various statistical and visualization techniques were used to better understand the data, including:

* Descriptive statistics
* Distribution analysis
* Skewness assessment
* Correlation analysis
* Boxplots and scatter plots

### 3. Feature Engineering

Categorical variables were transformed into machine-readable formats using one-hot encoding. Additional features, such as grade scores, were also created to improve model performance.

### 4. Machine Learning Models

Three classification models were developed and compared:

* Logistic Regression
* Decision Tree
* Random Forest

### 5. Model Evaluation

The performance of each model was assessed using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix

### 6. Feature Importance Analysis

The most influential variables affecting loan repayment behavior were identified and analyzed to better understand borrower risk.

### 7. Loan Decision Support System

A simple decision-support framework was developed to estimate the probability of loan repayment for a new applicant and recommend whether the loan should be:

* Approved
* Approved with Conditions
* Rejected

## Conclusion

The project demonstrates how machine learning can be used to support credit risk assessment and loan approval decisions. Among the models tested, the best-performing model can assist banks in identifying high-risk borrowers while improving the efficiency and consistency of the lending process.

## Author
Dr Ravi Kumar R
Ravi Kumar
Indian Institute of Technology Kanpur (IIT Kanpur)
