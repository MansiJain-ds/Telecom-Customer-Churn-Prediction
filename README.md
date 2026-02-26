#  Customer Churn Prediction using Machine Learning

##  Project Overview

Customer churn is a major challenge in the telecom industry. Retaining existing customers is significantly more cost-effective than acquiring new ones.

This project builds a machine learning model to predict whether a customer is likely to churn based on demographic details, service usage patterns, and billing information.

The objective is to identify high-risk customers and provide actionable business insights to improve retention strategies.

---

##  Problem Statement

The goal of this project is to:

- Predict customer churn (0 = No, 1 = Yes)
- Identify key factors influencing churn
- Compare multiple machine learning models
- Provide business-driven recommendations

---

##  Dataset Information

The dataset contains telecom customer details including:

- Customer demographics
- Service subscriptions (Internet, Phone, Streaming, etc.)
- Contract type
- Monthly & Total charges
- Tenure
- Churn status (Target Variable)

Target Variable:
**Churn Value (0 = No Churn, 1 = Churn)**

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

##  Data Preprocessing Steps

- Removed irrelevant columns (CustomerID, Churn Reason, Location data)
- Handled missing values
- Converted categorical variables using One-Hot Encoding
- Feature scaling using StandardScaler
- Train-Test split (80%-20%)

---

##  Models Implemented

1. Logistic Regression  
2. Random Forest Classifier  

Both models were evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- ROC-AUC Score

---

##  Model Performance

| Model                | Accuracy |
|----------------------|----------|
| Logistic Regression  | 86.3%    |
| Random Forest        | 92.19%   |

**ROC-AUC Score: 0.96**

Random Forest outperformed Logistic Regression due to its ability to capture non-linear relationships and feature interactions.

---

##  Key Insights

- Customers with short tenure are more likely to churn.
- Month-to-month contract customers have higher churn probability.
- High monthly charges increase churn risk.
- Long-term contract customers are more stable.

---

##  Business Impact

This predictive model can help telecom companies:

- Identify high-risk customers early
- Implement targeted retention strategies
- Reduce customer acquisition cost
- Improve Customer Lifetime Value (CLV)
- Increase overall profitability

Even a small reduction in churn rate can significantly increase revenue retention.

---

## Future Improvements

- Hyperparameter tuning for performance optimization
- Handling class imbalance using SMOTE
- Model deployment using Streamlit
- Integration with real-time CRM systems

---

##  Conclusion

This project demonstrates a complete end-to-end machine learning workflow from data preprocessing to business interpretation.

The Random Forest model achieved strong predictive performance and can be effectively used to support customer retention strategies in the telecom industry.

---

##  Author
Mansi  
AI & Data Science Student  
Machine Learning | Data Analytics | Python | SQL

Mansi  
AI & Data Science Student  
Machine Learning | Data Analytics | Python | SQL
