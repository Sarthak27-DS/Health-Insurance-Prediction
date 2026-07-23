# Health Insurance Premium Prediction

A machine learning project that predicts health insurance premiums based on user demographic and health-related data. The model uses **Linear Regression** and **XGBoost**, achieving an R² score of **98–99%** on the test set.

## 📌 Overview

Health insurance premiums are influenced by multiple factors such as age, BMI, smoking habits, and medical history. This project builds a predictive model that estimates premium costs from these user attributes, helping demonstrate how data-driven approaches can support pricing decisions in the insurance industry.

## 🎯 Problem Statement

Manually estimating insurance premiums based on individual risk factors is time-consuming and prone to inconsistency. This project frames premium estimation as a regression problem, training models on historical user data to accurately predict premium amounts for new users.

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib/Seaborn (for EDA & visualization)

## 🔍 Approach

1. **Data Preprocessing** — Handled missing values, encoded categorical variables, and scaled numerical features.
2. **Exploratory Data Analysis (EDA)** — Analyzed relationships between features (age, BMI, smoking status, etc.) and premium amounts to identify key predictors.
3. **Feature Engineering** — Created/transformed features to improve model performance.
4. **Model Building** — Trained and compared two models:
   - Linear Regression
   - XGBoost Regressor
5. **Model Evaluation** — Evaluated models using R² score on the test set.

## 📈 Results

| Model              | R² Score (Test Set) |
|---------------------|---------------------|
| Linear Regression   | 98–99%              |
| XGBoost             | 99%

> **Note:** The reported accuracy refers to the R² score (coefficient of determination), a standard metric for evaluating regression model performance — not classification accuracy.

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt

# Run the notebook/script
jupyter notebook health_insurance_prediction.ipynb
```


## 🔮 Future Improvements

- Experiment with additional models (Random Forest, LightGBM, CatBoost)
- Hyperparameter tuning for XGBoost
- Deploy the model as a web app using Flask/Streamlit
- Add cross-validation for more robust performance evaluation

## 👤 Author

**Sarthak Gatkal**
📧 sarthakgatkal09@gmail.com
---
⭐ If you found this project useful, consider giving it a star!
