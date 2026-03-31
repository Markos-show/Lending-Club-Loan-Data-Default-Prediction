# Lending-Club-Loan-Data-Default-Prediction
End-to-end credit risk modeling using Lending Club data with Random Forest, threshold optimization, and business-oriented risk segmentation strategy.
# Lending Club Risk Analytics – Credit Risk Modeling

## Overview

This project develops a machine learning-based credit risk model using Lending Club loan data. The objective is to predict borrower default risk and translate model predictions into practical lending decisions.

The analysis focuses not only on model performance but also on **business-oriented decision policies**, simulating how financial institutions manage credit risk in real-world lending portfolios.

---

## Business Problem

Lenders must balance:

* minimizing credit losses
* maintaining high approval rates
* supporting portfolio growth
* managing risk exposure

Instead of rejecting all risky applicants, real-world lenders typically **decline only the highest-risk segment** while approving the majority of borrowers. This project replicates that strategy using machine learning.

---

## Dataset

The project uses publicly available Lending Club loan data, containing:

* borrower financial information
* loan characteristics
* credit behavior indicators
* repayment outcomes

Target variable:

* **1** → Default
* **0** → Fully paid

---

## Methodology

### 1. Data Preparation

* Feature selection
* Missing value handling
* Train/test split

### 2. Models

* Logistic Regression (baseline)
* Random Forest (primary model)

### 3. Evaluation Metrics

* ROC-AUC
* Log Loss
* Precision / Recall
* Confusion Matrix

### 4. Decision Policy

Borrowers are ranked by predicted default probability.
Only the **highest-risk segment** is declined, while the remaining applicants are approved.

---

## Business-Oriented Metrics

Model performance is evaluated using operational metrics:

* Approval rate
* Defaults prevented
* Defaults missed
* Good customers rejected
* Default capture rate

These metrics reflect real lending decision impact.

---

## Feature Importance

Permutation feature importance is used to identify key drivers of default risk by measuring performance degradation when features are shuffled.

---

## Key Insights

* Random Forest outperformed Logistic Regression
* Model achieved ~0.70 ROC-AUC, typical for credit risk problems
* Risk segmentation strategy maintains high approval rate
* Model successfully identifies highest-risk borrowers
* Feature importance aligns with financial intuition

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## Project Structure

```
Lending-Club-Risk-Analytics/
│
├── LendingClubLoanData.ipynb
├── README.md
└── requirements.txt
```

---

## Skills Demonstrated

* Credit risk modeling
* Machine learning classification
* Business-oriented analytics
* Decision threshold optimization
* Risk segmentation strategy
* Model evaluation
* Feature importance interpretation

---

## Business Relevance

This project simulates workflows used in:

* retail banking
* consumer lending
* fintech credit platforms
* risk analytics teams

---

## Author: Marko Stojchev

Portfolio project demonstrating applied credit risk modeling and business-driven machine learning decisioning.
