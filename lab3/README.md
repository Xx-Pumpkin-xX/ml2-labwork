# Lab 3 — Classification I: KNN and SVM

| Notebook | Datasets | What it answers |
|---|---|---|
| [`01_knn.ipynb`](notebooks/01_knn.ipynb) | Breast Cancer Wisconsin (569 × 30, 2 classes) · Credit Card Default (29,964 × 20, 2 classes) | Part 1: protocol and test error → effect of k → feature scaling → PCA / SVD → choice of k by 10-fold CV → LOOCV vs K-fold |
| [`02_svm.ipynb`](notebooks/02_svm.ipynb) | Breast Cancer Wisconsin (2 classes) · Fetal Health (2,113 × 21, 3 classes) | Part 2: data distribution and linear separability → linear / polynomial / RBF kernels → C and γ by 5-fold CV → evaluation → One-vs-One vs One-vs-Rest |

Protocol: stratified 70 % train / 30 % test split (seed 42); scalers and projections are fitted on training data only (inside each cross-validation fold).

## Run

1. Put the data in `data/raw/` (see [`data/README.md`](data/README.md)).
2. Open a notebook from `notebooks/` and run all cells.
3. Figures go to `figures/knn/` and `figures/svm/`, tables to `results/knn/` and `results/svm/` (CSV).
