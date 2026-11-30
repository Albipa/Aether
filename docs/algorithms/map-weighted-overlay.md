# Weighted Overlay

## Purpose and signature

Combines aligned rasters as a normalized weighted mean:
`MapAlgebra.weightedOverlay(List<Raster> rasters, double[] weights)`.

## Inputs, outputs, and parameters

Weights must be finite, non-negative, and have positive total weight. Inputs
must share grid geometry and NoData sentinel. A zero weight excludes that
raster's values; positive-weight rasters must be valid at a cell.

## Explanation and pseudo-code

```text
for each cell:
    if any positive-weight input is NoData: output NoData
    else output sum(value * weight) / sum(weights)
```

## Complexity and edge cases

Time O(n × raster count), output memory O(n). Inputs must have identical grid
geometry; zero-weight NoData values are ignored.

## GUI exposure

The future Weighted Overlay panel exposes one weight field per selected layer.
