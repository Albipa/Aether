# Local Addition

## Purpose and signature

Adds aligned raster cells. `MapAlgebra.add(Raster left, Raster right)` returns
a new raster.

## Inputs, outputs, and parameters

Both inputs must have identical dimensions, cell size, origin, and NoData
sentinel. Output geometry and sentinel come from the left input.

## Explanation and pseudo-code

Each output cell is the sum of corresponding valid inputs.

```text
for each cell:
    if either input is NoData: output NoData
    else output left + right, or NoData if the result is non-finite
```

## Complexity and edge cases

Time O(n), output memory O(n). NoData and non-finite values propagate;
misaligned grids are rejected.

## GUI exposure

The future Raster Calculator exposes this as `A + B`.
