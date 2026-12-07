# Calendar-Based Household Electricity Demand Forecasting

## Project Overview
This project investigates how calendar-based features influence household electricity demand forecasting using statistical models, machine learning, and a time-series foundation model.

## Dataset
**Source:** [UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

Minute-level electricity measurements are aggregated into hourly averages. The forecasting target is `Global_active_power` (kW).

## Methodology
- Data cleaning, missing-value analysis, and hourly resampling
- Exploratory analysis of hourly, daily, weekly, and monthly patterns
- Stationarity testing using ADF, KPSS, ACF, and PACF
- Five benchmark forecasting methods
- ARIMA, SARIMA, and SARIMAX modelling with AIC-based parameter selection
- Calendar and historical electrical feature engineering
- HistGradientBoosting regression with hyperparameter tuning
- Chronos foundation model forecasting

## Evaluation
The final 14 days are reserved for testing using 24-hour forecast horizons. Models are compared using MAE, RMSE, forecast bias, residual diagnostics, prediction intervals, peak-demand errors, and calendar-based accuracy analysis.

## How to Run
1. Open Google Colab and upload `24158953.ipynb`.
2. Run all cells sequentially.
3. The notebook downloads the dataset automatically if needed.
4. Review the generated figures, forecasts, and model comparison results.

## Conclusion
The project evaluates whether calendar features improve electricity demand forecasting and compares statistical, machine-learning, and foundation-model approaches in terms of accuracy and practical performance.
