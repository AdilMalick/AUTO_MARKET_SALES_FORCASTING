# 🚗 Pakistan Automobile Market Analysis & Sales Forecasting (2014–2024)

A comprehensive **Data Science** and **Machine Learning** project analyzing the **Pakistan Automobile Market** with a primary focus on **Honda Sales** trends from **January 2014 to June 2024**.

This project explores the relationship between automobile sales and macroeconomic indicators such as **Inflation Rate**, **Interest Rate**, and **Petrol Prices**, while building a predictive model using **XGBoost Regression** to forecast Honda vehicle sales.

---

# 📌 Project Objectives

- Analyze Pakistan's automobile market trends.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Study Honda's market performance over time.
- Measure the impact of macroeconomic indicators on automobile sales.
- Engineer time-series features for predictive modeling.
- Forecast Honda sales using Machine Learning.

---

# 📊 Dataset Overview

| Attribute | Details |
|-----------|---------|
| **Dataset** | Pakistan_Auto_Market_Data_2014_2024.xlsx |
| **Worksheet** | Master_Data |
| **Rows** | 126 |
| **Columns** | 12 |
| **Time Period** | January 2014 – June 2024 |
| **Target Variable** | Honda_Sales |

---

# 📂 Dataset Features

## Temporal Variables

- Year
- Month
- Month_Num
- Date

---

## Market Indicators

- Total_Market_Sales
- Total_Avg_Daily_Sales

---

## Honda Performance

- Honda_Sales
- Honda_Market_Share_Pct
- Honda_Avg_Daily_Sales

---

## Macroeconomic Indicators

- Inflation_Rate_Pct
- Interest_Rate_Pct
- Petrol_Price_PKR

---

# 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- OpenPyXL

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Pakistan-Automobile-Market-Analysis.git
```

Navigate to the project directory:

```bash
cd Pakistan-Automobile-Market-Analysis
```

Install the required Python packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Auto_Market_Analysis_Modeling.ipynb
```

---

# 📈 Exploratory Data Analysis (EDA)

The project includes extensive exploratory analysis covering:

- Missing Value Analysis
- Descriptive Statistics
- Monthly Sales Trends
- Yearly Sales Trends
- Correlation Analysis
- Distribution Analysis
- Outlier Detection
- Macroeconomic Trend Visualization
- Honda Market Share Analysis
- Time-Series Visualization

---

# 📊 Key Insights

## Market Performance

- Average monthly automobile sales were approximately **7,379 vehicles**.
- Honda recorded an average monthly sales volume of approximately **2,485 vehicles**.
- Honda maintained an average market share of nearly **33%** throughout the study period.

---

## Economic Trends

### Petrol Prices

Petrol prices increased significantly over the study period:

- **2014:** ~105 PKR/Litre
- **2024:** ~273 PKR/Litre

---

### Interest Rates

Interest rates experienced substantial fluctuations:

- Around **9.9%** during 2014
- Peaked at approximately **22%** during the observed period

Higher financing costs likely reduced automobile purchasing activity.

---

### Inflation

Persistent inflationary pressures influenced:

- Consumer purchasing power
- Vehicle affordability
- Overall automobile demand

---

# 🚀 Feature Engineering

To improve forecasting accuracy, several time-series features were created.

## Lag Features

Historical sales information:

- Honda_Sales_Lag1
- Honda_Sales_Lag2
- Honda_Sales_Lag3

Market history:

- Market_Sales_Lag1
- Market_Sales_Lag2
- Market_Sales_Lag3

---

## Rolling Window Features

Three-month moving averages:

- Honda_Rolling3
- Market_Rolling3

These features smooth seasonal fluctuations while capturing long-term market momentum.

---

# 🤖 Machine Learning Model

The forecasting model uses:

**XGBoost Regressor (XGBRegressor)**

XGBoost was selected due to its:

- High predictive accuracy
- Ability to model nonlinear relationships
- Robust handling of structured tabular datasets
- Strong performance on regression tasks

---

# 🔄 Machine Learning Pipeline

The project follows a complete machine learning workflow:

1. Data Cleaning
2. Exploratory Data Analysis
3. Feature Engineering
4. Data Preprocessing
5. Train-Test Split (Time-Series Aware)
6. Feature Scaling using StandardScaler
7. Model Training
8. Prediction
9. Performance Evaluation

---

# 📏 Model Evaluation Metrics

Model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score (Coefficient of Determination)

---

# 📁 Repository Structure

```
Pakistan-Automobile-Market-Analysis/
│
├── Pakistan_Auto_Market_Data_2014_2024.xlsx
├── Auto_Market_Analysis_Modeling.ipynb
├── README.md
└── LICENSE
```

---

# 🚀 Future Improvements

Potential enhancements include:

- Forecasting multiple automobile brands
- Hyperparameter tuning using GridSearchCV
- Cross-validation for time-series forecasting
- Deployment using Streamlit or Flask
- Interactive Power BI or Tableau dashboard
- Deep Learning models (LSTM/GRU)
- Prophet-based forecasting
- Automated monthly forecasting pipeline

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

Bug reports, suggestions, and feature requests are always appreciated.

---

# 👨‍💻 Author

**Muhammad Adil Ehtisham Malick**

Data Science | Machine Learning | Data Analytics | SQL | Python

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project for educational and research purposes.

---

## ⭐ Support

If you found this project helpful, please consider giving it a **Star ⭐** on GitHub.
