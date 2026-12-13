# Robust Model Evaluation and Error Analysis

## Split strategy
- Random holdout for IID data.
- Stratified splitting for imbalanced classification.
- GroupKFold/GroupShuffleSplit when rows share a subject or customer.
- TimeSeriesSplit for chronological forecasting.
- External or temporal validation for distribution shift.

## Metrics
Classification: per-class precision/recall/F1, macro-F1, balanced accuracy, ROC-AUC and PR-AUC where appropriate. Probability models should also be checked for calibration. Regression: MAE, RMSE, R², and residual diagnostics.

## Error analysis workflow
1. Inspect false positives and false negatives separately.
2. Break down performance by meaningful, permitted subgroups.
3. Review errors by data quality, class, time, and source.
4. Compare confidence with correctness.
5. Investigate label noise and ambiguous cases.
6. Document failure modes and mitigation experiments.

## Uncertainty
Use bootstrap resampling at the independent sampling unit (e.g. patient/customer, not correlated image slices). Report confidence intervals or fold variability.

## Acceptance checklist
- [ ] Split design matches intended deployment.
- [ ] No group/subject leakage.
- [ ] Threshold selection uses validation data only.
- [ ] Include representative error examples and limitations.