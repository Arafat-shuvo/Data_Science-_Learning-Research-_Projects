# Time-Series Forecasting Workflow

## Problem definition
Specify target, frequency, forecast horizon, prediction origin, update cadence, and cost of forecast errors.

## Preparation
- Parse timestamps and sort chronologically.
- Check duplicates, missing intervals, irregular frequency, and outliers.
- Identify trend, seasonality, calendar effects, and structural breaks.
- Create lag/rolling features using only information available at prediction time.

## Baselines and models
1. Naive and seasonal-naive forecasts.
2. Moving average and exponential smoothing.
3. ARIMA/SARIMA where appropriate.
4. Tree-based regression with lag/calendar features.
5. LSTM/GRU when data volume and use case justify added complexity.

## Validation and metrics
Use rolling-origin or expanding-window backtesting; never randomly shuffle time observations. Report MAE, RMSE, and MASE. Explain percentage-metric limitations near zero and inspect residuals.

## Leakage checklist
- [ ] Rolling features are shifted to exclude current/future targets.
- [ ] Preprocessing is fitted on training windows only.
- [ ] Future-known and unknown covariates are distinguished.
- [ ] Test period occurs after training and validation.

## Deliverables
Reproducible notebook, backtest table, forecast plot, error analysis, and use-case-based recommendation.