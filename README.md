# Predicting Hotel Booking Cancellations and Projecting Monthly Demand

CCS/CSC4600 Data Mining Mini Project, Group 6, Universiti Putra Malaysia

This project helps hotel revenue and operations managers answer two questions:

1. **Prediction:** will a booking be cancelled?
2. **Projection:** how many confirmed bookings and room-nights will there be each month from September 2017 to February 2018?

## Results

| Measure | Target | Result |
|---|---|---|
| F1 (5-fold cross-validation) | at least 0.80 | 0.808 |
| ROC-AUC (test data) | at least 0.88 | 0.937 |
| MAPE, confirmed bookings (Mar to Aug 2017) | at most 10% | 6.0% |
| MAPE, room-nights (Mar to Aug 2017) | at most 10% | 1.6% |

The final prediction model is LightGBM, and the forecast uses SARIMA.

![Improvement path](results/prediction/improvement_path.png)

![Six-month forecast](results/projection/projection_forecast.png)

## Notebooks

Run them in this order. Each one loads its data from this repository.

| Notebook | What it does | Run time on Colab |
|---|---|---|
| [`01_cleaning.ipynb`](01_cleaning.ipynb) | Checks and cleans the data, and removes columns that leak the answer | About 1 minute |
| [`02_prediction_2.ipynb`](02_prediction_2.ipynb) | **Final prediction notebook:** baseline, five models, improvement experiments, test scores and SHAP | About 1 hour |
| [`03_projection.ipynb`](03_projection.ipynb) | Compares two forecasting methods with a benchmark, forecasts six months and runs the what-if scenario | About 1 minute |

`02_prediction.ipynb` is an earlier version with only the model comparison. It is kept for reference.

## How to run

**Google Colab (easiest):** open a notebook, click **Open in Colab**, keep the runtime on CPU, and choose **Runtime > Run all**.

**On your own computer:**

```
pip install -r requirements.txt
jupyter notebook
```

Scores can differ slightly with other library versions.

## Files

```
hotel_bookings.csv      raw data
hotel_clean.csv         cleaned data, made by 01_cleaning.ipynb
results/cleaning/       cleaning log
results/prediction/     model scores, experiment log, SHAP and predictions
results/projection/     monthly history, forecast and what-if scenario
```

## Dashboard

Interactive Power BI dashboard with overview, prediction and projection pages: *file or link to be added*

## Data source

Hotel Booking Demand dataset: 119,390 bookings from a city hotel and a resort hotel in Portugal, with arrivals from July 2015 to August 2017.

- Kaggle: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
- Original paper: Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

## Limitations

- Scores are lower when predicting later months from earlier ones (F1 0.71, ROC-AUC 0.87).
- The model relies on `country`, which hotels may correct at check-in. Without it, F1 falls to 0.75.
- It catches only about 41% of Direct and 42% of Corporate cancellations.
- Over seven test periods, the average projection error was 9.5% for bookings and 10.7% for room-nights.
- There are only 26 months of data, so the forecast range is wide.

## Team contributions

| Member | Role | Work done |
|---|---|---|
| Aiman Hafiy | Project Lead & Data Engineer | Report |
| Muhammad Hairie | Prediction Modeller | Data cleaning, prediction, projection and repository |
| Wan Zuhaili Afiq | Projection Analyst | Assisted with prediction and projection |
| Iyad Wajdi | Dashboard & Story Lead | Power BI dashboard |

## Tools

Python with pandas, NumPy, SciPy, scikit-learn, XGBoost, LightGBM, Optuna, SHAP, statsmodels and Matplotlib. The dashboard uses Power BI.
