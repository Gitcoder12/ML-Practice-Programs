# ML Mastery

A hands-on machine learning learning lab: implement core algorithms from scratch, understand the mathematics behind them, test edge cases, and build toward reliable applied ML.

## Learning path

| Stage | Focus | Outcome |
|---|---|---|
| 1. Foundations | NumPy, vectors, matrices, probability, statistics | Understand the building blocks |
| 2. Core algorithms | Regression, KNN, Naive Bayes and more | Implement models from scratch |
| 3. Evaluation | Train/test splits, metrics, cross-validation, leakage checks | Measure models correctly |
| 4. Optimization | Gradient descent, regularization, feature scaling | Improve learning behavior |
| 5. Applied ML | Real datasets, preprocessing, pipelines | Build reproducible workflows |

## Current programs

| File | Algorithm | Concepts |
|---|---|---|
| `programs/linear_regression.py` | Linear Regression | Gradient descent, mean squared error |
| `programs/knn_classifier.py` | K-Nearest Neighbours | Euclidean distance, majority vote |
| `programs/naive_bayes.py` | Gaussian Naive Bayes | Bayes' theorem, log-likelihood |

## Run a program

```bash
python programs/linear_regression.py
python programs/knn_classifier.py
python programs/naive_bayes.py
```

**Dependency:** NumPy.

## Working principles

- Prefer clear implementations over black-box shortcuts.
- Explain the mathematics and assumptions behind each algorithm.
- Add tests for normal cases, edge cases, and invalid inputs.
- Separate demonstration datasets from real-world evaluation.
- Record measured results; never present synthetic-demo accuracy as a benchmark.

## Author

Dharavath Satvik

---

## Engineering notes

The source tree and tests are the implementation source of truth. Verify setup, execution, and test results against the exact commit before relying on claims in academic or professional work.
