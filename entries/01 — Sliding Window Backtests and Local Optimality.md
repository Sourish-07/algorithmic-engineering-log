# Sliding Window Backtests and the Illusion of Local Optimality (July 8–12, 2025)

## Freshman Perspective / What I Actually Learned
At my current level, I’m still learning what makes a model reliable versus just impressive on paper. What surprised me here was how much results could change just by shifting the window slightly. Nothing about the code felt wrong, but the outputs kept jumping around.

This made me realize that even simple parameter choices can quietly dominate results. I didn’t learn a “correct” window size from this, but I did learn to be suspicious of models that look great only in narrow settings.

## Context
While evaluating quantitative strategies on historical market data, I used rolling window backtests to measure performance over time. The idea was to adapt models to changing conditions by recalibrating them on recent data.

## Initial Approach
I started with relatively short rolling windows to make the models as responsive as possible. Frequent retraining produced strong-looking short-term metrics and made the strategies appear adaptive.

## Where It Broke Down
As the window size shrank, results became extremely sensitive to small changes in the data. Shifting the window forward by a small amount often produced very different performance estimates.

The strategies looked strong within each window, but their behavior changed dramatically across adjacent periods. The algorithm was optimizing locally and mistaking short-term noise for stable structure.

## What I Changed
I increased window lengths and evaluated performance over overlapping periods. This reduced apparent peak performance, but the results became far more stable across time. The models adapted more slowly, but their behavior was much more consistent under small temporal shifts.

## What I Took Away
Optimizing aggressively over narrow slices of data can create the illusion of robustness. Local optimality does not guarantee stability once the evaluation window moves.