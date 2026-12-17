# Lab 5 · k-Nearest Neighbors

## Objective

Predict a label (or a number) from the k most similar labeled
observations: build KNN from scratch — distances, voting, weighting,
regression — study what k and the metric do to the decision boundary,
and choose them by cross-validation. (Moved here from the original
Lab 6 notebook; content unchanged apart from numbering.)

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Vectors, norms and distances (Lab 4 groundwork) |
| Lab list 9–10 | Classification libraries used stepwise; scaling before distance-based models |

## Concepts covered

- Hand-worked k-DNN votes: uniform vs distance-weighted, tie handling
- Minkowski metrics (Manhattan/Euclidean), scaling effects on neighbours
- From-scratch `knn_classify` / `knn_regress` with NumPy
- Decision-boundary shape vs k (1, 9, 95) on interlocking classes
- Cross-validated choice of k, metric p, and weighting (scaling fit per fold)
- Held-out evaluation vs majority baseline, confusion matrix
- KNN regression by neighbour averaging
- Curse of dimensionality: nearest/median distance ratio vs dimensions

## Dataset

Seeded synthetic two-class data (interlocking curves, 200 points,
one feature on a 100× scale), plus a 5-point hand example.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab5/main.ipynb  (kernel: python3)
```

Run all cells top to bottom. Required: `numpy`, `matplotlib`
(the notebook needs no scikit-learn).

## Key outputs

- Distance table and hand votes for the toy query
- Decision-boundary panels for k = 1, 9, 95
- Cross-validation table over (p, weighting, k) and the held-out result
- Distance-concentration table vs number of dimensions

## Inference

Small k tracks noise (an isolated mislabelled point owns a patch);
larger k smooths over boundaries. With the supplied seeds the search
selects k = 15, Manhattan distance, distance weighting (≈95.6% CV,
40/40 held out). As dimensions grow, nearest and typical distances
converge — neighbourhoods stop meaning much.

## Exercises

See the **Practice** section at the end of `main.ipynb`, with worked
answers under *Check your reasoning*.
