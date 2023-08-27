# Regularization

## Why
Without regularization, a model with enough capacity will fit the training data perfectly — including the noise. It won't generalize.

## L2 (ridge)
Add `λ * Σ w_i^2` to the loss.
- Penalizes big weights
- Shrinks all weights smoothly toward zero
- Never sets them exactly to zero

## L1 (lasso)
Add `λ * Σ |w_i|` to the loss.
- Pushes some weights exactly to zero (sparse solution)
- Useful as a form of feature selection

## Key hyperparameter: λ
- λ = 0 → no regularization, model overfits
- λ too large → model underfits (weights forced too small)
- Tune on a validation set

## Other forms
- Dropout (for NNs)
- Early stopping
- Data augmentation
