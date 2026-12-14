# The Evolution of Consumer Preferences

What changed in the way people wrote about food on Amazon between 2006 and 2012? Price became a more frequent topic. A classifier identified Price mentions in 23.10% of sampled reviews in 2006 and 26.90% in 2012. Adjusting for changes in the mix of inferred product categories, the odds of a predicted Price mention increased by **4.27% per year** (odds ratio 1.0427, 95% CI 1.0217–1.0641).

[Read the research notebook](consumer_analysis_final.ipynb) · [See the reproducibility and cleanup report](cleanup_report.md)

![Annual percentage of sampled reviews with a predicted mention of each of the five concerns](figures/annual_mentions.png)

## Data and methods

The Amazon Fine Food Reviews dataset contained 393,606 reviews after deduplicating by reviewer and exact text. Sampling 2,000 reviews from each of seven years produced a balanced analytical sample of 14,000. Each review could mention any combination of Taste, Price, Ingredients, Convenience and Packaging.

- **Product mix.** MiniLM embeddings, UMAP and HDBSCAN grouped reviews by language. Inspection of cluster keywords and review excerpts yielded 12 inferred product categories. Another 31.94% of reviews remained uncategorized.
- **Measuring mentions.** Six NLP approaches were compared using 500 labeled reviews split into 350 training and 150 development reviews. The selected classifier combined TF-IDF with review embeddings and review- and sentence-level similarity features. Five logistic regressions used concern-specific cutoffs learned from training data.
- **Testing associations.** Logistic regressions estimated changes in the odds of a predicted mention. Rating models estimated how the star-rating difference associated with a mention varied over time. Regression intervals use product-clustered standard errors. Significance tests use Benjamini–Hochberg adjustment across five concerns within each model family.

## How reliable were the labels?

Lexical and semantic feature fusion achieved **0.7279 macro F1** on the development set against AI annotations. The same predictions scored **0.6896** against human annotations. On 200 independent reviews, macro F1 was **0.6679**. Of 1,000 independent label decisions, 34 were flagged for human review and six were corrected. Packaging had the weakest independent F1 (0.3590), which limits interpretation of its trend.

![Development macro F1 for the six classification approaches, a majority baseline and the default NLI variant](figures/development_macro_f1.png)

## Price and Convenience tell different stories

**Price mentions became more frequent.** The positive association with year persisted after adjusting for inferred product category and after excluding the 500 development reviews. Review text records what reviewers discussed. Sales, willingness to pay and market demand were outside the study.

![Annual odds ratios before and after category adjustment with pointwise 95% confidence intervals](figures/annual_odds_ratios.png)

**Convenience mentions became more strongly associated with star ratings.** In the linear model, the adjusted rating difference between reviews with and without a predicted Convenience mention widened by **0.0383 stars per year** (95% CI 0.0172–0.0594). The estimate stayed positive after excluding development reviews. When the outcome became a binary indicator for four or five stars, the interaction remained positive but missed the multiple-testing threshold (adjusted *p* = 0.0560). The main rating model explained 4.65% of rating variation.

![Estimated annual change in adjusted star-rating differences and pointwise 95% confidence intervals for each concern](figures/rating_interactions.png)

## Running the analysis

Install the dependencies with `python -m pip install -r requirements.txt` in a Python 3.11 environment. Open the notebook for the input filenames, expected directory layout and execution order. Full reproduction uses the raw reviews, annotation files and pretrained models. The archived-data shortcut reproduces descriptive results from the saved sample and predictions. The cleanup report identifies which results were replayed and documents the discrepancy in the saved DistilBERT training history.

[Dataset source](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews) · [Python requirements](requirements.txt)
