# Weighted co-expression module analysis (WGCNA) for Olink data

Performs signed or unsigned weighted co-expression network analysis on
Olink NPX data: selects a soft-thresholding power for scale-free
topology, computes the Topological Overlap Matrix (TOM), identifies
co-expression modules via hierarchical clustering, extracts module
eigengenes (PC1), and visualizes either module-trait correlations
(\`type = "module_trait"\`, default), soft-thresholding diagnostics
(\`type = "soft_threshold"\`), top hub proteins per module (\`type =
"hubs"\`), batch-harmonized module eigengene trajectories/distributions
(\`type = "eigengenes"\`), or concentric hub-protein co-expression
networks (\`type = "network"\`, inspired by \`hdWGCNA\`).

## Usage

``` r
plot_wgcna(
  data,
  traits = NULL,
  type = c("module_trait", "soft_threshold", "hubs", "eigengenes", "network",
    "enrichment"),
  power = NULL,
  network_type = c("signed", "unsigned"),
  min_module_size = 8L,
  top_n = 120L,
  top_hubs = 5L,
  assay_col = NULL,
  value_col = NULL,
  sample_col = NULL,
  subject_id = NULL,
  group = NULL,
  time = NULL,
  batch = NULL,
  annotate_modules = TRUE,
  pathway_map = NULL,
  panel_col = NULL,
  enrich = FALSE,
  top_terms = 5L,
  repeated_measures = c("auto", "collapse", "within", "none"),
  title = NULL
)
```

## Arguments

- data:

  A data.frame (long or wide format) or an
  [OlinkExperiment](https://vanhungtran.github.io/OlinkViz/reference/OlinkExperiment.md).

- traits:

  Optional character vector of sample metadata column names to correlate
  with module eigengenes. If \`NULL\`, auto-detects numeric and
  low-cardinality categorical metadata columns.

- type:

  Plot type: \`"module_trait"\` (default), \`"soft_threshold"\`,
  \`"hubs"\`, \`"eigengenes"\`, or \`"network"\`.

- power:

  Soft-thresholding power. If \`NULL\` (default), automatically picks
  the lowest power reaching scale-free topology \`R^2 \>= 0.80\` (or the
  power maximizing \`R^2\`, typically 6–12).

- network_type:

  \`"signed"\` (default) or \`"unsigned"\`.

- min_module_size:

  Minimum number of proteins per module (default \`8\`).

- top_n:

  Number of most variable proteins to include (default \`120\`; set
  \`NULL\` to use all).

- top_hubs:

  Number of top hub proteins per module when \`type = "hubs"\` or
  inner-ring hubs when \`type = "network"\` (default \`5\`).

- assay_col, value_col, sample_col, subject_id, group, time:

  Optional column names. If \`NULL\`, auto-detected.

- batch:

  Optional batch/plate column name (e.g. \`"PlateID"\`). When provided
  with \`\>= 2\` levels, batch effects are residualized per protein
  before computing harmonized module eigengenes (inspired by
  \`hdWGCNA\`).

- annotate_modules:

  Logical; if \`TRUE\` (default), annotates each module label with its
  top hub protein and dominant \`Panel\`/pathway (or enriched pathway
  when \`enrich = TRUE\`).

- pathway_map:

  Optional 2-column data.frame (\`Assay\`, \`Pathway\`) or named list
  mapping assays to biological pathways/categories for module
  annotation. If \`NULL\`, auto-detects
  \`Panel\`/\`Pathway\`/\`Category\` in \`data\`.

- panel_col:

  Optional column name in \`data\` for protein panel/pathway annotation.
  If \`NULL\`, auto-detected.

- enrich:

  Logical; if \`TRUE\`, runs \`enrich_pathways()\` (via gprofiler2,
  requires internet) per module to annotate modules and populate \`type
  = "enrichment"\`. Default \`FALSE\` (uses offline Fisher's exact test
  against \`pathway_map\` or \`Panel\`/\`Pathway\` when \`type =
  "enrichment"\`).

- top_terms:

  Maximum number of enriched terms per module to display when \`type =
  "enrichment"\` (default \`5\`).

- repeated_measures:

  How to handle repeated measurements per subject: \`"auto"\` (default;
  uses mixed-effects \`lmer(ME ~ Trait + (1 \| subject_id))\` for trait
  p-values when \`subject_id\` has repeated samples), \`"collapse"\`
  (averages NPX to one independent row per subject before WGCNA),
  \`"within"\` (centers each protein within \`subject_id\` for
  longitudinal co-variation), or \`"none"\` (standard pooled
  \`cor.test()\`).

- title:

  Plot title.

## Value

A ggplot object. \`attr(p, "wgcna")\` contains \`modules\`,
\`module_annotations\`, \`module_enrichment\`, \`eigengenes\`,
\`trait_cor\`, \`trait_pval\`, \`power\`, \`soft_threshold\`, and
\`batch_harmonized\`.

## Examples

``` r
# \donttest{
plot_wgcna(probc[probc$Timepoint == 1, ], traits = c("Project", "Plate#"))
#> Auto-detected columns: group = 'Project'
#> Dropped assay-level column(s) from wide pivot: OlinkID, UniProt, Panel, Panel_Version, PlateID
#> Averaging 96 replicate(s) across assay-sample combinations

plot_wgcna(probc, type = "eigengenes", group = "Project", time = "Timepoint")
#> Dropped assay-level column(s) from wide pivot: OlinkID, UniProt, Panel, Panel_Version, PlateID
#> Averaging 768 replicate(s) across assay-sample combinations
#> Registered S3 method overwritten by 'lme4':
#>   method           from
#>   na.action.merMod car 

plot_wgcna(probc[probc$Timepoint == 1, ], type = "network")
#> Auto-detected columns: group = 'Project'
#> Dropped assay-level column(s) from wide pivot: OlinkID, UniProt, Panel, Panel_Version, PlateID
#> Averaging 96 replicate(s) across assay-sample combinations

plot_wgcna(probc[probc$Timepoint == 1, ], type = "enrichment")
#> Auto-detected columns: group = 'Project'
#> Dropped assay-level column(s) from wide pivot: OlinkID, UniProt, Panel, Panel_Version, PlateID
#> Averaging 96 replicate(s) across assay-sample combinations

# }
```
