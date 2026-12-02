# Project 2 - Weather Forecast

Forecasts **tomorrow's maximum temperature** (regression) and **tomorrow's weather type** (classification) from today's readings and the previous three days.

* **Dataset:** Seattle daily weather 2012-2015 (1,461 days), downloaded automatically in the notebook.
* **Steps:** load -> EDA -> feature engineering (lags, rolling mean, seasonal sin/cos) -> chronological train/test split -> compare models with baselines -> forecast next day -> save models.
* **Models:** Linear Regression, Random Forest, Gradient Boosting; Logistic Regression and Random Forest classifiers. Compared against persistence and majority-class baselines.
* **Run:** open `Weather_Forecast.ipynb` in Colab -> Runtime -> Run all.
