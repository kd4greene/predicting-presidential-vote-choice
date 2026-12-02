# The Changing Structure of Presidential Vote Choice

**Machine learning on the 2016, 2020, and 2024 American National Election Studies (ANES)**

> **Question:** How accurately can survey responses identify presidential vote choice, which political characteristics carry that signal, and has the answer changed across elections?

📄 [Technical report (25 pp)](report/technical_report.pdf) · 📄 [Non-technical report (12 pp)](report/nontechnical_report.pdf)

## Results

| Task | Best model | Held-out result | Target |
|---|---|---|---|
| Vote choice (D vs. R) | Gradient boosting | **ROC AUC .9981**, accuracy .9823, F1 .9797 | AUC ≥ .98, train–test gap ≤ .01 ✅ |
| Same, without 8 direct candidate-preference items | Gradient boosting | AUC .9970, accuracy .9803 | AUC drop ≤ .01 ✅ |
| Republican feeling thermometer (0–100) | Gradient boosting | **R² .866**, RMSE 14.2, MAE 9.0 | R² ≥ .80 ✅ |
| Unsupervised voter profiles | K-Means (k = 2) | Two stable clusters at **94.0%** and **2.3%** Republican vote share | Stable across seeds ✅ |

- **The model is stable across elections:** gradient-boosting AUC was .9977 (2016), .9979 (2020), and .9985 (2024). Regression R² rose from .806 to .876 to .891.
- **The signal is broader than candidate preference:** removing every item that directly asks about the candidates barely changed accuracy, so party, ideology, and policy attitudes carry most of the same information.
- **Cross-pressured voters:** about 3.9% of respondents voted against their own cluster's profile. Weaker party identification most clearly distinguished them.

## Approach

- **Data:** the ANES cumulative data file filtered to 12,676 two-party voters, with 102 candidate predictors in ten categories (demographics, partisanship, ideology, policy, candidate and party evaluations, and more). Variables with over 50% missingness were dropped, and imputation was fit on training data only.
- **Models:** linear, ridge, LASSO, and elastic net; PCR and PLS; logistic regression; linear, RBF, and polynomial SVMs; KNN with tuned distance metrics; decision trees, random forests, and gradient boosting; K-Means, DBSCAN on 60 principal components, and hierarchical clustering.
- **Validation:** a stratified train/test split, cross-validated tuning, year-by-year evaluation (2020 supplies 48% of voters), an ablation removing direct candidate items, and train–test gaps reported for every model.
- **Interpretation:** impurity and permutation importance grouped by category, with caveats about correlated attitude measures.

## Notebooks

| # | Notebook | What it covers |
|---|---|---|
| 01 | [Linear regression](notebooks/01_linear_regression_candidate_ratings.ipynb) | Baseline, polynomial and interaction terms for thermometer ratings |
| 02 | [Regularization](notebooks/02_regularization_ridge_lasso_elasticnet.ipynb) | Ridge, LASSO, and elastic net coefficient paths |
| 03 | [Feature selection](notebooks/03_forward_backward_feature_selection.ipynb) | Forward and backward selection, which agree on the same 7 predictors |
| 04 | [Logistic regression](notebooks/04_logistic_regression_by_election.ipynb) | Vote choice by election year, with scaling effects |
| 05 | [SVMs](notebooks/05_support_vector_machines.ipynb) | Linear vs. RBF vs. polynomial kernels |
| 06 | [KNN](notebooks/06_k_nearest_neighbors.ipynb) | Distance metrics, k, and scaling |
| 07 | [Model comparison](notebooks/07_model_comparison_and_predictor_importance.ipynb) | Six-model comparison and how predictor importance shifts across elections |
| 08 | [K-Means](notebooks/08_kmeans_voter_clustering.ipynb) | Unsupervised voter profiles and silhouette analysis |
| 09 | [Final models and figures](notebooks/09_final_models_and_report_figures.ipynb) | Gradient boosting, the ablation, clustering, and every report figure |

## Reproduce

1. Download the **ANES Time Series Cumulative Data File** (CSV) from [electionstudies.org](https://electionstudies.org/data-center/anes-time-series-cumulative-data-file/). It requires a free account and agreeing to the ANES terms, so it isn't redistributed here.
2. Save it as `notebooks/anes_timeseries_cdf_csv_20260205.csv` and run the notebooks with the packages in [`requirements.txt`](requirements.txt).

## Limitations

These results describe predictive association, not causal influence. Many ANES attitude measures are correlated, so importance can shift between substitutes, and a 98% accuracy partly reflects how sorted the U.S. electorate has become. Only two-party voters are modeled.

---
<sub>Capstone for the M.S. in Data Science and Artificial Intelligence, Boston University (Mod B *AI for Leaders* → *Data Science Capstone*), 2025–2026.</sub>
