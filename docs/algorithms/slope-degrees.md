# Slope in Degrees

## Purpose and signature

Computes terrain inclination: `TerrainOps.slopeDegrees(Raster elevation, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Elevation samples use the same vertical and horizontal units. The caller
selects NoData or edge-replicated behavior for the 3×3 stencil.

## Explanation and pseudo-code

Horn weighted differences estimate east and north gradients; slope is
`atan(sqrt(dx² + dy²))`, converted to degrees.

```text
for each cell with a complete valid 3x3 stencil:
    estimate dx and dy using Horn differences / (8 * cellSize)
    output degrees(atan(sqrt(dx*dx + dy*dy)))
```

## Complexity and edge cases

Time O(n), scratch memory O(1). NoData in the stencil propagates. A plane
rising one unit per horizontal unit has 45-degree slope.

## GUI exposure

The future Terrain menu exposes “Slope (degrees)” and border behavior.
