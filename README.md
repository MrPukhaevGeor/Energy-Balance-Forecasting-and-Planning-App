# Energy balance forecasting and planning

An earlier applied machine-learning project exploring whether historical consumption and production data can support energy balance planning.

## Scope

The project combines time-series preprocessing, ARIMA and LSTM forecasting, comparison of forecasts against observations, and a calendar-oriented planning interface. The notebooks and application material document the original exploratory work.

## Methods and tools

- Python, NumPy and pandas for data preparation.
- statsmodels for ARIMA.
- TensorFlow / Keras for LSTM modelling.
- Matplotlib and Seaborn for exploratory plots.

## Evaluation

For a forecasting comparison, the order of observations matters. Training and validation should be separated chronologically, and reported errors should identify the forecast horizon and evaluation window. This repository is a historical prototype; its results should not be treated as a validated production benchmark.

## Status

Preserved as an earlier research and engineering project. Dependency versions and a fully reproducible environment have not been verified for the current snapshot.
