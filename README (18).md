# Lab 11 · Stochastic Optimization: Local vs Global, Random & Grid Search

## Objective

Visualize rugged optimization surfaces, demonstrate premature convergence of gradient descent, compare random vs grid search under equal budgets, and study SGD noise floors vs decayed learning rates.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 4 | Local vs global optimization; premature convergence; visualization for function optimization; stochastic optimization algorithms; random search and grid search; SGD introduction; convergence criteria and LR selection |

## Concepts covered

- Rastrigin and Ackley contour maps with global minima marked
- Finite-difference gradient descent from 25 starts: endpoints map showing local-minimum trapping
- Random search vs grid search on Ackley with equal ~5000-evaluation budgets; best-so-far curves
- SGD on a quadratic bowl: constant vs decayed learning-rate loss curves (noise floor)
- Convergence-criteria comparison table

## Dataset

Analytic test functions (Rastrigin, Ackley, quadratic bowl) evaluated in-notebook — the standard benchmarks for global optimization since no dataset is needed.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab11/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Contour figures for both test functions
- GD endpoint scatter: only starts near the centre reach f≈0
- Best-so-far log curves for random vs grid search with printed best points
- Smoothed SGD loss curves: plateau (constant lr) vs settling (decayed lr)

## Inference

Gradient descent converges perfectly — into the wrong bowl: only a minority of Rastrigin starts find the global minimum. Random and grid search fail differently (blindness vs resolution), and SGD's constant-lr noise floor is removed by schedule decay, not by more steps.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
