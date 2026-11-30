# Seeded Region Grow

## Purpose and signature

Grows the connected area similar to one seed cell:
`RegionOps.regionGrow(values, seedCol, seedRow, similarityThreshold,
connectivity, captureTrace)`.

## Inputs and outputs

The seed must be a valid raster cell. Similarity is the inclusive absolute
difference from the fixed seed value: `abs(cellValue - seedValue) <= threshold`.
The threshold must be finite and non-negative. The output is one for included
cells, zero for other valid cells, and NoData for invalid input.

## Explanation and pseudo-code

Breadth-first search expands only through cells similar to the seed, so
dissimilar cells cannot be crossed to reach a later similar cell. The optional
trace records discovery order.

```text
seedValue = value at seed
mark seed as included and enqueue it
while queue is not empty:
    dequeue cell
    for each in-bounds neighbor under requested connectivity:
        if neighbor is valid, not included, and
           abs(neighbor value - seedValue) <= threshold:
            mark neighbor included and enqueue it
normalize discovery ranks to [0, 1] when tracing
```

## Complexity

Time is `O(V)` and auxiliary memory is `O(V)` for the queue. The output mask
uses `O(V)` space; tracing adds one event-time raster.

## Edge cases

NoData cells are excluded and block traversal. A zero threshold includes only
cells exactly equal to the seed value. Equality at the threshold is included.
The algorithm is iterative and works on single-cell and non-square rasters.

## GUI exposure

The future Analysis panel exposes “Region grow” with a clicked seed,
similarity threshold, connectivity, and optional visitation animation.
