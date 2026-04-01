# 🌦️ Weather Forecasting using ARIMA & SARIMAX

This project focuses on **time series forecasting of weather data**, specifically predicting **humidity levels** using statistical models like **ARIMA** and **SARIMAX**. The model analyzes historical weather patterns and generates forecasts for future dates.

---

## 📌 Project Overview

The goal of this project is to:
- Analyze historical weather data
- Ensure stationarity of the time series
- Apply ARIMA and SARIMAX models
- Forecast humidity values for the next 100 days

This project demonstrates a complete **end-to-end time series analysis pipeline**.

---

## 📊 Dataset Description

The dataset contains daily weather-related attributes:

- **Date** – Recorded date of observation  
- **Mean Temperature** – Average temperature of the day  
- **Humidity** – Moisture level in the air (target variable)  
- **Wind Speed** – Speed of wind flow  
- **Mean Pressure** – Atmospheric pressure  

These features help understand weather patterns and improve forecasting accuracy.

---

## ⚙️ Technologies Used

- Python 🐍  
- Pandas & NumPy  
- Matplotlib  
- Statsmodels (ARIMA, SARIMAX)  
- Jupyter Notebook  

---

## 🔍 Project Workflow

1. Data Collection & Loading  
2. Data Preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Stationarity Check (ADF Test)  
5. Differencing & Decomposition  
6. Model Building (ARIMA & SARIMAX)  
7. Hyperparameter Tuning  
8. Forecasting Future Values  
9. Model Evaluation & Visualization  

---

## 📈 Output

- Accurate humidity predictions  
- 100-day future forecast  
- Visualization of actual vs predicted values  

---

## 🚀 How to Run
## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/hardikGit003/weather_forecasting_hardik.git
```

2. Navigate to the project folder:

```bash
cd weather_forecasting_hardik
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the Jupyter Notebook:

```bash
jupyter notebook
```
📂 Project Structure
Weather_Forecast_app/
│── 2026-02-01_WeatherForcasting_Data.csv
│── 2026-02-01_WeatherForcasting_Hardik.ipynb
│── 2026-02-01_WeatherForcasting.pdf
│── README.md
│── requirements.txt


