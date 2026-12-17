# Lab 3 · Eigenvalues, SVD & PCA

## Objective

Understand eigen-decomposition, build SVD and low-rank approximation by hand, expose kernel/range, and implement PCA from scratch verified against scikit-learn.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Eigenvalues and eigenvectors; matrix factorizations; SVD; kernel and range; dimensionality reduction; eigenvectors/values in PCA; PCA in preprocessing |

## Concepts covered

- Eigenvalues/eigenvectors: hand example, `np.linalg.eig`, trace/determinant identities
- Power iteration from scratch for the dominant eigenvector
- SVD reconstruction, singular values, rank reveal
- Low-rank approximation error vs rank (true rank-3 matrix + noise)
- Kernel/null space and range from singular vectors (rank-nullity)
- PCA from scratch (center → covariance → eigen → project) vs `sklearn.decomposition.PCA`; scree plot and 2-D projection

## Dataset

scikit-learn's bundled Iris dataset (150 flowers, 4 features) for PCA; seeded synthetic matrices for SVD/low-rank/kernel demos; Lab 2's `student.csv` scores for the practice PCA.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab3/main.ipynb  (kernel: python3)
```

Open `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). The notebook locates the repo root
automatically, so it works from the repo root or from this folder.
Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Key outputs

- Eigen checks `A v = λ v`, power iteration converging to λ=3
- SVD reconstruction error ≈ 0; low-rank error collapsing at rank 3
- Kernel vector with `A @ v ≈ 0`; PCA explained-variance ratios matching sklearn
- Scree plot and PC1-PC2 species scatter

## Inference

Two principal components keep about 98% of Iris variance and species still separate, so petal features dominate and sepal features are largely redundant — PCA removes redundancy without losing signal.

## Exercises

See the **Practice** section at the end of `main.ipynb` — try each
question before scrolling to the worked answers.
