# Eco Project — Automated Data & Time-Series Pipeline

An automated data science workflow that performs both **tabular regression analysis** and **time-series modeling** on multiple datasets in a single pipeline.

**Input:** `Book1.csv`, `Book2.csv`
**Goal:** Clean data, run supervised regression, and forecast temporal patterns automatically
**Type:** General-purpose analytics engine (regression + time series)

---

## Approach

For each dataset, the pipeline runs two stages automatically:

### 1. Tabular Machine Learning (Regression)
- Detects a suitable numeric target column automatically
- Handles missing values for numeric and categorical features
- Applies one-hot encoding to categorical variables
- Trains and compares:
  - Linear Regression
  - Random Forest Regressor
- Reports performance using RMSE, MAE, and R²
- Plots predicted vs. actual results

### 2. Time-Series Analysis
If a date/time column is detected, the pipeline:
- Converts it to a proper datetime index
- Performs **seasonal decomposition**
- Runs the **ADF test** for stationarity
- Fits an **ARIMA(1,1,1)** model
- Generates short-term forecasts with confidence intervals

---

## Purpose

Demonstrates how a single automated pipeline can clean real-world data, perform supervised learning, analyze temporal patterns, and produce quantitative forecasts — designed as a general-purpose analytics engine rather than a dataset-specific model.

---

## How to run

```bash
pip install -r requirements.txt
python "eco project.py"
```

**Inputs expected:** `Book1.csv`, `Book2.csv` in the project folder.