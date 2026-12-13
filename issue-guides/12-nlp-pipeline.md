# End-to-End NLP Pipeline

## Stages
1. Define task, label policy, language, and evaluation unit.
2. Inspect encoding, duplicates, class balance, and privacy risks.
3. Normalize conservatively: Unicode, whitespace, and task-appropriate tokenization.
4. Build a baseline using TF-IDF and a linear classifier.
5. Compare word/character n-grams and pretrained embeddings.
6. Fine-tune a transformer with controlled validation.
7. Evaluate errors, calibration, subgroup performance, and robustness.
8. Package preprocessing and model artifacts together for inference.

## Baseline
```python
from sklearn.pipeline import make_pipeline
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
model = make_pipeline(TfidfVectorizer(ngram_range=(1, 2), min_df=2),
                      LogisticRegression(max_iter=2000, class_weight="balanced"))
model.fit(text_train, y_train)
```

## Common pitfalls
- Split by author/document/customer when leakage is possible.
- Do not remove negation or punctuation blindly.
- Check language/domain mismatch in pretrained models.
- Handle long documents explicitly and protect personal text.

## Acceptance checklist
- [ ] Include a TF-IDF baseline.
- [ ] Make tokenization reproducible.
- [ ] Use leakage-safe splits and macro-F1.
- [ ] Add a model card describing intended use and limitations.