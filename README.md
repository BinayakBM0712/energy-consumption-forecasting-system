# Energy Consumption Forecasting & Optimization System

## Project Overview

This project focuses on analyzing and forecasting household energy consumption using time-series sensor data and machine learning. The objective is to identify consumption patterns, engineer predictive features, build forecasting models, and create an operational analytics dashboard for decision-making.

The project follows a complete machine learning lifecycle:

* Data Understanding & Exploratory Analysis
* Time-Series Feature Engineering
* Predictive Modeling
* Model Evaluation & Optimization
* Forecast Visualization
* Operational Dashboard Development using Power BI

---

## Dataset

**Dataset:** Appliances Energy Prediction Dataset

The dataset contains:

* Appliance energy consumption (Wh)
* Lighting energy consumption (Wh)
* Indoor temperature measurements from multiple rooms
* Indoor humidity measurements from multiple rooms
* Outdoor weather variables
* Time-based observations recorded every 10 minutes

Dataset size:

* 19,735 observations
* 29 original features

---


## Dashboard Preview

![Dashboard](screenshots/dashboard.png)


---

## Business Problem

Energy consumption patterns are highly dynamic and influenced by environmental conditions, time of day, and historical usage behavior.

The goal is to:

* Predict future appliance energy consumption
* Understand key factors affecting energy demand
* Identify high-consumption periods
* Support operational energy optimization through analytics

---

## Feature Engineering

Several time-series features were engineered to improve forecasting performance.

### Time Features

* Hour
* Day
* Month
* Weekday
* Weekend Indicator

### Cyclical Time Encoding

* Hour Sin
* Hour Cos

### Lag Features

* Lag 10 Minutes
* Lag 20 Minutes
* Lag 30 Minutes
* Lag 1 Hour
* Lag 2 Hours

### Rolling Statistics

* 1 Hour Rolling Mean
* 3 Hour Rolling Mean
* 1 Hour Rolling Standard Deviation

These engineered features significantly improved model performance.

---

## Machine Learning Models

### 1. Linear Regression

Used as a baseline forecasting model.

**Performance**

* R² Score: 0.66

---

### 2. Random Forest Regressor

Captured nonlinear relationships and temporal dependencies.

**Performance**

* R² Score: 0.72

---

### 3. Enhanced Random Forest

Added advanced time-series features.

**Performance**

* R² Score: 0.81

---

### 4. XGBoost Regressor (Best Model)

Provided the strongest forecasting performance.

**Performance**

* R² Score: 0.83
* MAE: 20.26 Wh

---

## Key Findings

### Most Important Predictive Features

* Lag 10 Minutes
* Rolling Mean (1 Hour)
* Rolling Standard Deviation
* Lag 20 Minutes
* Lag 30 Minutes
* Hour of Day

### Insights

* Historical energy consumption is the strongest predictor of future demand.
* Energy usage follows clear daily behavioral patterns.
* Rolling statistics significantly improve forecasting performance.
* Nonlinear ensemble methods outperform simple linear models.

---

## Power BI Dashboard

The project includes an interactive operational analytics dashboard featuring:

### KPI Monitoring

* Average Actual Energy
* Average Predicted Energy
* Forecast Accuracy
* Average Error
* Maximum Energy Consumption

### Forecasting Analytics

* Actual vs Predicted Energy Consumption
* Interactive Time Filtering

### Model Insights

* XGBoost Feature Importance
* High Consumption Event Distribution

---

## Technology Stack

### Data Processing

* Python
* Pandas
* NumPy

### Visualization

* Matplotlib
* Power BI

### Machine Learning

* Scikit-Learn
* XGBoost

### Development Environment

* Jupyter Notebook
* VS Code

---

## Project Structure

```text
Energy-Consumption-Forecasting-System/
│
├── data/
├── notebooks/
├── outputs/
├── dashboard/
├── screenshots/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Future Improvements

* Hyperparameter optimization using Grid Search
* Real-time forecasting pipeline
* Streamlit deployment
* Anomaly detection system
* Automated energy optimization recommendations

---

## Author

Binayak Bal

Biomedical Engineering | Data Science & Machine Learning

Focused on predictive analytics, operational intelligence, and machine learning applications in real-world systems.
