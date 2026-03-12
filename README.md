# Oil Price Time Series Forecasting

### ARIMA vs Gradient Boosting


> **Name** : Lohith
>
> **Module** : Time Series Modelling Case Study

This project investigates **forecasting daily crude oil prices** using both **classical statistical models** and **machine learning approaches**.

The objective is to analyse the time-series structure of oil prices and evaluate whether more complex forecasting models improve predictive performance compared with simple benchmark methods.

---

# Project Overview

The workflow follows a standard **time series modelling pipeline**:

1. Exploratory Data Analysis
2. Stationarity Testing
3. ARIMA Model Development
4. Residual Diagnostics
5. Alternative Machine Learning Model
6. Model Comparison
7. 24-Month Future Forecast

Both **ARIMA** and **Gradient Boosting** models are implemented and compared against **baseline forecasting methods**.

---
```

**data**
Contains the oil price dataset used for modelling.

**notebook**
The main Jupyter Notebook containing the full analysis and forecasting workflow.

**figures**
All plots produced by the notebook are automatically saved here.

---

# Dataset

The dataset contains **daily oil price observations from 2024 to 2026**.

| Attribute    | Value               |
| ------------ | ------------------- |
| Observations | 500                 |
| Frequency    | Daily               |
| Variable     | Oil Price (USD)     |
| Date Range   | Sep 2024 – Feb 2026 |

---

# Methodology

## Exploratory Data Analysis

Initial analysis was performed to understand the behaviour of the time series:

* time series visualisation
* distribution analysis
* boxplots
* rolling mean and rolling standard deviation
* monthly aggregation trends

These steps help identify volatility patterns and long-term movement in the data.

---

## Stationarity Testing

Time series models such as ARIMA require stationary data.

Stationarity was evaluated using:

* **Augmented Dickey–Fuller (ADF) Test**
* **KPSS Test**
* **First Differencing**
* **ACF and PACF Analysis**

The original oil price series was found to be **non-stationary**, requiring differencing before modelling.

---

# Forecasting Models

## ARIMA Model

A classical **Autoregressive Integrated Moving Average (ARIMA)** model was implemented.

Model parameters were selected using a **full grid search**:

```
p = 0–8
d = 0–2
q = 0–8
```

The best model according to AIC was **ARIMA(4,2,8)**.

Model evaluation included:

* RMSE
* MAE
* residual diagnostics
* Ljung–Box test
* forecast confidence intervals

---

## Gradient Boosting Model

As an alternative approach, a **Gradient Boosting Regressor** was implemented.

The time series was converted into a supervised learning problem using:

* lag features
* rolling mean features
* rolling standard deviation features
* momentum features

Model hyperparameters were tuned using **TimeSeriesSplit cross-validation**.

Feature importance analysis was performed to understand which lag variables contributed most to forecasting performance.

---

# Baseline Models

To evaluate whether advanced models provide real improvement, several simple benchmarks were included:

* **Naive Forecast**
* **Mean Forecast**
* **Drift Forecast**

These baselines provide a practical reference for forecasting accuracy.

---

# Model Evaluation

Models were evaluated using a **chronological train/test split**.

Evaluation metrics:

* Root Mean Squared Error (RMSE)
* Mean Absolute Error (MAE)

Results showed that the **drift benchmark achieved the lowest RMSE**, highlighting that simple trend continuation can sometimes outperform more complex models.

---

# Residual Diagnostics

Residual analysis was conducted to validate the ARIMA model:

* residual time series plot
* histogram and distribution analysis
* QQ plot
* autocorrelation of residuals
* Ljung–Box test for remaining autocorrelation

These diagnostics help determine whether the model adequately captures the time series structure.

---

# Future Forecasting

Both models were used to generate **24-month future forecasts**.

Forecast outputs include:

* predicted price trajectory
* confidence intervals
* comparison between ARIMA, Gradient Boosting, and drift forecasts

---

# Key Findings

Key insights from the analysis include:

* The oil price series exhibits strong non-stationary behaviour.
* Differencing significantly improves stationarity.
* ARIMA selected by AIC does not outperform the drift benchmark on the test set.
* Gradient Boosting provides flexible modelling through lag features but does not significantly improve forecasting accuracy.
* Simple benchmark models can remain competitive for financial time series forecasting.

