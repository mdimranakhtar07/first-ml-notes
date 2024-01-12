# My first end-to-end project: Titanic

Classic beginner project. Predicting survival on the Titanic from passenger attributes.

## What I did
1. Loaded data with pandas
2. EDA: checked nulls, distributions, correlations with target
3. Filled missing age with median (grouped by Pclass + Sex)
4. One-hot encoded categorical features
5. Baseline: logistic regression → 79%
6. Tried random forest → 82%
7. A bit of feature engineering (family size, title extracted from name) → 83%

## What I learned
- Feature engineering matters more than model choice at this scale
- One-hot encoding blows up dimensionality fast — watch out for that
- Always establish a baseline before trying fancy models

## What I'd do differently
- Set up train/val split first, before any imputation or scaling
- Track metrics across experiments in a table
- Spend more time on EDA before jumping to models
