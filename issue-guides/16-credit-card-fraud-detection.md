# Credit Card Fraud Detection Research Pipeline

## Objective
Build a reproducible imbalanced-classification experiment that balances fraud detection with false-positive costs.

## Data governance
Use a legally obtained public or approved dataset. Document provenance, license, feature meaning, anonymization, and privacy constraints. Never publish sensitive transaction records.

## Experimental design
1. Inspect class prevalence, time ordering, duplicates, and missingness.
2. Establish majority-class and simple model baselines.
3. Use chronological splitting when deployment predicts future transactions.
4. Compare logistic regression, tree ensembles, and calibrated models.
5. Keep resampling/SMOTE inside training folds only.
6. Tune thresholds on validation data using explicit cost assumptions.
7. Evaluate once on a held-out test period.

## Metrics
Report PR-AUC, recall, precision, F1, confusion matrix, false positives per fixed transaction volume, and expected cost under stated assumptions. ROC-AUC alone is insufficient for severe imbalance.

## Leakage and robustness
- [ ] Exclude post-transaction and label-derived features.
- [ ] Avoid random splits when time/entity leakage exists.
- [ ] Check performance drift across time windows.
- [ ] Evaluate calibration and threshold stability.

## Deliverables
Data dictionary, EDA report, reproducible pipeline, threshold-selection report, error analysis, model card, and inference example.