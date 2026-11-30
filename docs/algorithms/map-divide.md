# Safe Local Division

## Purpose and signature

Divides aligned rasters: `MapAlgebra.divide(Raster numerator, Raster denominator)`.

## Inputs, outputs, and parameters

Inputs must share dimensions, grid geometry, and NoData sentinel. Output
inherits the numerator's geometry and sentinel.

## Explanation and pseudo-code

```text
for each cell:
    if either input is NoData or denominator is zero: output NoData
    else output numerator / denominator, or NoData if non-finite
```

## Complexity and edge cases

Time O(n), output memory O(n). Both positive and negative zero denominators
produce NoData; NoData propagates.

## GUI exposure

The future Raster Calculator exposes this as `A / B` with safe zero handling.
