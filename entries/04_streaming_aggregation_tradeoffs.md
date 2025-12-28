# Streaming Aggregation Under Resource Constraints

## Context
In a streaming data setting, I needed to compute rolling aggregates over high-frequency inputs without storing the full data history.

## Naive Approach
Exact aggregation was attempted by retaining all relevant data points within a window. This preserved accuracy but scaled poorly as data volume increased.

## Algorithmic Tension
Memory usage grew linearly with time, and latency spikes appeared under load. The system became brittle despite correct outputs.

## Tradeoff Decision
I replaced exact aggregation with approximate summaries that maintained sufficient statistics. Accuracy decreased slightly, but memory usage stabilized and latency became predictable.

## General Insight
In streaming systems, bounded error is often preferable to unbounded resource consumption. Algorithms must respect operational limits, not just correctness.