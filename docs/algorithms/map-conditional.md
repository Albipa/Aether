# Conditional Local Operation

## Purpose and signature

Selects a value from aligned branches:
`MapAlgebra.conditional(Raster condition, Raster whenTrue, Raster whenFalse)`.

## Inputs, outputs, and parameters

All rasters must share dimensions, grid geometry, and NoData sentinel. Any
non-zero condition selects the true branch; zero selects the false branch.

## Explanation and pseudo-code

```text
for each cell:
    if condition is NoData: output NoData
    else select the branch indicated by condition
    if selected branch is NoData: output NoData
```

## Complexity and edge cases

Time O(n), output memory O(n). NoData in the unselected branch does not affect
the result.

## GUI exposure

The future Raster Calculator exposes this as `if(A != 0, B, C)`.
