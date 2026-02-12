
# Credit Card Fraud Detection using Decision Trees and Random Forest

## Project Description
This project focuses on detecting fraudulent credit card transactions using tree-based machine learning models.
Due to the high economic impact of fraud and the strong class imbalance present in real-world financial data, the goal is to build a robust model that prioritizes effective fraud detection.

The project uses a Decision Tree as an interpretable baseline model and a Random Forest model to improve stability and generalization through an ensemble approach.

---

## Dataset
- Source: Kaggle – Credit Card Fraud Detection Dataset (ULB)
- Type: Real-world anonymized data
- Observations: 284,807 transactions
- Fraud cases: 492
- Target variable: `Class`
  - `0` → Legitimate transaction
  - `1` → Fraudulent transaction

Most predictor variables (`V1`–`V28`) correspond to components obtained through PCA.
The variables `Time` and `Amount` are original features and were not transformed.

---

## Methodology
1. Exploratory Data Analysis (EDA)
2. Data preprocessing and stratified train-test split
3. Decision Tree training and evaluation
4. Random Forest training and evaluation
5. Model interpretation using feature importance
6. Performance evaluation using metrics suitable for imbalanced data

---

## Models Used
- Decision Tree
- Random Forest

Tree-based models were selected because they:
- Capture non-linear relationships
- Do not require feature scaling
- Perform well on imbalanced classification problems

---

## Evaluation Metrics
Due to the strong class imbalance in the dataset, model performance is primarily evaluated using:
- Recall (fraud class)
- Precision
- F1-score
- ROC-AUC

Accuracy is reported for reference purposes only and is not used as the main performance indicator.

---

## Key Results
- The Random Forest model achieved a ROC-AUC ≈ 0.93, indicating excellent discrimination capability.
- High precision was obtained in fraud detection, reducing false alerts.
- Recall improved compared to a single Decision Tree, decreasing the number of undetected fraud cases.
- Feature importance analysis showed that a subset of PCA components concentrates most of the predictive power.

---

## Limitations
- The dataset presents an extreme class imbalance.
- PCA-transformed variables limit direct interpretability.
- No exhaustive hyperparameter optimization was performed.

---

## Future Work
- Hyperparameter optimization using GridSearch or RandomizedSearch
- Decision threshold tuning based on business risk appetite
- Additional evaluation using Precision-Recall curves
- Comparison with more advanced models such as Gradient Boosting or XGBoost
- Performance evaluation in near real-time scenarios

---

## Tools & Libraries
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

**Immani Trejo**  
Data Science | Analytics | IT Background  
Experience in data analysis, applied statistics, and Python-based modeling.

---
⭐ **Recruiter Note**  
This project demonstrates the application of tree-based machine learning models to a real-world financial fraud detection problem, highlighting proper metric selection, model interpretation, and business-oriented decision making.
