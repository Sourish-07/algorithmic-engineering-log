# Streaming Aggregation Under Resource Constraints (September 14–19, 2025)

## Freshman Perspective / What I Actually Learned

My initial instinct was that correctness meant keeping everything. It took seeing memory usage and latency get worse to understand why that approach doesn’t scale.

This taught me that in real systems, being slightly wrong in a controlled way can be better than being perfectly correct but unstable. This idea didn’t come from theory for me, it came from watching the system fail time after time.

## Context
In a streaming data setting, I needed to compute rolling aggregates over high-frequency inputs without storing the full data history.

## Initial Approach
I attempted exact aggregation by retaining all relevant data points within each window. This preserved accuracy but did not scale.

## Where It Broke Down
Memory usage grew steadily, and latency spiked under load. The system produced correct outputs but became brittle as volume increased.

## What I Changed
I replaced exact aggregation with approximate summaries that maintained sufficient statistics. Accuracy dropped slightly, but memory usage stabilized and latency became predictable.

## What I Took Away
In streaming systems, bounded error is often preferable to unbounded resource consumption. Algorithms must respect operational limits, not just correctness.