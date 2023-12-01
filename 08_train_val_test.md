# Train / validation / test

## The three splits
- **Train**: model learns on this
- **Validation**: tune hyperparameters on this
- **Test**: final report only — touch it once

## Why three and not two
If you tune hyperparameters on the test set, you overfit to the test set. Your reported number is optimistic and your model is worse than you think.

The validation set acts as a proxy for the test set during tuning. The test set is kept in a vault for the final score.

## Common split ratios
- Lots of data (100k+): 90/5/5 or even 98/1/1
- Moderate (10k-100k): 70/15/15 or 80/10/10
- Small (<10k): use k-fold cross-validation instead

## K-fold CV
Split data into k folds. Train on k-1, validate on 1. Rotate. Average the scores. More robust on small data.

## Leakage: the biggest danger
- Splitting by random row when rows are time-ordered → you train on the future
- Imputing missing values using the whole dataset before splitting → val set peeks at train stats
- Normalization computed on the whole dataset → same issue

Rule: compute splits FIRST, then fit any preprocessing ONLY on train, then apply to val/test.
