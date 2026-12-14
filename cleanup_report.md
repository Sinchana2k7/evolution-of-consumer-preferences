# Portfolio cleanup | The Evolution of Consumer Preferences

## Scope and validation

The supplied source was `consumer_analysis_streamlined(5).ipynb`. Its 285 cells (162 code, 123 Markdown) became 255 cells (136 code, 119 Markdown). All nine research sections, five concern labels, clustering experiments, model families and robustness specifications remain. The revision creates separate files and writes future run outputs to `artifacts/` and `figures/`.

**Execution status.** Partial replay and static validation completed. The raw review file, original trained pipelines, transformer checkpoint and a complete historical software environment were unavailable. Full reproduction, model fitting, embedding reconstruction and category-adjusted regression refits were not executed. The attached sample file contains the 14,000 sampled records before category assignment. It cannot by itself reproduce a category-adjusted coefficient.

| Check | Evidence and outcome |
|---|---|
| Notebook integrity | Parsed notebook v4.5 JSON, verified unique cell IDs and nine linked sections, compiled every code cell and checked embedded PNG payloads. An ordered symbol inspection found no unresolved global names in the research workflow. Exported PNG files passed integrity checks. These are structural and static checks, not a kernel run. |
| Sample and caches | Verified ordered IDs across 14,000 sample rows, predictions and 384-dimensional embeddings, finite vectors, seven annual groups of 2,000, probability bounds and all 70,000 binary decisions against the recorded thresholds. |
| Development evaluation | Reconstructed the 150-review split and matched annotation source indices to sample review IDs with exact text. Archived predictions reproduced fusion macro F1 of 0.727857 against AI labels and 0.689567 against human labels. All five per-concern results contribute equally to each macro average. |
| Independent labels | Verified 200 unique IDs and exact text against the blank sample, 34 unique review–concern decisions, matching flagged and reviewed records, and six changed binary labels. The rebuilt final reference exactly matched the supplied final CSV. Independent IDs and exact texts were disjoint from the analytical sample. |
| Independent performance | Recalculated macro F1 of 0.6679 from the saved five confusion matrices. This checks arithmetic and agreement with the saved evaluation table. Independent model predictions were not regenerated. |
| Descriptive analysis | Rejoined sample and predictions by ID and reproduced the annual prevalence trends and descriptive rating-difference tables to the displayed precision. Price rose from 23.10% to 26.90%, a 3.80 percentage-point endpoint change. |
| Regression evidence | Checked the reported estimates against the saved tables. Category-adjusted Price OR was 1.0427 (pointwise 95% CI 1.0217–1.0641). The linear Convenience interaction was +0.0383 stars/year (BH-adjusted p = 0.0018). The restricted estimate was +0.0373. The binary high-rating interaction had adjusted p = 0.0560. The main rating regression had R² = 0.0465. |

## Editorial and visual changes

The opening gives the sample, analytical choices, principal estimates and limitations before the detailed methods. The three primary questions retain annotation reliability as a cross-cutting measurement question. Subsections are numbered, including a distinct subsection for temporal rating interactions. Small setup and inspection cells were consolidated. Redundant raw previews, token demonstrations, logs, repeated imports and the two competing model comparisons were removed. One seeded cluster-inspection function keeps the six original inspection targets alongside the complete cluster-keyword evidence.

The definitive development table compares eight rows across five concerns. Six primary methods are accompanied by the majority baseline and the default NLI variant. Macro F1 is calculated from the corresponding result frames. The human-reference comparison remains separate. The notebook distinguishes training-fold tuning, the transformer’s internal validation split, repeatedly inspected development results and independent validation.

Four 300-dpi README figures use the shared sunset palette.

| PNG in figures/ | Source of displayed figure |
|---|---|
| development_macro_f1.png | Rebuilt from the original per-concern evaluation outputs at their saved precision. Full execution uses live result frames. |
| annual_mentions.png | Regenerated from the joined sample and the audited prediction CSV. |
| annual_odds_ratios.png | Rebuilt from saved year-only and category-adjusted coefficient tables, with their reported pointwise 95% intervals. Both estimates use a common axis centered on 1. |
| rating_interactions.png | Rebuilt from saved clustered interaction estimates and pointwise 95% intervals. The separate binary-rating result qualifies the Convenience finding. |

The growth, cluster-size, category-composition, descriptive rating and bias-adjustment charts were also redrawn from supplied rows or saved summaries. The bias-adjustment chart uses the saved rounded sensitivity and specificity. Other retained tables and figures are historical evidence, including the original rating-association trajectory. A new run of that trajectory adds a pointwise Convenience band using the fitted coefficient covariance. Tiny historical p-values rounded to zero are presented as bounds. No full-precision p-value was inferred from a rounded zero.

## Reproducibility and methodological findings

- **DistilBERT history is inconsistent.** The saved table gives epoch-eight validation loss 0.362360. The separate training log reports 0.3798 at epoch eight and starts at epoch six. The reported development macro F1 of 0.7062 remains attributed to the original evaluation. The historical checkpoint and its link to that learning curve cannot be verified. The new loop uses a fresh initialization, one epoch-count setting, one history record per epoch and a cloned minimum-loss checkpoint. Assertions replace duplicate-epoch removal. Rerun the complete transformer subsection from initialization before publishing a new learning curve.
- **Fusion inference uses the development representation.** Both paths use raw review text for MiniLM and TF-IDF, the same five concern definitions, the same sentence splitter and maximum pooling, and the same ordered 384 + 5 + 5 numeric columns. The vectorizer and scaler live inside each fitted pipeline. An executable eight-row parity check now compares reconstructed features and text against the development matrix before external inference. This model-dependent check still requires a local run. Neither independent nor full-sample inference calls fit or selects cutoffs.
- **Cache identity is limited to the archived run.** The optional replay checks SHA-256 digests for the exact supplied files, ordered review IDs, dimensions, score ranges and all concern thresholds. This protects against mixing file versions. The historical exports did not record weight revisions or serialized classifiers. Full reproduction regenerates artifacts from the current fit. The historical cache is never automatically substituted for newly fitted models.
- **Cluster IDs have no stable meaning between runs.** The notebook checks the sorted historical cluster IDs, sizes and top terms before applying the hand-built category map. If the check fails, inspect the current clusters and review the assignments. Even matching summaries do not prove identical membership. The 31.94% uncategorized share can leave product-mix differences after statistical adjustment. The original PCA-based density-validation calculations also produced overflow warnings.
- **Overlap and label uncertainty limit inference.** All 500 source-row keys matched exact sample text. The restricted analysis now excludes verified raw IDs or exact text matches. Product, reviewer and near-duplicate overlap can remain. Training folds are reused for tuning and threshold selection. The 150-review development set informed model choice. Independent reference labels remain largely AI-generated. Packaging was de-emphasized after its independent F1 fell to 0.3590.
- **Classification-error adjustment is a sensitivity calculation.** A constant positive Rogan–Gladen denominator preserves trend direction by construction. The plug-in estimates omit uncertainty in sensitivity and specificity. Error rates may vary by year, product category or rating. Benjamini–Hochberg adjustments apply within each five-concern family. Displayed regression confidence intervals are pointwise and unadjusted for multiplicity.

## Local verification

1. Extract the project so that the notebook, requirements file and figures directory are siblings. Use the setup and canonical input names in the notebook. Keep the original numbered uploads separately.
2. For a quick check, run the setup and archived-data helper in a fresh kernel, then follow the shortcut immediately above the helper. This reproduces annual prevalence and descriptive rating results without model downloads.
3. For full reproduction, supply Reviews.csv and the five annotation files, install the requirements, make the pretrained models available, restart the kernel and run all cells in order. Run the parity, clustering and checkpoint checks before relying on regenerated estimates.
4. Compare the regenerated validation table, Price odds ratio and both Convenience interaction results with the values above. Save the executed copy separately and record the actual package versions and pretrained model revisions for that run. The supplied requirements specify compatibility ranges; the original environment was not locked.

No research estimates were replaced with newly fitted estimates. Newly seeded training, library versions, hardware, embedding operations or cluster assignments can produce different results on a future run. Source data, annotation files, raw datasets and model checkpoints are excluded from the portfolio package.
