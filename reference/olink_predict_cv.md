# Stratified CV AUC for clinical baseline vs clinical + proteins

Estimate discrimination with stratified `folds`-fold cross-validation.
Continuous predictors are scaled with **training-fold** means and SDs
only, then the same transform is applied to the test fold. No synthetic
oversampling is applied (split before any resampling-based balancing).

## Usage

``` r
olink_predict_cv(
  data,
  outcome,
  clinical,
  proteins = NULL,
  combine_proteins = FALSE,
  folds = 5L,
  seed = 1L,
  positive = NULL,
  assay_col = NULL,
  value_col = NULL,
  sample_col = NULL
)
```

## Arguments

- data:

  Long-format NPX data.frame or `OlinkExperiment`.

- outcome:

  Name of a binary outcome column.

- clinical:

  Character vector of clinical covariate column names used in every
  model.

- proteins:

  Optional character vector of protein assays to add. If `NULL`, only
  the clinical baseline is fit.

- combine_proteins:

  If `FALSE` (default), fit one clinical+protein model per protein. If
  `TRUE`, fit a single clinical + all-proteins model.

- folds:

  Number of stratified outer folds (default 5).

- seed:

  Random seed for fold assignment.

- positive:

  Level of `outcome` coded as the event (default: second level).

- assay_col, value_col, sample_col:

  Column names; auto-detected when `NULL`.

## Value

A list with class `"olink_predict_cv"` containing:

- `folds`:

  Per-fold AUC table (`fold`, `model`, `auc`).

- `summary`:

  Mean AUC, SE, and 95 percent Wald interval per model; `delta_auc` vs
  clinical baseline; paired t-test `delta_p` across folds when both
  models are present.

## Details

Always reports a clinical-only baseline. When `proteins` is supplied,
also reports clinical + each protein separately (default) or clinical +
all listed proteins together (`combine_proteins = TRUE`).

This is a **prediction** helper. It does not replace adjusted
association tests
([`olink_associate()`](https://vanhungtran.github.io/OlinkViz/reference/olink_associate.md))
or feature-selection nomination.

## See also

[`plot_roc`](https://vanhungtran.github.io/OlinkViz/reference/plot_roc.md),
[`olink_associate`](https://vanhungtran.github.io/OlinkViz/reference/olink_associate.md),
[`olink_modelling_checklist`](https://vanhungtran.github.io/OlinkViz/reference/olink_modelling_checklist.md)

## Examples

``` r
if (FALSE) { # \dontrun{
if (requireNamespace("pROC", quietly = TRUE)) {
  res <- olink_predict_cv(
    probc, outcome = "Project",
    clinical = intersect(c("Age", "Sex", "BMI"), names(probc)),
    proteins = head(unique(probc$Assay), 2),
    folds = 3, seed = 1
  )
  res$summary
}
} # }
```
