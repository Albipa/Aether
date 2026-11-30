# Zonal Statistics

## Purpose and signature

Summarizes values by zone ID:
`ZonalOps.zonalStatistics(Raster values, Raster zones)`.

## Inputs, outputs, and parameters

Rasters must have identical dimensions and grid geometry. The immutable result
maps each finite float zone ID to mean, sum, min, max, and count.

## Explanation and pseudo-code

```text
for each cell:
    if value or zone is NoData: skip
    otherwise accumulate value statistics under the exact zone ID
return summaries for zones with at least one valid value
```

## Complexity and edge cases

Time O(n), auxiliary memory O(number of represented zones). NoData in either
input is omitted; zone IDs are exact float values.

## GUI exposure

The future Zonal Statistics panel selects a value layer and a zone layer.
