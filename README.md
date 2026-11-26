# Unsupervised Learning: K-Means, Hierarchical and Divisive Clustering

Clustering three UCI datasets. The target column of each dataset is never used for clustering; it is only compared across the clusters afterwards.

## Algorithms and techniques

- **K-Means clustering**
- **Agglomerative hierarchical clustering** (Ward linkage), with Single, Complete, Average and Ward dendrograms
- **Divisive clustering** (Bisecting K-Means)
- Preprocessing: StandardScaler
- Model selection and evaluation: Elbow Method, Silhouette Score, Davies-Bouldin Index

## Tasks and results

Silhouette Score (higher is better):

| Task | Dataset | K | K-Means | Hierarchical (Ward) | Divisive |
|---|---|---|---|---|---|
| Concrete mix profiling | Concrete Compressive Strength | 8 | 0.2905 | 0.2682 | - |
| Abalone shellfish grouping | Abalone (1,000-row sample) | 2 | 0.4953 | 0.4792 | 0.4953 |
| Aircraft noise profiling | Airfoil Self-Noise | 2 | 0.3261 | 0.3363 | - |

## Structure

- `notebooks/24i3126_Lab14.ipynb`: code, outputs and analysis
- `data/`: datasets

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/24i3126_Lab14.ipynb
```

## Data sources

UCI Machine Learning Repository: [Concrete Compressive Strength](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength), [Abalone](https://archive.ics.uci.edu/dataset/1/abalone), [Airfoil Self-Noise](https://archive.ics.uci.edu/dataset/291/airfoil+self+noise).
