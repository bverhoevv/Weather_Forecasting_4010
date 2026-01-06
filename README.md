# Time Series Analysis & ARIMA Forecasting of Weather Data

This project applies time series analysis and ARIMA modeling to daily weather data, focusing on temperature and pressure. 
The goal is to clean the data, test for stationarity, select an appropriate ARIMA model, and generate forecasts with confidence intervals.

## Project Overview
### Data Preparation
- Missing values were analyzed and visualized
- Linear interpolation was selected to handle missing data
- Cleaned dataset stored as daily_clean

### Stationarity Analysis
- Stationarity tested using the Augmented Dickey-Fuller (ADF) test
- First-order differencing was applied to achieve stationarity

### Model Selection
- ACF and PACF plots used to guide ARIMA order selection
- Multiple ARIMA models compared using AIC
- Best model selected based on lowest AIC

### Forecasting & Evaluation
- Forecasts generated for the final 365 days

### Model performance evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Forecasts visualized with 95% confidence intervals

### Tools & Libraries
1. Python
2. pandas, numpy
3. matplotlib

statsmodels

scikit-learn
