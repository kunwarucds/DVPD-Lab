# Lab 7 · Decision Trees

## Objective

Follow a tree by hand, measure node impurity (Gini/entropy), grow a
CART-style classifier from scratch, then train, inspect, prune and
evaluate scikit-learn classification and regression trees. (Moved
here from the original Lab 5 notebook; content unchanged apart from
numbering.)

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 2 (context) | Tree induction as greedy loss (impurity) minimization |
| Lab list 9–10 | Classification/regression libraries used stepwise; preprocessing pipelines |

## Concepts covered

- Tracing a row through hand-drawn trees; deterministic tie-breaking
- Gini impurity, entropy, information gain — computed by hand and in code
- From-scratch recursive CART classifier (incl. the XOR limit of greedy splits)
- scikit-learn trees on Iris: `fit`/`predict`/`predict_proba`, text rules, decision paths, decision regions
- Complexity control: `max_depth`, leaf/sample minimums, cost-complexity pruning (`ccp_alpha`)
- Held-out evaluation: confusion matrix, precision/recall/F1, balanced accuracy vs dummy baseline
- Feature importance: impurity-based vs permutation importance
- Regression trees: leaf-mean/median logic, step predictions, extrapolation limits, MAE/RMSE/R²
- Real-data preparation: numeric scaling (unnecessary), one-hot encoding, pipeline imputation
- Tree families: ID3, C4.5, CART, random forest, gradient boosting

## Dataset

Built into the notebook: an 8-row hours/pass toy set, scikit-learn's
Iris (petal features), a noisy sine regression, and a tiny mixed-type
table for the preprocessing demo. No external files needed.

## How to run

```bash
conda activate DVPD
jupyter lab            # or: nvim Lab7/main.ipynb  (kernel: python3)
```

Run all cells top to bottom. Required: `numpy`, `pandas`,
`matplotlib`, `scikit-learn`.

## Key outputs

- Hand-verified split gains (root Gini 0.46875; best split at 4.5 h)
- Scratch tree assertions (root threshold, XOR no-split behaviour)
- `export_text` rules, tree plot, decision-region plot for Iris
- Depth/pruning comparison table (train vs CV accuracy, leaf counts)
- Classification report + confusion matrix; importance table
- Regression step-function figure for shallow vs deep trees

## Inference

Deeper trees keep fitting training noise while CV accuracy stalls;
cost-complexity pruning trades a little training accuracy for a much
smaller tree. Tree plots describe the fitted model only — they are
not causal evidence about the features.

## Exercises

See the **Practice** section at the end of `main.ipynb`, with worked
answers under *Check your work*.
