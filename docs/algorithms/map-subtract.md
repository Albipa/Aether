# Local Subtraction

## Purpose and signature

Subtracts aligned raster cells: `MapAlgebra.subtract(Raster left, Raster right)`.

## Inputs, outputs, and parameters

Inputs must share dimensions, grid geometry, and NoData sentinel. The output
inherits the left raster's geometry and sentinel.

## Explanation and pseudo-code

```text
for each cell:
    if either input is NoData: output NoData
    else output left - right, or NoData if non-finite
```

## Complexity and edge cases

Time O(n), output memory O(n). NoData propagates and misaligned inputs are
rejected.

## GUI exposure

The future Raster Calculator exposes this as `A - B`.
