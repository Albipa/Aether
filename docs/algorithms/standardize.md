# Standardize

## Purpose and signature

Centers and scales valid cells: `GlobalOps.standardize(Raster source)`.

## Inputs, outputs, and parameters

One input raster; standard deviation uses the population definition.

## Explanation and pseudo-code

```text
compute valid-cell mean and population standard deviation
for each cell:
    preserve NoData
    if standard deviation == 0: output 0
    otherwise output (value - mean) / standard deviation
```

## Complexity and edge cases

Time O(n), output memory O(n). Empty input remains NoData; a constant raster
maps to zero.

## GUI exposure

The future Global Tools menu exposes “Standardize”.
