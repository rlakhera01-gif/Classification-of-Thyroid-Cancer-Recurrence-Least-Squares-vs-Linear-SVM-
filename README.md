# Thyroid recurrence classification

Can a linear support vector machine improve on least squares when the classes are imbalanced?

On **383 retrospective records**, the tuned SVM averaged **0.945 balanced accuracy** across five outer folds. Least squares averaged 0.925.

[Notebook](notebooks/Thyroid_Recurrence_LS_vs_SVM.ipynb) · [Dataset](data/Thyroid_Diff.csv) · [Original presentation](reports/Thyroid_Recurrence_LS_vs_SVM.pptx)

## Evaluation

| Model | Mean balanced accuracy across five outer folds | Outer-fold standard deviation | Separate 77-row holdout |
|---|---:|---:|---:|
| Least squares with a 0.5 cutoff | 0.925 | 0.034 | 0.932 |
| Class-weighted linear SVM | 0.945 | 0.024 | 0.955 |

Balanced accuracy gives equal weight to sensitivity and specificity.

Both pipelines impute missing values, standardize age and encode categories inside each training split. The SVM searches five values of C using five inner folds. The outer folds are shared by both methods.

A separate stratified split uses 306 training records and 77 held-out records. The full-data cross-validation and the holdout use the same underlying records.

The presentation documents the original course analysis. The notebook now repeats tuning within every outer training fold.

## Scope

The target in the CSV is `Recurred`. The recorded treatment response is included as a predictor.

A prospective model would need an explicit prediction time and a review of which fields were known then. This exercise establishes no clinical utility.

## Run

Use Python 3.12 in a virtual environment from the repository root.

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/Thyroid_Recurrence_LS_vs_SVM.ipynb
```

Run all cells in order. A rare level can be absent from a training fold. The encoder maps unseen categories to zeros and scikit-learn may report a warning.
