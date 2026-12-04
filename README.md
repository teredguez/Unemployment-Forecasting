# Unemployment-Forecasting

A time series forecasting project combining statistical models and machine learning to predict monthly registered unemployment in Spain.

## Project Overview

- **Objective:** Forecast unemployment for November 2026.
- **Dataset:** 310 monthly observations (2001–2026), including unemployment, Social Security affiliation and COVID-19 intervention data.
- **Approach:** End-to-end forecasting pipeline, including exploratory data analysis, feature engineering, model selection, temporal cross-validation and out-of-sample evaluation.

## Models & Results

Six forecasting approaches were evaluated on a 24-month test set.

| Model | RMSE |
|---|---:|
| **Seasonal Naive (Baseline)** | **13,176** |
| SARIMA | 17,425 |
| ETS | 18,903 |
| Linear Regression | 19,003 |
| NARX (Neural Network) | 20,063 |
| SARIMAX | 24,054 |

**Key finding:** SARIMA achieves the best performance among the trained models. However, the seasonal baseline outperforms all estimated models, demonstrating that greater complexity does not necessarily improve predictive accuracy.

## Tech Stack

- **Language:** Python
- **Data Processing:** Pandas, NumPy
- **Statistical Modelling:** Statsmodels, SciPy
- **Machine Learning:** Scikit-learn
- **Visualisation:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Key Techniques

- Time series analysis, ACF and PACF
- Stationarity testing and Box-Cox transformation
- Statistical forecasting and neural networks
- Feature engineering and hyperparameter tuning
- Time series cross-validation
- Residual diagnostics and model benchmarking
- Prediction intervals and uncertainty estimation

## Final Forecast

SARIMA predicts approximately **2.43 million registered unemployed people** for November 2026, with a 95% prediction interval of **[2.37M, 2.48M]**.

---

Developed as part of an academic Machine Learning project.
Teresa Domínguez Otero
