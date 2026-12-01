# Circular chord (Circos) plot of protein correlations or pathway links

Draws a circular chord diagram in \`ggplot2\` showing either pairwise
protein-protein correlations (\`type = "correlation"\`) grouped by
\`Panel\` around the perimeter, or protein-to-pathway/panel links
(\`type = "pathway"\`). Positive and negative correlations are
distinguished by color and chord transparency/width scales with
correlation strength.

## Usage

``` r
plot_circos(
  data,
  type = c("correlation", "pathway"),
  assays = NULL,
  top_n = 20L,
  method = c("spearman", "pearson"),
  r_cutoff = 0.55,
  pathway_map = NULL,
  assay_col = NULL,
  value_col = NULL,
  sample_col = NULL,
  panel_col = NULL,
  palette = NULL,
  title = NULL
)
```

## Arguments

- data:

  A data.frame (long or wide format) or an
  [OlinkExperiment](https://vanhungtran.github.io/OlinkViz/reference/OlinkExperiment.md).

- type:

  \`"correlation"\` (default) or \`"pathway"\`.

- assays:

  Optional character vector of assay names to include.

- top_n:

  Maximum number of most variable assays to display (default \`20\`).

- method:

  Correlation method when \`type = "correlation"\`: \`"spearman"\`
  (default) or \`"pearson"\`.

- r_cutoff:

  Minimum absolute correlation \`\|r\|\` to draw a chord (default
  \`0.55\`).

- pathway_map:

  Optional 2-column data.frame (\`Assay\`, \`Pathway\`) or named list
  used when \`type = "pathway"\`. If \`NULL\`, uses \`Panel\` or
  \`Pathway\` column from \`data\`.

- assay_col, value_col, sample_col, panel_col:

  Optional column names. If \`NULL\`, auto-detected.

- palette:

  Optional color palette for outer sectors.

- title:

  Plot title.

## Value

A ggplot object. \`attr(p, "edges")\` contains the plotted chord table.

## Examples

``` r
# \donttest{
plot_circos(probc[probc$Timepoint == 1, ], top_n = 18, r_cutoff = 0.5)
#> Dropped assay-level column(s) from wide pivot: OlinkID, UniProt, Panel, Panel_Version, PlateID
#> Averaging 96 replicate(s) across assay-sample combinations

# }
```
