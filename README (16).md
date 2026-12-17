# Lab 10 · Convex Sets, Convex Functions & Convex Optimization

## Objective

Define convexity for sets and functions, test it numerically, verify Lab 9's MSE bowl via Hessian eigenvalues, and solve ridge/LP/geometric programs that enjoy the global-optimum guarantee.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 3 | Affine and convex sets; operations preserving convexity; convex functions and basic properties; convex optimization; linear optimization; geometric programming; convex vs non-convex ML problems |

## Concepts covered

- Segment test for convex (disk) vs non-convex (annulus) sets; affine line Ax=b convex
- Preservation demos: intersection of disks, affine image of a disk
- Function convexity via second derivative: x², |x|, exp vs sin, x⁴−3x² plots
- MSE Hessian eigenvalues > 0 (strict convexity); ridge shifts spectrum by λ
- Ridge regression: closed form == gradient descent (single global minimum)
- LP feasible polygon (grid-masked half-space intersection) with corner optimum
- Geometric program 2/x + 3x solved raw and in log variables

## Dataset

Seeded synthetic regression data (same generator as Lab 9); analytic sets/functions for the convexity tests.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab10/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Segment-membership verdicts for disk/annulus/line/intersection/affine image
- f and f'' plots showing where sin and x⁴−3x² go non-convex
- Hessian eigenvalue table for λ = 0/1/10
- Ridge closed-form vs GD parameter agreement
- Feasible-polygon figure with optimum marker; GP raw-vs-log agreement at √(2/3)

## Inference

The MSE Hessian is positive definite, so Lab 9's bowl has one global minimum and every descent arrives; ridge steepens it via eigenvalue shift. Convexity converts optimisation from search into a guarantee — non-convex ML problems (Lab 11) lose that guarantee.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
