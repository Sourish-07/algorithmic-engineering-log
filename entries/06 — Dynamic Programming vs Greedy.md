# When Dynamic Programming Became Too Expensive to Maintain (November 9–15, 2025)

## Freshman Perspective / What I Actually Learned

In classes and tutorials, optimal solutions are always framed as the goal. This project showed me that optimal doesn’t always mean usable.

As the system grew, the dynamic programming solution became harder to change and reason about. Choosing a simpler approach felt uncomfortable at first, but it made the system easier to work with. That tradeoff wasn’t obvious to me until I experienced it firsthand.

## Context
A decision process initially appeared well-suited for dynamic programming due to overlapping subproblems and optimal substructure.

## Initial Approach
I implemented a full dynamic programming solution to guarantee optimal results.

## Where It Broke Down
As constraints increased, the state space grew quickly. Memory usage and update complexity made the solution difficult to extend or modify.

## What I Changed
I replaced the optimal solution with a greedy approximation that captured most of the benefit with far less complexity. Results were slightly worse but much easier to reason about and maintain.

## What I Took Away
Optimal algorithms can be inferior to approximations once system complexity and maintainability are taken into account.