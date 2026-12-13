# Supervised Learning Benchmark

## Objective
Compare baseline supervised models under a consistent, leakage-safe evaluation protocol.

## Candidate models
- DummyClassifier/DummyRegressor as a minimum baseline.
- Logistic/linear regression with regularization.
- Decision tree and random forest.
- Gradient boosting (for example, HistGradientBoosting).
- Support vector machine and k-nearest neighbors where dataset size permits.

## Experimental protocol
1. Define task, target, prediction unit, and intended deployment setting.
2. Create a stratified or time-aware holdout split as appropriate.
3. Put imputation, encoding, and scaling inside sklearn Pipelines.
4. Tune only on training data using cross-validation.
5. Evaluate the final selected pipeline once on the holdout set.
6. Report variability across folds and a confusion/error analysis.

## Metrics
- Classification: macro-F1, precision, recall, ROC-AUC, PR-AUC, balanced accuracy.
- Regression: MAE, RMSE, (R^2), and residual diagnostics.
- Include class prevalence and the positive-class definition.

## Reproducible baseline
```python
from sklearn.pipeline import make_pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold, cross_validate

pipe = make_pipeline(
    SimpleImputer(strategy="median"),
    StandardScaler(),
    LogisticRegression(max_iter=2000, class_weight="balanced")
)
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_validate(pipe, X_train, y_train, cv=cv,
                        scoring=["f1_macro", "roc_auc"])
```

## Acceptance checklist
- [ ] Include a naive baseline and at least three model families.
- [ ] Prevent preprocessing leakage with Pipelines.
- [ ] Record seeds, versions, splits, and hyperparameters.
- [ ] Report metrics with uncertainty and limitations.