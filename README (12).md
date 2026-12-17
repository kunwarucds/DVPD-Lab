# Lab 8 · ML Pipeline Toolkit: EDA, Time Series, Models & Dashboard

## Objective

Assemble the full workflow — import, clean, explore, split, pipeline, evaluate — compare classifiers and regressors, and present everything on a dashboard.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 2 (context) | Optimization and machine learning: models as loss minimizers |
| Lab list 3,4,8,9,10,11 | Dataset import & cleaning procedure; EDA; time-series & treemap; clustering/classification libraries stepwise; dashboard |

## Concepts covered

- Stepwise import/clean/EDA procedure on a frame with injected missing values
- Time series: trend + weekly seasonality, 7-day rolling mean, lag-1 autocorrelation
- Slice-and-dice treemap with matplotlib patches (area ∝ sales), interpreted
- Classification bake-off (dummy, logistic, kNN, tree, forest, SVM) with CV + held-out test via pipelines
- Regression bake-off (linear, ridge, random forest) with RMSE/R² and residual diagnostics
- Four-panel dashboard figure combining balance, model scores, series and residuals

## Dataset

Seeded synthetic data throughout: a noisy-rule frame for cleaning, a 180-day sales series, a fixed sales catalogue for the treemap, `make_classification` (600×5) and a nonlinear synthetic regression.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab8/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Missing-value and summary tables from the cleaning step
- Time-series plot with rolling mean; lag-1 autocorrelation > 0.5
- Treemap figure with category/sub-item labels
- Model comparison table (CV vs test accuracy) and actual-vs-predicted/residual plots
- Dashboard figure (2×2)

## Inference

Flexible models (forest/SVM) beat the dummy floor and the linear baselines on nonlinear structure; residual structure — not just the RMSE number — tells you what the model missed. Everything is fit through pipelines so preprocessing never leaks test information.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
