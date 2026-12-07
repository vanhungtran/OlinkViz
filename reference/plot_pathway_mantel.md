# Spearman matrix with Mantel links to pathway references

Draws the linkET-style figure used for pathway correlation: an
upper-triangle Spearman matrix (square colour and size are rho, stars
are unadjusted P), a node on each diagonal cell, and a curved Mantel
link from each pathway reference to each assay. Set \`show_coef = TRUE\`
to print rho in each cell. With \`sources\` left unset, the anchors are
Gene Ontology (biological process, cellular component and molecular
function), KEGG, Reactome and WikiPathways. A reference with no term in
these assays is omitted. Every enriched term in a reference is used
unless \`max_terms\` is set.

## Usage

``` r
plot_pathway_mantel(
  data,
  assays = NULL,
  sources = NULL,
  source_labels = NULL,
  pathway_map = NULL,
  assay_col = NULL,
  value_col = NULL,
  sample_col = NULL,
  top_n = 16,
  order = "hclust",
  frame = NULL,
  max_terms = Inf,
  min_members = 2,
  p_cutoff = 0.05,
  permutations = 999,
  seed = 912,
  organism = "hsapiens",
  caption = TRUE,
  show_coef = FALSE,
  subset_label = NULL,
  cohort = NULL,
  assay_note = NULL,
  sample_noun = "samples",
  width_mm = 180,
  font = "Arial"
)
```

## Arguments

- data:

  A data.frame in long format, or an
  [OlinkExperiment](https://vanhungtran.github.io/OlinkViz/reference/OlinkExperiment.md).

- assays:

  Assays to draw, in the wanted order when \`order\` is not \`"hclust"\`
  or \`"variance"\`. If NULL, the \`top_n\` assays with the largest
  variance are used.

- sources:

  Pathway references, one anchor each. g:Profiler source codes include
  \`"GO:BP"\`, \`"GO:CC"\`, \`"GO:MF"\`, \`"KEGG"\`, \`"REAC"\` and
  \`"WP"\`. NULL, the default, uses all six. When \`pathway_map\` is
  supplied and \`sources\` is NULL, every reference in the map is used,
  in the map's order.

- source_labels:

  Display labels for the anchors. A named character vector (names are
  \`sources\`) or an unnamed vector of the same length. Known sources
  have default labels (for example \`"GO:BP"\` is drawn as Biological
  Process).

- pathway_map:

  Optional pathway membership, used instead of calling g:Profiler.
  Either a data.frame with a protein column, a pathway column and a
  \`source\` column (the table returned by
  [`enrich_pathways`](https://vanhungtran.github.io/OlinkViz/reference/enrich_pathways.md)),
  or a named list of references. Each reference is a named list of
  character vectors of assays, or a data.frame of the same shape.

- assay_col, value_col, sample_col:

  Column names. Detected when NULL.

- top_n:

  Assays kept when \`assays\` is NULL. Default 16.

- order:

  \`"hclust"\` (average linkage on 1 - rho), \`"variance"\`, or a
  character vector giving the assay order.

- frame:

  Optional two-column data.frame of assay pairs to outline in black.
  Pairs that are not both in \`assays\` are skipped, with a warning.

- max_terms:

  Maximum number of terms kept in each reference. \`Inf\` (the default)
  keeps every term that meets \`min_members\`. A finite value keeps that
  many, in order of enrichment p-value when the map has one.

- min_members:

  A term is kept only when at least this many of the plotted assays
  belong to it. The same threshold applies after the tested assay is
  removed. Default 2.

- p_cutoff:

  Enrichment p-value cutoff passed to
  [`enrich_pathways`](https://vanhungtran.github.io/OlinkViz/reference/enrich_pathways.md).
  Used only when \`pathway_map\` is NULL.

- permutations:

  Permutations in each
  [`vegan::mantel`](https://vegandevs.github.io/vegan/reference/mantel.html)
  test. Default 999.

- seed:

  Random seed for the permutations. NULL leaves the seed unchanged.

- organism:

  Organism passed to
  [`enrich_pathways`](https://vanhungtran.github.io/OlinkViz/reference/enrich_pathways.md).

- caption:

  TRUE builds a caption from the tests. A character string is used as
  the caption. FALSE or NULL omits it.

- show_coef:

  Logical. If TRUE, print Spearman's rho to two decimals in each
  upper-triangle cell. Stars sit above the number. Default FALSE.

- subset_label, cohort, assay_note, sample_noun:

  Phrases inserted in the built caption. \`sample_noun\` is the unit
  after n (default \`"samples"\`).

- width_mm:

  Width the caption and label gaps are fitted to, in mm. Default 180.

- font:

  Font family for the labels. Default \`"Arial"\`.

## Value

A ggplot object. Attributes \`references\` (one row per anchor),
\`mantel\`, \`spearman\`, \`frames\` and \`height_mm\` (the height to
pass to `ggsave` at \`width_mm\`).

## Details

Each reference is one anchor. For a g:Profiler source the anchor is
every enriched term from that source that contains at least
\`min_members\` of the plotted assays (\`max_terms\` can cap the list).
The Mantel test compares the Euclidean distance of the assay's NPX with
the Euclidean distance of a leave-one-out pathway score: the mean NPX of
the other member assays in each term. NPX can be negative, so the
pathway distance is Euclidean rather than Bray-Curtis.

## Examples

``` r
if (FALSE) { # \dontrun{
day85 <- probc[probc$Time == 85, ]
plot_pathway_mantel(day85, assays = c("IL6", "IL8", "TNF", "IL13"))

plot_pathway_mantel(
  day85, assays = c("IL6", "IL8", "TNF", "IL13"),
  sources = c("KEGG", "REAC", "WP")
)

plot_pathway_mantel(
  day85, assays = c("IL6", "TNF", "IL13", "TANK"),
  pathway_map = list(
    KEGG = list(
      "IL-17 signaling" = c("IL6", "TNF", "IL13"),
      "NOD-like receptor signaling" = c("IL6", "TNF", "TANK")
    ),
    Reactome = list(
      "Cytokine signaling" = c("IL6", "TNF", "IL13", "TANK")
    )
  )
)
} # }
```
