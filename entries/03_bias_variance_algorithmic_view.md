# Bias–Variance as an Algorithmic Design Problem

## Context
During model evaluation, I noticed that increasing algorithmic complexity consistently improved training accuracy but degraded performance under slight data shifts.

## Naive Approach
More expressive models were favored because they minimized error on historical data. This aligned with standard evaluation metrics.

## Algorithmic Tension
As complexity increased, outputs became unstable. Small perturbations in inputs caused disproportionate changes in predictions. The algorithm was fitting noise rather than structure.

This instability was not a modeling mistake, but an algorithmic consequence of increased sensitivity.

## Tradeoff Decision
I constrained model expressiveness and introduced regularization. While this increased bias and reduced peak accuracy, it produced smoother, more predictable behavior across inputs.

## General Insight
Bias and variance are not abstract statistical concepts. They emerge directly from algorithmic choices about flexibility, constraints, and sensitivity.