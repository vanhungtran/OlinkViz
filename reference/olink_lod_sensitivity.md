# LOD sensitivity: OLS, rank, and Tobit for flagged assays

For each assay, fit three models with NPX as the response and `exposure`
(plus optional covariates) as predictors:

1.  ordinary least squares on NPX;

2.  OLS on `rank(NPX)`;

3.  left-censored Tobit at the assay LOD via
    `survival::survreg(..., dist = "gaussian")` when survival is
    installed.

Use this for assays with a high fraction below LOD; do not treat a
single OLS fit as definitive for heavily censored proteins.

## Usage

``` r
olink_lod_sensitivity(
  data,
  assays,
  exposure,
  covariates = NULL,
  assay_col = NULL,
  value_col = NULL,
  sample_col = NULL,
  lod_col = NULL,
  lod_value = NULL
)
```

## Arguments

- data:

  Long-format NPX data.frame or `OlinkExperiment`.

- assays:

  Character vector of assay names to analyse.

- exposure:

  Name of the exposure / trait column (predictor of NPX).

- covariates:

  Optional character vector of covariate column names.

- assay_col, value_col, sample_col, lod_col:

  Column names; auto-detected when `NULL`.

- lod_value:

  Numeric LOD used when no LOD column is available (default `NULL` uses
  the per-row LOD column, or 0 if absent).

## Value

A data.frame with one row per assay and method (`ols`, `rank`, `tobit`),
columns `assay`, `method`, `estimate`, `se`, `p`, `pct_below_lod`, and
`n`.

## See also

[`olink_lod_summary`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_summary.md),
[`olink_associate`](https://vanhungtran.github.io/OlinkViz/reference/olink_associate.md)

## Examples

``` r
# \donttest{
d <- probc
# synthetic exposure for the example
if ("Project" %in% names(d)) {
  olink_lod_sensitivity(d, assays = head(unique(d$Assay), 2),
                        exposure = "Project")
}
#>   assay method    estimate         se            p pct_below_lod   n
#> 1  AREG    ols  -0.5482590 0.08552849 1.120109e-09      55.72917 192
#> 2  AREG   rank -47.6875000 7.25968283 4.733930e-10      55.72917 192
#> 3  AREG  tobit  -0.4399249 0.08942033 8.665883e-07      55.72917 192
#> 4  ARNT    ols  -0.2640782 0.14231059 6.505273e-02       0.00000 192
#> 5  ARNT   rank -12.3958333 7.99144608 1.225328e-01       0.00000 192
#> 6  ARNT  tobit  -0.2640782 0.14156745 6.212703e-02       0.00000 192
# }
```
