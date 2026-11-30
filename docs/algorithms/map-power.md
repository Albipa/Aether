# Local Power

## Purpose and signature

Raises each base cell to its matching exponent:
`MapAlgebra.power(Raster base, Raster exponent)`.

## Inputs, outputs, and parameters

Inputs must share dimensions, grid geometry, and NoData sentinel. Output
inherits the base raster's geometry and sentinel.

## Explanation and pseudo-code

```text
for each cell:
    if either input is NoData: output NoData
    else compute pow(base, exponent)
    if result is invalid or non-finite: output NoData
```

## Complexity and edge cases

Time O(n), output memory O(n). Undefined real powers and overflow produce
NoData.

## GUI exposure

The future Raster Calculator exposes this as `A ^ B`.
