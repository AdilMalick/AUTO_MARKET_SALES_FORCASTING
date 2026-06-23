# 🚗 Pakistan Automotive Market Sales Forecasting (2014-2024)

An intelligent, data-driven machine learning solution designed to analyze and forecast automotive industry sales trends in Pakistan. Utilizing historical data spanning a decade (2014–2024), the system builds predictive models using advanced regression techniques to forecast overall market demand as well as manufacturer-specific (Honda) sales volumes.

This project focuses on identifying macroeconomic and structural features that impact the auto industry, providing actionable insights through feature importance visualizations.

---

## ✨ Features

* **Dual-Target Forecasting:** Implements separate machine learning models to track and predict Total Market Sales alongside specific Honda Sales trends.
* **Advanced Regressor Core:** Leverages **XGBoost (Extreme Gradient Boosting)** for high-accuracy non-linear time series regression.
* **Feature Engineering & Preprocessing:** Handles complex time-based metrics, null value filtering, and robust feature scaling using `StandardScaler`.
* **Cross-Validation Evaluation:** Uses multi-fold cross-validation (`cross_val_score`) to verify model stability and eliminate overfitting.
* **Feature Importance Analytics:** Automatically extracts and plots feature weights to reveal which exact economic factors drive vehicle sales in Pakistan.
* **Comprehensive Metrics:** Outputs industry-standard performance indicators including Mean Absolute Error (MAE), Mean Squared Error (MSE), and $R^2$ Score.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (`train_test_split`, `StandardScaler`, `cross_val_score`)
* **Core Predictive Model:** XGBoost (`XGBRegressor`)
* **Data Visualization:** Matplotlib, Seaborn

---

## 📊 Feature Set & Architecture

The forecasting models evaluate historical market data based on multiple structural features:
* **Historical Benchmarks:** Previous months' registration numbers, macroeconomic indicators, and historical monthly baseline patterns.
* **Temporal Adjustments:** Normalized dates, cyclic month sequences (`Month_Num`), and yearly intervals.

### Model Split:
1. **Model 1 (Total Market Sales):** Predicts the overall performance and sales capacity of the entire Pakistani automotive industry.
2. **Model 2 (Honda Sales):** Focuses explicitly on brand-specific performance, micro-trends, and market share capturing for Honda.

### Libraries:
pip install pandas numpy matplotlib seaborn xgboost scikit-learn openpyxl

---

## Adil Ehtisham Malik - Lead Developer / Data Scientist
