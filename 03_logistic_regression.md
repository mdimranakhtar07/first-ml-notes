# Logistic regression

Not really regression — it's classification.

## The model
Start with linear regression: `z = wx + b`.

Pass through a sigmoid to squash to [0, 1]:

    σ(z) = 1 / (1 + e^-z)

Interpret output as P(class = 1).

## Loss
Binary cross-entropy:

    L = -[y * log(p) + (1 - y) * log(1 - p)]

Why not MSE on a classifier?
- MSE with sigmoid gives a non-convex loss — gradient descent gets stuck
- BCE is convex and has the right gradient: `p - y`

## Decision boundary
Predict 1 if `p >= 0.5` (equivalently, `z >= 0`). That's a linear boundary in input space. For non-linear boundaries, you need features or a non-linear model.

## Extension to multi-class
Use softmax instead of sigmoid. Cross-entropy is the generalization.
