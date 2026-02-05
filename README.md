# Eco Project — Automated Data & Time-Series Pipeline

This project implements an automated data science workflow that performs both **tabular regression analysis** and **time-series modeling** on multiple datasets in a single pipeline.

---

## What the project does

For each dataset (`Book1.csv`, `Book2.csv`), the system automatically:

---

### 1) Tabular Machine Learning (Regression)
- Detects a suitable numeric target column automatically  
- Handles missing values for numeric and categorical features  
- Applies one-hot encoding to categorical variables  
- Trains and compares:
  - Linear Regression  
  - Random Forest Regressor  
- Reports performance using:
  - RMSE  
  - MAE  
  - R²  
- Plots predicted vs actual results

---

### 2) Time-Series Analysis
If a date/time column is detected, the pipeline:
- Converts it to a proper datetime index  
- Performs **seasonal decomposition**  
- Runs the **ADF test** to check stationarity  
- Fits an **ARIMA(1,1,1)** model  
- Generates short-term forecasts with confidence intervals  


Expected input files:
Book1.csv
Book2.csv

---

## Tools used
- pandas  
- numpy  
- scikit-learn  
- statsmodels  
- matplotlib  
- seaborn  

---

## Purpose of the project
This project demonstrates how a single automated pipeline can:
- Clean real-world data  
- Perform supervised learning  
- Analyze temporal patterns  
- Produce quantitative forecasts  

It is designed as a general-purpose analytics engine rather than a dataset-specific model.

---

## How to run

```bash
pip install -r requirements.txt
python main.py