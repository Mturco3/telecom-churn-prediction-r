# Telecom Churn Prediction in R

> Predicts which customers of a US telecom provider will churn and segments customers for retention campaigns, in a reproducible R Markdown report.

## TL;DR
- **Problem:** 14.5% of 3,333 telecom customers churn; the company wants to find them before they leave.
- **Approach:** EDA and statistical tests, then logistic regression (stepwise AIC/BIC, Lasso, Ridge), a balanced random forest and XGBoost, with class imbalance handled by oversampling the training data only. A second task clusters customers with k-means and hierarchical clustering.
- **Result:** on a held-out 25% test set (834 customers), XGBoost reaches accuracy 0.969 and F1 0.881; the balanced random forest has the highest recall (0.877). Logistic models reach AUC about 0.82.
- **Stack:** R 4.2.2, R Markdown, caret, glmnet, randomForest, xgboost, ROSE, pROC, ggplot2, renv.

## Demo
Full report (code, plots and discussion): https://mturco3.github.io/telecom-churn-prediction-r/

![Churn by categorical variable](Images/churn_by_categorical.png)

Customers with an international plan churn far more often than the others; the area code makes no visible difference.

## Data
[Telecom Churn Dataset](https://www.kaggle.com/datasets/mnassrib/telecom-churn-datasets) on Kaggle (BigML churn data): 3,333 customers, 20 columns (state, account length, area code, international and voice mail plan, day/evening/night/international minutes, calls and charges, customer service calls, churn). Churn rate 14.5% (483 customers).

The data is not in the repo. Download `churn-bigml-80.csv` and `churn-bigml-20.csv` and put both in `data/raw/`. The report joins them into `data/raw/TelecomChurn.csv` on the first run.

## Approach
**Task 1, churn prediction**
1. EDA: distributions, chi-squared tests (international plan, state) and ANOVA (day minutes, customer service calls) against churn, correlation analysis.
2. Preprocessing: drop one variable of each pair with correlation above 0.8 (the charge columns, which are perfectly correlated with the minutes), group the 51 states into regions, 75/25 train/test split (`set.seed(1)`), scaling fitted on the training set.
3. Class imbalance: the training set is oversampled to 50/50 for the logistic models. For the tuned models the oversampling happens inside each CV fold (`trainControl(sampling = "up")`), and the random forest is balanced per tree (`strata`, `sampsize`), so no duplicated churner is ever used for validation.
4. Models: low-dimensional logistic models and a classification tree for interpretation; full logistic regression with forward/backward/both stepwise selection by AIC and BIC; Lasso and Ridge (tuned on Cohen's Kappa); random forest (random search on trees, `mtry`, `maxnodes`, `nodesize`, ranked by out-of-bag error); XGBoost, default and tuned with random search and 10 x 10-fold repeated CV on Kappa.

**Task 2, customer segmentation**
An approximate customer lifetime value (total charge / overall churn rate), account length and total minutes are standardized and clustered with k-means and hierarchical clustering (3 clusters, chosen with the elbow and silhouette methods). The clusters are then compared on their means and churn counts.

## Results
Test set: 834 customers (25%), 114 churners. Threshold 0.5. Precision, recall and F1 refer to the churn class.

| Model | Accuracy | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| Logistic, all features | 0.785 | 0.363 | 0.754 | 0.490 |
| Logistic, stepwise AIC (16 features) | 0.784 | 0.361 | 0.754 | 0.489 |
| Logistic, stepwise BIC (11 features) | 0.791 | 0.370 | 0.746 | 0.494 |
| Balanced random forest, tuned | 0.951 | 0.787 | 0.877 | 0.830 |
| XGBoost, default | **0.969** | **0.923** | 0.842 | **0.881** |
| XGBoost, tuned | 0.963 | 0.895 | 0.825 | 0.858 |

- The tree-based models clearly beat the logistic models: the logistic models find about 75% of the churners but flag many loyal customers too.
- International plan, customer service calls and total day minutes are the strongest churn signals (EDA tests, Lasso path and feature importance agree).
- Among the tree models the differences are a few customers on one test split, so they should not be overinterpreted.

## How to run
Requires R 4.2.2 and pandoc (bundled with RStudio).

```bash
git clone https://github.com/Mturco3/telecom-churn-prediction-r.git
cd telecom-churn-prediction-r
# put churn-bigml-80.csv and churn-bigml-20.csv in data/raw/
Rscript -e "renv::restore()"
Rscript -e "rmarkdown::render('telecom_churn_report.Rmd')"
```

Or open `telecom-churn-prediction-r.Rproj` in RStudio, run `renv::restore()` and click Knit. The knit takes about 7 minutes and writes `telecom_churn_report.html`. Render in the global environment (the default): ROSE looks up the training data there.

## Project structure
```
telecom_churn_report.Rmd        # full analysis (Task 1 and Task 2)
Scripts/exploratory_analysis.R  # exploratory working script (undersampling, unbalanced runs)
Images/                         # figure used in this README
docs/index.html                 # knitted report, served by GitHub Pages
data/raw/                       # Kaggle CSVs (gitignored)
renv.lock, renv/, .Rprofile     # pinned package versions
```

## Limitations and next steps
- One 75/25 split with one seed: the test metrics have no confidence intervals, and the ranking of the tree models could change with another split.
- All models use the default 0.5 threshold. A cost-based threshold (a missed churner costs more than a retention offer) and probability calibration are the obvious next steps.
- The "CLV" in Task 2 is the total charge multiplied by a constant (1 / churn rate, about 6.9), so it is a rescaled total charge and almost collinear with total minutes. The clustering is in practice on two dimensions, and the CLV is a proxy, not a real lifetime value (the data has no tenure in revenue terms or margins).
- `Scripts/exploratory_analysis.R` was not re-run after the fixes to the report; its numbers are not used in the README.

## Authors
Group project for Data Analysis for Business (LUISS, 2023-24): Michele Turco, Giulio Presaghi, Edoardo Brown, Irene Benvenuti. Cleanup, bug fixes and reproducibility work (2026) by Michele Turco.

## License
No license yet.
