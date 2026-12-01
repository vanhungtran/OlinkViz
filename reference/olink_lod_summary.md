# Per-assay percent of values below the limit of detection

Tabulate, for every assay (and panel when present), the percentage of
samples with NPX at or below the LOD and flag assays that exceed a
study-chosen threshold. Complements
[`plot_lod()`](https://vanhungtran.github.io/OlinkViz/reference/plot_lod.md),
which draws the same quantities; use this table for QC freezes and LOD
sensitivity.

## Usage

``` r
olink_lod_summary(
  data,
  assay_col = NULL,
  value_col = NULL,
  lod_col = NULL,
  panel_col = NULL,
  threshold = 25
)
```

## Arguments

- data:

  A data.frame in long format (one row per sample and assay) with an LOD
  column, or an `OlinkExperiment`.

- assay_col, value_col, lod_col, panel_col:

  Column names. If `NULL`, auto-detected (`LOD`/`PlateLOD`/`MaxLOD` for
  LOD).

- threshold:

  Flag assays with `pct_below_lod` strictly greater than this percentage
  (default 25).

## Value

A data.frame with one row per assay (and panel), columns `Assay`,
`Panel`, `pct_below_lod`, `pct_above_lod`, `n`, and `flagged`.

## Details

The default threshold (`25`) flags assays with more than 25 percent of
values below LOD, a convention used in cardiometabolic Olink screens.
Adjust it for your study; it is not a manufacturer rule.

## See also

[`plot_lod`](https://vanhungtran.github.io/OlinkViz/reference/plot_lod.md),
[`olink_lod_sensitivity`](https://vanhungtran.github.io/OlinkViz/reference/olink_lod_sensitivity.md),
[`olink_modelling_checklist`](https://vanhungtran.github.io/OlinkViz/reference/olink_modelling_checklist.md)

## Examples

``` r
# \donttest{
head(olink_lod_summary(probc, threshold = 25))
#>     Assay                           Panel pct_below_lod pct_above_lod   n
#> 76  PRDX5 Olink Target 96 Immune Response      60.41667      39.58333 192
#> 84  SRPK2 Olink Target 96 Immune Response      60.41667      39.58333 192
#> 58  KRT19 Olink Target 96 Immune Response      59.89583      40.10417 192
#> 62   LY75 Olink Target 96 Immune Response      59.89583      40.10417 192
#> 122  DNER    Olink Target 96 Inflammation      58.85417      41.14583 192
#> 129  GDNF    Olink Target 96 Inflammation      58.85417      41.14583 192
#>     flagged
#> 76     TRUE
#> 84     TRUE
#> 58     TRUE
#> 62     TRUE
#> 122    TRUE
#> 129    TRUE
# }
```
