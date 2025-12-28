# Hash Maps vs Ordered Structures in Low-Latency Pipelines

## Context
While building a data pipeline for rapid lookup of computed metrics, I needed a structure to store and retrieve values keyed by timestamps and identifiers.

## Naive Approach
Hash maps were the default choice due to constant-time average lookup and simple implementation. For isolated queries, they performed well.

## Algorithmic Tension
As the system evolved, operations requiring ordered access emerged: range queries, rolling aggregation, and sequential scans. Hash maps forced additional passes and manual sorting, increasing latency and code complexity.

The asymptotic advantage of hashing disappeared once ordering became necessary.

## Tradeoff Decision
I switched to ordered structures that supported logarithmic-time access while preserving key order. Individual lookups became slightly slower, but range operations simplified dramatically and end-to-end latency improved.

## General Insight
Choosing a data structure based solely on single-operation complexity can be misleading. Real systems demand flexibility across access patterns, not just fast point queries.