# Customer Churn Prediction Using Machine Learning

## Project Overview
This project aims to predict whether a telecom customer is likely to leave the company (churn) using machine learning classification algorithms.

The project compares five models: Logistic Regression, Decision Tree, Random Forest, XGBoost, and CatBoost. It also includes hyperparameter tuning and classification threshold optimization to improve model performance.

## Dataset
- **Dataset:** IBM Telco Customer Churn
- **Total records:** 7,043
- **Features:** 19 input features after excluding customer ID
- **Target:** Churn (Yes/No)

## Project Workflow
1. Data cleaning and preprocessing
2. Exploratory Data Analysis (EDA)
3. Stratified train-test split
4. Feature scaling and categorical encoding
5. Training five classification models
6. Stratified 5-fold cross-validation
7. Hyperparameter tuning of selected models
8. Classification threshold optimization using out-of-fold predictions
9. Final test-set evaluation
10. CatBoost feature importance analysis

## Models Evaluated
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- CatBoost

## Final Model Results

CatBoost was selected as the final model based on its overall balance of classification performance.

| Metric | Test Result |
|---|---:|
| Accuracy | 78.42% |
| Precision | 57.58% |
| Recall | 71.12% |
| F1-score | 63.64% |
| ROC-AUC | 84.71% |
| PR-AUC | 67.36% |

**Selected classification threshold:** 0.60

XGBoost achieved slightly higher recall (76.20%) and ROC-AUC (84.74%), making it another competitive model.

## Feature Importance

The most influential features according to CatBoost's feature importance were:
- Contract
- Tenure
- Internet Service
- Monthly Charges
- Total Charges
- Online Security

These importance scores indicate how much the model relied on each feature. They do not establish causal relationships.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- CatBoost
- Google Colab

## Limitations
- The model was developed using a single publicly available telecom dataset.
- Model performance may differ on data from other telecom companies.
- The classification threshold reflects the evaluation objective and may need adjustment based on actual business costs.
- Feature importance does not explain causal relationships.

## Future Scope
- Evaluate the model on additional customer datasets.
- Explore probability calibration.
- Test the model in a real-world customer retention workflow.


