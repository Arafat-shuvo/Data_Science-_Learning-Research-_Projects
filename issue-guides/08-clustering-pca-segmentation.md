# Clustering, PCA and Customer Segmentation

## Workflow
1. Define the entity being clustered; remove identifiers and target leakage.
2. Inspect missingness, skew, units, and correlated features.
3. Impute and scale numeric features; encode categorical features appropriately.
4. Use PCA to explore structure and visualize retained variance.
5. Compare K-Means, hierarchical clustering, and density-based methods.
6. Select cluster count using multiple diagnostics.
7. Profile clusters in original feature units and assess stability under resampling.

## Diagnostics
- Inertia/elbow and silhouette score.
- Davies–Bouldin and Calinski–Harabasz indices.
- Cluster size balance and sensitivity to initialization.
- Bootstrap stability and interpretability.

## Baseline
```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

pipe = make_pipeline(StandardScaler(),
                     KMeans(n_clusters=4, n_init=20, random_state=42))
labels = pipe.fit_predict(X)
print(silhouette_score(pipe[:-1].transform(X), labels))
```

## Acceptance checklist
- [ ] Compare at least three clustering configurations.
- [ ] Explain scaling and distance assumptions.
- [ ] Report stability and small-cluster risks.
- [ ] Profile clusters using interpretable original features.