# Numerical Stability in Matrix-Heavy Workflows (October 6–11, 2025)

## Freshman Perspective / What I Actually Learned

I didn’t expect math that looked correct to slowly turn incorrect in a way. This was one of the first times I realized that computers don’t behave the same was as math on paper.

I still don’t fully understand numerical analysis yet, but this experience taught me to understand how small errors can pile up. It changed how I think about trusting outputs just because the equations look right.

## Context
While implementing matrix-based computations for modeling and optimization, repeated operations amplified small numerical errors.

## Initial Approach
I used standard matrix operations without paying much attention to conditioning or floating-point precision.

## Where It Broke Down
Over time, results drifted due to accumulated rounding errors. Outputs were formally correct but unreliable in magnitude.

## What I Changed
I restructured computations to reduce sensitivity to rounding error and avoided unnecessary matrix inversions. This slightly increased computation time but improved consistency.

## What I Took Away
Algorithmic correctness is meaningless without numerical stability. Practical systems need to account for how errors propagate.