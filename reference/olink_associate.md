# Per-assay association of NPX with an outcome

Fit one model per assay of the form `outcome ~ NPX + covariates`
(gaussian or binomial). When `standardize = TRUE` (default), NPX is
scaled to unit SD so estimates are effects **per 1 SD NPX**. P-values
are adjusted across assays with `p.adjust` (default Benjamini–Hochberg).

## Usage

``` r
olink_associate(
  data,
  outcome,
  assays = NULL,
  covariates = NULL,
  family = c("gaussian", "binomial"),
  standardize = TRUE,
  p_adjust = "BH",
  positive = NULL,
  assay_col = NULL,
  value_col = NULL,
  sample_col = NULL,
  conf_level = 0.95
)
```

## Arguments

- data:

  Long-format NPX data.frame or `OlinkExperiment`.

- outcome:

  Name of the outcome column (sample-level).

- assays:

  Optional character vector of assays; default is all assays.

- covariates:

  Optional character vector of covariate column names.

- family:

  `"gaussian"` or `"binomial"`.

- standardize:

  Logical; scale each assay NPX to mean 0, SD 1 before fitting (default
  `TRUE`).

- p_adjust:

  Method passed to [`p.adjust`](https://rdrr.io/r/stats/p.adjust.html)
  (default `"BH"`).

- positive:

  For binomial outcomes, the level coded as 1. Default is the second
  level of the outcome.

- assay_col, value_col, sample_col:

  Column names; auto-detected when `NULL`.

- conf_level:

  Confidence level for Wald intervals (default 0.95).

## Value

A data.frame with columns `assay`, `estimate`, `se`, `ci_low`,
`ci_high`, `p`, `padj`, `n`, `model` (`"crude"` or `"adjusted"`), and
`family`. For binomial models, `estimate` is a log-odds coefficient (per
SD when standardized); exponentiate for an odds ratio.

## Details

This is an **association** screen, not a prediction or feature-selection
claim. For clinical-baseline prediction with train-only scaling inside
folds, use
[`olink_predict_cv()`](https://vanhungtran.github.io/OlinkViz/reference/olink_predict_cv.md).
For heavily censored assays, see
[`olink_lod_sensitivity()`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_sensitivity.md).

## See also

[`olink_lod_summary`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_summary.md),
[`olink_predict_cv`](https://vanhungtran.github.io/OlinkViz/reference/olink_predict_cv.md),
[`olink_modelling_checklist`](https://vanhungtran.github.io/OlinkViz/reference/olink_modelling_checklist.md)

## Examples

``` r
# \donttest{
d <- probc
if ("Project" %in% names(d)) {
  head(olink_associate(d, outcome = "Project",
                       assays = head(unique(d$Assay), 5),
                       family = "binomial"))
}
#>    assay   estimate        se     ci_low     ci_high            p         padj
#> 5 BTN3A2  1.6264265 0.2438983  1.1483946  2.10445845 2.584989e-11 1.292495e-10
#> 4  BIRC2 -1.4205587 0.2270425 -1.8655539 -0.97556354 3.929678e-10 9.824195e-10
#> 1   AREG -1.0498323 0.1972634 -1.4364614 -0.66320314 1.026424e-07 1.710706e-07
#> 3  BACH1 -0.6793483 0.1642620 -1.0012959 -0.35740080 3.537794e-05 4.422242e-05
#> 2   ARNT -0.2722979 0.1485859 -0.5635209  0.01892514 6.686272e-02 6.686272e-02
#>     n model   family
#> 5 192 crude binomial
#> 4 192 crude binomial
#> 1 192 crude binomial
#> 3 192 crude binomial
#> 2 192 crude binomial
# }
```
