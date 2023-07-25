# Gradient descent

## The idea
To minimize a loss `L(w)`, take a small step in the direction that reduces `L` the most — the negative gradient.

    w := w - α * dL/dw

where `α` is the learning rate.

## Intuition
You're standing on a hill in the fog. You can't see where the valley is. So you feel which direction slopes down the most, take a small step that way, and repeat.

## Learning rate
- Too small → slow, takes forever
- Too big → overshoots, oscillates, sometimes diverges
- Just right → steady decrease in loss

Plotting loss over iterations is the single most useful debugging tool.

## Variants
- **Batch GD**: gradient over the full dataset. Slow per step, smooth.
- **SGD**: gradient over one sample. Noisy but fast.
- **Mini-batch**: gradient over a batch (32, 64, ...). The default in practice.

## Gotchas I ran into
- Forgot to scale features → gradients blow up on large-magnitude features
- Set learning rate by vibes → had to plot loss to actually tune it
