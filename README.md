# Day-Ahead Electricity Demand Forecasting (Italy, hourly)

Forecasts Italy's hourly electricity load for the next 24 hours using classical time-series models and gradient boosting, with honest validation, prediction intervals and explainability.

**Data:** [Open Power System Data](https://data.open-power-system-data.org/time_series/) hourly load and solar generation, Italy, 2016 (8,784 hours; 72 missing load hours imputed and excluded from scoring).

## Why this project is more than "fit an ARIMA"
| Common beginner approach | What this project does |
|---|---|
| One model, no baseline | Three naive baselines first; every model must beat them |
| Random or single 80/20 split | Walk-forward validation (Sep-Nov) + untouched December hold-out |
| ARIMA on hourly data, ignoring seasonality | MSTL decomposition, SARIMA with daily seasonality, plus gradient boosting with lag features |
| Forward-fill missing values | Same-hour-last-week imputation; imputed hours excluded from all metrics |
| UTC calendar features | Local-time (Europe/Rome) hour, weekday and Italian public holidays |
| Point forecasts only | 80% intervals with conformal calibration, coverage measured on the hold-out |
| "The model works" | SHAP explanations, residual tests, error analysis by hour and day type |

## Results

**December 2016 hold-out** (models trained only on data before December):

| Model | MAE (MW) | RMSE (MW) | MAPE % |
|---|---|---|---|
| **LightGBM (tuned)** | **1,465** | **2,053** | **4.70** |
| Ridge regression | 2,163 | 2,934 | 7.19 |
| SARIMA (daily seasonality, day-ahead) | 2,439 | 3,355 | 7.84 |
| Naive (same hour yesterday) | 3,353 | 5,193 | 10.38 |
| Seasonal naive (same hour last week) | 3,538 | 5,376 | 11.74 |
| Original ARIMA(2,0,2), month-ahead | 6,944 | 8,106 | 22.49 |

**Walk-forward validation (Sep-Nov mean):** LightGBM RMSE 1,295 MW (MAPE 2.67%) vs seasonal naive 2,364 MW (MAPE 4.28%).

**80% prediction interval coverage on the hold-out:** raw quantile regression 33.3%, after conformal calibration 72.6% (target 80%).

![Forecast](figures/08_forecast_intervals.png)
![Comparison](figures/07_model_comparison.png)
![SHAP](figures/09_shap_summary.png)

## Key findings
- Tuned LightGBM beat every baseline and model in both validation and the December hold-out, cutting hold-out RMSE by about 62% versus the seasonal-naive baseline.
- Demand is mainly explained by load one week and one day earlier and by day of week. Weekend load is about 21% lower than weekday load and public holidays about 31% lower; SHAP shows the holiday flag pulling forecasts down by roughly 2.5 to 7 GW.
- December is much harder than the validation months (LightGBM RMSE 1,295 MW in validation vs 2,053 MW in December), because the holiday period breaks the weekly repetition the baselines rely on. The largest error was on 26 December (MAE about 4,700 MW).
- Conformal calibration lifted interval coverage from 33% to 73%, but still undershoots 80%: the November calibration month was easier than December, so the intervals were too narrow for the holiday period.

## How to run
```bash
pip install -r requirements.txt
# place TimeSeries_TotalSolarGen_and_Load_IT_2016.csv next to the notebook
jupyter notebook energy_demand_forecasting.ipynb     # run all cells (about 1-2 minutes)
```
Figures are saved to `figures/`, metrics to `results/`.

## Limitations and next steps
- One year of data: no annual seasonality or multi-year trend learning; December is a single, unusually hard test month
- No weather inputs (temperature is the biggest missing driver); likely explains the under-forecasts around 12 to 15 December (hypothesis, not tested)
- Intervals under-cover on holiday periods; longer calibration history or rolling recalibration is the next improvement
- Residual autocorrelation remains (Ljung-Box), so sequence models (LSTM/N-BEATS/TFT) are a natural extension
- Next: Streamlit dashboard serving the day-ahead forecast with intervals
