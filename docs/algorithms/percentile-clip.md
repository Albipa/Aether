# Percentile Clip

## Purpose and signature

Clamps outliers to percentile thresholds:
`GlobalOps.percentileClip(Raster source, double lowerPercentile, double upperPercentile)`.

## Inputs, outputs, and parameters

Percentiles satisfy `0 <= lower <= upper <= 100`. Thresholds use linear
interpolation at rank `p / 100 × (validCount - 1)`.

## Explanation and pseudo-code

```text
sort valid values
interpolate lower and upper percentile thresholds
for each cell:
    preserve NoData
    otherwise clamp value to [lower threshold, upper threshold]
```

## Complexity and edge cases

Time O(n log n), temporary memory O(n). Empty input remains NoData; a single
valid value clips to itself.

## GUI exposure

The future Global Tools menu exposes lower and upper percentile fields.
