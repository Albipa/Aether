# Slope Percent

## Purpose and signature

Computes percent rise: `TerrainOps.slopePercent(Raster elevation, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Elevation and horizontal distances must use compatible units. The caller
selects border behavior for the 3×3 stencil.

## Explanation and pseudo-code

```text
for each cell with a complete valid 3x3 stencil:
    estimate dx and dy using Horn weighted differences
    output 100 * sqrt(dx*dx + dy*dy)
```

## Complexity and edge cases

Time O(n), scratch memory O(1). NoData propagates from any stencil cell. A
45-degree plane has 100 percent slope.

## GUI exposure

The future Terrain menu exposes “Slope (percent)” and border behavior.
