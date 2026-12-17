# Lab 12 · Metaheuristics Capstone — Genetic Algorithms & Simulated Annealing

## Objective

Implement GA and SA from scratch, race them at equal evaluation budgets on a rugged surface across seeds, apply a binary GA to feature selection, and summarize on a dashboard. DE/PSO are named but, per scope, not implemented.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 5 | Heuristic vs metaheuristic optimization; genetic algorithms; simulated annealing (DE & PSO named in syllabus, out of scope here) |
| Unit 4 (context) | Global optimization beyond gradient methods |
| Lab list 11 | Dashboard presentation of results |

## Concepts covered

- Generic real-coded GA from scratch: tournament-style parent pool, blend crossover, decaying Gaussian mutation, elitism
- Problem A: GA fits y = wx + b by MSE (convergence curve + fitted line)
- Simulated annealing from scratch: geometric cooling, Metropolis acceptance, best-tracking
- Problem B: GA vs SA on Rastrigin at equal 20k-evaluation budgets × 3 seeds (medians printed)
- Binary-encoding GA for KNN feature selection (fitness = validation accuracy − sparsity penalty)
- Four-panel capstone dashboard: GA curve, SA curve, SA trajectory, shootout bar chart

## Dataset

Seeded synthetic regression (Problem A, true w=3, b=7), the analytic Rastrigin function (Problem B), and a `make_classification` dataset (12 features, 4 informative) for feature selection.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab12/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- GA convergence curve on log scale and fitted-vs-truth line plot
- SA trajectory over the Rastrigin contour map
- Per-seed GA/SA best values and medians at equal budgets
- Selected feature subset with validation accuracy vs all-features baseline
- Capstone dashboard figure

## Inference

At equal budgets the GA reaches f≈0 on Rastrigin from every seed, while
SA's seed-to-seed spread (f=0.00 to 1.08) shows its single-walker risk —
medians across seeds, not single runs, are the honest comparison. The binary GA shows metaheuristics earning their keep exactly where gradients cannot go: discrete subset choice.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
