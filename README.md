# DSCI 552 – Homework 8: Supervised, Semi-Supervised, Unsupervised, and Active Learning

## Contents

- **Breast Cancer Wisconsin (Diagnostic):** a 30-run Monte Carlo comparison of an L1-penalized SVM (supervised), self-training with 50% of labels (semi-supervised), k-means, and spectral clustering (unsupervised)
- **Banknote authentication:** learning curves for active vs. passive learning with L1 linear SVMs, averaged over 50 runs

## Results summary

**Breast cancer (average test scores, 30 runs; positive class = malignant)**

| Method | Accuracy | Recall | F1 | AUC |
|---|---|---|---|---|
| Supervised L1 SVM | 0.964 | 0.935 | 0.950 | 0.993 |
| Self-training (50% labeled) | 0.958 | 0.924 | 0.941 | 0.990 |
| K-means (k = 2) | 0.925 | 0.849 | 0.892 | 0.978 |
| Spectral clustering (γ = 0.1) | 0.923 | 0.824 | 0.886 | 0.902 |

**Banknotes (average test error, 50 runs):** with 50 labeled points, active learning reaches 1.5% error vs. 3.0% for passive learning; passive learning needs about 500 points to reach the same level. Both converge to 1.3% with all 900 points.

## How to run

1. Download [`wdbc.data`](https://archive.ics.uci.edu/ml/machine-learning-databases/breast-cancer-wisconsin/wdbc.data) and the [banknote authentication](https://archive.ics.uci.edu/ml/datasets/banknote+authentication) data into the repo folder (the data is not included).
2. Install the dependencies: `pip install numpy pandas matplotlib seaborn scikit-learn joblib`
3. Open `HW8.ipynb` and run all cells. The active-learning simulation takes several minutes.
