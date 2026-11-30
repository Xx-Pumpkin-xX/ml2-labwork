# Lab 2 — Clustering

| Notebook | Dataset | Label (evaluation only) |
|---|---|---|
| [`01_credit_kmeans.ipynb`](notebooks/01_credit_kmeans.ipynb) | Default of Credit Card Clients — 29,964 clients, 20 numeric features | `default` |
| [`02_breast_cancer_kmeans.ipynb`](notebooks/02_breast_cancer_kmeans.ipynb) | Breast Cancer Wisconsin (Diagnostic) — 569 tumours, 30 features | benign / malignant |
| [`03_bbc_subspace.ipynb`](notebooks/03_bbc_subspace.ipynb) | BBC News — 2,126 articles, 8,856 TF-IDF words | 5 topics |

**Part 1** (notebooks 01, 02): protocol → initialization (random vs k-means++) → choice of k (elbow, Davies–Bouldin, Dunn, silhouette) → evaluation with the lecture metrics (SSE, inter-class variance, Davies–Bouldin, Dunn; Accuracy, NMI, Rand, Jaccard; + silhouette, ARI), cluster profiles, PCA plot
**Part 2** (notebook 03): TF-IDF → SVD + 2D/3D plots → K-means on original vs SVD space → random word subspace → comparison of the 3 spaces

## Run

1. Put the data in `data/` (see [`data/README.md`](data/README.md)).
2. Open a notebook from `notebooks/` and run all cells.
3. Figures go to `figures/<dataset>/`, tables to `results/<dataset>/` (CSV).
