# Olink NPX modelling checklist

Short rules for association, prediction, and nomination analyses on
Olink NPX panels. Keep the three jobs separate in code, tables, and
claims.

## Details

- Association:

  Does protein track the outcome after confounders? Use
  [`olink_associate()`](https://vanhungtran.github.io/OlinkViz/reference/olink_associate.md)
  (effect per 1 SD NPX, FDR). Do not claim that feature-selection votes
  are adjusted effects.

- Prediction:

  Does the proteome improve discrimination versus a clinical baseline?
  Use
  [`olink_predict_cv()`](https://vanhungtran.github.io/OlinkViz/reference/olink_predict_cv.md)
  (stratified CV, train-only scaling). Split before imputation, scaling,
  or oversampling.

- Nomination / FS:

  Which proteins recur across selectors? Report votes and stability;
  list clinical voters separately from proteins.

**Before fitting**

- Freeze cohort, outcome, \\n\\, and event counts.

- Document NPX column and panel version.

- Tabulate percent below LOD
  ([`olink_lod_summary()`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_summary.md));
  run LOD sensitivity for flagged assays
  ([`olink_lod_sensitivity()`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_sensitivity.md)).

- Review plate/QC; pre-specify any batch rule.

**Association**

- Effect per 1 SD NPX (or a stated unit).

- Prespecified covariates; FDR across assays.

**Prediction**

- Split (or folds) before SMOTE, scaling, imputation, and selection.

- Report a clinical-only baseline; then clinical + proteins.

- Nested or repeated CV for the primary prediction claim.

**Annotation**

- Feed protein symbols only into STRING / enrichment.

- State score cutoff and background; do not over-read “extracellular”
  enrichment on a plasma panel.

**Claim language**

- Keep association, prediction, and nomination separate.

- Prevalent outcomes do not support incident-risk claims without clear
  time order.

## See also

[`olink_lod_summary`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_summary.md),
[`olink_associate`](https://vanhungtran.github.io/OlinkViz/reference/olink_associate.md),
[`olink_predict_cv`](https://vanhungtran.github.io/OlinkViz/reference/olink_predict_cv.md),
[`olink_lod_sensitivity`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_sensitivity.md)
