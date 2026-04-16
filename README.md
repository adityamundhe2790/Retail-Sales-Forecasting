# Retail Sales Forecasting 📈

This project predicts daily product-level sales using machine learning.

## 🚀 Features
- Synthetic dataset generation
- Data preprocessing & feature engineering
- Time-series forecasting using Random Forest
- Visualization of actual vs predicted sales

## 📊 Model
- RandomForestRegressor
- Features: lag_7, rolling_mean_7, promo, store_id, item_id

## 📁 Project Structure
- data/ → datasets
- notebooks/ → experimentation
- Outputs/ → results & plots

## 📈 Result
Model successfully captures sales trends and patterns.

## 🛠 Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

## 📊 Model Performance

- MAE (Mean Absolute Error): 4.89
- RMSE (Root Mean Squared Error): 5.90

The model shows good predictive performance as the predicted values closely follow actual sales trends.

## 📈 Visualization

![Forecast](Outputs/final_plot.png)