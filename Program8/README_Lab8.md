# Lab 8 – Time Series Analysis and Forecasting

## Overview
This notebook demonstrates time series analysis using synthetic monthly sales data. It explores decomposition, smoothing, stationarity testing, ARIMA model selection, and forecasting.

## Objectives
- Create and inspect a monthly time series.
- Decompose the series into trend, seasonal, and residual components.
- Apply moving-average and exponential smoothing.
- Test stationarity using the Augmented Dickey-Fuller (ADF) test.
- Compare ARIMA model configurations using AIC.
- Evaluate standard and seasonal ARIMA forecasts using RMSE and MAPE.

## Workflow and Experiments

1. **Create the Time Series** – Generates 60 months of synthetic sales data from January 2021. The series combines a baseline, an upward trend, yearly seasonality, and random noise.
2. **Seasonal Decomposition** – Uses additive decomposition with a seasonal period of 12 months.
3. **Smoothing** – Calculates a 12-month rolling mean and exponential smoothing with `alpha = 0.3`, then plots them with the original sales series.
4. **Stationarity Testing** – Runs the ADF test on the original series, its first difference, and its first difference followed by seasonal differencing with a lag of 12.
5. **ARIMA Model Comparison** – Fits ARIMA orders `(1,1,0)`, `(0,1,1)`, `(1,1,1)`, and `(2,1,2)` on the training data and prints their AIC values.
6. **Forecast Evaluation** – Fits ARIMA `(1,1,1)` and seasonal ARIMA `(1,1,1)(0,1,0,12)`, forecasts 12 months, and compares the forecasts with the test data using RMSE and MAPE.
7. **Forecast Plot** – Displays training data, actual test data, and both model forecasts.

## Requirements
- Python 3
- NumPy
- Pandas
- Matplotlib
- Statsmodels

Install the dependencies with:

```bash
pip install numpy pandas matplotlib statsmodels
```

## How to Run
1. Open `lab8.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Install the required packages.
3. Run all cells from top to bottom.
4. Review the decomposition and smoothing plots, ADF test results, AIC scores, forecast errors, and final forecast plot.

## Data
The notebook generates its own **synthetic** monthly sales series. It does not require an external CSV file or other dataset.

## Evaluation Metrics
- **AIC (Akaike Information Criterion):** Printed for the candidate ARIMA models fitted on the training data.
- **RMSE (Root Mean Squared Error):** Measures the magnitude of forecast errors.
- **MAPE (Mean Absolute Percentage Error):** Expresses the average absolute forecast error as a percentage of actual values.

## File
- `lab8.ipynb` – Python implementation of time series analysis and forecasting.
