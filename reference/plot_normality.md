# Shapiro-Wilk normality check across assays

Evaluates distributional normality per assay (and optionally per group
or timepoint) using Shapiro-Wilk tests, adjusts p-values with
Benjamini-Hochberg FDR, and visualizes the resulting p-value
distribution while flagging non-normal assays.

## Usage

``` r
plot_normality(
  data,
  group = NULL,
  time = NULL,
  assay_col = NULL,
  value_col = NULL,
  alpha = 0.05,
  use_fdr = TRUE,
  title = NULL
)
```

## Arguments

- data:

  A data.frame in long format, or an
  [OlinkExperiment](https://vanhungtran.github.io/OlinkViz/reference/OlinkExperiment.md).

- group:

  Optional grouping column to stratify normality tests by group.

- time:

  Optional timepoint column to stratify normality tests by time.

- assay_col, value_col:

  Optional column names. If \`NULL\`, auto-detected.

- alpha:

  Significance threshold for flagging departure from normality (default
  \`0.05\`).

- use_fdr:

  Logical; compare FDR-adjusted p-values (\`TRUE\`, default) or raw
  Shapiro-Wilk p-values (\`FALSE\`) against \`alpha\`.

- title:

  Plot title.

## Value

A ggplot object. \`attr(p, "normality_table")\` contains the full
Shapiro-Wilk test table (\`Assay\`, optional strata, \`n\`, \`W\`,
\`p.value\`, \`p.adj\`, \`normal\`).

## Examples

``` r
# \donttest{
plot_normality(probc[probc$Timepoint == 1, ], group = "Project")

# }
```
