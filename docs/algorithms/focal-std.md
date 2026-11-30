# Focal Standard Deviation

## Purpose and signature

Computes population standard deviation:
`FocalOps.std(Raster source, int radius, WindowShape shape, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Radius is measured in cells. Choose rectangular or circular footprint and the
border behavior.

## Explanation and pseudo-code

```text
for each cell:
    visit the selected footprint and update mean and squared differences
    if any sample is NoData: output NoData
    otherwise output sqrt(sum squared differences / sample count)
```

## Complexity and edge cases

Time O(n × footprint area), temporary memory O(1). A constant window returns
zero; NoData and borders follow the selected strict policy.

## GUI exposure

The future Focal Tools dialog exposes standard deviation with radius and shape.
