# ML Practice Programs

<!-- BOOK-NAV-START -->
## Contents

| Chapter | Type |
|---|---|
| 01 · [Programs](#programs) | Chapter |
| 02 · [Run Any Program](#run-any-program) | Chapter |
| 03 · [Author](#author) | Chapter |
| 04 · [AI-maintained project notes (secondary — 2026-11-13)](#ai-maintained-project-notes-secondary-2026-11-13) | Chapter |
| 05 · [Engineering Audit & Handover — 2026-11-17](#engineering-audit-handover-2026-11-17) | Chapter |
| 06 · [Confirmed findings](#confirmed-findings) | Section |
| 07 · [Next actions](#next-actions) | Section |
| 08 · [Examples Used](#examples-used) | Chapter |
<!-- BOOK-NAV-END -->

---


Foundational ML algorithms implemented from scratch in NumPy — no sklearn, no magic. Built to understand what's actually happening inside the models.

## Programs

| File | Algorithm | Concept |
|------|-----------|---------|
| `linear_regression.py` | Linear Regression | Gradient descent, MSE |
| `knn_classifier.py` | K-Nearest Neighbours | Euclidean distance, majority vote |
| `naive_bayes.py` | Gaussian Naive Bayes | Bayes theorem, log-likelihood |

## Run Any Program

```bash
python programs/linear_regression.py
python programs/knn_classifier.py
python programs/naive_bayes.py
```

Requires: `numpy` only.

## Author

Dharavath Satvik — M.Tech CSE, Amity Hyderabad


---

## AI-maintained project notes (secondary — 2026-11-13)

This section supplements the maintainer-authored README above. The original text has been restored verbatim from Git-history baseline `feaca5aded57436f4fae073bbc1cbe0a54c7d1b8`; this addendum does not replace or certify the original claims.

- The current source tree, runtime data and tests are the implementation source of truth. Roadmap items, draft PRs and AI-generated descriptions are not shipped features by themselves.
- Preserve real and maintainer-provided data. Never silently substitute generated or placeholder data. Clearly label and isolate synthetic fixtures.
- Mark unverified sources, identifiers, metrics, benchmark results and external claims as unknown/unverified rather than guessing.
- Verify setup, execution, tests and public claims against the exact current commit before using this repository in a job, research or academic application.
- See [MODEL_AUDIT_ROUTER.md](MODEL_AUDIT_ROUTER.md) for independent model review instructions and the merge gate.

---

## Engineering Audit & Handover — 2026-11-17

**Review scope:** default branch `main`; static inspection of `programs/knn_classifier.py`. Runtime tests were not executed.

### Confirmed findings
- `KNNClassifier.fit()` stores arrays without checking that inputs are non-empty, two-dimensional, length-aligned, or shape-compatible.
- `predict_single()` assumes `fit()` has already been called. Calling it before fitting will fail indirectly rather than raising a clear model-state error.
- When `k` exceeds the number of training samples, slicing silently uses all available samples instead of rejecting or warning about the configuration.
- The example uses a seeded synthetic two-class dataset; its printed accuracy is a demonstration result, not a benchmark on a real dataset.

### Next actions
1. Validate training/prediction shapes, empty arrays, label alignment, and fitted state.
2. Define and test behavior for `k > n_samples` and deterministic vote ties.
3. Add unit tests for distance, fit, prediction, invalid inputs, and the other algorithms.

**Verification status:** static KNN inspection only; example execution and automated tests remain unverified.

---

## Examples Used
- Predicting house prices with linear regression
- Classifying a sample using k-nearest neighbours
- Applying Bayes' theorem to spam classification

