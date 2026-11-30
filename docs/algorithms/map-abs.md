# Local Absolute Value

## Purpose and signature

Computes absolute values: `MapAlgebra.abs(Raster source)`.

## Inputs, outputs, and parameters

One input raster; output retains its geometry and NoData sentinel.

## Explanation and pseudo-code

```text
for each cell:
    if input is NoData: output NoData
    else output abs(input)
```

## Complexity and edge cases

Time O(n), output memory O(n). The input is not modified; NoData propagates.

## GUI exposure

The future Raster Calculator exposes this as `abs(A)`.
