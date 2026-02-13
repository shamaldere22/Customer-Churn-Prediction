# Customer Churn Prediction 📊

## Project Overview
This project predicts customer churn for a telecom company using various Machine Learning algorithms. It follows the complete data science lifecycle from EDA to Model Tuning.

## Key Features
- **Data Preprocessing:** Handled duplicates, missing values, and scaled numerical features using `StandardScaler`.
- **Exploratory Data Analysis (EDA):** Used histograms, boxplots, and correlation heatmaps to understand data distribution.
- **Handling Class Imbalance:** Applied **SMOTE** (Synthetic Minority Over-sampling Technique) to balance the target classes.
- **Model Comparison:** Evaluated multiple models including Logistic Regression, Random Forest, XGBoost, and KNN.
- **Hyperparameter Tuning:** Optimized models using **GridSearchCV** to achieve the best performance.

## Results
- **Best Model:** Logistic Regression (after tuning)
- **Accuracy:** 80.5%
- **ROC AUC Score:** 0.836

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, XGBoost, Imbalanced-learn
