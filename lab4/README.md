# Lab 4 — Classification II: decision tree and random forest

| Notebook | Datasets | What it answers |
|---|---|---|
| [`01_decision_tree.ipynb`](notebooks/01_decision_tree.ipynb) | Breast Cancer Wisconsin (569 × 30, 2 classes) · Fetal Health (2,113 × 21, 3 classes) | Part 1: exploration (size, features, classes, missing values) → preprocessing → fully grown tree → depth and overfitting → tree selected by 5-fold CV → tree visualization → test evaluation |
| [`02_random_forest.ipynb`](notebooks/02_random_forest.ipynb) | same datasets, same split | Part 2: forest of K = 100 trees built step by step (bootstrap samples, √d features per split, majority voting) → error against K and out-of-bag error → scikit-learn `RandomForestClassifier` → DT vs RF table → 20 repeated splits → feature importances |

Protocol: stratified 80 % train / 20 % test split (seed 42), the same for DT and RF. Hyperparameters of the tree are chosen by 5-fold cross-validation on the training set; the test set is used once per model. No feature scaling (trees are invariant to it; checked in notebook 1).

## Run

1. Put the data in `data/raw/` (see [`data/README.md`](data/README.md)).
2. Run `notebooks/01_decision_tree.ipynb`, then `notebooks/02_random_forest.ipynb` (it reads the selected tree from `results/dt/`).
3. Figures go to `figures/dt/` and `figures/rf/`, tables to `results/dt/` and `results/rf/` (CSV).

## Main results (test set, 80/20 split, seed 42)

| Dataset | Model | Test accuracy | Test error | Macro-F1 |
|---|---|---|---|---|
| Breast cancer | DT, fully grown | 0.930 | 0.070 | 0.925 |
| Breast cancer | DT, selected by CV | 0.930 | 0.070 | 0.921 |
| Breast cancer | RF, K = 100 | 0.974 | 0.026 | 0.971 |
| Fetal health | DT, fully grown | 0.934 | 0.066 | 0.884 |
| Fetal health | DT, selected by CV | 0.924 | 0.076 | 0.874 |
| Fetal health | RF, K = 100 | 0.953 | 0.047 | 0.914 |
