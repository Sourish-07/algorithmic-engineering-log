# Sliding Window Backtests and the Illusion of Local Optimality

## Context
While evaluating quantitative strategies on historical market data, I relied on rolling window backtests to estimate performance over time. Sliding windows are commonly used to adapt models to changing regimes by recalibrating parameters on recent data.

## Naive Approach
The initial approach used short rolling windows to maximize responsiveness. Models were frequently retrained to capture local patterns, producing strong short-term performance metrics.

## Algorithmic Tension
As window sizes shrank, results became highly sensitive to small fluctuations in the data. Minor changes in the start or end of a window led to large swings in estimated performance. Strategies appeared optimal within each window but failed to generalize across adjacent periods.

This created a false sense of robustness. The algorithm was optimizing locally but ignoring longer-term structure.

## Tradeoff Decision
I increased window lengths and introduced overlapping evaluation periods. This reduced apparent peak performance but significantly improved stability across time. The system became slower to adapt, but predictions behaved more consistently under small temporal shifts.

## General Insight
Algorithms that optimize aggressively over narrow slices of data can mistake noise for signal. Local optimality does not imply global robustness, especially in non-stationary environments.