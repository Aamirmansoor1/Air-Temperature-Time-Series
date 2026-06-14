# Air Temperature Time Series Forecasting

This repository contains a Machine Learning and Time Series Forecasting project focused on predicting future monthly mean air temperatures based on historical data. 

The project analyzes historical climate patterns and implements statistical forecasting models to generate accurate predictions for upcoming months.

## 📌 Project Overview & Objective
Accurate climate and temperature forecasting is crucial for environmental planning, agriculture, and resource management. The main objective of this project is to build an end-to-end time series forecasting pipeline. 

Key stages of the project include:
* **Data Preprocessing:** Cleaning and structuring historical temperature records.
* **Exploratory Data Analysis (EDA):** Visualizing historical patterns, trends, and seasonality.
* **Stationarity Testing:** Using the Augmented Dickey-Fuller (ADF) test to check for stationarity.
* **Time Series Modeling:** Implementing statistical models like **ARIMA** (Autoregressive Integrated Moving Average) and **SARIMA** (Seasonal ARIMA) for forecasting.

---

## 📊 Dataset
The project utilizes a dataset containing monthly records of air temperatures with the following key features:
* `Month`: The corresponding month and year of the record.
* `Mean_temp`: The monthly mean average air temperature.

---

## 🛠️ Tech Stack & Libraries
The project is built entirely in Python using the following data science and time series libraries:
* **Data Manipulation:** `numpy`, `pandas`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Time Series Analysis & Modeling:** `statsmodels` (ADF test, seasonal decomposition, ACF/PACF plots, ARIMA, SARIMA)
* **Model Evaluation:** `scikit-learn` (MAE, MSE)

---

## 📂 Repository Structure
```text
├── Air Temperature Time Series.ipynb   # Jupyter Notebook with full analysis and code
├── air_temperature.csv                 # Dataset used for training and testing (Update name if different)
└── README.md                           # Project documentation