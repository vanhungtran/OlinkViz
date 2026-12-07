# Plots Generated from the Simulated Dataset (PROBC)

## About this document

This vignette demonstrates longitudinal and cross-sectional Olink NPX
visualizations generated directly from the bundled simulated dataset
[`probc`](https://vanhungtran.github.io/OlinkViz/reference/probc.md)
(`26` subjects, `2` treatment groups `"Group1"` and `"Group2"`, `9`
visits `1..85`, `184` assays across `2` Olink Target 96 panels).

``` r
library(OlinkViz)
library(ggplot2)
library(data.table)

PROBC <- as.data.frame(probc)
PROBC$Group <- factor(PROBC$Project)
PROBC$Timepoint_f <- factor(PROBC$Timepoint)

base <- PROBC[PROBC$Timepoint == 1, ]
early_late <- PROBC[PROBC$Timepoint %in% c(1, 29, 85), ]
```

### Bundled Datasets in `OlinkViz`

`OlinkViz` bundles 12 datasets across 6 cohorts:

- **Long COVID (`iris_longcovid`, `bansal_baseline57`,
  `bansal_longitudinal`, `bansal_univariate`):** IRIS longitudinal
  cohort (180 proteins, 7 visits) and Bansal et al. baseline (57
  samples), paired longitudinal (34 samples), and pre-computed Wilcoxon
  results (182 proteins).
- **Myasthenia Gravis (`beatmg_npx`, `beatmg_demo`,
  `beatmg_npx_merged`):** BeatMG trial NPX (~2,000 samples, 738
  proteins), clinical demographics (52 variables), and merged table.
- **Primary CNS Lymphoma (`pcnsl_olink`):** Wide-format CSF/plasma NPX
  matrix (172 samples, 1,007 proteins).
- **Tuberculosis (`qinfeng_npx`):** Song 2025 wide-format NPX dataset
  (66 samples, 92 proteins).
- **Down Syndrome (`tofa_data`, `tofa_dictionary`):** TOFA longitudinal
  NPX table (453,684 rows) and variable dictionary.
- **Simulated Cohort (`probc`):** Used throughout this vignette (`26`
  subjects, `2` groups `"Group1"` / `"Group2"`, `9` visits `1..85`,
  `184` assays across `2` Olink Target 96 panels).

### Preview of `probc` (`DT::datatable`)

``` r
if (requireNamespace("DT", quietly = TRUE)) {
  DT::datatable(
    head(PROBC, 50),
    rownames = FALSE,
    options = list(pageLength = 5, scrollX = TRUE)
  )
}
```

------------------------------------------------------------------------

## 1. Sample & Assay Quality Control

``` r
p_qc <- plot_qc(PROBC, color_by = "PlateID", sd_cutoff = 2.5)
p_lod <- plot_lod(PROBC, threshold = 75)
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(p_qc, p_lod, journal = "nature") &
    theme(
      legend.position  = "bottom",
      legend.box       = "horizontal",
      legend.box.just  = "center",
      legend.margin    = margin(0, 0, 0, 0),
      legend.spacing.x = unit(0.2, "cm"),
      legend.text      = element_text(size = 8),
      legend.title     = element_text(size = 8.5),
      strip.text       = element_text(size = 8)
    )
} else {
  p_qc
}
```

![](plots_using_simulated_data_files/figure-html/qc-lod-1.png)

``` r
plot_plate_qc(PROBC)
```

![](plots_using_simulated_data_files/figure-html/plate-qc-1.png)

### 1.2 Normality Checking (`plot_normality()`)

``` r
p_norm <- plot_normality(base, group = "Project")
p_norm
```

![](plots_using_simulated_data_files/figure-html/normality-1.png)

``` r
nt <- attr(p_norm, "normality_table")
non_norm <- nt[nt$Status == "Non-normal", ]
if (nrow(non_norm) > 0 && requireNamespace("DT", quietly = TRUE)) {
  non_norm$W <- round(non_norm$W, 3)
  non_norm$p.value <- signif(non_norm$p.value, 3)
  non_norm$p.adj <- signif(non_norm$p.adj, 3)
  DT::datatable(non_norm, rownames = FALSE,
                options = list(pageLength = 5, scrollX = TRUE))
}
```

### 1.3 NPX Summary Statistics by Group (`DT::datatable`)

``` r
dt_all <- as.data.table(PROBC)
sum_long <- dt_all[, .(
  N      = sum(!is.na(NPX)),
  Mean   = round(mean(NPX, na.rm = TRUE), 3),
  SD     = round(sd(NPX, na.rm = TRUE), 3),
  Median = round(median(NPX, na.rm = TRUE), 3),
  Min    = round(min(NPX, na.rm = TRUE), 3),
  Max    = round(max(NPX, na.rm = TRUE), 3)
), by = .(Panel, Assay, Timepoint, Project)]
sum_wide <- dcast(
  sum_long,
  Panel + Assay + Timepoint ~ Project,
  value.var = c("N", "Mean", "SD", "Median", "Min", "Max")
)
if (requireNamespace("DT", quietly = TRUE)) {
  DT::datatable(head(sum_wide[order(Panel, Assay, Timepoint)], 120),
                rownames = FALSE,
                options = list(pageLength = 5, scrollX = TRUE))
}
```

------------------------------------------------------------------------

## 2. Ordination & Clustered Expression

``` r
plot_dim_reduc(base, type = c("pca", "umap"), color = "Project",
               perplexity = 7, seed = 42)
```

![](plots_using_simulated_data_files/figure-html/pca-umap-1.png)

``` r
ps <- plot_scree(base, n_pcs = 10, title = "PROBC Baseline Variance Explained")
pl <- plot_loadings(base, components = 1:2, top_n = 8)
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(ps, pl, journal = "nature")
} else {
  pl
}
```

![](plots_using_simulated_data_files/figure-html/scree-loadings-1.png)

``` r
oe_base <- oe_from_long(base)
plot_heatmap(oe_base, scale = "row", show_rownames = FALSE,
             annotation_rows = "Panel",
             main = "PROBC Baseline Expression Heatmap")
```

![](plots_using_simulated_data_files/figure-html/heatmap-1.png)

### 2.1 Variance Partitioning Analysis (`plot_variance_partition()`)

``` r
p_vp1 <- plot_variance_partition(
  PROBC, factors = c("PPID", "Timepoint_f", "Project", "PlateID"),
  type = "bars", top_n = 15,
  title = "Top 15 Assays by Subject Variance"
)
p_vp2 <- plot_variance_partition(
  PROBC, factors = c("PPID", "Timepoint_f", "Project", "PlateID"),
  type = "violin",
  title = "Variance Explained Across All Assays"
)
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(p_vp1, p_vp2, journal = "nature") &
    theme(legend.position = "bottom")
} else {
  p_vp1
}
```

![](plots_using_simulated_data_files/figure-html/variance-partition-1.png)

------------------------------------------------------------------------

## 3. Single-Protein Longitudinal Profiles

### 3.1 Mean ± 95% CI Profile Over Time (`plot_mean_profile()`)

``` r
plot_mean_profile(PROBC, assay = c("IL6", "IL4", "CXCL12", "TNF"),
                  x = "Timepoint", group = "Project", show_lod = TRUE)
```

![](plots_using_simulated_data_files/figure-html/mean-profile-1.png)

### 3.1b Mean of Raw NPX Over Timepoint by Group (9-Assay Panel)

``` r
grid_assays <- c("IL6", "IL4", "CXCL12", "TNF", "CCL11", "CD28", "LAG3", "IL10", "FGF2")
plot_mean_profile(PROBC, assay = grid_assays,
                  x = "Timepoint_f", group = "Project", show_lod = TRUE,
                  title = "Mean NPX (+/- 95% CI) Over Timepoints by Group")
```

![](plots_using_simulated_data_files/figure-html/mean-profile-grid-1.png)

### 3.2 Individual Subject Trajectories (`plot_trajectory()`)

``` r
plot_trajectory(PROBC, assay = "IL6", subject_id = "PPID",
                time = "Time", group = "Project",
                smooth_method = "loess", lod_col = "MaxLOD",
                title = "IL6 Individual Trajectories")
```

![](plots_using_simulated_data_files/figure-html/trajectory-1.png)

### 3.3 Spaghetti Plot Faceted by Group (`plot_spaghetti()`)

``` r
plot_spaghetti(PROBC, assay = "IL4", subject_id = "PPID",
               time = "Time", facet_by = "Project")
```

![](plots_using_simulated_data_files/figure-html/spaghetti-1.png)

### 3.4 Violin + Boxplot Across Timepoints (`plot_violin()`)

``` r
pv_t <- plot_violin(early_late, assay = "IL6", x = "Timepoint_f",
                    group = "Project", show_lod = TRUE,
                    compare_groups = TRUE, test = "t.test",
                    show_p_value = TRUE, show_overall = TRUE,
                    title = "IL6: Per-Timepoint t-test + Overall ANOVA")
pv_w <- plot_violin(early_late, assay = "IL6", x = "Timepoint_f",
                    group = "Project", show_lod = TRUE,
                    compare_groups = TRUE, test = "wilcox.test",
                    show_p_value = TRUE, show_overall = TRUE,
                    title = "IL6: Per-Timepoint Wilcoxon + Overall Kruskal")
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(pv_t, pv_w, journal = "nature") &
    theme(legend.position = "bottom")
} else {
  pv_t
}
```

![](plots_using_simulated_data_files/figure-html/violin-1.png)

### 3.5 Group Boxplots at Baseline (`plot_boxplot()`)

``` r
plot_boxplot(base, assay = c("IL6", "TNF", "IL4", "CCL11"),
             group = "Project", show_lod = TRUE, show_significant = TRUE)
```

![](plots_using_simulated_data_files/figure-html/boxplot-1.png)

### 3.6 Linear Mixed-Model Point-Range (`plot_lmer()`)

``` r
plot_lmer(early_late, assay = c("IL6", "TNF"),
          x = "Timepoint_f", group = "Project", random = "PPID",
          covariates = "PlateID", covariate_interaction = TRUE,
          add_pvalue = requireNamespace("lmerTest", quietly = TRUE),
          show_timepoint_p = TRUE)
```

![](plots_using_simulated_data_files/figure-html/lmer-1.png)

### 3.7 Continuous Regression Smooth (`plot_regression()`)

``` r
plot_regression(PROBC, assay = "IL6", x = "Time",
                color_by = "Project", title = "IL6 Linear Trend Over Time")
```

![](plots_using_simulated_data_files/figure-html/regression-1.png)

------------------------------------------------------------------------

## 4. Multi-Protein Differential Expression & ROC Analysis

``` r
dt_base <- as.data.table(base)
de_probc <- dt_base[, {
  g1 <- NPX[Project == "Group1"]
  g2 <- NPX[Project == "Group2"]
  tt <- tryCatch(stats::t.test(g2, g1), error = function(e) NULL)
  list(
    MeanNPX   = mean(NPX, na.rm = TRUE),
    estimate  = mean(g2, na.rm = TRUE) - mean(g1, na.rm = TRUE),
    conf.low  = if (is.null(tt)) NA_real_ else tt$conf.int[1],
    conf.high = if (is.null(tt)) NA_real_ else tt$conf.int[2],
    p.value   = if (is.null(tt)) NA_real_ else tt$p.value
  )
}, by = .(Assay, Panel)]
de_probc[, Adjusted_pval := stats::p.adjust(p.value, method = "BH")]
de_probc <- de_probc[order(p.value)]
top_hits <- head(de_probc$Assay, 4)
```

``` r
pv <- plot_volcano(de_probc, pval_col = "p.value", fc_col = "estimate",
                   fc_threshold = 0.3, max_labels = 8,
                   title = "Baseline Volcano (Group2 vs Group1)")
pm <- plot_ma(de_probc, mean_col = "MeanNPX", fc_col = "estimate",
              pval_col = "p.value", fc_threshold = 0.3, max_labels = 8,
              title = "Baseline MA Plot")
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(pv, pm, journal = "nature")
} else {
  pv
}
```

![](plots_using_simulated_data_files/figure-html/volcano-ma-1.png)

``` r
pd <- plot_dotplot(base, group = "Project", assays = head(de_probc$Assay, 12),
                   title = "Top 12 Baseline Assays")
de_f <- head(de_probc, 12)
de_f[, sig := p.value < 0.05]
pf <- plot_forest(de_f, assay_col = "Assay", estimate_col = "estimate",
                  lower_col = "conf.low", upper_col = "conf.high",
                  sig_col = "sig", title = "Top 12 Effect Sizes (95% CI)")
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(pd, pf, journal = "nature")
} else {
  pf
}
```

![](plots_using_simulated_data_files/figure-html/dotplot-forest-1.png)

### 4.1 Correlation Matrix (`plot_corr_triangle()`) & Circos (`plot_circos()`)

``` r
plot_corr_triangle(base, method = "spearman", top_n = 15,
                   title = "PROBC Baseline Correlation Triangle")
```

![](plots_using_simulated_data_files/figure-html/corr-1.png)

``` r
plot_circos(base, type = "correlation", top_n = 20, r_cutoff = 0.45,
            title = "PROBC Protein Correlation Circos")
```

![](plots_using_simulated_data_files/figure-html/circos-1.png)

### 4.1a Pathway Mantel links (`plot_pathway_mantel()`)

``` r
plot_pathway_mantel(base, top_n = 12, show_coef = TRUE,
                    permutations = 99, seed = 912)
```

![](plots_using_simulated_data_files/figure-html/mantel-1.png)

### 4.1b Weighted Gene Co-expression Network Analysis (`plot_wgcna()`)

``` r
p_w1 <- plot_wgcna(PROBC, traits = c("Project", "Timepoint", "Plate#"), type = "module_trait")
p_w2 <- plot_wgcna(PROBC, type = "hubs", top_hubs = 4)
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(p_w1, p_w2, ncol = 1, journal = "nature")
} else {
  p_w1
}
```

![](plots_using_simulated_data_files/figure-html/wgcna-1.png)

``` r
p_w3 <- plot_wgcna(PROBC, type = "eigengenes", group = "Project", time = "Timepoint", batch = "Plate#")
p_w4 <- plot_wgcna(PROBC, type = "network", top_hubs = 4)
if (requireNamespace("patchwork", quietly = TRUE)) {
  olinkviz_combine(p_w3, p_w4, ncol = 2, journal = "nature")
} else {
  p_w3
}
```

![](plots_using_simulated_data_files/figure-html/wgcna_hd-1.png)

``` r
plot_wgcna(PROBC, type = "enrichment")
```

![](plots_using_simulated_data_files/figure-html/wgcna_enrichment-1.png)

### 4.2 ROC Curves with 95% CI Shade & Paired DeLong Test (`plot_roc()`)

``` r
plot_roc(base, assays = top_hits[1:3], group = "Project",
         add_ci = TRUE, boot_n = 100, show_direction = TRUE,
         compare = TRUE, compare_method = "delong",
         palette = "okabe_ito",
         title = "PROBC Top Baseline Markers (95% CI & DeLong Test)")
```

![](plots_using_simulated_data_files/figure-html/roc-1.png)

------------------------------------------------------------------------

## 5. Screening Significant Cases Across LMM Scenarios

We screen longitudinal proteins across three linear mixed-effects model
specifications with subject random intercepts `(1 | PPID)`:

1.  **Scenario 1 (Main effects):**
    `NPX ~ Project + Timepoint_f + (1 | PPID)`
2.  **Scenario 2 (Group × Time interaction):**
    `NPX ~ Project * Timepoint_f + (1 | PPID)`
3.  **Scenario 3 (Interaction + Plate adjustment):**
    `NPX ~ Project * Timepoint_f + PlateID + (1 | PPID)`

``` r
screen_assays <- unique(c(de_probc[p.value < 0.05]$Assay, head(de_probc$Assay, 20),
                          "IL6", "IL4", "CXCL12", "TNF"))
sub_lmm <- PROBC[PROBC$Assay %in% screen_assays, ]

fit_scenario <- function(df_in, rhs, label) {
  rows <- lapply(split(df_in, df_in$Assay), function(d) {
    fml <- stats::as.formula(paste("NPX ~", rhs))
    m <- tryCatch(lmerTest::lmer(fml, data = d), error = function(e) NULL)
    if (is.null(m)) return(NULL)
    at <- tryCatch(stats::anova(m), error = function(e) NULL)
    if (is.null(at)) return(NULL)
    terms_keep <- intersect(c("Project", "Timepoint_f", "Project:Timepoint_f"), rownames(at))
    if (length(terms_keep) == 0) return(NULL)
    data.frame(
      Scenario = label,
      Assay    = d$Assay[1],
      Term     = terms_keep,
      F_value  = round(at[terms_keep, "F value"], 3),
      p.value  = signif(at[terms_keep, "Pr(>F)"], 3),
      stringsAsFactors = FALSE
    )
  })
  do.call(rbind, rows)
}

sc_tab <- rbind(
  fit_scenario(sub_lmm, "Project + Timepoint_f + (1 | PPID)", "Scenario 1: Main Effects"),
  fit_scenario(sub_lmm, "Project * Timepoint_f + (1 | PPID)", "Scenario 2: Group x Time"),
  fit_scenario(sub_lmm, "Project * Timepoint_f + PlateID + (1 | PPID)", "Scenario 3: Group x Time + Plate")
)
sc_sig <- sc_tab[sc_tab$p.value < 0.05, ]
sc_sig <- sc_sig[order(sc_sig$p.value), ]

if (nrow(sc_sig) > 0 && requireNamespace("DT", quietly = TRUE)) {
  DT::datatable(sc_sig, rownames = FALSE, filter = "top",
                options = list(pageLength = 10, scrollX = TRUE))
}
```

``` r
top_sc <- head(unique(sc_sig$Assay[sc_sig$Term %in% c("Project", "Project:Timepoint_f")]), 4)
if (length(top_sc) == 0) top_sc <- top_hits[1:4]
plot_lmer(early_late, assay = top_sc,
          x = "Timepoint_f", group = "Project", random = "PPID",
          covariates = "PlateID",
          add_pvalue = TRUE, show_timepoint_p = TRUE,
          title = "Top Screened LMM Hits Across Timepoints")
```

![](plots_using_simulated_data_files/figure-html/lmm-scenarios-plot-1.png)

------------------------------------------------------------------------

## 6. Pathway Enrichment & Protein Interaction Network

``` r
net_genes <- unique(c(de_probc[p.value < 0.05]$Assay, head(de_probc$Assay, 10),
                      "IL6", "CXCL12", "IL4", "TNF"))
enr <- tryCatch(enrich_pathways(net_genes), error = function(e) NULL)
if (!is.null(enr) && nrow(enr) > 0) {
  enr_dt <- as.data.table(enr)
  enr_summary <- enr_dt[, .(
    n_proteins = uniqueN(Protein),
    Proteins   = paste(sort(unique(Protein)), collapse = ", "),
    p_value    = min(p_value, na.rm = TRUE)
  ), by = .(source, term_id, Pathway)][order(p_value)]

  if (requireNamespace("DT", quietly = TRUE)) {
    enr_show <- copy(enr_summary)
    enr_show[, p_value := signif(p_value, 3)]
    dt_enr <- DT::datatable(
      enr_show, rownames = FALSE, filter = "top", width = "100%",
      class = "table table-sm table-hover",
      options = list(pageLength = 8, scrollX = TRUE, dom = "ftip")
    )
    dt_enr <- DT::formatStyle(
      dt_enr, "p_value",
      fontWeight = DT::styleInterval(0.05, c("600", "normal")),
      color      = DT::styleInterval(0.05, c("#0F766E", "#64748B"))
    )
    print(dt_enr)
  }

  # Enrichment dotplot across top 25 significant pathways from all sources
  top_dot <- head(enr_summary, 25)
  top_dot[, Pathway_lbl := factor(
    vapply(Pathway, function(s) {
      if (nchar(s) > 48) paste0(substr(s, 1, 45), "...") else s
    }, character(1)),
    levels = rev(unique(vapply(Pathway, function(s) {
      if (nchar(s) > 48) paste0(substr(s, 1, 45), "...") else s
    }, character(1))))
  )]
  p_dot <- ggplot(top_dot, aes(x = -log10(p_value), y = Pathway_lbl,
                               size = n_proteins, color = source)) +
    geom_point(alpha = 0.85) +
    scale_color_manual(values = olinkviz_palette(length(unique(top_dot$source)))) +
    labs(x = "-log10(adjusted p-value)", y = NULL,
         size = "Proteins", color = "Source",
         title = sprintf("Top 25 of %d Significant Enriched Pathways", nrow(enr_summary))) +
    theme_olinkviz()
  print(p_dot)

  # Bipartite network for top 10 pathways & top 10 proteins
  top_pw <- head(enr_summary$Pathway, 10)
  enr_top <- enr[enr$Pathway %in% top_pw, , drop = FALSE]
  enr_fc <- merge(enr_top, as.data.frame(de_probc[, .(Protein = Assay, estimate)]),
                  by = "Protein", all.x = TRUE)
  plot_pathway_network(enr_fc, value_col = "estimate", top_n = 10,
                       title = "Top 10 Enriched Pathways & Associated Proteins")
}
```

![](plots_using_simulated_data_files/figure-html/pathway-enrichment-1.png)![](plots_using_simulated_data_files/figure-html/pathway-enrichment-2.png)

### Network of Protein

``` r
net_tmp <- tempfile("strnet_")
dir.create(net_tmp, recursive = TRUE, showWarnings = FALSE)
old_wd <- setwd(net_tmp)

str_genes <- unique(c(
  if (exists("sc_sig") && nrow(sc_sig) > 0) sc_sig$Assay else character(0),
  net_genes
))

enr_str <- tryCatch({
  mapped <- rbioapi::rba_string_map_ids(ids = str_genes, species = 9606)
  if (nrow(mapped) > 0) {
    rbioapi::rba_string_network_image(
      ids = mapped$stringId,
      image_format = "image",
      species = 9606,
      save_image = TRUE,
      required_score = 500,
      network_flavor = "confidence"
    )
    rbioapi::rba_string_network_image(
      ids = mapped$stringId,
      image_format = "image",
      species = 9606,
      save_image = TRUE,
      required_score = 500,
      add_color_nodes = 5,
      add_white_nodes = 5,
      network_flavor = "actions"
    )
    rbioapi::rba_string_enrichment(ids = mapped$stringId, species = 9606)
  } else NULL
}, error = function(e) NULL)

setwd(old_wd)
imgs <- sort(list.files(file.path(net_tmp, "rbioapi"), pattern = "\\.png$", full.names = TRUE))
img_conf <- if (length(imgs) >= 1) imgs[1] else NULL
img_ext  <- if (length(imgs) >= 2) imgs[2] else NULL
if (!is.null(img_conf)) file.copy(img_conf, "probc_string_confidence.png", overwrite = TRUE)
if (!is.null(img_ext))  file.copy(img_ext,  "probc_string_neighborhood.png", overwrite = TRUE)
```

#### Network of proteins of interest

![](probc_string_confidence.png)

#### Network of proteins of interest with neighborhood extension

![](probc_string_neighborhood.png)

### Details
