# Stream Extraction

## Purpose and signature

Extracts cells meeting an accumulation threshold:
`HydrologyOps.extractStreams(Raster accumulation, double threshold)`.

## Inputs, outputs, and parameters

Threshold must be finite and positive. Output values are 1 for stream cells and
0 for other valid cells; input NoData remains NoData.

## Explanation and pseudo-code

```text
for each cell:
    if accumulation is NoData: output NoData
    else if accumulation >= threshold: output 1
    else output 0
```

## Complexity

Time O(n), output memory O(n).

## Edge cases

Threshold equality is included. Thresholds at or below zero and non-finite
thresholds are rejected.

## GUI exposure

The future Hydrology panel exposes a numeric minimum-accumulation threshold.
