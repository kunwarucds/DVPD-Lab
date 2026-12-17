# Lab 9 · Optimization Foundations, Least Squares & Gradient Descent

## Objective

Frame modelling as loss minimisation: visualise the least-squares surface, solve it in closed form, then implement batch GD, SGD and mini-batch GD with a learning-rate sweep and convergence test, plus a linear program.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 2 | Mathematical optimization; least squares & linear programming; optimization and ML; choosing an algorithm |
| Unit 4 | Gradients and their role; batch/stochastic/mini-batch descent; convergence criteria; learning-rate selection |

## Concepts covered

- MSE loss surface contour for y = wx + b with true/start markers
- Closed-form least squares via normal equations/`lstsq`; analytic gradient vs finite differences
- Batch GD from scratch reaching the closed-form optimum
- SGD and mini-batch (32) from scratch; three-path contour comparison
- Learning-rate sweep table (crawl / converge / diverge)
- Gradient-norm convergence criterion with early stop
- Linear program solved exactly with `scipy.optimize.linprog` (`highs`)

## Dataset

Seeded synthetic regression data (200 points, y = 3x + 7 + N(0, 1.5)) generated in-notebook; the LP is a two-variable profit maximisation.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab9/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Loss-surface contour with optimum region visible
- Least-squares parameters with gradient ≈ 0; finite-difference check
- Three descent paths converging to the same optimum
- LR sweep table showing divergence at lr=0.5
- LP optimum (x=1, y=3, profit 18) verified against constraints

## Inference

All three descent variants reach the closed-form optimum; the learning rate alone decides between crawling, converging and diverging, and the gradient norm certifies when to stop. The LP shows a second, exact solver family for linear objectives.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
