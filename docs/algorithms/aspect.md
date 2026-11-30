# Aspect

## Purpose and signature

Computes downslope direction: `TerrainOps.aspect(Raster elevation, BorderMode borderMode)`.

## Inputs, outputs, and parameters

The 3×3 Horn stencil estimates east and north gradients. Aspect is clockwise
from north; the caller selects border behavior.

## Explanation and pseudo-code

```text
for each cell with a complete valid 3x3 stencil:
    estimate east gradient dx and north gradient dy
    if both are zero: output NoData
    else output normalized degrees(atan2(-dx, -dy))
```

## Complexity and edge cases

Time O(n), scratch memory O(1). NoData propagates; flat cells have undefined
aspect and become NoData. An east-rising plane faces downslope west (270°).

## GUI exposure

The future Terrain menu exposes “Aspect” with a border option.
