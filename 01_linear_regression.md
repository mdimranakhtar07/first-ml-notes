# Linear regression

## The model
We want to fit a line `y = wx + b` to data.

- `w` is the weight (slope)
- `b` is the bias (intercept)

Given an input `x`, the prediction is `y_hat = wx + b`.

## Loss
Mean squared error (MSE):

    L = (1/n) * Σ (y_hat_i - y_i)^2

Why squared?
- Penalizes big errors more than small ones
- Differentiable everywhere (unlike absolute value at 0)

## What "training" means
Find `w` and `b` that make `L` small. We do this with gradient descent.

## Key intuition
Linear regression is the simplest thing that works. Always run it first. If a fancy model can't beat linear regression, something is wrong.
