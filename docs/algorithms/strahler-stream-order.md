# Strahler Stream Order

## Purpose and signature

Computes stream hierarchy:
`HydrologyOps.streamOrder(Raster flowDirection, Raster streams)`.

## Inputs and outputs

Inputs must be aligned and share a NoData sentinel. Any non-zero valid stream
mask cell is part of the network. Non-stream valid cells receive order zero.

## Explanation and pseudo-code

Stream links are processed in topological order. Headwater links begin at one.
At each confluence, order increases only when at least two incoming links share
the highest incoming order.

```text
count incoming stream links and queue stream headwaters
while queue is not empty:
    pop stream cell
    update downstream maximum incoming order and its multiplicity
    when all upstream links are processed:
        assign max order, plus one if the maximum occurred at least twice
        enqueue downstream stream cell
reject a cyclic stream network
```

## Complexity

Time O(n), auxiliary memory O(n). The implementation is iterative and does not
use recursion.

## Edge cases

NoData in either raster propagates. Non-stream cells are zero. Cyclic stream
links are rejected.

## GUI exposure

The future Hydrology panel exposes “Strahler stream order” after stream extraction.
