# Bias–Variance as an Algorithmic Design Problem (August 26–30, 2025)

## Freshman Perspective / What I Actually Learned

I had heard the words “bias” and “variance” before, but they felt new to me. This was one of the first times I actually saw the tradeoff show up in behavior instead of formulas.

When small changes in input caused big changes in output, it became clear that complexity itself has a cost. I’m still new to learning formal statistics, but this experience made the concept feel intuitive rather than theoretical.

## Context
While evaluating models, I noticed that increasing algorithmic complexity reliably improved training accuracy but led to worse behavior when the data shifted slightly.

## Initial Approach
More expressive models were favored because they minimized error on historical data and scored well on standard evaluation metrics.

## Where It Broke Down
As complexity increased, outputs became unstable. Small perturbations in inputs caused large changes in predictions. The models were reacting to noise rather than underlying structure.

This wasn’t a bug in implementation, but a consequence of how much flexibility the algorithm allowed.

## What I Changed
I constrained model expressiveness and added regularization. This increased bias and reduced peak accuracy, but predictions became smoother and more predictable across inputs.

## What I Took Away
Bias and variance aren’t abstract statistical ideas. They emerge directly from algorithmic choices about sensitivity, constraints, and flexibility.