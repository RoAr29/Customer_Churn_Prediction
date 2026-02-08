# Customer Churn Prediction (Telecom)

## Overview
This project predicts whether a telecom customer is likely to churn based on customer behaviour, service usage, and contract details.

The focus of the project is not only prediction accuracy, but also **understanding why customers churn** and making **business-aligned model decisions**.

---

## Dataset
- Telco Customer Churn dataset (IBM)
- 7,043 customers
- 21 features
- Target variable: `Churn` (Yes / No)

---

## Key Insights from EDA
- New customers churn significantly more than long-tenure customers
- Month-to-month contracts have the highest churn rate
- Fiber optic users churn more than DSL or non-internet users
- Customers with higher monthly charges are more likely to churn

These insights guided feature selection and model choice.

---

## Modeling Approach
- Data cleaning and preprocessing
- One-hot encoding for categorical variables
- Train–test split with stratification
- Baseline model: **Logistic Regression**
- Random Forest evaluated for comparison

---

## Model Performance (Logistic Regression)
- ROC AUC: **0.84**
- Recall (Churn): **0.79**
- Strong alignment between model coefficients and EDA findings

Logistic Regression was chosen as the final model due to:
- Better recall for churners
- Higher ROC AUC
- Clear interpretability
- Business suitability

---

## Business Use Case
The model can help telecom companies:
- Identify high-risk customers early
- Design targeted retention strategies
- Reduce revenue loss due to churn

---

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Jupyter Notebook

---

## Future Improvements
- Threshold tuning based on business cost
- Model deployment using Streamlit
- Time-based churn prediction

---

## Author
- Srushti Agrawal
