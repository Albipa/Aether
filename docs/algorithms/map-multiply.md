# Local Multiplication

## Purpose and signature

Multiplies aligned raster cells: `MapAlgebra.multiply(Raster left, Raster right)`.

## Inputs, outputs, and parameters

Inputs must share dimensions, grid geometry, and NoData sentinel. Output
geometry and sentinel are inherited from the left raster.

## Explanation and pseudo-code

```text
for each cell:
    if either input is NoData: output NoData
    else output left * right, or NoData if non-finite
```

## Complexity and edge cases

Time O(n), output memory O(n). NoData propagates; overflow becomes NoData.

## GUI exposure

The future Raster Calculator exposes this as `A * B`.
