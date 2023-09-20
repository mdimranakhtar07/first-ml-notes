# Neural networks (the basics)

## From logistic regression to a neural net
Logistic regression is a 1-layer network: `sigmoid(wx + b)`.

A neural network stacks layers:

    h1 = relu(W1 x + b1)
    h2 = relu(W2 h1 + b2)
    y  = softmax(W3 h2 + b3)

The non-linearity (ReLU, sigmoid, tanh) is what makes a multi-layer network more expressive than a single layer. Without it, stacking layers just gives you another linear function.

## Why ReLU is usually better than sigmoid
- sigmoid saturates at both ends → gradients vanish → deep networks don't train
- ReLU is linear for `x > 0` → gradient is exactly 1, no vanishing

## Training
Same as before: compute loss, backprop to get gradients, update with SGD. Backprop is just chain rule applied systematically.

## Capacity
- More layers, more units = more capacity
- More capacity needs more data to not overfit
- More capacity needs more regularization

## What tripped me up
- First try: used sigmoid activations in hidden layers → training slow and unstable. Switched to ReLU, everything fixed.
