# Dogecoin Price Prediction with Machine Learning 🐕

## Project Overview  
This project implements a machine learning / time-series forecasting model to predict future **Dogecoin (DOGE)** prices using historical data and derived features. The goal is to explore trends, build a predictive pipeline, and visualize forecast results.  

---

## 🔍 Key Components  

### Data & Preprocessing  
- Load historical DOGE price data (`DOGE-USD.csv`)  
- Clean dataset and handle missing values  
- Feature engineering:  
  - `gap = (High – Low) × Volume`  
  - `y = High / Volume`  
  - `z = Low / Volume`  
  - `a = High / Low`  
  - `b = (High / Low) × Volume`  
- Explore correlations between these features and `Close` prices  

### Modeling & Forecasting  
- Apply **SARIMAX** (Seasonal ARIMA with exogenous variables)  
- Train/test split for evaluation  
- Predict `Close` prices and compare with actual values  
- Visualize results with line plots  


## 📦 Requirements
pandas
numpy
matplotlib
seaborn
statsmodels
jupyter
