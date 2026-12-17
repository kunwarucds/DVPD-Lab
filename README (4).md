# Lab 4 · Distance Measures, Scaling & Feature Engineering

## Objective

Define nearest correctly: Minkowski/cosine/Mahalanobis distances from scratch, normalization and binning with histogram evidence, covariance/Pearson correlation, and a chi-squared independence test.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Feature reduction context; covariance structure behind PCA |
| Lab list 5-7 | Box/histogram/heatmap/scatter plots; normalization & binning with inference; correlation (chi-square, Pearson) and covariance |

## Concepts covered

- Minkowski L1/L2/L∞ and cosine distance from scratch, verified against SciPy
- Mahalanobis distance: covariance-aware, scale-invariant 
- Min-max vs z-score normalization on skewed income data, with histograms
- Equal-width vs quantile binning with count charts and group ranges
- Covariance matrix and Pearson r from scratch (manual == NumPy == SciPy), correlation heatmap
- Chi-squared test of independence on a gender × preparation contingency table with expected counts
- Box plot and scatter plot with group inference

## Dataset

`student.csv` (Lab 2 folder, reached via the repo root) for covariance/correlation/chi-square; seeded synthetic lognormal income and ages for scaling/binning demos.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab4/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Metric-ranking flip (L1 prefers (3,0), L2 prefers (2,2))
- Mahalanobis == `scipy` value and unchanged after ×100 rescaling
- Before/after normalization histograms; binning count bars
- Manual covariance == `np.cov`; manual Pearson == NumPy/SciPy
- Chi-square statistic, dof, p-value and independence verdict

## Inference

Equal-width bins on skewed income are nearly empty at the top while quantile bins balance counts; the three scores correlate ≈0.8–0.9, and the chi-square test states formally whether preparation course is independent of gender.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
