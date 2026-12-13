# Reproducible Data Cleaning and Exploratory Data Analysis

## Workflow
1. **Acquire:** document source, license, extraction date, and expected schema.
2. **Inspect:** dimensions, dtypes, sample rows, unique values, duplicates, and target leakage risks.
3. **Validate:** required columns, ranges, keys, units, and impossible values.
4. **Clean:** parse dates, normalize categories, handle missingness, deduplicate, and document every transformation.
5. **Explore:** univariate distributions, bivariate relationships, group summaries, outliers, and temporal patterns.
6. **Prepare:** split data before fitting learned preprocessing; use pipelines to prevent leakage.
7. **Report:** record findings, caveats, and reproducibility instructions.

## Starter pattern
```python
import pandas as pd

df = pd.read_csv("data/raw/input.csv")
print(df.shape)
print(df.dtypes)
print(df.isna().sum().sort_values(ascending=False))
print("duplicate rows:", df.duplicated().sum())

# Keep raw data immutable; write cleaned data to a separate location.
clean = df.drop_duplicates().copy()
clean.to_csv("data/processed/clean.csv", index=False)
```

## Required EDA outputs
- Data dictionary and quality summary.
- Missing-value percentage by column.
- Numeric distribution plots and categorical frequency plots.
- Correlation analysis with warnings about non-linear relationships.
- Target/class balance when a prediction task exists.

## Reproducibility rules
- Keep raw data out of version control when licensing or size requires it.
- Store code, environment versions, and random seeds.
- Never impute or scale using the full dataset before train/test splitting.
- Explain each dropped row/column and quantify its impact.

## Acceptance checklist
- [ ] A clean run from documented raw input produces the same outputs.
- [ ] Data validation fails loudly on schema changes.
- [ ] Notebook cells run top-to-bottom without hidden state.
- [ ] No sensitive or licensed dataset is committed accidentally.