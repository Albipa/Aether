# Local Maximum

## Purpose and signature

Selects the larger aligned cell value: `MapAlgebra.max(Raster left, Raster right)`.

## Inputs, outputs, and parameters

Inputs must share dimensions, grid geometry, and NoData sentinel. Output
inherits the left raster's geometry and sentinel.

## Explanation and pseudo-code

```text
for each cell:
    if either input is NoData: output NoData
    else output the larger value
```

## Complexity and edge cases

Time O(n), output memory O(n). NoData propagates rather than being ignored.

## GUI exposure

The future Raster Calculator exposes this as `max(A, B)`.
