# Lab 6 · K-Means Clustering

## Objective

Cluster without labels: implement Lloyd's algorithm from scratch, compare with scikit-learn, study initialization sensitivity, choose k via elbow/silhouette, and see why scaling decides the clusters.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1/4 (context) | Distance-based modelling; optimization of inertia |
| Lab list 9 | Clustering libraries and their stepwise use |

## Concepts covered

- Synthetic three-blob data with known truth for scoring (ARI)
- Lloyd's algorithm from scratch: assign/update loop, inertia history
- scikit-learn KMeans comparison (ARI, inertia, centroid agreement)
- Random init vs k-means++ initialization across 10 seeds
- Choosing k: elbow plot and silhouette scores for k=1..8
- Feature-stretch experiment: raw vs standardised ARI
- Ward hierarchical clustering and dendrogram, cut at k=3

## Dataset

Seeded synthetic Gaussian blobs (240 points, 2 features, 3 true clusters) — ground truth is known so ARI can score every method.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab6/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Scratch K-Means converging centres and falling inertia
- ARI vs truth for scratch/sklearn/hierarchical (all > 0.9 at k=3)
- Init-sensitivity table: random vs k-means++ inertia spread
- Elbow + silhouette plots peaking at k=3
- Raw-stretched vs standardised cluster maps

## Inference

k-means++ with restarts removes the random-init lottery; elbow and silhouette both point to k=3; stretching one feature ×20 destroys raw K-Means (ARI collapses) while standardisation restores it — the same scaling lesson as KNN in Lab 5.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
