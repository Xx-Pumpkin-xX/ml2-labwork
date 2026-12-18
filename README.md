# Machine Learning and Data Mining II Labwork

Source code for the labwork of the course **Machine Learning and Data Mining II** (USTH).

## Team members

| Name | Student ID |
|---|---|
| Nguyễn Trương Thịnh | 2410944 |
| Nguyễn Hải Phong | 2410770 |

## Labs

| Lab | Topic | Folder | Status |
|---|---|---|---|
| 1 | Data preparation & Principal Component Analysis (PCA) | [`lab1/`](lab1/) | DONE |
| 2 | Clustering: K-means, dimensionality reduction and subspaces | [`lab2/`](lab2/) | DONE |
| 3 | Classification I: k-nearest neighbours and support vector machines | [`lab3/`](lab3/) | DONE |
| 4 | Classification II: decision tree and random forest | [`lab4/`](lab4/) | DONE |

## Repository structure

```
ml2-labwork/
├── lab1/
├── lab2/
├── lab3/
├── lab4/
├── requirements.txt
└── README.md
```

Each lab folder has its own `README.md` with the tasks, datasets and key results.

## Conventions

- Raw data is never edited in place; cleaned data is written to `data/processed/`.
- Random seeds are fixed (`random_state=42`) so results are reproducible.
