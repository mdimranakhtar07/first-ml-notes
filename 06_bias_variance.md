# Bias and variance

## The two failure modes
- **High bias (underfit)**: model too simple to capture the pattern. Train loss stays high.
- **High variance (overfit)**: model memorizes training noise. Train loss is low, val loss is high.

## How to tell which one you have
Look at train loss and val loss:
- Both high → bias
- Train low, val high → variance
- Both low → you're probably fine

## Fixes for bias
- Bigger model (more features, more layers, more units)
- Train longer
- Better features
- Less regularization

## Fixes for variance
- More data
- Simpler model
- More regularization (L2, dropout, early stopping)
- Data augmentation

## Modern view
For modern deep nets, bias is basically always solvable — just make the model bigger. Variance is the main enemy. More data + regularization is almost always the answer.
