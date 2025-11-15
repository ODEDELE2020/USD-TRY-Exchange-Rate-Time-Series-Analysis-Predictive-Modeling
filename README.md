# Project 7: USD/TRY Exchange Rate Time Series Analysis & Predictive Modeling

This project provides a comprehensive **time series analysis and forecasting framework** for USD/TRY exchange rates using advanced statistical techniques and predictive modeling. The aim is to understand trends, seasonality, and volatility in the currency market and generate reliable forecasts.

---

## Visuals & Demo
* **Project Image:** ![](assets/image.png)
* **Documentation Notebook:** [Download Documentation](assets/TimeSeries_USDTRY.pdf)

---

## Features
- **Exploratory Data Analysis (EDA):** STL decomposition, moving averages, volatility metrics, and yearly/monthly trends.
- **Statistical Tests & Diagnostics:** Augmented Dickey-Fuller (ADF), KPSS, Kruskal-Wallis, and Hodrick-Prescott filter.
- **Predictive Modeling:** ARIMA and SARIMA models with hyperparameter optimization.
- **Model Comparison:** In-sample and out-of-sample predictions, Ljung-Box residual diagnostics.
- **Backtesting & Performance Evaluation:** Rolling-window backtesting, MAE, RMSE, and MAPE metrics.

---

## Dataset
The dataset contains **daily USD/TRY exchange rate data** retrieved from Yahoo Finance, including:

- Open, High, Low, Close prices  
- Trade Volume  
- Adjusted Close prices for dividend/split adjustments  

This dataset is suitable for time series analysis and financial forecasting.

---

## Folder Structure

```

Project-07-USDTRY-TimeSeries/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── data/
│   └── usdtry.csv                     # Raw USD/TRY exchange rate data
├── notebooks/
│   ├── 01_EDA_Preprocessing.ipynb     # Data analysis, visualization, and preprocessing
│   └── 02_Modeling_Forecasting.ipynb  # ARIMA/SARIMA modeling and forecasting
├── src/
│   ├── data_preprocessing.py          # Scripts for cleaning and feature engineering
│   └── model_training.py              # Scripts for ARIMA/SARIMA modeling
├── assets/
│   ├── plots.png                       # Visualizations from EDA
│   ├── demo.mp4                        # Video demonstration
│   └── TimeSeries_USDTRY.ipynb        # Notebook documentation
└── models/
├── arima_model.pkl                 # Saved ARIMA model
└── sarima_model.pkl                # Saved SARIMA model

````

---

## How to Run

1. **Install Dependencies:**
```bash
pip install -r requirements.txt
````

2. **Load Dataset:**
   Place the `usdtry.csv` file in the `data/` folder.

3. **Run Notebooks:**

* **EDA and preprocessing:** `notebooks/01_EDA_Preprocessing.ipynb`
* **Modeling and forecasting:** `notebooks/02_Modeling_Forecasting.ipynb`

4. **Predict/Forecast:**
   Use `models/arima_model.pkl` or `models/sarima_model.pkl` for future exchange rate predictions.

---

## Tech Stack

* **Programming Languages:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Statsmodels, Scikit-learn
* **Time Series Models:** ARIMA, SARIMA

---

## Summary

This project demonstrates a complete **time series analysis and forecasting pipeline** for USD/TRY exchange rates. By combining rigorous EDA, statistical testing, predictive modeling, and backtesting, it provides a robust framework for analyzing trends, seasonality, and forecasting future currency movements. The notebook and saved models can be reused for further financial forecasting applications.

```
