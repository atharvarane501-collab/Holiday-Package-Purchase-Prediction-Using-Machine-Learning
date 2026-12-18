# Holiday Package Purchase Prediction Using Machine Learning

## Project Overview

This project focuses on predicting whether a customer is likely to purchase a holiday package using Machine Learning classification algorithms.

The objective is to help Trips & Travel.com improve its marketing strategy by identifying potential customers and making marketing campaigns more efficient.

## Business Problem

Trips & Travel.com wants to introduce a new Wellness Tourism Package. Previously, customers were contacted randomly, resulting in high marketing expenditure.

This project uses historical customer information to predict purchase behaviour and help the company identify potential customers.

## Project Objectives

- Analyze customer demographics and travel preferences.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values and inconsistent categorical data.
- Perform feature engineering.
- Apply data preprocessing and feature transformation.
- Train and compare multiple Machine Learning models.
- Perform Random Forest hyperparameter tuning.
- Evaluate model performance using classification metrics and ROC curves.

## Dataset

**Dataset:** Holiday Package Purchase Prediction

**Source:** Kaggle – Susant4learning

The dataset contains:
- 4,888 customer records.
- 20 columns.
- Customer demographic information.
- Travel preferences.
- Customer behaviour and package purchase information.

Dataset Target Variable: `ProdTaken`

- 0 – Customer did not purchase a package.
- 1 – Customer purchased a package.

Dataset: https://www.kaggle.com/datasets/susant4learning/holiday-package-purchase-prediction

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Collection
Collected the holiday package purchase dataset from Kaggle.

### 2. Data Cleaning
- Checked missing values.
- Handled inconsistent categorical values.
- Applied median and mode imputation strategies.

### 3. Exploratory Data Analysis
Analyzed numerical and categorical features to understand customer characteristics and purchasing behaviour.

### 4. Feature Engineering
Created a new feature:

`TotalVisiting = NumberOfChildrenVisiting + NumberOfPersonVisiting`

Removed the original columns after creating the combined feature.

### 5. Data Preprocessing
- Train-test splitting.
- One-Hot Encoding.
- Standard Scaling.
- ColumnTransformer.

### 6. Model Building

Implemented the following classification algorithms:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier

### 7. Hyperparameter Tuning

Used RandomizedSearchCV with cross-validation to optimize Random Forest model parameters.

### 8. Model Evaluation

Used the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- ROC Curve

## Project Structure

```text
holiday-package-purchase-prediction/
│
├── Holiday Package Prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── images/
    └── auc.png
```

## Key Learnings

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Feature engineering.
- Categorical encoding and feature scaling.
- Classification algorithms.
- Model comparison.
- Hyperparameter optimization.
- Model evaluation.

## Future Improvements

- Deploy the trained model using Streamlit or Flask.
- Build an interactive customer prediction dashboard.
- Improve model performance through advanced feature engineering.
- Apply class imbalance handling techniques.
- Develop a complete end-to-end Machine Learning application.

## Author

**Atharva Rane**

B.Tech Computer Science & Engineering

GitHub: github.com/atharvarane501-collab

LinkedIn: linkedin.com/in/atharva501

---

If you find this project useful, feel free to explore the repository!
