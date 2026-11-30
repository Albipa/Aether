# Focal Median

## Purpose and signature

Computes a local median: `FocalOps.median(Raster source, int radius, WindowShape shape, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Radius is measured in cells. The selected footprint is rectangular or circular;
the caller chooses NoData or edge-replicated borders.

## Explanation and pseudo-code

```text
for each cell:
    collect footprint samples
    if any sample is NoData: output NoData
    otherwise sort samples and return the middle value (or middle-pair mean)
```

## Complexity and edge cases

Time O(n × k log k), where k is footprint area; temporary memory O(k). Radius
zero copies valid cells. Border behavior is explicit.

## GUI exposure

The future Focal Tools dialog exposes median with radius, shape, and border mode.
