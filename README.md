# 📝 Medical Insurance Cost Prediction using Regression & Regularization

A complete Machine Learning project that predicts medical insurance costs based on demographic and lifestyle factors using **Linear Regression**, **Ridge (L2)**, and **Lasso (L1)** regularization. This project demonstrates the complete regression workflow—from loading and preprocessing the dataset to extracting real-world business insights.

---

## 📌 Project Overview

This project performs the following tasks:

- Loads a medical insurance dataset from a CSV file.
- Preprocesses categorical variables using **One-Hot Encoding**.
- Splits the dataset into training and testing sets.
- Scales numerical features to prevent data leakage using **StandardScaler**.
- Trains **Linear Regression**, **Ridge**, and **Lasso** models.
- Evaluates the models using R-squared and RMSE.
- Extracts feature coefficients to identify the biggest drivers of medical costs.
- Visualizes actual vs. predicted charges.

---

## 🚀 Features

- Data preprocessing (One-Hot Encoding & Dummy Variables)
- Feature Scaling (Standardization)
- Multiple Regression Models (Linear, Ridge, Lasso)
- Train/Test split for reliable evaluation
- Model performance calculation (R² & RMSE)
- Feature Importance ranking
- Actual vs. Predicted Scatter Plot visualization

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
  - StandardScaler
  - LinearRegression, Ridge, Lasso
  - train_test_split
  - r2_score, root_mean_squared_error

---

## 📂 Project Structure
   - medical_insuarance_predictor.ipynb               # Jupyter Notebook
   - insurance.csv                                    # Dataset
   - README.md                                        # Project documentation
     
---

## ▶️ Running the Project

- Open the Jupyter Notebook:
bash - jupyter note

- Open:
 bash - medical_insuarance_predictor.ipynb

- Run all cells in order.

---

## 📊 Machine Learning Workflow
- Dataset
  - │
  - ▼
- One-Hot Encoding
  - │
  - ▼
- Train-Test Split
  - │
  - ▼
- Feature Scaling (StandardScaler)
  - │
  - ▼
- Linear / Ridge / Lasso Regression
  - │
  - ▼
- Prediction
  - │
  - ▼
- Evaluation (R² / RMSE) & Insights

---

## 📈 Model Evaluation

- The notebook evaluates the models using:

- R-squared (R²) Score: ~0.783 for all models.

- Root Mean Squared Error (RMSE): ~$5,796.

- These metrics prove the models explain approximately 78.3% of the variance in the unseen test data.

---

## 📚 Concepts Covered

- Regression Analysis

- Data Preprocessing & Cleaning

- One-Hot Encoding & Dummy Variable Trap

- Feature Scaling & Data Leakage Prevention
  
- L1 (Lasso) and L2 (Ridge) Regularization
  
- Overfitting vs. Underfitting

- Model Training & Evaluation

- Feature Importance
  
---

## 📄 License

- This project is intended for educational and learning purposes.
