# Hash Maps vs Ordered Structures in Low-Latency Pipelines (August 2–6, 2025)

## Freshman Perspective / What I Actually Learned

Before this, I mostly thought of data structures as textbook tools with clear winners. Hash maps felt like the obvious best choice because they’re fast and easy.

What I didn’t expect was how quickly that choice stopped making sense once the system needed to do more than one kind of query. This helped me understand that real systems don’t optimize for one operation at a time, and that choosing a data structure is really about future flexibility, not just speed.

## Context
While building a data pipeline for fast lookup of computed metrics, I needed a structure to store values keyed by timestamps and identifiers.

## Initial Approach
I defaulted to hash maps because of their constant-time average lookup and straightforward implementation. For simple point queries, this worked well.

## Where It Broke Down
As the pipeline grew, I needed ordered operations: range queries, rolling aggregations, and sequential scans. Hash maps required extra passes and manual sorting, which added latency and complexity.

Once ordering became necessary, the theoretical advantage of hashing largely disappeared.

## What I Changed
I switched to ordered data structures that supported logarithmic-time access while preserving key order. Individual lookups were slightly slower, but range-based operations became simpler and end-to-end latency improved.

## What I Took Away
Choosing a data structure based only on single-operation complexity can be misleading. Real systems require flexibility across access patterns, not just fast point queries.