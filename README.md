# Lab 2 · Matrix Operations & Linear Algebra Foundations

## Objective

Build fluency with vectors and matrices — addition, multiplication, transpose, inverse, norms — and see a dataset treated as a matrix, preparing for eigen-decomposition, SVD and PCA.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Vectors and matrices; matrix operations: addition, subtraction, multiplication; linear transformations and subspaces (intro) |

## Concepts covered

- Vector addition, scaling, dot product (from scratch and NumPy)
- Matrix multiplication: shape rules, triple-loop implementation, shape-mismatch errors
- Transpose, identity, inverse, determinant, solving Ax = b
- L1/L2/L∞ norms and cosine angle between vectors
- Dataset-as-matrix: column means, weighted composite score X @ w, covariance and correlation matrices

## Dataset

`student.csv` (in this folder): 1000 students with gender, demographics and math/reading/writing scores. The three score columns form the working matrix.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab2/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Hand-verified matmul (`from scratch` == NumPy) and failed `(2x3)@(2x3)` shape error
- Inverse check `A @ A⁻¹ = I` and `solve(A,b) == A⁻¹b`
- Composite-score histogram and score correlation heatmap

## Inference

Math/reading/writing scores correlate at roughly 0.8-0.9, so the three columns carry largely redundant information — the motivation for dimensionality reduction in Lab 3.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
