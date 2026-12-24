# Building the Black Box: predicting stock returns

Course: CSC 221 Data Science, Hofstra University, Fall 2026 (Prof. Tzer Hung Low). Final project. Graded 100/100.

Team project, four members. The notebook labels each part with its owner:

| Part | Owner |
|---|---|
| 0 and 1. Setup, data loading, feature analysis, the Total Return investigation, target clipping, feature engineering | Muhammad Talha Khan |
| 2.1 and 2.2. Model bake-off, hyperparameter tuning, Optuna extra credit | Zain Ul Abideen |
| 2.3. Feature importance and SHAP investigations | Ronit Kumar Emmanuel |
| 3.1 and 3.2. PM dashboard, walk-forward strategy | Pratham Shah |

## Question

Can a model predict next-quarter stock returns from risk factor data well enough to trade on, and can we explain what it learned?

## Data

Quarterly Bloomberg risk factor data for US stocks from 1999 to 2025, supplied by the instructor: 170,902 stock-quarters. The data is licensed and is not included in this repository, so the notebook cannot be rerun from here. Printed data tables and the link to the source file have been removed from the notebook. The charts and the code are kept.

## My part (Part 1)

- **A correlation that was not real.** Two columns, last year's beta and last year's total return, had a Pearson correlation of -0.96. The cause was a handful of extreme values, including a return of 167,317%. The Spearman rank correlation was 0.0003.
- **A real link the outliers were hiding.** Momentum and last year's total return showed a Pearson correlation of 0.08 and a rank correlation of 0.79. One column was mostly a copy of the other, so we dropped it.
- **Capping instead of deleting.** I capped extreme forward returns instead of removing rows. Kurtosis went from 124.7 to 1.9, no rows were deleted, and the 2008 crisis pattern stayed in the data.
- **Leakage rules and features.** Applied the size mandate, built sector and industry features, and saved a clean dataset that the rest of the pipeline starts from.

![Correlation heatmap with the false -0.96](images/fake_correlation_heatmap.png)

## Team result

- Bayesian Ridge, a simple linear model, had a mean cross-validated R2 of 0.033. That is small, as expected for stock returns.
- In a walk-forward test over 103 quarters the model had not seen, Bayesian Ridge beat tuned XGBoost on rank correlation.
- The edge faded in recent years: mean rank correlation was 0.033 before 2023 and 0.002 from 2023 onward.

![Walk-forward test](images/walk_forward.png)

## Why it matters outside class

One bad data point can create or hide a relationship. A mistyped price or a stock that jumps from pennies to dollars will move a Pearson correlation a long way, and a model trained on it learns the error. Anscombe showed the general problem in 1973 with four datasets that share the same correlation and look nothing alike. Checking the rank correlation and plotting the data catches it.

## AI use

The notebook ends with the team's AI disclosure statement, as the course required. For my part, Claude was used to write and run the Part 1 code and to draft the written findings. I checked the results against the reference numbers and the printed output, as described in that statement.
