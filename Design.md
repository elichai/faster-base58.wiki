# Design

The library selects a conversion family from the input size and enabled
features. Small inputs use fixed or batched paths. Larger inputs may use matrix
or NTT-based conversions. The exact choice is an implementation detail.

The important user-facing tradeoff is resource cost: the default API may use
substantial workspace for faster large conversions. `no_alloc` avoids internal
heap allocation, while `cache` retains tables after their first use.

The detailed algorithm, dispatch, cache, stack, heap, and linked-size analysis
is maintained with the source:

[Algorithms and resource costs](https://github.com/elichai/faster-base58/blob/main/DESIGN.md)
