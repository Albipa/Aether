# Min-Max Normalize

## Purpose and signature

Scales valid cells to [0, 1]: `GlobalOps.normalize(Raster source)`.

## Inputs, outputs, and parameters

One input raster; output preserves its geometry and NoData sentinel.

## Explanation and pseudo-code

```text
find valid minimum and maximum
for each cell:
    preserve NoData
    if maximum == minimum: output 0
    otherwise output (value - minimum) / (maximum - minimum)
```

## Complexity and edge cases

Time O(n), output memory O(n). Empty rasters remain all NoData; a constant
valid raster maps to zero.

## GUI exposure

The future Global Tools menu exposes “Normalize (0–1)”.
