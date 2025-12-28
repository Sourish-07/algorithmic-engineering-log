# Algorithmic Applications

This document connects the algorithmic decisions in this repository to projects I have worked on.

## Quantitative Research
- Rolling backtests exposed sensitivity to windowing choices, which led to more conservative evaluation setups  
  (see 01_sliding_windows_backtesting.md)
- Observed instability from overly flexible models informed regularization and constraint choices  
  (see 03_bias_variance_algorithmic_view.md)

## Hackathon Systems
- Latency issues in live pipelines influenced data structure selection beyond simple asymptotic analysis  
  (see 02_hashing_vs_trees_latency.md)
- Approximate aggregation was used to enable real-time analytics under memory limits  
  (see 04_streaming_aggregation_tradeoffs.md)

## Systems Engineering
- Numerical drift in matrix computations shaped how modeling pipelines were structured  
  (see 05_numerical_stability_matrix_ops.md)
- Greedy approximations replaced brittle optimal solutions to improve maintainability and iteration speed  
  (see 06_dynamic_vs_greedy_decisions.md)