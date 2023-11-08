# Evaluation metrics

## Classification
Accuracy is misleading on imbalanced data. If 99% of samples are class 0, a model that always predicts 0 gets 99% accuracy.

Better metrics:
- **Precision**: of what I predicted positive, how much was really positive?
- **Recall**: of all actual positives, how many did I catch?
- **F1**: harmonic mean of precision and recall. Single number when you care about both.
- **ROC-AUC**: how well the model ranks positives above negatives, across thresholds.

## Regression
- **MSE / RMSE**: mean squared / root mean squared. Same units as target (for RMSE).
- **MAE**: mean absolute error. More robust to outliers than MSE.
- **R²**: fraction of variance explained. Negative if the model is worse than predicting the mean.

## Advice
Pick the metric that matches the decision the model's output drives. If false negatives cost more than false positives (e.g., medical screening), optimize for recall.
